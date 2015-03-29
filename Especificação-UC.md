# Especificação de Casos de Uso

## Caso de Uso: UC – 01: Efetuar Login
***

**Descrição:** Este caso de uso permite um usuário da aplicação (um usuário já cadastrado no sistema) realizar o login no sistema da aplicação. Para tanto, não é necessário que o usuário tenha em mão o nome do usuário cadastrado e sua senha pessoal.

**Ator Principal:** Usuário Cadastrado

**Fluxo Principal:**

Este caso de uso é iniciado quando o Usuário entra na página web do NOMEDOSISTEMA.

1.	O usuário informa ao campo “Nome do Usuário” seu nome de usuário cadastrado; 
2.	O usuário informa ao campo “Senha” sua senha pessoa; [RE01]
3.	O usuário aperta o botão “Entrar”; [FE01] [FE02]
4.	O sistema verifica se o nome do usuário e a senha inserida correspondem ao cadastrado pelo usuário; [FE03]
5.	O sistema apresenta a mensagem “Login efetuado com Sucesso!”;
6.	O sistema abre a tela inicial;
7.	O caso de uso é encerrado. 
 
**Fluxo Exceção:**

_FE01. O usuário não preencheu o campo “Nome do Usuário”_

No passo 3 do fluxo principal, o sistema verifica que o campo “Nome do Usuário” não foi preenchido e exibe uma mensagem informando o fato ao usuário. O sistema retoma ao passo 1.

_FE02. O usuário não preencheu o campo “Senha”_

No passo 3 do fluxo principal, o sistema verifica que o campo “Senha” não foi preenchido e exibe uma mensagem informando o fato ao usuário. O sistema retoma ao passo 1.

_FE03. O sistema verifica que os dados informados pelo usuário não correspondem ao cadastrado_

No passo 4 do fluxo principal, o sistema verifica que um dos campos preenchidos não correspondem às informações cadastradas no sistema e exibe uma mensagem informando o fato ao usuário. O sistema retoma ao passo 1.

**Requisito Especial:**

_RE01. Caracter especial de Exibição_
O campo senha, ao ser digitado qualquer informação, não deve aparecer o que foi digitado, mas sim “*” no lugar dos caracteres informados.

**Condições:**

_Pré-Condição_

Sem pré-condição relacionado ao caso de uso.

_Pós-Condição_

* Após efetuar o login, o sistema deve guardar a sessão do usuário até que ele pressione o botão “Sair do Sistema” ou feche a navegador / aba.
* Após efetuar o login, o sistema deve permitir ao usuário cadastrado efetuar todas as demais opções restritas a ele. 

**Ponto de Extensão:**

Sem extensões.


## Caso de Uso: UC – 02: Registrar Dados Pessoais
***

**Descrição:** Este caso de uso permite um usuário da aplicação (um usuário já cadastrado no sistema) gerenciar suas informações salvas no sistema, isto é, ele pode incluir novos dados, alterar dados já informados e excluir informações que não desejar manter salvas. Para tanto, é necessário que o usuário esteja logado no sistema.

**Ator Principal:** Usuário Cadastrado

**Fluxo Principal:**
Este caso de uso é iniciado quando o Usuário entra na página web do NOMEDOSISTEMA após estar logado.

1.	O usuário pressiona o botão do menu principal “Dados Pessoais”;

2.	O sistema abre a página contendo as informações pessoais já cadastradas pelo usuário; [FE01]
3.	O usuário adiciona novas informações e/ou altera as informações já cadastradas no sistema; [FA01] [RE01] [RE02]
4.	O usuário pressiona o botão “Salvar”; [FA02]
5.	O sistema salva as informações novas fornecidas e/ou alteradas; [FE02]
6.	O sistema apresenta a mensagem “Informações Salvas com Sucesso!”;
7.	O sistema abre a tela inicial;
8.	O caso de uso é encerrado.

