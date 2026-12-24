# Site Blasfen Lubrificantes Industriais

Site institucional da Blasfen, distribuidora de óleos, graxas e desengraxantes industriais em Rio do Sul – SC. O objetivo é levar o visitante a pedir uma recomendação técnica pelo WhatsApp ou pelo formulário (o site não vende on-line).

![HTML](https://img.shields.io/badge/HTML%2FCSS%2FJS-est%C3%A1tico-E34F26) ![Render](https://img.shields.io/badge/deploy-Render%20(static)-46E3B7) ![Status](https://img.shields.io/badge/status-mudan%C3%A7as%20locais%20pendentes-orange)

Domínio configurado no site: `www.blasfenlubrificantes.com.br`.

## Status

> **Há mudanças locais pendentes de validação.** No computador da Geovana existem alterações ainda não enviadas para este repositório sobre a **posição dos itens nas abas (menu de navegação)** e a **interface da página de produtos**. Elas vão ser validadas e enviadas depois. Até lá, evite editar o menu, as páginas em `produtos/`, `css/`, `js/` e `dist/` direto aqui no GitHub, para não gerar conflito.

Pendências registradas em `Itens faltantes pro site`:

- Criar a conta do Google Analytics e colocar o ID em `js/main.js` (`BLASFEN_GA_ID`); enquanto o ID estiver vazio, o aviso de cookies não aparece.
- Cadastrar o site no Google Search Console e criar o Perfil da Empresa no Google.
- Revisão jurídica rápida da Política de Privacidade e dos Termos de Uso.
- Hospedagem com suporte a `.htaccess`, SSL e backup diário (se sair do Render).

## Funcionalidades

- Páginas: Início, A Blasfen (`sobre`), Produtos, Contato, Obrigado, Política de Privacidade, Termos de Uso e 404.
- Linhas de produto: Desengraxantes, Metalworking, Graxas e Lubrificantes Especiais, Pastas de Montagem e Indústria de Plásticos.
- WhatsApp em todas as páginas, com mensagem pronta conforme a página.
- Formulário de contato (via FormSubmit) com consentimento LGPD, que leva para a página de Obrigado.
- Aviso de cookies e Google Analytics carregado só depois do consentimento (`js/main.js`).
- Tema claro/escuro (`js/tema.js`).
- SEO: `sitemap.xml`, `robots.txt`, `llms.txt`, `site.webmanifest`, metatags e imagem de compartilhamento.
- URLs amigáveis (`/produtos/metalworking` em vez de `/produtos/metalworking.html`) e redirecionamento das linhas retiradas (Florestal, Eco Spray) e do antigo blog.
- Cabeçalhos de segurança (CSP, HSTS, X-Frame-Options etc.) no `render.yaml` e no `.htaccess`.

## Stack

- HTML, CSS e JavaScript puros (sem framework)
- Python 3 só para o build de produção (`tools/build.py`, com `minify-html`, `rcssmin` e `rjsmin`)
- Deploy: Render (site estático publicando a pasta `dist/`, configurado em `render.yaml`); o `.htaccess` cobre hospedagens Apache/LiteSpeed

## Como rodar localmente

Na raiz do repositório:

```bash
python -m http.server 5173
```

Abra <http://localhost:5173>. Em desenvolvimento as páginas usam links `.html` normais; as URLs amigáveis só existem no build.

## Build de produção

O Render publica a pasta `dist/` como está (não roda build no servidor). Então, depois de mudar qualquer página, CSS ou JS:

```bash
pip install minify-html rcssmin rjsmin
python tools/build.py
```

O script recria `dist/` com HTML/CSS/JS minificados, links amigáveis, caminhos absolutos e `?v=<hash>` nos assets (para o cache de 1 ano não servir versão velha). Faça commit da pasta `dist/` junto com as mudanças.

Para hospedagem Apache/LiteSpeed (Hostinger, HostGator etc.), envie o **conteúdo** de `dist/`, incluindo o `.htaccess` oculto, para a raiz do site.

## Testes

Não há testes automatizados. Antes de publicar, vale conferir as páginas no navegador (celular e desktop), o formulário de contato e os links do WhatsApp.

## Estrutura

```
.
├── index.html, sobre.html, contato.html, obrigado.html, 404.html
├── politica-de-privacidade.html, termos-de-uso.html
├── produtos/            # página geral + uma página por linha (_retirado/ guarda as linhas que saíram)
├── blog/                # blog técnico, retirado do site (não entra no build)
├── css/style.css
├── js/main.js           # menu, WhatsApp, cookies e Analytics
├── js/tema.js           # tema claro/escuro
├── images/  videos/     # imagens e vídeo de fundo da capa
├── dist/                # build de produção (o que o Render publica)
├── tools/
│   ├── build.py         # gera dist/
│   └── mover-para-lixo.bat  # move para lixo/ o que saiu do site (Windows)
├── docs/                # planejamento, análise de páginas e licenças de imagens (não vai para a hospedagem)
├── DESIGN.md            # referência de design (cores, tipografia, espaçamento)
├── render.yaml          # configuração do Render (rotas, redirecionamentos e cabeçalhos)
├── .htaccess            # mesma configuração para Apache/LiteSpeed
└── sitemap.xml, robots.txt, llms.txt, site.webmanifest
```

O planejamento completo (público, jornadas, mapa do site, wireframes e checklist) está em [`docs/planejamento.md`](docs/planejamento.md).

## Próximos passos

1. Validar e enviar as mudanças locais (posição dos itens nas abas e interface da página de produtos).
2. Fechar as pendências da seção [Status](#status) (Analytics, Search Console, revisão jurídica).
3. Automatizar o build (rodar `tools/build.py` no próprio Render ou num GitHub Action) para não depender de lembrar de gerar `dist/`.

## Autoria

Desenvolvido por [Geovana Blasius](https://github.com/GeovanaBlasius) para a Blasfen Lubrificantes Industriais.
