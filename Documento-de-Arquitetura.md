# 1. Introdução
## 1.1 Finalidade
Este documento possui como finalidade a elucidação das questões relacionadas à implementação arquitetural do projeto Delivery, desenvolvido nas disciplinas de Análise e Projetos de Sistemas, que possui como cliente principal uma hamburgueria.
## 1.2 Escopo
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.

# 2. Visão dos Casos de Uso

![docArquitetura](https://user-images.githubusercontent.com/127786575/234100190-3b79aebd-5761-4315-902c-bdf60986bf01.jpg)

## 2.1 Atores de Casos de Uso
| Atores | Descrição |
| --- | --- |
| Dono | O dono terá o controle de vendas por dia, o pagamento dos funcionarios e controle de estoque |
| Atendente | O atendente podera visualizar os status do pedido, podera saber se o pedido foi ou não entregue |
| Cliente | o Cliente podera fazer o acompanhamento do seu pedido, podera fazer a avaliação tanto do pedido quanto do entregado e podera adicionar os pedidos e uma área de favoritos |   

## 2.2 Descrições de Casos de Uso
| Caso de Uso | Descrição |
| --- | --- | 
| consulta pedido | Ver histórico do pedido |
| status do pedido | Acompanhar o andamento do pedido |
| Avaliar pedido | Dar nota ao seu pedido |
| Avaliar entregador | Dar nota ao entregador |
| favoritar | Adicionar pedidos aos favoritos |
| pedidos feitos | pedidos realizados pelo cliente |
| visualizar | Acompanhamento dos pedidos |
| pedidos entreges | Pedidos que já foram entregue ao cliente |
| pedidos não entregues | pedidos que ainda não chegaram ao cliente |
| vendas do dia | o total de vendas no dia |
| Pagamentos dos funcionários | o controle do pagamento dos funcionários |
| Controle de Estoque | ter o controle da quantidade de itens em estoque |

# 3. Visão Lógica
## 3.1 Classe
 
 
![diagramaDeClasse drawio](https://user-images.githubusercontent.com/127786575/235774723-1a10d15c-d313-44b9-b1bb-399d9ac68179.png)






