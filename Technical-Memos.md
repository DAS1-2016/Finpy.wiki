> _We write the artifacts in brazilian portuguese language. If you want a feedback about this artifact, feel free to ask! We'll take an effort to bring an abstract to you ;)_

# Technical Memo Issues (TMI)

## TMI 01: Confiabilidade, Manutenibilidade - Cálculos Financeiros

### Sumário de Solução

Alinhar cálculos de simulações de investimento de forma a gerar menor esforço de manutenção e facilidade para manter as regras de negócio com validações do algoritmo.

### Fatores

* Desempenhar cálculos distintos de acordo com a requisição da página de simulações de investimento;
* Validar os cálculos com equações e algoritmos alternativos;
* Permitir alterações futuras no componente de cálculos de investimentos.

### Solução

Estabelecer um padrão entre os passos das equações de simulações de investimento através de um *Template* descrita em uma classe pai que pode ser abstraído nas classes filhas. Tal *Template* deve comportar *Adapters* em variações de tipos de equações de simulações de investimento, incluindo as equações que poderão ser geradas futuramente. Além disso, para cada equação uma *Strategy* deve ser considerada, referenciada por uma classe que interage com a classe pai do *Template*.

### Motivação

Há diversas equações acerca de simulações de investimento que podem satisfazer as necessidades dos clientes do *EqLibra*