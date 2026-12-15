# GMining Link — Portal de aplicativos

**Versão 1.2.0 · Piloto · Manutenção de Mina — Tocantinzinho**

Catálogo central de acesso, orientação de utilização e encaminhamento de solicitações de acesso aos aplicativos da manutenção e aos sistemas corporativos relacionados.

[Abrir GMining Link](https://gmining-maintenance.github.io/gmining-link/)

## 1. Interface e funcionamento

- Grade responsiva com todos os 22 aplicativos, sem busca, filtros ou dashboard de implementação.
- Clique na área principal de um cartão para abrir o sistema em nova aba.
- **Instruções:** apresentação de quatro slides com finalidade, funções, fluxo de uso e cuidados. Os guias internos são baseados nos READMEs; CBM considera também sua interface de apresentação. PM Forecast possui orientações provisórias, pois está em revisão. Sistemas externos possuem orientações introdutórias, não manuais homologados.
- **Pedir acesso:** janela com área responsável, orientações e requisitos de solicitação. Não envia mensagem, abre chamado, cria usuário ou concede permissão.
- Navegação por botões, indicadores de slide e setas do teclado; Escape fecha a janela.
- Logotipo corporativo preservado. HTML/CSS/JS nativos, sem backend ou bibliotecas externas.

## 2. Catálogo e encaminhamento de acesso

| Aplicativo | Responsável pelo acesso |
|---|---|
| SOS Operacional, SOS Analytics, Controle de Componentes, PM Forecast — Horímetros, PM Forecast — Mapa de 52 Semanas e SLI Intelligence | Engenharia de Performance da Manutenção de Mina — Pedro Rodrigues e Marcos Sobrinho |
| Fault Intelligence, CBM, Histórico de Manutenção SAP, GMining Reports e Instruções de Trabalho | Páginas públicas sem login próprio; acesso aos dados de origem sujeito às permissões corporativas. Suporte sugerido: Engenharia de Performance |
| VisionLink, SIS 2.0, My Sandvik e Klinge TTC Web | Engenharia de Performance da Manutenção de Mina — Pedro Rodrigues e Marcos Sobrinho |
| Dynamox | Encaminhamento inicial sugerido à Engenharia de Performance; responsável formal a confirmar |
| MS4M | Coordenação de Controle de Mina |
| GTFrota | Almoxarifado |
| Senior X e Gestão de Ponto | RH |
| SAP — Produção e SAP — Ambiente de Testes | SAP Support, mediante aprovação do gestor da área |

## 3. Manutenção do catálogo

O arquivo `index.html` contém os cartões estáticos, estilos e as constantes JavaScript `GUIDES` e `OWNERS`.

Para incluir ou modificar um aplicativo:

1. Atualize o cartão identificado por `data-app`, seu link principal e seus dois botões com o mesmo `data-id`.
2. Atualize a entrada correspondente em `GUIDES`, incluindo nome, URL, categoria, chave do responsável, slides e referência documental quando disponível.
3. Confira a política em `OWNERS`; não presuma responsáveis ainda não confirmados.
4. Verifique abertura do link, ambos os modais, navegação entre slides, fechamento, teclado e layout móvel.
5. Faça commit na branch main e verifique a publicação.

## 4. Publicação

O portal é estático, sem build. O workflow `.github/workflows/pages.yml` publica `index.html` via GitHub Actions. Em Settings → Pages, manter Source = GitHub Actions. A publicação não altera os sistemas de destino.

## 5. Segurança e limitações

O repositório e o portal são públicos. Não constituem autenticação nem autorização para acessar dados. Cada sistema mantém suas próprias permissões. O catálogo inclui um endereço MS4M de rede interna fornecido para publicação; a equipe deve avaliar a adequação de divulgar endereços internos em hospedagem pública e migrar para um portal protegido se necessário. Não tente contornar restrições de rede.

My Sandvik utiliza a URL permanente do portal, sem parâmetros OAuth temporários. Não incluir senhas, tokens, IDs de planilhas privadas, dados de empregados ou exportações reais. Não publicar instruções operacionais sensíveis sem autorização.

Os guias são material de orientação, não substituem procedimentos aprovados, literatura OEM, análise de risco, treinamento, validação técnica ou registro oficial SAP. Os endereços cadastrados não certificam disponibilidade, permissão ou homologação dos serviços.

## 6. Histórico

- 1.0.0 — Catálogo piloto de 11 ferramentas, com busca e filtros.
- 1.1.0 — Grade única compacta, sem busca, filtros ou contadores.
- 1.2.0 — 22 aplicativos, 44 botões de orientação e 88 slides, com encaminhamento por área. Sintaxe e renderização simulada dos modais verificadas; homologação visual e acesso real aos sistemas pendentes.
