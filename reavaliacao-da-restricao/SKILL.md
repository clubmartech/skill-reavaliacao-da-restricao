---
name: reavaliacao-da-restricao
description: >-
  Reabre a varredura depois que um gargalo foi resolvido, porque a restrição se desloca: compara
  hoje com o último diagnóstico, confirma se a restrição anterior saiu, aponta para onde migrou e
  denuncia regra criada para proteger gargalo que não existe mais. Use para "resolvemos o gargalo,
  e agora", "revisa o diagnóstico", "faz tempo que não olho o todo", "continuamos investindo e não
  muda", "o gargalo mudou?", "melhorou aquilo e o resultado não subiu", ou no ciclo definido pela
  cadência. NÃO use para o primeiro diagnóstico (`varredura-de-gargalos`) nem o número da semana
  (`operacoes-marketing`).
license: MIT
metadata:
  author: "Dionatha Rodrigues - Club Martech"
---

<!-- INTERFACE:BEGIN -->
## Interface de entrada e passagem

Consulte [o contrato desta skill](references/interface.md) quando precisar escolher contexto, formato ou encaminhar o resultado. Ele define entrada, saída, limites e relações; o método específico continua abaixo.
<!-- INTERFACE:END -->

# Reavaliação da restrição — o gargalo se mexeu e ninguém avisou

Toda restrição resolvida cria uma nova. É a única parte do ciclo de gestão de restrição que é garantida: quando o elo mais fraco deixa de ser o mais fraco, outro passa a ser — e o sistema volta a andar na velocidade dele.

O que quase nunca acontece é a empresa perceber. Ela continua investindo energia, orçamento e atenção no lugar que **era** o gargalo, agora com retorno decrescente, enquanto a restrição verdadeira opera sem ninguém olhando. É o passo 5 do ciclo, e o aviso que vem junto com ele:

> **Não deixe a inércia virar a restrição.** A regra criada para proteger o gargalo antigo é o gargalo seguinte.

## Quando reabrir

| Gatilho | Por quê |
| --- | --- |
| A restrição anterior foi resolvida | por definição, ela se deslocou |
| O ciclo estratégico chegou (trimestral) | é o único ritmo que pega deslocamento silencioso |
| Investir mais na mesma coisa parou de render | retorno decrescente é o sinal clássico de gargalo deslocado |
| A operação mudou de tamanho | dobrar faturamento ou time move a restrição sozinho |
| Mudou algo fora do controle | plataforma, regra ou lei, regime tributário, concorrente novo |

O terceiro gatilho é o mais útil no dia a dia: **quando mais do mesmo para de funcionar, a restrição mudou.**

## O protocolo

**1. Recupere o diagnóstico anterior.** Qual era a restrição, com que evidência, em que data, e o que foi feito. Sem o registro anterior isto não é reavaliação — é uma varredura nova, e vale dizer isso.

**2. Confirme que ela saiu de fato.** Quatro respostas possíveis, e elas levam a caminhos diferentes:

| Situação | O que significa | Para onde vai |
| --- | --- | --- |
| O número da restrição melhorou **e** o resultado global subiu | a restrição saiu | siga para o passo 3 |
| O número melhorou e o resultado global **não** subiu | não era a restrição — era restrição local | volte à [`triagem-de-restricao`](../triagem-de-restricao/SKILL.md) com o aprendizado |
| O número não melhorou | a ação não funcionou | é execução, não diagnóstico — [`operacoes-marketing` › cadência](../operacoes-marketing/references/cadencia-e-reincidencia.md) |
| Ainda não dá para medir: a ação é recente demais ou o resultado global não tem métrica | cedo demais para o teste retroativo | não varra de novo; marque a data do teste e defina o número global com [`exigencia-de-evidencia`](../exigencia-de-evidencia/SKILL.md) |

A segunda linha é a mais valiosa da skill inteira: é o teste retroativo que diz se o diagnóstico anterior estava certo. Empresa que nunca faz esse teste acumula crenças sobre o próprio negócio que nunca foram verificadas.

A quarta linha não é falha da reavaliação: é o resultado comum quando a correção acabou de entrar ou quando o negócio não declarou o número que a restrição deveria mover. Marque a leitura para depois de uma janela inteira de dado e, até lá, só aponte o vizinho que já se vê quebrado sem medição nova.

**3. Varra de novo, mas com atenção ao vizinho.** Rode [`varredura-de-gargalos`](../varredura-de-gargalos/SKILL.md). A nova restrição costuma estar **no elo imediatamente seguinte** ao que foi destravado: mais leads → capacidade comercial; mais vendas → entrega; mais entrega → caixa; mais caixa → gente.

