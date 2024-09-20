# ALTERAÇÕES:
## Main.dart:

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