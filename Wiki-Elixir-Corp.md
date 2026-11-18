
# Elixir Corp

## Sobre o projeto

O **Elixir Corp** é um aplicativo desenvolvido utilizando **Flutter e Dart**, com o objetivo de apresentar informações sobre a empresa e seus projetos de maneira interativa e organizada.

O aplicativo reúne diferentes páginas informativas, incluindo a história da empresa, os personagens, o mascote, a apresentação do projeto e a equipe de desenvolvimento.

Sua interface utiliza uma identidade visual baseada em tons de roxo, com cartões, imagens, elementos interativos e recursos de navegação que proporcionam uma experiência intuitiva ao usuário.

## Tecnologias utilizadas

| Tecnologia | Função |
|---|---|
| **Flutter** | Framework utilizado para o desenvolvimento da interface e estrutura do aplicativo. |
| **Dart** | Linguagem de programação utilizada para implementar a lógica e os componentes do sistema. |
| **JSON** | Formato utilizado para armazenar e organizar as informações dos personagens e conteúdos das páginas. |
| **Material Design** | Utilizado como base para os componentes visuais e elementos de navegação. |

## Referências e base de desenvolvimento

O desenvolvimento do Elixir Corp teve como ponto de partida a estrutura de um aplicativo Flutter desenvolvido anteriormente para o projeto *Querida, Encolhi as Crianças*.

O projeto original serviu como referência para a organização das telas, navegação entre páginas, disposição dos elementos visuais e implementação do carrossel de personagens.

**Projeto utilizado como referência:**

