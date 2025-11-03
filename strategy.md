🧠 3️⃣ Stratégies possibles selon les providers

Cas	Description	Exemple

A — Provider “verbeux”	Le fichier CSV contient déjà un indicateur (U/D/I).	type ou action dans le fichier

B — Provider “silencieux”	Le fichier contient seulement les données actuelles. Tu dois comparer avec ce qui est en base.	typique d’un export “complet”


⸻

🧩 4️⃣ Intégration dans ton pipeline Spring Batch

Tu peux faire ça en deux niveaux :
1. Step de lecture/interprétation (pour Cas A) → ajouter la logique dans ton ItemProcessor
1. Step de différenciation (pour Cas B) → comparer la table temporaire (data_sas_fragment) avec la table cible (target_table)

⸻

🔹 Cas A — Provider avec indicateur (dans ton processor)

Ton processor peut analyser le champ type du JSON lu :
```
@Component
@StepScope
public class FragmentStateProcessor implements ItemProcessor<DataSasFragment, DataSasFragment> {

    private final ObjectMapper mapper = new ObjectMapper();

    @Override
    public DataSasFragment process(DataSasFragment item) throws Exception {
        JsonNode fragment = mapper.readTree(item.fragment().getValue());
        String action = fragment.path("action").asText(null);

        String state = switch (action) {
            case "U" -> "UPDATED";
            case "D" -> "DELETED";
            case "I", "C" -> "CREATED";
            default -> "CREATED"; // fallback
        };

        return new DataSasFragment(
            item.batchExecutionId(),
            item.businessKey(),
            item.source(),
            item.fragment(),
            state
        );
    }
}
```

➡️ Simple, rapide, local à la step de lecture.

⸻

🔹 Cas B — Provider sans indicateur

Ici, la stratégie est plus “globale” :
	1.	Ton step d’ingestion stocke les nouvelles lignes dans data_sas_fragment.
	2.	Un step suivant (diff step) compare avec la table “cible” (ex. target_table) et marque l’état.

Exemple SQL pour ce step :

```
UPDATE data_sas_fragment f
SET state = CASE
    WHEN t.business_key IS NULL THEN 'CREATED'
    WHEN f.fragment::text <> t.data::text THEN 'UPDATED'
    ELSE 'UNCHANGED'
END
FROM target_table t
WHERE f.business_key = t.business_key
AND f.batch_execution_id = :batchId;

```
Puis, pour marquer les suppressions :

```
INSERT INTO data_sas_fragment (batch_execution_id, business_key, source, fragment, state)
SELECT :batchId, t.business_key, 'computed', '{}'::jsonb, 'DELETED'
FROM target_table t
LEFT JOIN data_sas_fragment f
  ON f.business_key = t.business_key AND f.batch_execution_id = :batchId
WHERE f.business_key IS NULL;

```
🧠 Cette logique peut être portée par une JdbcBatchItemWriter dédiée à un step detectChangesStep.

⸻

🏗️ 5️⃣ Architecture typique des steps

```
[ downloadStep ]
     ↓
[ extractStep ]
     ↓
[ interpretStep ]  ← ajoute le state pour providers “verbeux”
     ↓
[ diffStep ]       ← calcule les états pour providers “silencieux”
     ↓
[ aggregateStep ]  ← fusion finale dans target_table
     ↓
[ cleanupStep ]    ← purge du staging

```

⸻

🧩 6️⃣ Gestion des stratégies dynamiquement

Si tu veux garder un job unique et générique, tu peux définir une stratégie provider via JSON dans ta configuration :

Exemple de config job_config.json :

```
{
  "provider": "clients",
  "stateStrategy": "EXPLICIT",  // ou "DIFF"
  "keyFields": ["id_client"],
  "filePattern": "clients_*.csv"
}

```
Et une fabrique :

```
@Component
public class StateProcessorFactory {

    public ItemProcessor<DataSasFragment, DataSasFragment> create(String strategy) {
        return switch (strategy) {
            case "EXPLICIT" -> new FragmentStateProcessor();
            case "DIFF" -> new DiffMarkerProcessor(); // à implémenter
            default -> item -> item;
        };
    }
}

```
