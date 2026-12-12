# Execution capabilities

There is one .usim scenario schema. Builder, Marketplace, Campus and Workspace retain that same document representation. A valid document may include capabilities that a particular consumer does not execute.

The current simulator executes one patient and the documented action, schedule, finding and response behaviors. Multiple-patient content and other future features remain valid and are preserved; unsupported required behavior prevents a run before it starts.

Authoring annotations select controls and provide guidance. They do not define a separate data format. Consumers must preserve unedited fields, report unsupported behavior, and never silently strip future content.

# Packages and role outputs

A plain .usim file is the canonical JSON scenario document. Embedded assets carry their content and digest. Import and export preserve scenario identity, references and unedited fields.

The specification also defines packaging manifests and role-specific output selections. Archive packaging and generated role views are consumer capabilities; they do not introduce another scenario schema. Enforce learner/facilitator disclosure in generated data and download authorization, not only in the interface.

# Validation and interoperability

Validate the document against the published schema, then check typed references, globally unique IDs and semantic rules. Before execution, compare populated behavioral fields and declared required capabilities with the consumer capabilities.

Optional evidence.beforeResourceIds requires resource-request-sequence-assessment. The first qualifying learner request precedes every requested listed resource; listed resources are optional. Equal-clock order uses persisted requestSequence, retained through pending release; ties without sequence do not earn sequence credit. Automatic deliveries never count.

New early requests, resource-request evidence and destination-free actions require resource-early-request, resource-request-assessment and recorded-actions capabilities respectively. Older consumers must reject unsupported execution. Documents omitting these features retain their previous behavior; existing runs remain pinned without changing their stored content.

Optional descriptive content remains available to other consumers. Unsupported required behavior must be reported before execution. JSON import, persistence and export retain the same canonical document.

# Suite parameter guide

The field reference below is generated from the canonical schema. Types, required fields, allowed values, descriptions and authoring annotations come from one machine-readable definition.

Array entries use * in paths. Conditional alternatives show the fields appropriate to their discriminator. Omitted optional values remain unspecified; an empty list is not a clinical negative.
