# Coleta do Cap. 5 — QP1 e QP2 (LLM-as-a-judge)

Gera as questões com cada modelo, faz o Claude Opus 5.5 julgar todas e produz as
tabelas do capítulo de Resultados. Tudo roda no seu computador e **pode ser
interrompido a qualquer momento**: rodar de novo continua de onde parou.

## Desenho (definido em `config.py`)

| Item | Valor |
|---|---|
| Materiais | 3 disciplinas: IA (Redes Neurais 2 e 3, Busca heurística A*), CP (openmp-nicolas, Modelagem de Programas Paralelos v2, Message Passing Interface, Tratamento de Mensagens MPI), SD (Broadcast partes 1 a 4) |
| Fragmentos | 90: todos os úteis de IA (21) e de CP (36) + 33 sorteados de SD (semente 2026) |
| Geradores (QP1, com trecho) | gpt-oss-20b (Ollama), Claude Sonnet 5.5, Claude Haiku 5.5 → 270 questões |
| Sem trecho (QP2) | gpt-oss-20b e Claude Sonnet 5.5 → +180 questões |
| Avaliador único | Claude Opus 5.5 pelo Claude Code, rubrica C1–C5 → 450 julgamentos |
| Tema (condição sem trecho) | Claude Haiku 5.5 (não participa da QP2) |
| Amostra humana | 30 questões (10 por gerador), cegas, autor e orientador |

A condição **com trecho** usa exatamente o prompt e as validações da ferramenta
(`backend/app/llm.py`). Os prompts exclusivos do experimento estão em `prompts.py`
(vão para o Apêndice de prompts).

## Antes de começar

1. **Ollama aberto** e o modelo baixado: `ollama pull gpt-oss:20b`.
2. **Claude Code** instalado e logado (o comando `claude` funciona no terminal).
3. O backend do Âncora já foi instalado uma vez (o `iniciar-ancora.bat` cria o `venv`).
   Não precisa estar rodando.

## Como rodar

Dê dois cliques em **`rodar-coleta.bat`**. Ele executa, em ordem:

| Passo | Script | O que faz | Tempo aproximado |
|---|---|---|---|
| 0 | `0_checar_ambiente.py` | Testa cada modelo e mostra quantos fragmentos úteis cada material tem | 1–2 min |
| 1 | `1_sortear_fragmentos.py` | Sorteia os 90 fragmentos (uma única vez) e pede o tema de cada um | ~10 min |
| 2 | `2_gerar_questoes.py` | Gera as 450 questões | gpt-oss: horas (CPU); Claude: ~1 h |
| 3 | `3_julgar.py` | O Opus julga cada questão válida | ~1–2 h |
| 4 | `4_amostra_humana.py` | Cria as planilhas cegas da amostra humana | segundos |
| 5 | `5_analisar.py` | Calcula tudo e escreve as tabelas | segundos |

Os passos 2 e 3 rodam o Claude e o Ollama em paralelo. Se a assinatura do Claude
atingir o limite de uso, o script avisa e para as chamadas ao Claude (o gpt-oss
continua). **É só rodar o `.bat` de novo depois que o limite renovar.**

> O passo 0 mostra quantos fragmentos úteis cada PDF tem e quantos entram de cada
> disciplina. Se não houver fragmentos suficientes, ele interrompe antes de qualquer
> sorteio. Os materiais só podem ser trocados em `config.py` antes do passo 1.

## Avaliação humana (depois do passo 4)

Em `dados/` aparecem `amostra_humana_autor.csv` e `amostra_humana_orientador.csv`.
Cada um abre o **seu** arquivo no Excel e preenche as colunas c1 a c5, sem
conversar com o outro e sem abrir `amostra_humana_chave.csv`:

- **c1 ancoragem:** `sim`, `parcialmente` ou `nao` — o trecho sustenta a alternativa correta?
- **c2 correção:** `sim` ou `nao` — o gabarito está certo e é o único certo?
- **c3 distratores:** `0` a `3` — quantas alternativas erradas são plausíveis?
- **c4 clareza:** `sim` ou `nao` — o enunciado é inequívoco e correto?
- **c5 Bloom:** `lembrar`, `compreender` ou `aplicar`

Salve no mesmo formato (CSV separado por ponto e vírgula) e rode de novo
`5_analisar.py` (ou o `.bat`): a tabela de concordância (kappa) aparece.

## Resultados

- `resultados/tabelas.tex` — tabelas prontas (`\input{...}` no Cap. 5; requer `booktabs` e `graphicx`):
  `tab:qp1-principal`, `tab:qp1-comparacoes`, `tab:qp2`, `tab:qp1-material`, `tab:bloom`,
  `tab:qp1-auto`, `tab:qp1-custo`, `tab:concordancia`.
- `resultados/resumo.md` — os números principais em texto, para escrever os parágrafos.
- `resultados/questoes_avaliadas.csv` — uma linha por questão com o julgamento (repositório).
- `dados/*.jsonl` — dados brutos: fragmentos, cada chamada (com tokens, latência e
  resposta bruta do modelo) e cada julgamento.

## Regras da análise

- **Aceitável:** C1 = sim, C2 = sim, C4 = sim e C3 ≥ 2.
- Chamadas que não produziram questão (JSON inválido, recusa, enunciado descartado
  pelos filtros da ferramenta) contam como **não aceitáveis**.
- Proporções com IC 95% de Wilson; comparações pareadas por fragmento com McNemar
  exato e correção de Holm; tamanho de efeito por bootstrap pareado (10.000).
- Concordância por kappa de Cohen; o viés de família (Opus × questões do Sonnet e
  do Haiku) é verificado separando a concordância humano × juiz por provedor.
