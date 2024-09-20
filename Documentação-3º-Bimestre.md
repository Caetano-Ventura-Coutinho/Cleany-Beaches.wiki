# ALTERAÇÕES
## Main.dart

<p>> Importando todas as dependências</p>
<code>import 'package:flutter/material.dart';
import 'package:flutter/widgets.dart';
import 'package:google_fonts/google_fonts.dart';
import 'package:cleany_beaches/praias.dart';
import 'package:cleany_beaches/ongsPags.dart';
import 'package:cleany_beaches/sobre.dart';
</code>
<br>
<p>> Criando o método main, atribuindo um título e removendo o banner de debug</p>
<code>void main() {
  runApp(const MaterialApp (
    title: "Cleany Beaches",
    debugShowCheckedModeBanner: false, //remove o bug "debug"
  home: MainApp(),));
}
</code>
<br>
<p>> Criando um estado Stateful para a página</p>
<code>class MainApp extends StatefulWidget {
  const MainApp({super.key});

  @override
  MainAPP createState() => MainAPP();
}
</code>

<p>> declarando variaveis controladoras do tipo inteiro e iniciando a class MainAPP</p>
<code>  int pag = 0;
  int cont = 0;

class MainAPP extends State<MainApp> {
  @override
  Widget build(BuildContext context) {

    return MaterialApp(
      debugShowCheckedModeBanner: false, //remove o banner debug
        home: Scaffold(
          backgroundColor: const Color.fromARGB(255, 255, 250, 206),
</code>

<p>> Criando a App bar com o titulo, cor e formatação da fonte</p>
<code>          //AppBar
          appBar: AppBar(
            title: const Text('Cleany Beaches'),
            backgroundColor: const Color.fromARGB(255, 0, 186, 243),
            titleTextStyle: GoogleFonts.homenaje(fontSize: 32),
          ),
</code>

<p>> criando a bottomNavigationBar que recebe a informação do index da página selecionada e chama o Widget "_Navegar" com seus parametros como itens da barra de navegação</p>
<code>          bottomNavigationBar: NavigationBarTheme(
          data: const NavigationBarThemeData(
            backgroundColor:  Color.fromARGB(255, 0, 186, 243),),
          child: NavigationBar(
              selectedIndex: pag,
            surfaceTintColor: const Color.fromARGB(255, 133, 226, 255),
            destinations: <Widget>[
              _Navegar(0, 'Início', const Icon(Icons.home)),
              _Navegar(1, 'ONG\'s', const Icon(Icons.groups)),
              _Navegar(2, 'Sobre', const Icon(Icons.info))
            ],
          ),
        ),
</code>

<p>> inicia o corpo da página adicionando como conteudo a pagina referente ao index e recebendo como filhos as paginas da Praia, ongs e Sobre</p>
<code>        body: IndexedStack(
          index: pag,
          children: const <Widget>[
            PraiasPag(),
            ongsPag(),
            Sobre(),
          ],
        ),
      ),       
        );
        }
</code>
<p>> cria o Widget Navegar que recebe o index da pagina, o nome que aparece no botão e o icone e chama no ícone o Widget "_botao" e define a label</p>
<code>      Widget _Navegar(int pagi, String vlabel,  Widget icone){
        return NavigationDestination(
                  icon: _botao(pagi, icone),
                  label: vlabel,
              );
      }
</code>
<p>> Inicia o Widget _botao que retorna um IconButton que recarrega a página alterando o index da página na alteração</p>
<code>      Widget _botao(int pagi, Widget icone){
        return IconButton(
                  icon: icone,
                  onPressed: (){
                    setState(() {
                      pag = pagi;
                    });
                  },
                );
      }
  }
</code>

## praias.dart

