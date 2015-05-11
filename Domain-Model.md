> _We write the management artifacts in brazilian portuguese language. If you want a feedback about this artifact, feel free to ask! We'll take an effort to bring an abstract to you ;)_

# EqLibra - Sistema de Gerenciamento Financeiro

# Modelo de Domínio

Este documento se trata de uma representação visual das classes conceituais do domínio em questão (contexto de finanças pessoais).

**Diagrama - Modelo de Domínio - Versão Atual**

![Model domain - Current](https://cloud.githubusercontent.com/assets/5445782/7558645/846f6a8a-f77f-11e4-8e95-5b45de28687a.png)

**Diagrama - Modelo de Domínio - Versão da Iteração 02 à Iteração 04**

![Model domain](https://cloud.githubusercontent.com/assets/5445782/7109718/0e7dabfe-e17a-11e4-8919-a76aa0088c79.png)

# Dicionário de Dados (Modelo de Domínio)

## **Dicas Financeiras**

> Entidade responsável por guardar dicas financeiras cadastradas na aplicação.

| **Nome do Campo** |  **Tamanho**  |  **Tipo**  |   **Descrição**          
|-------------------|:-------------:|:----------:|:---------------------------------:|
|   titulo          |  120 caracteres | String   | Titulo da dica financeira |
|   descricao       |  500 caracteres | String   | Descrição/Detalhamento da dica financeira |


## **Usuario**

> Entidade responsável por instanciar os dados de cada usuário cadastrado na aplicação.

| **Nome do Campo** |  **Tamanho**  |  **Tipo**  |   **Descrição**          
|-------------------|:-------------:|:----------:|:---------------------------------:|
|   nome            |  50 caracteres | String    | Nome do usuário da aplicação |
|   sobrenome       |  120 caracteres | String   | Sobrenome do usuário da aplicação |
|   nomeUsuario     |  50 caracteres | String    | Nome utilizado para efetuar login |
|   senha           |  16 caracteres | String    | Senha utilizada para autenticar entrada no soft |
|   email           |  30 caracteres | String    | E-mail do usuário |


## **PerfilUsuario**

> Entidade responsável por instanciar os dados do Perfil do Usuário (complemento) cadastrado na aplicação.

| **Nome do Campo** |  **Tamanho**  |  **Tipo**  |   **Descrição**          
|-------------------|:-------------:|:----------:|:---------------------------------:|
|   cpf             |  11 caracteres | String    | CPF do usuário |
|   rg              |  15 caracteres | String    | Registro Geral do usuário |
|   orgaoExpedidor  |  2 caracteres  | String    | Órgão emissor da o RG / CNH|
|   profissao       |  20 caracteres | String    | Profissão do usuário |
|   organizacao     |  30 caracteres | String    | Nome da empresa para o qual trabalha|


## **Lancamento**

> Entidade responsável por registrar uma receita ou despesa na aplicação.

| **Nome do Campo** |  **Tamanho**  |  **Tipo**  |   **Descrição**          
|-------------------|:-------------:|:----------:|:---------------------------------:|
|   fonte           |  50 caracteres| String     | Fonte da aquisição de dados |
|   valor           |  10 caracteres| Float     | Valor do lançamento |
|   dataVencimento  |  8 caracteres | Date       | Data de pagamento do lançamento  |
|   dataLancamento  |  8 caracteres | Date       | Data de lançamento |
|   descricao       |  150 caracteres | String   | Detalhamento do lançamento |
|   quantidadeParcelas |  5 caracteres | Integer | Quantidade de parcelas do lançamento |
|   periodicidade   |  30 caracteres | Enum| De quanto em quanto tempo o lançamento é efetuado |
|   tipoValor   |  30 caracteres | Enum| Tipo do valor do lançamento |
|   tipoParcelo   |  30 caracteres | Enum| Tipo de parcelamento do lançamento |

## **Categoria**

> Entidade responsável por atribuir categorias aos lançamentos cadastrados.

| **Nome do Campo** |  **Tamanho**  |  **Tipo**  |   **Descrição**          
|-------------------|:-------------:|:----------:|:---------------------------------:|
|   nome            |  50 caracteres| String     | Nome da categoria |
|   descricao       |  150 caracteres | String   | Descrição de categoria  |
|   tipoBalanco     |  30 caracteres | Enum     | Tipo do balanceamento  |


## **Financa**

> Entidade responsável por registrar apenas os campos da simulação que estão relacionados ao usuário.

| **Nome do Campo** |  **Tamanho**  |  **Tipo**  |   **Descrição**          
|-------------------|:-------------:|:----------:|:---------------------------------:|
| simulacoesInvestimento[] |  --- | SimulacaoInvestimento    | Simulações realizadas pelo usuário  |
| lancamentos[] |  --- | Lancamento   | Lançamentos oriundos das simulações registro pelo usuário  |
| valorTotalLancamentos |  30 caracteres| float    | Valor total dos lançamentos  |
| caixaAtual |  30 caracteres| float   | Valor do caixa atual  |
| periocididade   |  30 caracteres| Enum      | Campo referente a uma periodicidade podendo ser diária, semanal, mensal, bimestral, trimestral, semestral e anual|


## **SimulacaoInvestimento**

> Entidade responsável por simular investimentos a partir de alguns informações oferecidas.

| **Nome do Campo** |  **Tamanho**  |  **Tipo**  |   **Descrição**          
|-------------------|:-------------:|:----------:|:---------------------------------:|
|   valorInvestido  |  12 caracteres| Float      | Valor investido inicialmente|
|   juros           |  12 caracteres | Float     | Juros calculas para a aquisição  |
|   parcela         |  12 caracteres| Integer    | Quantidade de Parcelas do investimento |
| periodicidadeJuros|  8 caracteres | Enum | Período de carência de juros |
|periodicidadeParcelas| 8 caracteres| Enum | Período de carência de parcelas do investimento  |