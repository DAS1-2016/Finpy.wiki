> _We write the management artifacts in brazilian portuguese language. If you want a feedback about this artifact, feel free to ask! We'll take an effort to bring an abstract to you ;)_

# Introdução

## Finalidade

Este Plano de Iteração descreve os planos detalhados para a primeira iteração do projeto, única da fase de Concepção. Durante essa iteração, os requisitos do sistema serão definidos e os planejamentos iniciais de execução do projeto serão desenvolvidos. Além disso, por trabalharmos no contexto do [AUP](Glossary#aup), desenvolveremos também a primeira _build_ do sistema.

## Escopo

O **Plano de Iteração: Concepção** aplica-se ao projeto **EqLibra** desenvolvido por alunos de graduação em Engenharia de _Software_ da [Universidade de Brasília](Glossary#unb) - [FGA](Glossary#fga) como requisito parcial para obtenção curricular da disciplina de Desenho de _Software_.

## Definições, Acrônimos e Abreviações

Consulte o documento [Glossário](https://github.com/modesto-team/EqLibra/wiki/Glossary) para maiores informações

## Referências

O **Plano de Iteração: Concepção** foi desenvolvido em conformidade com os objetivos definidos no [RUP](Glossary#rup). Tais referências incluem o a biblioteca de informações disponibilizados em _websites_ autorizados pela Rational _Software Corporation_, são eles:

* Biblioteca [RUP](Glossary#rup) da Universidade de Houston - Clear Lake: http://sce.uhcl.edu/helm/rationalunifiedprocess/
* Biblioteca [RUP](Glossary#rup) da WThreex: http://www.wthreex.com/rup/

# Plano

A **Iteração: Concepção** desenvolverá os requisitos do produto, estabelecerá o caso de negócio para o **EqLibra** e gerará sua primeira _build_. Os principais casos de uso serão desenvolvidos, assim como o planejamento do projeto de alto nível.

## Tarefas da Iteração

A tabela a seguir ilustra as tarefas com as respectivas datas de início e término planejadas

| Início | Término | Atividade | Responsável |
|:------:|:-------:|:----------------------------------------------------------------------------------:|:------------------:|
| 18/03 | 18/03 | Reunião inicial para escolha do tema | Todos |
| 19/03 | 19/03 | Entrevista com _stakeholders_ do primeiro tema de interesse | Jonathan & Matheus |
| 20/03 | 20/03 | Reunião de validação do tema com o cliente | Todos |
| 20/03 | 20/03 | Reunião de distribuição de atividades | Augusto |
| 22/03 | 24/03 | Construção das Regras de Negócio do Projeto | Jonathan |
| 23/03 | 25/03 | Construção do Documento de Visão | Matheus |
| 22/03 | 24/03 | Construção do Plano de Iteração | Jonathan & Augusto |
| 25/03 | 27/03 | Construção do Diagrama de Casos de Uso | Augusto |
| 26/03 | 26/03 | Reunião para priorização dos casos de usos à serem entregues na primeira _release_ | Todos |
| 26/03 | 28/03 | Especificação dos casos de usos priorizados | Augusto |
| 22/03 | 28/03 | Criação e instanciação do repositório Git | André |
| 22/03 | 29/03 | Construção do Glossário | Jonathan & Augusto |
| 29/03 | 29/03 | Reunião para finalização da iteração | Todos |
| 30/03 | 30/03 | Apresentação para o cliente | Todos |

Os seguintes produtos liberados ou artefatos serão gerados e revisados durante a **Iteração: Concepção**:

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

## Recursos

### Equipe

A equipe do projeto pode ser visto no [Documento de Visão](Vision-Document#membros-do-projeto).

### Finanças

Por ser um projeto de fins acadêmicos, o análise e necessidade de recursos financeiros não é considerado para o contexto.

## Casos de Uso

Foram considerados para essa iteração a implementação dos seguintes [casos de uso](Specification-Use-Cases):

* [UC-01](Specification-Use-Cases#caso-de-uso-uc--01-efetuar-login): Efetuar Login;
* [UC-02](Specification-Use-Cases#caso-de-uso-uc--02-registrar-dados-pessoais): Registrar Dados Pessoais;
* [UC-03](Specification-Use-Cases#caso-de-uso-uc--02-cadastrar-na-aplicacao): Cadastrar na Aplicação;

## Critérios de Avaliação

A meta principal da **Iteração: Concepção** é definir o sistema no nível de detalhamento necessário para permitir um maior domínio do escopo do projeto.

Cada produto liberado desenvolvido durante a iteração será revisado e estará sujeito à aprovação da equipe.

Para maiores informações, consulte a sessão de [Critérios de Avaliação](Iteration-Plans-of-the-Project#crit%C3%A9rios-de-avalia%C3%A7%C3%A3o) do Artefato [Planos de Iteração do Projeto](Iteration-Plans-of-the-Project).