utiliser un FlatFileItemWriter (CSV) pour valider visuellement le contenu lu par l'ItemReader 

⸻

## Objectif

Tu as :

```
ItemStreamReader<Map<String, Object>> cobolReader
```

et tu veux écrire :

```
id,amount,total
CLIENT001,1234,482753306
...
```

⸻

## 1. Utiliser FlatFileItemWriter<Map<String,Object>>
```
import org.springframework.batch.item.file.FlatFileItemWriter;
import org.springframework.batch.item.file.transform.*;
import org.springframework.core.io.FileSystemResource;
import java.util.Map;

@Bean
public FlatFileItemWriter<Map<String, Object>> csvWriter() {
    // Définir les colonnes dans l'ordre voulu
    String[] fieldNames = { "id", "amount", "total" };

    var writer = new FlatFileItemWriter<Map<String, Object>>();
    writer.setResource(new FileSystemResource("output/validation.csv"));

    // Définir le délimiteur (CSV)
    var lineAggregator = new DelimitedLineAggregator<Map<String, Object>>();
    lineAggregator.setDelimiter(",");

    // Conversion Map -> tableau de valeurs
    var fieldExtractor = new FieldExtractor<Map<String, Object>>() {
        @Override
        public Object[] extract(Map<String, Object> item) {
            return Arrays.stream(fieldNames)
                         .map(item::get)
                         .toArray();
        }
    };
    lineAggregator.setFieldExtractor(fieldExtractor);

    writer.setLineAggregator(lineAggregator);

    // Facultatif : entête CSV
    writer.setHeaderCallback(writer1 -> writer1.write(String.join(",", fieldNames)));

    return writer;
}
```

⸻

## 2. Intégration dans le Step
```
@Bean
public Step validateStep(StepBuilderFactory steps,
                         ItemStreamReader<Map<String, Object>> cobolReader,
                         FlatFileItemWriter<Map<String, Object>> csvWriter) {
    return steps.get("validateCobolReader")
            .<Map<String, Object>, Map<String, Object>>chunk(100)
            .reader(cobolReader)
            .writer(csvWriter)
            .build();
}
```


⸻

## Résultat

Fichier : output/validation.csv

```
id,amount,total
CLIENT001,1234,482753306
CLIENT002,5678,912345678
```

⸻

## champs dynamiques
```
import org.springframework.batch.item.file.FlatFileItemWriter;
import org.springframework.batch.item.file.transform.DelimitedLineAggregator;
import org.springframework.core.io.Resource;

import java.io.IOException;
import java.util.Map;
import java.util.concurrent.atomic.AtomicBoolean;
import java.util.stream.Collectors;

public class DynamicCsvItemWriter extends FlatFileItemWriter<Map<String, Object>> {

    private final AtomicBoolean headerWritten = new AtomicBoolean(false);

    public DynamicCsvItemWriter(Resource output) {
        setResource(output);
        setAppendAllowed(false);

        setLineAggregator(new DelimitedLineAggregator<>() {
            {
                setDelimiter(",");
            }

            @Override
            public String aggregate(Map<String, Object> item) {
                try {
                    if (headerWritten.compareAndSet(false, true)) {
                        String header = String.join(",", item.keySet());
                        getOutputState().outputBufferedWriter.write(header + "\n");
                    }
                    return item.values().stream()
                               .map(v -> v == null ? "" : v.toString())
                               .collect(Collectors.joining(","));
                } catch (IOException e) {
                    throw new RuntimeException("Error writing CSV line", e);
                }
            }
        });
    }
}
```