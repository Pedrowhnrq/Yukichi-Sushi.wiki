# Diagrama de Classe de Domínio

![Classe UML](https://user-images.githubusercontent.com/80700607/169670517-1ec030a8-55c6-4f4f-ad39-16066cc6ce05.png)


***

## Dicionário

# Pessoa
A classe Pessoa é a classe mãe de todos os atores do sistema.

![image](https://user-images.githubusercontent.com/80700607/169723118-654acc11-dfc5-4554-b90a-7af760335058.png)

# Gerente
Classe filha de Pessoa, herda seus atributos e adiciona Cod de Gerente.

# Entregador
Classe filha de Pessoa, herda seus atributos e adiciona Cod de Entregador.

# Cliente
Classe filha de Pessoa, herda seus atributos e adiciona Endereço, Email e Senha.

# Pagamento
Classe voltada ao pagamento do pedido, nela estão contidos os atributos Método e Valor, e é responsável por validar o pedido.

# Pedido
Classe Pedido contém todos os atributos referentes ao pedido realizado pelo cliente, todos os atores interagem com essa classe.

# Reembolso
Classe voltada à solicitação de reembolso, uma vez aprovada, ela cancela o pedido referente.