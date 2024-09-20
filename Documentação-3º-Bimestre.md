# DIAGRAMA DE CLASSES 

![image](https://github.com/user-attachments/assets/a54a669f-afdc-45c8-ad78-a4b9a1f9d026)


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
<code>import 'package:cleany_beaches/main.dart';
import 'package:flutter/material.dart';
import 'package:flutter/widgets.dart';
import 'package:google_fonts/google_fonts.dart';
import 'package:cleany_beaches/Praia.dart';
import 'package:cleany_beaches/praiasInfo.dart';

void praiasPags() {
  runApp(const MaterialApp (title: "Cleany Beaches",
  home: PraiasPag(),));
}

class PraiasPag extends StatefulWidget {
  const PraiasPag({super.key});


  @override
  PraiasPAG createState() => PraiasPAG();
}
</code>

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
<code>class PraiasPAG extends State<PraiasPag> {
  @override
  
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
        home: Scaffold(
          backgroundColor: const Color.fromARGB(255, 255, 250, 206),
          //Body
          body: _Estrutura()
          
        )

          );
</code>

<p>> Criando uma ScrollView em uma coluna com um titulo e chamando "_Lista"</p>
<code> Widget _Estrutura(){
            return Center(
            child: SingleChildScrollView(
              child: Column(
              children: <Widget>[
                Text(
                  'Praias',
                  style: GoogleFonts.getFont("Jost", fontSize: 26),
                ),
              
                _Lista(),
</code>

<p>> Criando o card das ongs e direcionando para a pagina main enquanto altera o valor do index para o index das ongs</p>
<code>Container(
                  margin: const EdgeInsets.all(40),
                  child: SizedBox(
                    width: 293,
                    height: 84,
                    child: TextButton.icon(
                        onPressed: () {
                          cont = 0;
                          pag = 1;
                          Navigator.push(context, MaterialPageRoute(builder: (context) => MainApp()));;
                        },
                        icon: const Icon(Icons.groups_2, size: 70),
                        label: const Text("ONG's: Saiba Mais",
                            style: TextStyle(fontSize: 20,),
                            softWrap: true
                            ),                            
                        style: TextButton.styleFrom(
                            foregroundColor: Colors.black,
                            backgroundColor: Colors.white,
                            shape: const RoundedRectangleBorder(
                                borderRadius:
                                    BorderRadius.all(Radius.circular(8))),
                            side: const BorderSide(color: Colors.black))),
                  ),
                )
              ],
            ),
            ), 
          );
</code>
<p>> Cria um looping interno com o número de repetições igual ao número de itens da lista "praias" e chama "_Praia" a cada repetição</p>
<code>Widget _Lista (){
          return Material(
            color: const Color.fromARGB(255, 255, 250, 206),
            child: Expanded(
            child:ListView.builder(
         itemCount: praias.length,
         shrinkWrap: true,
        itemBuilder: (BuildContext ctx, index){
          return _Praia(index);
        },
                ))
      );}
</code>

<p>> Criando o card modelo para as praias e passando o item com index na rota com a próxima página que chama praiaInfo</p>

<code>Widget _Praia(int index){
        return Container(
                  margin: const EdgeInsets.all(30),
                  child: Row(
                    children: <Widget>[
                      Image.asset(praias[index].Img),
                      Column(
                        children: <Widget>[
                          Text(
                            praias[index].Nome,
                            style: GoogleFonts.getFont("Jost", fontSize: 16),
                          ),
                          TextButton.icon(
                              style: TextButton.styleFrom(
                                foregroundColor: Colors.black,
                              ),
                              onPressed: () {Navigator.push(context, MaterialPageRoute(builder: (context) => const praiaInfo(), settings: RouteSettings(arguments: praias[index])));},
                              icon: const Icon(Icons.location_on),
                              label: const Text('Clique para localização')),
                        ],
                      )
                    ],
                  ),
          );
      }
  }

</code>

## praiasInfo.dart
<p>> Importando dependências, montando a estrutura básica em Stateless Widget e coletando dados advindos da página anterior por contexto de navegação no modelo da classe praias</p>
<code>import 'package:cleany_beaches/Praia.dart';
import 'package:flutter/material.dart';
import 'package:google_fonts/google_fonts.dart';
import 'package:url_launcher/url_launcher_string.dart';



void PraiaInfo() {
  runApp(const praiaInfo());
}

class praiaInfo extends StatelessWidget {
  const praiaInfo({super.key});

@override
  Widget build(BuildContext context) {
    final praia = ModalRoute.of(context)!.settings.arguments as Praia;
    return Scaffold(
      backgroundColor: const Color.fromARGB(255, 255, 250, 206),
       appBar: AppBar(
            title: const Text('Cleany Beaches'),
            backgroundColor: const Color.fromARGB(255, 0, 186, 243),
            titleTextStyle: GoogleFonts.homenaje(fontSize: 35),
          ),
</code>

<p>> Adicionando containers para reter o conteúdo formatado no lugar correto e adicionando ao layout as informações coletadas do objeto recebido</p>
<code>  child: SingleChildScrollView(
              child: Column(
                children: [
                  Container(
                  padding: const EdgeInsets.only(top: 10, bottom: 10),
                  child: Center(child: Text(praia.Nome, style: GoogleFonts.getFont("Jost", fontSize: 33)),
                  )
                  ),
                  Container(
                    padding: const EdgeInsets.all(32),
                    child: Center(
                      child: Image.asset(praia.Img, scale: 0.50,)
                    ) 
                  ),

                  Container( 
                      alignment: Alignment.center,
                      padding: const EdgeInsets.all(32.0),
                      height: 250,
                      width: 400,
                      decoration: const BoxDecoration(borderRadius: BorderRadius.all(Radius.circular(30)),
                      color: const Color.fromARGB(255, 255, 254, 236),),
                      child: Text(
                        praia.Rota,
                        textAlign: TextAlign.center,
                        style: GoogleFonts.getFont("Jost", fontSize: 18),
                      ),
                    ),
</code>

<p>> Chamando o Widget de "_ConditionTag", adicionando o municipio e iniciando o código do botão de localização</p>
<code>_ConditionTag(praia.Condicao),
                    Container(
                      alignment: Alignment.centerLeft,
                      padding: const EdgeInsets.only(bottom: 20, top: 10),
                      margin: const EdgeInsets.only(left: 50),
                      child: Text('Municipio: ' + praia.Mun, style: const TextStyle(fontSize: 18))
                    ),

                    Container(
                        alignment: Alignment.center,
                      padding: const EdgeInsets.all(8.0),
                      width: 400,
                      decoration: const BoxDecoration(borderRadius: BorderRadius.all(Radius.circular(30)),
                      color: const Color.fromARGB(255, 255, 254, 236),),
</code>

<p>> personalizando o botão e usando um método para ele acessar o link da localização no Maps</p>
<code>child: Row(
                          children: [
                            Center( child: 
                            TextButton.icon(onPressed: () => launchUrlString(praia.LinkMaps), 
                            icon: const Icon(Icons.location_on, size: 70,), 
                            label: const Text ('Clique para Localização',
                            style: TextStyle(fontSize: 25, fontFamily: 'Jost'),),
                            style: TextButton.styleFrom(
                            foregroundColor: Colors.black,
                            ),
                            )
                            ),
                          ],
                        ),
                      
                    ),

  
                ]
              )
            ),
          ),
    );
  }
</code>
<p>> Realizando as verificações das condições da praia e convertendo para o valor certo e para a visualização do usuário</p>
<code>String Condicao(bool Cond){
    if(Cond){
      return 'Própria'; 
    }
    else{
      return 'Imprópria';
    }
  }

  Color Cor(bool Cond){
    if(Cond){
      return Colors.green; 
    }
    else{
      return Colors.red;
    }
  }

  Widget _ConditionTag(bool Cond){
    String CondS = Condicao(Cond);
    return Container(
      alignment: Alignment.centerLeft,
      padding: const EdgeInsets.only(top: 20, bottom: 10),
      margin: const EdgeInsets.only(left: 50),
      child: Text('Condição: $CondS', style: TextStyle(color: Cor(Cond), fontSize: 18))
    );
  }
}
</code>

