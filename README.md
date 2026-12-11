# Ranking24 — Plataforma de SEO rápido para o Google

Plataforma completa e 100% estática (HTML + CSS + JavaScript), pronta a alojar gratuitamente no **GitHub Pages**. Permite que os utilizadores se registem, submetam blogs, sites, jornais, revistas e magazines, acompanhem o SEO e consumam **feeds de notícias ao vivo** das principais redações da web.

## Funcionalidades

- Landing page completa (como funciona, funcionalidades, planos, FAQ)
- Registo e login de utilizadores (demo com `localStorage`)
- Painel do utilizador: submissão de sites (blog, jornal, revista, magazine, portal)
- Feeds de notícias ao vivo (RSS de Google Notícias, RTP, Observador, Público, BBC, NYT, CNN…) via proxy CORS — sem servidor
- Ferramentas SEO: gerador de meta tags, gerador de `sitemap.xml`, gerador de `robots.txt`, guia de indexação acelerada (Google Search Console)
- Design responsivo (telemóvel, tablet, desktop)
- `robots.txt`, `sitemap.xml` e meta tags SEO da própria plataforma

## Publicar no GitHub Pages em 3 passos

1. Crie um repositório no GitHub (ex.: `ranking24`) e faça upload destes ficheiros (ou `git push`).
2. No repositório: **Settings → Pages → Source: Deploy from a branch → Branch: `main` / pasta `/ (root)` → Save**.
3. Em 1–2 minutos o site fica em `https://SEU-USUARIO.github.io/ranking24/`.

Antes de publicar, substitua `SEU-USUARIO` nos ficheiros `index.html` (tag `canonical`) e `sitemap.xml`.

## Estrutura

```
ranking24/
├── index.html        # Landing page
├── registo.html      # Registo e login
├── painel.html       # Painel do utilizador (sites, feeds, ferramentas)
├── 404.html
├── robots.txt
├── sitemap.xml
├── css/estilo.css
└── js/
    ├── app.js        # Autenticação e armazenamento local
    ├── feeds.js      # Motor de feeds RSS ao vivo
    └── painel.js     # Lógica do painel e ferramentas SEO
```

## Personalizar os feeds de notícias

Edite o array `FONTES` em `js/feeds.js` — adicione ou remova fontes RSS à vontade (qualquer URL de feed RSS/Atom funciona).

## Notas importantes (produção)

- **Dados dos utilizadores**: esta versão guarda contas e sites no `localStorage` do navegador (demo). Para produção real, ligue o `js/app.js` ao Firebase Authentication + Firestore, Supabase ou um backend próprio — a interface já está desenhada para isso.
- **Pagamentos**: os planos são demonstrativos; integre Stripe/PayPal se quiser cobrar.
- **Ranking no Google**: a plataforma acelera a indexação (sitemap, robots, meta tags, ritmo de publicação), mas nenhuma ferramenta pode garantir uma posição exata no Google — isso depende também da concorrência e da qualidade do conteúdo. Recomenda-se publicar 20 notícias/dia para maximizar resultados.

## Licença

MIT
