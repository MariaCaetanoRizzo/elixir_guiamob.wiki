
# Elixir Corp

## Sobre o projeto

O **Elixir Corp** é um aplicativo desenvolvido utilizando Flutter e Dart, com o objetivo de apresentar informações sobre a empresa e seu projeto de maneira interativa e organizada.

O aplicativo reúne páginas informativas sobre a história da Elixir Corp, os personagens do universo de Eucaliptos, a apresentação do projeto e a equipe de desenvolvimento.

Sua interface utiliza uma identidade visual baseada em tons de roxo, com cartões, imagens, fontes personalizadas e elementos de navegação que facilitam a experiência do usuário.

## Tecnologias utilizadas

- **Flutter:** framework utilizado para o desenvolvimento da interface.
- **Dart:** linguagem de programação utilizada no desenvolvimento.
- **JSON:** utilizado para armazenar e organizar as informações dos personagens e conteúdos das páginas.
- **Material Design 3:** utilizado como base para os componentes visuais e de navegação.
- **Google Fonts locais:** fontes personalizadas armazenadas na pasta `fontes`.

## Referências e base de desenvolvimento

O desenvolvimento do Elixir Corp teve como ponto de partida a estrutura de um aplicativo Flutter desenvolvido anteriormente para o projeto *Querida, Encolhi as Crianças*.

A estrutura inicial foi utilizada como referência para a organização das telas, navegação entre páginas, disposição dos elementos visuais e implementação do carrossel de personagens.

**Projeto utilizado como referência:**

