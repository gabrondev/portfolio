# Padrões de desenvolvimento

## Filosofia

Escrever código simples, legível e proporcional. Aplicar KISS, YAGNI, SOLID pragmático, modularidade por domínio e separação de responsabilidades. Não criar camadas vazias, abstrações genéricas ou frameworks internos apenas por aderência nominal a padrões. Reutilizar o que já funciona e remover o que perdeu finalidade após comprovar dependências.

A FormaçãoDEV é referência principal para estilo arquitetural. Na auditoria, identificar exemplos reais no portfólio e no MicroSaaS fornecido pelo autor: entidades, value objects, use cases, repositories, providers, DTOs, facades, componentes, hooks, contextos, layouts e route groups. Adotar somente padrões pertinentes, mantendo coerência com a base atual. Não presumir que todo padrão do template seja obrigatório.

## Convenções

- Preservar organização de diretórios, nomes e estilo já consolidados; documentar mudanças necessárias antes de padronizar em massa.
- Preferir nomes semânticos e domínio em português quando coerente com a base, mantendo termos técnicos consagrados como hook, provider, repository e service. Evitar misturar idiomas arbitrariamente.
- TypeScript com tipos explícitos nas fronteiras e inferência local quando clara; evitar any e coerções que ocultem erros. Validar dados de entrada em runtime quando necessário.
- Casos de uso expressam uma intenção; controllers e componentes não acumulam regras de negócio. Dependências externas ficam em adaptadores.
- Componentes pequenos quando há uma responsabilidade clara; hooks extraem comportamento reutilizável, contexts apenas para estado realmente compartilhado. Evitar abstração prematura.
- Usar dependências e ferramentas existentes antes de adicionar novas; pesquisar documentação oficial da versão instalada e justificar novas bibliotecas.
- Usar Conventional Commits em português, com escopo quando útil e alterações pequenas e rastreáveis. Ex.: docs: definir arquitetura do blog. Não misturar refatoração alheia à tarefa.

## Trabalho orientado pelo aprendizado

Consultar AGENTS.md. O autor implementa e escreve testes. A IA prepara explicações, referências, sequência de trabalho e critérios; revisa sem entregar correções prontas. Para investigar erros, partir de reprodução, evidências, hipóteses e experimentos pequenos. Antes de encerrar uma tarefa, conferir contrato, comportamento, segurança, testes e documentação.

## Revisão

Priorizar defeitos funcionais, riscos de segurança, perda de dados, quebra de contrato e problemas de performance antes de sugestões de estilo. Toda crítica relevante deve incluir impacto e evidência. Não promover preferência pessoal a regra; não reabrir decisão aprovada sem evidência. Só considerar concluído o que foi verificado.
