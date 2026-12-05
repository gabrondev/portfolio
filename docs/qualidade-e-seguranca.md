# Qualidade e segurança

## Critérios de qualidade

Qualidade faz parte da entrega de cada funcionalidade. O autor escreve testes e implementa correções; a IA revisa e orienta. Antes de declarar uma etapa concluída, registrar evidências de lint, typecheck, testes, build e validação funcional pertinentes; não inventar resultados.

## SEO

Slugs únicos e URLs amigáveis; metadados específicos (title, description, canonical), Open Graph e Twitter Cards; sitemap/robots.txt e RSS válidos; JSON-LD BlogPosting com dados reais; redirecionamentos permanentes de URLs antigas úteis; 404 adequada; sem indexação de rascunhos, previews ou CMS. Robots não substitui autenticação. HTML público pré-renderizado com conteúdo e links rastreáveis. Imagens com alt e dimensões; headings semânticos; evitar duplicação de conteúdo.

## Acessibilidade e performance

Objetivo WCAG 2.2 AA: teclado, foco visível, contraste, labels, landmarks, hierarquia de títulos, leitores de tela e redução de movimento. Testar responsividade e estados de interface. Reservar espaço para mídias e comentários; evitar flicker e hydration mismatch. Server Components por padrão, JS mínimo, fontes e imagens otimizadas, carregamento tardio de comentários/pesquisa pesada.

Metas (não garantias): LCP <= 2,5 s, INP <= 200 ms, CLS <= 0,1 no percentil 75 quando houver dados reais; Lighthouse 95+ como objetivo laboratorial nas quatro categorias. Medir em condições representativas de mobile/desktop e não sacrificar acessibilidade por pontuação. Verificar cache hit/miss, cold start e comportamento durante falhas.

## Segurança

- CMS privado com uma identidade autorizada; sem cadastro público. Toda operação administrativa deve validar autenticação e autorização no backend, independentemente de proteção visual das rotas. Escolher mecanismo de sessão na etapa correspondente; não criar criptografia própria.
- Validar DTOs, limites de upload, URLs, MIME, nomes e slugs; sanitizar conteúdo renderizado conforme plugins, evitar HTML arbitrário e execução de MDX dinâmico. Proteger contra XSS, CSRF conforme sessão, SSRF, abuso e acesso indevido.
- CORS com origens explícitas, HTTPS, rate limiting proporcional, credenciais de privilégio mínimo, segredos somente em ambiente privado. Não copiar .env do template nem expor tokens R2/Supabase/revalidação ao cliente. Não registrar tokens, dados privados ou conteúdo sensível.
- Endpoint de revalidação autenticado e limitado a recursos previstos. Não permitir invalidação arbitrária por usuários públicos.
- Consultas públicas filtram estado publicado; testes devem cobrir rascunhos, despublicação, exportação, índices e assets privados. Considerar consistência eventual de cache e procedimentos de remoção urgente.
- Backup e recuperação dos dados e assets; não rodar migrations destrutivas sem backup, revisão e autorização.

## Estratégia de testes

Unitários para invariantes e casos de uso; integração para persistência, autorização, publicação, mídia e contratos; testes de UI/e2e para fluxos principais (importar, editar, publicar, pesquisar, ler, baixar, despublicar), responsividade e acessibilidade. Validar também erro de revalidação, slug duplicado, asset inválido, perda de sessão, indisponibilidade da API, links antigos e exportação UTF-8. Começar com ferramentas existentes; adicionar outras apenas se justificadas. Revisar testes escritos pelo autor sem gerar código por ele.

Referências: https://www.w3.org/TR/WCAG22/ ; https://web.dev/articles/vitals ; https://developers.google.com/search/docs ; https://owasp.org/
