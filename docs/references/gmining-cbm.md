# CBM — Portal de implantação

Portal estático para auditoria e gestão do projeto de monitoramento de condições. Abra `index.html` no navegador ou configure GitHub Pages (Settings → Pages → Deploy from a branch → main / root).

## Escopo inicial
12 vertentes, 120 dimensões de maturidade, 112 requisitos de inventário, 10 entregas transversais e 16 perguntas de entrevista para AUD-01. Documentação original: 12/12 aprovada. Não há avaliações operacionais iniciais presumidas.

## Fluxo
1. Selecione a vertente e registre evidências por dimensão e requisito.
2. Classifique a situação: N/V, níveis 0–4 ou N/A justificado. Inventário possui classificação própria.
3. Crie ações vinculadas a lacunas; indique responsável, prazo, prioridade, impedimentos e evidência de conclusão.
4. Avalie dependências transversais, acompanhe Kanban e cronograma.
5. Registre uma fotografia de progresso após cada reunião e exporte JSON.

Cobertura = dimensões verificadas / 120 (inclui N/A justificado). Prontidão = soma das notas / (4 × quantidade de dimensões com nota), excluindo N/V e N/A. Não é percentual físico de implantação. Requisitos de inventário são acompanhados separadamente.

## Persistência e segurança
Este repositório é público. Não publique arquivos de auditoria preenchidos, credenciais, evidências internas ou dados de ativos. O portal usa localStorage, exportação/importação JSON e CSV de ações. Não há autenticação, sincronização multiusuário nem trilha de auditoria inviolável. Mantenha backups em ambiente corporativo autorizado. A importação substitui o estado local mediante confirmação.

## Tecnologia
- [Tabler](https://tabler.io/docs/) — CSS de interface, versão 1.0.0.
- [Apache ECharts](https://echarts.apache.org/handbook/en/) — gráfico de maturidade, versão 5.6.0.
- HTML/CSS/JS nativos — matriz, formulários, Kanban e cronograma.
- [Tabulator](https://tabulator.info/docs/) — candidato para expansão de tabelas; não utilizado nesta versão.

Dependências CDN versionadas; o núcleo possui estilo e visualização alternativa sem CDN. Para produção corporativa, hospedar dependências internamente e integrar armazenamento/autenticação autorizados. Nenhum token GitHub deve ser inserido no HTML.
