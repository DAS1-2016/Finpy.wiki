> _We write the management artifacts in brazilian portuguese language. If you want a feedback about this artifact, feel free to ask! We'll take an effort to bring an abstract to you ;)_

# EqLibra - Sistema de Gerenciamento Financeiro

# Introdução

## Finalidade

Este documento apresenta uma visão geral da arquitetura do EqLibra e utiliza uma série de visões arquiteturais diferentes para ilustrar os diversos aspectos do sistema. Sua intenção é capturar e transmitir as decisões significativas do ponto de vista da arquitetura que foram tomadas em relação ao sistema.

## Escopo

O documento de arquitetura da aplicação especifica e constitui as metodologias e visões para a construção do produto em forma de Web Site. Tal arquitetura, aqui idealizada, fundamenta a base para a construção do produto, expressando como o sistema deverá se comportar em suas interações e qual o nível de abrangência da aplicação em questão de limitação e qualidade.

## Visão Geral

Este documento está organizado pelas seguintes seções:

* **Introdução:** Fornece uma visão geral do conteúdo do documento.

* **Representação da Arquitetura:** Descreve qual é a arquitetura de software do sistema e como ela é representada.

* **Visão Lógica:** Ilustra o funcionamento do software descrevendo a decomposição do modelo de design em termos de camadas e de hierarquia de pacotes.

* **Visão de Implementação:** Descreve a estrutura geral do modelo de implementação definindo as regras que determinam a inclusão em uma camada específica.

* **Qualidade:** Descreve a contribuição da arquitetura do software para os recursos do sistema.

# Representação da Arquitetura

Basicamente, para o desenvolvimento do EqLibra, foi considerado a arquitetura sugerida pelo framework Django e aplicações de padrões de projeto, mais especificamente, os padrões GRASP (Padrões de Software para Atribuição de Responsabilidade Geral).

A arquitetura Django é vagamente baseada no padrão MVC (Model-View-Controller), pois realiza a separação da lógica da aplicação, a interface com o usuário e as camadas de acesso aos dados. Contudo, é importante ressaltar que o Django implementa, de fato, um padrão semelhante de arquitetura: o MTV (Model-Template-View). Em síntese:

* **Model:** pode ser vista como a camada de acesso aos dados, onde a aplicação interage com quaisquer banco de dados e fontes de informações.

* **Template:** é a camada que define como os dados devem ser apresentados ao usuário, enquanto que essa é considerada a camada view em um padrão MVC.

É importante ressaltar que a camada Controller de MVC possui uma interpretação distinta no framework Django. Nesse caso, o framework vê como a própria estrutura, determinando a visualização apropriada para a qual enviar requisições, conforme definido na configuração de URL's.

Contudo, mediante ao paradigma de organização do framework, visões foram abstraídas, aplicando os padrões de projeto GRASP. Será possível visualizar na seção subsequente a visão lógica do sistema.

# Visão Lógica

# Qualidade

Com a arquitetura proposta neste documento, é possível destacar as margens de qualidade que é proposta para a criação da aplicação, baseado no escopo de visão e missão descritos no Documento de Visão. São eles:

* **Qualidade de Usabilidade:** Deve ser de fácil acesso e de fácil utilização para o usuário.

* **Qualidade de Implementação:** Deve respeitar o escopo de arquitetura aqui descrito, utilizando de ações condizentes com a Engenharia de Software aqui descrito.

* **Qualidade de Manutenibilidade:** Em conformidade com a implementação, a manutenibilidade deve utilizar de ações condizentes com a Engenharia de Software.

* **Qualidade de Confiabilidade:** Deve possuir alto grau de cobertura de código.