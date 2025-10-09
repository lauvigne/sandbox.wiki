---------
https://www.microsoft.com/en-us/software-download/windows11

Parfait 👍
Voici le guide complet, clair et testé pour installer virt-manager sur Ubuntu et y installer Windows 11 25H2 (fr-FR) à partir d’un ISO (ex. Win11_25H2_French_x64.iso).

⸻

🧩 1. Installer virt-manager et les dépendances

Ouvre un terminal et exécute :
```
sudo apt update
sudo apt install -y virt-manager qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils swtpm
```

Explications :
	•	virt-manager → interface graphique
	•	qemu-kvm → hyperviseur
	•	libvirt-* → gestion du réseau et du stockage virtuel
	•	swtpm → module TPM logiciel (nécessaire à Windows 11)

Ensuite, ajoute ton utilisateur au groupe libvirt pour éviter de lancer en sudo :
```
sudo usermod -aG libvirt $(whoami)
newgrp libvirt
```

⸻

📦 2. Lancer virt-manager

Lance depuis le terminal ou le menu :
```
virt-manager
```
Une fenêtre s’ouvre — tu es prêt à créer une nouvelle VM.

⸻

💿 3. Créer la machine virtuelle Windows 11
	1.	Nouvelle machine → “Créer une nouvelle machine virtuelle”.
	2.	Source d’installation : choisis ton fichier ISO Win11_25H2_French_x64.iso.
	3.	Détection automatique : si Windows n’est pas détecté, sélectionne manuellement :
	•	OS : “Microsoft Windows 10/11 (64-bit)”.
	4.	Mémoire et processeurs :
	•	RAM : 8192 Mo minimum (recommandé)
	•	CPU : 2 à 4 vCPU
	5.	Disque virtuel :
	•	Taille : 64 Go minimum (format qcow2)
	6.	Nom de la VM : Windows11
	7.	Coche “Personnaliser la configuration avant l’installation”.

Clique sur Terminer.

⸻

⚙️ 4. Personnaliser la configuration avant le démarrage

🧠 a. Activer UEFI + Secure Boot
	1.	Dans la fenêtre de configuration, onglet Aperçu, clique sur “Firmware”.
	2.	Sélectionne UEFI (OVMF_CODE).
	3.	Coche “Secure Boot” si disponible.

🔒 b. Ajouter un TPM 2.0
	1.	Clique sur Ajouter un matériel → TPM.
	2.	Type : emulated (swtpm)
	3.	Version : 2.0

💾 c. Choisir le contrôleur disque VirtIO
	1.	Dans Contrôleur SATA / Disque dur, supprime ton disque existant.
	2.	Clique sur Ajouter un matériel → Disque dur → Créer un disque → 64 Go → Bus = VirtIO.

(Windows 11 ne verra pas ce disque sans pilotes VirtIO, mais tu les installeras dans l’étape suivante.)

📁 d. Ajouter l’ISO VirtIO (pilotes)

Télécharge l’ISO officiel des pilotes VirtIO :

🔗 https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/latest-virtio/

Puis ajoute-le dans ta VM :
	1.	Ajouter un matériel → Lecteur CD-ROM
	2.	Source : choisis l’ISO téléchargé (virtio-win.iso)

⸻

▶️ 5. Lancer l’installation
	1.	Clique sur Démarrer l’installation.
	2.	Quand l’installateur de Windows démarre :
	•	Au moment du choix du disque → clique Charger un pilote.
	•	Navigue dans le second CD “virtio-win” → vioscsi → w11 → amd64.
	•	Le disque devient visible.
	3.	Continue l’installation normalement.

⸻

🧰 6. Après l’installation

Une fois Windows installé et démarré :
	1.	Monte à nouveau l’ISO virtio-win si nécessaire.
	2.	Exécute virtio-win-guest-tools.exe pour installer tous les pilotes (réseau, affichage, etc.).
	3.	Active le mode affichage Spice (meilleur support de souris et d’écran).

