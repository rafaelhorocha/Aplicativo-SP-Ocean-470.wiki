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
