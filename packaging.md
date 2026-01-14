# archi-packager

Ce repo construit une distribution "custom" d’Archi pour Windows/Linux/macOS
à partir des binaires officiels (ou d’un miroir Artifactory), en appliquant
un overlay (config, plugins, viewpoints, fichiers…) puis en repackaging.

## Arborescence

```
.
├── README.md
├── pyproject.toml                 # (optionnel) si tu veux gérer deps via Poetry/uv
├── requirements.txt               # (optionnel) deps minimales (requests, typer, rich)
├── packager.py                    # script principal (CLI)
├── ci/
│   ├── gitlab-ci.yml              # (optionnel) exemple de pipeline
│   └── github-actions.yml         # (optionnel) exemple de workflow
├── config/
│   ├── packager.yaml              # paramètres (urls, artifactory, naming, options)
│   └── logging.yaml               # (optionnel) config logs
├── scripts/
│   ├── macos_create_dmg.sh         # (optionnel) custom DMG (fond, lien /Applications)
│   └── macos_codesign_notarize.sh  # (optionnel) signature + notarisation
├── overlay/
│   ├── common/
│   │   ├── Archi.ini              # ou Archi.ini.patch / template
│   │   ├── plugins/               # plugins communs (si identiques sur les 3 OS)
│   │   ├── viewpoints/            # ta bibliothèque de points de vue
│   │   ├── configuration/         # prefs/config Eclipse si tu modifies
│   │   └── extra/                 # autres fichiers/dossiers à injecter
│   ├── windows/
│   │   ├── Archi.ini
│   │   ├── plugins/
│   │   └── extra/
│   ├── linux/
│   │   ├── Archi.ini
│   │   ├── plugins/
│   │   └── extra/
│   └── macos/
│       ├── Archi.ini
│       ├── plugins/
│       └── extra/
├── templates/
│   ├── Archi.ini.j2               # (optionnel) template Jinja2
│   └── release_notes.md.j2        # (optionnel)
├── dist/                          # sorties (ignoré par git)
├── work/                          # répertoires temporaires (ignoré par git)
└── tests/
    ├── test_overlay.py            # (optionnel) tests de copie overlay
    └── test_naming.py             # (optionnel)
```

