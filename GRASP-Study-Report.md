> _We write the artifacts in brazilian portuguese language. If you want a feedback about this artifact, feel free to ask! We'll take an effort to bring an abstract to you ;)_

# Relato de Estudo do GRASP
## Introdução

Falar sobre as diretrizes do GRASP, seu propósito, vantagens e desvantagens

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

Falar sobre o que apresentamos em sala

## Considerações Finais

Através do refinamento dos desenhos do sistema, levando em consideração os aspectos dos padrões GRASP, foi possível melhorar consideravelmente a arquitetura do sistema, já vísivel no próprio desenvolvimento do mesmo. Até o atual momento (11/05/2015), não foi desenvolvido todo o desenho descrito, mas as refatorações já foram integradas ao sistema.

Em relação aos aspectos de aprendizado, a equipe do projeto amadureceu consideravelmente na comprensão da arquitetura do _framework_ Django e nos benefícios associados à aplicação dos padrões GRASP em um desenho de um projeto de desenvolvimento de _software_.