<p>> Importando todas as dependências, Criando o método main, atribuindo um título e Criando um estado Stateful para a página</p>
![image](https://github.com/user-attachments/assets/f1612019-0cb1-44db-b61e-a4b93a41324b)

<p>> Criando uma lista com objetos praia usando a classe "Praia"</p>
<code>
const List<Praia> praias = [
      Praia(1,'Praia do Félix', 'img/imgPraiaF.png', true, 'Acesso através do Km 39,9 da Br-101, entrando pela portaria do condomínio, descendo a via asfaltada por 1,5 Km; Caminhada de aproximadamente 5 min para chegar à praia.', 'https://maps.app.goo.gl/o7uopocz7rjHV8QQ8', 'Ubatuba'),
      Praia(2,'Praia do Lázaro', 'img/imgPraiaL.png', true, 'Para chegar lá, basta seguir pela rodovia BR-101 e, em Ubatuba, pegar a avenida principal que leva ao bairro do Lázaro.', 'https://maps.app.goo.gl/Y7dFFPZz3Hk9tnHs6', 'Ubatuba'),
      Praia(3,'Praia da Enseada', 'img/imgPraiaE.png', true, 'Acesso pela Rodovia Rio-Santos (BR-101). Basta seguir pela rodovia até o trevo de Ubatuba e então pegar a ,saída em direção ao bairro de Toninhas, onde a praia está localizada.', 'https://maps.app.goo.gl/4AvuN3ij53ZPPJRf7', 'Ubatuba'),
      Praia(4,'Praia do Gonzaguinha', 'img/imgPraiaG.png', false, 'Pegue o ônibus 101 na Rodoviária de São Vicente. Após isso, desça na parada Praia do Gonzaguinha e siga as placas instrucionais, caminhando para a praia.', 'https://maps.app.goo.gl/nqRALLGEPhjw1eBk7', 'São Vicente'),
      Praia(5,'Praia da Maresia', 'img/PraiaM.png', true,  'O acesso à praia é pela BR-101 (Rodovia Rio-Santos), que segue ao longo de toda a faixa de areia e divide a zona comercial e as pousadas da praia. Ao longo da rodovia há vagas para estacionamento, assim como nas ruas adjacentes.',  'https://maps.app.goo.gl/Q72u7neMmMgEWEg26', 'São Sebastião'),
      Praia(6,'Praia do Bonete', 'img/PraiaB.png', true,   'O acesso à praia pode ser feito a partir da praia de Picinguaba, onde é possível deixar o carro em um estacionamento próximo. Em seguida, há uma trilha que leva até a praia, com duração de cerca de 1h30 a 2h de caminhada. A trilha é bem marcada, mas recomenda-se ir com calçados adequados.',   'https://maps.app.goo.gl/GjXi11td53Z4yMX86', 'Ilhabela'),
      Praia(7,'Praia do Prumirim', 'img/PraiaP.png', true, 'O acesso à praia é pela BR-101 (Rodovia Rio-Santos), que segue ao longo de toda a faixa de areia e divide a zona comercial e as pousadas da praia. Ao longo da rodovia há vagas para estacionamento, assim como nas ruas adjacentes.', 'https://maps.app.goo.gl/ev2tsLc7Z8UcCRkb7', 'Ubatuba'),
      Praia(8,'Praia do Gonzaga', 'img/PraiaG1.png', true, 'A Praia do Gonzaga está localizada no centro de Santos. O acesso é feito pela Avenida da Orla, onde há diversos estacionamentos nas ruas adjacentes. A praia é bastante urbanizada, com quiosques e restaurantes ao longo da orla, facilitando o acesso a serviços.', 'https://maps.app.goo.gl/kJVKCq3N315k1Yk5A', 'Santos'),
      Praia(9,'Balneário Adriana', 'img/PraiaA.png', true, 'Para chegar ao Balneário Adriana, você deve seguir pela Rodovia BR-116 até a entrada para a Ilha Comprida. Após a travessia da balsa, siga pela SP-55 até encontrar as placas que indicam o acesso ao Balneário Adriana. Há estacionamento disponível nas proximidades da praia.', 'https://www.google.com/maps/place/Balneário+Adriana,+Ilha+Comprida+-+SP,+11925-000/@-24.7255487,-47.54731,15z/data=!3m1!4b1!4m6!3m5!1s0x94daa2177deba7f5:0xa1c67b54591525!8m2!3d-24.7264807!4d-47.5361355!16s%2Fg%2F1ptyfppsh?entry=ttu&g_ep=EgoyMDI0MDkwNC4wIKXMDSoASAFQAw%3D%3D', 'Ilha Comprida'),
    ];
</code>

<p>> Criando a estrutura basica com o MaterialApp, removendo o banner debug e chamando o Widget "_Estrutura"</p>
![image](https://github.com/user-attachments/assets/6a28736a-1d0e-4fea-941a-0256ed6ea9be)

<p>> Criando uma ScrollView em uma coluna com um titulo e chamando "_Lista"</p>
![image](https://github.com/user-attachments/assets/eee5bdd5-e1a9-40b5-a6ac-2042867c0fce)
