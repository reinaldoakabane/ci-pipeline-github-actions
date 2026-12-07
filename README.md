# CI Pipeline with GitHub Actions, Mocha and Mochawesome

🇺🇸 [English](#english) · 🇧🇷 [Português](#português)

---

## English

A continuous integration pipeline built with GitHub Actions that runs automated tests with Mocha and publishes Mochawesome reports on every run. Built as the final project of the CI/CD course in my postgraduate program in Test Automation.

The pipeline runs the unit tests of a library management project (`src/`, `test/gerenciarBiblioteca.test.js`) developed in another course of the program.

### Tech stack

| Area | Tools |
|---|---|
| Runtime | Node.js |
| Test runner | Mocha |
| Reporting | Mochawesome (HTML and JSON) |
| CI | GitHub Actions |

### Triggers

The pipeline runs:

- on every push to `master`
- manually (`workflow_dispatch`)
- on a schedule, every day at 13:05 São Paulo time (cron in UTC)

### Pipeline steps

1. Checks out the repository
2. Sets up Node.js
3. Installs dependencies with `npm ci`, using `package-lock.json` for reproducible installs
4. Runs the tests with `npm test` (Mocha with the Mochawesome reporter)
5. Generates the test report in HTML and JSON
6. Uploads the report as a pipeline artifact, available for download after each run

### Running locally

```bash
npm ci
npm test
```

### Concepts applied

- Continuous Integration with GitHub Actions workflows
- Multiple triggers: push, manual and scheduled
- Clean, reproducible installs with `npm ci`
- Test reports stored as CI artifacts

---

## Português

Pipeline de Integração Contínua com GitHub Actions que executa testes automatizados com Mocha e publica relatórios do Mochawesome a cada execução. Trabalho de conclusão da disciplina de CI/CD da minha pós-graduação em Automação de Testes.

A pipeline executa os testes unitários de um projeto de gerenciamento de biblioteca (`src/`, `test/gerenciarBiblioteca.test.js`) desenvolvido em outra disciplina da pós.

### Tecnologias

| Área | Ferramentas |
|---|---|
| Ambiente | Node.js |
| Execução dos testes | Mocha |
| Relatórios | Mochawesome (HTML e JSON) |
| CI | GitHub Actions |

### Gatilhos

A pipeline roda:

- a cada push na branch `master`
- manualmente (`workflow_dispatch`)
- de forma agendada, todos os dias às 13h05 no horário de São Paulo (cron em UTC)

### Etapas da pipeline

1. Checkout do repositório
2. Configuração do Node.js
3. Instalação das dependências com `npm ci`, usando o `package-lock.json` para instalações reproduzíveis
4. Execução dos testes com `npm test` (Mocha com o reporter Mochawesome)
5. Geração do relatório em HTML e JSON
6. Upload do relatório como artifact da pipeline, disponível para download após cada execução

### Como executar

```bash
npm ci
npm test
```

### Conceitos aplicados

- Integração Contínua com workflows do GitHub Actions
- Múltiplos gatilhos: push, manual e agendado
- Instalação limpa e reproduzível com `npm ci`
- Relatórios de teste armazenados como artifacts
