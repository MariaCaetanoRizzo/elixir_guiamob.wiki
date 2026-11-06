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