## sobre.dart
<p>> Criando a estrutura básica em Statefull Widget, removendo o banner de debug e montando o container com as informações sobre a Cleany Beaches, o personalizando</p>

<code>import 'package:flutter/material.dart';
import 'package:flutter/widgets.dart';
import 'package:google_fonts/google_fonts.dart';

void sobre() {
  runApp(const MaterialApp (title: "Cleany Beaches",
  home: Sobre(),));
}

class Sobre extends StatefulWidget {
  const Sobre({super.key});


  @override
  SOBRE createState() => SOBRE();
}

class SOBRE extends State<Sobre> {
  @override
  Widget build(BuildContext context) {

    return MaterialApp(
      debugShowCheckedModeBanner: false,
        home: Scaffold(
          backgroundColor: const Color.fromARGB(255, 255, 250, 206),
          //Body
          body: Center(
            child: Container( 
                      alignment: Alignment.center,
                      padding: const EdgeInsets.all(32.0),
                      color: const Color.fromARGB(255, 255, 254, 236),
                      width: MediaQuery.of(context).size.width * 90 /100,
                      height: MediaQuery.of(context).size.height * 80 /100,
                      child: Text(
                        textAlign: TextAlign.center,
                        '''Nós somos uma organização sem fins lucrativos que tem como objetivo recrutar novos trabalhadores voluntários para as tão importantes ONG’s ambientais marítimas e litorâneas. 
Nosso aplicativo também inclui informações sobre as praias mais próximas de você e referências de como chegar a esses lugares maravilhosos''',
                        style: GoogleFonts.getFont("Jost", fontSize: 30),
                      ),
                    ),
          )
        )

          );}}
