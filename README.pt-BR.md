# Planejador do Dinheiro em Família · ARA 3995

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="Planejador do Dinheiro em Família logo">

**Planejador financeiro de educação financeira em família com metas, prazos e prioridades ajustáveis.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Planejador financeiro de educação financeira em família com metas, prazos e prioridades ajustáveis. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Meta com prazo vira número mensal: o que falta dividido pelos meses restantes.
- As prioridades são suas para ordenar: este planejador só faz a conta que você pede.
- Se o valor mensal não cabe, mude o prazo ou a meta, não a conta.
- Reveja todo mês: o percentual de progresso mostra se o ritmo ainda combina com o plano.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:39950> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Valor da meta** = `6000.0`
- **Já guardado** = `600.0`
- **Aporte mensal** = `300.0`
- **Meses até o prazo** = `18.0`

Saídas:

- **Falta guardar**: `5400.0`
- **Valor mensal necessário**: `300.0`
- **Projeção no prazo (ritmo atual)**: `6000.0`
- **Progresso até aqui (%)**: `10.0`

```console
$ ./bin/ara3995 demo
Family Money Planner
{"agent": "ara3995", "name": "Family Money Planner", "inputs": [6000.0, 600.0, 300.0, 18.0], "result": [5400.0, 300.0, 6000.0, 10.0]}
$ ./bin/ara3995 calculate 6000.0 600.0 300.0 18.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3995","port":39950}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números financeiros nunca saem desta máquina; exportação e importação são arquivos JSON locais que você controla.

## Limites honestos

Ferramenta educativa de organização apenas: sem recomendação financeira personalizada, sem conectar conta bancária, sem promessa de retorno e sem recomendação de produto, investimento, empréstimo, imposto ou seguro para o seu caso. Cada número é digitado por você, as taxas são premissas que você escolhe e cenários são aritmética, não previsão. Decisões reais pedem sua própria pesquisa e, quando importa, profissional qualificado e fontes oficiais (extratos, contratos, receita, seguradora).

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso financeiro conferido à mão, variante, validação, limites educativos nos três idiomas, exportação/importação locais, página trilíngue, exemplo de acessibilidade - skip link, foco visível, aria-live, movimento reduzido, textos alternativos - READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (39xx · Personal Finance & Everyday Economy).
