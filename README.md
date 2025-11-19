# curriculo
meu curriculo
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Currículo — Seu Nome</title>
  <meta name="author" content="Seu Nome" />
  <style>
    :root{ --accent:#0b6cf6; --muted:#6b7280; --bg:#f8fafc; --card:#ffffff; }
    *{box-sizing:border-box}
    html,body{height:100%;margin:0;font-family:Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial; background:var(--bg); color:#0f172a}
    .container{max-width:900px;margin:32px auto;padding:24px}
    .card{background:var(--card);border-radius:12px;padding:28px;box-shadow:0 6px 20px rgba(2,6,23,0.06)}
    header{display:flex;gap:20px;align-items:center}
    .avatar{width:96px;height:96px;border-radius:12px;background:linear-gradient(135deg,var(--accent),#6ee7b7);display:flex;align-items:center;justify-content:center;color:#fff;font-weight:700;font-size:28px}
    h1{margin:0;font-size:28px}
    .role{color:var(--muted);margin-top:6px}
    .contact{margin-left:auto;text-align:right}
    .contact a{color:var(--accent);text-decoration:none}

    .grid{display:grid;grid-template-columns:1fr 320px;gap:20px;margin-top:22px}
    .section{margin-bottom:18px}
    h2{font-size:14px;margin:0 0 12px 0;letter-spacing:0.6px;color:#0b1226}
    p.small{margin:0;color:var(--muted)}

    .skills{display:flex;flex-wrap:wrap;gap:8px}
    .skill{background:#eef2ff;padding:6px 10px;border-radius:999px;font-size:13px}

    .experience{border-left:2px solid #eef2ff;padding-left:14px;margin-bottom:14px}
    .meta{font-size:13px;color:var(--muted)}
    .project-list{list-style:none;padding:0;margin:0}
    .project-list li{margin-bottom:10px}

    footer{display:flex;gap:12px;align-items:center;justify-content:flex-end;margin-top:18px}
    .btn{padding:10px 14px;border-radius:8px;border:0;cursor:pointer;font-weight:600}
    .btn-primary{background:var(--accent);color:white}
    .btn-ghost{background:transparent;border:1px solid #e6edf8}

    /* responsive */
    @media (max-width:880px){.grid{grid-template-columns:1fr;}.contact{text-align:left;margin-top:12px}}

    /* print */
    @media print{
      body{background:white}
      .container{box-shadow:none;margin:0;padding:0}
      .card{box-shadow:none;border-radius:0;padding:0}
      footer, .avatar{display:none}
      .grid{grid-template-columns:1fr}
    }
  </style>
</head>
<body>
  <div class="container">
    <div class="card">
      <header>
        <div class="avatar">SN</div>
        <div>
          <h1>Miguel Mota</h1>
          <div class="role">Técnico de Informática</div>
        </div>
        <div class="contact">
          <div class="section">
            <div><strong>Email:</strong> <a href="mailto:miguelmoliveira@cetii.pe.senac.br">seu@email.com</a></div>
            <div><strong>Tel:</strong> +55 (00) 9 0000‑0000</div>
            <div><strong>GitHub:</strong> <a href="https://github.com/miguelmoliveira-ai" target="_blank">github.com/miguelmoliveira-ai</a></div>
            <div><strong>Local:</strong> Cidade, Estado</div>
          </div>
        </div>
      </header>

      <main class="grid">
        <section>
          <div class="section">
            <h2>Resumo</h2>
            <p class="small">Técnico de Informática com experiência em manutenção de computadores, suporte ao usuário, redes básicas e configuração de sistemas. Trabalho com HTML semântico, CSS moderno (Flexbox, Grid), e JavaScript (ES6+). Gosto de transformar designs em experiências reais e testar hipóteses com dados.</p>
          </div>

          <div class="section">
            <h2>Experiência</h2>
            <div class="experience">
              <div><strong>Empresa ABC — Desenvolvedor Front‑end</strong></div>
              <div class="meta">mar/2022 — atual • São Paulo, SP</div>
              <p class="small">Desenvolvi e mantive aplicações web usando HTML5, CSS3 e JavaScript. Otimizei tempo de carregamento em 30% e implementei design responsivo e componentes acessíveis.</p>
            </div>

            <div class="experience">
              <div><strong>Startup XYZ — Estagiário</strong></div>
              <div class="meta">jul/2020 — fev/2022 • Remoto</div>
              <p class="small">Construção de páginas marketing, integração com APIs e tarefas de QA. Colaborei com a equipe de produto para melhorar fluxo de onboarding.</p>
            </div>
          </div>

          <div class="section">
            <h2>Projetos</h2>
            <ul class="project-list">
              <li><strong>Portfólio Pessoal</strong> — site responsivo com projetos e blog. <a href="https://seusite.com" target="_blank">seusite.com</a></li>
              <li><strong>App To‑Do</strong> — SPA em JavaScript (localStorage, testes unitários).</li>
            </ul>
          </div>

          <div class="section">
            <h2>Formação</h2>
            <div>
              <strong>Bacharel em Ciência da Computação</strong> — Universidade Exemplo, 2018 — 2022
            </div>
          </div>
        </section>

        <aside>
          <div class="section">
            <h2>Skills</h2>
            <div class="skills">
              <span class="skill">HTML5</span>
              <span class="skill">CSS3</span>
              <span class="skill">Flexbox</span>
              <span class="skill">CSS Grid</span>
              <span class="skill">JavaScript (ES6+)</span>
              <span class="skill">Git</span>
              <span class="skill">Acessibilidade (a11y)</span>
              <span class="skill">Responsive Design</span>
            </div>
          </div>

          <div class="section">
            <h2>Idiomas</h2>
            <p class="small"><strong>Português:</strong> Nativo<br><strong>Inglês:</strong> Intermediário/Avançado</p>
          </div>

          <div class="section">
            <h2>Certificados</h2>
            <p class="small">Ex.: Certificado Web Dev — Plataforma X (2023)</p>
          </div>

          <div class="section">
            <h2>Links</h2>
            <p class="small">
              GitHub: <a href="https://github.com/miguelmoliveira-ai" target="_blank">github.com/miguelmoliveira-ai</a><br>
              LinkedIn: <a href="https://linkedin.com/in/seuuser" target="_blank">linkedin.com/in/seuuser</a>
            </p>
          </div>
        </aside>
      </main>

      <footer>
        <button class="btn btn-primary" onclick="window.print()">Baixar/Imprimir PDF</button>
        <a class="btn btn-ghost" href="https://github.com/miguelmoliveira-ai" target="_blank">Ver no GitHub</a>
      </footer>
    </div>
  </div>
</body>
</html>