</code>
## Praia.dart
<p>>Criando a classe, definindo os atributos e criando o método principal</p>

<code>class Praia
{
  final int Id;
  final String Nome;
  final String Img; 
  final bool Condicao; 
  final String Rota; 
  final String LinkMaps;
  final String Mun; 

  const Praia(this.Id, this.Nome, this.Img, this.Condicao, this.Rota, this.LinkMaps, this.Mun);
}
</code>

## ong.dart
<p>>Criando a classe, definindo os atributos e criando o método principal</p>

<code>class ONG
{
  final int Id;
  final String Nome;
  final String Img; 
  final String Instagram; 
  final String Facebook; 
  final String Email; 
  final String Site; 
  final int Telefone;
  final Color corFundo;
  final Color corText;
  final String atuacao;

  const ONG(this.Id, this.Nome, this.Img, this.Instagram, this.Facebook, this.Email, this.Site, this.Telefone, this.corFundo, this.corText, this.atuacao);
}
</code>

## ongsPags.dart

<p>> Criando a estrutura básica em Statefull Widget</p>
<code>import 'package:flutter/material.dart';
import 'package:flutter/widgets.dart';
import 'package:cleany_beaches/ong.dart';
import 'package:url_launcher/url_launcher_string.dart';

void ongsPags() {
  runApp(const MaterialApp(
    title: "Cleany Beaches",
    home: ongsPag(),
  ));
}

class ongsPag extends StatefulWidget {
  const ongsPag({super.key});