[Querida, Encolhi as Crianças — GitHub](https://github.com/MariaCaetanoRizzo/flutter_filme_1.git)

A partir dessa estrutura inicial, foram realizadas adaptações para atender às necessidades, à identidade visual e às funcionalidades específicas do Elixir Corp.

### Principais modificações

- Reformulação da identidade visual e da paleta de cores.
- Adaptação das páginas e dos conteúdos apresentados.
- Reorganização dos elementos de navegação.
- Implementação do carregamento de informações por arquivos JSON.
- Criação e adaptação de componentes visuais.
- Desenvolvimento de páginas específicas para apresentar a história, o mascote, o projeto e a equipe.

> **Observação:** O projeto original foi utilizado como referência estrutural, mas o Elixir Corp possui adaptações próprias de interface, conteúdo e organização.

---

# Widgets utilizados

O projeto foi desenvolvido utilizando principalmente os widgets nativos do Flutter, disponíveis na biblioteca `Material`.

## 1. Estrutura e organização das telas

| Widget | Função |
|---|---|
| `MaterialApp` | Configura o aplicativo, o tema global e a navegação. |
| `Scaffold` | Define a estrutura básica das páginas. |
| `AppBar` | Cria a barra superior com o título e os elementos de navegação. |
| `PreferredSize` | Define o espaço reservado para componentes personalizados na barra superior. |
| `Container` | Cria áreas com cores, margens, bordas e sombras. |
| `Center` | Centraliza os elementos na tela. |
| `SizedBox` | Define dimensões e espaçamentos entre componentes. |
| `Column` | Organiza os elementos verticalmente. |
| `Row` | Organiza os elementos horizontalmente. |
| `Expanded` | Permite que um elemento ocupe o espaço disponível. |
| `Padding` | Adiciona espaçamento interno ao redor de um elemento. |
| `Stack` | Permite sobrepor elementos visuais, como imagens e camadas de cores. |

## 2. Navegação e interação

| Widget | Função |
|---|---|
| `TextButton` | Cria botões de texto utilizados na navegação. |
| `ElevatedButton` | Cria botões elevados para acessar outras páginas. |
| `ElevatedButton.icon` | Cria botões que combinam ícones e textos. |
| `IconButton` | Cria botões representados por ícones, utilizados principalmente no carrossel. |
| `Icon` | Exibe ícones, como setas de navegação e estrelas. |

## 3. Imagens e conteúdo visual

| Widget | Função |
|---|---|
| `Image.asset` | Exibe imagens armazenadas nos arquivos do projeto. |
| `Image.network` | Exibe imagens carregadas por meio de endereços da internet. |
| `ClipRRect` | Arredonda os cantos de imagens e outros elementos visuais. |
| `Text` | Exibe títulos, descrições e demais informações textuais. |

## 4. Listas e rolagem

| Widget | Função |
|---|---|
| `SingleChildScrollView` | Permite rolar páginas que possuem conteúdo maior que a área disponível na tela. |
| `ListView` | Organiza elementos em listas roláveis, como personagens e integrantes da equipe. |
| `PageView.builder` | Constrói o carrossel interativo de personagens, permitindo navegar entre diferentes páginas. |

## 5. Carregamento de dados

| Widget | Função |
|---|---|
| `FutureBuilder` | Atualiza a interface de acordo com o estado do carregamento assíncrono dos dados. |
| `CircularProgressIndicator` | Exibe um indicador visual enquanto os dados estão sendo carregados. |

---

# Widgets e componentes personalizados

Além dos widgets nativos, o projeto possui classes e funções próprias para organizar a interface e facilitar a reutilização de componentes.

| Componente | Responsabilidade |
|---|---|
| `MainApp` | Estrutura principal do aplicativo, responsável pela configuração inicial. |
| `PaginaDetalhes` | Estrutura reutilizável para apresentar conteúdos informativos. |
| `construirCardImagem()` | Função responsável pela criação de cartões de imagem com bordas arredondadas, sombras e tratamento de erros. |
| `HistoriaPage` | Página responsável pela apresentação da história. |
| `PersonagensPage` | Página que apresenta os personagens cadastrados. |
| `MascotePage` | Página dedicada à apresentação do mascote. |
| `ProjetoPage` | Página que apresenta as informações do projeto. |
| `EquipePage` | Página destinada à apresentação dos integrantes e suas responsabilidades. |

Esses componentes são combinados para construir uma interface organizada, com navegação entre páginas, apresentação de conteúdos dinâmicos, carregamento de arquivos JSON e exibição de imagens.

---

# Funcionalidades

## 1. Página inicial

A página inicial funciona como ponto central de navegação do aplicativo.

Nela, o usuário encontra:

- Logotipo do Elixir Corp.
- Apresentação da história da empresa.
- Carrossel interativo de personagens.
- Apresentação do mascote.
- Apresentação do projeto.
- Seção da equipe de desenvolvimento.

A página organiza essas informações em diferentes seções, permitindo que o usuário conheça os principais elementos do projeto sem precisar navegar inicialmente por diversas telas.

## 2. História

Apresenta informações relacionadas à origem e à trajetória da Elixir Corp.

O conteúdo é carregado dinamicamente a partir do arquivo `projeto.json`, permitindo organizar o título, a imagem principal e os parágrafos apresentados na página.

## 3. Personagens

Apresenta os personagens cadastrados no arquivo `arquivo.json`.

Cada personagem possui as seguintes informações:

| Campo | Descrição |
|---|---|
| ID | Identificação individual do personagem. |
| Nome | Nome do personagem. |
| Descrição | Informações e características do personagem. |
| Personagem principal | Indica se o personagem é o principal. |
| Imagem | Caminho ou endereço da imagem correspondente. |

A página inicial apresenta os personagens em um carrossel interativo, enquanto a página de personagens permite visualizar os registros em cartões individuais com imagem, nome e descrição.

**Limite de exibição:** O aplicativo limita a leitura e apresentação a até 16 personagens.

## 4. Mascote

Página destinada à apresentação do mascote do projeto, contendo título, imagem principal, descrição e informações complementares.

O conteúdo é obtido a partir do arquivo `projeto.json`, permitindo organizar as informações sem precisar modificar diretamente a estrutura visual da página.

## 5. Projeto

Apresenta informações gerais sobre a proposta e o desenvolvimento do projeto.

A página utiliza conteúdo armazenado em JSON, podendo apresentar:

- Título.
- Imagem.
- Parágrafos.
- Itens adicionais.

## 6. Equipe de desenvolvimento

Apresenta os integrantes responsáveis pelo desenvolvimento do projeto, incluindo suas imagens e respectivas funções.

A organização visual permite identificar os participantes e compreender suas responsabilidades dentro da equipe.

---

# Organização dos arquivos

A estrutura lógica utilizada pelo aplicativo organiza os arquivos de programação, imagens e dados em diretórios separados.

```text
elixir_guiamob/
│
├── assets/
│   ├── json/
│   │   ├── arquivo.json
│   │   └── projeto.json
│   │
│   └── img/
│       ├── logoelixir.png
│       ├── personagens/
│       └── imagens dos integrantes
│
├── lib/
│   └── main.dart
│
├── pubspec.yaml
├── pubspec.lock
└── README.md
```

> **Observação:** A estrutura acima representa a organização lógica dos recursos utilizados pelo aplicativo. Os diretórios e caminhos físicos devem corresponder aos cadastrados no `pubspec.yaml`.

---

# Funcionamento do sistema

## 1. Carregamento de dados

O aplicativo utiliza a biblioteca `dart:convert` para interpretar os arquivos JSON.

O carregamento dos arquivos é realizado por meio de `rootBundle.loadString()`, permitindo acessar os recursos disponibilizados nos assets do Flutter.

Após a leitura, os dados são convertidos em estruturas Dart utilizando `jsonDecode()`.

### Classes responsáveis pelos dados

| Classe | Responsabilidade |
|---|---|
| `Personagem` | Representa os dados individuais de cada personagem. |
| `ConteudoPagina` | Organiza as informações de uma página, incluindo título, imagem, parágrafos, itens e conteúdos complementares. |
| `ConteudoApp` | Reúne as informações das páginas História, Mascote e Projeto. |

## 2. Conversão dos dados

Após a leitura dos arquivos JSON, os dados são transformados em objetos Dart por meio dos métodos de conversão `fromJson()`.

Essa organização facilita o acesso às informações, evitando a necessidade de manipular diretamente estruturas JSON em cada página do aplicativo.

## 3. Otimização do carregamento

O projeto utiliza variáveis do tipo `Future` para armazenar os resultados das leituras dos arquivos JSON.

Dessa maneira, diferentes páginas podem reutilizar os dados carregados, reduzindo leituras desnecessárias e evitando repetir o processamento das mesmas informações.

## 4. Navegação

A navegação entre as páginas utiliza os recursos nativos do Flutter, principalmente `Navigator` e `MaterialPageRoute`.

As páginas são abertas por meio de botões presentes no menu superior e na página inicial.

O sistema também permite retornar à página anterior utilizando os mecanismos de navegação do aplicativo.

A utilização de rotas permite organizar a navegação sem precisar reconstruir toda a aplicação a cada mudança de página.

## 5. Carrossel de personagens

O carrossel utiliza o widget `PageView.builder`, acompanhado de um `PageController`.

Esse recurso permite apresentar os personagens individualmente e navegar entre eles por meio de gestos horizontais ou botões laterais.

### Características do carrossel

- Navegação horizontal por gestos.
- Botões para avançar e retroceder.
- Controle da posição atual por meio de `PageController`.
- Indicador da posição do personagem no formato `1 de 16`.
- Navegação circular, permitindo retornar ao primeiro personagem após o último e vice-versa.

## 6. Tratamento de imagens

O aplicativo possui uma função reutilizável chamada `construirCardImagem()`, responsável por padronizar a apresentação das imagens.

Essa função permite trabalhar com imagens armazenadas localmente e imagens carregadas pela internet.

Também possui tratamento de erros para substituir imagens que não puderem ser carregadas por uma imagem alternativa, utilizando o logotipo padrão do aplicativo.

A utilização de componentes reutilizáveis facilita a manutenção e mantém a consistência visual entre as diferentes páginas.

---

# Identidade visual

A interface do Elixir Corp utiliza uma paleta de cores baseada em tons de roxo, estabelecendo uma identidade visual consistente entre as páginas.

## Paleta de cores

| Elemento | Código hexadecimal |
|---|---|
| Roxo principal | `#6A1B9A` |
| Roxo dos botões | `#9B59B6` |
| Roxo escuro | `#35104F` |
| Roxo claro | `#F3E8FA` |

O design utiliza bordas arredondadas, sombras, cartões e imagens para organizar as informações e destacar os elementos importantes da interface.

A combinação desses recursos busca proporcionar uma experiência visual agradável e facilitar a identificação dos diferentes conteúdos do aplicativo.

---

# Equipe de desenvolvimento

O desenvolvimento do Elixir Corp contou com a participação de integrantes responsáveis por diferentes áreas do projeto.

| Integrante | Responsabilidade |
|---|---|
| Rihan de Jesus | Líder do grupo de TCC, desenvolvedor da Unity e artista. |
| Vinicius Abdala | Vice-líder, desenvolvedor Unity e back-end. |
| Gabriel Coutinho | Modelador 3D. |
| Maria Caetano Rizzo | Desenvolvedora mobile e desenvolvedora de personagem. |
| Arthur Paixão | Roteirista e desenvolvedor da documentação. |

---

# Considerações finais

O Elixir Corp foi desenvolvido utilizando Flutter e Dart, com uma estrutura que combina componentes reutilizáveis, navegação entre páginas e organização de dados por meio de arquivos JSON.

A utilização de modelos próprios para representar personagens e conteúdos informativos permite manter os dados separados da interface, facilitando a manutenção e a atualização das informações.

Além disso, a utilização de widgets nativos do Flutter, associada a componentes personalizados, possibilita construir uma interface organizada e adaptável às necessidades do projeto.

O aplicativo representa uma solução de apresentação institucional e informativa da Elixir Corp, reunindo em um único ambiente sua história, seus personagens, seu mascote, seu projeto e sua equipe.
