[qua 23/12 00:03] OS #1 — domínio, blog e materiais pendentes

## Domínio barbaramaglia.com.br (pedido 3)
Verificado 23/12/2026 no DNS público: `barbaramaglia.com.br` e `www.barbaramaglia.com.br`
retornam NXDOMAIN (sem NS/A/CNAME). Não há redirecionamento 301 e ele não pode ser
criado só no repositório. Para concluir, fora do código:
1. Confirmar registro/propriedade de `barbaramaglia.com.br` no registrador.
2. No Firebase Hosting (site `bamaglia-site`), adicionar os domínios personalizados
   `barbaramaglia.com.br` e `www.barbaramaglia.com.br`.
3. Criar no DNS os registros que o Firebase indicar (A/TXT) e aguardar o certificado.
4. Definir o domínio canônico (recomendado: sem www, como já está no canonical/sitemap)
   e redirecionar o outro com 301 no Firebase.
Canonical, Open Graph, robots e sitemap já apontam para `https://barbaramaglia.com.br/`.

## Blog — fluxo 1 post/semana (pedido 6)
1. Marketing escolhe o conteúdo do Instagram que mais performou e envia texto + foto
   do ensaio aprovados pela Bárbara (nada entra sem aprovação dela).
2. DEV adiciona o post em `js/main.js` (`BLOG_POSTS`, próximo id) e o card em
   `index.html` (seção `#blog`), com título/descrição contendo o termo de busca do tema
   (ex.: apoio parental, psicóloga infantil Passo Fundo, Violeta sem chupeta).
3. Foto do ensaio entra em `assets/images/blog/` (nome curto, sem espaços, .webp + .jpg)
   e substitui a imagem do card; alt descritivo obrigatório.
4. Atualizar `sitemap.xml` (lastmod) e conferir no mobile antes de avisar a Mimo.
Modelo de entrada: `docs/blog-post-modelo.md`.

## Materiais que faltam (bloqueiam fechar a OS)
- Capa de "Violeta sem chupeta" (arquivo aprovado).
- Links de compra conferidos: Amazon, Shopee, site da Editora Matrescência.
- Bio/textos novos da Autora aprovados (a seção usa só texto já existente).
- Fotos do ensaio profissional para o blog.
- Decisão: processo do Apoio Parental é 1–2 sessões (OS) ou 3–5 encontros (FAQ atual)?
- Confirmar cidade do SEO: Passo Fundo (OS) — keywords antigas citavam Caxias do Sul.
