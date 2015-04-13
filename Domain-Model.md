> _We write the management artifacts in brazilian portuguese language. If you want a feedback about this artifact, feel free to ask! We'll take an effort to bring an abstract to you ;)_

# EqLibra - Sistema de Gerenciamento Financeiro

# Modelo de Domínio

Este documento se trata de uma representação visual das classes conceituais do domínio em questão (contexto de finanças pessoais).

**Diagrama - Modelo de Domínio**

![Model domain](https://cloud.githubusercontent.com/assets/5445782/7109718/0e7dabfe-e17a-11e4-8919-a76aa0088c79.png)

# Dicionário de Dados (Modelo de Domínio)

## **Dicas Financeiras**

| **Nome do Campo** |  **Tamanho**  |  **Tipo**  |   **Descrição**          
|-------------------|:-------------:|:----------:|:---------------------------------:|
|   codigoDF        |  8 caracteres | Integer    | Campo único referente a tabela dicas financeiras |
|   titulo          |  120 caracteres | String   | Titulo da dica financeira |
|   descricao       |  500 caracteres | String   | Descrição/Detalhamento da dica financeira |
