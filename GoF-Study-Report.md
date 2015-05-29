> _We write the artifacts in brazilian portuguese language. If you want a feedback about this artifact, feel free to ask! We'll take an effort to bring an abstract to you ;)_

# Relato de Estudo do GoF

## Estudo Preliminar do Projeto

Tal estudo foi realizado como proposta de análise de problemas existentes no tocante à criação, estruturação e comportamento dos objetos no sistema. Dessa maneira, procurou-se aplicar os conceitos dos padrões de projeto GoF especialmente nas partes do sistema que mais precisavam de aumento de maturidade, que no caso, era o contexto de Simulação de Investimentos.

## Aplicando Padrões GoF

Primeiramente, é importante ressaltar que os padrões de projeto GoF são caracterizados como uma solução consolidada para problemas recorrentes no desenvolvimento e manutenção de software orientado a objetos.

Assim, os padrões GoF são subdivididos em três grandes categorias. A seguir, será possível contemplar cada um dessas categorias, bem como uma breve descrição à respeito de cada uma.

* **Padrões de Criação:** Normalmente, em um sistema orientado a objetos, é necessário ter controle e entendimento pleno do quesito de criação de objetos. Nesse sentido, é importante definir qual a classe concreta que será melhor responsável por criar um determinado objeto e também, como um objeto irá interagir com os demais objetos do sistema.

* **Padrões Estruturais:** É importante considerar o nível de dependências ao promover interações entre os objetos de uma sistema. Os padrões de projeto estruturais buscam a diminuição do acoplamento entre os objetos de um sistema orientado a objetos, favorecendo a baixa de complexidade das eventuais alterações que podem se fazer necessárias no sistema.

* **Padrões Comportamentais:** Estes padrões estão atrelados às alterações no nível do comportamento dos objetos. Nesse âmbito, favorecem a utilização de vários algoritmos diferentes quando há necessidade de melhor adequação para um dado contexto.

Para o EqLibra, foi necessário planejar e refletir em quais algoritmos seriam utilizados para o contexto da Simulação de Investimentos. Assim, foram abstraídos dois módulos principais do contexto da engenharia econômica para a promoção da simulação dos investimentos, sendo eles: Matemática Financeira e Análise de Retorno de Investimento.

No contexto da matemática financeira, foram consideradas as simulações inerentes às projeções futuras, sendo o cálculo do FV (Future Value - Valor Futuro), bem como o cálculo do PV (Present Value - Valor Presente) que caracteriza-se como base para projeção de um determinado valor no futuro a partir da abstração de um fluxo de caixa de finanças pessoais.

Considerando todos os aspectos supracitados, foi concebida uma hierarquia de classes para possibilitar a implementação dos algoritmos de simulação inerentes ao módulo de matemática financeira. O módulo de análise de retorno de investimento, que considera os cálculos de PayBack e TIR (Taxa Interna de Retorno) ainda não foram implementados, mas uma estrutura já foi construída de modo a facilitar a implementação deste módulo. Para melhor visualizar as explicações, consulte o diagrama de classes atual do EqLibra, que possui a modelagem dos padrões GoF aqui citados.

Ainda considerando a perspectiva da simulação de investimentos no âmbito da matemática financeira, três classes foram concebidas:

* **SimulationAbstractStrategy:** Classe responsável pelo direcionamento do módulo de engenharia econômica que será utilizado por meio do método "calculate_investment". Adicionalmente, possui duas assinaturas de métodos abstratos que são utilizados pelas classes filhas da hierarquia, sendo os métodos "calculate_steps" e "validate_result". O método "calculate_steps" será responsável pelo cálculo passo a passo de uma simulação, guardando os resultados intermediários em uma lista. O método "validate_result", por sua vez, é responsável por calcular o valor da simulação de forma direta e assim, comparando com o último valor armazenado na lista de valores intermediários construída pelo método "calculate_steps".

* **PresentValueStrategy:** Subclasse de SimulationAbstractStrategy. Implementa o comportamento particular para o cálculo do valor presente a partir das variáveis envolvidas.

* **FutureValueStrategy:** Subclasse de SimulationAbstractStrategy. Implementa o comportamento particular para o cálculo do valor futuro a partir das variáveis envolvidas.

Assim, por meio dessa hierarquia, é possível contemplar o padrão de projeto GoF Strategy, pelo fato de haver formalização de algoritmos para um determinado contexto na hierarquia e também, é possível contemplar o padrão GoF Template Method, visto que há uma ordem de passos a serem realizados na resolução do problema, contudo, há possibilidade dos passos serem realizados de forma diferentes de acordo com a situação.