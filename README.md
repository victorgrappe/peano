# peano

This repository is a monorepo for the Peano project, which is a data framework for building knowledge bases and agents around it.
You can either

- Use peano as standalone software to explore world knowledge (cooking, energetic transition, music, art, geography, etc.)
- Use peano modules as a structure and a toolbox to start you personal knowledge base with obsidian and interact with it.
- Contribute to peano by adding new modules, data, documentation, improving existing ones, or creating new agents.

## Setup

```bash
# Download the git repository
git clone 


```

## Architecture

|     |              | Description                                                                         | Structure                                                                                                   | Examples                                                                                    | obsidian | git                  | docker              |
| --- | ------------ | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | -------- | -------------------- | ------------------- |
| 1   | Stack        | A coherent stack of one or many modules                                             | ./{Stack}<br>    /.claude/<br> /.agents/<br>    /{module_1}/<br> /{module_2}/<br> /AGENTS.md<br> /README.md | - peano                                                                                     | Vault    | Repository, Monorepo | docker-compose.yaml |
| 2   | Module       | A module that can interact with other modules in a stack                            | /{Module}<br>    /{space_1}/<br> /{space_2}/<br> /README.md<br> /AGENTS.md                                  | - peano-md<br>- peano-in<br>- peano-out<br>- peano-sync<br>- peano-mock-a<br>- peano-mock-b |          | Service              | Dockerfile          |
| 3   | Space        | A folder inside a module with a normalised structure and content across all modules |                                                                                                             | -                                                                                           |          |                      |                     |
| 4   | asset        | Large files (pictures, documents, etc ...)                                          |                                                                                                             |                                                                                             |          |                      |                     |
| 4   | md           | Markdown files with frontmatter header                                              |                                                                                                             |                                                                                             |          |                      |                     |
| 4   | md__template |                                                                                     |                                                                                                             |                                                                                             |          |                      |                     |
| 4   | src          |                                                                                     |                                                                                                             |                                                                                             |          |                      |                     |
|     |              |                                                                                     |                                                                                                             |                                                                                             |          |                      |                     |
|     |              |                                                                                     |                                                                                                             |                                                                                             |          |                      |                     |

- Vault/Repository: contains many modules
  - Module/Container: An independant unit of knowledge, with its own data, documentation, and agents.

## Glossary

| Term | Description |
| ---- | ----------- |
| Stack | A coherent stack of one or many modules |