⸻

🪟 Résultat attendu

* ✅ Windows 11 25H2 démarre normalement
* ✅ Le TPM 2.0 et Secure Boot sont reconnus
* ✅ Les performances sont proches du natif
* ✅ Aucun pilote manquant dans le gestionnaire de périphériques

⸻

Voici un fichier XML prêt à importer dans virt-manager / libvirt pour installer ton ISO Win11_25H2_French_x64.iso avec tout déjà configuré :
* 	firmware UEFI
* 	TPM 2.0 (swtpm)
* 	contrôleur VirtIO
* 	disque virtio de 64 Go
* 	8 Go RAM / 4 vCPU
* 	support ISO Windows + ISO VirtIO

⸻

🧾 Fichier : windows11.xml

```
<domain type='kvm'>
  <name>Windows11</name>
  <memory unit='MiB'>8192</memory>
  <vcpu placement='static'>4</vcpu>
  <os>
    <type arch='x86_64' machine='q35'>hvm</type>
    <loader readonly='yes' type='pflash'>/usr/share/OVMF/OVMF_CODE.fd</loader>
    <nvram>/var/lib/libvirt/qemu/nvram/Windows11_VARS.fd</nvram>
    <boot dev='cdrom'/>
    <boot dev='hd'/>
  </os>

  <features>
    <acpi/>
    <apic/>
    <hyperv>
      <relaxed state='on'/>
      <vapic state='on'/>
      <spinlocks state='on' retries='8191'/>
    </hyperv>
  </features>

  <cpu mode='host-passthrough'>
    <topology sockets='1' cores='4' threads='1'/>
  </cpu>

  <devices>
    <!-- Disque virtuel principal -->
    <disk type='file' device='disk'>
      <driver name='qemu' type='qcow2' cache='writeback'/>
      <source file='/var/lib/libvirt/images/win11.qcow2'/>
      <target dev='vda' bus='virtio'/>
    </disk>

    <!-- Lecteur ISO Windows 11 -->
    <disk type='file' device='cdrom'>
      <driver name='qemu' type='raw'/>
      <source file='/chemin/vers/Win11_25H2_French_x64.iso'/>
      <target dev='sda' bus='sata'/>
      <readonly/>
    </disk>

    <!-- Lecteur ISO VirtIO drivers -->
    <disk type='file' device='cdrom'>
      <driver name='qemu' type='raw'/>
      <source file='/chemin/vers/virtio-win.iso'/>
      <target dev='sdb' bus='sata'/>
      <readonly/>
    </disk>

    <controller type='usb' model='qemu-xhci'/>
    <interface type='network'>
      <model type='virtio'/>
      <source network='default'/>
    </interface>

    <tpm model='tpm-crb'>
      <backend type='emulator' version='2.0'/>
    </tpm>

    <graphics type='spice' autoport='yes'>
      <listen type='none'/>
    </graphics>
    <video>
      <model type='qxl' vram='65536' heads='1'/>
    </video>

    <input type='tablet' bus='usb'/>
    <channel type='spicevmc'>
      <target type='virtio' name='com.redhat.spice.0'/>
    </channel>
  </devices>
</domain>
```

⸻

🧰 Étapes d’importation
	1.	Sauvegarde ce contenu dans un fichier :

```
nano ~/windows11.xml
```

puis colle le contenu ci-dessus et sauvegarde.

	2.	Crée ton disque virtuel (64 Go) :

```
qemu-img create -f qcow2 /var/lib/libvirt/images/win11.qcow2 64G
```

	3.	Assure-toi que les chemins ISO dans le XML sont corrects :

```
/chemin/vers/Win11_25H2_French_x64.iso
/chemin/vers/virtio-win.iso
```

	4.	Importe la VM :

```
virsh define ~/windows11.xml
```

	5.	Lance virt-manager → tu verras Windows11 prête à démarrer.

