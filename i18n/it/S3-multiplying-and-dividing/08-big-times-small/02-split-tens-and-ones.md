---
title: Scomporre in decine e unità
source: content/S3-multiplying-and-dividing/08-big-times-small/02-split-tens-and-ones.md
source_hash: "a8cb0322"
translator: agent
reviewed_by: ""
---

Ogni pullman ha 32 posti: 3 decine e 2 unità. La @fig:bts-split mostra i 3 pullman come 3 righe di blocchi in base dieci. Le barre delle 3 righe formano $3 \times 30 = 90$. Le unità delle 3 righe formano $3 \times 2 = 6$. Quindi $3 \times 32 = 90 + 6 = 96$.

::: figure fig:bts-split {fig=s3-bts-split width=0.75}
$3 \times 32$: 3 righe di 3 barre e 2 unità. Le barre formano 90 e le unità formano 6.
:::

::: proposition prop:bts-split (Moltiplica ogni parte)
Per moltiplicare un numero con decine e unità per un numero piccolo, moltiplica le decine, moltiplica le unità e somma i due prodotti. Per esempio, $3 \times 32 = 3 \times 30 + 3 \times 2 = 90 + 6 = 96$.
:::

::: proof (Perché funziona)
Ogni gruppo di 32 è un gruppo di 30 e un gruppo di 2. Quindi 3 gruppi di 32 sono 3 gruppi di 30 e 3 gruppi di 2. Conta tutte le barre, poi tutte le unità, e somma.
:::

::: example ex:bts-legs-of-ants (Le zampe delle formiche)
Una formica ha 6 zampe. Quante zampe hanno 14 formiche? Sono $14 \times 6$ zampe. Gira: $6 \times 14 = 6 \times 10 + 6 \times 4 = 60 + 24 = 84$. Quindi 14 formiche hanno 84 zampe.
:::

::: pitfall pit:bts-only-tens (Moltiplica anche le unità)
Ben scrive $3 \times 32 = 90 + 2 = 92$. Ha moltiplicato le decine ma non le unità. Ogni pullman ha 2 posti oltre ai 30, quindi 3 pullman ne hanno $3 \times 2 = 6$, non 2.
:::

::: check chk:bts-split
1. Calcola $2 \times 34$ scomponendo 34 in decine e unità.
2. Calcola $4 \times 21$ e $3 \times 13$.
3. Una settimana ha 7 giorni. Quanti giorni ci sono in 12 settimane?
:::
