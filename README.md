# Olá, eu sou o Willian 👋

**[Acessar meu portfólio em willianschwantz.dev](https://willianschwantz.dev/)** · [Testar os exemplos interativos](https://willianschwantz.dev/#projetos)

Estudante do último semestre de Ciência da Computação na UNISC (Santa Cruz do Sul/RS, formatura prevista para fev/2027) e integrante da equipe da Central Analítica da UNISC. Construo e mantenho ferramentas que tiram trabalho manual de quem está na operação: aplicações web offline para padronização de planilhas, automação de interfaces (RPA), integração entre sistemas via API REST e consultas SQL.

## Projetos em destaque

- **[Conferência de Solo (TCC)](https://github.com/WillianSchwantz/conferencia-solo)**: aplicativo desktop que apoia o químico da Central Analítica da UNISC na conferência de resultados de análise de solo. Importa as planilhas do laboratório, aplica regras de triagem configuráveis, gera os formulários de repetição e libera os resultados no LIMS por RPA. As 26 decisões de projeto estão registradas em ADRs, o comportamento foi validado em laboratório e o repositório conta com simulador e mais de 300 testes automatizados.
  `Python` `PySide6` `SQLite` `openpyxl` `pywinauto` `pytest`

- **[Conferência de Pedidos — API REST e SQL](https://github.com/WillianSchwantz/conferencia-pedidos-api)**: sistema web de pré-separação para distribuidora fictícia que consulta pedidos e saldos em um ERP simulado via HTTP, calcula faltas e divergências cadastrais, controla duplicidade com `Idempotency-Key` e mantém histórico de conferências. Modelado com SQLAlchemy e testado tanto em SQLite quanto em Oracle Database Free (`python-oracledb` via Docker), com interface web, documentação de decisões e CI no GitHub Actions.
  `Python` `FastAPI` `HTTPX` `SQLAlchemy` `SQLite` `Oracle Database` `Docker` `JavaScript` `pytest`

- **[Padronizador Offline de Planilhas](https://github.com/WillianSchwantz/padronizador-planilhas-offline)**: ferramenta web 100% offline em HTML, CSS e JavaScript puro (sem dependências externas) para converter planilhas enviadas por clientes em layouts diferentes (CSV `;`, `,` ou colagem `TAB` do Excel) em um arquivo padronizado para importação, apontando erros de código, quantidade e data linha a linha.
  `JavaScript` `HTML` `CSS` `CSV / Excel` `Node Test Runner`

- **[Painel Meteorológico — Região Sul](https://github.com/WillianSchwantz/Painel-Meteorol-gico-Regi-o-Sul)**: consulta de dados históricos de estações meteorológicas, com mapa OpenStreetMap, heatmap por interpolação IDW, isolinhas e alertas de alagamento e de ondas de calor e frio.
  `Java 17` `Swing` `MySQL` `JDBC` `Maven`

*(Nos projetos mais recentes, utilizei assistentes de IA como apoio na escrita e revisão do código; levantamento de requisitos, modelagem, decisões técnicas e validação foram conduzidos por mim.)*

## Tecnologias

`Python` · `JavaScript / HTML / CSS` · `FastAPI` · `Java` · `SQL (SQLite, MySQL, Oracle Database)` · `SQLAlchemy` · `Excel / VBA` · `RPA (pywinauto)` · `Docker` · `Git / GitHub Actions` · `pytest`

## Contato

- [LinkedIn](https://www.linkedin.com/in/willian-felipe-schwantz/)