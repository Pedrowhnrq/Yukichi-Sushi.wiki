# Especificação UC01 - Realizar/Cancelar Pedido

### Pedro Henrique Garcia
Realizar Pedido
![158042289-ca4d9d88-d74f-4645-9a8e-87f00ea53f84](https://user-images.githubusercontent.com/80700607/160260356-fb465186-bd16-4712-a9ee-5e213cc77361.png)

Cancelar Pedido
![158042330-a048dd02-1070-45cf-9a03-d69332a0bee8](https://user-images.githubusercontent.com/80700607/160260385-31d477d4-65a0-499a-84cc-6a90edd50404.png)

***


## Realizar/Cancelar Pedido
|      | Realizar/Cancelar Pedido |
| --- | --- |
| Identificador | UC01 |
| Atores | Cliente (Principal), Gerente (Secundário) |
| Sumário | Realização ou cancelamento de um pedido feito pelo cliente |
| Complexidade | Baixa |
| Pré-condições | Cadastro do cliente (telefone, endereço) |
| Pós-condições | Realizar Pedido -> Informações do pedido são armazenadas, cliente recebe notificação;<br/>Cancelar Pedido -> Informações do pedido são canceladas, cliente recebe notificação. | 
| Ponto de Inclusão | Não há |
| Ponto de Exclusão | Não há |

***

### Fluxo principal
| Ações do Ator | Ações do Sistema |
| --- | --- |
| 1. Cliente acessa menu de pedidos | 2. Sistema exibe cardápio com pratos e preços além de pedidos existentes |
| 3. Cliente adiciona pratos e quantidades à sua lista<br/>ou cancela pedido existente | 4. Sistema exibe lista e calcula preço ou cancela pedido |
| 5. Cliente realiza o pagamento | 6. Sistema armazena dados;<br/>7. Sistema notifica gerente e cliente |


