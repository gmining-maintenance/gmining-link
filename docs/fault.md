# Fault Intelligence

Análise de alarmes e códigos de falha do VisionLink para triagem, investigação e comparação por ativo. Primeira versão funcional.

## Finalidade

- Primeira versão funcional para triagem, exploração e investigação de códigos de falha e alarmes do VisionLink. Apoia o diagnóstico, mas não substitui a validação técnica.
- Dados de demonstração são sintéticos; arquivos operacionais são processados localmente.

## Importar e filtrar

- Importe CSV, XLSX, JSON ou XML nativo do VisionLink. Confira o fuso das datas sem offset.
- A janela inicial é de sete dias; amplie o período e filtre por ativo, modelo, família, sistema e severidade.
- Uma linha é um agrupamento de alarmes, não uma ocorrência individual.

## Investigar

- Abra o dossiê por ativo, glossário e comparativos. Distinga presença, agrupamentos e soma dos contadores por nível.
- Valide família, ECM, código completo e aplicabilidade no SIS; confirme com Cat ET quando necessário.
- Recência e severidade orientam triagem, não determinam causa raiz.

## Encaminhar

- Confirme hipóteses com literatura OEM e evidências de campo; registre tratativas pelo processo SAP autorizado.
- Não publique TAGs, séries, dados importados ou perfis com informações internas.
- Não há integração SAP automática; ausência de código não prova condição saudável.

## Acesso e suporte

Página pública — sem solicitação de acesso ao portal — Engenharia de Performance — suporte sugerido

- O aplicativo é publicado no GitHub Pages, sem login próprio.
- Para dados e fontes internas, solicite as permissões no sistema de origem.
- Em caso de dúvidas, procure Pedro Rodrigues ou Marcos Sobrinho.
