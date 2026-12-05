# Roadmap

Estado inicial: documentação de direção criada; auditoria integral pendente. Nenhuma implementação da revitalização está homologada. A sequência abaixo é a fonte de verdade do progresso. Só marcar etapas concluídas após evidência e aprovação de Gabron. A IA guia e revisa; Gabron implementa 100% do código.

| Etapa | Estado inicial |
| --- | --- |
| 01 — Auditoria | Próxima ação |
| 02 — Simplificação | Pendente |
| 03 — Domínio e persistência | Pendente |
| 04 — Blog público | Pendente |
| 05 — Fundação do CMS | Pendente |
| 06 — Fluxo editorial e mídia | Pendente |
| 07 — Integrações e qualidade | Pendente |
| 08 — Deploy e homologação | Pendente |

## 01 — Auditoria

Ler árvore do repositório, manifests/lockfiles, core, módulos NestJS, Prisma/migrations, componentes Next.js, rotas, Markdown, auth, serviços e arquivos de deploy. Comparar padrões com o ZIP da FormaçãoDEV (se disponível; solicitar novamente se necessário), sem copiar segredos. Mapear rotas antigas e conteúdo existente, dependências e riscos de migração. Verificar branch e baseline com lint/testes/build pertinentes. Entrega: inventário manter/adaptar/remover, arquitetura real versus alvo e plano de preservação dos artigos. Aceite: autor valida inventário e decisões pendentes necessárias à próxima etapa. Nenhuma alteração de código antes disso.

## 02 — Simplificação

Autor remove projetos, assistente IA, n8n e dependências sem uso, preservando blog e dados. Auditar referências antes de excluir arquivos/tabelas; não executar migrations destrutivas antecipadamente. Aceite: blog existente permanece funcional; dependências removidas comprovadamente sem uso; build e regressões verificados; plano de redirecionamento e dados preservados.

## 03 — Domínio e persistência

Definir invariantes de Post/Tag/Asset, semântica de rascunho/publicação, slug, contratos e migração segura. Autor implementa casos de uso e persistência PostgreSQL, API pública apenas publicada e testes. Aceite: integridade, consultas e estados corretos; migration e rollback avaliados; artigos legados preservados.

## 04 — Blog público

Definir design e tokens; implementar home cronológica, artigo, tags, Sobre, pesquisa, pipeline Markdown e componentes, SSG/ISR e cache. Validar responsividade, links, SEO básico, imagens e estados. Aceite: leitura e pesquisa completas, páginas normalmente cacheadas sem chamada de runtime ao NestJS, sem flicker evitável; arquitetura de revalidação demonstrada.

## 05 — Fundação do CMS

Autor cria aplicação separada seguindo padrões da FormaçãoDEV, layout, navegação CSR, login, sessão e proteção de API. Aceite: somente identidade autorizada entra/atua; nenhuma necessidade multiusuário; contratos e erros compreendidos.

## 06 — Fluxo editorial e mídia

Editor Markdown, prévia, importação/exportação, CRUD de artigos/tags, upload Sharp/R2, download .md público e cópia, publicação/revalidação. Aceite: fluxo ponta a ponta validado sem deploy de código; estado público consistente; prévia equivalente; exportação UTF-8 e URLs absolutas; acesso privado protegido; falhas de atualização tratadas.

## 07 — Integrações e qualidade

Selecionar/configurar comentários externos, RSS, sitemap, canonical, dados estruturados e redirecionamentos; consolidar testes, acessibilidade, segurança e performance conforme documento de qualidade. Aceite: evidências e pendências registradas; riscos críticos resolvidos.

## 08 — Deploy e homologação

Confirmar planos e cotas; configurar Vercel/Fly.io/Supabase/R2 e domínios; validar ambientes, backup/rollback, publicação e cold start em condições reais; atualizar README com procedimentos verificados. Aceite: homologação do autor, checklist de deploy, custos monitoráveis e operação documentada. Não promover à produção sem autorização.

## Registro de progresso

Ao final de cada etapa, registrar data, evidências, arquivos relevantes, decisões novas, pendências e próxima ação. Não alterar a ordem ou abrir funcionalidades paralelas sem justificativa e aprovação. Checkpoints pequenos dentro da etapa são encorajados.
