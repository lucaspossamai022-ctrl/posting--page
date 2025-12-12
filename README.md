index.html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Posting - Criar Post</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <header>
    <nav>
      <h1 class="logo">Posting</h1>
      <ul class="menu">
        <li><a href="#criar">Criar</a></li>
        <li><a href="#resultado">Resultado</a></li>
        <li><a href="#about">Sobre</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <!-- Seção de criação do post -->
    <section id="criar" class="container">
      <h2>Crie um post</h2>

      <!-- Formulário -->
      <form id="form-post" aria-labelledby="form-title">
        <label for="titulo">Título</label>
        <input
          id="titulo"
          name="titulo"
          type="text"
          placeholder="Ex: Meu roteiro pela Europa"
          required
          maxlength="120"
        />

        <label for="conteudo">Conteúdo</label>
        <textarea
          id="conteudo"
          name="conteudo"
          rows="6"
          placeholder="Escreva aqui o conteúdo do post..."
          required
        ></textarea>

        <button id="btn-post" type="submit">Postar</button>
      </form>

      <p class="nota">Obs: Este formulário envia os dados para a API de teste <code>jsonplaceholder.typicode.com</code>.</p>
    </section>

    <!-- Seção de resultado/renderização -->
    <section id="resultado" class="container">
      <h2>Post enviado (retorno da API)</h2>

      <article id="post-retornado" aria-live="polite">
        <h3 id="renderizador-titulo">—</h3>
        <p id="renderizador-conteudo">Nenhum post enviado ainda.</p>
        <p id="post-meta" class="meta"></p>
      </article>
    </section>

    <!-- Sobre / instruções -->
    <aside id="about" class="container">
      <h2>Como funciona</h2>
      <p>
        Preencha o título e o conteúdo e clique em <strong>Postar</strong>. O
        JavaScript montará o objeto <code>data</code> e fará um <code>fetch</code>
        com método POST para a URL indicada. O retorno será renderizado abaixo.
      </p>
    </aside>
  </main>

  <footer>
    <p>© 2025 Posting — Exemplo de POST com fetch</p>
    <a href="#criar">Voltar ao formulário</a>
  </footer>

  <script src="main.js" defer></script>
</body>
</html>
style.css
/* reset / base */
* { box-sizing: border-box; margin: 0; padding: 0; }
:root {
  --bg: #f7f8fb;
  --card: #ffffff;
  --accent: #2f6df6;
  --muted: #666;
}
body {
  font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
  background: var(--bg);
  color: #222;
  line-height: 1.45;
  -webkit-font-smoothing: antialiased;
}

/* Layout */
header { background: var(--card); box-shadow: 0 2px 6px rgba(18,18,18,0.05); position: sticky; top: 0; z-index: 20; }
nav { max-width: 1000px; margin: 0 auto; display:flex; align-items:center; justify-content:space-between; padding:14px 20px; }
.logo { font-size:1.2rem; color:var(--accent); }
.menu { list-style:none; display:flex; gap:14px; }
.menu a { text-decoration:none; color:var(--muted); font-weight:600; }
.menu a:hover { color: var(--accent); }

/* Containers */
.container { max-width: 1000px; margin: 30px auto; background: var(--card); padding: 24px; border-radius: 8px; box-shadow: 0 6px 18px rgba(37,37,37,0.04); }

/* Form */
form { display:flex; flex-direction:column; gap:12px; }
label { font-weight:600; font-size:0.95rem; color:#333; }
input[type="text"], textarea {
  border: 1px solid #e3e6ef;
  padding: 10px 12px;
  border-radius: 8px;
  font-size: 1rem;
  resize: vertical;
  background: #fff;
  transition: box-shadow .18s, border-color .18s;
}
input[type="text"]:focus, textarea:focus {
  outline: none;
  border-color: var(--accent);
  box-shadow: 0 6px 18px rgba(47,109,246,0.08);
}

/* Button */
button {
  align-self: start;
  background: var(--accent);
  color: white;
  padding: 10px 16px;
  font-weight: 700;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: transform .12s, box-shadow .12s, opacity .12s;
}
button:hover { transform: translateY(-2px); box-shadow: 0 6px 18px rgba(47,109,246,0.18); }
button:active { transform: translateY(0); }
button[disabled] { opacity: .6; cursor: not-allowed; transform: none; box-shadow: none; }

/* Resultado */
#post-retornado { padding: 12px; border-radius: 8px; background: linear-gradient(180deg, rgba(47,109,246,0.04), transparent); border: 1px solid rgba(47,109,246,0.06); }
#renderizador-titulo { font-size:1.3rem; margin-bottom:8px; color:#16204a; }
#renderizador-conteudo { color:#222; white-space: pre-wrap; }
.meta { color: var(--muted); font-size:0.9rem; margin-top:10px; }

/* Nota */
.nota { margin-top:8px; color:var(--muted); font-size:0.9rem; }

/* Footer */
footer { margin: 30px auto; max-width:1000px; padding:18px; text-align:center; color:var(--muted); }
footer a { color:var(--accent); text-decoration:none; font-weight:600; }

/* Responsivo */
@media (max-width:700px) {
  nav { padding: 12px; }
  .container { margin: 16px; padding: 16px; }
  .menu { display:none; }
}
main.js
// Seletores
const formPost = document.querySelector('#form-post');
const tituloInput = document.querySelector('#titulo'); // seletor do título (entrada)
const conteudoInput = document.querySelector('#conteudo'); // seletor do conteúdo (entrada)

const tituloRenderizar = document.querySelector('#renderizador-titulo'); // onde renderizar o título
const conteudoRenderizar = document.querySelector('#renderizador-conteudo'); // onde renderizar o conteúdo
const postMeta = document.querySelector('#post-meta'); // meta info (id, status)
const btnPost = document.querySelector('#btn-post');

// URL da API (conforme especificação)
const URL_API = 'https://jsonplaceholder.typicode.com/posts';

// Evento de submit do formulário
formPost.addEventListener('submit', function (e) {
  e.preventDefault(); // Evita recarregar a página

  // coleta os valores atuais
  const tituloValor = tituloInput.value.trim();
  const conteudoValor = conteudoInput.value.trim();

  // Validação simples
  if (!tituloValor || !conteudoValor) {
    alert('Por favor preencha título e conteúdo antes de postar.');
    return;
  }

  // Montar o objeto 'data' exatamente como solicitado
  const data = {
    title: tituloValor,
    body: conteudoValor,
    userId: 1
  };

  // Feedback visual - desabilitar botão enquanto requisita
  btnPost.disabled = true;
  btnPost.textContent = 'Postando...';

  // Fazer o POST com fetch
  fetch(URL_API, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json; charset=UTF-8'
    },
    body: JSON.stringify(data)
  })
    .then((response) => {
      if (!response.ok) {
        throw new Error(`Erro na requisição: ${response.status}`);
      }
      return response.json();
    })
    .then((retorno) => {
      // 'retorno' contém o objeto enviado + id gerado pela API de teste
      // Renderizar o título e conteúdo no DOM
      tituloRenderizar.innerText = retorno.title;
      conteudoRenderizar.innerText = retorno.body;

      // meta info (ex.: id retornado)
      postMeta.innerText = `Post id: ${retorno.id} • userId: ${retorno.userId}`;

      // limpar o form (se desejar)
      formPost.reset();
    })
    .catch((err) => {
      console.error(err);
      alert('Ocorreu um erro ao postar. Veja o console para mais detalhes.');
    })
    .finally(() => {
      btnPost.disabled = false;
      btnPost.textContent = 'Postar';
    });
});
