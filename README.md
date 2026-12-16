# Olá, eu sou o Willian 👋

Estudante do último semestre de Ciência da Computação na UNISC (Santa Cruz do Sul/RS, formatura prevista para fev/2027) e integrante da equipe da Central Analítica da UNISC. Gosto de construir ferramentas que tiram trabalho manual de quem está na operação: automação de planilhas e interfaces, integração entre sistemas via API REST e consultas SQL.

## Projetos em destaque

- **[Conferência de Solo (TCC)](https://github.com/WillianSchwantz/conferencia-solo)**: aplicativo desktop que apoia o químico da Central Analítica da UNISC na conferência de resultados de análise de solo. Importa as planilhas do laboratório, aplica regras de triagem configuráveis, gera os formulários de repetição e libera os resultados no LIMS por RPA. As 26 decisões de projeto estão registradas em ADRs, o comportamento foi validado em laboratório e o repositório conta com simulador e mais de 300 testes automatizados.
  `Python` `PySide6` `SQLite` `openpyxl` `pywinauto` `pytest`

- **[Conferência de Pedidos — API REST e SQL](https://github.com/WillianSchwantz/conferencia-pedidos-api)**: sistema web de pré-separação para distribuidora fictícia que consulta pedidos e saldos em um ERP simulado via HTTP, calcula faltas e divergências cadastrais, controla duplicidade com `Idempotency-Key` e mantém histórico auditável. Modelado com SQLAlchemy para rodar em SQLite e preparado para Oracle Database (`python-oracledb`), com interface web, documentação de decisões e CI no GitHub Actions.
  `Python` `FastAPI` `HTTPX` `SQLAlchemy` `SQLite` `Oracle Database` `JavaScript` `pytest`

- **[Painel Meteorológico — Região Sul](https://github.com/WillianSchwantz/Painel-Meteorol-gico-Regi-o-Sul)**: consulta de dados históricos de estações meteorológicas, com mapa OpenStreetMap, heatmap por interpolação IDW, isolinhas e alertas de alagamento e de ondas de calor e frio.
  `Java 17` `Swing` `MySQL` `JDBC` `Maven`

*(Nos projetos em Python, utilizei assistentes de IA como apoio na escrita e revisão do código; levantamento de requisitos, modelagem, decisões técnicas e validação foram conduzidos por mim.)*

## Tecnologias

`Python` · `FastAPI` · `Java` · `JavaScript / HTML / CSS` · `SQL (SQLite, MySQL, Oracle Database)` · `SQLAlchemy` · `Excel / VBA` · `RPA (pywinauto)` · `Git / GitHub Actions` · `pytest`

## Contato

- [LinkedIn](https://www.linkedin.com/in/willian-felipe-schwantz/)