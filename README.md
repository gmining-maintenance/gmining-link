# GMining Link — Portal de ferramentas

**Versão 1.0.0 · Piloto · Manutenção de Mina — Tocantinzinho**

Catálogo central de acesso às ferramentas de Engenharia de Manutenção, PCM e Segurança. O portal não armazena dados de produção nem executa operações nos aplicativos vinculados.

**Endereço previsto do GitHub Pages:** https://gmining-maintenance.github.io/gmining-link/

## Catálogo inicial

| Área | Ferramenta | Situação do endereço |
|---|---|---|
| Monitoramento de condição | SOS Operacional | URL Apps Script fornecida |
| Monitoramento de condição | SOS Analytics | URL Apps Script fornecida |
| Monitoramento de condição | Fault Intelligence — edição GMining | GitHub Pages, subdiretório gmining/ |
| Monitoramento de condição | CBM | GitHub Pages |
| Planejamento e componentes | Controle de Componentes | URL Apps Script fornecida |
| Planejamento e componentes | PM Forecast — Horímetros | URL Apps Script fornecida |
| Planejamento e componentes | PM Forecast — Mapa de 52 Semanas | URL Apps Script fornecida |
| Engenharia e documentação | Histórico de Manutenção SAP | GitHub Pages |
| Engenharia e documentação | GMining Reports | GitHub Pages |
| Engenharia e documentação | Instruções de Trabalho | GitHub Pages |
| Segurança e liderança | SLI Intelligence | URL Apps Script fornecida |

Links cadastrados não representam validação em tempo real de disponibilidade, permissões ou homologação.

## Funcionamento

- Interface estática, responsiva, sem dependência de backend ou bibliotecas externas.
- Busca textual por nome, descrição, palavras-chave, categoria e plataforma, sem distinção de acentos.
- Filtros por área e por ferramentas sem link.
- Contagem automática das ferramentas e dos endereços cadastrados.
- Links HTTPS abertos em nova aba; cartões sem endereço permanecem desabilitados.
- Identidade visual baseada no padrão GMining, com logo já utilizado no repositório corporativo GMining Reports.

## Como atualizar

O catálogo está na constante `APPS` de `index.html`. Cada item possui ID único, grupo, nome, ícone, plataforma, descrição, palavras-chave, URL e, quando necessário, motivo da pendência. Para ativar um cartão, substituir `url:null` pela URL HTTPS autorizada e remover `pendingReason`. Não é necessário modificar o layout. Os contadores são recalculados automaticamente.

A entrada `components` aponta para o Controle de Componentes implantado no Apps Script. As entradas `pm-hourmeters` e `pm-52weeks` apontam para os painéis implantados do PM Forecast. A entrada `work-instructions` aponta para a edição corporativa publicada pelo GitHub Pages.

## Publicação e testes

O arquivo `index.html` é a página inicial; não requer build. A publicação utiliza GitHub Actions, pelo workflow `.github/workflows/pages.yml`. Em Settings → Pages, manter Source = GitHub Actions. Alterações em `index.html` ou no workflow na branch `main` disparam a publicação; também é possível executar manualmente em Actions → Deploy GMining Link to GitHub Pages → Run workflow. Apenas `index.html` é incluído no artefato público.

Antes de divulgar, validar a abertura do portal e de cada link, a navegação no celular, a busca, os filtros e os acessos às aplicações com usuários autorizados.

## Segurança

Este repositório é público. O portal divulga somente os endereços aprovados para o catálogo; não constitui controle de acesso. Cada aplicação mantém a própria autenticação e as permissões de seus dados. Não incluir senhas, chaves, tokens, IDs de planilhas privadas, exportações SAP ou informações operacionais neste repositório. A publicação do portal não altera as implantações Apps Script.

## Histórico

- 1.0.0 — Catálogo piloto com 11 ferramentas, onze endereços cadastrados, sem pendências de URL.
