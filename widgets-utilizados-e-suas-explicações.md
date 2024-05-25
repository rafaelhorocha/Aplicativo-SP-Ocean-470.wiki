Segue abaixo todos os widgets utilizados nas telas dessa aplicação:

### Text
- text: que será utlizado nas frases e titulos da aplicação. Esse widget foi utilizado na tela de abertura, na tela inicial, na tela de atividades, na tela de feedback, na tela de descrição das praias e na tela de descrição das atividades. O 'Text' possui os principais parâmetros sendo, "data" que é o Texto a ser exibido, "style" sendo a estilização do texto, o paramêtro "textAlign" alinhando o texto, o "overflow" que é quando o texto é maior que o espaço disponível e o "maxLines" sendo o número máximo de linhas, sendo esses os principais parâmetros do widget text. A implementação padrão desse widget consiste, por exemplo, em:

Text(
  'texto inserido',
  style: TextStyle(
    fontSize: 50,
    color: Colors.blue,
  ),
  textAlign: TextAlign.center,
  maxLines: 3,
)

### Image

- Image: Que mostrará as imagens utilizadas na aplicação, Esse widget foi utilizado na tela de abertura, na tela inicial, na tela de feedback, na tela de descrição das praias e na tela de descrição das atividades. Com paramêtros como 'image' que representa a imagem a ser mostrada, o 'width' que é a largura da imagem, o 'eight' que representa a altura da imagem, o 'fit' que define como a imagem deve ser ajustada dentro do espaço e o 'alignment' que é o alinhamento da imagem dentro do espaço, sendo os principais paramêtros desse widget. O widget Image também pode ser implementado com a sintaxe padrão, por exemplo:

Image(
  image: AssetImage('assets/imagem.png'),
  width: 500,
  height: 100,
)

### Button

- Button: Widget interativo que permite executar interações, será utilizado nos botões do aplicativo principalmente para pular para a próxima tela. Esse widget foi utilizado na tela de abertura, na tela inicial, na tela de atividades, na tela de feedback, na tela de descrição das praias e na tela de descrição das atividades. Possui como principais parâmetros, o "onPressed" que chama uma função ao pressionar o botão, o 'child' que será o conteúdo do botão, normalmente o widget Text (com  texto "começar", em nosso caso) e o paramêtro 'style' que é o estilo do botão, como as características visuais, sendo esses os principais paramêtros do button. Esse widget pode ser implementado, por exemplo, com essa sintaxe padrão:

TextButton(
  onPressed: () {
    // Ação ao pressionar o botão
  },
  child: Text('Botão'),
)

### Icon

- Icon: Widget utilizado para mostrar icones padrões da biblioteca do flutter, Esse widget foi utilizado na tela de abertura, na tela inicial, na tela de atividades, na tela de feedback, na tela de descrição das praias e na tela de descrição das atividades. Possui parâmetros como o 'Icon' que é o ícone a ser exibido, o 'double' que define o tamanho do ícone, o 'Color' que define a cor do ícone, a 'semanticLabel' que representa uma descrição para o ícone usada para acessibilidade e o 'TextDirection' que define a direção do texto, sendo os principais paramêtros utilizados. O widget Icon pode ser implementado com a sintaxe padrão, por exemplo: 

Icon(
  Icons.favorite,
  size: 10.0,
  color: Colors.white,
)

### TextField

- Textfied: é um widget utilizado como campo de entrada de texto, para que o usuário possa inserir e alterar os dados, sendo utilizado na aplicação como barra de pesquisa, e possuindo parametros como 'controller' que é um controlador de edição que controla o texto que está sendo editado, o 'decoration' que é a decoração para o campo de texto, o 'onChanged' sendo uma função de retorno de chamada sempre que o texto no campo de texto é alterado, o 'onSubmitted' sendo uma função de retorno que é chamada quando a submissão do texto é confirmada e o 'obscureText' que quando é verdadeiro, o texto digitado será obscurecido, sendo esses os principais paramêtros utilizados nesse widget de Textfield. O widget Textfield também pode ser implementado através da sintaxe padrão como exemplo:

TextField(
  controller: _controller,
  decoration: InputDecoration(
    labelText: 'Digite algo',
    hintText: 'Digite aqui',
    prefixIcon: Icon(Icons.search),
    suffixIcon: IconButton(
      icon: Icon(Icons.clear),
      onPressed: () {
        _controller.clear();
      },
    ),
  ),
  onChanged: (value) {
  },
  onSubmitted: (value) {
  },
)

### BottomNavigationBar

- BottomNavigationBar: Widget utilizado para criar uma barra de navegação na parte inferior da inferior da tela. Possui como principais paramêtros, o 'items' que é uma lista de BottomNavigationBarItem, que define os itens da barra de navegação, o 'onTap' que é uma função de retorno de chamada quando um item na barra de navegação é pressionado, o currentIndex, que é o índice do item atualmente selecionado na barra de navegação, o selectedItemColor sendo a cor dos ícones e rótulos dos itens selecionados na barra de navegação e o 'unselectedItemColor' que é a cor dos ícones e rótulos dos itens não selecionados na barra de navegação. Esse widget pode ser implementado com o exemplo de sintaxe padrão:

BottomNavigationBar(
  items: const <BottomNavigationBarItem>[
    BottomNavigationBarItem(
      icon: Icon(Icons.home),
      label: 'Início',
    ),
    BottomNavigationBarItem(
      icon: Icon(Icons.search),
      label: 'Buscar',
    ),
    BottomNavigationBarItem(
      icon: Icon(Icons.settings),
      label: 'Configurações',
    ),
  ],
  currentIndex: _selectedIndex,
  selectedItemColor: Colors.red,
  onTap: _onItemTapped,
)

### Container

- Container: Widget que pode armazenar vários widgets dentro dele, sendo um dos mais utilizados no flutter. Esse widget possui paramêtros como o 'alignment' que Controla o alinhamento do child dentro do container, o padding que define a quantidade de espaço em torno do child, a 'margin' que define a quantidade de espaço em torno do container, a 'color' definindo a cor de fundo do container, o 'decoration' sendo um BoxDecoration que permite personalizar a aparência do container, o 'width' definindo a largura do container, o 'height' definindo a altura do container e os 'constraints' que restringem o tamanho máximo e mínimo do container. esses são os principais paramêtros desse widget, que pode ser aplicado usando a sintaxe padrão de implementação como exemplo: 

Container(
  width: 100,
  height: 200,
  color: Colors.red,
  margin: EdgeInsets.all(15),
  padding: EdgeInsets.symmetric(horizontal: 27, vertical: 10),
  alignment: Alignment.center,
  child: Text(
    'texto inserido',
    style: TextStyle(color: Colors.black),
  ),
)


