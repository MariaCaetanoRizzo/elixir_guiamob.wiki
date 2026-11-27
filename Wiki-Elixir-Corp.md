
# Elixir Corp

## 1. Sobre o projeto

O **Elixir Corp** é um aplicativo desenvolvido utilizando Flutter e Dart, com o objetivo de apresentar informações sobre a empresa, seus projetos e o universo narrativo desenvolvido para o trabalho de conclusão de curso.

A aplicação funciona como um guia informativo e interativo, reunindo diferentes conteúdos relacionados à Elixir Corp, à empresa cliente EcoDrive e ao jogo narrativo Eucaliptos.

Por meio de uma interface organizada, o usuário pode conhecer a história da empresa, visualizar os personagens que fazem parte do universo do jogo, compreender a proposta do projeto e conhecer os integrantes responsáveis pelo desenvolvimento.

O aplicativo foi estruturado para apresentar informações textuais e visuais de maneira integrada, utilizando cartões, imagens, carrosséis, elementos de navegação e conteúdos carregados dinamicamente por arquivos JSON.

A identidade visual utiliza predominantemente tons de roxo, acompanhados de fontes personalizadas, bordas arredondadas, gradientes e elementos gráficos que reforçam a personalidade da marca.

## 2. Objetivos do aplicativo

O desenvolvimento do aplicativo tem como principais objetivos:

- Apresentar a Elixir Corp e sua identidade empresarial.
- Disponibilizar informações sobre a empresa cliente e sua proposta.
- Apresentar o universo narrativo do jogo Eucaliptos.
- Organizar as informações dos personagens em uma estrutura dinâmica.
- Facilitar o acesso aos conteúdos por meio de uma interface intuitiva.
- Apresentar os integrantes da equipe e suas respectivas responsabilidades.
- Reunir informações textuais e visuais em um único ambiente.
- Demonstrar a aplicação de conceitos de desenvolvimento mobile, organização de dados e construção de interfaces utilizando Flutter.

## 3. Tecnologias utilizadas

O projeto utiliza diferentes tecnologias e recursos para estruturar a aplicação, organizar os dados e construir sua interface.

| Tecnologia | Aplicação no projeto |
|---|---|
| Flutter | Framework utilizado para desenvolver a interface e estruturar as páginas do aplicativo. |
| Dart | Linguagem de programação utilizada para implementar as funcionalidades, classes, métodos e componentes. |
| JSON | Formato utilizado para armazenar e organizar os dados dos personagens e os conteúdos das páginas. |
| Material Design 3 | Sistema visual utilizado como referência para os componentes e a organização da interface. |
| Material | Biblioteca de componentes visuais do Flutter utilizada na construção das telas. |
| Google Fonts locais | Fontes personalizadas incorporadas diretamente aos arquivos do aplicativo. |

### 3.1. Flutter

O Flutter é utilizado como principal framework de desenvolvimento da aplicação.

Sua utilização permite construir as diferentes páginas a partir de widgets, organizar os elementos visuais e implementar recursos de interação.

No Elixir Corp, o Flutter é responsável por:

- Construir a estrutura visual das páginas.
- Organizar textos, imagens e cartões.
- Implementar a navegação entre as telas.
- Criar o carrossel interativo de personagens.
- Exibir informações carregadas dos arquivos JSON.
- Gerenciar estados e atualizações da interface.
- Aplicar estilos, cores, fontes e elementos gráficos.

### 3.2. Dart

O Dart é a linguagem utilizada para implementar a lógica do aplicativo.

No código, ela é responsável pela criação das classes que representam os dados, pela leitura dos arquivos JSON, pelo tratamento das imagens e pelo funcionamento dos componentes interativos.

Também permite utilizar recursos como `Future`, `async`, `await`, `StatefulWidget` e `StatelessWidget`.

### 3.3. JSON

Os arquivos JSON são utilizados para separar as informações do conteúdo visual da aplicação.

Essa organização permite modificar textos, descrições, imagens e informações dos personagens sem precisar alterar diretamente a estrutura principal das páginas.

O projeto utiliza dois arquivos principais:

- `arquivo.json`: armazena os dados dos personagens.
- `projeto.json`: armazena os conteúdos das páginas História e Projeto.

### 3.4. Material Design 3

O aplicativo utiliza o Material Design 3 como base para seus componentes visuais.

A configuração é realizada por meio de `ThemeData`, `ColorScheme.fromSeed` e da propriedade `useMaterial3`.

O tema define cores, fontes e características visuais que são reaproveitadas em diferentes partes da aplicação.

## 4. Referências e base de desenvolvimento

O desenvolvimento do Elixir Corp teve como ponto de partida a estrutura de um aplicativo Flutter desenvolvido anteriormente para o projeto *Querida, Encolhi as Crianças*.

O projeto original foi utilizado como referência estrutural para a organização das telas, navegação entre páginas, disposição dos elementos visuais e implementação do carrossel de personagens.

**Projeto utilizado como referência:**

