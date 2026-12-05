# Decisões arquiteturais

Registro de direção aprovada em conversa em 05/12/2026. Decisões aceitas definem o alvo, não comprovam implementação. Mudanças exigem evidência, comparação de alternativas, impacto e aprovação do autor. Detalhes técnicos ainda sujeitos à auditoria e aos critérios de aceite.

| ID | Estado | Decisão e justificativa |
| --- | --- | --- |
| ADR-001 | Aceita | Blog pessoal substitui vitrine e assistente IA; preservar artigos e histórico. |
| ADR-002 | Aceita | CMS separado, single-user permanente; excluir recursos de SaaS multiusuário. |
| ADR-003 | Aceita | Manter Next.js/React/TS/Tailwind, NestJS, core, Prisma/PostgreSQL, Vercel e Fly.io, respeitando a FormaçãoDEV. |
| ADR-004 | Aceita | Markdown puro/GFM em TEXT no PostgreSQL como fonte única de verdade; metadados relacionais; Git apenas para código/documentação. Publicar sem novo deploy. |
| ADR-005 | Aceita | R2 para assets; metadata no banco; Sharp para processamento; arquivos privados protegidos; não armazenar binários no banco ou filesystem efêmero. Validar cotas. |
| ADR-006 | Aceita | React Markdown + Remark/Rehype com componentes próprios, Shiki, Next Image e dimensões conhecidas. Evitar MDX e HTML arbitrário por portabilidade e segurança. Bibliotecas e versões serão validadas no código. |
| ADR-007 | Aceita | SSG + ISR no conteúdo público, CSR para CMS/interações, SSR somente onde justificar; revalidação sob demanda e mitigação de cold start sem keep-alive artificial. |
| ADR-008 | Aceita | Disponibilizar download .md e cópia do conteúdo publicado com metadados e URLs absolutas. |
| ADR-009 | Aceita | Pesquisa cliente com índice cacheável; Fuse.js como escolha inicial, sem motor externo. |
| ADR-010 | Aceita | Custo operacional zero como objetivo, sem garantia de franquias; aprovar novos custos antes de assumir compromisso. |
| ADR-011 | Aceita | Autor escreve 100% do código; IA como Tech Lead/mentor/pesquisador/revisor; documentação quando solicitada. |
| ADR-012 | Preferência a validar | Giscus para comentários, Disqus como alternativa; ponderar conta GitHub, privacidade, anúncios e integração. |

## Decisões pendentes (não antecipar implementação)

- Estratégia exata de autenticação e sessão de administrador.
- Estrutura final de módulos e contratos conforme auditoria; schema e migrations.
- Semântica de edição de artigo já publicado e preservação de versões.
- Configuração de domínio e separação público/privado de assets; política de exclusão.
- Download em rota cacheável ou objeto derivado no R2; implementação de índice de busca.
- APIs de cache e revalidação compatíveis com Next.js instalado, estratégia de falhas e aquecimento.
- Design tokens, identidade visual e escolha final de comentários.
- Planos de serviço, limites, backups e procedimento operacional.

## Como registrar nova decisão

Adicionar identificador, data, estado (proposta/aceita/substituída/rejeitada), contexto e evidência, alternativas, decisão, consequências, documentos afetados e aprovação do autor. Não apagar histórico de decisões substituídas; indicar sucessora. Não duplicar especificações detalhadas aqui: consultar o documento temático.
