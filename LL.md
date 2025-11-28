```
Create model and Git repository,Ability to add a new model that automatically creates a Git repository and synchronizes rights with MyAccess.
Use external repositories,Reuse and integrate elements from external systems such as Process Library, Risk360, CMDB, Application Card.
Integrate Collibra GDD,Collibra GDD integration is possible but field-level granularity may cause issues.
Consider data lineage,Data lineage integration is premature at this stage.
Use Refprod,Use Refprod to contribute to product obsolescence tracking, mainly impacting technical views.
Integrate production repositories,Integrate APIs, CFT, Kafka, MQ Series and other repositories as data sources.
Populate Lakehouse progressively,Populate a Lakehouse progressively using integrated API calls.
Provide cartographer templates,Provide reusable templates to cartographers to standardize modeling.
Use JArchi for template population,Evaluate whether JArchi scripts could populate templates automatically.
Define master and replica models,Define and handle master and replica models with clear ownership.
Define import process,Clarify whether imports must always be done inside Archi.
Synchronize post-import,Synchronize imported elements with the model by storing model ownership metadata.
Create ModelOwner property,A 'modelOwner' property must be created on replica elements via script since it cannot be added at import time.
Create validation workflow,Provide a simple internal workflow for validation without requiring external software.
Detect confidential elements,Identify confidential elements in internal views based on user rights and hide them.
Maintain model integrity,Maintaining model integrity is difficult without a rendering engine in the web app; must be done later.
Notify view changes,Implement flags for minor and major changes in a view.
Define validation participants,Determine which user populations participate in view validation workflows.
Synchronize replicas with master,Define how replicas should be kept synchronized when a master model changes.
Consult views,Allow users to consult views through the web interface.
Search within model,Enable model search similar to Archi’s built-in search capability.
Improve relation UX,Provide a more ergonomic interface for interacting with relations.
Anonymize unauthorized elements,Anonymize name, description, and properties of elements when the user lacks rights.
Create model review workflow,Introduce a review workflow ending in the validation of view properties with validator identity.
Determine review granularity,Determine whether reviews should be per view or grouped.
Add comment notes,Allow users to add notes with optional replies, similar to Word review.
Manage comment statuses,Comments have statuses and can be closed once addressed.
Notify comment creation,Comment creation should notify a defined population.
Reduce notification noise,Group notifications to avoid overwhelming users.
Restrict comment visibility,Comments visible only to creator and target population unless overridden.
Edit elements simply,Allow limited editing of name, description, and properties for authorized users.
Define editing rights,Define which population can make such modifications.
Update view status,Views change status upon validation and include metadata (creator, validator, dates).
View multiple versions,Viewing multiple versions is difficult when relying on Archi's rendering engine.
Keep version pairs,Keep at least two versions of a model: production and work-in-progress.
Store multiple versions,Storing two versions implies the ability to store N versions depending on purge policies.
Model versioning in graph DB,Determine how to model versioned elements and relations in a graph database.
Store validity properties,Store validity period properties on elements and relations following forge practices.
Preserve lifecycle,Element and relation lifecycle must be preserved, even with multiple versions stored.
Create navigation views,Create navigational views that allow exploring the model.
Replace resilience sketches,Resilience used sketch-type views, but templates could replace them.
Display application views,Display all views related to a given application.
Display business process views,Display all views for a business process and its subviews.
Define naming conventions,Determine whether a naming convention is needed (e.g., resilience naming).
Create technical debt view,Create a view showing technical debt using REFPRO and obsolescence data.
Create budget view per application,Create a budget-oriented view per application.
Map to business capabilities,Map model elements onto business capabilities.
Map to value streams,Map model elements onto value streams.
Purge old views,Implement a purge mechanism to remove old views.
Purge old elements,Purge outdated elements from storage.
Purge old relations,Purge outdated relations from storage.
Define exposure API,Provide APIs to expose model data to external applications with scope control.
Define data scope,Define which data scope consuming systems are allowed to access.
Aggregate group-level models,Enable aggregation of entity-level cartographies to group level.
Define aggregation method,Decide between API-based aggregation or OpenExchange model import.
Improve coArchi collaboration,Improve collaborative work in coArchi 2, including graphic merge capabilities.
Analyze feature gaps,Perform a feature gap analysis and sizing for missing coArchi functionalities.
View commit content,Evaluate how to view commit content during pull operations.
Depend on Phil Beauvoir,coArchi development must be done by Phil Beauvoir and contributed to the community.
Avoid plugin forking,Internal development implies forking coArchi2 plugin.
Deduplicate elements,Implement deduplication/rationalization for duplicate elements.
Run Archi headless in Docker,Create a Docker image that runs Archi headless and checks out Git repositories.
Implement reverse sync file,Create a mechanism to upload model deltas back to Archi via a file.
Implement minimal patching,Implement minimal patching based on element/relationship identifiers and properties.
Apply “poor man patch”,Initial patching is simple and limited.
Implement optimistic locking,Use optimistic locking to prevent overwriting concurrent changes.
Use version fields,Implement version properties on elements to enable optimistic locking.
Track auditable changes,Track modifications made through change requests with audit compliance.
Evaluate GDPR impact,Determine GDPR impact on audit trails.
Minimize audit data,Audit trail may only store reviewer identity, not sensitive data.
Identify Archi rights limits,Archi lacks fine-grained view/element rights; repo readers can view all, repo writers can modify all.
Implement ReBAC rights system,Implement hierarchical ReBAC rights in web app to support fine-grained access.
Anticipate rights/versioning issues,Versioning combined with fine-grained rights will introduce complexity.
Enforce model confidentiality,If a model is confidential, it must only be accessible to authorized populations.
Anonymize confidential elements,If a user has rights to a view but not to confidential elements, anonymize those elements.
Handle confidentiality at query time,Confidentiality must be evaluated early during database queries.
Decide on view storage,Assess whether views should be stored if SVG exports suffice.
Manage view properties,Storing views implies storing graphical elements and display conditions (labels, expressions…).
Study graph databases,Study available graph databases (Neo4j Enterprise, Apache AGE).
Prototype analytics,Evaluate using PowerBI or other tools for early analytics before dashboard development.
Evaluate scheduler need,Determine whether a scheduler is needed for synchronizations.
Use webhook-based sync,Use GitLab webhooks to trigger synchronization instead of polling.
Define branch-based deployments,Determine if site deployments should use branch-based model versioning.
Publish site versions,Allow selecting a Git version to publish the site.
Handle SVG generation complexity,Publishing versions complicates SVG generation handled by Archi pods.
Ensure graph DB performance,Large models and many versions require a powerful graph database.
Define storage scope,Determine how many models should be stored; possibly whole enterprise SI.
Support training and documentation,Determine whether the tool must support training/documentation management.
Store images securely,Evaluate whether images in views should be stored in COS and encrypted if confidential.
Inventory graphical objects,Inventory all graphical object types that can be stored in views.
Define data dictionary,Define a complete data dictionary for the system.
Decide on data lineage need,Clarify whether data lineage is required (likely not at this stage).
Define data quality need,Determine if data quality rules are required for imported data (likely unnecessary now).
```