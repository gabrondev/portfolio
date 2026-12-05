# Gestão de conteúdo

## Modelo e formato

Markdown puro com extensões GFM é o formato canônico do corpo do artigo. Armazenar o texto integral em PostgreSQL (TEXT via Prisma). Separar metadados consultáveis em campos relacionais: identificador, título, slug único, descrição, estado editorial, datas e tags. Assets possuem chave de storage, MIME, tamanho, largura/altura quando aplicável e referência aos artigos. Schema exato e migração serão definidos após inspeção da base existente.

Rascunho nunca é público. Definir semântica de edição de artigo publicado (alteração imediata versus rascunho de revisão) antes de implementar. Preservar slugs publicados; alteração deliberada requer redirecionamento. Não duplicar fontes de verdade. HTML renderizado, índices e arquivos exportáveis são derivados.

## Importação e exportação

Importar .md em UTF-8, com YAML Front Matter opcional e validação de metadados. Preservar corpo, código, links e formatação; tratar conflitos de slug sem sobrescrever automaticamente. Imagens locais/relativas precisam de resolução explícita; não buscar arbitrariamente URLs no servidor. Usar gray-matter ou solução equivalente validada.

Download público do .md completo, com título, autor, descrição, tags, datas, URL canônica e links absolutos para assets públicos; Content-Type text/markdown; charset=utf-8 e nome de arquivo seguro baseado no slug. Disponibilizar copiar Markdown como conveniência. A exportação deve refletir a versão publicada, nunca rascunho. Escolher rota cacheável ou arquivo derivado no R2 considerando custo e invalidacão. Não armazenar uma segunda versão editável. O arquivo mantém referências às imagens, não incorpora os binários; download offline completo é fora do escopo inicial.

## Pipeline de renderização

Preferir react-markdown com mapeamento de elementos para componentes React próprios. Remark/GFM → mdast → Rehype/hast → componentes de apresentação. Usar remark-gfm, rehype-slug e rehype-autolink-headings conforme necessário; realce com Shiki e integração Rehype. Verificar suporte a plugins assíncronos/Server Components conforme versões; não carregar o motor inteiro no navegador público. Não implementar parser do zero. MDX e HTML arbitrário ficam fora do padrão por portabilidade e segurança; avaliar sanitização e ordem dos plugins, inclusive IDs, links e atributos.

Centralizar renderizador e componentes de headings, parágrafos, imagens, links, listas, tabelas, citações e blocos de código. Tailwind Typography é opcional; não depender de overrides frágeis. Blog e preview devem compartilhar regras e estilos; testar paridade. Convenções de callouts Markdown podem ser consideradas após o básico. Índice e âncoras devem tratar títulos repetidos e caracteres especiais.

## Imagens e mídia

R2 Standard armazena objetos; PostgreSQL mantém metadados. Upload autenticado, validar tipo real e tamanho, processar imagens com Sharp quando adequado, obter dimensões e comprimir sem degradar diagramas. Usar chaves únicas/imutáveis, evitar exposição de arquivos privados de rascunhos e definir ciclo de exclusão sem quebrar artigos que compartilham assets. Não confiar em nomes e MIME enviados pelo cliente.

Markdown usa URLs absolutas públicas e texto alternativo. Resolver dimensões através de metadados retornados com o artigo (sem N+1 ou consulta por imagem durante leitura). Adaptar img para ArticleImage com Next Image, width/height ou contêiner dimensionado, sizes responsivo e remotePatterns restritos. Tratar imagens inline/decorativas e estrutura HTML válida; evitar transformar toda imagem em figure dentro de p. Estratégia inicial: origem otimizada com Sharp e Next Image padrão; gerar variantes no upload e loader personalizado apenas se as cotas/custo justificarem.

## Publicação

Validar conteúdo, metadados, referências e autorização antes de persistir. Publicar/despublicar por operação explícita e tratar falha posterior de revalidação conforme arquitetura. Pesquisa, tags, RSS, sitemap, comentários e download devem refletir o estado público; definir identificador estável para thread de comentários. Evitar expor conteúdo privado em logs, previews públicos ou índices de busca.

## Referências oficiais

- https://github.com/remarkjs/react-markdown
- https://github.com/remarkjs/remark-gfm
- https://github.com/rehypejs/rehype
- https://shiki.style/
- https://sharp.pixelplumbing.com/
- https://nextjs.org/docs/app/api-reference/components/image
