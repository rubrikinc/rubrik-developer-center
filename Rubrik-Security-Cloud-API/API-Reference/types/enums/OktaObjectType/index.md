# OktaObjectType

The type of an Okta object or sub-object. Two surfaces share this enum: the dependency-graph API, which only ever names top-level objects a user can select, and the snapshot diff, which also addresses the sub-objects contained inside them. Adding coverage for a new Okta type means adding a value here; never renumber an existing one. A value no public API takes or returns is tagged IN_DEVELOPMENT, which keeps it in the internal GraphQL schema only. Tag a new value the same way until a public API uses it.

## Values

| Value              | Description                                                        |
| ------------------ | ------------------------------------------------------------------ |
| APPLICATION        | Application object.                                                |
| APPLICATION_SCHEMA | The user profile schema of an application or an identity provider. |
| GROUP_SCHEMA       | The org's group profile schema.                                    |
| IDENTITY_PROVIDER  | Identity provider object.                                          |
| UNSPECIFIED        | Unspecified type.                                                  |
| USER_SCHEMA        | The profile schema belonging to a user type.                       |
