<div align="center">

# Ruan Carlos

### Analista de QA · Automação de Testes (E2E, API & Contrato)

<img src="assets/icons/map-pin.svg" width="14" height="14" alt="" /> Piauí, Brasil

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ruan%20Carlos-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ruan-carlos-0bb544344)
[![E-mail](https://img.shields.io/badge/E--mail-ruancarlosdejesus0%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ruancarlosdejesus0@gmail.com)

</div>

---

Profissional de **Qualidade de Software (QA)** focado em automação de testes em múltiplas camadas, validação de contratos de API, gestão determinística de massa de dados e desenvolvimento de ferramentas que tornam a rotina de QA mais ágil e confiável.

---

## <img src="assets/icons/folder-git.svg" width="20" height="20" alt="" /> Projetos Públicos em Destaque

### 1. [ServeRest QA Portfolio](https://github.com/Ruan-Carlos-dev/serverest-qa-portfolio) — Automação E2E + API & Contrato

![Playwright](https://img.shields.io/badge/Playwright-E2E-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Postman](https://img.shields.io/badge/Postman%20%2B%20Newman-API%20%26%20Contrato-FF6C37?style=flat-square&logo=postman&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![JSON Schema](https://img.shields.io/badge/JSON%20Schema-Contract%20Testing-000000?style=flat-square&logo=json&logoColor=white)

Suíte de testes automatizados em duas camadas sobre o **ServeRest**, aplicando pirâmide de testes, validação estrita de contratos e execução rápida e determinística.

- **Camada de API (Postman + Newman):** 19 casos funcionais e negativos (+ 5 setup/teardown = **24 requests e 63 asserções** em ~2s contra instância local), cobrindo CRUD de usuários, autenticação/autorização (`401`/`403`), regras de carrinho/estoque e contratos com **JSON Schema** (incluindo detecção documentada de *contract drift*).
- **Camada E2E (Playwright):** **8 cenários críticos** em paralelo com Page Objects enxutos, localizadores resilientes (`data-testid` e `getByRole`), zero `waitForTimeout`, criação de massa via API (`APIRequestContext` + Faker) e teardown automático em fixtures.
- **Documentação técnica:** [Estratégia de Teste, Riscos e Pirâmide](https://github.com/Ruan-Carlos-dev/serverest-qa-portfolio/blob/main/docs/estrategia-de-teste.md).

| Evidência — Relatório API (Newman `htmlextra`) | Evidência — Relatório E2E (Playwright HTML) |
| :---: | :---: |
| [![Relatório Newman](https://raw.githubusercontent.com/Ruan-Carlos-dev/serverest-qa-portfolio/main/docs/img/report-newman.png)](https://github.com/Ruan-Carlos-dev/serverest-qa-portfolio) | [![Relatório Playwright](https://raw.githubusercontent.com/Ruan-Carlos-dev/serverest-qa-portfolio/main/docs/img/report-playwright.png)](https://github.com/Ruan-Carlos-dev/serverest-qa-portfolio) |

---

### 2. [Assistente Jira Bot](https://github.com/Ruan-Carlos-dev/Assistente-Jira-Bot) — Bot Telegram de Monitoramento para Jira Cloud

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![Jira Cloud](https://img.shields.io/badge/Jira%20Cloud-REST%20API-0052CC?style=flat-square&logo=jira&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-Bot%20API-26A5E4?style=flat-square&logo=telegram&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Local%20Storage-003B57?style=flat-square&logo=sqlite&logoColor=white)

Assistente local somente leitura desenvolvido em **Python** para acompanhar tickets do **Jira Cloud** diretamente pelo Telegram, evitando perda de contexto em demandas de QA.

- **Acompanhamento nativo:** consulta tickets em aberto monitorados via *Watch* no Jira Cloud, sem alterar estado nem permissões no board.
- **Alertas em tempo real (polling 60s):** notifica comentários novos/editados, menções diretas, atribuições e mudanças de status com link direto para o comentário.
- **Informes agendados e segurança:** resumo diário configurável por usuário e armazenamento local das credenciais do Jira criptografado com **Fernet (`cryptography`)** em SQLite.

---

### Outros Repositórios Públicos (Fundamentos & Prática)

| Projeto | Linguagem | Descrição |
| :--- | :---: | :--- |
| [MinhaCalculadoraPyhon](https://github.com/Ruan-Carlos-dev/MinhaCalculadoraPyhon) | Python | Calculadora de terminal modularizada para prática de lógica, controle de fluxo e histórico de operações. |
| [crud_cadastro](https://github.com/Ruan-Carlos-dev/crud_cadastro) | Python | Protótipo CLI de busca e manipulação de cadastros em memória com normalização de acentos (`unicodedata`). |

---

## <img src="assets/icons/layers.svg" width="20" height="20" alt="" /> Stack & Ferramentas

| Categoria | Tecnologias |
| :--- | :--- |
| **Testes & Automação** | ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white) ![Newman](https://img.shields.io/badge/Newman-FF6C37?style=flat-square&logo=postman&logoColor=white) ![JSON Schema](https://img.shields.io/badge/JSON%20Schema-111111?style=flat-square&logo=json&logoColor=white) |
| **Linguagens & Runtime** | ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) |
| **Integrações & Dados** | ![Jira](https://img.shields.io/badge/Jira%20Cloud-0052CC?style=flat-square&logo=jira&logoColor=white) ![Telegram](https://img.shields.io/badge/Telegram%20Bot%20API-26A5E4?style=flat-square&logo=telegram&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) |
| **Versionamento & Fluxo** | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) |

---

## <img src="assets/icons/shield-check.svg" width="20" height="20" alt="" /> Práticas de Qualidade Aplicadas

- **Pirâmide de testes equilibrada:** base larga e veloz em API/contrato + camada E2E enxuta focada nos fluxos críticos do usuário.
- **Testes determinísticos e independentes:** massa isolada criada via API, execução paralela sem colisões e teardown automático.
- **Validação de contratos:** schemas estritos para detectar regressões e *contract drift* antes de chegar à interface.
- **Automação voltada à rotina de QA:** utilitários práticos para reduzir trabalho manual no acompanhamento de tickets e evidências.