[Querida, Encolhi as Crianças — GitHub](https://github.com/MariaCaetanoRizzo/flutter_filme_1.git)

A partir dessa estrutura, foram realizadas adaptações e modificações para atender às necessidades específicas do Elixir Corp.

Entre as principais alterações estão:

- Reformulação da identidade visual e da paleta de cores.
- Adaptação dos conteúdos e das páginas informativas.
- Reorganização dos elementos de navegação.
- Implementação do carregamento de informações por arquivos JSON.
- Criação de estruturas próprias para representar personagens e conteúdos.
- Desenvolvimento de componentes visuais específicos.
- Implementação de imagens diferentes para os sprites e renders dos personagens.
- Adaptação do carrossel para apresentar os personagens de Eucaliptos.
- Desenvolvimento de uma página detalhada para apresentação dos integrantes da equipe.

O projeto de referência serviu como ponto de partida para a organização estrutural, enquanto o Elixir Corp recebeu suas próprias funcionalidades, conteúdos, identidade visual e adaptações de código.

## 5. Estrutura geral do aplicativo

O aplicativo está organizado em uma página inicial e quatro páginas independentes, acessadas por meio da navegação superior ou dos cartões apresentados na tela principal.

### 5.1. Página inicial

A página inicial funciona como o ponto central de acesso às informações do aplicativo.

Sua estrutura foi desenvolvida para reunir os principais conteúdos em uma única tela, permitindo que o usuário conheça o projeto antes de acessar suas páginas específicas.

A tela apresenta:

- Logotipo da Elixir Corp.
- Título de apresentação do aplicativo.
- Cartão de acesso à História.
- Seção de personagens com carrossel interativo.
- Cartão de acesso ao Projeto.
- Cartão de acesso à Equipe.

A interface utiliza um painel central com fundo claro, bordas arredondadas e sombras suaves para separar visualmente as diferentes seções.

O conteúdo é organizado verticalmente e pode ser percorrido por meio da rolagem da página.

A estrutura também utiliza uma largura máxima de 450 pixels para organizar a apresentação em um espaço centralizado.

### 5.2. História

A página História apresenta informações sobre a Elixir Corp, sua origem, seus objetivos e sua identidade empresarial.

O conteúdo é carregado pelo arquivo `projeto.json`, permitindo que os textos e as imagens sejam organizados separadamente do código responsável pela interface.

Entre os assuntos apresentados estão:

- História da Elixir Corp.
- Objetivos e proposta empresarial.
- Significado do nome Elixir.
- Slogan da empresa.
- Pilares que orientam o desenvolvimento dos projetos.
- Identidade visual e logomarca.
- Apresentação do mascote Slopinho.
- Identidade visual da empresa cliente EcoDrive.

A página utiliza parágrafos organizados e figuras complementares para apresentar as informações de maneira mais clara.

As imagens podem aparecer em posições específicas do conteúdo, de acordo com a configuração do arquivo JSON.

### 5.3. Personagens

A página Personagens apresenta os integrantes do universo narrativo de Eucaliptos.

As informações são carregadas dinamicamente a partir do arquivo `arquivo.json`.

Cada personagem possui um cartão individual, contendo sua imagem, nome e uma descrição resumida.

O usuário pode expandir cada cartão para visualizar informações adicionais por meio do componente `ExpansionTile`.

Entre as informações disponíveis estão:

- Identificação numérica.
- Nome do personagem.
- Descrição resumida.
- Descrição detalhada.
- Indicação de personagem principal.
- Caminho da imagem associada.

A apresentação dos personagens também utiliza imagens específicas para os sprites e renders, permitindo diferentes formas de representação visual.

### 5.4. Projeto

A página Projeto apresenta a proposta do jogo narrativo Eucaliptos, desenvolvido no contexto do trabalho de conclusão de curso.

O conteúdo descreve a história de Carlos Dias, um funcionário de jornal que recebe a oportunidade de trabalhar como fotógrafo durante uma semana na cidade fictícia de Eucaliptos.

A página apresenta:

- Contextualização da narrativa.
- Apresentação do protagonista.
- Desenvolvimento dos acontecimentos.
- Personagens encontrados durante a jornada.
- Locais explorados pelo protagonista.
- Eventos que fazem parte da história.
- Encerramento da narrativa.

O conteúdo é organizado por parágrafos e acompanhado de imagens ilustrativas, como a representação da cidade, o mapa da Praça Central e imagens do protagonista.

### 5.5. Equipe de desenvolvimento

A página Equipe apresenta os integrantes responsáveis pelo desenvolvimento do projeto.

Cada integrante possui um cartão individual com fotografia, nome e descrição de sua responsabilidade.

A página também apresenta uma imagem geral da equipe e um botão para retornar à página anterior.

## 6. Widgets utilizados

O projeto utiliza widgets nativos do Flutter, principalmente os disponíveis na biblioteca `Material`.

Os componentes foram combinados para construir a interface, organizar os conteúdos, permitir a navegação e apresentar os dados carregados pelos arquivos JSON.

### 6.1. Estrutura e organização das telas

| Widget | Função no projeto |
|---|---|
| `MaterialApp` | Configura o aplicativo, o tema, a navegação e a página inicial. |
| `Scaffold` | Define a estrutura principal das páginas, separando a barra superior do conteúdo. |
| `AppBar` | Cria a barra superior com o título e os elementos de identificação das páginas. |
| `PreferredSize` | Define a altura da área de navegação localizada abaixo da barra superior. |
| `Container` | Cria áreas com cores, dimensões, margens, bordas, gradientes e sombras. |
| `Center` | Centraliza os elementos na tela. |
| `SizedBox` | Define dimensões específicas e espaçamentos entre componentes. |
| `Column` | Organiza os elementos verticalmente. |
| `Row` | Organiza os elementos horizontalmente. |
| `Expanded` | Permite que um elemento ocupe o espaço disponível dentro de uma linha ou coluna. |
| `Padding` | Adiciona espaçamento interno ao redor de outros widgets. |
| `ConstrainedBox` | Estabelece limites para as dimensões dos componentes. |
| `DecoratedBox` | Aplica decorações visuais, como gradientes e fundos. |
| `Stack` | Permite sobrepor elementos, como imagens, gradientes e textos. |
| `Positioned` | Define a posição de elementos dentro de um `Stack`. |
| `CircleAvatar` | Apresenta a logomarca em formato circular na barra superior. |

### 6.2. Navegação e interação

| Widget | Função no projeto |
|---|---|
| `InkWell` | Cria áreas interativas que respondem ao toque e permitem acessar outras páginas. |
| `IconButton` | Cria botões com ícones utilizados principalmente na navegação do carrossel. |
| `ElevatedButton.icon` | Cria botões que combinam ícones e textos, utilizados para acessar páginas e retornar à tela anterior. |
| `Icon` | Exibe ícones que representam ações e identificam as diferentes seções. |
| `ExpansionTile` | Permite expandir os cartões dos personagens para apresentar descrições completas e imagens adicionais. |

### 6.3. Imagens e conteúdo visual

| Widget | Função no projeto |
|---|---|
| `Image.asset` | Exibe imagens armazenadas nos arquivos locais do aplicativo. |
| `Image.network` | Exibe imagens carregadas por meio de endereços da internet. |
| `ClipRRect` | Arredonda os cantos de imagens e outros elementos visuais. |
| `Text` | Apresenta títulos, nomes, descrições, informações e textos das páginas. |

### 6.4. Listas e rolagem

| Widget | Função no projeto |
|---|---|
| `SingleChildScrollView` | Permite rolar o conteúdo da página inicial e das páginas de detalhes. |
| `ListView` | Organiza listas roláveis, como os atalhos de navegação e os cartões de personagens e integrantes. |
| `PageView.builder` | Cria o carrossel de personagens, permitindo navegar entre os elementos por gestos ou botões. |

### 6.5. Carregamento e atualização de dados

| Widget | Função no projeto |
|---|---|
| `FutureBuilder` | Constrói ou atualiza partes da interface conforme os dados JSON são carregados. |
| `CircularProgressIndicator` | Apresenta um indicador visual enquanto o carregamento das informações está em andamento. |

## 7. Classes, funções e componentes personalizados

Além dos widgets nativos, o projeto possui classes e funções próprias, desenvolvidas para organizar a lógica da aplicação e evitar a repetição de código.

### 7.1. MainApp

A classe `MainApp` é responsável pela estrutura principal do aplicativo.

Ela utiliza `StatefulWidget`, permitindo atualizar partes da interface conforme o estado da aplicação é modificado.

Entre suas responsabilidades estão:

- Configurar a estrutura inicial do aplicativo.
- Definir o tema e as cores utilizadas.
- Organizar os cartões da página inicial.
- Criar os atalhos de navegação.
- Controlar o carrossel de personagens.
- Gerenciar a navegação entre as páginas.
- Controlar a posição atual do personagem apresentado.

A classe também utiliza controladores para gerenciar a rolagem e a navegação do carrossel.

### 7.2. Personagem

A classe `Personagem` representa os dados individuais de cada personagem cadastrado no arquivo JSON.

Seus principais atributos são:

| Atributo | Tipo | Descrição |
|---|---|---|
| `id` | `int` | Identificador numérico do personagem. |
| `nome` | `String` | Nome apresentado na interface. |
| `descricao` | `String` | Descrição resumida do personagem. |
| `descricaoDetalhada` | `String` | Descrição completa apresentada ao expandir o cartão. |
| `principal` | `bool` | Indica se o personagem pertence ao grupo principal. |
| `imagem` | `String` | Caminho da imagem associada ao personagem. |

A classe possui o método `Personagem.fromJson()`, responsável por transformar os dados recebidos do arquivo JSON em um objeto que pode ser utilizado pelo aplicativo.

### 7.3. ConteudoPagina

A classe `ConteudoPagina` organiza as informações utilizadas nas páginas de conteúdo.

Ela permite reunir diferentes elementos em uma única estrutura, facilitando a construção das páginas História e Projeto.

Seus principais atributos são:

| Atributo | Tipo | Descrição |
|---|---|---|
| `titulo` | `String` | Título apresentado na página. |
| `imagem` | `String` | Caminho da imagem principal. |
| `paragrafos` | `List<String>` | Lista de textos que compõem o conteúdo. |
| `itens` | `List<String>` | Lista opcional de informações destacadas. |
| `figuras` | `List<FiguraConteudo>` | Lista de imagens complementares com título e fonte. |
| `imagemComplementar` | `String?` | Caminho opcional de uma imagem adicional. |
| `descricaoComplementar` | `String?` | Texto opcional relacionado à imagem complementar. |

A classe possui o método `fromJson()`, que converte os dados recebidos do arquivo `projeto.json` em uma estrutura organizada.

Também possui o getter `texto`, responsável por reunir os parágrafos em uma única sequência de texto, separados por linhas em branco.

### 7.4. FiguraConteudo

A classe `FiguraConteudo` representa as imagens complementares utilizadas nas páginas informativas.

Ela permite apresentar figuras acompanhadas de identificação e fonte.

Seus atributos são:

| Atributo | Tipo | Descrição |
|---|---|---|
| `titulo` | `String` | Identificação ou legenda da figura. |
| `imagem` | `String` | Caminho do arquivo de imagem. |
| `fonte` | `String` | Informação referente à origem da imagem. |
| `aposParagrafo` | `int` | Indica depois de qual parágrafo a figura deve aparecer. |

O atributo `aposParagrafo` permite controlar a posição das imagens dentro do conteúdo, mantendo a organização entre textos e elementos visuais.

### 7.5. ConteudoApp

A classe `ConteudoApp` reúne os conteúdos utilizados nas páginas História e Projeto.

Ela possui dois atributos principais:

- `historia`: recebe os dados correspondentes à página História.
- `projeto`: recebe os dados correspondentes à página Projeto.

Seu método `fromJson()` realiza a conversão dos dados recebidos do arquivo JSON para os objetos correspondentes.

Essa organização permite que as duas páginas compartilhem a mesma estrutura de carregamento.

### 7.6. PaginaDetalhes

A classe `PaginaDetalhes` é um componente reutilizável responsável por construir a estrutura visual das páginas de conteúdo.

Ela recebe informações como título, imagem, texto, parágrafos, itens e figuras.

A utilização desse componente evita que as páginas História e Projeto precisem repetir toda a estrutura visual.

Entre suas responsabilidades estão:

- Apresentar o título da página.
- Exibir uma imagem principal, quando necessário.
- Organizar os parágrafos do conteúdo.
- Identificar títulos de seções dentro do texto.
- Inserir figuras em posições específicas.
- Apresentar legendas e fontes das imagens.
- Exibir informações complementares.
- Criar listas de destaques.
- Disponibilizar um botão para retornar à página anterior.

### 7.7. construirCardImagem()

A função `construirCardImagem()` foi desenvolvida para padronizar a apresentação de imagens em diferentes partes do aplicativo.

Ela recebe um caminho de imagem e permite configurar largura, altura e modo de exibição.

A função identifica se o conteúdo recebido corresponde a uma imagem local ou a uma imagem disponível na internet.

Também realiza o tratamento de falhas no carregamento.

Quando uma imagem não pode ser encontrada ou carregada, o aplicativo apresenta o logotipo da Elixir Corp como alternativa.

### 7.8. imagemSpritePersonagem()

A função `imagemSpritePersonagem()` identifica qual imagem deve ser utilizada na apresentação do sprite de cada personagem.

Para isso, utiliza mapas organizados por identificadores numéricos.

A lógica de seleção segue esta ordem:

1. Verifica se existe um sprite específico para o personagem.
2. Caso não exista, procura uma imagem de renderização.
3. Se nenhuma das opções anteriores estiver disponível, utiliza o caminho informado no JSON.

### 7.9. imagemRenderPersonagem()

A função `imagemRenderPersonagem()` identifica a imagem de renderização utilizada na apresentação detalhada do personagem.

Ela procura primeiro uma imagem específica no mapa de renders.

Caso não encontre, utiliza o caminho de imagem informado no cadastro do personagem.

### 7.10. HistoriaPage

A classe `HistoriaPage` é responsável por carregar e apresentar as informações da página História.

Ela utiliza `FutureBuilder` para aguardar o carregamento do conteúdo.

Quando os dados estão disponíveis, a classe recupera a seção correspondente à História e envia suas informações para `PaginaDetalhes`.

### 7.11. PersonagensPage

A classe `PersonagensPage` apresenta a lista completa de personagens cadastrados no arquivo JSON.

Ela utiliza `StatefulWidget` e `FutureBuilder` para controlar o carregamento dos dados.

Depois que as informações são recebidas, a página constrói cartões individuais para cada personagem.

Cada cartão apresenta imagem, nome, descrição resumida e uma área expansível com informações adicionais.

### 7.12. ProjetoPage

A classe `ProjetoPage` é responsável por apresentar a narrativa e as informações do projeto Eucaliptos.

Ela recupera os dados correspondentes à seção `projeto` do arquivo JSON e utiliza `PaginaDetalhes` para organizar os textos e as imagens.

### 7.13. EquipePage

A classe `EquipePage` apresenta os integrantes responsáveis pelo desenvolvimento.

As informações são organizadas em uma lista de registros que reúne nome, descrição e caminho da fotografia de cada integrante.

A interface constrói um cartão individual para cada pessoa, mantendo o mesmo padrão visual utilizado nas outras páginas.

## 8. Funcionamento do sistema

### 8.1. Inicialização do aplicativo

O funcionamento começa pela função `main()`, que utiliza `runApp()` para iniciar o aplicativo e apresentar o widget principal `MainApp`.

A classe principal configura o `MaterialApp`, define o tema visual e estabelece a página inicial.

A aplicação utiliza `ThemeData` para centralizar configurações visuais, como cores, tipografia e características da barra superior.

### 8.2. Carregamento dos personagens

O carregamento dos personagens é realizado pela função `carregarPersonagens()`.

O processo acontece da seguinte maneira:

1. O aplicativo acessa o arquivo `json/arquivo.json`.
2. O conteúdo é lido utilizando `rootBundle.loadString()`.
3. A biblioteca `dart:convert` interpreta o conteúdo por meio de `jsonDecode()`.
4. Os registros recebidos são convertidos em objetos da classe `Personagem`.
5. Os objetos são organizados em uma lista.
6. A lista é disponibilizada para os componentes que precisam apresentar os personagens.

O código utiliza o método `take(16)` para limitar a quantidade de registros carregados a até 16 personagens.

Atualmente, o arquivo JSON contém 15 registros.

### 8.3. Carregamento dos conteúdos das páginas

As páginas História e Projeto utilizam a função `carregarConteudo()`.

O processo é semelhante ao carregamento dos personagens:

1. O aplicativo acessa o arquivo `json/projeto.json`.
2. O conteúdo é lido utilizando `rootBundle.loadString()`.
3. Os dados são interpretados por meio de `jsonDecode()`.
4. O conteúdo é convertido em um objeto da classe `ConteudoApp`.
5. As informações são separadas entre História e Projeto.
6. Cada página utiliza apenas os dados correspondentes à sua apresentação.

Essa estrutura permite manter os conteúdos organizados e separados da interface.

### 8.4. Otimização do carregamento

O projeto utiliza variáveis do tipo `Future` para armazenar os resultados das leituras dos arquivos JSON.

As variáveis principais são:

- `_personagensEmCarregamento`
- `_conteudoEmCarregamento`

O operador `??=` permite iniciar o carregamento apenas quando ainda não existe uma operação armazenada.

Dessa forma, quando diferentes páginas precisam acessar os mesmos dados, elas podem reutilizar o resultado da leitura anterior.

Essa organização evita leituras desnecessárias dos arquivos e contribui para manter o funcionamento do aplicativo mais eficiente.

### 8.5. Atualização da interface

O projeto utiliza `FutureBuilder` para acompanhar operações assíncronas.

Esse recurso permite que a interface apresente diferentes estados de acordo com o resultado do carregamento.

Os principais estados tratados são:

- **Carregamento:** apresenta um `CircularProgressIndicator`.
- **Sucesso:** apresenta o conteúdo recebido do arquivo JSON.
- **Erro:** apresenta uma mensagem informando que não foi possível carregar as informações.

Essa abordagem evita que a interface dependa de dados que ainda não foram disponibilizados.

## 9. Sistema de navegação

A navegação entre as páginas utiliza os recursos nativos do Flutter.

O aplicativo utiliza `Navigator`, `MaterialPageRoute` e uma chave de navegação chamada `_navigatorKey`.

### 9.1. Navegação pela barra superior

A barra superior apresenta atalhos para as principais páginas do aplicativo:

- História.
- Personagens.
- Projeto.
- Equipe.

Os atalhos são organizados horizontalmente e podem ser percorridos por rolagem quando necessário.

Cada item é construído por meio da função `_construirItemNavegacao()`.

Essa função recebe o título, o ícone e a página correspondente, criando uma área interativa por meio de `InkWell`.

### 9.2. Navegação pelos cartões

A página inicial também apresenta cartões de acesso às páginas História, Projeto e Equipe.

Cada cartão possui uma imagem, um título, um subtítulo e um botão de exploração.

Ao selecionar um desses botões, a função `_navegarParaPagina()` é responsável por abrir a página correspondente.

### 9.3. Retorno entre páginas

O retorno para a página anterior utiliza `Navigator.pop(context)`.

Esse recurso é utilizado nos botões apresentados nas páginas de detalhes e na página da equipe.

Dessa maneira, o usuário pode navegar pelo aplicativo sem precisar reiniciar a aplicação.

## 10. Carrossel interativo de personagens

O carrossel é um dos principais recursos interativos da página inicial.

Sua implementação utiliza o widget `PageView.builder`, responsável por apresentar um personagem por vez e permitir a navegação entre os registros.

### 10.1. Construção do carrossel

O carrossel recebe a lista de personagens carregada pelo arquivo JSON.

Para cada personagem, são apresentados:

- Imagem ou sprite.
- Nome.
- Descrição resumida.

A estrutura utiliza `PageView.builder` para construir cada página de acordo com o índice atual.

### 10.2. Navegação por botões

O carrossel possui dois botões laterais:

- Botão esquerdo: apresenta o personagem anterior.
- Botão direito: apresenta o próximo personagem.

A navegação é realizada por meio do `PageController`.

Os métodos `_personagemAnterior()` e `_proximoPersonagem()` controlam o deslocamento entre as páginas.

### 10.3. Navegação circular

O carrossel possui uma lógica que permite continuar a navegação mesmo depois de alcançar o primeiro ou o último personagem.

Quando o usuário está no último personagem e seleciona o botão de avançar, o carrossel retorna ao primeiro.

Quando o usuário está no primeiro personagem e seleciona o botão de voltar, o carrossel apresenta o último.

Essa funcionalidade é realizada por meio de `animateToPage()`.

### 10.4. Animações

A navegação entre os personagens utiliza animações com duração definida em milissegundos.

Os métodos `nextPage()`, `previousPage()` e `animateToPage()` permitem controlar a transição entre os elementos.

A curva `Curves.easeInOut` é utilizada para proporcionar uma movimentação mais suave.

### 10.5. Contador de personagens

O aplicativo apresenta um contador abaixo do carrossel.

Ele informa a posição atual do personagem e a quantidade total de registros carregados.

A atualização acontece por meio da propriedade `onPageChanged` do `PageView.builder`.

Quando o usuário muda de personagem, a variável `_indicePersonagemAtual` recebe o novo índice e o `setState()` atualiza a interface.

## 11. Sistema de apresentação dos personagens

Além do carrossel da página inicial, o aplicativo possui uma página específica para apresentar o elenco completo.

### 11.1. Organização dos cartões

Cada personagem é apresentado em um cartão individual.

Os cartões possuem:

- Imagem do personagem.
- Nome.
- Descrição resumida.
- Área expansível para informações adicionais.

A organização é realizada por meio de `Container`, `Row`, `Column` e `Expanded`.

### 11.2. Informações detalhadas

O componente `ExpansionTile` permite expandir o cartão e apresentar a descrição completa do personagem.

Ao abrir essa área, o usuário encontra:

- Descrição detalhada.
- Imagem de renderização do personagem.

Esse recurso permite manter a lista visualmente organizada, disponibilizando informações adicionais somente quando o usuário deseja consultá-las.

### 11.3. Organização das imagens

O projeto utiliza mapas de imagens associados aos identificadores dos personagens.

Essa estrutura permite selecionar imagens diferentes de acordo com a finalidade de apresentação.

São utilizados dois mapas principais:

- `_spritesPersonagens`: reúne os caminhos das imagens utilizadas como sprites.
- `_rendersPersonagens`: reúne os caminhos das imagens de renderização.

As funções `imagemSpritePersonagem()` e `imagemRenderPersonagem()` realizam a seleção das imagens.

## 12. Tratamento de imagens

O aplicativo possui uma função reutilizável chamada `construirCardImagem()`.

Ela foi desenvolvida para padronizar a apresentação de imagens e evitar que falhas no carregamento prejudiquem a organização visual da interface.

### 12.1. Imagens locais

As imagens armazenadas nos arquivos do projeto são apresentadas por meio de `Image.asset`.

Esse recurso é utilizado para exibir:

- Logotipo da Elixir Corp.
- Imagens dos personagens.
- Imagens de renderização.
- Fotografias dos integrantes.
- Imagens relacionadas à cidade de Eucaliptos.
- Figuras complementares das páginas informativas.

### 12.2. Imagens externas

O aplicativo também possui suporte para imagens carregadas por meio de endereços da internet.

A função identifica caminhos iniciados por `http://` ou `https://` e utiliza `Image.network`.

### 12.3. Tratamento de falhas

A função utiliza `errorBuilder` para identificar falhas no carregamento de imagens.

Quando uma imagem não pode ser apresentada, o aplicativo utiliza o logotipo padrão da Elixir Corp como alternativa.

No carregamento de imagens externas, também existe um tratamento visual para evitar que o espaço fique vazio enquanto a imagem ainda está sendo baixada.

### 12.4. Arredondamento e acabamento visual

As imagens são organizadas com `ClipRRect`, que permite aplicar bordas arredondadas.

Também são utilizados elementos de decoração, como sombras e dimensões específicas, para manter um padrão visual entre os cartões.

## 13. Organização dos arquivos

A estrutura do projeto foi organizada para separar o código-fonte, os arquivos de dados, as imagens e as fontes personalizadas.

```text
elixir_guiamob/
│
├── fontes/
│   ├── MomoTrust.ttf
│   └── Redact.ttf
│
├── img/
│   ├── personagens/
│   │
│   ├── rendersEucaliptos/
│   │
│   ├── logoelixir.png
│   ├── elixircores.png
│   ├── mascote.png
│   ├── mascotecores.png
│   ├── driverlogo.png
│   ├── drivercores.png
│   ├── grupoFormal.jpeg
│   └── outras imagens utilizadas nas páginas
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
├── pubspec.lock
├── analysis_options.yaml
├── .gitignore
├── .metadata
└── README.md
```

### 13.1. Pasta fontes

Armazena as fontes personalizadas utilizadas na interface.

Atualmente, o projeto utiliza:

- `MomoTrust.ttf`
- `Redact.ttf`

### 13.2. Pasta img

Armazena os arquivos visuais utilizados no aplicativo.

Ela contém a logomarca, as imagens dos integrantes, os materiais visuais da Elixir Corp, as imagens relacionadas à EcoDrive e os recursos gráficos do universo de Eucaliptos.

### 13.3. Pasta personagens

Armazena imagens específicas utilizadas na representação visual dos personagens.

### 13.4. Pasta rendersEucaliptos

Armazena as imagens de renderização dos personagens utilizadas principalmente na apresentação detalhada do elenco.

### 13.5. Pasta json

Armazena os arquivos responsáveis pela organização dos dados.

**arquivo.json:** contém os registros dos personagens, incluindo identificadores, nomes, descrições e caminhos das imagens.

**projeto.json:** contém os conteúdos utilizados nas páginas História e Projeto, incluindo títulos, imagens, parágrafos, figuras e fontes.

### 13.6. Pasta lib

Contém o código-fonte da aplicação.

O arquivo `main.dart` concentra a estrutura principal, as classes de dados, as funções de carregamento, os componentes personalizados e as páginas do aplicativo.

### 13.7. Arquivo pubspec.yaml

O arquivo `pubspec.yaml` configura os recursos utilizados pelo Flutter.

Nele são declarados os diretórios de imagens, arquivos JSON e fontes personalizadas que precisam estar disponíveis durante a execução do aplicativo.

Também são definidas as configurações gerais do projeto e as dependências utilizadas.

## 14. Estrutura dos arquivos JSON

Os arquivos JSON permitem manter as informações separadas da estrutura visual do aplicativo.

Essa organização facilita a manutenção dos conteúdos e permite adicionar ou modificar registros sem precisar alterar diretamente os componentes responsáveis pela apresentação.

### 14.1. Estrutura do arquivo arquivo.json

O arquivo `arquivo.json` armazena os personagens do universo de Eucaliptos.

Cada registro é representado por um objeto contendo informações específicas.

Exemplo de estrutura:

```json
{
  "id": 1,
  "nome": "Carlos Dias",
  "descricao": "Protagonista da história e fotógrafo que cobre o festival de Eucaliptos.",
  "descricaoDetalhada": "Protagonista de Eucaliptos, Carlos trabalha no jornal e recebe a oportunidade de cobrir um festival como fotógrafo.",
  "principal": true,
  "imagem": "img/rendersEucaliptos/CarlosRender.png"
}
```

Os campos possuem as seguintes funções:

| Campo | Descrição |
|---|---|
| `id` | Identifica individualmente o personagem. |
| `nome` | Armazena o nome apresentado na interface. |
| `descricao` | Contém uma apresentação resumida. |
| `descricaoDetalhada` | Contém informações complementares sobre o personagem. |
| `principal` | Identifica se o personagem pertence ao grupo principal. |
| `imagem` | Armazena o caminho da imagem associada ao registro. |

A identificação numérica permite associar cada personagem às imagens específicas de sprites e renders.

Atualmente, o arquivo contém 15 personagens cadastrados.

### 14.2. Estrutura do arquivo projeto.json

O arquivo `projeto.json` armazena os conteúdos utilizados nas páginas História e Projeto.

Sua estrutura principal é dividida em duas seções:

- `historia`
- `projeto`

Cada seção possui informações próprias, como título, imagem, parágrafos, itens e figuras.

Exemplo simplificado:

```json
{
  "historia": {
    "titulo": "História",
    "imagem": "img/logoelixir.png",
    "paragrafos": [
      "História da empresa",
      "Informações sobre a Elixir Corp."
    ],
    "itens": [],
    "figuras": []
  },
  "projeto": {
    "titulo": "Projeto",
    "imagem": "img/Captura de tela.png",
    "paragrafos": [
      "Apresentação do projeto Eucaliptos."
    ],
    "itens": [],
    "figuras": []
  }
}
```

### 14.3. Organização das figuras

O campo `figuras` permite armazenar imagens complementares relacionadas ao conteúdo.

Cada figura possui:

- Título.
- Caminho da imagem.
- Fonte.
- Posição em relação aos parágrafos.

O campo `aposParagrafo` permite determinar em qual ponto do texto a imagem deve ser apresentada.

Isso possibilita construir páginas com textos e imagens intercalados, mantendo uma sequência organizada de informações.

## 15. Conteúdos apresentados no aplicativo

### 15.1. História da Elixir Corp

A seção apresenta a origem da empresa e sua proposta de atuação.

A Elixir surgiu com o propósito de modernizar pequenos e médios comércios, levando seus negócios para o ambiente digital.

Sua proposta combina tecnologia e criatividade para desenvolver e-commerces, sistemas web personalizados e soluções de gamificação.

O conteúdo também apresenta o significado do nome Elixir, seu slogan e os quatro pilares que orientam sua atuação:

- **Transformação:** levar negócios tradicionais para o ambiente digital.
- **Qualidade:** desenvolver soluções organizadas, eficientes e padronizadas.
- **Proximidade:** compreender as necessidades de cada cliente.
- **Inovação:** utilizar tecnologias atuais para promover melhorias constantes.

### 15.2. Identidade visual da Elixir

A identidade visual da empresa utiliza o roxo como elemento principal.

A logomarca é composta pelo nome ELIXIR em letras maiúsculas, com destaque para a letra I, representada em roxo e associada à ideia de uma gota de elixir.

O conteúdo também apresenta diferentes versões da logomarca e sua paleta de cores.

### 15.3. Mascote Slopinho

O Slopinho é apresentado como mascote oficial da Elixir Corp.

Sua aparência geométrica e estilizada utiliza predominantemente tons de roxo, com contornos pretos.

O personagem possui duas expressões:

- **Expressão brava:** representa a identificação de problemas e oportunidades de melhoria.
- **Expressão feliz:** representa os resultados positivos obtidos por meio das soluções desenvolvidas.

O mascote reforça a personalidade da empresa e representa sua proposta de transformar atividades tradicionais em experiências mais interativas e eficientes.

No aplicativo atual, as informações sobre o Slopinho estão integradas ao conteúdo da página História, e não em uma página independente.

### 15.4. Empresa cliente EcoDrive

O conteúdo da História também apresenta informações sobre a EcoDrive, empresa cliente relacionada ao projeto.

A EcoDrive atua no setor de mobilidade urbana sustentável, oferecendo serviços de aluguel de bicicletas convencionais e patinetes elétricos.

O arquivo JSON apresenta sua atuação em bairros da zona oeste de São Paulo:

- Pinheiros.
- Itaim Bibi.
- Vila Madalena.

Também são apresentadas informações sobre sua proposta comercial, identidade visual, logomarca e paleta de cores.

### 15.5. Jogo narrativo Eucaliptos

A página Projeto apresenta o jogo narrativo Eucaliptos.

A história acompanha Carlos Dias, um funcionário de jornal que recebe a oportunidade de trabalhar como fotógrafo durante uma semana em uma cidade que ainda não conhece.

Durante sua jornada, Carlos utiliza uma bicicleta alugada para explorar a cidade, cumprir suas pautas e conhecer diferentes moradores.

A narrativa apresenta acontecimentos como:

- Encontros com moradores da Praça Central.
- Investigação de um suposto gnomo encontrado no bosque.
- Participação na cobertura de uma manifestação ambiental.
- Visita ao espaço artístico MURAL.
- Conhecimento de artistas e fotógrafos locais.
- Cobertura do festival de Eucaliptos.
- Reflexões sobre a possibilidade de transformar sua paixão pela fotografia em profissão.

O jogo trabalha temas como amadurecimento, oportunidades, exploração, fotografia e descoberta de novas perspectivas.

### 15.6. Personagens de Eucaliptos

O elenco reúne personagens que participam dos diferentes acontecimentos da narrativa.

| Personagem | Participação na história |
|---|---|
| Carlos Dias | Protagonista e fotógrafo responsável pela cobertura do festival. |
| Rita Santana | Editora-chefe do jornal e responsável por oferecer a oportunidade a Carlos. |
| Olga Pires | Moradora de Eucaliptos e proprietária de uma floricultura ambulante. |
| Rafael Souza | Jovem ligado ao MURAL, conhecido por seu estilo alternativo. |
| Neuza Oliveira | Moradora ativa e bem-humorada da cidade. |
| Fortunato Gomes | Senhor excêntrico que acredita ter encontrado um gnomo no bosque. |
| Íris Junqueira | Bióloga responsável por esclarecer o mistério do suposto gnomo. |
| Léticia Magalhães | Ativista ambiental que lidera uma manifestação contra a poluição. |
| Caio Duarte | Ciclista ligado ao MURAL e participante da organização do protesto. |
| Clarice Duarte | Artista muralista que trabalha em um projeto artístico da cidade. |
| Enzo Ferreira | Artista observacional ligado ao espaço cultural MURAL. |
| Silvia Toledo | Fotógrafa que reconhece o talento de Carlos. |
| João | Fã da cantora CHARLOTT3 que ajuda Carlos durante o festival. |
| Michel Neves | Segurança responsável pelo controle de acesso à área da imprensa. |
| CHARLOTT3 | Cantora que encerra o festival de Eucaliptos. |

## 16. Identidade visual do aplicativo

A interface do Elixir Corp utiliza uma identidade visual baseada em tons de roxo, com o objetivo de manter a consistência entre as diferentes páginas.

As cores são declaradas por meio de constantes no código, permitindo reutilização e facilitando possíveis alterações.

### 16.1. Paleta de cores da interface

| Elemento | Código hexadecimal |
|---|---|
| Roxo principal | `#6A1B9A` |
| Roxo dos botões | `#9B59B6` |
| Roxo escuro | `#35104F` |
| Roxo claro | `#F3E8FA` |

### 16.2. Fontes personalizadas

O aplicativo utiliza duas fontes incorporadas localmente:

| Fonte | Utilização |
|---|---|
| MomoTrust | Fonte principal da interface e dos textos. |
| Redact | Utilizada em títulos, nomes e elementos de destaque. |

As fontes são configuradas no arquivo `pubspec.yaml` e chamadas no código por meio da propriedade `fontFamily`.

### 16.3. Elementos visuais

A interface utiliza diferentes recursos para criar uma apresentação organizada:

- Cartões com bordas arredondadas.
- Sombras suaves.
- Gradientes de cores.
- Imagens com cantos arredondados.
- Ícones para identificação das seções.
- Botões com cores contrastantes.
- Textos com diferentes pesos e tamanhos.
- Espaçamentos padronizados.

### 16.4. Identidade visual da EcoDrive

Além da identidade visual da Elixir Corp, o conteúdo apresenta a marca EcoDrive.

Sua paleta utiliza diferentes tonalidades de verde, relacionadas à sustentabilidade e à mobilidade urbana.

As cores descritas no arquivo JSON incluem:

| Elemento | Código hexadecimal |
|---|---|
| Verde escuro | `#0F2419` |
| Verde médio | `#2F6119` |
| Verde-lima | `#8DC63F` |
| Verde claro | `#DDE8D4` |
| Verde muito claro | `#F3F6EF` |

## 17. Equipe de desenvolvimento

O desenvolvimento do projeto foi realizado por uma equipe com diferentes responsabilidades, envolvendo programação, criação de personagens, modelagem, roteiro e documentação.

| Integrante | Responsabilidade |
|---|---|
| Rihan de Jesus | Líder do grupo de TCC, desenvolvedor da Unity e artista. |
| Vinicius Abdala | Vice-líder, desenvolvedor Unity e back-end. |
| Gabriel Coutinho | Modelador 3D. |
| Maria Caetano Rizzo | Desenvolvedora mobile e desenvolvedora de personagem. |
| Arthur Paixão | Roteirista e desenvolvedor da documentação. |

A página da equipe apresenta fotografias individuais, nomes e descrições das responsabilidades de cada integrante.

## 18. Considerações sobre a organização do código

A estrutura do Elixir Corp busca separar a lógica de funcionamento, os dados e a apresentação visual.

Essa divisão facilita a manutenção e permite que diferentes componentes utilizem as mesmas informações sem precisar repetir operações.

Entre os principais benefícios dessa organização estão:

- Reutilização de componentes visuais.
- Centralização das informações em arquivos JSON.
- Separação entre dados e interface.
- Padronização dos elementos gráficos.
- Organização das classes responsáveis pelos dados.
- Reaproveitamento do carregamento assíncrono.
- Facilidade para atualizar textos e imagens.
- Melhor organização da navegação entre páginas.

A utilização de componentes como `PaginaDetalhes` e `construirCardImagem()` também reduz a repetição de estruturas semelhantes no código.

## 19. Considerações finais

O Elixir Corp foi desenvolvido utilizando Flutter e Dart, reunindo recursos de programação mobile, organização de dados e construção de interfaces interativas.

A utilização de arquivos JSON permite separar as informações do código responsável pela apresentação, enquanto as classes personalizadas organizam os dados e facilitam sua utilização nas diferentes páginas.

O aplicativo reúne informações sobre a empresa, sua identidade visual, a empresa cliente EcoDrive e o universo narrativo de Eucaliptos, oferecendo uma experiência de navegação organizada e visualmente consistente.

O desenvolvimento também permitiu aplicar conceitos de programação orientada a objetos, componentes reutilizáveis, carregamento assíncrono, navegação entre telas e tratamento de imagens.

Dessa forma, o Elixir Corp funciona como um guia informativo do projeto, centralizando seus conteúdos e apresentando de maneira acessível as informações desenvolvidas pela equipe.

## 20. Repositórios e referências

**Repositório principal — Elixir Corp:**

https://github.com/MariaCaetanoRizzo/elixir_guiamob

**Projeto utilizado como referência estrutural:**

https://github.com/MariaCaetanoRizzo/flutter_filme_1.git