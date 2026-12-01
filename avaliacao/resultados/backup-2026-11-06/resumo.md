# Resultados da coleta (gerado por 5_analisar.py)

**ATENÇÃO: coleta incompleta** ({'nao gerada': 408}). Os números abaixo são parciais.

## QP1 — questões aceitáveis por modelo (condição com trecho)

- gpt-oss-20b: 50,0% aceitáveis [21,5; 78,5] (n=8) — critério de 80%: não atingido
- Claude Sonnet 5.5: 100,0% aceitáveis [70,1; 100,0] (n=9) — critério de 80%: ATINGIDO
- Claude Haiku 5.5: 100,0% aceitáveis [70,1; 100,0] (n=9) — critério de 80%: ATINGIDO

## QP1 — comparações entre modelos (aceitável; McNemar exato + Holm)

- gpt-oss-20b − Claude Sonnet 5.5: -50,0 p.p. [-87,5; -12,5], b/c=0/4, p(Holm)=0,375 (n=8 pares)
- gpt-oss-20b − Claude Haiku 5.5: -50,0 p.p. [-87,5; -12,5], b/c=0/4, p(Holm)=0,375 (n=8 pares)
- Claude Sonnet 5.5 − Claude Haiku 5.5: 0,0 p.p. [0,0; 0,0], b/c=0/0, p(Holm)=1,000 (n=9 pares)

## QP2 — com trecho vs. sem trecho (mesmo modelo)

- gpt-oss-20b / Aceitável: com 50,0% × sem 0,0% → diferença 50,0 p.p. [16,7; 83,3], p(Holm)=0,250 → não significativa (α=0,05)
- Claude Sonnet 5.5 / Aceitável: com 100,0% × sem 22,2% → diferença 77,8 p.p. [44,4; 100,0], p(Holm)=0,031 → SIGNIFICATIVA (α=0,05)
- gpt-oss-20b / C1 Ancoragem: com 62,5% × sem 0,0% → diferença 66,7 p.p. [33,3; 100,0], p(Holm)=0,125 → não significativa (α=0,05)
- Claude Sonnet 5.5 / C1 Ancoragem: com 100,0% × sem 22,2% → diferença 77,8 p.p. [44,4; 100,0], p(Holm)=0,031 → SIGNIFICATIVA (α=0,05)

## Métricas automáticas

- gpt-oss-20b (com): falhas 0; posição A/B/C/D [3, 2, 2, 1]; correta mais longa 50,0% (esperado ≈25%); ancoragem lexical média 0,41; duplicatas 0; latência 99,9 [96,8--133,5] s
- gpt-oss-20b (sem): falhas {'pulou': 3}; posição A/B/C/D [2, 0, 1, 1]; correta mais longa 50,0% (esperado ≈25%); ancoragem lexical média 0,18; duplicatas n/d; latência 77,5 [63,3--120,2] s
- Claude Sonnet 5.5 (com): falhas 0; posição A/B/C/D [3, 2, 1, 3]; correta mais longa 77,8% (esperado ≈25%); ancoragem lexical média 0,63; duplicatas 0; latência 13,7 [11,8--15,5] s
- Claude Sonnet 5.5 (sem): falhas 0; posição A/B/C/D [2, 2, 2, 3]; correta mais longa 55,6% (esperado ≈25%); ancoragem lexical média 0,17; duplicatas n/d; latência 13,1 [11,6--16,9] s
- Claude Haiku 5.5 (com): falhas 0; posição A/B/C/D [5, 2, 2, 0]; correta mais longa 0,0% (esperado ≈25%); ancoragem lexical média 0,45; duplicatas 0; latência 17,1 [16,7--17,9] s

## Concordância

Ainda sem avaliação humana (rode o passo 4 e preencha as planilhas).

