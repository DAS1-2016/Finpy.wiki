> _We write the artifacts in brazilian portuguese language. If you want a feedback about this artifact, feel free to ask! We'll take an effort to bring an abstract to you ;)_

# Relato de Estudo do GRASP

## Estudo Preliminar do Projeto

Tal estudo foi realizado durante as iterações 03 e 04 do projeto, as duas primeiras iterações da fase de construção. Foi oportuno a realização do estudo preliminar para analisar alternativas de aplicações das características dos padrões [GRASP](Glossary%3A-%5BG%5D#grasp) apresentadas pela disciplina de Desenho de _Software_, alicerce motriz do projeto. Além disso, serve para validar se o projeto planejado durante a fase de elaboração estava coeso e se apresentava falhas.

### Identificação da Arquitetura

Por utilizamos o [framework](Glossary%3A-%5BF%5D#framework) [Django](Glossary%3A-%5BD%5D#django) que pauta sua arquitetura pelo padrão [MVT](Glossary%3A-%5BM%5D#mvt), a equipe do projeto realizou adaptações iniciais para promover a concordância com a arquitetura [MVC](Glossary%3A-%5BM%5D#mvc), sem ferir os princípios da arquitetura do framework.

Com isso, foi possível estabelecer, através do [models.py](https://github.com/KanJam/Finpy/blob/master/Finpy/models.py) a camada de modelo do sistema. Através do [forms.py](https://github.com/KanJam/Finpy/blob/master/Finpy/forms.py), [admin.py](https://github.com/KanJam/Finpy/blob/master/Finpy/admin.py), [urls.py](https://github.com/KanJam/Finpy/blob/master/Finpy/urls.py) e o próprio framework do Django foi possível estabelecer a camada de controle do sistema. Por fim, através do pacote [templates](https://github.com/KanJam/Finpy/tree/master/Finpy/templates) e [static](https://github.com/KanJam/Finpy/tree/master/Finpy/static) foi possível estabelecer a camada de visão do sistema.

A comunicação entre as camadas de modelo e controle e a comunicação entre as camadas de controle e visão não foram amplamentes desenhados, foram desenvolvidos de acordo com a crescente maturidade da equipe com a plataforma de desenvolvimento. Tal comunicação, por não ter sido realizado uma análise mais profunda dessas interações, assumiam trajetórias diferentes para cada desenvolvedor, e houve grandes dificuldades em mapear o fluxo de operações de um sistema que interagia entre as três camadas. Além disso, o acoplamento não era visível e, logo, não gerenciável, o que poderia tornar a escalabilidade do sistema volátil.

Dentro da camada de modelo, a interação entre as classes possuiam uma maturidade muito significativa para o contexto de negócio do projeto e sua estabilidade era alta, visto que os requisitos sistema foram amplamente identificados e tal desenho estava em concordância com os mesmos. Porém, foi possível notar que havia uma possibilidade de melhorar a coesão das classes e reduzir o acoplamento entre as mesmas se realizados um refinamento mais comportamental do que funcional. Também foi possível notar pontos que poderiam vir a sofrer mudanças significativas caso houvesse alterações dos requisitos menos estáveis, ou a identificação de novos requisitos.

Dentro da camada de controle, as interações entre os módulos internos da controle foram identificadas e notou-se um fluxo de operações que partia da forms.py até a urls.py, perpassando pela views.py, identificada como o núcleo da camada de controle. Com isso, foi possível identificar pontos de refatoramento e otimização de código, que foram considerados para realização nas iterações posteriores.

Por fim, a análise da camada de visão foi focada para otimizar o refinamento das páginas _web_ disponibilizadas para uso aos usuários dos sistema. Tal análise contribuiu para a correta integração do _framework_ _front-end_ [Bootstrap](Glossary%3A-%5BB%5D#bootstrap) com o _framework_ _front-end_ [Zurb Foundation](Glossary%3A-%5BF%5D#foundation).

## Aplicando Padrões GRASP

O padrão GRASP é uma solução de software de reutilização de acordo com padrões específicos comumente conhecidos na área de Engenharia de Software. Este padrão está estendido para a orientação a objetos e muitas das boas práticas deste paradigma de programação são utilizadas pelo GRASP. O objetivo por trás desse padrão é a atribuição de responsabilidade a objetos/classes fomentando dois grandes pilares da medição de código fonte: Coesão e Acoplamento.

O GRASP são categorizados em 9 padrões, são eles:  Controlador (_Controller_), Criador (_Creator_), Indireção (_Indirection_), Especialista na informação (_Information expert_), Alta coesão (_High Cohesion_), Baixo acoplamento (_Loose coupling_), Polimorfismo (_Polymorphism_), Variações protegidas (_Protected variations_), e Invenção pura (_Pure fabrication_).

Em relação ao Sistema **EqLibra**, seu desenvolvimento é baseado na linguagem Python e na utilização do framework Django. Uma das dificuldades inerentes na utilização de framework de desenvolvimento _web_ em geral, é a real dependência do desenvolvedor em entender a arquitetura lógica implementada por dentro desses frameworks. Uma vez que as conexões de classes e objetos são feitas de forma simples e, na maioria das vezes, quase automática.

É neste contexto que é importante entender os limites das fronteiras entre os padrões estabelecidos pela arquitetura interna do framework e a arquitetura lógica que será abordado pelo time de desenvolvimento. Uma das abordagens que utilizou-se para o desenho do modelo arquitetural da aplicação **EqLibra** foi a utilização do padrão MVP no qual, são divididas as responsabilidade de pacotes de acesso em níveis diferentes. Isto é, um pacote de tratará apenas das responsabilidades de persistências e regras de negócio, um outro pacote apenas de apresentação ao usuário, e um outro pacote intermediando ambos os outros a fim de dividir manter as instâncias correntes de maneira a atender as solicitações das camadas intermediarias.

Apesar da utilização do padrão MVC pela equipe de desenvolvimento, o Django, como já abordado, trabalha com uma arquitetura denominada MVT, no qual _templates_ substituem as _viws_ noutro padrão. No entanto, com a abstração do padrão MVP foi possível a identificação dos padrões GRASP no contexto da aplicação.

No [documento de arquitetura](https://github.com/KanJam/Finpy/wiki/Architecture-Document) é apresentado o diagrama de pacotes na seção [Visão Lógica](https://github.com/KanJam/Finpy/wiki/Architecture-Document#vis%C3%A3o-l%C3%B3gica). Apesar deste pacotes possuir um modelo na documentação da arquitetura do **EqLibra**, em sua implementação não há está definição em pacotes bem definidos. Ou seja, está visão é abstraída no intuito fornecer informações de valor ao entendimento da arquitetura da aplicação.

Inicialmente podem ser visualizados o padrão **Criador** e **Especialista** trabalhando de forma integrada na camada _Modelo_. Isto é, são classes no qual possuem uma especialização em uma determinada informação e que são criadas/instâncias por classes responsáveis por suas criações. Há ainda, classes especialista no pacote Atribuidor na classe display.py onde são apresentadas funções especificas de exibição de mensagens, carregamento de caracteres entre outros.

Em relação as **Controladoras** a abstração foi efetivada nos pacotes **Controlador**, **Atribuidor** e **Direcionador**, mais especificamente no pacote controladora, no qual fará a intermediação entre a **Modelo** e **Visão**, mantendo o gerenciamento de acessos, instâncias demais responsabilidade de controle.

A invenção pura consolida a ideia de classes invetadas para apoiar a alta coesão do código. Para este caso, os pacotes **Atribuidor** e **Direcionador** são abstraídos a fim de permitir o apoio aos pacotes intermediários Modelo, Controle e Visão, deixando-os mais especialistas naquilo que estão dispostos a fazer.

As **Variações Protegidas** já são tratadas de forma implícitas em todo a arquitetura interna do Django, mas no contexto do **EqLibra** são apresentadas variações de escopo em variáveis global e locais além das públicas e privadas.

E, por fim, as indireções no qual são tangíveis as classes **Atribuidor** e **Direcionador**, no qual sua principal responsabilidade é fazer uma ponte entre uma ou mais classes/pacotes. Essa ponte facilita a comunicação entre as classes aumentando a coesão das mesmas.

A utilização desses padrões em conjunto, e na maioria das vezes, combinam para o aumento da coesão e diminuição do acoplamento entre classes, pacotes e módulos do sistema. Ou seja, são duas métricas que agregam valor ao seu desenvolvimento e as suas posteriores manutenções.

## Considerações Finais

Através do refinamento dos desenhos do sistema, levando em consideração os aspectos dos padrões GRASP, foi possível melhorar consideravelmente a arquitetura do sistema, já visível no próprio desenvolvimento do mesmo. Até o atual momento (11/05/2015), não foi desenvolvido todo o desenho descrito, mas as refatorações já foram integradas ao sistema.

Em relação aos aspectos de aprendizado, a equipe do projeto amadureceu consideravelmente na comprensão da arquitetura do _framework_ Django e nos benefícios associados à aplicação dos padrões GRASP em um desenho de um projeto de desenvolvimento de _software_.