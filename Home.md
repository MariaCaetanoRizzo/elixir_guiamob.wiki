# Elixir Corp

## Sobre o projeto

O **Elixir Corp** é um aplicativo desenvolvido utilizando Flutter e Dart, com o objetivo de apresentar informações de um projeto de forma interativa e organizada.

O aplicativo reúne diferentes páginas informativas, incluindo a história, os personagens, o mascote, a apresentação do projeto e a equipe de desenvolvimento.

Sua interface utiliza uma identidade visual baseada em tons de roxo, com cartões, imagens e elementos de navegação que facilitam a experiência do usuário.

## Tecnologias utilizadas

- **Flutter:** framework utilizado para o desenvolvimento da interface.
- **Dart:** linguagem de programação utilizada no desenvolvimento.
- **JSON:** utilizado para armazenar e organizar as informações dos personagens e conteúdos das páginas.
- **Material Design:** utilizado como base para os componentes visuais e de navegação.

## Referências e base de desenvolvimento

O desenvolvimento do Elixir Corp teve como ponto de partida a estrutura de um aplicativo Flutter desenvolvido anteriormente para o projeto *Querida, Encolhi as Crianças*.

O projeto original foi utilizado como referência para a organização das telas, navegação entre páginas, disposição dos elementos visuais e implementação do carrossel de personagens.

