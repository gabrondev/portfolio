# Design system

## Direção visual

Blog técnico de caráter editorial, minimalista, com conteúdo e tipografia como protagonistas. Evitar hero exagerado, carrosséis, cartões grandes e ornamentação desnecessária. CMS funcional e discreto, seguindo a organização de interface administrativa da FormaçãoDEV. Identidade visual própria; referências externas são inspiração, não modelos a copiar.

## Fundamentos

Definir tokens de cores semânticas (fundo, superfície, texto, texto secundário, borda, destaque, erro, sucesso), tipografia, espaçamento, raios, foco e transições. Consolidar após protótipo aprovado; não escolher paleta definitiva, fonte ou escala sem validação do autor. Tema claro/escuro consistente, respeitando preferência do usuário e evitando flash de tema e hydration mismatch. Mobile-first, contraste e foco visível.

## Blog

Header discreto com identidade e navegação Artigos/Sobre; pesquisa facilmente acessível, filtros/tags, grupos de ano e mês e lista legível. Página de artigo com largura de leitura confortável, hierarquia tipográfica, índice de seções quando útil, código rolável, imagens responsivas, links e controles de download/cópia do Markdown. Comentários carregados sem bloquear a leitura. Rodapé simples com links relevantes e RSS.

## CMS

Layout administrativo com navegação previsível, listagem de artigos, estados de publicação, filtros e ações claras. Editor Markdown com modos edição, prévia e dividido (adaptado a telas pequenas). Importação, upload e feedback de publicação; distinguir erro de salvamento de atraso na atualização pública. Confirmação para ações destrutivas. Não projetar telas de equipes ou autores.

## Qualidade de interação

Pixel perfect significa consistência de alinhamento, espaçamento, tipografia e responsividade, não dimensões rígidas. Validar estados vazio, carregando, erro, sucesso, foco, hover e desabilitado. Reservar dimensões para imagens e componentes externos; evitar flicker, shifts, scroll horizontal indevido e transições excessivas. Respeitar prefers-reduced-motion. Usar HTML semântico, navegação por teclado e controles nomeados. Testar mobile/tablet/desktop e ambos os temas.

## Artefatos futuros

O autor definirá a identidade visual e implementará componentes. Registrar tokens e exemplos somente quando aprovados; compartilhar renderizador do artigo entre blog e preview sem criar biblioteca de UI genérica prematura.
