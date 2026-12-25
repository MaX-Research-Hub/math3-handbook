---
title: Confronto tra numeri razionali
source: content/S10-integers-and-rational-numbers/09-rational-numbers/03-comparing-rationals.md
source_hash: "8791328d"
translator: agent
reviewed_by: ""
---

Martedì il livello del lago è di $-\tfrac{2}{3}$ metri. Lunedì era di $-\tfrac{3}{4}$ metri. In quale giorno l'acqua era più bassa? Entrambi i numeri sono compresi tra $-1$ e 0, quindi guardiamo più da vicino. Scriviamoli tutti e due con denominatore 12: $-\tfrac{3}{4} = -\tfrac{9}{12}$ e $-\tfrac{2}{3} = -\tfrac{8}{12}$. Su una retta divisa in dodicesimi, $-\tfrac{9}{12}$ è un passo più a sinistra di $-\tfrac{8}{12}$, come mostra la @fig:rq-compare. Quindi $-\tfrac{3}{4} < -\tfrac{2}{3}$ e l'acqua era più bassa lunedì.

::: figure fig:rq-compare {fig=s10-rq-compare width=0.9}
La retta da $-1$ a 0 divisa in dodicesimi. Il numero $-\tfrac{3}{4} = -\tfrac{9}{12}$ è a sinistra di $-\tfrac{2}{3} = -\tfrac{8}{12}$, quindi è il numero minore.
:::

L'ordine dei numeri razionali è l'ordine sulla retta dei numeri, come per i numeri interi nel Capitolo 1: il numero a sinistra è il minore. Due regole rendono questo ordine facile da usare.

::: proposition prop:rq-same-denominator (Stesso denominatore positivo)
Per numeri interi $a$ e $c$ e un numero naturale $d$ maggiore di 0, $\tfrac{a}{d} < \tfrac{c}{d}$ esattamente quando $a < c$.
:::

::: proof
Il numero $\tfrac{a}{d}$ è $a$ passi di $\tfrac{1}{d}$ a partire da 0: a destra quando $a$ è positivo, a sinistra quando $a$ è negativo. Allo stesso modo, $\tfrac{c}{d}$ è $c$ passi di $\tfrac{1}{d}$. Quindi, sulla retta con passi di $\tfrac{1}{d}$, i due numeri stanno dove stanno i numeri interi $a$ e $c$ sulla retta con passi di 1. L'ordine dei punti non cambia quando cambiamo la grandezza dei passi. Perciò $\tfrac{a}{d}$ sta a sinistra di $\tfrac{c}{d}$ esattamente quando $a$ sta a sinistra di $c$.
:::

::: proposition prop:rq-mirror-order (Gli opposti invertono l'ordine)
Per tutti i numeri razionali $p$ e $q$: se $p < q$, allora $-q < -p$.
:::

::: proof
L'opposto è il simmetrico rispetto a 0, e la simmetria scambia sinistra e destra. Se $p$ è a sinistra di $q$, allora il simmetrico di $p$ è a destra del simmetrico di $q$. Quindi $-p$ è a destra di $-q$, cioè $-q < -p$.
:::

Quindi per confrontare due numeri negativi, confronta i loro valori assoluti e inverti il risultato. È la regola del Capitolo 2: tra due numeri negativi, quello con il [[absolute-value-as-distance|valore assoluto]] maggiore è il minore.

::: example ex:rq-compare (Confronto tra numeri razionali)
1. $-\tfrac{3}{4} < -\tfrac{2}{3}$, perché $\tfrac{3}{4} > \tfrac{2}{3}$.
2. $-\tfrac{5}{8} > -\tfrac{7}{8}$, perché $-5 > -7$.
3. $-0.3 > -0.35$, perché $0.3 < 0.35$.
4. $-\tfrac{1}{100} < \tfrac{1}{1000}$: ogni numero negativo è minore di ogni numero positivo.
5. In ordine: $-5 < -1.5 < -\tfrac{1}{2} < 0 < 2$. Sono i numeri del Capitolo 1, ora come numeri razionali.
:::

::: example ex:rq-compare-non (Un controesempio)
Leo dice che $-\tfrac{3}{4} > -\tfrac{2}{3}$, perché $\tfrac{3}{4} > \tfrac{2}{3}$. Ha confrontato i valori assoluti, ma ha dimenticato di invertire il risultato. Il numero $-\tfrac{3}{4}$ è più lontano da 0, sulla sinistra, quindi è il più piccolo.
:::

## Un metodo per ordinare un elenco

::: example ex:rq-method-order (Ordinare numeri razionali)
Quattro livelli del lago sono $-0.7$, $-\tfrac{2}{3}$, $-\tfrac{3}{4}$ e $-\tfrac{5}{8}$ metri. Mettili in ordine a partire dal più basso.

Passo 1. Scrivi ogni numero come decimale: $-\tfrac{2}{3} = -0.666\ldots$, $-\tfrac{3}{4} = -0.75$ e $-\tfrac{5}{8} = -0.625$.

Passo 2. Tutti e quattro i numeri sono negativi. Ordina i valori assoluti: $0.625 < 0.666\ldots < 0.7 < 0.75$.

Passo 3. Inverti l'ordine per i numeri negativi: $-0.75 < -0.7 < -0.666\ldots < -0.625$.

Passo 4. Quindi l'ordine dal più basso è $-\tfrac{3}{4}$, $-0.7$, $-\tfrac{2}{3}$, $-\tfrac{5}{8}$.
:::

Funziona anche un denominatore comune. Con denominatore 120, i quattro numeri sono $-\tfrac{84}{120}$, $-\tfrac{80}{120}$, $-\tfrac{90}{120}$ e $-\tfrac{75}{120}$. Per la @prop:rq-same-denominator l'ordine segue da $-90 < -84 < -80 < -75$. Il numero 120 è il [[lcm-of-numbers|minimo comune multiplo]] di 10, 3, 4 e 8.

::: pitfall pit:rq-digits (Cifre più grandi, numero più piccolo)
Per decimali positivi, $0.75 > 0.7$. Per decimali negativi l'ordine si inverte: $-0.75 < -0.7$. Non ordinare i numeri negativi in base alle loro cifre. Chiediti quale numero è più a sinistra sulla retta.
:::

::: check chk:rq-comparing-rationals
1. Qual è il numero minore: $-\tfrac{4}{5}$ o $-\tfrac{5}{6}$?
2. Metti in ordine dal più piccolo: $-1.2$, $-\tfrac{5}{4}$, $-1\tfrac{1}{10}$, $-0.9$.
3. Trova un numero razionale tra $-\tfrac{1}{2}$ e $-\tfrac{1}{3}$.
4. La temperatura è di $-2.5$ gradi all'alba e di $-3.2$ gradi di notte. Quando fa più freddo?
:::
