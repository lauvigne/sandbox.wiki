```
Add a model and create Git repository,Ability to add a new model that automatically creates a Git repository and synchronizes rights with MyAccess.
Use external repositories,Reuse and integrate elements from external systems such as Process Library, Risk360, CMDB, Application Card.
Integration with Collibra GDD,Collibra GDD integration is possible but field-level granularity may cause issues.
Data Lineage considerations,Data lineage integration is premature at this stage.
Refprod usage,Use Refprod to contribute to product obsolescence tracking, mainly impacting technical views.
Integrate additional production repositories,Integrate APIs, CFT, Kafka, MQ Series and other repositories as data sources.
Progressive Lakehouse population,Populate a Lakehouse progressively using integrated API calls.
Provide cartographer templates,Provide reusable templates to cartographers to standardize modeling.
Use JArchi to populate templates,Evaluate whether JArchi scripts could populate templates automatically.
Master and replica concepts,Define and handle master and replica models with clear ownership.
Define import process,Clarify whether imports must always be done inside Archi.
Post-import synchronization,Synchronize imported elements with the model by storing model ownership metadata.
ModelOwner property needed,A 'modelOwner' property must be created on replica elements via script since it cannot be added at import time.
Simple validation workflow,Provide a simple internal workflow for validation without requiring external software.
Detect confidential elements,Identify confidential elements in internal views based on user rights and hide them.
Model integrity vs web rendering,Maintaining model integrity is difficult without a rendering engine in the web app; must be done later.
Notify view changes,Implement flags for minor and major changes in a view.
Define validation participants,Determine which user populations participate in view validation workflows.
Synchronize replicas with master,Define how replicas should be kept synchronized when a master model changes.
View consultation,Allow users to consult views through the web interface.
In-model search,Enable model search similar to Archi’s built-in search capability.
Improve relation interaction UX,Provide a more ergonomic interface for interacting with relations.
Anonymize unauthorized elements,Anonymize name, description, and properties of elements when the user lacks rights.
Add a model review workflow,Introduce a review workflow ending in the validation of view properties with validator identity.
Per-view or grouped review,Determine whether reviews should be per view or grouped.
Add comment notes,Allow users to add notes with optional replies, similar to Word review.
Comment statuses,Comments have statuses and can be closed once addressed.
Notification on comment creation,Comment creation should notify a defined population.
Avoid notification noise,Group notifications to avoid overwhelming users.
Restricted comment visibility,Comments visible only to creator and target population unless overridden.
Simple element editing,Allow limited editing of name, description, and properties for authorized users.
Editing rights,Define which population can make such modifications.
View status update,Views change status upon validation and include metadata (creator, validator, dates).
Difficulty viewing multiple versions,Viewing multiple versions is difficult when relying on Archi's rendering engine.
Keep production and work versions,Keep at least two versions of a model: production and work-in-progress.
Implication of storing multiple versions,Storing two versions implies the ability to store N versions depending on purge policies.
Graph DB modeling for versioning,Determine how to model versioned elements and relations in a graph database.
Validity properties for elements,Store validity period properties on elements and relations following forge practices.
Lifecycle handling,Element and relation lifecycle must be preserved, even with multiple versions stored.
Navigation view,Create navigational views that allow exploring the model.
Sketch views for resilience,Resilience used sketch-type views, but templates could replace them.
Display application views,Display all views related to a given application.
Display business process views,Display all views for a business process and its subviews.
Naming conventions,Determine whether a naming convention is needed (e.g., resilience naming).
Technical debt view,Create a view showing technical debt using REFPRO and obsolescence data.
Budget view per application,Create a budget-oriented view per application.
Business capability mapping,Map model elements onto business capabilities.
Value stream mapping,Map model elements onto value streams.
Delete old views,Implement a purge mechanism to remove old views.
Delete old elements,Purge outdated elements from storage.
Delete old relations,Purge outdated relations from storage.
Define data exposure API,Provide APIs to expose model data to external applications with scope control.
Data scope definition,Define which data scope consuming systems are allowed to access.
Group-level aggregation,Enable aggregation of entity-level cartographies to group level.
Aggregation method,Decide between API-based aggregation or OpenExchange model import.
Improve coArchi collaboration,Improve collaborative work in coArchi 2, including graphic merge capabilities.
Feature gap analysis,Perform a feature gap analysis and sizing for missing coArchi functionalities.
View commit content,Evaluate how to view commit content during pull operations.
Development dependency on Phil Beauvoir,coArchi development must be done by Phil Beauvoir and contributed to the community.
Risk of forking,Internal development implies forking coArchi2 plugin.
Element deduplication,Implement deduplication/rationalization for duplicate elements.
Docker headless Archi,Create a Docker image that runs Archi headless and checks out Git repositories.
Reverse sync file mechanism,Create a mechanism to upload model deltas back to Archi via a file.
Minimal patching mechanism,Implement minimal patching based on element/relationship identifiers and properties.
‘Poor man patch’ concept,Initial patching is simple and limited.
Optimistic locking mechanism,Use optimistic locking to prevent overwriting concurrent changes.
Use version fields,Implement version properties on elements to enable optimistic locking.
Auditable change tracking,Track modifications made through change requests with audit compliance.
GDPR impact,Determine GDPR impact on audit trails.
Data minimization,Audit trail may only store reviewer identity, not sensitive data.
Archi rights limitations,Archi lacks fine-grained view/element rights; repo readers can view all, repo writers can modify all.
ReBAC rights system,Implement hierarchical ReBAC rights in web app to support fine-grained access.
Versioning complexity with rights,Versioning combined with fine-grained rights will introduce complexity.
Model-level confidentiality,If a model is confidential, it must only be accessible to authorized populations.
Anonymize confidential elements in views,If a user has rights to a view but not to confidential elements, anonymize those elements.
Handle confidentiality at query time,Confidentiality must be evaluated early during database queries.
Need to store view definitions,Assess whether views should be stored if SVG exports suffice.
View properties complexity,Storing views implies storing graphical elements and display conditions (labels, expressions…).
Graph DB study,Study available graph databases (Neo4j Enterprise, Apache AGE).
Prototype analytics,Evaluate using PowerBI or other tools for early analytics before dashboard development.
Need for scheduler,Determine whether a scheduler is needed for synchronizations.
Webhook-based sync,Use GitLab webhooks to trigger synchronization instead of polling.
Branch-based deployments,Determine if site deployments should use branch-based model versioning.
Publish site versions,Allow selecting a Git version to publish the site.
SVG generation complexity,Publishing versions complicates SVG generation handled by Archi pods.
Graph DB performance,Large models and many versions require a powerful graph database.
Scope of storage,Determine how many models should be stored; possibly whole enterprise SI.
Training and documentation,Determine whether the tool must support training/documentation management.
Image storage,Evaluate whether images in views should be stored in COS and encrypted if confidential.
Inventory of graphical objects,Inventory all graphical object types that can be stored in views.
Define a data dictionary,Define a complete data dictionary for the system.
Need for data lineage,Clarify whether data lineage is required (likely not at this stage).
Need for data quality,Determine if data quality rules are required for imported data (likely unnecessary now).
```