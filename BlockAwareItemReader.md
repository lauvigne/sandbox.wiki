```
public class BlockAwareItemReader<T> implements ItemReader<T> {

    private final FlatFileItemReader<String> delegate;
    private final PatternMatchingCompositeLineMapper<Object> lineMapper;
    private final Predicate<String> isNewObjectStart;
    private final Function<List<Object>, T> assembler;

    private Object nextLineCache = null;

    public BlockAwareItemReader(FlatFileItemReader<String> delegate,
                                PatternMatchingCompositeLineMapper<Object> lineMapper,
                                Predicate<String> isNewObjectStart,
                                Function<List<Object>, T> assembler) {
        this.delegate = delegate;
        this.lineMapper = lineMapper;
        this.isNewObjectStart = isNewObjectStart;
        this.assembler = assembler;
    }

    @Override
    public T read() throws Exception {
        List<Object> currentBlock = new ArrayList<>();

        String line;
        if (nextLineCache != null) {
            currentBlock.add(nextLineCache);
            nextLineCache = null;
        }

        while ((line = delegate.read()) != null) {
            if (isNewObjectStart.test(line)) {
                // Si on a déjà accumulé un bloc → on arrête ici
                if (!currentBlock.isEmpty()) {
                    nextLineCache = line;
                    break;
                }
            }

            Object mapped = lineMapper.mapLine(line, currentBlock.size());
            currentBlock.add(mapped);
        }

        if (currentBlock.isEmpty()) {
            return null; // fin de fichier
        }

        return assembler.apply(currentBlock);
    }
}
```