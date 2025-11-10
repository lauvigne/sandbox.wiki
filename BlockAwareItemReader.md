```
public class FieldChangeAwareItemReader<T> implements ItemReader<T> {

    private final FlatFileItemReader<String> delegate;
    private final PatternMatchingCompositeLineMapper<Object> lineMapper;
    private final Function<String, String> idExtractor; // 🧠 extrait l'identifiant d'une ligne
    private final Function<List<Object>, T> assembler;

    private String nextLineCache;
    private String currentGroupId;

    public FieldChangeAwareItemReader(FlatFileItemReader<String> delegate,
                                      PatternMatchingCompositeLineMapper<Object> lineMapper,
                                      Function<String, String> idExtractor,
                                      Function<List<Object>, T> assembler) {
        this.delegate = delegate;
        this.lineMapper = lineMapper;
        this.idExtractor = idExtractor;
        this.assembler = assembler;
    }

    @Override
    public T read() throws Exception {
        List<Object> currentBlock = new ArrayList<>();

        String line = nextLineCache;
        nextLineCache = null;

        while (true) {
            if (line == null) {
                line = delegate.read();
                if (line == null) break; // fin du fichier
            }

            String lineId = idExtractor.apply(line);

            // 🧩 Si c’est le premier bloc : on initialise l'ID
            if (currentGroupId == null) {
                currentGroupId = lineId;
            }

            // 🔍 Si on change d'ID et qu’on a déjà accumulé des lignes
            if (!Objects.equals(lineId, currentGroupId) && !currentBlock.isEmpty()) {
                nextLineCache = line; // garder la ligne du prochain bloc
                currentGroupId = lineId;
                break;
            }

            // Mapper la ligne
            Object mapped = lineMapper.mapLine(line, currentBlock.size());
            currentBlock.add(mapped);

            line = null;
        }

        if (currentBlock.isEmpty()) {
            return null;
        }

        return assembler.apply(currentBlock);
    }
}
```

```
@Bean
public ItemReader<MyObject> blockReader() {
    FlatFileItemReader<String> lineReader = new FlatFileItemReader<>();
    lineReader.setResource(new FileSystemResource("/tmp/myfile.txt"));
    lineReader.setLineMapper((line, number) -> line);

    PatternMatchingCompositeLineMapper<Object> mapper = new PatternMatchingCompositeLineMapper<>();
    mapper.setTokenizers(Map.of(
        "01*", tokenizerHeader(),
        "02*", tokenizerDetail()
    ));
    mapper.setFieldSetMappers(Map.of(
        "01*", new HeaderMapper(),
        "02*", new DetailMapper()
    ));

    // 🧩 Extraction de l'identifiant (ici positions 2–4)
    Function<String, String> idExtractor = line -> line.substring(2, 5);

    return new FieldChangeAwareItemReader<>(
        lineReader,
        mapper,
        idExtractor,
        BlockAssembler::assemble
    );
}
```

```
public class BlockAssembler {
    public static MyObject assemble(List<Object> lines) {
        Header header = (Header) lines.stream().filter(h -> h instanceof Header).findFirst().orElseThrow();
        List<Detail> details = lines.stream().filter(d -> d instanceof Detail).map(Detail.class::cast).toList();
        return new MyObject(header, details);
    }
}
```