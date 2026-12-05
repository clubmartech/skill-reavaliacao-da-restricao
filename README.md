# reavaliacao-da-restricao

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Raciocínio e decisão**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Reabre a varredura depois que um gargalo foi resolvido, porque a restrição se desloca: compara hoje com o último diagnóstico, confirma se a restrição anterior saiu, aponta para onde migrou e denuncia regra criada para proteger gargalo que não existe mais.

**Quando usar.** Use para "resolvemos o gargalo, e agora", "revisa o diagnóstico", "faz tempo que não olho o todo", "continuamos investindo e não muda", "o gargalo mudou?", "melhorou aquilo e o resultado não subiu", ou no ciclo definido pela cadência.

**Quando não usar.** NÃO use para o primeiro diagnóstico (`varredura-de-gargalos`) nem o número da semana (`operacoes-marketing`).

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Informe qual gargalo foi resolvido e o diagnóstico anterior.
2. Traga os números de hoje para os mesmos indicadores.
3. A skill compara, confirma se a restrição saiu e aponta para onde migrou.
4. Registre a data da próxima reavaliação.

## Exemplo

**Pedido ao agente:**

> Resolvemos o prazo de entrega da nossa confecção em Porto, mas as vendas não subiram. O gargalo mudou?

**O que você recebe:**

O número da restrição melhorou e o global não: a restrição não era essa ou migrou. Hipótese: demanda (tráfego qualificado caiu). Regra antiga de 'não aceitar pedidos acima de 50 peças' já protege um gargalo que não existe mais; sugerida revisão e dado a levantar.

## O que vem no repositório

```
SKILL.md
references/
  interface.md
```

## Configuração

## Contexto do projeto

Esta skill é método puro: não depende de dado do seu negócio e não pede arquivo de contexto.

### Variáveis de ambiente

Esta skill **não lê variável de ambiente**.

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-reavaliacao-da-restricao
cd skill-reavaliacao-da-restricao
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `reavaliacao-da-restricao` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`exigencia-de-evidencia`](https://github.com/clubmartech/skill-exigencia-de-evidencia)
- [`operacoes-marketing`](https://github.com/clubmartech/skill-operacoes-marketing)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)
- [`triagem-de-restricao`](https://github.com/clubmartech/skill-triagem-de-restricao)
- [`varredura-de-gargalos`](https://github.com/clubmartech/skill-varredura-de-gargalos)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
