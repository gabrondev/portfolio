# Deploy e operação

## Infraestrutura-alvo

- Vercel: dois projetos separados (frontend público e CMS), com configurações apropriadas ao monorepo.
- Fly.io: backend NestJS em Docker; preservar infraestrutura atual e auto-stop/start quando adequado.
- Supabase: PostgreSQL, conexões e migrations conforme Prisma.
- Cloudflare R2: objetos de mídia e possíveis derivados públicos, domínio próprio quando configurável; separar objetos privados de públicos.
- GitHub: código e documentação. Publicação de artigo não depende de commit ou deploy do software.
- Comentários: serviço externo; Giscus preferido sujeito a validação, sem backend próprio.

Domínios reais, nomes de projetos, variáveis e contas serão confirmados na auditoria. Não assumir que exemplos de domínios são os definitivos.

## Ambientes

Desenvolvimento local, prévia/homologação isolada de produção, produção. Não usar credenciais ou dados de produção em testes destrutivos. Definir contratos de configuração e exemplos sem valores secretos; separar variáveis server-only das públicas. Verificar build de cada frontend, geração do blog e acesso ao core conforme organização real. Documentar deploy e rollback depois de validar o procedimento.

## Custo

Objetivo de custo operacional mensal zero, não garantia contratual. Verificar planos e cotas reais nas contas antes de ativar serviços, e novamente antes de deploy. R2 Standard costuma ter franquia de armazenamento e operações e egress direto gratuito; excedentes são cobrados. Vercel Hobby tem cotas de funções, transferência, cache e otimização de imagens, além de condições de uso; Fly.io pode cobrar por uso conforme plano; Supabase pode pausar projetos gratuitos inativos. Não assumir franquias históricas como vigentes. Domínio tem custo próprio de renovação.

Evitar keep-alive artificial, processamento repetido e downloads de índice desnecessários. Medir uso, configurar alertas/limites quando disponíveis, e avaliar alternativas antes de aceitar custos. Usar armazenamento de objetos, imagens comprimidas, cache e processamento de upload. Sem novos serviços pagos ou mudança de plano sem aprovação.

## Operação e recuperação

Antes de migration/deploy: revisar mudanças, testar, verificar backup e caminho de rollback, obter autorização. Separar deploy de código de publicação de conteúdo. Verificar cache hit/miss, cold start, revalidação, logs sanitizados, falhas de upload, URLs e SEO após homologação. Definir backup/exportação de artigos e mídia; testar restauração antes de depender dela. Não prometer disponibilidade absoluta com infraestrutura gratuita.

## Fontes oficiais para consulta

- https://vercel.com/docs e https://vercel.com/pricing
- https://fly.io/docs/ e https://fly.io/pricing/
- https://supabase.com/docs e https://supabase.com/pricing
- https://developers.cloudflare.com/r2/pricing/
- https://giscus.app/