[Querida, Encolhi as Crianças — GitHub](https://github.com/MariaCaetanoRizzo/flutter_filme_1.git)

A partir dessa base, foram realizadas adaptações para atender à identidade visual e às funcionalidades específicas do Elixir Corp, incluindo:

- Reformulação da identidade visual e da paleta de cores.
- Adaptação das páginas e dos conteúdos apresentados.
- Reorganização da navegação do aplicativo.
- Implementação do carregamento de informações por arquivos JSON.
- Desenvolvimento de novos componentes visuais.
- Implementação de recursos para apresentação detalhada dos personagens.

## Widgets utilizados

O projeto foi desenvolvido utilizando widgets nativos do Flutter, principalmente os disponíveis na biblioteca `Material`.

### Estrutura e organização das telas

| Widget | Função |
|---|---|
| `MaterialApp` | Configura o aplicativo, o tema e a navegação. |
| `Scaffold` | Define a estrutura básica das páginas. |
| `AppBar` | Cria a barra superior com o título e os atalhos de navegação. |
| `PreferredSize` | Define o espaço reservado para os atalhos na barra superior. |
| `Container` | Cria áreas com cores, margens, bordas e sombras. |
| `Center` | Centraliza os elementos na tela. |
| `SizedBox` | Define dimensões e espaçamentos. |
| `Column` | Organiza os elementos verticalmente. |
| `Row` | Organiza os elementos horizontalmente. |
| `Expanded` | Faz um elemento ocupar o espaço disponível. |
| `Padding` | Adiciona espaçamento interno ao redor de um elemento. |
| `ConstrainedBox` | Define limites para as dimensões dos elementos. |
| `DecoratedBox` | Aplica decorações visuais, como gradientes. |
| `Stack` | Permite sobrepor elementos visuais. |
| `Positioned` | Posiciona elementos em locais específicos dentro de um `Stack`. |
| `CircleAvatar` | Exibe a imagem da logo em formato circular. |

### Navegação e interação

| Widget | Função |
|---|---|
| `InkWell` | Permite criar áreas interativas que respondem ao toque. |
| `IconButton` | Cria botões com ícones utilizados na navegação do carrossel. |
| `ElevatedButton.icon` | Cria botões que combinam ícones e textos. |
| `Icon` | Exibe ícones utilizados na interface. |
| `ExpansionTile` | Permite expandir informações adicionais sobre cada personagem. |

### Imagens e conteúdo visual

| Widget | Função |
|---|---|
| `Image.asset` | Exibe imagens armazenadas nos arquivos do projeto. |
| `Image.network` | Exibe imagens carregadas por meio de URLs. |
| `ClipRRect` | Arredonda os cantos de imagens e outros elementos. |
| `Text` | Exibe títulos, descrições e demais informações. |

### Listas e rolagem

| Widget | Função |
|---|---|
| `SingleChildScrollView` | Permite rolar páginas que possuem conteúdo maior que a tela. |
| `ListView` | Exibe listas roláveis e os atalhos horizontais de navegação. |
| `PageView.builder` | Cria o carrossel interativo de personagens. |

### Carregamento de dados

| Widget | Função |
|---|---|
| `FutureBuilder` | Atualiza a interface conforme os dados dos arquivos JSON são carregados. |
| `CircularProgressIndicator` | Exibe um indicador visual enquanto os dados estão sendo carregados. |

### Widgets e componentes personalizados

Além dos widgets nativos, o projeto possui componentes e funções próprios:

- `MainApp`: estrutura principal do aplicativo.
- `PaginaDetalhes`: estrutura reutilizável para as páginas de conteúdo.
- `HistoriaPage`: página de apresentação da história da Elixir Corp.
- `PersonagensPage`: página com a lista detalhada de personagens.
- `ProjetoPage`: página de apresentação da proposta do projeto.
- `EquipePage`: página com os integrantes e suas funções.
- `construirCardImagem()`: função que exibe imagens locais ou da internet, com tratamento de erros e imagem alternativa.
- `imagemSpritePersonagem()`: identifica a imagem utilizada no carrossel de personagens.
- `imagemRenderPersonagem()`: identifica a imagem utilizada na apresentação detalhada dos personagens.

Os componentes foram organizados para permitir reutilização de estruturas, facilitar a manutenção e manter a identidade visual consistente.

## Funcionalidades

### 1. Página inicial

A página inicial funciona como ponto central de navegação do aplicativo.

Nela, o usuário encontra:

- Logotipo da Elixir Corp.
- Apresentação visual do projeto.
- Seção de história.
- Carrossel interativo de personagens.
- Apresentação da proposta do projeto.
- Seção da equipe de desenvolvimento.

A navegação superior permite acessar diretamente as páginas disponíveis.

### 2. História

Apresenta informações sobre a origem da Elixir Corp, sua criação e o desenvolvimento de seus primeiros projetos.

O conteúdo é carregado dinamicamente a partir do arquivo `projeto.json`.

### 3. Personagens

Apresenta os personagens que fazem parte do universo de Eucaliptos.

As informações são armazenadas no arquivo JSON e organizadas por meio de uma estrutura de dados própria.

Cada personagem possui:

- ID de identificação.
- Nome.
- Descrição resumida.
- Descrição detalhada.
- Indicação de personagem principal.
- Caminho da imagem.

A página inicial apresenta os personagens em um carrossel interativo.

Na página de personagens, cada integrante do elenco é apresentado em um cartão com imagem, nome e descrição. O componente `ExpansionTile` permite expandir as informações e visualizar a descrição completa e uma imagem adicional do personagem.

O aplicativo limita a leitura a 16 personagens.

### 4. Projeto

Apresenta a proposta do trabalho de conclusão de curso, que envolve a utilização da gamificação como forma de interação com uma locadora de bicicletas e patinetes elétricos.

A experiência se passa na cidade fictícia de Eucaliptos, acompanhando o personagem Carlos Dias durante sua jornada pela cidade.

O conteúdo é carregado dinamicamente pelo arquivo `projeto.json`.

### 5. Equipe de desenvolvimento

Apresenta os integrantes responsáveis pelo desenvolvimento do projeto, suas imagens e respectivas funções.

## Organização dos arquivos

Estrutura lógica identificada no repositório:

```text
elixir_guiamob/
│
├── fontes/
│   ├── MomoTrust.ttf
│   └── Redact.ttf
│
├── img/
│   ├── personagens/
│   ├── rendersEucaliptos/
│   ├── logoelixir.png
│   └── imagens dos integrantes e do projeto
│
├── json/
│   ├── arquivo.json
│   └── projeto.json
│
├── lib/
│   └── main.dart
│
├── android/
├── ios/
├── linux/
├── macos/
├── web/
├── windows/
│
├── pubspec.yaml
└── README.md
```

*Observação: a estrutura apresenta as principais pastas e arquivos utilizados no desenvolvimento, sem listar todos os arquivos internos do repositório.*

## Funcionamento do sistema

### Carregamento de dados

O aplicativo utiliza a biblioteca `dart:convert` para interpretar os arquivos JSON.

O carregamento é realizado por meio de `rootBundle.loadString()`, permitindo acessar os arquivos disponibilizados nos assets do Flutter.

Os dados são convertidos em objetos por meio de métodos `fromJson()`.

As principais classes responsáveis por essa organização são:

- **Personagem:** representa os dados individuais de cada personagem.
- **ConteudoPagina:** organiza título, imagem, parágrafos, itens e figuras adicionais.
- **ConteudoApp:** reúne as informações utilizadas pelas páginas de História e Projeto.
- **FiguraConteudo:** representa imagens complementares acompanhadas de título e fonte.

### Otimização do carregamento

O projeto utiliza variáveis `Future` para armazenar os resultados das leituras dos arquivos JSON.

Dessa forma, diferentes partes do aplicativo podem reutilizar os dados já carregados, evitando leituras desnecessárias.

### Navegação

A navegação entre as páginas utiliza o sistema de rotas do Flutter, por meio de `Navigator` e `MaterialPageRoute`.

Os acessos são realizados pelos botões presentes na barra superior e nos cartões da página inicial.

O usuário também pode retornar à página anterior por meio dos botões de voltar.

### Carrossel de personagens

O carrossel utiliza o componente `PageView.builder`, permitindo navegar entre os personagens por meio de gestos ou botões laterais.

Também apresenta um contador que informa a posição atual do personagem.

A navegação possui animações e permite retornar ao primeiro personagem após alcançar o último.

### Apresentação detalhada dos personagens

Na página de personagens, o usuário pode expandir cada cartão para visualizar informações adicionais.

O componente `ExpansionTile` apresenta a descrição completa e uma imagem de renderização do personagem.

## Tratamento de imagens

O aplicativo possui uma função reutilizável chamada `construirCardImagem()`.

Ela permite trabalhar com imagens locais e imagens carregadas pela internet.

O código também utiliza imagens específicas para os sprites e renders dos personagens, organizadas por seus respectivos IDs.

Além disso, possui tratamento de erros para substituir imagens que não puderem ser carregadas pelo logotipo padrão do aplicativo.

## Identidade visual

A interface utiliza uma paleta de cores baseada em tons de roxo:

| Elemento | Código hexadecimal |
|---|---|
| Roxo principal | `#6A1B9A` |
| Roxo dos botões | `#9B59B6` |
| Roxo escuro | `#35104F` |
| Roxo claro | `#F3E8FA` |

O projeto também utiliza duas fontes personalizadas:

- **MomoTrust:** utilizada como fonte principal da interface.
- **Redact:** utilizada em títulos e elementos de destaque.

O design utiliza bordas arredondadas, sombras, gradientes e cartões para organizar as informações.

## Equipe de desenvolvimento

| Integrante | Responsabilidade |
|---|---|
| Rihan de Jesus | Líder do grupo de TCC, desenvolvedor da Unity e artista. |
| Vinicius Abdala | Vice-líder, desenvolvedor Unity e back-end. |
| Gabriel Coutinho | Modelador 3D. |
| Maria Caetano Rizzo | Desenvolvedora mobile e desenvolvedora de personagem. |
| Arthur Paixão | Roteirista e desenvolvedor da documentação. |

## Considerações finais

O Elixir Corp foi desenvolvido utilizando Flutter e Dart, com organização de dados em arquivos JSON e componentes reutilizáveis.

A separação entre os dados e a interface facilita a manutenção do aplicativo, permitindo atualizar informações e adicionar conteúdos sem precisar reconstruir toda a estrutura visual das páginas.