**Fluxo Alternativo:**
_FA01. O usuário deseja alterar sua senha_
Neste fluxo alternativo o sistema irá alterar a senha cadastrada pelo usuário.
1.	O usuário pressiona a aba “Alterar Senha”;
2.	O sistema abre a página para alterar senha;
3.	O usuário informa os seguintes dados:
I.	Senha Atual: Senha atualmente cadastrada;
II.	Nova Senha: Nova senha que o usuário deseja cadastrar;
III.	Confirmação de Senha: Repetição da nova senha informada;
4.	O usuário aperta o botão “Cadastrar”; [FA02]
5.	O sistema verifica se as informações digitadas estão correspondentes; [FE03]
6.	O sistema apresenta a mensagem “Informações Salvas com Sucesso!”;
7.	Este fluxo alternativo é finalizado e volta-se para o passo 2 do Fluxo Principal;

_FA02. O usuário pressiona o botão Cancelar_
Neste fluxo alternativo o sistema voltará para a operação anteriormente solicitada.
1.	O usuário pressiona a botão “Cancelar”;
2.	O sistema exibe a mensagem “Deseja realmente efetuar o cancelamento da operação?”; 
3.	O usuário pressiona o botão “Sim”; [FE04]
4.	O sistema retorna para a operação anterior;
5.	Fim deste Fluxo Alternativo;


**Fluxo Exceção:**

_FE01. O sistema não abre a página contendo as informações pessoais do usuário_
No passo 2 do fluxo principal, o sistema verifica que não é possível abrir à página e exibe uma mensagem informando o fato ao usuário. O sistema retoma ao passo 1.

_FE02. O sistema não salva as informações fornecidas pelo usuário_
No passo 5 do fluxo principal, o sistema verifica não é possível salvar as informações fornecidas pelo usuário e exibe a mensagem “Desculpe-nos! Um erro interno não permitiu salvar suas informações. Tente novamente mais tarde. Obrigado!” ao usuário. O sistema retoma ao passo 1.

_FE03. O sistema verifica que as informações fornecidas pelo usuário são inconsistentes_
No passo 5 do fluxo alternativo 01 [FA01], o sistema verifica que um dos campos preenchidos não correspondem às informações cadastradas no sistema e/ou que a senha nova informada não corresponde a sua confirmação de senha digitada e exibe uma mensagem informando o fato ao usuário. O sistema retoma ao passo 2 do mesmo fluxo.

_FE04. O usuário pressiona o botão “Não”_
No passo 3 do fluxo alternativo 02 [FA02], o usuário pressiona o botão “Não”, o sistema cancela a operação e exibe uma mensagem informando o fato ao usuário. O sistema retoma ao passo 4 do fluxo principal.


**Requisito Especial:**

_RE01. O usuário não pode alterar seu nome de usuário_
O campo “Nome do Usuário” deve aparecer na tela de dados pessoas, mas não deve ser passível de alterações em hipótese alguma.

_RE02. Campos que podem ser alterados pelo usuário_

Campo	Formato	Exceção no Formato	Espaço Reservado	Alterável
Nome	Livre	Números e Caracteres Especiais	50 Caracteres	Sim
Sobrenome	Livre	Números e Caracteres Especiais	150 Caracteres	Sim
Nome do Usuário	Livre	-	20 Caracteres	Não
E-mail	xxxx@xxx.xxx(.br)	-	150 Caracteres	Sim
Senha	Livre	-	12 Caracteres	Sim
Confirmação de Senha	Livre	-	12 Caracteres	Sim
CPF	xxx.xxx.xxx-xx	Letras e Caracteres Especiais	11 Caracteres	Sim
Orgão expedidor	XX	Números e Caracteres Especiais	2 Caracteres
(Com Opções)	Sim
RG	Livre	Letras e Caracteres Especiais	15 Caracteres	Sim
Endereço	Livre	Caracteres Especiais	150 Caracteres	Sim
Profissão	Livre	Caracteres Especiais	50 Caracteres	Sim
Organização de Trabalho	Livre	Caracteres Especiais	150 Caracteres	Sim


**Condições:**

_Pré-Condição_

*	Para iniciar este caso de uso, o usuário deve estar logado no sistema.

_Pós-Condição_

*	Após alterar a senha, nos próximos login que o usuário fizer, a nova senha cadastrada deve ser utilizada para entrar no sistema.

**Ponto de Extensão:**

Sem extensões.
