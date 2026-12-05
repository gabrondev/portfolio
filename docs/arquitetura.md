# Arquitetura

## Estado e alvo

Este documento descreve a arquitetura-alvo aprovada, não uma implementação concluída. A auditoria inicial deve confrontar o código, dependências, schema, scripts, deploys e convenções reais antes de alterar arquivos. O portfólio existente separa backend, core e frontend; acrescentar o CMS sem reestruturação gratuita.

| Componente | Tecnologia / responsabilidade |
| --- | --- |
| frontend | Next.js, React, TypeScript, TailwindCSS; blog público na Vercel |
| cms | Next.js, React, TypeScript, TailwindCSS; SPA privada na Vercel |
| backend | NestJS, Prisma; API no Fly.io |
| core | Domínio e casos de uso, conforme padrões reais do projeto |
| Banco | PostgreSQL no Supabase |
| Object storage | Cloudflare R2 |
| Repositório | GitHub: código e documentação, não fonte de verdade dos artigos |

Preservar versões e estrutura existentes quando compatíveis. Atualizações de dependência e novos workspaces exigem razão concreta. O template MicroSaaS da FormaçãoDEV é referência de organização, não justificativa para incorporar Firebase, Turborepo ou funcionalidades multiusuário. Confirmar nomes e limites de módulos na auditoria.

## Dependências e responsabilidades

O domínio modela regras e invariantes sem depender da interface, NestJS, Prisma ou provedores. Casos de uso coordenam operações; contratos de repositórios e providers representam fronteiras necessárias. Adaptadores implementam persistência, mídia e integrações. Controllers cuidam da fronteira HTTP, validação, autorização e delegação. Frontends usam contratos bem definidos; regras de negócio e segredos não vivem em componentes. Usar facades, value objects e abstrações somente onde o projeto ou problema justifique.

PostgreSQL é fonte única de verdade para conteúdo Markdown e metadados, tags, estado editorial e referências aos assets. R2 armazena binários e eventualmente artefatos derivados. Não guardar assets no filesystem efêmero do Fly.io. Não manter conteúdo publicado concorrente em Git ou em HTML persistido sem motivo.

## Renderização

| Funcionalidade | Estratégia alvo |
| --- | --- |
| Home, artigos, tags | SSG/pré-renderização + ISR sob demanda |
| Sobre | SSG |
| Pesquisa | CSR com índice público cacheável/revalidável, carregado sob demanda |
| RSS, sitemap | Geração pública com cache e revalidação |
| CMS | CSR; verificação de autorização na API |
| Preview privado | CSR autenticado inicialmente; SSR somente se justificar |
| Comentários | CSR lazy loading |
| Download Markdown | Rota pública cacheável ou artefato derivado no R2; decisão na etapa de conteúdo |

Server Components por padrão no blog; Client Components apenas para interação. Não forçar SSR, ISR ou CSR por modismo. Next.js exige atenção à versão e configuração de cache: validar APIs de revalidação aplicáveis ao projeto e comportamento em produção.

## Publicação e cold start

CMS → API autenticada → validação e transação de dados → confirmação de persistência → revalidação autenticada do Next.js → atualização das páginas e recursos afetados. Incluir home, artigo, tags antigas/novas, índice de pesquisa, RSS, sitemap e exportação. Distinguir persistência concluída de publicação visível; falha de revalidação deve ser observável e repetível, sem repetir a mutação desnecessariamente.

Páginas em cache normalmente evitam dependência direta do Fly.io/Supabase. Cache miss, novo slug, build e regeneração ainda podem acordar o backend ou falhar se serviços estiverem indisponíveis. Verificar estratégia de cache, timeout, stale content, tratamento de falhas e aquecimento pontual pós-publicação. Não utilizar keep-alive artificial como padrão. Confirmar como remoção/despublicação invalida conteúdo, inclusive download e busca.

Se houver evidência de necessidade de independência maior, estudar snapshots públicos derivados no R2; não implementar antecipadamente. Preservar contrato de leitura pública que jamais exponha rascunhos ou campos privados.

## Referências

- https://nextjs.org/docs
- https://docs.nestjs.com/
- https://www.prisma.io/docs
- https://supabase.com/docs
- https://developers.cloudflare.com/r2/
