# Publicar o site na Hostinger

A hospedagem final é a **Hostinger** (servidor LiteSpeed, que lê o `.htaccess`).
A pasta `docs/` não vai para a hospedagem.

> Em resumo: **gere o `dist/`** e **envie o conteúdo dele** (inclusive o `.htaccess` oculto)
> para a pasta `public_html` da Hostinger. A raiz do repositório é o código-fonte;
> o que fica no ar é sempre o `dist/`.

## 1. Gerar o `dist/`

Na pasta do site, no seu PC:

```bash
pip install minify-html rcssmin rjsmin
python tools/build.py
```

Isso recria o `dist/` com HTML/CSS/JS minificados, URLs amigáveis e `?v=<hash>` nos
arquivos (para o cache de 1 ano não servir versão velha). Imagens que nenhuma página usa ficam
de fora (lista `NAO_PUBLICAR` em `tools/build.py`): o `dist/` tem cerca de 11 MB, tudo necessário. **Rode o build sempre que mudar
qualquer arquivo-fonte** — senão o `dist/` fica desatualizado.

## 2. Enviar para a Hostinger

### Opção A — Gerenciador de Arquivos / FTP (recomendada)

1. No hPanel: **Arquivos → Gerenciador de arquivos** (ou um FTP como o FileZilla).
2. Abra a pasta **`public_html`** do domínio.
3. Envie **todo o conteúdo de dentro de `dist/`** para `public_html` (os arquivos de
   dentro, não a pasta `dist` em si).
4. **Importante: mostre os arquivos ocultos** para não esquecer o **`.htaccess`** — é ele
   que força HTTPS, aplica os cabeçalhos de segurança (CSP, HSTS, etc.) e faz as URLs
   amigáveis. Sem o `.htaccess`, o site sobe "pelado", sem segurança nem redirecionamentos.
5. Ao atualizar, **substitua** os arquivos antigos.

### Opção B — Git do hPanel (opcional, avançado)

A Hostinger permite publicar a partir do GitHub (**Avançado → GIT**). O detalhe é que ela
publica o **repositório** na pasta escolhida, e o que precisa ir para o ar é o **`dist/`**,
não a raiz. Para usar Git auto-deploy sem complicação, seria preciso versionar o `dist/`
já pronto e apontar a publicação para ele. Enquanto isso não estiver combinado, **use a
Opção A** (build local + upload do `dist/`).

## 3. Domínio e HTTPS (uma vez só)

1. Apontar o domínio **`blasfenlubrificantes.com.br`** para a Hostinger (DNS).
2. No hPanel: **Segurança → SSL** e ativar o **certificado grátis (Let's Encrypt)** no
   domínio. **Sem o SSL o site quebra**, porque o `.htaccess` força HTTPS.
3. O `.htaccess` também redireciona tudo para **`www.`** — então o domínio com `www` é o
   endereço oficial (bate com as tags `canonical` e Open Graph do site).

## 4. Conferir depois de publicar

- Abrir `https://www.blasfenlubrificantes.com.br` e um endereço interno (ex.: `/contato`).
- Conferir os **cabeçalhos de segurança** num verificador de headers (ex.: securityheaders.com):
  o LiteSpeed quase sempre respeita o `.htaccess`, mas vale confirmar o CSP e o HSTS na
  primeira publicação.
- Testar o **formulário de contato** (depende de o FormSubmit estar ativado — veja abaixo).

## Pendências que dependem do cliente

Estes pontos não estão no código — precisam de informação ou ação do cliente:

1. **FormSubmit:** ativar o serviço com o e-mail `contato@blasfenlubrificantes.com.br`
   (clicar no e-mail de confirmação do 1º envio) e, de preferência, gerar o endpoint com
   código aleatório para esconder o e-mail e cortar spam.
2. **Google Analytics (GA4):** informar o Measurement ID (`G-XXXXXXX`) para ligar a medição.
3. **Domínio + SSL** na Hostinger (passo 3 acima).
4. **Revisão jurídica** da Política de Privacidade e dos Termos de Uso.
5. **Confirmar** dados de contato, autorização da marca Arbuz e conteúdo final dos produtos.
