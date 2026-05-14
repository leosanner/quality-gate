Build, test, typing

| Rule                                  | Type      | Main tool |
| ------------------------------------- | --------- | --------- |
| Failing tests                         | Objective | Script    |
| Failing build                         | Objective | Script    |
| Failing typecheck                     | Objective | Script    |
| Test coverage below minimum threshold | Objective | Script    |

Complexity

| Rule                       | Type             | Main tool   |
| -------------------------- | ---------------- | ----------- |
| High cyclomatic complexity | Objective        | Script      |
| High cognitive complexity  | Objective/hybrid | Script + AI |
| Excessive nesting depth    | Objective        | Script      |
| Oversized function/method  | Objective        | Script      |
| Oversized file             | Objective        | Script      |


Responsability and Cohesion

| Rule                                            | Type             | Main tool   |
| ----------------------------------------------- | ---------------- | ----------- |
| Function with multiple responsibilities         | Interpretive     | AI          |
| Class/module with low structural cohesion       | Hybrid           | Script + AI |
| High LCOM                                       | Objective/hybrid | Script + AI |
| Duplicated responsibility across classes        | Interpretive     | AI          |
| Module with conceptually disconnected functions | Interpretive     | AI          |


Coupling and dependencies

| Rule                                                  | Type         | Main tool   |
| ----------------------------------------------------- | ------------ | ----------- |
| Circular dependency                                   | Objective    | Script      |
| High coupling between modules                         | Hybrid       | Script + AI |
| Excessive number of dependencies/imports              | Objective    | Script      |
| Change spread across too many modules                 | Hybrid       | Script + AI |
| Module depending on another module’s internal details | Interpretive | AI          |


Architecture and boundaries

| Rule                                                               | Type         | Main tool   |
| ------------------------------------------------------------------ | ------------ | ----------- |
| Lack of separation between domain, application, and infrastructure | Interpretive | AI          |
| Controller containing business logic                               | Hybrid       | Script + AI |
| Repository containing business logic                               | Interpretive | AI          |
| Domain depending on infrastructure                                 | Hybrid       | Script + AI |
| Service accessing inappropriate framework details                  | Interpretive | AI          |
| Code diverging from the project’s architectural pattern            | Interpretive | AI          |


Database and ORM

| Rule                                                  | Type             | Main tool   |
| ----------------------------------------------------- | ---------------- | ----------- |
| Query inside a loop                                   | Objective/hybrid | Script + AI |
| Possible N+1 query                                    | Hybrid           | Script + AI |
| Repository returning an unnecessarily complete entity | Interpretive     | AI          |
| Query without limit in a public endpoint              | Hybrid           | Script + AI |
| Missing pagination in list endpoints                  | Hybrid           | Script + AI |
| Query loading excessive data                          | Interpretive     | AI          |


Performance

| Rule                                             | Type         | Main tool   |
| ------------------------------------------------ | ------------ | ----------- |
| Loop with expensive operation inside             | Hybrid       | Script + AI |
| Heavy synchronous processing inside request flow | Interpretive | AI          |
| Potentially inefficient algorithm                | Interpretive | AI          |
| Excessive data loading                           | Interpretive | AI          |
| Large object serialization                       | Hybrid       | Script + AI |


Security

| Rule                                        | Type         | Main tool   |
| ------------------------------------------- | ------------ | ----------- |
| Hardcoded secrets                           | Objective    | Script      |
| Versioned `.env` files or credentials       | Objective    | Script      |
| SQL injection risk                          | Hybrid       | Script + AI |
| Missing input validation                    | Hybrid       | Script + AI |
| Sensitive data exposed in API response      | Interpretive | AI          |
| Missing authentication on critical route    | Interpretive | AI          |
| Missing role/permission-based authorization | Interpretive | AI          |
| Logs exposing sensitive data                | Interpretive | AI          |
| Unsafe token/session handling               | Interpretive | AI          |


API, contracts, validation

| Rule                                           | Type         | Main tool   |
| ---------------------------------------------- | ------------ | ----------- |
| Endpoint without input validation              | Hybrid       | Script + AI |
| Missing DTO/schema                             | Hybrid       | Script + AI |
| Inconsistent response shape across endpoints   | Interpretive | AI          |
| Poor error handling                            | Interpretive | AI          |
| Incorrect HTTP status code                     | Interpretive | AI          |
| Internal fields exposed in API response        | Interpretive | AI          |
| Missing pagination/filtering in list endpoints | Hybrid       | Script + AI |
| Breaking change in API contract                | Interpretive | AI          |

