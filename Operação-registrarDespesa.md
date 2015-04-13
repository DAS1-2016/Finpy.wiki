### Dados da Operação

* **Nome**: registrarDespesa 
* **Parâmetros**: (periodicidade: Periodicidade, dataLancamento: Date, descricao: String, valor: float, fonte: String)

### Referências Cruzadas

1. Caso de Uso 05: [Manter Receitas/Despesas](UC-05)

### Pré-Condições

* Um usuário apto a utilizar o sistema já foi identificado, tendo efetuado o login e acessado a página de registro de despesas.

### Pós-Condições

* Foi criada uma instância despesa de Despesa.
* despesa foi associada com o usuário corrente.
* despesa.periodicidade tornou-se a periodicidade associada à despesa.
* despesa.dataLancamento tornou-se a data do registro da despesa no sistema.
* despesa.descricao tornou-se o detalhamento da despesa.
* despesa.valor tornou-se o capital que representa a despesa.
* despesa.fonte tornou-se o detalhamento da organização ou pessoa física que recebeu o valor relacionado à despesa.
