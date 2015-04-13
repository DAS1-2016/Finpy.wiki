### Dados da Operação

* **Nome**: alterarDadosReceita 
* **Parâmetros**: (codigoReceita: int)

### Referências Cruzadas

1. Caso de Uso 05: [Manter Receitas/Despesas](UC-05)

### Pré-Condições

* Um usuário apto a utilizar o sistema já foi identificado, tendo efetuado o login, acessado a página de listagem de receitas e selecionado uma receita vinculada ao seu perfil.

### Pós-Condições

* Qualquer um dos atributos da receita vinculada ao usuário corrente foram atualizados (periodicidade, dataLancamento, descricao, valor, fonte).