**Projeto utilizado como referência:**  
[Querida, Encolhi as Crianças — GitHub](https://github.com/MariaCaetanoRizzo/flutter_filme_1.git)

A partir dessa base, foram realizadas adaptações e modificações para atender à identidade visual e às funcionalidades específicas do Elixir Corp.

Entre as principais alterações estão:

- Reformulação da identidade visual e da paleta de cores.
- Adaptação das páginas e dos conteúdos apresentados.
- Reorganização da navegação do aplicativo.
- Implementação e adaptação do carregamento de informações por arquivos JSON.
- Modificação dos componentes visuais para atender à proposta do projeto.

**Observação:** O projeto original foi utilizado como referência estrutural, servindo de base para o desenvolvimento das funcionalidades e adaptações próprias do Elixir Corp.

## Widgets utilizados

O projeto foi desenvolvido utilizando os widgets nativos do Flutter, principalmente os disponíveis na biblioteca `Material`.

### Estrutura e organização das telas

| Widget | Função |
|---|---|
| `MaterialApp` | Configura o aplicativo, o tema e a navegação. |
| `Scaffold` | Define a estrutura básica das páginas. |
| `AppBar` | Cria a barra superior com o título e o menu de navegação. |
| `PreferredSize` | Define o espaço reservado para o menu na barra superior. |
| `Container` | Cria áreas com cores, margens, bordas e sombras. |
| `Center` | Centraliza os elementos na tela. |
| `SizedBox` | Define dimensões e espaçamentos. |
| `Column` | Organiza os elementos verticalmente. |
| `Row` | Organiza os elementos horizontalmente. |
| `Expanded` | Faz um elemento ocupar o espaço disponível. |
| `Padding` | Adiciona espaçamento interno ao redor de um elemento. |
| `Stack` | Permite sobrepor elementos, como a camada escura sobre o logotipo. |

### Navegação e interação

| Widget | Função |
|---|---|
| `TextButton` | Cria os botões do menu de navegação. |
| `ElevatedButton` | Cria botões para acessar outras páginas. |
| `ElevatedButton.icon` | Cria botões que combinam ícones e textos. |
| `IconButton` | Cria botões com ícones, utilizados para navegar pelo carrossel. |
| `Icon` | Exibe ícones, como setas e estrelas. |

### Imagens e conteúdo visual

| Widget | Função |
|---|---|
| `Image.asset` | Exibe imagens armazenadas nos arquivos do projeto. |
| `Image.network` | Exibe imagens carregadas por meio de URLs. |
| `ClipRRect` | Arredonda os cantos de imagens e outros elementos. |
| `Text` | Exibe textos, títulos, descrições e informações. |

### Listas e rolagem

| Widget | Função |
|---|---|
| `SingleChildScrollView` | Permite rolar páginas que possuem conteúdo maior que a tela. |
| `ListView` | Exibe listas roláveis, como a relação de personagens e integrantes. |
| `PageView.builder` | Cria o carrossel interativo de personagens, permitindo navegar entre eles. |

### Carregamento de dados

| Widget | Função |
|---|---|
| `FutureBuilder` | Atualiza a interface conforme os dados dos arquivos JSON são carregados. |
| `CircularProgressIndicator` | Exibe um indicador visual enquanto os dados estão sendo carregados. |

### Widgets personalizados

Além dos widgets nativos, o projeto possui componentes próprios:

- `MainApp`: estrutura principal do aplicativo.
- `PaginaDetalhes`: estrutura reutilizável para as páginas de conteúdo.
- `construirCardImagem()`: função que cria imagens com bordas arredondadas, sombras e imagem alternativa em caso de erro.
- `HistoriaPage`: página de apresentação da história.
- `PersonagensPage`: página com a lista de personagens.
- `MascotePage`: página de apresentação do mascote.
- `ProjetoPage`: página de apresentação do projeto.
- `EquipePage`: página com os integrantes e suas funções.

Os widgets foram combinados para criar uma interface organizada, com navegação entre páginas, listas dinâmicas, carregamento de dados JSON e apresentação de imagens.

## Funcionalidades

### 1. Página inicial

A página inicial funciona como ponto central de navegação do aplicativo.

Nela, o usuário encontra:

- Logotipo do Elixir Corp.
- Seção de apresentação da história.
- Carrossel interativo de personagens.
- Apresentação do mascote.
- Apresentação do projeto.
- Seção da equipe de desenvolvimento.

### 2. História

Apresenta as informações relacionadas à história do projeto.

O conteúdo é carregado dinamicamente a partir do arquivo `projeto.json`.

### 3. Personagens

Apresenta os personagens cadastrados no arquivo JSON.

Cada personagem possui:

- ID de identificação.
- Nome.
- Descrição.
- Indicação de personagem principal.
- Caminho da imagem.

A página inicial apresenta os personagens em um carrossel interativo, enquanto a página de personagens utiliza cartões individuais com imagem, nome e descrição.

O aplicativo limita a leitura a 16 personagens.

### 4. Mascote

Página destinada à apresentação do mascote do projeto, contendo imagem, título, descrição e possíveis informações adicionais.

### 5. Projeto

Apresenta informações gerais sobre o desenvolvimento e a proposta do projeto.

### 6. Equipe de desenvolvimento

Apresenta os integrantes responsáveis pelo desenvolvimento, suas imagens e respectivas funções.

## Organização dos arquivos

Estrutura lógica identificada no código:

```text
assets/
├── json/
│   ├── arquivo.json
│   └── projeto.json
│
└── img/
    ├── logoelixir.png
    └── imagens dos integrantes e personagens

lib/
└── main.dart
```

*Observação: a estrutura acima representa a organização lógica identificada no código e pode variar conforme o repositório.*

## Funcionamento do sistema

### Carregamento de dados

O aplicativo utiliza a biblioteca `dart:convert` para interpretar os arquivos JSON.

O carregamento é realizado por meio de `rootBundle.loadString()`, permitindo acessar os arquivos disponibilizados nos assets do Flutter.

Os dados são convertidos em objetos por meio de métodos `fromJson()`.

As principais classes responsáveis por essa organização são:

- **Personagem:** representa os dados individuais de cada personagem.
- **ConteudoPagina:** organiza título, imagem, parágrafos e itens adicionais.
- **ConteudoApp:** reúne as informações de História, Mascote e Projeto.

### Otimização do carregamento

O projeto utiliza variáveis `Future` para armazenar os resultados das leituras dos arquivos JSON.

Dessa forma, diferentes páginas podem reutilizar os dados já carregados, evitando leituras desnecessárias.

### Navegação

A navegação entre as páginas utiliza o sistema de rotas do Flutter, por meio de `Navigator` e `MaterialPageRoute`.

As páginas são abertas por botões presentes no menu superior e na página inicial.

O usuário também pode retornar à página anterior por meio dos botões de voltar.

### Carrossel de personagens

O carrossel utiliza o componente `PageView.builder`, permitindo navegar entre os personagens por meio de gestos ou botões laterais.

Também apresenta um contador que informa a posição atual do personagem.

## Tratamento de imagens

O aplicativo possui uma função reutilizável chamada `construirCardImagem()`.

Ela permite trabalhar com imagens locais e imagens carregadas pela internet.

Também possui tratamento de erros para substituir imagens que não puderem ser carregadas pelo logotipo padrão do aplicativo.

## Identidade visual

A interface utiliza uma paleta de cores baseada em tons de roxo:

| Elemento | Código hexadecimal |
|---|---|
| Roxo principal | `#6A1B9A` |
| Roxo dos botões | `#9B59B6` |
| Roxo escuro | `#35104F` |
| Roxo claro | `#F3E8FA` |

O design utiliza bordas arredondadas, sombras e cartões para organizar as informações.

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
