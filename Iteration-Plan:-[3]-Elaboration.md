> _We write the management artifacts in brazilian portuguese language. If you want a feedback about this artifact, feel free to ask! We'll take an effort to bring an abstract to you ;)_

# Introdução

## Finalidade

> Tal sessão será desenvolvida durante a execução da [Iteração #02](https://github.com/KanJam/Finpy/wiki/Iteration-Plan:-%5B2%5D-Elaboration).

## Escopo

O **Plano de Iteração: Elaboração** aplica-se ao projeto **EqLibra** desenvolvido por alunos de graduação em Engenharia de _Software_ da [Universidade de Brasília](Glossary#unb) - [FGA](Glossary#fga) como requisito parcial para obtenção curricular da disciplina de Desenho de _Software_.

## Definições, Acrônimos e Abreviações

Consulte o documento [Glossário](https://github.com/modesto-team/EqLibra/wiki/Glossary) para maiores informações

## Referências

O **Plano de Iteração: Elaboração** foi desenvolvido em conformidade com os objetivos definidos no [RUP](Glossary#rup). Tais referências incluem o a biblioteca de informações disponibilizados em _websites_ autorizados pela Rational _Software Corporation_, são eles:

* Biblioteca [RUP](Glossary#rup) da Universidade de Houston - Clear Lake: http://sce.uhcl.edu/helm/rationalunifiedprocess/
* Biblioteca [RUP](Glossary#rup) da WThreex: http://www.wthreex.com/rup/

# Plano

A **Iteração: Elaboração** desenvolverá os requisitos do produto mais críticos, principalmente as que influenciam diretamente a arquitetura do sistema, refinará os artefatos, agregando mais valor e modificando em casos de mudanças encontradas, e gerará sua segunda _build_.

## Tarefas da Iteração

A tabela a seguir ilustra as tarefas com as respectivas datas de início e término planejadas

| Início | Término | Atividade | Responsável |
|:------:|:-------:|:----------------------------------------------------------------------------------:|:------------------:|
| 06/04 | 06/04 | Reunião de distribuição de atividades | Todos |
| 07/04 | 07/04 | Revisão dos Artefatos Gerados | Todos |
| 07/04 | 07/04 | Reunião para priorização dos Casos de Uso | Todos |
| 07/04 | 12/04 | Implementação dos casos de usos priorizados | À Ser Definido |
| 08/04 | 10/04 | Construção do Documento de Arquitetura | À Ser Definido |
| 10/04 | 10/04 | Refinamento da camada _View_ | Augusto & Jonathan |
| 10/04 | 10/04 | Consolidação da Arquitetura | À Ser Definido |
| 12/04 | 12/04 | Reunião de validação da iteração | Todos |
| 13/04 | 13/04 | Reunião para finalização da entrega | Todos |
| 13/04 | 13/04 | Apresentação para o cliente | Todos |

Os seguintes produtos liberados ou artefatos serão gerados, mantidos ou revisados durante a **Iteração: Elaboração**:

| Nome do Artefato | Descrição do Artefato | Mantenedor |
|------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|
| [Cronograma](https://trello.com/b/21HmroUc/cronograma-desenho-de-soft) | É um instrumento de planejamento em que são definidas e detalhadas minuciosamente as atividades a serem executadas durante um período. Mantido na plataforma Trello. | Augusto |
| [Regras de Negócio](Business-Rules) | São declarações sobre a forma da empresa fazer negócio. Elas refletem políticas do negócio. As organizações com isto têm políticas para satisfazer os objetivos do negócio, satisfazer clientes, fazer bom uso dos recursos, e obedecer às leis ou convenções gerais do negócio. | Matheus |
| [Documento de Visão](Vision-Document) | É um dos artefatos da Análise Estruturada para projetos de sistemas informáticos. Ele facilita uma análise preambular deste, sendo de grande relevância durante as primeiras fases, permitindo a captura de todas as perspectivas que o sistema pode abranger. | Matheus |
| [Planos de Iteração](Iteration-Plans-of-the-Project) | São conjuntos de atividades e tarefas divididas por sequências de tempo, com recursos atribuídos e dependências de tarefas, para a iteração. | Jonathan |
| [Diagrama de Casos de Uso](Specification-Use-Cases#diagrama-de-casos-de-uso) | Descreve funcionalidades propostas para um novo sistema que será projetado, é uma excelente ferramenta para o levantamento dos requisitos funcionais do sistema. | Augusto |
| [Casos de Uso](Specification-Use-Cases#especifica%C3%A7%C3%A3o-de-casos-de-uso) | São narrativas em texto, descrevendo a unidade funcional, e são amplamente utilizados para descobrir e registrar requisitos de sistemas. | Augusto |
| [Organização KanJam no GitHub](https://github.com/KanJam/) | Perfil do projeto na plataforma GitHub que armazena os repositórios de código e suas respectivas Wiki. | André |
| [Repositório Finpy](https://github.com/KanJam/Finpy/) | Repositório de código do projeto na plataforma GitHub | André |
| [Kanban](https://waffle.io/kanjam/finpy) | Quadro virtual utilizado para controle de atividades do projeto, voltado para desenvolvimento do produto e código. Mantido na plataforma Waffle | André |
| [Glossário](Glossary) | É uma lista alfabética de termos de um determinado domínio de conhecimento com a definição destes termos | Jonathan |
| Modelo de Domínio | Representa a compreensão e informação adquirida acerca do domínio. | À Ser Definido |
| Diagrama de Sequências | Diagrama usado em [UML](UML), representando a sequência de processos (mais especificamente, de mensagens passadas entre objetos) em um programa de computador. | À Ser Definido |
| Contratos de Operações | Descreve o resultado da execução de uma operação de sistema em termos de mundanças de estado de objetos do domínio ("o que" e não "como") e não deve contemplar ações específicas. | À Ser Definido |
| Documento de Arquitetura | Fornece uma visão geral de arquitetura abrangente do sistema de _software_ | À Ser Definido |
 
## Recursos

### Equipe

A equipe do projeto pode ser visto no [Documento de Visão](Vision-Document#membros-do-projeto).

### Finanças

Por ser um projeto de fins acadêmicos, o análise e necessidade de recursos financeiros não é considerado para o contexto.

## Casos de Uso

> Até o atual momento, não foram priorizados os [casos de uso](Specification-Use-Cases) para essa iteração.
> Tal sessão será desenvolvida durante a execução da [Iteração #02](https://github.com/KanJam/Finpy/wiki/Iteration-Plan:-%5B2%5D-Elaboration).

## Critérios de Avaliação

A meta principal da **Iteração: Elaboração** é desenvolver a arquitetura do sistema, evoluindo através da implementação dos requisitos mais significativos (nas quais mais impactam a arquitetura do sistema), neutralizando os riscos.

Cada produto liberado desenvolvido durante a iteração será revisado e estará sujeito à aprovação da equipe.

Para maiores informações, consulte a sessão de [Critérios de Avaliação](Iteration-Plans-of-the-Project#crit%C3%A9rios-de-avalia%C3%A7%C3%A3o) do Artefato [Planos de Iteração do Projeto](Iteration-Plans-of-the-Project).