  @override
  ongsPAG createState() => ongsPAG();
}
</code>
<p>> Criando uma lista com objetos praia usando a classe "ONG"</p>
<code>
const List<ONG> ongs = [
  ONG(
      1,
      'ONG Esmeralda',
      'img/imgONGE.png',
      'https://www.instagram.com/ong.esmeralda/',
      '',
      '',
      'https://www.ongesmeralda.com.br',
      0,
      Color.fromARGB(255, 217, 209, 117),
      Colors.black,
      'Litoral Norte'),
  ONG(
      2,
      'Sea Shepherd Brasil',
      'img/imgONGSS.png',
      'https://www.instagram.com/seashepherdbrasil/',
      '',
      '',
      'https://seashepherd.org.br/sea-shepherd-brasil/',
      0,
      Color.fromARGB(255, 128, 128, 128),
      Colors.white,
      'Litoral Norte'),
  ONG(
      3,
      'ONG Ecomov',
      'img/imgONGeco.png',
      '',
      'https://www.facebook.com/ecomov/?locale=pt_BR',
      'https://mail.google.com/mail/u/0/?hl=pt-BR#inbox?compose=CllgCJfscpJPHnGVzbgNlfMSkZHzzpnQshdhXwkPLlZgDllnTkthZCnGrSTQDLhnvDWCJPHbwjV',
      '',
      0,
      Color.fromARGB(255, 5, 32, 123),
      Colors.white,
      'Baixada Santista'),
  ONG(
      4,
      'Surf Limpeza',
      'img/imgONGSL.png',
      'https://www.instagram.com/surflimpeza/?hl=pt',
      'https://www.facebook.com/surflimpeza/',
      'https://mail.google.com/mail/u/0/?hl=pt-BR#inbox?compose=GTvVlcSGMvbcSJQMHrSCXNlkkqjtDQQShJxKjpzkMgBVFFJsxPgttWHDQVzdwNvgFJTndzHxrzDPB',
      '',
      0,
      Color.fromARGB(255, 98, 139, 149),
      Colors.white,
      'Baixada Santista'),
  ONG(
      5,
      'ONG Formiguinhas da Praia',
      'img/imgONGF.png',
      'https://www.instagram.com/formiguinhasdapraia/',
      'https://www.facebook.com/p/Formiguinhas-da-Praia-100083835773071/',
      'https://mail.google.com/mail/u/0/?hl=pt-BR#inbox?compose=HfxTvNsgmcMmkdngtFSCVZlXsjBlxCRZvNTKtDFsvfJSpMJzfTClfVjmjWhgmswrZPPZZNBqJZZQHKStbpkTDFspRtjDzBgTcGtRZrjWLCnrNLnDMTBVTKsWcHPztPcdvcLPTXDXgfCQCHsgtdrpRBGlVKchrnjJcdrlgg',
      '',
      5513997284132,
      Color.fromARGB(255, 0, 88, 185),
      Colors.white,
      'Litoral Sul'),
  ONG(
      6,
      'Instituto Terra&Mar',
      'img/imgONGITM.png',
      'https://www.instagram.com/institutoterraemar/',
      'https://www.facebook.com/institutoterraemar',
      'https://mail.google.com/mail/u/0/?hl=pt-BR#inbox?compose=DmwnWrRrmJblVBvnJgHrrNZmmrjpKfbTDHwFzDZqDtCGRkGfdjpQtwqZCqvbjFVHhXRHxDZxMJLb',
      '',
      5512981254317,
      Color.fromARGB(255, 0, 26, 113),
      Colors.white,
      'Litoral Norte'),
  ONG(
      7,
      'Mar Limpo',
      'img/imgONGML.png',
      'https://www.instagram.com/mar_limpo',
      'https://www.facebook.com/MarLimpoBrasil/',
      'https://mail.google.com/mail/u/0/?hl=pt-BR#inbox?compose=CllgCJfmrkhLbwpTMKCWRkgQgxrPvVmcJkCTLznbfSWrnzDzpBGMrSnNCNpdMnrQNrJMtXjDnfg',
      '',
      5512981684217,
      Colors.white,
      Colors.black,
      'Litoral Norte'),
  ONG(
      8,
      'Instituto EcoFaxina',
      'img/imgONGIEco.png',
      'https://www.instagram.com/ecofaxina/',
      'https://www.facebook.com/ecofaxina?_rdc=2&_rdr',
      'https://mail.google.com/mail/u/0/?hl=pt-BR#inbox?compose=CllgCJlJVSLKQSwqNJlnbWZvXGBtFPJBBcjFGHgDvVRmZRkXshCdVGgxVSlnpmfxndJLCvDKdjB',
      '',
      551333012391,
      Color.fromARGB(255, 0, 107, 163),
      Colors.white,
      'Baixada Santista'),
];
</code>

