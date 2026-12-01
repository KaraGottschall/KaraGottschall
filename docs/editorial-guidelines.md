# Diretrizes editoriais / Editorial guidelines

## Finalidade

Este repositório mantém exclusivamente uma apresentação profissional institucional. O perfil não é um portfólio nem um inventário de atividades pessoais.

## Conteúdo e confidencialidade

- Preservar informações profissionais verificáveis; não inventar cargos, senioridade, números, resultados, credenciais ou competências.
- Distinguir atuação profissional, formação acadêmica e aprendizagem em andamento.
- Não divulgar projetos pessoais, código privado, nomes de sistemas internos, informações confidenciais de clientes, dados pessoais adicionais, segredos ou caminhos locais.
- Incluir credenciais somente quando verificadas; distinguir certificação oficial, conclusão de curso e formação em andamento.
- Usar linguagem direta, sem slogans, níveis arbitrários de proficiência ou métricas de atividade.

## Composição e identidade

- Manter a ordem: identificação e posicionamento, perfil, matriz de competências, princípios de engenharia, experiência, formação, desenvolvimento profissional e atividade pública. Manter os contatos apenas no cabeçalho.
- Utilizar Markdown semântico e recursos HTML compatíveis com o GitHub. Não depender de scripts, CSS externo ou serviços de geração de imagens.
- Utilizar Markdown nativo, sem monogramas, logotipos, banners ou imagens decorativas. Gráficos informativos estáticos em SVG são permitidos; utilizar variantes clara e escura, sem controles interativos nem imagens decorativas.
- Manter a matriz de competências com duas colunas e textos concisos. Evitar tabelas largas, badges e animações. Remeter a atividade ao calendário nativo do GitHub, sem incorporar dados de projetos.
- Expressar princípios de engenharia como prioridades de trabalho, sem alegar maturidade ou resultados não comprovados.

## Sincronização dos idiomas

`README.md` é a versão principal em português; `README.en.md` é a versão internacional. Atualizar ambas no mesmo commit. Preservar fatos, datas, ordem, escopo das responsabilidades e links; adaptar a redação às convenções de cada idioma.

## Validação antes de publicar

- Conferir diferenças no Git, consistência semântica dos idiomas, links relativos e ausência de dependências externas de renderização.
- Verificar a renderização efetiva nos temas claro e escuro, em desktop e nas larguras aproximadas de 375, 768 e 1280 px.
- Conferir contraste, espaçamento, quebra de texto e comportamento da matriz em telas estreitas.
- Auditar a confidencialidade de todos os arquivos alterados; omitir informações de divulgação incerta.
- Registrar explicitamente qualquer validação que não tenha sido possível realizar. Publicar somente mudanças pertinentes ao perfil, sem reescrever o histórico.

## Diagramas e indicadores

- Manter os diagramas de competências, trajetória profissional e formação SAP equivalentes nos dois idiomas. O mapa de competências é conceitual, não representa arquitetura de projeto e não expressa níveis de domínio.
- Utilizar períodos declarados de vínculo, com granularidade mensal. Para vínculos em andamento, usar o mês de referência; nunca projetar uma data de término.
- Atualizar manualmente a data de referência, o período do gráfico e a duração acumulada nos dois idiomas quando os dados profissionais mudarem. Não confundir duração acumulada com experiência exclusiva em backend.
- Diferenciar marcos previstos de marcos realizados e trilhas de estudo de credenciais concluídas.
- Não consultar nem publicar estatísticas de repositórios privados. Não criar rotinas de coleta de atividade ou depender de serviços externos de gráficos.
- Manter os SVGs em `assets/charts/`, com textos alternativos, dimensões explícitas e geometria compacta. Usar `picture` com variantes por tema; preservar alternativas textuais no Markdown. Verificar a renderização real no GitHub antes de declarar a auditoria visual concluída.
