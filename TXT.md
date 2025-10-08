Modification simple dans le constructeur ou open()

Voici la version modifiée du FixedLenCobolBinaryItemReader (changement minimal, bien propre) :
```
@Override
public void open(ExecutionContext ctx) throws ItemStreamException {
    opened = true;
    try {
        skipHeaderLineIfText();
    } catch (IOException e) {
        throw new ItemStreamException("Error skipping header line", e);
    }
}
```

Et on ajoute cette méthode :
```
private void skipHeaderLineIfText() throws IOException {
    in.mark(recordSize * 2); // on marque la position au cas où
    byte[] probe = in.readNBytes(recordSize);
    if (probe.length == 0) return; // fichier vide

    // Heuristique : si la majorité des octets sont imprimables ASCII
    long printable = Arrays.stream(probe)
            .filter(b -> b >= 0x20 && b <= 0x7E) // visibles
            .count();

    double ratio = (double) printable / probe.length;
    if (ratio > 0.8) {
        // Probablement une ligne texte → sauter jusqu'à EOL
        skipToNextEol();
        return;
    }

    // Sinon, ce n'était pas une ligne texte → revenir en arrière
    in.reset();
}
```
Et pour sauter proprement jusqu’à la fin de la ligne :
```
private void skipToNextEol() throws IOException {
    int b;
    while ((b = in.read()) != -1) {
        if (b == '\n') break;
        if (b == '\r') {
            int next = in.read();
            if (next != '\n' && next != -1) in.unread(next);
            break;
        }
    }
}
```

⸻

🧪 Exemple de TU minimal
```
@Test
void should_skip_header_text_line() throws Exception {
    var layout = List.of(
            new FixedLenCobolBinaryItemReader.CobolFieldDef("id", "X", 10, null),
            new FixedLenCobolBinaryItemReader.CobolFieldDef("amount", "BINARY", 4, ByteOrder.BIG_ENDIAN)
    );

    // Ligne 1 : texte ASCII ******** HEADER ********
    // Ligne 2 : enregistrement COBOL (id + binaire)
    ByteArrayOutputStream bos = new ByteArrayOutputStream();
    bos.write("******** HEADER ********\r\n".getBytes(StandardCharsets.ISO_8859_1));
    bos.write("CLIENT001 ".getBytes(StandardCharsets.ISO_8859_1));
    bos.write(ByteBuffer.allocate(4).order(ByteOrder.BIG_ENDIAN).putInt(1234).array());
    bos.write("\r\n".getBytes(StandardCharsets.ISO_8859_1));

    try (var in = new ByteArrayInputStream(bos.toByteArray())) {
        var reader = new FixedLenCobolBinaryItemReader(in, layout);
        reader.open(new ExecutionContext());

        Map<String,Object> rec = reader.read();
        reader.close();

        assertThat(rec.get("id")).isEqualTo("CLIENT001");
        assertThat(((Number) rec.get("amount")).intValue()).isEqualTo(1234);
    }
}
```
