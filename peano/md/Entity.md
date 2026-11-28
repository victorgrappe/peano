---
description:
---



| property      | stored |     |
| ------------- | ------ | --- |
| id            | true   |     |
| cd            | true   |     |
| wikipedia__cd | true   |     |
| name          | true   |     |
| description   | true   |     |
| class         | true   |     |
| class_l       |        |     |
| class_l__nb   |        |     |
| class__dir    |        |     |
| class__path   |        |     |
| type          | true   |     |
| type_l__nb    |        |     |
| type_l__nb    |        |     |
| lineage__dir  |        |     |
| lineage__path |        |     |
| image_l       |        |     |
| image_1       |        |     |
| image_2       |        |     |
| created_by    | true   |     |

| name       | class      | class__dir    | class__path        | type | lineage__dir       | lineage__path             |
| ---------- | ---------- | ------------- | ------------------ | ---- | ------------------ | ------------------------- |
| [[Entity]] |            |               | Entity             |      |                    | Entity                    |
| [[Action]] | [[Entity]] | Entity        | Entity.Action      |      | Entity             | Entity.Action             |
| [[Task]]   | [[Action]] | Entity.Action | Entity.Action.Task |      | Entity.Action      | Entity.Action.Task        |
| [[Task 1]] | [[Task]]   |               |                    | Task | Entity.Action.Task | Entity.Action.Task.Task 1 |
| [[Task 2]] | [[Task]]   |               |                    | Task | Entity.Action.Task | Entity.Action.Task.Task 2 |