<p>> Iniciando a construção da página, removendo o banner debug, adicionando um ScrollView e criando um looping interno com o número de repetições dos elementos da lista e chamando o widget "_OngLista"</p>
<code>class ongsPAG extends State<ongsPag> {
  @override
  Widget build(BuildContext context) {

    return MaterialApp(
      debugShowCheckedModeBanner: false,
        home: Scaffold(
          backgroundColor: const Color.fromARGB(255, 255, 250, 206),
          //Body
          body: Container(
            child: SingleChildScrollView(
              child: Column(
                children: <Widget>[
                  Material(
                      color: const Color.fromARGB(255, 255, 250, 206),
                      child: Expanded(
                      child:ListView.builder(
                      itemCount: ongs.length,
                      shrinkWrap: true,
                      itemBuilder: (BuildContext ctx, index){
                        return _OngLista(ongs[index]);
                      }
                    )
                  ))
                ],
              ),
            )
          )
          
        )

          );}
</code>

<p>> a função do Widget _OngLista Recebe o objeto "ongs" e retorna um container com as informações básicas das ongs e por fim chamando a função de inicialização de inserção dos contatos das ongs</p>
<code>  Widget _OngLista(ONG ongs){
    return Container(
      padding: EdgeInsets.only(top: MediaQuery.of(context).size.height * 9 / 100, bottom: MediaQuery.of(context).size.height * 3 / 100),
      decoration: BoxDecoration(
        border: Border.all(color: Colors.black, width: 3),
        color: ongs.corFundo,
      ),
      width: MediaQuery.of(context).size.width,
      child: Column(
        children: [
          Row(
            children: [
              Container(
                padding: EdgeInsets.only(left: MediaQuery.of(context).size.width / 20, right: MediaQuery.of(context).size.width / 10),
                child: Image.asset(ongs.Img, width: MediaQuery.of(context).size.width * 7 / 40),
              ),
              Column(
                children: [
                  Text(ongs.Nome, style: TextStyle(color: ongs.corText, fontSize: 20, fontWeight: FontWeight.bold)),
                  Text('- Atua no ' + ongs.atuacao, style: TextStyle(color: ongs.corText),),
                ],
              ),
            ],
          ),
          _initV(ongs),
        ],
      ),
    );
  }
</code>

<p>>verifica a cor do texto e chama as funções de inserção de contato em linha baseado na cor do texto</p>
<code>Widget _initV(ONG ongs){
    if(ongs.corText == Colors.black){
     return Row(
        mainAxisAlignment: MainAxisAlignment.spaceBetween,
     children: [_VerificarSiteB(ongs.Site),
              _VerificarInstaB(ongs.Instagram),
              _VerificarFaceB(ongs.Facebook),
              _VerificarEmailB(ongs.Email),
              _VerificarTelB(ongs.Telefone)]); 
    }
    else{
      return Row(
        mainAxisAlignment: MainAxisAlignment.spaceBetween,
     children: [_VerificarSite(ongs.Site),
              _VerificarInsta(ongs.Instagram),
              _VerificarFace(ongs.Facebook),
              _VerificarEmail(ongs.Email),
              _VerificarTel(ongs.Telefone)]);
    }
  }
</code>

<p>> As próximas funções retornam os ícones clicáveis com navegação, a estrutura Condicional faz com que, se a ONG tiver a forma de contato, a página do contato da ONG é aberta, caso a ONG não tenha, ele chamará a função "_Aviso"</p>
<p>OBS: Como não existe um ícone flutter próprio para instagram e facebook, foi usado Imagem asset em ícone por uma função intermediaria que verificada por meio de uma String chave qual função a estava chamando e adicionar o ícone certo</p>

<code>
  Widget _VerificarEmailB(String Email){
    if(Email != ''){
      return IconButton(onPressed: () => launchUrlString(Email), icon: const Icon(Icons.email, color: Colors.black, size: 40));
    }
    else{
      return IconButton(onPressed: (){
        _Aviso('Endereço de Email');
      }, icon: const Icon(Icons.email, color: Colors.black, size: 40));
    }
  }
  Widget _VerificarInstaB(String Insta){
    if(Insta != ''){
      return IconButton(onPressed: () => launchUrlString(Insta), icon: _imgToIconB('Insta'));
    }
    else{
      return IconButton(onPressed: (){
        _Aviso('Instagram');
      }, icon: _imgToIconB('Insta'));
    }
  }

  ImageIcon _imgToIconB(String v){
    if(v == 'Insta'){
      return const ImageIcon(AssetImage('img/instagram.png'), size: 40, color: Colors.black,); 
    }
    else{
      return const ImageIcon(AssetImage('img/facebook.png'), size: 40, color: Colors.black); 
    }
  }

  Widget _VerificarFaceB(String Face){
    if(Face != ''){
      return IconButton(onPressed: () => launchUrlString(Face), icon: _imgToIconB('Face'));
    }
    else{
      return IconButton(onPressed: (){
        _Aviso('Facebook');
      }, icon: _imgToIconB('Face'));
    } 
  }

  Widget _VerificarTelB(int Tel){
    if(Tel != 0){
      return IconButton(onPressed: () => launchUrlString('tel://$Tel'), icon: const Icon(Icons.phone, size: 40, color: Colors.black,),);
    }
    else{
      return IconButton(onPressed: (){
        _Aviso('Telefone');
      }, icon: const Icon(Icons.phone, size: 40, color: Colors.black,),);
    } 
  }

  Widget _VerificarSiteB(String Site){
    if(Site != ''){
      return IconButton(onPressed: () => launchUrlString(Site), icon: const Icon(Icons.web, color: Colors.black, size: 40));
    }
    else{
      return IconButton(onPressed: (){
        _Aviso('WebSite');
      }, icon: const Icon(Icons.web, color: Colors.black, size: 40));
    } 
  }

  Widget _VerificarEmail(String Email){
    if(Email != ''){
      return IconButton(onPressed: () => launchUrlString(Email), icon: const Icon(Icons.email, color: Colors.white, size: 40));
    }
    else{
      return IconButton(onPressed: (){
        _Aviso('Endereço de Email');
      }, icon: const Icon(Icons.email, color: Colors.white, size: 40));
    }
  }
  Widget _VerificarInsta(String Insta){
    if(Insta != ''){
      return IconButton(onPressed: () => launchUrlString(Insta), icon: _imgToIcon('Insta'));
    }
    else{
      return IconButton(onPressed: (){
        _Aviso('Instagram');
      }, icon: _imgToIcon('Insta'));
    }
  }

  ImageIcon _imgToIcon(String v){
    if(v == 'Insta'){
      return const ImageIcon(AssetImage('img/instagram.png'), size: 40, color: Colors.white,); 
    }
    else{
      return const ImageIcon(AssetImage('img/facebook.png'), size: 40, color: Colors.white); 
    }
  }

  Widget _VerificarFace(String Face){
    if(Face != ''){
      return IconButton(onPressed: () => launchUrlString(Face), icon: _imgToIcon('Face'));
    }
    else{
      return IconButton(onPressed: (){
      _Aviso('Facebook');
      }, icon: _imgToIcon('Face'));
    } 
  }

  Widget _VerificarTel(int Tel){
    if(Tel != 0){
      return IconButton(onPressed: () => launchUrlString('tel://$Tel'), icon: const Icon(Icons.phone, size: 40, color: Colors.white,),);
    }
    else{
      return IconButton(onPressed: (){
        _Aviso('Telefone');
      }, icon: const Icon(Icons.phone, size: 40, color: Colors.white,),);
    } 
  }


  Widget _VerificarSite(String Site){
    if(Site != ''){
      return IconButton(onPressed: () => launchUrlString(Site), icon: const Icon(Icons.web, color: Colors.white, size: 40));
    }
    else{
      return IconButton(onPressed: (){
        _Aviso('WebSite');  
      }, icon: const Icon(Icons.web, color: Colors.white, size: 40));
    } 
  }
</code>

<p>> inicia o Widget "_Aviso" que coleta a String enviada pela função que chamou. a função cria um elemento AlertDialog para aparecer na tela do usuário informando que a ONG não possui a modalidade de contato solicitada e criando um botão para fechar a caixa de diálogo</p>
<code> void _Aviso(String Rede){
    showDialog(
      context: context,
      builder: (BuildContext context) {
        return AlertDialog(
          title: Text('Essa ONG não possui $Rede'),
          actions: <Widget>[
            TextButton(
              child: const Text("Fechar"),
              onPressed: () {
                Navigator.of(context).pop();
              },
            ),
          ],
        );
      },
    );
  }
};

</code>

# VÍDEO DO PROJETO 

https://github.com/user-attachments/assets/62d4f1e7-aa85-4d6d-bc93-6a20cfb26181

