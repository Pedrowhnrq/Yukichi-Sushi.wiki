# Diagrama de Classe de Domínio

![Classe UML](https://user-images.githubusercontent.com/80700607/169670517-1ec030a8-55c6-4f4f-ad39-16066cc6ce05.png)


***

# Dicionário

## Pessoa
A classe Pessoa é a classe mãe (abstrata) de todos os atores do sistema.

![image](https://user-images.githubusercontent.com/101229028/169723245-9f0e2aa6-9929-44c0-b06f-18365fb7fb56.png)

## Gerente
Classe filha de Pessoa, herda seus atributos e adiciona Cod de Gerente.

![image](https://user-images.githubusercontent.com/101229028/169723295-f508dfbf-bb82-4ca1-af47-514cb27dff60.png)

## Entregador
Classe filha de Pessoa, herda seus atributos e adiciona Cod de Entregador.

![image](https://user-images.githubusercontent.com/101229028/169723313-77be8ced-f380-4033-9935-6c0bb8dd6437.png)

## Cliente
Classe filha de Pessoa, herda seus atributos e adiciona Endereço, Email e Senha.

![image](https://user-images.githubusercontent.com/101229028/169723326-454acaee-d4c2-47f3-9bb8-f5812df5c4b2.png)

## Pagamento
Classe voltada ao pagamento do pedido, nela estão contidos os atributos Método e Valor, e é responsável por validar o pedido.

![image](https://user-images.githubusercontent.com/101229028/169723344-fca0b5eb-9dcc-4442-bb36-4d88ca131f49.png)

## Pedido
Classe Pedido contém todos os atributos referentes ao pedido realizado pelo cliente, todos os atores interagem com essa classe.

![image](https://user-images.githubusercontent.com/101229028/169723355-7ef9ec47-86a7-441d-9988-a37f5305382a.png)

## Reembolso
Classe voltada à solicitação de reembolso, uma vez aprovada, ela cancela o pedido referente.

![image](https://user-images.githubusercontent.com/101229028/169723373-c95b16d9-31ca-485a-88a0-9dec24f622b6.png)
