> _We write the management artifacts in brazilian portuguese language. If you want a feedback about this artifact, feel free to ask! We'll take an effort to bring an abstract to you ;)_

# Especificação Suplementar 

## Finalidade

Este documento tem como propósito facilitar uma análise preliminar dos requisitos não funcionais do sistema proposto.

## Escopo

A **Especificação Suplementar** aplica-se ao projeto **EqLibra** desenvolvido por alunos de graduação em Engenharia de _Software_ da [Universidade de Brasília](Glossary#unb) - [FGA](Glossary#fga) como requisito parcial para obtenção curricular da disciplina de Desenho de _Software_.

## Definições, Acrônimos e Abreviações

Consulte o documento [Glossário](https://github.com/modesto-team/EqLibra/wiki/Glossary) para maiores informações

## Referências

A **Especificação Suplementar** foi desenvolvido em conformidade com os objetivos definidos no [RUP](Glossary#rup). Tais referências incluem o a biblioteca de informações disponibilizados em _websites_ autorizados pela Rational _Software Corporation_, são eles:

* Biblioteca [RUP](Glossary#rup) da Universidade de Houston - Clear Lake: http://sce.uhcl.edu/helm/rationalunifiedprocess/
* Biblioteca [RUP](Glossary#rup) da WThreex: http://www.wthreex.com/rup/

## Funcionalidade

Este tipo de requisito apresenta as características que o sistema proposto deverá possuir, assim como recursos os quais serão necessários ao desenvolvimento. A seguir são apresentados os requisitos funcionais levantados.

| Noº | Requisito Funcional |
|:------:|:----------------------------------------------------------------------------------:|
| 01 | Cadastrar no Sistema |
| 02 | _Logar_ no Sistema |
| 03 | Registrar Dados Pessoais |
| 04 | Controlar Receitas e Despesas |
| 05 | Personalizar Categorias de Lançamentos |
| 06 | Visualizar Histórico de Receitas e Despesas |
| 07 | Manter Débitos |
| 08 | Verificar Proventos a Receber |
| 09 | Consultar pelo Calendário Receitas e Despesas |
| 10 | Exibir Pagamentos a serem nas Próximas Semanas |
| 11 | Exibir Saldo Atual |
| 12 | Visualizar Dicas Econômicas |
| 13 | Enviar e-mails informando avisos de Receitas e Despesas |
| 14 | Simular Aquisições |
| 15 | Simular Investimento |

## Usabilidade

Os usuários do sistema deverão ser capazes de adquirir os conhecimentos necessários para sua operação e explorar a solução em um período médio de uma semana. Neste caso, todas tarefas do sistema não necessitarão de apoio manual para serem realizadas, pois o sistema dispõe de curtas instruções nos quais, orientam os usuários mais leigos a se acostumarem com as funcionalidades. 

### Facilidade de Uso

Em entregas futuras o sistema possuirá dicas de utilização implementadas em sua própria interface. Além do mais, a interface de comunicação entre usuário e sistema deverá ser de fácil utilização, não sendo necessárias consultas a manuais.
 
## Confiabilidade 

O sistema deverá estar disponível pelo menos 99,5% do tempo em dias de semana entre 06:00 e 00:00 e pelo menos 99,95% entre 16:00 e 18:00.

### O sistema não deverá permitir acesso não autorizado

O sistema não deverá permitir acesso não autorizados por partes de entidades externas tais como contas bancárias, pois ainda não possui suporte.

## Desempenho

O sistema deverá ter um tempo médio de transação de aproximadamente 2 segundos, e ao máximo 10 segundos. Além disso, o sistema suportará em torno de 2.000 usuários acomodados sem exceder sua capacidade. 

## Interface

O sistema apresentará uma interface agradável de fácil acesso e aderência aos moldes estéticos para típicas aplicações web. Isso a fim de facilitar o desempenho do usuário ao utilizar a solução. Cabe ressaltar que aplicação não terá suporte a plataforma mobile, sendo acessível apenas via browser inicialmente.

### Interface de Hardware

> O sistema proposto necessita dos requisitos mínimos para funcionar corretamente:

* Computadores com processadores Intel© Dual Core© ou superior, CPU 420@ 1.6GHz ou superior;
* Sistemas operacionais suportados: Windows 7/8/8.1 e Ubuntu a partir da versão 12.04;
* Browsers suportados: Google Chrome (de preferência, versão 38.0.2125.111 m), Mozilla Firefox (de preferência, versão 33.0.2) ou Opera (de preferência, versão 25.0.1614.68);
* É necessário que se tenha conexão à internet com velocidade mínima de download a 200kbps e upload a 100kbps.

### Interface de Software

O uso de plug-ins nos navegadores deverão ser os mais populares, que são amplamente distribuídos, a saber: Macromedia Flash Player, Adobe Acrobat Reader e Java Runtime Environment Standard Edition (Java SE).  

## Segurança

O sistema contará com uma tecnologia de login no qual, apenas os perfis cadastrados poderão ter acesso ao sistema e as dadas funcionalidades.

## Restrições de Implementação

O sistema será desenvolvido na linguagem de programação Python versão 3.4.1 com a utilização da tecnologia Django. A solução é limitada inicialmente a plataforma Web. 

### Ferramentas a serem utilizadas na implementação

* WebServer Apache v. 2.2
* Linguagem de programação Python v. 3.4.1
* Gerenciador de Banco de Dados PostgreSQL v. 8.3