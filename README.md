# Minha Primeira Página HTML — Passo a passo

Este projeto é um modelo de página web feito só com **HTML**, **CSS** e **JavaScript**, tudo em um único arquivo: `index.html`.
Não é preciso instalar nada: basta um editor de texto e um navegador.

---

## O que você vai precisar

| Item | Sugestão |
|---|---|
| Editor de código | [Visual Studio Code](https://code.visualstudio.com/) (gratuito) ou até o Bloco de Notas |
| Navegador | Chrome, Edge, Firefox... |

---

## Passo 1 — Criar a pasta do projeto

1. Na Área de Trabalho (ou onde preferir), clique com o botão direito → **Novo** → **Pasta**.
2. Dê o nome `meu-site`.

## Passo 2 — Criar o arquivo `index.html`

**Com o VS Code:**
1. Abra o VS Code → **Arquivo** → **Abrir Pasta** → escolha `meu-site`.
2. Clique em **Novo Arquivo** e salve como `index.html`.

**Com o Bloco de Notas:**
1. Abra o Bloco de Notas.
2. Vá em **Arquivo** → **Salvar como**.
3. Em "Tipo", escolha **Todos os arquivos (\*.\*)**.
4. Nome: `index.html` — Codificação: **UTF-8** → Salvar dentro de `meu-site`.

> ⚠️ Se o arquivo ficar como `index.html.txt`, ele não abrirá como página. Ative "Extensões de nomes de arquivos" na aba **Exibir** do Explorador de Arquivos para conferir.

## Passo 3 — Colar o código

Copie todo o conteúdo do arquivo `index.html` deste projeto, cole no seu arquivo e salve (**Ctrl + S**).

## Passo 4 — Abrir no navegador

Dê **dois cliques** no `index.html`. A página abrirá no navegador padrão.

Dica no VS Code: instale a extensão **Live Server**, clique com o botão direito no arquivo → **Open with Live Server**. A página atualiza sozinha toda vez que você salva.

---

## Entendendo o código (as 9 partes)

O arquivo está dividido em blocos comentados com `<!-- ... -->`:

| Nº | Parte | O que faz |
|---|---|---|
| 1 | `<head>` / `<meta>` | Define acentuação (UTF-8), ajuste para celular e o título da aba |
| 2 | `<style>` | Todo o visual: cores, fontes, espaçamentos (CSS) |
| 3 | `<header>` | Barra do topo com nome e menu de navegação |
| 4 | `.hero` | Área de destaque com título e botão |
| 5 | `#sobre` | Texto sobre você/empresa |
| 6 | `#servicos` | Cartões de serviços (se ajustam sozinhos ao tamanho da tela) |
| 7 | `#contato` | Formulário de contato |
| 8 | `<footer>` | Rodapé com o ano atual automático |
| 9 | `<script>` | JavaScript: preenche o ano e mostra mensagem ao enviar o formulário |

---

## Passo 5 — Personalizar

- **Textos:** troque "Minha Marca", "Bem-vindo à minha página!", etc. diretamente no HTML.
- **Cores:** no `<style>`, procure `#1e3a8a` (azul escuro) e `#e0e7ff` (azul claro) e troque por outras cores. Use um seletor como o do Google ("color picker").
- **Adicionar imagem:** coloque a imagem na pasta `meu-site` e use:
  ```html
  <img src="minha-foto.jpg" alt="Descrição da imagem" style="max-width:100%;">
  ```
- **Mais um serviço:** copie um bloco `<div class="card">...</div>` e cole logo abaixo.
- **Link para WhatsApp:**
  ```html
  <a href="https://wa.me/55DDDNUMERO" class="botao">Chamar no WhatsApp</a>
  ```

> O formulário **não envia e-mail de verdade** — só mostra uma mensagem de confirmação. Para receber as mensagens, use um serviço como Formspree ou Netlify Forms (veja o Passo 6).

---

## Passo 6 — Publicar na internet (gratuito)

**Opção A — Netlify Drop (mais fácil)**
1. Acesse https://app.netlify.com/drop
2. Arraste a pasta `meu-site` para a página.
3. Pronto: você recebe um link público.

**Opção B — GitHub Pages**
1. Crie uma conta em https://github.com e um repositório novo.
2. Clique em **Add file → Upload files** e envie o `index.html`.
3. Vá em **Settings → Pages**, escolha a branch `main` e salve.
4. Em alguns minutos o site estará em `https://seu-usuario.github.io/nome-do-repositorio`.

---

## Estrutura final

```
meu-site/
├── index.html
└── README.md
```

## Problemas comuns

| Problema | Solução |
|---|---|
| Acentos aparecem como `Ã©` | Salve o arquivo com codificação **UTF-8** |
| A página abre como texto | O arquivo está como `.txt`; renomeie para `.html` |
| Mudança não aparece | Salve (Ctrl + S) e atualize o navegador (F5 ou Ctrl + F5) |
| Imagem não aparece | Confira se o nome e a extensão (`.jpg`, `.png`) estão idênticos no código |
