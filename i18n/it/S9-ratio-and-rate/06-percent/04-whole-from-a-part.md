---
title: L'intero da una parte
source: content/S9-ratio-and-rate/06-percent/04-whole-from-a-part.md
source_hash: "7ce26d79"
translator: agent
reviewed_by: ""
---

In una scuola, il 30% degli allievi va a scuola a piedi, e 42 allievi vanno a piedi. Quanti allievi ci sono nella scuola? Qui conosci una parte e la sua percentuale, e devi trovare l'intero. Con la barra delle percentuali puoi andare a ritroso.

## A ritroso con la barra

La @fig:pct-whole mostra la barra delle percentuali. La parte 42 sta sotto il 30%, e l'intero, sotto il 100%, è da trovare.

::: figure fig:pct-whole {fig=s9-pct-whole width=1}
L'intero da una parte. Il 30% degli allievi sono 42 allievi. Il 10% è un terzo del 30%, quindi è un terzo di 42, cioè 14. L'intero, sotto il 100%, sono 10 passi da 14.
:::

Vai al 10%: il 30% sono 3 passi da 10%, quindi un passo è $42 \div 3 = 14$ allievi. L'intero sono 10 passi da 10%, quindi $10 \times 14 = 140$ allievi. Verifica: il 30% di 140 è $0.3 \times 140 = 42$.

La [[ratio-table|tabella dei rapporti]] della @fig:pct-table mostra gli stessi passi. È utile quando la barra sarebbe troppo affollata.

::: figure fig:pct-table {fig=s9-pct-table width=0.8}
Lo stesso problema in una tabella dei rapporti. Dividi entrambe le righe per 3 per passare dal 30% al 10%, poi moltiplica entrambe le righe per 10 per passare dal 10% al 100%.
:::

## La regola

::: proposition prop:pct-whole (L'intero da una parte)
Una parte $a$ è il $p\,\%$ di un intero $w$, con $p$ maggiore di 0. Allora $w = a \times \tfrac{100}{p}$, cioè $a \div \tfrac{p}{100}$.
:::

::: proof
Per la @prop:pct-of, $a = \tfrac{p}{100} \times w$. Moltiplichiamo entrambi i membri per $\tfrac{100}{p}$: $a \times \tfrac{100}{p} = \tfrac{100}{p} \times \tfrac{p}{100} \times w = w$. Moltiplicare per $\tfrac{100}{p}$ equivale a dividere per $\tfrac{p}{100}$, e così otteniamo la seconda forma.
:::

Per la scuola: $w = 42 \times \tfrac{100}{30} = 42 \div 0.3 = 140$. La barra fa la stessa cosa in due passi: dividi per 3, poi moltiplica per 10.

::: example ex:pct-whole-1 (Un serbatoio d'acqua)
Un serbatoio è pieno al 40% e contiene 18 L d'acqua. Quanta acqua contiene il serbatoio pieno?

Sulla barra, il 40% corrisponde a 18 L. Il 10% è un quarto del 40%, quindi è $18 \div 4 = 4.5$ L. Il serbatoio pieno sono 10 passi, $10 \times 4.5 = 45$ L. Con la regola: $18 \div 0.4 = 45$ L.
:::

::: example ex:pct-whole-2 (Una parte che resta)
Leo ha letto il 65% di un libro e gli restano 84 pagine. Quante pagine ha il libro?

Le pagine che restano sono il $100 - 65 = 35$ % del libro. Quindi il 35% sono 84 pagine. Il 5% è un settimo del 35%, quindi è $84 \div 7 = 12$ pagine. Il libro sono 20 passi da 5%, quindi ha $20 \times 12 = 240$ pagine. Verifica: il 65% di 240 è 156, e $156 + 84 = 240$.
:::

Nell'@ex:pct-whole-2, il numero del problema riguarda le pagine che restano, non quelle che Leo ha letto. Prima di andare a ritroso, associa ogni numero alla sua percentuale.

::: pitfall pit:pct-wrong-whole (Non prendere la percentuale della parte)
Il 30% degli allievi va a piedi, e 42 allievi vanno a piedi. Mai calcola il 30% di 42, che è 12.6, e lo somma a 42. È sbagliato: 42 è la parte, non l'intero, quindi non è il numero di cui calcolare il 30%. L'intero è da trovare. Vai a ritroso: un passo da 10% è $42 \div 3 = 14$, e l'intero è $10 \times 14 = 140$. Una verifica aiuta: l'intero deve essere maggiore della parte quando la percentuale è minore di 100.
:::

::: check chk:pct-whole
1. Il 20% di un numero è 15. Qual è il numero?
2. Una brocca contiene 1.2 L quando è piena al 60%. Quanto contiene quando è piena?
3. In una verifica Mai ha ottenuto il 75% dei punti e ne ha persi 10. Quanti punti valeva la verifica?
:::
