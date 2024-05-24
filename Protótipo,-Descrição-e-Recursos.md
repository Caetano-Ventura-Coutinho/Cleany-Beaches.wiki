## Mapa de Navegação
Nossa bottomNavigationBar está responsável por transacionar as páginas do nosso aplicativo, como mostra o mapa abaixo.
<br>
<br>
![Texto do seu parágrafo](https://github.com/Caetano-Ventura-Coutinho/Cleany-Beaches/assets/150251015/6f3f483c-bb85-497d-8393-c9e11c18be6a)

***

Os nossos TextButton.Icon na Homepage estão também responsáveis pela troca de páginas.

![Texto do seu parágrafo (1)](https://github.com/Caetano-Ventura-Coutinho/Cleany-Beaches/assets/150251015/2d079353-ae60-4ba5-b58e-148203e300a3)


## Homepage
![Homepage](https://github.com/Caetano-Ventura-Coutinho/Cleany-Beaches/assets/150251015/a337faef-7aed-45ac-af38-374549ccece8)

<br>
Utilizaremos o Scaffold como widget de layout de padrão.
<br>
<br>
Parâmetros da AppBar:
* Title;
* Action.

<br>


Parâmetros TextButton.Icon:
* Icon;
* OnPressed;
* Label;
* Border.

<br>

Parâmetros Image:
* BoxDecoration;
* Border.

<br>
 
Parâmetros BottomNavigationbar:
* Icon;
* Label;
* BackrgoundColor;
* Container.

<br>
 
Parâmetros Text:
* TextAlign;
* TextDecoration.

***
Essa tela é a de início para o usuário, ele poderá ver as nossas praias recomendadas e poderá clicar em botões para leva-los em outras páginas do aplicativo.
<br>
Os botões na _BottomAppBar_ leva para cada página indicada pelo nome.
<br>
Os _TextButton.Icon_ com o ícone de GPS leva para as páginas de rotas da praia. Já com o outro botão escrito ONG's, vai levar o usuário para a página de ONG's. 


## ONG's
![ONGs](https://github.com/Caetano-Ventura-Coutinho/Cleany-Beaches/assets/150251015/45edcacf-96a2-4527-b1be-c7be035940c3)
<br>
Parâmetros do Stack:
* Child: Container;
* Colors.
***
Nessa página os usuários terão uma lista de ONG's que atuam no litoral paulista. Em cada container terá o nome da ONG, a logo, que região atuam, redes sociais e no texto sublinhado, o levará para a página de inscrição da ONG.
<br>

## Rotas
![Rotas](https://github.com/Caetano-Ventura-Coutinho/Cleany-Beaches/assets/150251015/49f6c4b0-2939-4727-840c-e1138f6c1974)

<br>

Parâmetros do container:
* BorderRadius;
* Color;
* TextAlign.

Parâmetros Image:
* BoxDecoration;
* Border.

Parâmetros Text:
* TextAlign;
* TextDecoration.
***
Esta página mostrará referências de como chegar ao destino com mais facilidade. Terá um container com texto e uma imagem ao lado para cada praia.


## Sobre
![Sobre](https://github.com/Caetano-Ventura-Coutinho/Cleany-Beaches/assets/150251015/56219b51-a1f1-4451-80c4-cc2aa834fe09)
<br>
Parâmetros do container:
* BorderRadius;
* Color;
* TextAlign.
***
Nesta página terá um container com um texto explicando um pouco sobre a nossa organização e apresentando nossos objetivos com a aplicação.