## build.gradle
```
plugins {
  id 'base'
  id 'com.jfrog.artifactory' version '5.2.5'   // à ajuster
  id 'maven-publish'
}

ext {
  archiVersion   = findProperty('archiVersion') ?: '5.2.0'
  packageVersion = findProperty('packageVersion') ?: '1.0.0'

  // Option A : URL (simple)
  sourceBaseUrl  = findProperty('sourceBaseUrl') ?: 'https://artifactory.example.com/artifactory'
  sourceRepoPath = findProperty('sourceRepoPath') ?: 'generic-local/archi' // où sont les binaires vanilla

  // Nommage des inputs (à adapter à tes vrais noms)
  winArtifact = "Archi-Win64-${archiVersion}.zip"
  linuxArtifact = "Archi-Linux64-${archiVersion}.tgz"
  macArtifact = "Archi-Mac-${archiVersion}.dmg"
}

def isMac() { System.getProperty('os.name').toLowerCase().contains('mac') }
def isWin() { System.getProperty('os.name').toLowerCase().contains('win') }

def workDir = layout.buildDirectory.dir("work").get().asFile
def distDir = layout.buildDirectory.dir("dist").get().asFile
def downloadsDir = new File(workDir, "downloads")

def overlayCommon = file("overlay/common")
def overlayWin = file("overlay/windows")
def overlayLinux = file("overlay/linux")
def overlayMac = file("overlay/macos")

tasks.register('cleanWork') {
  doLast {
    delete workDir
    delete distDir
  }
}

def registerDownloadTask(String name, String artifactFileName) {
  tasks.register(name) {
    outputs.file new File(downloadsDir, artifactFileName)
    doLast {
      downloadsDir.mkdirs()
      def out = new File(downloadsDir, artifactFileName)

      // Téléchargement simple via ant.get (pas besoin de libs)
      def url = "${sourceBaseUrl}/${sourceRepoPath}/${artifactFileName}"
      println "Downloading: ${url}"
      ant.get(src: url, dest: out, skipexisting: "true")
      println "Downloaded -> ${out}"
    }
  }
}

def dlWin = registerDownloadTask('downloadWin', ext.winArtifact)
def dlLinux = registerDownloadTask('downloadLinux', ext.linuxArtifact)
def dlMac = registerDownloadTask('downloadMac', ext.macArtifact)

/**
 * Unpack Windows ZIP -> build/work/unpacked/windows/*
 */
tasks.register('unpackWin', Copy) {
  dependsOn dlWin
  def zipFile = new File(downloadsDir, ext.winArtifact)
  into new File(workDir, "unpacked/windows")
  from zipTree(zipFile)
}

/**
 * Unpack Linux TGZ -> build/work/unpacked/linux/*
 */
tasks.register('unpackLinux') {
  dependsOn dlLinux
  inputs.file new File(downloadsDir, ext.linuxArtifact)
  outputs.dir new File(workDir, "unpacked/linux")
  doLast {
    def dest = new File(workDir, "unpacked/linux")
    delete dest
    dest.mkdirs()
    def tgz = new File(downloadsDir, ext.linuxArtifact)

    copy {
      into dest
      from tarTree(resources.gzip(tgz))
    }
  }
}

/**
 * Unpack mac DMG -> copie Archi.app dans build/work/unpacked/macos/
 */
tasks.register('unpackMac') {
  dependsOn dlMac
  onlyIf { isMac() }
  inputs.file new File(downloadsDir, ext.macArtifact)
  outputs.dir new File(workDir, "unpacked/macos")
  doLast {
    def dmg = new File(downloadsDir, ext.macArtifact)
    def outDir = new File(workDir, "unpacked/macos")
    delete outDir
    outDir.mkdirs()

    def mountPoint = new File(workDir, "mount/archi")
    mountPoint.mkdirs()

    exec {
      commandLine "hdiutil", "attach", dmg.absolutePath, "-nobrowse", "-mountpoint", mountPoint.absolutePath
    }

    // Trouver un .app sur le volume monté
    def apps = fileTree(mountPoint).matching { include "**/*.app" }.files
    if (apps.isEmpty()) throw new GradleException("No .app found in mounted DMG")

    def app = apps.iterator().next()
    println "Copying app: ${app}"
    copy {
      from app
      into new File(outDir, app.name)
    }

    exec {
      commandLine "hdiutil", "detach", mountPoint.absolutePath
    }
  }
}

def applyOverlayTask(String osName, File unpackedRootDir, File targetDir, File osOverlayDir) {
  tasks.register("applyOverlay${osName.capitalize()}") {
    inputs.dir overlayCommon
    inputs.dir osOverlayDir
    inputs.dir unpackedRootDir
    outputs.dir targetDir
    doLast {
      // 1) overlay common
      copy {
        from overlayCommon
        into targetDir
        duplicatesStrategy = DuplicatesStrategy.INCLUDE
      }
      // 2) overlay os
      copy {
        from osOverlayDir
        into targetDir
        duplicatesStrategy = DuplicatesStrategy.INCLUDE
      }
    }
  }
}

/**
 * Trouver le "root" Archi sur lequel appliquer overlay
 * Windows/Linux: souvent un seul dossier ; on choisit le premier dossier si unique.
 */
def detectSingleRootDir(File dir) {
  def children = dir.listFiles()?.findAll { it.isDirectory() } ?: []
  return (children.size() == 1) ? children[0] : dir
}

tasks.register('prepareWin') {
  dependsOn 'unpackWin'
  doLast {
    // no-op, juste un point de synchro
  }
}

tasks.register('prepareLinux') {
  dependsOn 'unpackLinux'
  doLast { }
}

tasks.register('prepareMac') {
  dependsOn 'unpackMac'
  onlyIf { isMac() }
  doLast { }
}

/**
 * Apply overlay
 */
tasks.register('overlayWin') {
  dependsOn 'prepareWin'
  doLast {
    def unpacked = new File(workDir, "unpacked/windows")
    def root = detectSingleRootDir(unpacked)
    println "Win root = ${root}"
    // overlay directement sur root
    copy { from overlayCommon; into root }
    copy { from overlayWin; into root }
  }
}

tasks.register('overlayLinux') {
  dependsOn 'prepareLinux'
  doLast {
    def unpacked = new File(workDir, "unpacked/linux")
    def root = detectSingleRootDir(unpacked)
    println "Linux root = ${root}"
    copy { from overlayCommon; into root }
    copy { from overlayLinux; into root }
  }
}

tasks.register('overlayMac') {
  dependsOn 'prepareMac'
  onlyIf { isMac() }
  doLast {
    def unpacked = new File(workDir, "unpacked/macos")
    def appDir = unpacked.listFiles().find { it.name.endsWith(".app") }
    if (!appDir) throw new GradleException("No .app in ${unpacked}")

    // Cible overlay macOS : souvent Archi.app/Contents/Eclipse
    def target = new File(appDir, "Contents/Eclipse")
    if (!target.exists()) target = appDir

    println "macOS overlay target = ${target}"
    copy { from overlayCommon; into target }
    copy { from overlayMac; into target }
  }
}

/**
 * Repack
 */
tasks.register('packageWin', Zip) {
  dependsOn 'overlayWin'
  archiveFileName = "archi-custom-${archiVersion}-${packageVersion}-windows.zip"
  destinationDirectory = distDir
  def unpacked = new File(workDir, "unpacked/windows")
  def root = detectSingleRootDir(unpacked)
  from(root.parentFile) { include "${root.name}/**" } // garde le dossier racine
}

tasks.register('packageLinux', Tar) {
  dependsOn 'overlayLinux'
  archiveFileName = "archi-custom-${archiVersion}-${packageVersion}-linux.tar.gz"
  destinationDirectory = distDir
  compression = Compression.GZIP
  def unpacked = new File(workDir, "unpacked/linux")
  def root = detectSingleRootDir(unpacked)
  from(root.parentFile) { include "${root.name}/**" }
}

tasks.register('packageMac') {
  dependsOn 'overlayMac'
  onlyIf { isMac() }
  outputs.file new File(distDir, "archi-custom-${archiVersion}-${packageVersion}-macos.dmg")
  doLast {
    distDir.mkdirs()
    def unpacked = new File(workDir, "unpacked/macos")
    def appDir = unpacked.listFiles().find { it.name.endsWith(".app") }
    if (!appDir) throw new GradleException("No .app in ${unpacked}")

    def staging = new File(workDir, "dmg-staging")
    delete staging
    staging.mkdirs()

    copy { from appDir; into new File(staging, appDir.name) }

    // lien /Applications (drag & drop)
    exec {
      commandLine "ln", "-s", "/Applications", new File(staging, "Applications").absolutePath
      ignoreExitValue true
    }

    def out = new File(distDir, "archi-custom-${archiVersion}-${packageVersion}-macos.dmg")
    exec {
      commandLine "hdiutil", "create",
        "-volname", "Archi",
        "-srcfolder", staging.absolutePath,
        "-ov",
        "-format", "UDZO",
        out.absolutePath
    }
  }
}

tasks.register('packageAll') {
  group = "packaging"
  dependsOn 'packageWin', 'packageLinux', 'packageMac'
}
```
## gradle.properties
```
archiVersion=5.2.0
packageVersion=1.0.0
sourceBaseUrl=https://artifactory.example.com/artifactory
sourceRepoPath=generic-local/archi
```