# Interface — reavaliacao-da-restricao

**Quando entra:** Reabre a varredura depois que um gargalo foi resolvido, porque a restrição se desloca: compara hoje com o último diagnóstico, confirma se a restrição anterior saiu, aponta para onde migrou e denuncia regra criada para proteger gargalo que não existe mais. Use para "resolvemos o gargalo, e agora", "revisa o diagnóstico", "faz tempo que não olho o todo", "continuamos investindo e não muda", "o gargalo mudou?", "melhorou aquilo e o resultado não subiu", ou no ciclo definido pela cadência. NÃO use para o primeiro diagnóstico (`varredura-de-gargalos`) nem o número da semana (`operacoes-marketing`).

**Recebe:** resultado da execução, indicadores e restrição anterior

**Entrega:** diagnóstico do deslocamento do gargalo e próximo ciclo

**Fronteira:** Aplica o método transferível. Contexto específico vem das referências; uma peça de canal usa a skill de produção do canal, quando houver. Não reabre decisões nem amplia a autorização.

## Componentes de contexto

Os caminhos abaixo são relativos à pasta desta skill (as skills da suíte ficam lado a lado na pasta de skills); se a skill citada não estiver instalada, siga sem ela. Abra somente o componente necessário ao pedido. A instrução atual do usuário e as permissões do ambiente prevalecem sobre estes contratos.

- **Contrato comum** — `../roteador-de-skills/references/interfaces/contrato.md`. Para preservar objetivo, autorização, fontes e passagem de trabalho.
- **Interlocutor** — `../roteador-de-skills/references/interfaces/interlocutor.md`. Ao conversar com o usuário ou distinguir interlocutor de autor da peça.
- **Negócio** — `../roteador-de-skills/references/interfaces/negocio.md`. Quando produto, público, promessa, números ou decisão da empresa importarem.
- **Crenças e princípios documentados** — `../roteador-de-skills/references/interfaces/crencas.md`. Quando uma afirmação representar opinião, convicção, posicionamento ou limite.
- **Evidência de mercado e decisão** — `../roteador-de-skills/references/interfaces/mercado.md`. Quando conteúdo, planejamento, análise ou sistema depender de mercado, comportamento, oferta ou delegação de tarefas; dispensar pesquisa em tarefa simples.

## Relações

- **Se for necessário obter mapa de hipóteses com evidência e incerteza, antes do plano → varredura-de-gargalos** (`propria:varredura-de-gargalos`). Entregue: diagnóstico do deslocamento do gargalo e próximo ciclo; decisões, fontes, restrições e pendências preservadas. Localização: `../varredura-de-gargalos/SKILL.md`.
- **Se for necessário obter restrição priorizada ou rejeição de hipótese sem sustentação → triagem-de-restricao** (`propria:triagem-de-restricao`). Entregue: diagnóstico do deslocamento do gargalo e próximo ciclo; decisões, fontes, restrições e pendências preservadas. Localização: `../triagem-de-restricao/SKILL.md`.

## Passagem e verificação

Passe objetivo, fatos com fonte, decisões já tomadas, artefatos, restrições e pendências. Reutilize o briefing; pergunte somente o que ainda muda materialmente a execução. Encaminhamento não é autorização para delegar a outro agente, publicar, enviar, gastar ou alterar outro sistema.

Separar diagnóstico, hipótese e recomendação; explicitar premissas, trade-offs, métricas e próximo experimento.

A skill seguinte preserva a distinção entre fato, hipótese, exemplo e proposta. Memória pessoal, voz assinada e fatos do negócio permanecem nas respectivas fontes.
