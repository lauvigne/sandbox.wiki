⸻

Reader fixe avec EOL optionnel
```
import org.springframework.batch.item.ExecutionContext;
import org.springframework.batch.item.ItemStreamException;
import org.springframework.batch.item.ItemStreamReader;
import org.springframework.batch.item.UnexpectedInputException;

import java.io.IOException;
import java.io.InputStream;
import java.io.PushbackInputStream;
import java.nio.ByteBuffer;
import java.nio.ByteOrder;
import java.nio.charset.StandardCharsets;
import java.util.*;

public class FixedLenCobolBinaryItemReader implements ItemStreamReader<Map<String, Object>> {

    public record CobolFieldDef(String name, String type, int length, ByteOrder order) {}

    private final PushbackInputStream in;
    private final List<CobolFieldDef> layout;
    private final int recordSize;
    private boolean opened = false;

    public FixedLenCobolBinaryItemReader(InputStream input, List<CobolFieldDef> layout) {
        this.in = new PushbackInputStream(Objects.requireNonNull(input), 2);
        this.layout = List.copyOf(layout);
        this.recordSize = layout.stream().mapToInt(CobolFieldDef::length).sum();
        if (recordSize <= 0) throw new IllegalArgumentException("recordSize must be > 0");
    }

    @Override public void open(ExecutionContext ctx) { opened = true; }
    @Override public void update(ExecutionContext ctx) {}
    @Override public void close() throws ItemStreamException {
        try { in.close(); } catch (IOException e) { throw new ItemStreamException(e); }
    }

    @Override
    public Map<String, Object> read() throws Exception {
        if (!opened) throw new IllegalStateException("open() must be called");
        byte[] rec = readExact(recordSize);
        if (rec == null) return null;                 // EOF (rien à lire)
        if (rec.length < recordSize)                  // ligne tronquée
            throw new UnexpectedInputException("Truncated record: got " + rec.length + " < " + recordSize);

        // Consommer un EOL optionnel après l’enregistrement (LF ou CRLF)
        consumeOptionalEol();

        return parseRecord(rec, layout);
    }

    private byte[] readExact(int n) throws IOException {
        byte[] buf = in.readNBytes(n);
        if (buf.length == 0) return null; // EOF direct
        return buf;
    }

    private void consumeOptionalEol() throws IOException {
        int b1 = in.read();
        if (b1 == -1) return;
        if (b1 == '\n') return;                 // LF
        if (b1 == '\r') {                       // CR (peut-être CRLF)
            int b2 = in.read();
            if (b2 == '\n' || b2 == -1) return; // CRLF ou CR final
            in.unread(b2);                      // pas LF derrière → on remet
            return;
        }
        // Pas un EOL → on remet l’octet
        in.unread(b1);
    }

    private static Map<String, Object> parseRecord(byte[] rec, List<CobolFieldDef> fields) {
        Map<String, Object> out = new LinkedHashMap<>();
        int offset = 0;

        for (CobolFieldDef f : fields) {
            int end = offset + f.length();
            if (end > rec.length) throw new IllegalStateException("Field overruns record");
            byte[] slice = Arrays.copyOfRange(rec, offset, end);
            offset = end;

            String t = f.type().toUpperCase(Locale.ROOT);
            switch (t) {
                case "X" -> out.put(f.name(), new String(slice, StandardCharsets.ISO_8859_1).trim());
                case "BINARY" -> {
                    ByteOrder order = (f.order() == null) ? ByteOrder.BIG_ENDIAN : f.order();
                    ByteBuffer bb = ByteBuffer.wrap(slice).order(order);
                    Object val = switch (f.length()) {
                        case 2 -> bb.getShort(); // S9(1..4) BINARY
                        case 4 -> bb.getInt();   // 9(5..9) BINARY
                        case 8 -> bb.getLong();  // 9(10..18) BINARY
                        default -> throw new IllegalArgumentException("Unsupported BINARY length " + f.length());
                    };
                    out.put(f.name(), val);
                }
                default -> throw new IllegalArgumentException("Unsupported type: " + f.type());
            }
        }
        return out;
    }
}
```

⸻

Test unitaire : 2 enregistrements, EOL = CRLF
```
import org.junit.jupiter.api.Test;
import org.springframework.batch.item.ExecutionContext;

import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.nio.ByteBuffer;
import java.nio.ByteOrder;
import java.nio.charset.StandardCharsets;
import java.util.List;
import java.util.Map;

import static org.assertj.core.api.Assertions.assertThat;

class FixedLenCobolBinaryItemReaderTest {

    @Test
    void read_fixed_records_with_crlf_and_binary_fields() throws Exception {
        // Schéma : X(10) + BINARY(4, BE) + BINARY(8, BE)
        var layout = List.of(
                new FixedLenCobolBinaryItemReader.CobolFieldDef("id",     "X",      10, null),
                new FixedLenCobolBinaryItemReader.CobolFieldDef("amount", "BINARY",  4, ByteOrder.BIG_ENDIAN),
                new FixedLenCobolBinaryItemReader.CobolFieldDef("total",  "BINARY",  8, ByteOrder.BIG_ENDIAN)
        );

        // Construire 2 lignes binaires en mémoire : [record][CRLF][record][CRLF]
        byte[] rec1 = buildRecord("CLIENT001 ", 123_456_789, 123_456_789_012L, ByteOrder.BIG_ENDIAN);
        byte[] rec2 = buildRecord("CLIENT002 ", 987_654_321, 987_654_321_000L, ByteOrder.BIG_ENDIAN);

        ByteArrayOutputStream bos = new ByteArrayOutputStream();
        bos.write(rec1); bos.write("\r\n".getBytes(StandardCharsets.ISO_8859_1));
        bos.write(rec2); bos.write("\r\n".getBytes(StandardCharsets.ISO_8859_1));

        try (var in = new ByteArrayInputStream(bos.toByteArray())) {
            var reader = new FixedLenCobolBinaryItemReader(in, layout);
            reader.open(new ExecutionContext());

            Map<String, Object> r1 = reader.read();
            Map<String, Object> r2 = reader.read();
            Map<String, Object> r3 = reader.read(); // doit être null

            reader.close();

            // Assertions
            assertThat(r1.get("id")).isEqualTo("CLIENT001");
            assertThat(((Number) r1.get("amount")).intValue()).isEqualTo(123_456_789);
            assertThat(((Number) r1.get("total")).longValue()).isEqualTo(123_456_789_012L);

            assertThat(r2.get("id")).isEqualTo("CLIENT002");
            assertThat(((Number) r2.get("amount")).intValue()).isEqualTo(987_654_321);
            assertThat(((Number) r2.get("total")).longValue()).isEqualTo(987_654_321_000L);

            assertThat(r3).isNull();
        }
    }

    private static byte[] buildRecord(String id10, int amount, long total, ByteOrder order) {
        byte[] id = padRight(id10, 10).getBytes(StandardCharsets.ISO_8859_1);
        byte[] b4 = ByteBuffer.allocate(4).order(order).putInt(amount).array();
        byte[] b8 = ByteBuffer.allocate(8).order(order).putLong(total).array();

        ByteArrayOutputStream bos = new ByteArrayOutputStream(22);
        try {
            bos.write(id);
            bos.write(b4);
            bos.write(b8);
        } catch (Exception ignored) { }
        return bos.toByteArray();
    }

    private static String padRight(String s, int n) {
        if (s.length() >= n) return s.substring(0, n);
        return s + " ".repeat(n - s.length());
    }
}
```