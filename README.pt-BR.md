<p align="center">
  <a href="README.md"><img alt="English" src="https://img.shields.io/badge/lang-English-2F5D62?style=for-the-badge"></a>
  <a href="README.pt-BR.md"><img alt="Português" src="https://img.shields.io/badge/idioma-Português%20(Brasil)-7B1E3A?style=for-the-badge"></a>
</p>

<p align="center"><img src="docs/img/banner.png" alt="Novel Shelf: abra onde parou, ouça e traduza" width="100%"></p>

# Novel Shelf

**Uma estante pessoal para os livros que você lê na internet e em arquivos EPUB, para Android.**

O Novel Shelf guarda todos os livros que você está lendo em sites ou nos seus próprios arquivos EPUB. Ele
abre cada livro exatamente onde você parou, lê em voz alta com a voz do celular, traduz e organiza a sua
biblioteca em abas e coleções. Funciona como um gerenciador de favoritos com leitor embutido. O app não
hospeda nem distribui nenhum livro.

<p align="center"><img src="docs/img/how-it-works.svg" alt="Como funciona: o site hospeda o conteúdo, o app abre como um navegador e guarda só um marcador no seu celular" width="760"></p>

## O que ele faz

### Uma estante só de capas
<p align="center"><img src="docs/img/shelf.svg" alt="A estante: capas em grade e abas em cima" width="700"></p>

- **Só as capas.** O título e a capa vêm sozinhos quando você adiciona um link.
- **Abas** filtram a estante: Todos, Lendo, Quero ler, Concluídos, **EPUB** (arquivos importados) e **Sites**.
  Dá para criar estantes suas e escolher quais abas aparecem.
- **Lápis (✎)** edita o layout: ordem (Nome A–Z por padrão, Z–A, último lido, adicionados, nota ou
  **Personalizado**), tamanho das capas e abas.
- **Segure o dedo num livro** para o menu: concluir, mover de estante, avisos de capítulo novo, histórico,
  editar (capa, descrição, nota), pôr numa coleção, remover.

### Coleções e a sua própria ordem
<p align="center"><img src="docs/img/collections.svg" alt="Arraste um livro até outro para criar uma coleção; arraste para o lado para mudar a ordem" width="740"></p>

- **Arraste um livro até outro** para criar uma coleção, por exemplo com todos os volumes de uma série. O app
  sugere um nome e ordena os volumes pelo número do título.
- **Arraste um livro para o lado de outro** para deixar na ordem que você quiser. A estante passa sozinha para a
  ordem **Personalizado**. Dentro de uma coleção, isso deixa os extras e histórias paralelas onde você preferir.
- Menu da coleção: continuar, adicionar livros, voltar a ordenar pelo número, renomear, mover, desfazer.

### Ler, ouvir e traduzir
<p align="center"><img src="docs/img/reader.svg" alt="O leitor com o painel de leitura aberto" width="700"></p>

- **Onde parou:** o link e a posição na página são salvos a cada capítulo e ao sair.
- **Toque no meio da tela** para o painel: tamanho do texto, tema (original, escuro, sépia), fonte,
  espaçamento, margens, salvar offline, concluir.
- **Voz alta** com a voz do próprio celular. Acompanha o parágrafo e passa sozinha para o próximo capítulo.
- **Tradução:** escolha o tradutor: Google Tradutor (padrão), **no celular (ML Kit)**, grátis e sem internet
  depois de baixar o idioma, ou **DeepL, Microsoft Translator, Google Cloud Translation ou LibreTranslate** com a
  sua chave de API (todos têm cota grátis por mês). As traduções ficam guardadas no celular, para não gastar a
  cota de novo ao reabrir um capítulo.
- **Glossário:** nomes de personagens, lugares e habilidades ficam sem traduzir, ou do jeito que você escrever.
  O app **detecta os nomes sozinho** (grátis, no celular), e o glossário feito num volume vale para a
  **coleção inteira**. Livros EPUB são traduzidos no celular por padrão.
- **EPUB:** importe os seus arquivos EPUB e leia com as mesmas ferramentas.

### Sempre em dia
- **Capítulos novos:** nos livros que você escolher, o app procura capítulos novos e manda notificação.
- **Atualizações do app:** ao abrir, o app procura uma versão nova, baixa e pergunta se quer instalar.
- **Backup:** exporte e importe a biblioteca em arquivo, ou conecte a conta Google para um backup automático no
  **seu próprio Google Drive** (a cada 6 h, 12 h, todo dia ou toda semana): sites, dados dos EPUBs, onde parou,
  anotações, notas, glossários e configurações.

## Aviso legal: um índice, não um hospedeiro

O Novel Shelf é uma **ferramenta de leitura e um indexador**, como um navegador com favoritos. Ele foi feito
para nunca copiar, hospedar ou distribuir obras protegidas por direitos autorais:

- **Nenhum conteúdo é hospedado ou distribuído.** O app não tem servidor, catálogo nem conteúdo próprio. Ele não
  traz livros, capítulos, capas nem links para nenhum site, e não indica onde encontrar obras.
- **Quem escolhe a fonte é o usuário.** Cada livro é um link que o próprio usuário adiciona, ou um arquivo EPUB
  que ele já tem. As páginas são carregadas direto do site que o usuário abriu, como em qualquer navegador.
- **Só dados pessoais são guardados, no próprio aparelho:** o link, a posição de leitura, anotações, termos do
  glossário e configurações. Cópias offline, traduções e a leitura em voz alta são geradas no celular, para a
  leitura pessoal do usuário, e o app não as compartilha com ninguém.
- **Sem vínculo.** O app não é afiliado, endossado nem responsável por nenhum site que o usuário decida abrir.
  Marcas e obras pertencem aos seus donos.
- **O usuário é responsável** por garantir que os sites que visita e os arquivos que importa são legais no seu
  país, e por respeitar os termos desses sites. Apoie os autores e as publicações oficiais.
- **Titulares de direitos:** se você acredita que o próprio app viola algum direito seu, abra uma issue neste
  repositório. Como o app não hospeda conteúdo, pedidos sobre uma obra específica devem ir para o site que a
  publica.

*Este aviso descreve como o app funciona. Não é orientação jurídica e não substitui a de um advogado.*

## Instalar

Baixe o `Novel-Shelf-X.Y.apk` mais recente na página **Releases** e abra no celular Android (Android 7.0 ou
mais novo). As versões seguintes são oferecidas pelo próprio app.

## Sugestões e problemas

Este repositório guarda as versões públicas, a documentação e o espaço para ideias e problemas. Use as
**Issues** para sugerir uma função ou reportar um problema (o app tem botões para isso nas Configurações).
