---
title: Taglia di nuovo ogni parte
source: content/S5-fractions/03-equivalent/02-multiply-top-and-bottom.md
source_hash: "b756799c"
translator: agent
reviewed_by: ""
---

Come possiamo trovare frazioni equivalenti a una frazione data, senza disegnare? Guarda la @fig:equiv-cut-again. La striscia in alto mostra $\frac{3}{4}$. Nella striscia del mezzo, ogni quarto è tagliato in 2 parti uguali. Nella striscia in basso, ogni quarto è tagliato in 3 parti uguali.

::: figure fig:equiv-cut-again {fig=s5-equiv-cut-again width=0.95}
Tre strisce della stessa lunghezza. La striscia in alto mostra $\frac{3}{4}$. Nella striscia del mezzo ogni quarto è tagliato in 2 parti, quindi mostra $\frac{6}{8}$. Nella striscia in basso ogni quarto è tagliato in 3 parti, quindi mostra $\frac{9}{12}$. Le linee spesse sono i tagli dei quarti.
:::

La parte colorata non cambia. La tagliamo solo in pezzi più piccoli. Quando ogni quarto è tagliato in 2:

- l'intero ha $4 \times 2 = 8$ pezzi, quindi il denominatore è moltiplicato per 2;
- la parte colorata ha $3 \times 2 = 6$ pezzi, quindi il numeratore è moltiplicato per 2.

Quindi $\frac{3}{4} = \frac{6}{8}$. Allo stesso modo, quando ogni quarto è tagliato in 3, otteniamo $\frac{3 \times 3}{4 \times 3} = \frac{9}{12}$.

::: proposition prop:equiv-multiply (Moltiplica numeratore e denominatore per lo stesso numero)
Se moltiplichi il numeratore e il denominatore di una frazione per lo stesso numero naturale diverso da 0, ottieni una frazione equivalente. Per esempio, $\frac{2}{3} = \frac{2 \times 4}{3 \times 4} = \frac{8}{12}$.
:::

::: proof (Perché funziona)
Guarda la @fig:equiv-area-cut. In (a), un quadrato è tagliato in 3 parti uguali e 2 sono colorate. La parte colorata è $\frac{2}{3}$. In (b), tagliamo ciascuna delle 3 parti in 4 pezzi uguali. Ora il quadrato ha $3 \times 4 = 12$ pezzi uguali e la parte colorata ne ha $2 \times 4 = 8$. La parte colorata è la stessa di prima, perché tagliare non aggiunge né toglie nulla. Quindi $\frac{2}{3} = \frac{8}{12}$. I tagli funzionano allo stesso modo per qualsiasi frazione. Quando ogni parte è tagliata in $k$ pezzi uguali, sia il numero totale dei pezzi sia il numero dei pezzi colorati vengono moltiplicati per $k$.
:::

::: figure fig:equiv-area-cut {fig=s5-equiv-area-cut width=0.85}
(a) Un quadrato tagliato in 3 parti uguali, con 2 colorate: $\frac{2}{3}$. (b) Lo stesso quadrato, con ogni parte tagliata in 4 pezzi uguali. La stessa parte è colorata, ed è 8 su 12 pezzi: $\frac{8}{12}$.
:::

::: example ex:equiv-family (Una famiglia di frazioni)
Trova quattro frazioni equivalenti a $\frac{2}{5}$. Moltiplica il numeratore e il denominatore per 2, per 3, per 4 e per 5:
$$\frac{2}{5} = \frac{4}{10} = \frac{6}{15} = \frac{8}{20} = \frac{10}{25}.$$
:::

::: example ex:equiv-missing (Trova il numero mancante)
Completa la casella: $\frac{3}{4} = \frac{\square}{20}$. Il denominatore 4 è diventato 20. Chiediti: 4 per quale numero fa 20? È 5, perché $4 \times 5 = 20$. Quindi moltiplichiamo il numeratore per 5: $3 \times 5 = 15$. La risposta è $\frac{3}{4} = \frac{15}{20}$.
:::

::: pitfall pit:equiv-add-same (Non aggiungere lo stesso numero)
Lan aggiunge 1 al numeratore e al denominatore di $\frac{1}{2}$ e ottiene $\frac{2}{3}$. Ma $\frac{2}{3}$ è più grande di $\frac{1}{2}$. Guarda una linea in terzi: $\frac{2}{3}$ sta a destra della metà. Aggiungere lo stesso numero cambia la quantità. Moltiplicare per lo stesso numero no, perché equivale a tagliare ogni parte in pezzi uguali.
:::

::: check chk:equiv-multiply
1. Moltiplica il numeratore e il denominatore di $\frac{1}{3}$ per 5. Quale frazione ottieni?
2. Completa la casella: $\frac{2}{7} = \frac{\square}{21}$.
3. È vero che $\frac{3}{5} = \frac{4}{6}$? Spiega.
:::
