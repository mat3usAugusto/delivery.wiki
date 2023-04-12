# 1. Introdução 
## 1.1 Propósito
Este documento tem como objetivo definir e organizar as características sobre o desenvolvimento de um aplicativo de delivery
## 1.2 Escopo
Este projeto tem como finalidade suprir a necessidade de controle e gerenciamento de uma Hamburgueria que trabalha com delivery 

A Hamburgueria procura um software para atualizar sua forma de atendimento via delivery 

O software, a ser implementado, deve gerenciar os pedidos feitos no delivery, monitorar a quantidade de produtos em estoque, alem disso monitorar o controle de vendas feito no dia, controle de gastos na compra de produtos e pagamento dos funcionários 

Software não irá incluir: formas de pagamento, imissão de nota fiscal, controle de status/estado de pedidos, rastreamento  de pedido
## 1.3 Visão Geral
Este documento descreve os detalhes sobre as características do software de Delivery a ser desenvolvido, especificando os problemas que estimularam a criação dessa solução em software. O documento é dividido da seguinte maneira: inicialmente é especificado qual problema motivou o desenvolvimento da solução, em seguida as partes interessadas são descritas, e por fim todos os recursos, restrições e requisitos do produto são apresentados.

# 2. Posição
## 2.1 Oportunidade de Negócios
De forma como é feito o controle dos pedidos é uma forma "antiga" feita no papel, tornando assim mais trabalhoso no momento de registra um pedido, alem disso não tem um metodo para gerenciar os gastos nem os produtos em estoque, tudo é feito de uma forma rudimentar, forma essa que não é muito prático 

O projeto visa manter um controle melhor dos pedidos feitos atravez do delivery, um controle melhor nos gastos e tambem no pagamneto dos  funcionários 
| **O problema séria** | **A dificuldade de controlar os pedidos** |
| --------------------- | -------------------------------------------------------------|
| **que afeta** | Atendentes, cozinha, clientes e o dono do estabelecimento | 
| **Cujo impacto é** | A perca de clientes, perca de pedidos |
| **E uma boa solução seria** | O software deve apresentar uma pagina onde o cliente poderá fazer seus pedidos, além disso, ele deve informar o número de pedidos feitos e manter o controle de gastos |


| **O problema seria** | **Aumento de gastos indevidos** |
| --------------------- | -------------------------------|
| **que afeta** | O dono do estabelecimento | 
| **Cujo impacto é** | A perca no faturamento do estabelecimento |
| **E uma boa solução seria** | O software deve apresentar uma pagina onde proprietário possa gerenciar seus gastos, tanto com produtos quanto no pagamento dos funcionários |

## 2.3 Instrução de posição do produto

| **Para** | **o dono da hamburgueria e seus clientes** |
| --------------------- | ----------------------|
| **que** | necessitam de uma ferramenta para o controle de pedidos e gastos do estabelecimento | 
| **o(a)** | App de delivery é uma aplicação web |
| **que** | faz o controle e informatiza a maneira de como são feitos os pedidos, e melhorar a gestão de gastos |
|**diferente do**| método tradicional feito manualmente, no aplicativo, será feita de uma maneira rápida e intuitiva, tanto na forma de fazer os pedidos quanto no gerenciamento de gastos |
|**nosso produto**| é um alternativa gratuita e funcional para o problema existente.|
# 3 Descrições da parte interessada e do usuário
## 3.1 Resumo da parte interessada

| **Nome** | **Discrição** | **Responsabilidade** |
| --- | --- | --- |
| **Equipe de desenvolvimento** | Alunos do Instituto Federal do Piauí Campus Angical da disciplina de Análise e Projeto de Sistemas | Desenvolver e Implementar o software. |
| **Equipe de Gestão de Projeto** | Alunos do Instituto Federal do Piauí Campus Angical da disciplina de Análise e Projeto de Sistemas | Gerir o desenvolvimento do produto identificando o problema e apontando caminhos e soluções. |
| **Clientes** | Hamburgueria Sr burguer | Disponibilizar informações sobre o seu ambiente de trabalho |

## 3.2 Principais necessidades da parte interessada

| **Necessidade** | **Prioridade** | **Interesses** | **Solução atual** | **Solução proposta** |
| --- | --- | --- | --- | --- |
| Gerenciar os pedidos feitos através do delivery | Alta | Manter o controle de pedidos novos e pedidos que estão pronto a entrega | Método manual e ineficiente, utilizando caneta e papel para registra os pedidos| Exercer uma gerência mais eficiente na maneira de registra pedidos, através de um software mais eficiente que o sistema anterior |
| Controle financeiro | Alta | Manter o controle de gastos mensal feito pelo estabelecimento | O controle é feito através de anotaçẽs feitas em um caderno | O software terá uma área propria para o controle de gastos, totalmente informatizada e de fácil uso sem muito trabalho |

# 4 Visão geral do produto
## 4.1 Perspectiva do Produto

O sistema irá oferecer uma maneira informatizada e eficiente de controlar a entrada e saída de pedidos, por meio de uma página onde o dono irá ter o controle de todos os pedidos no dia.
Além disso o sistema também irá fornecer uma área onde o gerente possa controla os gastos, produtos em estoque e pagamento de funcionários.  


