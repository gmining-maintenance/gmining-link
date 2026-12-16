# Histórico de Manutenção SAP

Protótipo funcional em aprimoramento para investigar o histórico de manutenção, notas, ordens e materiais a partir de exportações SAP.

## Finalidade

- Protótipo que já foi utilizado em análises e está em aprimoramento. Explora exportações SAP para cruzar ordens, notas, ativos, locais e reservas.
- A análise de rodante distingue candidatos a troca, reparos e inspeções.

## Carregar dados

- Selecione IW39, IW29, equipamentos, locais funcionais e MB24 conforme disponíveis.
- Navegue em Cadastros, Materiais e Ordens & Rodante; verifique cobertura e vínculos.
- Carregue um pacote Excel enriquecido ou restaure sessão JSON/JSON.GZ quando disponível.

## Investigar ciclos

- Consulte eventos por ativo, lado e ordem. Use ciclo de vida e Dashboard para comparar máquinas.
- Data-base é planejamento; reserva MB24 não comprova consumo. Custos podem incluir outras atividades.
- Vida em dias não equivale a horas de operação; uma OS para dois lados continua uma OS.

## Exportar

- Gere relatório, pacote, sessão ou dashboard HTML conforme a necessidade. Faça backup antes de fechar a sessão.
- Os arquivos incluem dados corporativos; não publique no GitHub ou serviços externos sem autorização.

## Acesso e suporte

Página pública — sem solicitação de acesso ao portal — Engenharia de Performance — suporte sugerido

- O aplicativo é publicado no GitHub Pages, sem login próprio.
- Para dados e fontes internas, solicite as permissões no sistema de origem.
- Em caso de dúvidas, procure Pedro Rodrigues ou Marcos Sobrinho.
