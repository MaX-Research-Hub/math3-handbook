---
title: "Somme parziali che non si stabilizzano"
source: content/S20-sequences-and-series/10-infinite-sums/04-inf-no-sum.md
source_hash: "bf15be43"
translator: agent
reviewed_by: ""
---

Una serie può essere divergente anche quando le sue somme parziali restano comprese tra due numeri. Questa sezione mostra una serie di questo tipo, mette in guardia sulle parentesi in una somma infinita e dà un criterio che riconosce subito molte serie divergenti.

## Uno, zero, uno, zero

La serie
$$ 1 - 1 + 1 - 1 + 1 - \dots $$
ha termini $a_k = (-1)^{k+1}$. Le sue somme parziali sono $1, 0, 1, 0, \dots$: $S_n = 1$ per $n$ dispari e $S_n = 0$ per $n$ pari. Non crescono oltre ogni numero, poiché restano comprese tra 0 e 1. Ma non si stabilizzano mai, perché saltano all'infinito tra due valori (@fig:inf-zigzag).

::: proposition prop:inf-jump (Una serie che salta)
La serie $1 - 1 + 1 - 1 + \dots$ è divergente.
:::

::: proof
Supponiamo che un numero $S$ sia la sua somma. Prendiamo la tolleranza $\varepsilon = \frac12$. Esiste un $N$ tale che $|S_n - S| < \frac12$ per ogni $n \ge N$. Scegliamo un $n$ dispari con $n \ge N$. Allora $S_n = 1$ e $S_{n+1} = 0$, quindi $|1 - S| < \frac12$ e $|0 - S| < \frac12$. La prima disuguaglianza dà $S > \frac12$ e la seconda dà $S < \frac12$. Questo è impossibile, quindi la serie non ha somma.
:::

::: figure fig:inf-zigzag {fig=s20-inf-zigzag width=0.7}
Le somme parziali di $1 - 1 + 1 - 1 + \dots$ saltano tra 1 e 0. Una fascia di larghezza 1 intorno a un numero $S$ non può contenere insieme i punti in 1 e i punti in 0. La fascia disegnata è quella intorno a $S = \frac12$, e tutti i punti stanno sui suoi bordi, non all'interno.
:::

::: pitfall pit:inf-brackets (Parentesi in una somma infinita)
Kenji mette le parentesi in due modi:
$$ (1 - 1) + (1 - 1) + \dots = 0 + 0 + \dots = 0, \qquad 1 + (-1 + 1) + (-1 + 1) + \dots = 1 + 0 + 0 + \dots = 1. $$
E conclude che $0 = 1$. L'errore sta nel fatto che le parentesi cambiano la serie. La prima serie con le parentesi ha come somme parziali $S_2, S_4, S_6, \dots$ della serie originale, e la seconda ha $S_1, S_3, S_5, \dots$. Ciascuna delle nuove serie ha una somma, ma quella originale non ne ha nessuna. Quando una serie ha una somma $S$, le parentesi non possono cambiarla. Le somme parziali della nuova serie sono alcune delle somme parziali originali, in ordine, quindi si stabilizzano anche loro vicino a $S$. In una serie divergente le parentesi possono dare risultati diversi.
:::

## I termini di una serie con somma

Se una serie ha una somma, le sue somme parziali si avvicinano l'una all'altra. Due somme parziali consecutive differiscono di un termine, poiché $a_n = S_n - S_{n-1}$. Quindi i termini devono diventare piccoli.

::: theorem thm:inf-term-test (I termini di una serie con somma)
Se la serie $a_1 + a_2 + \dots$ ha una somma, allora i suoi termini si stabilizzano vicino a 0: per ogni $\varepsilon > 0$ esiste un $N$ tale che $|a_n| < \varepsilon$ per ogni $n \ge N$.
:::

::: proof
Sia $S$ la somma e sia $\varepsilon > 0$. Esiste un $M$ tale che $|S_n - S| < \frac\varepsilon2$ per ogni $n \ge M$. Sia $N = M + 1$. Per $n \ge N$, sia $n$ sia $n - 1$ sono maggiori o uguali a $M$. Quindi
$$ |a_n| = |S_n - S_{n-1}| = |(S_n - S) - (S_{n-1} - S)| \le |S_n - S| + |S_{n-1} - S| < \frac\varepsilon2 + \frac\varepsilon2 = \varepsilon. $$
:::

Di solito il teorema si usa al contrario: se i termini non si stabilizzano vicino a 0, la serie non ha somma.

::: example ex:inf-term-test (Divergenza immediata)
I termini di $1 - 1 + 1 - \dots$ sono $1$ oppure $-1$, quindi $|a_n| = 1$ per ogni $n$, e non si stabilizzano vicino a 0. La serie è divergente. Lo stesso criterio dà una seconda dimostrazione della @prop:inf-jump.

La serie $\frac12 + \frac23 + \frac34 + \dots = \sum_{k=1}^{\infty} \frac{k}{k + 1}$ ha termini $1 - \frac1{k + 1}$, che si stabilizzano vicino a 1. Quindi è divergente. Nessuna serie aritmetica tranne $0 + 0 + \dots$ supera il criterio, e questa è una seconda dimostrazione dell'@ex:inf-arith.
:::

::: pitfall pit:inf-converse (Termini piccoli non bastano)
Sara dice: «I termini $\frac1n$ si stabilizzano vicino a 0, quindi la serie armonica ha una somma». Usa il @thm:inf-term-test nel verso sbagliato. Il teorema dice che per avere una somma è necessario che i termini si stabilizzino vicino a 0. Non dice che è sufficiente. La serie armonica ha termini che si stabilizzano vicino a 0 e, per il @thm:inf-harmonic, non ha somma. Il criterio può dimostrare che una serie è divergente. Non può mai dimostrare che una serie ha una somma.
:::

Finora abbiamo tre tipi di comportamento. Le somme parziali possono stabilizzarsi vicino a un numero, possono crescere oltre ogni numero, oppure possono non fare né una cosa né l'altra, come nella @fig:inf-zigzag. La prossima sezione mostra che il terzo tipo non può verificarsi quando tutti i termini sono positivi.

::: check chk:inf-no-sum
1. Scrivi le prime sei somme parziali di $2 - 3 + 2 - 3 + \dots$, dove i termini sono $2$ e $-3$ a turno. La serie ha una somma?
2. Usa il @thm:inf-term-test per dimostrare che $\sum_{k=1}^{\infty} \frac{2k}{k + 3}$ è divergente.
3. Mai dice: «I termini di $\sum_{k=1}^{\infty} \frac1{k^2}$ si stabilizzano vicino a 0, quindi questa serie ha una somma». Il suo ragionamento è corretto?
4. Metti le parentesi in $1 - 1 + 1 - 1 + \dots$ per ottenere la somma $1 + 0 + 0 + \dots$, e indica quali somme parziali restano nella nuova serie.
:::
