# Visão do produto

## Propósito

Revitalizar o portfólio originado na FormaçãoDEV como blog pessoal de Gabron: presença digital, conhecimento técnico curado e aprendizado em público. O CMS é uma ferramenta privada do próprio autor, e o desenvolvimento manual de todo o software é parte essencial do projeto.

O blog constitui a camada pública de um segundo cérebro, não um depósito integral de notas. Capturar e organizar anotações do MBA, FormaçãoDEV, trabalho e estudos; consolidar com palavras próprias; revisar; importar Markdown; publicar. Preservar a separação entre notas privadas e conteúdo público. Não publicar dados de clientes, segredos, código corporativo ou material de terceiros sem autorização.

## Produto público

- Home como índice cronológico de artigos, agrupados por ano e mês, do mais recente ao mais antigo.
- Pesquisa por título, descrição, tags e conteúdo; navegação por tags; página Sobre.
- Leitura de artigos com título, datas, descrição, tags, tempo estimado, índice de seções, âncoras, imagens, tabelas, código com realce e botão de copiar, links internos e artigos relacionados.
- Comentários externos sob demanda; Giscus é a opção preferida para avaliação, com Disqus como alternativa.
- Download do artigo completo em Markdown (.md), com metadados e links absolutos; opção de copiar Markdown.
- RSS, sitemap, robots.txt, URLs amigáveis, metadados e redirecionamentos de URLs antigas relevantes.
- Interface minimalista, editorial, responsiva, acessível e rápida.

Rotas-alvo conceituais: /, /artigos/[slug], /tags, /tags/[slug], /sobre, /rss.xml, /sitemap.xml e /robots.txt. A rota de download será definida na etapa de conteúdo; preservar links antigos quando possível.

## CMS privado

Aplicação separada, com navegação client-side e uma única identidade administrativa. Dashboard enxuto; listagem, busca e filtros de artigos; criação, edição, rascunho, prévia, publicação, despublicação e exclusão; gerenciamento de tags e mídia; importação/exportação Markdown; metadados SEO e configurações essenciais. Prévia deve corresponder ao blog público.

**Single-user é uma restrição permanente, não uma simplificação temporária.** Nunca haverá cadastro de autores, multi-tenancy, colaboração, equipes ou níveis de permissão para diferentes autores.

## Fora do escopo

Remover vitrine de projetos, assistente IA, n8n e dependências que se tornarem desnecessárias, após mapear referências. Não adicionar newsletters, analytics próprios, plugins de CMS, IA editorial, grafo de conhecimento, pesquisa semântica, microsserviços ou recursos de SaaS sem necessidade real e aprovação. A autoria humana é regida pelo AGENTS.md.

## Sucesso

Publicar e consultar artigos sem deploy de código; exportar conhecimento em formato aberto; navegar no blog sem depender de chamadas à API para páginas normalmente cacheadas; manter custo de operação próximo de zero; preservar conteúdo existente e demonstrar domínio do software por meio da implementação feita pelo autor.
