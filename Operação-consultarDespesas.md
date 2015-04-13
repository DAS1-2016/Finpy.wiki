### Dados da Operação

* **Nome**: consultarDespesas 
* **Parâmetros**: (periodicidade: Periodicidade, dataLancamento: Date, descricao: String, valor: float, fonte: String)

### Referências Cruzadas

1. Caso de Uso 05: [Manter Receitas/Despesas](UC-05)

### Pré-Condições

* Um usuário apto a utilizar o sistema já foi identificado, tendo efetuado o login e acessado a página de listagem de despesas.

### Pós-Condições

* A listagem das despesas foi exibida ao usuário corrente, ordenadas por meio do atributo dataLancamento das instâncias de Despesa.