### Dados da Operação

* **Nome**: registrarReceita 
* **Parâmetros**: (periodicidade: Periodicidade, dataLancamento: Date, descricao: String, valor: float, fonte: String)

### Referências Cruzadas

1. Caso de Uso 05: [Manter Receitas/Despesas](UC-05)

### Pré-Condições

* Um usuário apto a utilizar o sistema já foi identificado, tendo efetuado o login e acessado a página de registro de receitas.

### Pós-Condições

* Foi criada uma instância receita de Receita.
* receita foi associada com o usuário corrente.
* receita.periodicidade tornou-se a periodicidade associada à receita.
* receita.dataLancamento tornou-se a data do registro da receita no sistema.
* receita.descricao tornou-se o detalhamento da receita.
* receita.valor tornou-se o capital que representa a receita.
* receita.fonte tornou-se a organização ou pessoa física que forneceu a receita.
