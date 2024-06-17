## Mapa de Navegação
Nossa bottomNavigationBar está responsável por transacionar as páginas do nosso aplicativo, como mostra o mapa abaixo.
<br>
<br>
![Texto do seu parágrafo](https://github.com/Caetano-Ventura-Coutinho/Cleany-Beaches/assets/150251015/6f3f483c-bb85-497d-8393-c9e11c18be6a)

***

Os nossos TextButton.Icon na Homepage estão também responsáveis pela troca de páginas.

![Texto do seu parágrafo (1)](https://github.com/Caetano-Ventura-Coutinho/Cleany-Beaches/assets/150251015/2d079353-ae60-4ba5-b58e-148203e300a3)


## Homepage
![prototipo_home](https://github.com/Caetano-Ventura-Coutinho/Cleany-Beaches/assets/150251015/a5a7d4c4-31d6-48d8-988e-4bb84a8757b2)


<br>
Utilizaremos o Scaffold como widget de layout de padrão.
<br>
<br>

Parâmetros AppBar:
* Text

<br>


Parâmetros TextButton.Icon:
* Icon;
* OnPressed;
* Label;
* Border.

<br>

Parâmetros Image.asset:
* BoxDecoration;
* Border.

<br>
Parâmetro Container:
* Row;
* Column.

O container ficará assim:
<br>

![container_home](https://github.com/Caetano-Ventura-Coutinho/Cleany-Beaches/assets/150251015/a98c3796-4578-4e53-90be-497b361bcdc4)

<br> 
Parâmetros BottomNavigationbar:
* Icon;
* Label;
* BackrgoundColor;
* Container;
* Destination.

<br>
 
Parâmetros Text:
* TextAlign;
* TextDecoration.

***
Essa tela é a de início para o usuário, ele poderá ver as nossas praias recomendadas e poderá clicar em botões para leva-los em outras páginas do aplicativo.
<br>
Os _Destinations_ na _BottomAppBar_ leva para cada página indicada pelo nome.
<br>
Os _TextButton.Icon_ com o ícone de GPS leva para as páginas de rotas da praia. Já com o outro botão escrito ONG's, vai levar o usuário para a página de ONG's. 


## ONG's
![prototipo_ongs](https://github.com/Caetano-Ventura-Coutinho/Cleany-Beaches/assets/150251015/05e998af-f6aa-4a86-99ec-d8554bfe90b8)


<br>
Parâmetros do Stack:
* Child: Container;
* Colors.
***
Nessa página os usuários terão uma lista de ONG's que atuam no litoral paulista. Em cada container terá o nome da ONG, a logo, que região atuam, redes sociais e no texto sublinhado, o levará para a página de inscrição da ONG.
<br>

## Rotas
![prototipo_rotas](https://github.com/Caetano-Ventura-Coutinho/Cleany-Beaches/assets/150251015/7afefbc7-ef23-4fba-9226-1bc0545dde6a)


<br>

Parâmetros do container:
* BorderRadius;
* Color;
* TextAlign;
* Row;
* Column.

O container ficará assim:
<br>

![container_rotas](https://github.com/Caetano-Ventura-Coutinho/Cleany-Beaches/assets/150251015/f6513b70-2a20-4401-92e8-128dce92920c)

<br>

Parâmetros Image:
* BoxDecoration;
* Border.

Parâmetros Text:
* TextAlign;
* TextDecoration.
***
Esta página mostrará referências de como chegar ao destino com mais facilidade. Terá um container com texto e uma imagem ao lado para cada praia.


## Sobre
![prototipo_sobre](https://github.com/Caetano-Ventura-Coutinho/Cleany-Beaches/assets/150251015/34fb506e-97d0-4460-909b-cb9caca358e0)


<br>
Parâmetros do container:
* BorderRadius;
* Color;
* TextAlign.
***
Nesta página terá um container com um texto explicando um pouco sobre a nossa organização e apresentando nossos objetivos com a aplicação.




