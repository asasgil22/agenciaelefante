# Diagnóstico e versão nova — Agência Elefante

Analisado em 14/12/2026: `http://curriculodosergio.dx.am/agenciaelefante/`
Versão nova: `agencia-elefante-novo/` (index.html + assets/img, sem dependências externas)

## Problemas encontrados no site atual

### 1. O conteúdo principal não aparece para quem chega sem referer
Pedindo as imagens direto (sem cabeçalho `Referer`), o AwardSpace devolve **403 Access Denied**:
`assets/images/logo.png`, `pf1..pf8.jpg`, `servicerightimg.jpg`, `stab1.png`.
Isso quebra o logo, o mockup e as 8 miniaturas do portfólio em prévia de link (WhatsApp/Instagram),
no Google Imagens e em qualquer teste de ferramenta de SEO. Testado: com `Referer` → 200, sem → 403.

### 2. SEO praticamente inexistente
- `<meta name="description" content="">` vazia;
- `<html lang="">` sem idioma;
- sem Open Graph / Twitter Card (link compartilhado no WhatsApp sai sem imagem e sem texto);
- sem `canonical`, sem `robots.txt` (404), sem `sitemap.xml` (404);
- `apple-touch-icon.png` não existe (404);
- títulos de seção em `<h2>` sem hierarquia coerente e um `<h1>` só no hero — ok, mas sem palavra-chave.

### 3. Domínio: o site não tem endereço próprio
`agenciaelefante.com` (o domínio citado no rodapé e na assinatura) **não resolve DNS** hoje.
O site só existe em `curriculodosergio.dx.am/agenciaelefante/`, subpasta de domínio de terceiro,
em HTTP (sem cadeado) — o Chrome marca como "Não seguro".

### 4. Peso e desempenho
- **5,19 MB** de assets únicos na primeira visita (sem cache).
- `loading.gif` do preloader: **672 KB**; `homebg.jpg`: **645 KB**; `trailbg.jpg`: **507 KB**.
- 15 folhas de CSS (incluindo `bootstrap.css` **e** `bootstrap.min.css` — a mesma coisa duas vezes),
  e `slick.js` + `slick.min.js` carregados como se estivessem em `assets/css/`.
- jQuery 1.11.2 (2014), Bootstrap 3, Modernizr 2.8, respond.js: stack de 2015.
- `slick`, `fancybox`, `masonry` e `magnific-popup` são carregados mas **não são usados** na página.
- Sem compressão gzip/brotli na resposta do servidor.

### 5. Bugs de conteúdo e de código
- Botões "CONTATO" do hero e do "Quem somos" têm `href=""` → **recarregam a página** em vez de ir ao formulário.
- Ícone do GitHub no rodapé com `href=""` (link morto); o Instagram aponta para `http://`.
- `<h33>` e `<h34>` — tags que não existem; `<p>` envolvendo `<h33>`; `<h4>` usado como parágrafo de endereço.
- `<input ... name="subject" name="assunto">` — atributo `name` duplicado; o campo chega vazio no servidor.
- `<input type="text" ... type="email">` — `type` duplicado no campo de e-mail.
- Formulário vai para `enviar_AE.php`, que responde 200 mesmo sem validação visível — não há confirmação para o usuário.
- Rodapé: "agenciaelefante.com**2020**" (falta espaço e o ano não atualiza).
- Os "4 diferenciais" (Design limpo, Código aberto, Ideias criativas, Suporte 24h) não têm texto nem link.
- Portfólio com 6 dos 8 itens repetidos ("São Sebastião" 4x) e filtros de categoria sem função aparente.
- Sem página de obrigado, sem WhatsApp clicável, sem telefone `tel:`.
- Textos com erros: "possições", "Periodico", "Veiculo", "hotsites com o que existe de mais moderno".

## O que a versão nova faz

- **Página única, 26 KB de HTML + 1,1 MB de imagens otimizadas** (era 5,19 MB): hero 205 KB, mockup 62 KB,
  8 peças entre 68 e 154 KB (redimensionadas e recomprimidas).
- **Zero dependências**: sem jQuery, Bootstrap, Modernizr nem plugins. CSS e JS inline, sistema de fontes
  do próprio aparelho (carrega instantâneo, sem depender de fontes externas).
- `lang="pt-BR"`, título e description com palavras-chave (comunicação digital, publicidade, Niterói),
  Open Graph com imagem, `canonical`, favicon SVG.
- Logo recriada em **SVG** (a original é um PNG de 141×52 px, borrado em telas grandes).
- Menu fixo com versão mobile (botão hambúrguer testado em 390 px: sem overflow horizontal).
- CTAs reais: "Pedir orçamento" no topo, no hero e no fim; botão flutuante de WhatsApp;
  telefones com `tel:` e `mailto:`.
- Portfólio em grid com legenda por trabalho e clique para ver a peça inteira (a imagem abre em tamanho real).
- Formulário com validação, sem `name` duplicado; ao enviar, **abre o WhatsApp já com a mensagem escrita**
  (não depende do PHP do servidor, que hoje não dá retorno nenhum ao usuário).
- Acessibilidade: contraste, `aria-expanded` no menu, `alt` em todas as imagens, respeito a
  `prefers-reduced-motion`, foco visível nos campos.
- Rodapé com ano automático e sem link morto.

## O que ficou pendente (depende de você)

1. **Depoimentos de exemplo**: os três blocos de depoimento estão com "Nome do cliente / Cargo · Empresa"
   como marcador. Troque por falas reais ou remova a seção — o código do bloco está entre
   `<section class="alt">` (Depoimentos) e a seção de contato.
2. **Números do topo** ("+10 marcas", "24h", "BR + EUA"): ajuste para os números reais.
3. **Descrição dos trabalhos do portfólio**: hoje cada peça tem só cliente + segmento. Vale uma linha
   sobre o que foi feito (ex.: "campanha de matrícula 2020 — cartaz, posts e landing page").
4. **Logo oficial em vetor**: a SVG é uma recriação próxima; se você tiver o arquivo original (AI/SVG/PDF),
   é só trocar o `<svg>` do topo.
5. **HTTPS e domínio próprio**: registrar/renovar `agenciaelefante.com` e apontar para a hospedagem;
   hoje o site vive em HTTP dentro do AwardSpace.
6. **Formulário por e-mail**: se quiser receber em `contato@agenciaelefante.com` em vez de WhatsApp,
   é preciso um endpoint (PHP/Formspree) — o site atual já tem `enviar_AE.php`, dá para reaproveitar.

## Como publicar

1. Baixe (FTP do AwardSpace) o conteúdo atual de `/agenciaelefante/` como backup.
2. Envie o `index.html` novo e a pasta `assets/img/` para a mesma pasta.
   As imagens antigas (`pf*.jpg`, `homebg.jpg`, etc.) deixam de ser usadas — podem ficar ou ser removidas.
3. Confirme em `http://curriculodosergio.dx.am/agenciaelefante/` e teste: menu no celular,
   envio do formulário, WhatsApp e telefone.
4. Opcional: criar `robots.txt` e `sitemap.xml` na raiz do domínio depois de ter o domínio definitivo.