**4. Cace a inércia.** Regra, processo, meta, rotina, contrato e cargo criados para proteger o gargalo antigo. Esta é a parte que ninguém faz.

| O que procurar | Exemplo |
| --- | --- |
| Meta que virou incentivo errado | meta de volume de leads depois que o gargalo virou qualificação |
| Rotina que só existia por causa do gargalo antigo | reunião diária de fila que não tem mais fila |
| Limite artificial | teto de investimento posto quando a entrega estava saturada |
| Cargo ou fornecedor contratado para o problema antigo | — |
| Automação sem dono, rodando por inércia | — |

**5. Registre a troca.** Restrição anterior, o que a resolveu, o que se aprendeu sobre o diagnóstico, nova restrição, data. É o histórico que torna a próxima reavaliação barata — e ele pertence ao registro de decisões do negócio, via a skill do loop de contexto do negócio. O diagnóstico anterior e o registro da troca moram onde o projeto guarda decisões; se não existir lugar, proponha um e deixe a data da próxima leitura escrita.

## Formato da saída

```markdown
## De onde viemos
Restrição anterior: <qual> · identificada em <data> · evidência: <qual>
O que foi feito: <ação>

## A restrição anterior saiu?
| Métrica da restrição | Antes | Agora | Resultado global antes | Agora |
**Veredito:** saiu / era local / a ação não funcionou / cedo demais
**O que isso ensina sobre o diagnóstico anterior:** <uma frase>

## Para onde a restrição se deslocou
<A nova candidata, com evidência e o elo de onde veio.>

## Inércia encontrada
| O que | Criado para | Ainda faz sentido? | O que fazer |

## O que mudar agora
<O que passa a ser acompanhado e o que sai do painel.>

## Quando reabrir de novo
<Data ou gatilho — não "quando der".>
```

## Exemplo resolvido (neutro)

Uma clínica odontológica identificou, em janeiro, que a restrição era a **captação**: agenda com 40% de horários vazios. Ação: campanha local e página de agendamento online.

- **Teste retroativo (abril):** os pedidos de agendamento subiram 70% e a ocupação da agenda passou de 60% para 92%, mas a receita mensal subiu só 8%. Veredito: a captação deixou de limitar; o **vizinho** assumiu, a capacidade de atendimento (duas cadeiras) e o retorno de pacientes.
- **Inércia encontrada:** meta de "novos agendamentos por semana", criada para o gargalo antigo, que agora incentiva encaixar paciente em horário nobre e deixa o retorno sem vaga; verba mensal de anúncio que ninguém reviu.
- **Troca registrada:** restrição anterior (captação), o que a resolveu, nova candidata (capacidade de cadeira), data de nova leitura (julho) e o número que decide (receita por cadeira-hora).

O mesmo desenho vale para uma loja virtual (mais pedidos, o gargalo vai para estoque e envio) ou para um SaaS (mais cadastros, o gargalo vai para o onboarding).

## Calibragem

**Não repita a varredura inteira por hábito.** Reavaliação começa pelo teste retroativo. Se a restrição anterior não saiu, varrer de novo é fuga.

**Melhora no número da restrição sem melhora no resultado é o achado, não o ruído.** É a evidência mais barata que a empresa tem de que estava olhando para o lugar errado — registre.

**Não conserve a análise antiga por afeto.** Quem passou um trimestre defendendo que o gargalo era o comercial tem custo afundado investido nessa tese. O antídoto: decida como se estivesse chegando hoje.

**Reavaliação sem data marcada não acontece.** Encerre sempre com o próximo gatilho escrito.

## Conecta com

| Quando o trabalho for… | Vá para |
| --- | --- |
| Varrer de novo os cinco grupos | [`varredura-de-gargalos`](../varredura-de-gargalos/SKILL.md) |
| Reclassificar as candidatas | [`triagem-de-restricao`](../triagem-de-restricao/SKILL.md) |
| Buscar o número que confirma o deslocamento | [`exigencia-de-evidencia`](../exigencia-de-evidencia/SKILL.md), a skill de dados e métricas |
| Ajustar a rotina ao novo gargalo | [`operacoes-marketing` › cadência](../operacoes-marketing/references/cadencia-e-reincidencia.md) |
| Registrar a troca como fato do negócio | a skill do loop de contexto do negócio |
| Nomear o viés que segura a tese antiga | a skill de análise crítica e modelos mentais |

## Guard-rails

Reavaliar e recomendar: livre. **Não reescreva o diagnóstico anterior** — o histórico é o valor; correção entra como entrada nova, com data. Encerrar contrato, desligar pessoa ou cortar fornecedor é decisão do usuário, nunca recomendação executada.
