# Instruções de Trabalho

Elaboração de instruções complementares às ordens SAP, com interpretação heurística de notificações dos inspetores, peças e mão de obra.

## Finalidade

- Ferramenta funcional que auxilia os planejadores na elaboração de instruções de execução complementares às notas e ordens de manutenção SAP.
- Decompõe heuristicamente os textos das notificações criadas pelos inspetores, organizando achados, escopo do trabalho, peças e mão de obra em uma instrução estruturada.
- Organiza evidências e versões de instrução para planejamento e execução.

## Preparar serviço

- Informe TAG, modelo, nota, ordem, prioridade, duração, equipe e horas.
- Duração da intervenção e HH são diferentes. Separe condição encontrada, comando do serviço e cuidados.
- Registre PN, quantidades, orientação à execução e campos internos PCM.

## Interpretar notificações SAP

- Use Interpretar texto de nota/OS → Analisar texto → Revisar prévia → Aplicar.
- O interpretador utiliza heurísticas locais para decompor textos de notificações de manutenção dos inspetores em instruções de trabalho estruturadas, com escopo, peças, quantidades e mão de obra identificável.
- Revise a classificação, PN, quantidades, materiais condicionais e HH. Valide as informações no SAP e na literatura OEM antes de liberar o serviço; lacunas e ambiguidades exigem análise do planejador.

## Distribuir

- A versão mecânico exclui MRP, MIN, MAX e comentários PCM. A versão planejador preserva os campos.
- Exporte PDF ou formatos do planejador. O JSON completo inclui fotos e informações internas.
- Não substitui análise de risco, bloqueio, procedimentos OEM ou autorização.

## Acesso e suporte

Página pública — sem solicitação de acesso ao portal — Engenharia de Performance — suporte sugerido

- O aplicativo é publicado no GitHub Pages, sem login próprio.
- Para dados e fontes internas, solicite as permissões no sistema de origem.
- Em caso de dúvidas, procure Pedro Rodrigues ou Marcos Sobrinho.
