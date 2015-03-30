> _We write the management artifacts in brazilian portuguese language. If you want a feedback about this artifact, feel free to ask! We'll take an effort to bring an abstract to you ;)_

#EqLibra - Sistema de Gerenciamento Financeiro

# Diagrama de Casos de Uso

[[images/DCU.jpg]]

# Especificação de Casos de Uso

## UC–01: Efetuar Login

### Descrição

Este caso de uso permite um usuário da aplicação (um usuário já cadastrado no sistema) realizar o login no sistema da aplicação. Para tanto, não é necessário que o usuário tenha em mão o nome do usuário cadastrado e sua senha pessoal.

### Atores

| Tipo           | Nome               |
|----------------|--------------------|
| Ator Principal | Usuário Cadastrado |

### Fluxo Principal

Este caso de uso é iniciado quando o Usuário entra na página _web_ do **EqLibra**.

| Passo | Descrição | Referências |
|:--:|:--------------------------------------------------------------------------------------------------:|:-------------:|
| 1 | O usuário informa ao campo “Nome do Usuário” seu nome de usuário cadastrado |  |
| 2 | O usuário informa ao campo “Senha” sua senha pessoa | [RN01] |
| 3 | O usuário aperta o botão “Entrar” | [FE01] [FE02] |
| 4 | O sistema verifica se o nome do usuário e a senha inserida correspondem ao cadastrado pelo usuário | [FE03] |
| 5 | O sistema apresenta a mensagem “Login efetuado com Sucesso!” |  |
| 6 | O sistema abre a tela inicial |  |
| 7 | O caso de uso é encerrado |  |

### Fluxos Alternativos

Não há fluxos alternativos.
 
### Fluxos de Exceção

| ID | Enunciado | Detalhamento |
|:----:|:--------------------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| FE01 | O usuário não preencheu o campo “Nome do Usuário” | No passo 3 do fluxo principal, o sistema verifica que o campo “Nome do Usuário” não foi preenchido e exibe uma mensagem informando o fato ao usuário. O sistema retoma ao passo 1. |
| FE02 | O usuário não preencheu o campo “Senha” | No passo 3 do fluxo principal, o sistema verifica que o campo “Senha” não foi preenchido e exibe uma mensagem informando o fato ao usuário. O sistema retoma ao passo 1. |
| FE03 | O sistema verifica que os dados informados pelo usuário não correspondem ao cadastrado | No passo 4 do fluxo principal, o sistema verifica que um dos campos preenchidos não correspondem às informações cadastradas no sistema e exibe uma mensagem informando o fato ao usuário. O sistema retoma ao passo 1. |

### Regras de Negócio

| ID | Passo do Fluxo Associado |
|:----:|:--------------------------:|
| RN01 | Passo 2 do Fluxo Principal |


### Pré-Condições

Sem pré-condição relacionado ao caso de uso.

### Pós-Condições

* Após efetuar o login, o sistema deve guardar a sessão do usuário até que ele pressione o botão “Sair do Sistema” ou feche a navegador / aba.
* Após efetuar o login, o sistema deve permitir ao usuário cadastrado efetuar todas as demais opções restritas a ele. 

### Ponto de Extensão

Sem extensões.

## UC–02: Registrar Dados Pessoais

### Descrição

Este caso de uso permite um usuário da aplicação (um usuário já cadastrado no sistema) gerenciar suas informações salvas no sistema, isto é, ele pode incluir novos dados, alterar dados já informados e excluir informações que não desejar manter salvas. Para tanto, é necessário que o usuário esteja logado no sistema.

### Atores

| Tipo           | Nome               |
|----------------|--------------------|
| Ator Principal | Usuário Cadastrado |

### Fluxo Principal

Este caso de uso é iniciado quando o Usuário entra na página _web_ do **EqLibra** após estar logado.

| Passo | Descrição | Referências |
|:--:|:--------------------------------------------------------------------------------------------------:|:-------------:|
| 1 | O usuário pressiona o botão do menu principal “Dados Pessoais” |  |
| 2 | O sistema abre a página contendo as informações pessoais já cadastradas pelo usuário | [FE01] |
| 3 | O usuário adiciona novas informações e/ou altera as informações já cadastradas no sistema; | [FA01] [RN01] [RN02] |
| 4 | O usuário pressiona o botão “Salvar” | [FA03] |
| 5 | O sistema salva as informações novas fornecidas e/ou alteradas | [FE02] |
| 6 | O sistema apresenta a mensagem “Informações Salvas com Sucesso!” |  |
| 7 | O sistema abre a tela inicial |  |
| 8 | O caso de uso é encerrado |  |

### Fluxos Alternativos

| Passo | Descrição | Referências |
|:--:|:--------------------------------------------------------------------------------------------------:|:-------------:|
| 1 | O usuário pressiona a aba “Alterar Senha” |  |
| 2 | O sistema abre a página para alterar senha |  |
| 3 | O usuário informa os seguintes dados: * Senha Atual:|  |
| 4 | O usuário pressiona o botão “Salvar” | [FA03] |
| 5 | O sistema salva as informações novas fornecidas e/ou alteradas | [FE02] |
| 6 | O sistema apresenta a mensagem “Informações Salvas com Sucesso!” |  |
| 7 | O sistema abre a tela inicial |  |
| 8 | O caso de uso é encerrado |  |

 
### Fluxos de Exceção

| ID | Enunciado | Detalhamento |
|:----:|:--------------------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| FE01 | O usuário não preencheu o campo “Nome do Usuário” | No passo 3 do fluxo principal, o sistema verifica que o campo “Nome do Usuário” não foi preenchido e exibe uma mensagem informando o fato ao usuário. O sistema retoma ao passo 1. |
| FE02 | O usuário não preencheu o campo “Senha” | No passo 3 do fluxo principal, o sistema verifica que o campo “Senha” não foi preenchido e exibe uma mensagem informando o fato ao usuário. O sistema retoma ao passo 1. |
| FE03 | O sistema verifica que os dados informados pelo usuário não correspondem ao cadastrado | No passo 4 do fluxo principal, o sistema verifica que um dos campos preenchidos não correspondem às informações cadastradas no sistema e exibe uma mensagem informando o fato ao usuário. O sistema retoma ao passo 1. |

### Regras de Negócio

| ID | Passo do Fluxo Associado |
|:----:|:--------------------------:|
| RN01 | Passo 2 do Fluxo Principal |


### Pré-Condições

Sem pré-condição relacionado ao caso de uso.

### Pós-Condições

* Após efetuar o login, o sistema deve guardar a sessão do usuário até que ele pressione o botão “Sair do Sistema” ou feche a navegador / aba.
* Após efetuar o login, o sistema deve permitir ao usuário cadastrado efetuar todas as demais opções restritas a ele. 

### Ponto de Extensão

Sem extensões.