# Início

![Tela_Home](https://github.com/Caetano-Ventura-Coutinho/Cleany-Beaches/assets/150251015/e66ce101-eaf2-4932-b401-65f5557e8368)

## Tema, Scaffold e AppBar
Utilizamos a _class ThemeData_ para darmos uma cor de fundo para o aplicativo em Scaffold. Como mostrado no código a seguir:
<br>
![ThemeData](https://github.com/Caetano-Ventura-Coutinho/Cleany-Beaches/assets/150251015/1964258f-7025-48dc-89a8-676a0885b070)
<br>
<br>
Logo depois temos a criação do Scaffold, juntamente com o widget _AppBar_, que colocamos o nome do nosso Aplicativo com uma cor de fundo no código de _backgroundColor_ como mostrado no código a seguir:
<br>
![Scaffold_e_AppBar](https://github.com/Caetano-Ventura-Coutinho/Cleany-Beaches/assets/150251015/f044a58b-88fb-49d5-8e6d-11fa3026cbc0)

## NavigationBar
A nossa _NavigationBar_ temos quatro _destinations_ que podemos navegar: Início, ONG's, Rotas e Sobre. Porém, ainda não sabemos como utilizar _Stateful Widgets_ e por isso ela não funciona corretamente. Código na imagem a seguir:
<br> 
![NavigationBar](https://github.com/Caetano-Ventura-Coutinho/Cleany-Beaches/assets/150251015/98eeeb16-8918-4d86-89f0-1a00926a9ffd)

## Body
Criaremos nosso _body_ junto com o título na _Text_ "Praias" para colocarmos os itens do aplicativo entre a _AppBar_ e a _NavigationBar_:
<br>
![Body](https://github.com/Caetano-Ventura-Coutinho/Cleany-Beaches/assets/150251015/821a4209-7cac-454a-b4d3-3a78ba0ecf35)

### Praias
Para demonstrar nossas praias, criamos um _Container_ para reter todas as informações da praia e para criar uma _margin_ para separar os itens. Nesse teremos uma _child_ que receberá uma _Row_ para separar os widgets lado a lado. Em seguida colocamos um _children_ que receberá como widget o _Image.asset_ que mostrará uma imagem da praia. Do lado da imagem tem o nome da Praia no widget _Text_ junto com um _TextButton.icon_ que, quando clicado leva o usuário para tela de Rotas, através do método _Navigator.push_. Código da tela na imagem a seguir:
<br>
![PraiasContainerHome](https://github.com/Caetano-Ventura-Coutinho/Cleany-Beaches/assets/150251015/fdd9682a-1712-4c94-bc9d-06812461b20e)
<br>
<br>
Demonstração do widget _Container_:
<br>
![WidgetContainer](https://github.com/Caetano-Ventura-Coutinho/Cleany-Beaches/assets/150251015/b1e425ba-2e92-471c-8833-8197304a1c12)
<br>
<br>
Demonstração da navegação:
<br>

https://github.com/Caetano-Ventura-Coutinho/Cleany-Beaches/assets/150251015/5d8b308e-9274-4545-92e5-ab32d09eaeef


### Botão ONG's
Nesse botão criamos um _Container_ que receberá como _child_ uma _SizedBox_ para aumentarmos o tamanho desse container. Em seguida a SizedBox receberá como _child_ um _TextButton.icon_, a ideia é que o botão seja uma alternativa para levar o usuário a tela de ONG's, porém a tela ainda não foi implementada. Código a seguir:
<br>
![BotaoOngs](https://github.com/Caetano-Ventura-Coutinho/Cleany-Beaches/assets/150251015/55e53594-2406-4134-89e7-20fdca3bd449)

# Rotas
![Tela_Rotas](https://github.com/Caetano-Ventura-Coutinho/Cleany-Beaches/assets/150251015/fbd9d476-e9c1-4f4b-a3e1-ee58f226625f)

## IconButton
Uma alteração que fizemos no layout original da página foi a adição de um _IconButton_ na _AppBar_ da tela. Esse widget está responsável por voltar a tela de início através do método _Navigator.pop_, dado que a _NavigationBar_ não está funcionando. Código a seguir:
<br>
![IconButtonAppBar](https://github.com/Caetano-Ventura-Coutinho/Cleany-Beaches/assets/150251015/0081a51a-7c0d-4673-bbe1-10a31c6bd2d0)

## Rotas das Praias
Nessa tela temos imagens de praias junto com rotas, onde irá descrever como chegar em determinada a praia. O código desse item é parecido com a outra página, com um _Container_ com uma _Child: Row_, porém nessa página teremos uma _Column_ que receberá como _Children_ o nome da página e a imagem dela, e ao lado dela teremos um _Container_ que receberá o texto de descrição como chegar a determinada praia. Código a seguir:
<br> 
![PraiaContainerRotas](https://github.com/Caetano-Ventura-Coutinho/Cleany-Beaches/assets/150251015/a15b72c2-0640-4475-a82b-880e02b9a355)
<br>
<br>
Demonstração do widget _Container_:
<br>
![ContainerRotas](https://github.com/Caetano-Ventura-Coutinho/Cleany-Beaches/assets/150251015/7ccfd5e5-bf0f-4d93-8149-7c716dfd86ac)
<br>
<br>
Demonstração da navegação:
<br>



https://github.com/Caetano-Ventura-Coutinho/Cleany-Beaches/assets/150251015/1c17175d-f553-499a-a1df-b22c0c48e39d



