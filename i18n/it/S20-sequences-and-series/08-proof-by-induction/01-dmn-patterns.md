---
title: "Schemi che falliscono"
source: content/S20-sequences-and-series/08-proof-by-induction/01-dmn-patterns.md
source_hash: "c08119c5"
translator: agent
reviewed_by: ""
---

Uno schema che vale in molti casi fa pensare che valga in tutti. Il Capitolo 1 ha mostrato che i primi termini di una successione non bastano mai a fissare la regola (@pit:npt-few-terms). Ecco due schemi celebri, che valgono a lungo e poi falliscono.

## Quaranta primi di fila

Sostituisci $n = 0, 1, 2, \dots$ nell'espressione $p(n) = n^2 + n + 41$:
$$ 41,\ 43,\ 47,\ 53,\ 61,\ 71,\ 83,\ 97,\ 113,\ 131,\ \dots $$
Ciascuno di questi numeri è un [[prime-number|numero primo]]. In una lettera del 1772, Eulero scrisse gli stessi numeri come $41 - x + x^2$ e osservò che questa espressione dà un primo per ogni $x$ da 0 a 40 [@euler1772]. Nella nostra forma, $p(n)$ è primo per ogni $n$ da 0 a 39. Sono 40 primi di fila. L'espressione dà un primo per ogni $n$?

::: proposition prop:dmn-forty (Lo schema dei primi fallisce a 40)
Il numero $p(40) = 40^2 + 40 + 41$ non è primo.
:::

::: proof
Sommiamo gli ultimi due termini: $40^2 + 40 + 41 = 40^2 + 81 = 40^2 + 2 \cdot 40 + 1 = (40 + 1)^2 = 41^2$. Quindi $p(40) = 1681 = 41 \cdot 41$, che non è primo.
:::

La @fig:dmn-euler mostra i valori da $n = 0$ a $49$. I primi 40 sono primi. Dopo, lo schema si rompe sempre più spesso: $p(41) = 41 \cdot 43$ non è primo, e nemmeno $p(44)$ e $p(49)$ lo sono. Una tabella di 40 righe non è una dimostrazione, perché la quarantunesima riga è un [[counterexample|controesempio]].

::: figure fig:dmn-euler {fig=s20-dmn-euler width=0.85}
I valori di $n^2 + n + 41$ da $n = 0$ a $49$, un quadratino per ogni $n$. Un quadratino chiaro è primo e uno scuro non lo è. I primi 40 quadratini sono chiari. I quadratini per $n = 40, 41, 44$ e $49$ sono scuri.
:::

## I numeri di Fermat

I numeri $2^1 + 1$, $2^2 + 1$, $2^4 + 1$, $2^8 + 1$, $2^{16} + 1$, con potenze di 2 come esponenti, sono
$$ 3,\ 5,\ 17,\ 257,\ 65\,537. $$
Tutti e cinque sono primi. Fermat congetturò che ogni numero $2^{2^k} + 1$ sia primo, ed Eulero trovò poi il fattore 641 del numero successivo, $2^{32} + 1$ [@oconnor2018p; @euler1738]. L'articolo di Eulero non dice come trovò il fattore. Una volta che lo si conosce, la verifica non è difficile.

::: proposition prop:dmn-641 (Il fattore di Eulero)
Il numero $2^{32} + 1 = 4\,294\,967\,297$ è divisibile per 641.
:::

::: proof
Il numero 641 ha due forme: $641 = 5 \cdot 2^7 + 1 = 640 + 1$ e $641 = 5^4 + 2^4$. Dalla seconda forma, $2^4 = 641 - 5^4$. Quindi
$$ 2^{32} = 2^4 \cdot 2^{28} = 641 \cdot 2^{28} - 5^4 \cdot 2^{28} = 641 \cdot 2^{28} - (5 \cdot 2^7)^4 = 641 \cdot 2^{28} - 640^4. $$
Allora $2^{32} + 1 = 641 \cdot 2^{28} - (640^4 - 1)$. Per la scomposizione della differenza di quadrati, $640^4 - 1 = (640^2 - 1)(640^2 + 1) = 639 \cdot 641 \cdot (640^2 + 1)$. Le due parti sono multipli di 641, quindi anche la loro differenza $2^{32} + 1$ è un multiplo di 641.
:::

L'altro fattore è $6\,700\,417$, e $641 \cdot 6\,700\,417 = 4\,294\,967\,297$. Cinque casi confermavano la congettura, il sesto l'ha smentita.

## Una tabella non è una dimostrazione

Ora guarda uno schema che non fallisce. Le somme dei primi numeri dispari sono
$$ 1 = 1^2,\quad 1 + 3 = 2^2,\quad 1 + 3 + 5 = 3^2,\quad 1 + 3 + 5 + 7 = 4^2. $$
Il Capitolo 3 ha dimostrato che la somma dei primi $n$ numeri dispari è $n^2$ (@prop:gau-odd), con una figura e con la formula di una serie aritmetica. Una tabella di un milione di righe non lo dimostrerebbe. I cerchi della @fig:npt-circles nel Capitolo 1 falliscono alla sesta riga, i numeri di Fermat alla sesta, e i primi di Eulero alla quarantunesima. Nessuna tabella ci dice se anche la riga successiva funziona.

Una dimostrazione deve valere per tutti i numeri interi in un numero finito di passi. La prossima sezione dà un metodo per molti enunciati della forma «per ogni numero intero $n$».

::: check chk:dmn-patterns
1. Calcola $p(n) = n^2 + n + 41$ per $n = 10$ e $n = 11$.
2. Dimostra che $p(41)$ è divisibile per 41.
3. Calcola $2^{2^k} + 1$ per $k = 0, 1, 2, 3$.
4. Lan dice: «$n^2 - n + 11$ è primo per ogni numero intero $n \ge 1$». Trova un controesempio.
:::
