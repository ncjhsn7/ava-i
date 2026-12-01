# Resultados da coleta (gerado por 5_analisar.py)

## QP1 — questões aceitáveis por modelo (condição com trecho)

- gpt-oss-20b: 58,9% aceitáveis [48,6; 68,5] (n=90) — critério de 80%: não atingido
- Claude Sonnet 5.5: 78,9% aceitáveis [69,4; 86,0] (n=90) — critério de 80%: não atingido
- Claude Haiku 5.5: 80,0% aceitáveis [70,6; 87,0] (n=90) — critério de 80%: ATINGIDO

## QP1 — comparações entre modelos (aceitável; McNemar exato + Holm)

- gpt-oss-20b − Claude Sonnet 5.5: -20,0 p.p. [-31,1; -10,0], b/c=5/23, p(Holm)=0,002 (n=90 pares)
- gpt-oss-20b − Claude Haiku 5.5: -21,1 p.p. [-31,1; -11,1], b/c=4/23, p(Holm)=$<$0,001 (n=90 pares)
- Claude Sonnet 5.5 − Claude Haiku 5.5: -1,1 p.p. [-8,9; 7,8], b/c=7/8, p(Holm)=1,000 (n=90 pares)

## QP2 — com trecho vs. sem trecho (mesmo modelo)

- gpt-oss-20b / Aceitável: com 58,9% × sem 5,6% → diferença 53,3 p.p. [42,2; 64,4], p(Holm)=$<$0,001 → SIGNIFICATIVA (α=0,05)
- Claude Sonnet 5.5 / Aceitável: com 78,9% × sem 16,7% → diferença 62,2 p.p. [52,2; 72,2], p(Holm)=$<$0,001 → SIGNIFICATIVA (α=0,05)
- gpt-oss-20b / C1 Ancoragem: com 70,0% × sem 8,9% → diferença 61,1 p.p. [50,0; 72,2], p(Holm)=$<$0,001 → SIGNIFICATIVA (α=0,05)
- Claude Sonnet 5.5 / C1 Ancoragem: com 84,4% × sem 17,8% → diferença 66,7 p.p. [56,7; 76,7], p(Holm)=$<$0,001 → SIGNIFICATIVA (α=0,05)

## Métricas automáticas

- gpt-oss-20b (com): falhas {'json_invalido': 4, 'pulou': 5, 'descartada': 1}; posição A/B/C/D [24, 18, 16, 22]; correta mais longa 40,0% (esperado ≈25%); ancoragem lexical média 0,49; duplicatas 0; latência 104,7 [84,0--133,2] s
- gpt-oss-20b (sem): falhas {'descartada': 1, 'json_invalido': 1}; posição A/B/C/D [18, 22, 25, 23]; correta mais longa 51,1% (esperado ≈25%); ancoragem lexical média 0,19; duplicatas n/d; latência 92,0 [71,5--117,5] s
- Claude Sonnet 5.5 (com): falhas {'descartada': 1, 'pulou': 10}; posição A/B/C/D [18, 27, 11, 23]; correta mais longa 57,0% (esperado ≈25%); ancoragem lexical média 0,55; duplicatas 0; latência 8,7 [8,0--10,2] s
- Claude Sonnet 5.5 (sem): falhas {'json_invalido': 1}; posição A/B/C/D [27, 15, 24, 23]; correta mais longa 73,0% (esperado ≈25%); ancoragem lexical média 0,17; duplicatas n/d; latência 10,9 [10,4--11,7] s
- Claude Haiku 5.5 (com): falhas {'pulou': 11}; posição A/B/C/D [15, 26, 21, 17]; correta mais longa 20,3% (esperado ≈25%); ancoragem lexical média 0,47; duplicatas 0; latência 16,7 [14,8--18,6] s

## Concordância

Ainda sem avaliação humana (rode o passo 4 e preencha as planilhas).

