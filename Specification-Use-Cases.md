![Diagrama_UC_V2.0](https://cloud.githubusercontent.com/assets/5445782/7104349/4b31eb7a-e0b0-11e4-80e3-2f3936ceb02f.png)> _We write the management artifacts in brazilian portuguese language. If you want a feedback about this artifact, feel free to ask! We'll take an effort to bring an abstract to you ;)_

#EqLibra - Sistema de Gerenciamento Financeiro

# Diagrama de Casos de Uso

(https://cloud.githubusercontent.com/assets/5445782/7104349/4b31eb7a-e0b0-11e4-80e3-2f3936ceb02f.png)

[[images/DCU.jpg]]

# Especificação de Casos de Uso

<!---
---------------------------------------------------------------------------UC-01
-->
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

| ID | Descrição | Passo do Fluxo Associado |
|:----:|:---------:|--------------------------|
| RN01 | O usuário não pode alterar seu nome de usuário | Passo 2 do Fluxo Principal |


### Pré-Condições

Sem pré-condição relacionado ao caso de uso.

### Pós-Condições

* Após efetuar o login, o sistema deve guardar a sessão do usuário até que ele pressione o botão “Sair do Sistema” ou feche a navegador / aba.
* Após efetuar o login, o sistema deve permitir ao usuário cadastrado efetuar todas as demais opções restritas a ele. 

### Ponto de Extensão

Sem extensões.

<!---
---------------------------------------------------------------------------UC-02
-->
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
| 3 | O usuário adiciona novas informações e/ou altera as informações já cadastradas no sistema; | [FA01] [RN02] [RN03] |
| 4 | O usuário pressiona o botão “Salvar” | [FA03] |
| 5 | O sistema salva as informações novas fornecidas e/ou alteradas | [FE02] |
| 6 | O sistema apresenta a mensagem “Informações Salvas com Sucesso!” |  |
| 7 | O sistema abre a tela inicial |  |
| 8 | O caso de uso é encerrado |  |

### Fluxos Alternativos

> **FA01 - O usuário deseja alterar sua senha**

> Neste fluxo alternativo o sistema irá alterar a senha cadastrada pelo usuário.

| Passo | Descrição | Referências |
|:--:|:--------------------------------------------------------------------------------------------------:|:-------------:|
| 1 | O usuário pressiona a aba “Alterar Senha” |  |
| 2 | O sistema abre a página para alterar senha |  |
| 3 | O usuário informa os seguintes dados: 1. Senha Atual = Senha atualmente cadastrada, 2. Nova Senha = Nova senha que o usuário deseja cadastrar, 3. Confirmação de Senha = Repetição da nova senha informada |  |
| 4 | O usuário aperta o botão “Alterar” | [FA02] |
| 5 | O sistema verifica se as informações digitadas estão correspondentes | [FE03] |
| 6 | O sistema apresenta a mensagem “Informações Salvas com Sucesso!” |  |
| 7 | Este fluxo alternativo é finalizado e volta-se para o passo 2 do Fluxo Principal |  |

> **FA02 - O usuário pressiona o botão Cancelar**

> Neste fluxo alternativo o sistema voltará para a operação anteriormente solicitada.

| Passo | Descrição | Referências |
|:--:|:--------------------------------------------------------------------------------------------------:|:-------------:|
| 1 | O usuário pressiona a botão “Cancelar” |  |
| 2 | O sistema exibe a mensagem “Deseja realmente efetuar o cancelamento da operação?” |  |
| 3 | O usuário pressiona o botão “Sim” | [FE04] |
| 4 | O sistema retorna para a operação anterior |  |
| 5 | Fim deste Fluxo Alternativo | |

### Fluxos de Exceção

| ID | Enunciado | Detalhamento |
|:----:|:--------------------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| FE01 | O sistema não abre a página contendo as informações pessoais do usuário | No passo 2 do fluxo principal, o sistema verifica que não é possível abrir à página e exibe uma mensagem informando o fato ao usuário. O sistema retoma ao passo 1. |
| FE02 | O sistema não salva as informações fornecidas pelo usuário | No passo 5 do fluxo principal, o sistema verifica não é possível salvar as informações fornecidas pelo usuário e exibe a mensagem “Desculpe-nos! Um erro interno não permitiu salvar suas informações. Tente novamente mais tarde. Obrigado!” ao usuário. O sistema retoma ao passo 1. |
| FE03 | O sistema verifica que as informações fornecidas pelo usuário são inconsistentes | No passo 5 do fluxo alternativo 01 [FA01], o sistema verifica que um dos campos preenchidos não correspondem às informações cadastradas no sistema e/ou que a senha nova informada não corresponde a sua confirmação de senha digitada e exibe uma mensagem informando o fato ao usuário. O sistema retoma ao passo 2 do mesmo fluxo. |
| FE04 | O usuário pressiona o botão “Não” | No passo 3 do fluxo alternativo 02 [FA02], o usuário pressiona o botão “Não”, o sistema cancela a operação e exibe uma mensagem informando o fato ao usuário. O sistema retoma ao passo 4 do fluxo principal. |

### Regras de Negócio

| ID | Descrição | Passo do Fluxo Associado |
|:----:|:---------:|--------------------------|
| RN02 | O usuário não pode alterar seu nome de usuário | Passo 3 do Fluxo Principal |
| RN03 | Campos que podem ser alterados pelo usuário | Passo 3 do Fluxo Principal |


### Pré-Condições

* Para iniciar este caso de uso, o usuário deve estar logado no sistema.

### Pós-Condições

* Após alterar a senha, nos próximos _logins_ que o usuário fizer, a nova senha cadastrada deve ser utilizada para entrar no sistema.

### Ponto de Extensão

Sem extensões.

<!---
---------------------------------------------------------------------------UC-03
-->
## UC–03: Cadastrar na Aplicação

### Descrição

Este caso de uso permite um visitante (um usuário ainda não cadastrado no sistema) efetuar seu cadastrado para utilização das funcionalidades da aplicação.

### Atores

| Tipo           | Nome                   |
|----------------|------------------------|
| Ator Principal | Usuário NÃO Cadastrado |

### Fluxo Principal

Este caso de uso é iniciado quando o Usuário entra na página _web_ do **EqLibra** e pressiona o botão “Registrar no Sistema”.

| Passo | Descrição | Referências |
|:--:|:--------------------------------------------------------------------------------------------------:|:-------------:|
| 1 | O sistema abre a página para efetuar o cadastrado na aplicação |  |
| 2 | O sistema solicita ao visitante as informações necessárias para o cadastro | [RN04] |
| 3 | O visitante da aplicação informa os dados solicitados |  |
| 4 | O visitante da aplicação pressiona o botão “Concluir Cadastro” | [FA01] |
| 5 | O sistema valida as informações | [FA02] |
| 6 | O sistema exibe a mensagem “Cadastro efetuado com sucesso” |  |
| 7 | O caso de uso é encerrado |  |

### Fluxos Alternativos

> **FA01 - O usuário pressiona o botão Cancelar**

> Neste fluxo alternativo o sistema voltará para a operação anteriormente solicitada.

| Passo | Descrição | Referências |
|:--:|:--------------------------------------------------------------------------------------------------:|:-------------:|
| 1 | O usuário pressiona a botão “Cancelar” |  |
| 2 | O sistema exibe a mensagem “Deseja realmente efetuar o cancelamento da operação?”; |  |
| 3 | O usuário pressiona o botão “Sim” | [FE01] |
| 4 | O sistema retorna para a operação anterior |  |
| 5 | Fim deste Fluxo Alternativo |  |

> **FA02 - As informações fornecidas são invalidas**

> Neste fluxo alternativo o sistema verifica que as informações fornecidas não são autenticas para o cadastro e então informa ao usuário.

| Passo | Descrição | Referências |
|:--:|:--------------------------------------------------------------------------------------------------:|:-------------:|
| 1 | O sistema verifica que uma ou mais das informações fornecidas estão incoerentes |  |
| 2 | O sistema não efetua o cadastro |  |
| 3 | O sistema exibe a mensagem “O(s) campo(s) X preenchido(s) de forma incorreta!” |  |
| 4 | O usuário retoma o preenchimento dos campos incorretos |  |
| 5 | Fim deste Fluxo Alternativo | |

### Fluxos de Exceção

| ID | Enunciado | Detalhamento |
|:----:|:--------------------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| FE01 | O usuário pressiona o botão “Não” | No passo 3 do fluxo alternativo 01 [FA01], o usuário pressiona o botão “Não”, o sistema cancela a operação e exibe uma mensagem informando o fato ao usuário. O sistema retoma ao passo 4 do fluxo principal. |

### Regras de Negócio

| ID | Descrição | Passo do Fluxo Associado |
|:----:|:---------:|--------------------------|
| RN04 | Campos a serem preenchidos pelo usuário durante o cadastro | Passo 2 do Fluxo Principal |


### Pré-Condições

* Sem pré-condição relacionado ao caso de uso.

### Pós-Condições

* Logo após efetuar o cadastro, se bem sucedido, o sistema já deve logar automaticamente no sistema com os dados do usuário.

### Ponto de Extensão

Sem extensões.

<!---
---------------------------------------------------------------------------UC-04
-->
## UC–04: Visualizar Dicas Financeiras

### Descrição

Este caso de uso permite ao visitante da aplicação e também ao usuário já cadastrado na aplicação visualizar dicas financeiras. Para tanto, não é necessário logado no sistema.

### Atores

| Tipo           | Nome                   |
|----------------|------------------------|
| Ator Principal | Usuário NÃO Cadastrado |
| Ator Principal | Usuário Cadastrado |

### Fluxo Principal

Este caso de uso é iniciado quando o visitante da aplicação ou usuário já cadastrado pressiona a aba dicas financeiras. 

| Passo | Descrição | Referências |
|:--:|:--------------------------------------------------------------------------------------------------:|:-------------:|
| 1 | O sistema abre a página de dicas financeiras |  |
| 2 | O usuário pressiona a aba investimentos imobiliários |  |
| 3 | O sistema exibe investimentos imobiliários |  |
| 4 | O caso de uso é encerrado |  |

### Fluxos Alternativos

Não há fluxos alternativos.

### Fluxos de Exceção

Não há fluxos de Exceção.

### Regras de Negócio

Não há regras de negócio.

### Pré-Condições

* Sem pré-condição relacionado ao caso de uso.

### Pós-Condições

* Sem pós-condição relacionado ao caso de uso.

### Ponto de Extensão

Sem extensões.

<!---
---------------------------------------------------------------------------UC-05
-->
## UC–05: Registrar Receitas/Despesas

### Descrição

Este caso de uso permite um usuário da aplicação (um usuário já cadastrado no sistema) registrar suas receitas e despesas. Para tanto, é necessário que o usuário esteja _logado_ no sistema.

### Atores

| Tipo           | Nome               |
|----------------|--------------------|
| Ator Principal | Usuário Cadastrado |

### Fluxo Principal

Este caso de uso é iniciado quando o Usuário entra na página _web_ do **EqLibra** e pressiona o botão “Registrar R / D”.

| Passo | Descrição | Referências |
|:--:|:--------------------------------------------------------------------------------------------------:|:-------------:|
| 1 | O sistema apresenta a tela para cadastro de Receitas e Despesas |  |
| 2 | O usuário seleciona a aba “Receita” do menu de registro | [FA01] |
| 3 | O sistema apresenta as informações a serem preenchidas | [RN05] |
| 4 | O usuário preenche os campos |  |
| 5 | O sistema verifica o preenchimento dos campos obrigatórios | [FA03] |
| 6 | O usuário pressiona o botão “Cadastrar Receita” | [FA02] |
| 7 | O sistema verifica as informações fornecidas |  |
| 8 | O sistema exibe a mensagem “Receita Cadastrada com Sucesso!” |  |
| 9 | O sistema retorna a página inicial do registro de R / D |  |
| 10 | O caso de uso é encerrado |  |

### Fluxos Alternativos

> **FA01 - O usuário pressiona o botão Despesa**

> Neste fluxo alternativo o usuário deseja cadastrar uma Despesa, para tanto, o sistema direciona o usuário para o formulário de registro de despesas.

| Passo | Descrição | Referências |
|:--:|:--------------------------------------------------------------------------------------------------:|:-------------:|
| 1 | O usuário pressiona a aba “Despesa” |  |
| 2 | O sistema apresenta as informações a serem preenchidas | [RN06] |
| 3 | O usuário preenche os campos |  |
| 4 | O sistema verifica o preenchimento dos campos obrigatórios | [FA03] |
| 5 | O usuário pressiona o botão “Cadastrar Despesa” | [FA02] |
| 6 | O sistema verifica as informações fornecidas |  |
| 7 | O sistema exibe a mensagem “Despesa Cadastrada com Sucesso!” |  |
| 8 | O sistema retorna a página inicial do registro de R / D |  |
| 9 | O caso de uso é encerrado |  |


> **FA02 - O usuário pressiona o botão Cancelar**

> Neste fluxo alternativo o sistema voltará para a operação anteriormente solicitada.

| Passo | Descrição | Referências |
|:--:|:--------------------------------------------------------------------------------------------------:|:-------------:|
| 1 | O usuário pressiona a botão “Cancelar” |  |
| 2 | O sistema exibe a mensagem “Deseja realmente efetuar o cancelamento da operação?” |  |
| 3 | O usuário pressiona o botão “Sim” | [FE02] |
| 4 | O sistema retorna para a operação anterior |  |
| 5 | Fim deste Fluxo Alternativo | |


> **FA03 - As informações fornecidas são invalidas**

> Neste fluxo alternativo o sistema verifica que as informações fornecidas não são autenticas para o cadastro e então informa ao usuário.

| Passo | Descrição | Referências |
|:--:|:--------------------------------------------------------------------------------------------------:|:-------------:|
| 1 | O sistema verifica que uma ou mais das informações fornecidas estão incoerentes |  |
| 2 | O sistema não efetua o registro |  |
| 3 | O sistema exibe a mensagem “O(s) campo(s) X preenchido(s) de forma incorreta!” |  |
| 4 | O usuário retoma o preenchimento dos campos incorretos |  |
| 5 | Fim deste Fluxo Alternativo | |

### Fluxos de Exceção

| ID | Enunciado | Detalhamento |
|:----:|:--------------------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| FE01 | O usuário pressiona o botão “Não” | No passo 3 do fluxo alternativo 02 [FA02], o usuário pressiona o botão “Não”, o sistema cancela a operação e exibe uma mensagem informando o fato ao usuário. O sistema retoma ao passo 6 do fluxo principal ou 5 do fluxo alternativo 01 [FA01] a depender de onde ocorreu a exceção. |

### Regras de Negócio

| ID | Descrição | Passo do Fluxo Associado |
|:----:|:---------:|--------------------------|
| RN05 | Campos a serem preenchidos pelo usuário durante o registro de Receitas | Passo 3 do Fluxo Principal |
| RN06 | Campos a serem preenchidos pelo usuário durante o registro de Despesas | Passo 2 do [FA01] |


### Pré-Condições

* Para iniciar este caso de uso, o usuário deve estar logado no sistema.

### Pós-Condições

* A receita ou despesa cadastrada deve ser exibida na tela inicial ao ser cadastrada.

### Ponto de Extensão

Sem extensões.

<!---
---------------------------------------------------------------------------UC-06
-->
## UC–06: Manter Categorias de Lançamento

### Descrição

Este caso de uso permite um usuário da aplicação (um usuário já cadastrado no sistema) gerenciar suas categorias de Lançamento, isto é, o usuário poderá incluir uma nova categoria, alterar e/ou remover. Ele também poderá visualizar todas as categorias no qual foram registradas. Para tanto, é necessário que o usuário esteja logado no sistema.

> Este caso de uso será especificado e detalhado durante as próximas iterações.

<!---
---------------------------------------------------------------------------UC-07
-->
## UC–07: Manter Débitos

### Descrição

Este caso de uso permite um usuário da aplicação (um usuário já cadastrado no sistema) manipular seus débitos, isto é, o usuário poderá incluir um novo débito, alterar um débito já existente e/ou exclui-lo. Para tanto, é necessário que o usuário esteja logado no sistema.

> Este caso de uso será especificado e detalhado durante as próximas iterações.

<!---
---------------------------------------------------------------------------UC-08
-->
## UC–08: Efetuar Consultas Gerais

### Descrição

Este caso de uso permite ao usuário do sistema (usuário já cadastrado na aplicação) efetuar uma consulta de receitas e despesas cadastradas, contados registrados e débitos a serem pagos. Para tanto, o usuário deve estar _logado_ no sistema.

### Atores

| Tipo           | Nome               |
|----------------|--------------------|
| Ator Principal | Usuário Cadastrado |

### Fluxo Principal

Este caso de uso é iniciado quando o Usuário cadastrado entra na página do sistema e pressiona o botão “Consultar”.

| Passo | Descrição | Referências |
|:--:|:--------------------------------------------------------------------------------------------------:|:-------------:|
| 1 | O sistema apresenta a tela de consultas |  |
| 2 | O usuário seleciona uma das seguintes abas: 1. Receitas e Despesas; 2. Contatos; 3. Débitos | [FA01] [FA02] |
| 3 | O usuário seleciona a aba Receitas e Despesas |  |
| 4 | O sistema exibe as informações necessárias para efetuar a consulta | [RN07] |
| 5 | O usuário informa os dados solicitados |  |
| 6 | O usuário pressiona o botão “Consultar” | [FA03] |
| 7 | O sistema valida as informações preenchidas pelo usuário | [FA04] |
| 8 | O sistema apresenta as informações pesquisadas | [FE02] |
| 9 | O caso de uso é encerrado |  |

### Fluxos Alternativos

> **FA01 - Contatos**

> Neste fluxo alternativo o usuário poderá efetuar uma consulta em seus contados cadastrados.

| Passo | Descrição | Referências |
|:--:|:--------------------------------------------------------------------------------------------------:|:-------------:|
| 1 | O usuário seleciona a aba Contatos |  |
| 2 | O sistema exibe as informações necessárias para efetuar a consulta | [RN08] |
| 3 | O usuário informa os dados solicitados |  |
| 4 | O usuário pressiona o botão “Consultar” | [FA03] |
| 5 | O sistema valida as informações preenchidas pelo usuário | [FA04] |
| 6 | O sistema apresenta as informações pesquisadas | [FE02] |
| 7 | O caso de uso é encerado |  |


> **FA02 - Débitos**

> Neste fluxo alternativo o usuário poderá efetuar uma consulta em seus débitos cadastrados.

| Passo | Descrição | Referências |
|:--:|:--------------------------------------------------------------------------------------------------:|:-------------:|
| 1 | O usuário seleciona a aba Débitos |  |
| 2 | O sistema exibe as informações necessárias para efetuar a consulta | [RN09] |
| 3 | O usuário informa os dados solicitados |  |
| 4 | O usuário pressiona o botão “Consultar” | [FA03] |
| 5 | O sistema valida as informações preenchidas pelo usuário | [FA04] |
| 6 | O sistema apresenta as informações pesquisadas | [FA02] |
| 7 | O caso de uso é encerrado |  |


> **FA03 - O usuário pressiona o botão Cancelar**

> Neste fluxo alternativo o sistema voltará para a operação anteriormente solicitada.

| Passo | Descrição | Referências |
|:--:|:--------------------------------------------------------------------------------------------------:|:-------------:|
| 1 | O usuário pressiona a botão “Cancelar” |  |
| 2 | O sistema exibe a mensagem “Deseja realmente efetuar o cancelamento da operação?” |  |
| 3 | O usuário pressiona o botão “Sim” | [FE01] |
| 4 | O sistema retorna para a operação anterior |  |
| 5 | Fim deste Fluxo Alternativo | |


> **FA04 - As informações fornecidas são invalidas**

> Neste fluxo alternativo o sistema verifica que as informações fornecidas não são autenticas para o cadastro e então informa ao usuário.

| Passo | Descrição | Referências |
|:--:|:--------------------------------------------------------------------------------------------------:|:-------------:|
| 1 | O sistema verifica que uma ou mais das informações fornecidas estão incoerentes |  |
| 2 | O sistema não efetua a operação |  |
| 3 | O sistema exibe a mensagem “O(s) campo(s) X preenchido(s) de forma incorreta!” |  |
| 4 | O usuário retoma o preenchimento dos campos incorretos |  |
| 5 | Fim deste Fluxo Alternativo | |


### Fluxos de Exceção

| ID | Enunciado | Detalhamento |
|:----:|:--------------------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| FE01 | O usuário pressiona o botão “Não” | No passo 3 do fluxo alternativo 03 [FA03], o usuário pressiona o botão “Não”, o sistema cancela a operação e exibe uma mensagem informando o fato ao usuário. O sistema retoma ao passo 5 do fluxo principal ou 3 do fluxo alternativo 01 [FA01] e 02 [FA02] a depender de onde ocorreu a exceção. |
| FE02 | Informações não encontrada | No passo 8 do fluxo principal e 6 dos fluxos alternativos 01 [FA01] e 02 [FA02], o sistema verifica que não houve resultados de consultas e então exibe uma mensagem informando o fato ao usuário. O sistema retoma ao passo 1 do fluxo principal em todas as exceções. |

### Regras de Negócio

| ID | Descrição | Passo do Fluxo Associado |
|:----:|:---------:|--------------------------|
| RN07 | Campos a serem preenchidos pelo usuário durante a consulta de Receitas e Despesas | Passo 4 do Fluxo Principal |
| RN08 | Campos a serem preenchidos pelo usuário durante a consulta de Contatos | Passo 2 do [FA01] |
| RN09 | Campos a serem preenchidos pelo usuário durante a consulta de Débitos | Passo 2 do [FA02] |


### Pré-Condições

* Para iniciar este caso de uso, o usuário deve estar logado no sistema.

### Pós-Condições

* Sem pós-condições relacionadas ao caso de uso.

### Ponto de Extensão

Sem extensões.

<!---
---------------------------------------------------------------------------UC-09
-->
## UC–09: Realizar Simulação de Aquisição

### Descrição

Este caso de uso permite ao usuário do sistema (usuário já cadastrado na aplicação) realizar uma simulação de aquisição de um veículo ou imóvel. Para tanto, o usuário deve estar logado no sistema.

> Este caso de uso será especificado e detalhado durante as próximas iterações.

<!---
---------------------------------------------------------------------------UC-10
-->
## UC–10: Realizar Simulação de Investimento

### Descrição

Este caso de uso permite ao usuário do sistema (usuário já cadastrado na aplicação) realizar uma simulação de investimento financeiro de acordo com valores de juros variáveis. Para tanto, o usuário deve estar logado no sistema.

> Este caso de uso será especificado e detalhado durante as próximas iterações.

<!---
---------------------------------------------------------------------------UC-11
-->
## UC–11: Manter Usuários do Sistema

### Descrição

Este caso de uso permite ao administrador gerenciar os usuários do sistema, isto é, ele poderá incluir novos contatos, alterar dados de _login_ do usuário e excluir um usuário do sistema. No entanto, existem regras associadas a esse gerenciamento. Para efetuar as operações, o administrador deve estar _logado_ no sistema. 

### Atores

| Tipo           | Nome                     |
|----------------|--------------------------|
| Ator Principal | Administrador do Sistema |

### Fluxo Principal

Este caso de uso é iniciado quando o Administrador entra na página administrativa do sistema.

| Passo | Descrição | Referências |
|:--:|:--------------------------------------------------------------------------------------------------:|:-------------:|
| 1 | O sistema solicita o usuário e a senha |  |
| 2 | O administrador informa os dados solicitados |  |
| 3 | O sistema autoriza a entrada do administrador na página de configurações administrativas | [FE01] |
| 4 | O sistema exibe ao administrador as seguintes abas: 1. Incluir Novo Usuário; 2. Alterar dados de Usuário; 3. Excluir Usuário | [FA01] [FA02] |
| 5 | O usuário seleciona a aba Incluir novo Usuário |  |
| 6 | O sistema exibe as informações necessárias para cadastro | [RN10] |
| 7 | O administrador informa os dados solicitados |  |
| 8 | O administrador pressiona o botão “Efetuar Inclusão” | [FA03] |
| 9 | O sistema valida as informações preenchidas pelo administrador | [FA04] |
| 10 | O sistema apresenta a mensagem “Usuário Cadastrado com Sucesso!” |  |
| 11 | O caso de uso é encerrado |  |

### Fluxos Alternativos

> **FA01 - Alterar dados de Usuário**

> Neste fluxo alternativo o administrador pode alterar as informações de login de um usuário, para tanto o administrador do sistema deve saber qual o nome de usuário que deseja fazer as alterações.

| Passo | Descrição | Referências |
|:--:|:--------------------------------------------------------------------------------------------------:|:-------------:|
| 1 | O usuário seleciona a aba Alterar dados de Usuário |  |
| 2 | O sistema exibe as informações para alteração dos dados do usuário | [RN11] |
| 3 | O administrador altera as informações necessárias |  |
| 4 | O administrador pressiona o botão “Efetuar Alteração” | [FA03] |
| 5 | O sistema valida as informações preenchidas pelo administrador | [FA04] |
| 6 | O sistema apresenta a mensagem “Usuário Alterado com Sucesso!” |  |
| 7 | O caso de uso é encerrado |  |


> **FA02 - Excluir Usuário**

> Neste fluxo alternativo o administrador pode excluir um usuário, para tanto o administrador do sistema deve saber qual o nome de usuário que deseja fazer as alterações.

| Passo | Descrição | Referências |
|:--:|:--------------------------------------------------------------------------------------------------:|:-------------:|
| 1 | O usuário seleciona a aba Excluir Usuário |  |
| 2 | O sistema exibe as informações necessárias para exclusão de um usuário | [RN12] |
| 3 | O administrador fornece as informações necessárias |  |
| 4 | O administrador pressiona o botão “Efetuar Exclusão” | [FA03] |
| 5 | O sistema valida as informações preenchidas pelo administrador | [FA04] |
| 6 | O sistema apresenta a mensagem “Usuário Excluído com Sucesso!” |  |
| 7 | O caso de uso é encerrado |  |


> **FA03 - O administrador pressiona o botão Cancelar**

> Neste fluxo alternativo o sistema voltará para a operação anteriormente solicitada.

| Passo | Descrição | Referências |
|:--:|:--------------------------------------------------------------------------------------------------:|:-------------:|
| 1 | O administrador pressiona a botão “Cancelar” |  |
| 2 | O sistema exibe a mensagem “Deseja realmente efetuar o cancelamento da operação?” |  |
| 3 | O administrador pressiona o botão “Sim” | [FE02] |
| 4 | O sistema retorna para a operação anterior |  |
| 5 | Fim deste Fluxo Alternativo | |


> **FA04 - As informações fornecidas são invalidas**

> Neste fluxo alternativo o sistema verifica que as informações fornecidas não são autenticas para o cadastro e então informa ao usuário.

| Passo | Descrição | Referências |
|:--:|:--------------------------------------------------------------------------------------------------:|:-------------:|
| 1 | O sistema verifica que uma ou mais das informações fornecidas estão incoerentes |  |
| 2 | O sistema não efetua a operação |  |
| 3 | O sistema exibe a mensagem “O(s) campo(s) X preenchido(s) de forma incorreta!” |  |
| 4 | O administrador retoma o preenchimento dos campos incorretos |  |
| 5 | Fim deste Fluxo Alternativo | |


### Fluxos de Exceção

| ID | Enunciado | Detalhamento |
|:----:|:--------------------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| FE01 | Usuário ou Senha inválido | No passo 3 do fluxo principal, o sistema verifica que o usuário ou senha informado está incorreto e exibe uma mensagem de erro ao administrador.  O sistema retoma ao passo 1. |
| FE02 | O administrador pressiona o botão “Não” | No passo 3 do fluxo alternativo 03 [FA03], o administrador pressiona o botão “Não”, o sistema cancela a operação e exibe uma mensagem informando o fato ao administrador. O sistema retoma ao passo 7 do fluxo principal ou 3 do fluxo alternativo 01 [FA01] e 02 [FA02] a depender de onde ocorreu a exceção. |

### Regras de Negócio

| ID | Descrição | Passo do Fluxo Associado |
|:----:|:---------:|--------------------------|
| RN10 | Campos a serem preenchidos pelo administrador durante o cadastro | Passo 6 do Fluxo Principal |
| RN11 | Campos no qual o administrador tem visibilidade e pode alterar | Passo 2 do [FA01] |
| RN12 | Necessários para exclusão de um usuário | Passo 2 do [FA02] |


### Pré-Condições

* Para iniciar este caso de uso, o usuário deve estar logado no sistema.

### Pós-Condições

* Após a inclusão de um novo usuário, o novo usuário já poderá de imediato efetuar seu login.
* Após efetuar as alterações de dados de um usuário, as informações alteradas deverão estar visíveis ao usuário no qual sofreu a alteração.

### Ponto de Extensão

Sem extensões.