---
title: "Percentuali dalla curva normale"
source: content/S22-statistics/05-z-scores/03-zsc-percents.md
source_hash: "685f963a"
translator: agent
reviewed_by: ""
---

Molte liste sono vicine alla normale: il loro istogramma su scala di densità segue una curva normale con la media e la deviazione standard della lista. Per una lista così, il punteggio z di un valore e la tabella di $\Phi$ danno la percentuale della lista al di sotto del valore. Non servono altre informazioni sulla lista.

## Aree attraverso i punteggi z

::: proposition prop:zsc-areas (Aree sotto una curva normale attraverso i punteggi z)
Sotto la curva normale con media $\mu$ e deviazione standard $\sigma$, siano $x < x'$ con punteggi z $z = \frac{x - \mu}{\sigma}$ e $z' = \frac{x' - \mu}{\sigma}$. Allora:

1. l'area a sinistra di $x$ è $\Phi(z)$;
2. l'area a destra di $x$ è $1 - \Phi(z)$;
3. l'area tra $x$ e $x'$ è $\Phi(z') - \Phi(z)$.
:::

::: proof
Il punto 1 è il @thm:nor-any, punto 3. L'area totale sotto la curva è 1, sempre per il @thm:nor-any, punto 3. La retta verticale in $x$ divide la regione nelle parti a sinistra e a destra di $x$, quindi l'area a destra è $1 - \Phi(z)$. Per il punto 3, la regione a sinistra di $x'$ è composta dalla regione a sinistra di $x$ e dalla regione tra $x$ e $x'$. Quindi l'area tra loro è $\Phi(z') - \Phi(z)$.
:::

Per una lista vicina alla normale, le aree sono vicine alle proporzioni della lista. Quindi la percentuale della lista al di sotto di $x$ è circa $100\,\Phi(z)$, con la media e la deviazione standard della lista. Lavora in quattro passi.

1. Disegna uno schizzo della curva, segna i valori e colora la regione richiesta dal problema.
2. Trasforma i valori in punteggi z.
3. Leggi $\Phi$ dalla tabella della @sec:nor-areas, e usa $\Phi(-z) = 1 - \Phi(z)$ per $z$ negativo (@prop:nor-rules).
4. Trasforma l'area in percentuale e confrontala con lo schizzo.

::: example ex:zsc-heights (Le altezze delle donne)
Le altezze delle donne adulte di una città seguono una curva normale con media 158 cm e deviazione standard 6 cm. Questi numeri sono inventati. Quale percentuale di donne è (a) più bassa di 149 cm, (b) tra 152 e 167 cm, (c) più alta di 170 cm?

(a) Il punteggio z di 149 è $\frac{149 - 158}{6} = -1.5$. L'area a sinistra è $\Phi(-1.5) = 1 - \Phi(1.5) = 1 - 0.9332 = 0.0668$. Circa il 6.7% delle donne è più bassa di 149 cm.

(b) I punteggi z sono $\frac{152 - 158}{6} = -1$ e $\frac{167 - 158}{6} = 1.5$. L'area tra loro è $\Phi(1.5) - \Phi(-1) = 0.9332 - 0.1587 = 0.7745$ (@fig:zsc-percents). Circa il 77% delle donne è tra 152 e 167 cm.

(c) Il punteggio z di 170 è 2. L'area a destra è $1 - \Phi(2) = 1 - 0.9772 = 0.0228$, circa il 2.3%.
:::

::: figure fig:zsc-percents {fig=s22-zsc-percents width=0.9}
Le altezze dell'@ex:zsc-heights. L'area colorata tra 152 e 167 cm è 0.7745. Sotto ogni altezza c'è il suo punteggio z.
:::

La tabella della @sec:nor-areas dà $\Phi$ a passi di 0.1. Per un punteggio z compreso tra due passi, prendi la stessa frazione della distanza tra i due valori della tabella. Per esempio, l'altezza 162 cm ha punteggio z $\frac{4}{6} = 0.667$. È a due terzi del percorso da 0.6 a 0.7. Quindi $\Phi(0.667)$ è circa $0.7257 + \frac23 \cdot (0.7580 - 0.7257) = 0.7472$. Un computer dà 0.7475. Per la maggior parte dei problemi, due cifre della percentuale bastano, e basta il passo più vicino della tabella.

::: remark rem:zsc-model (Un modello, non i dati)
Le risposte dell'@ex:zsc-heights sono percentuali della curva normale. Sono percentuali della lista solo nella misura in cui la lista segue la curva. Per le altezze, l'accordo è di solito buono al centro e peggiore nelle code, dove ci sono solo poche persone.
:::

::: pitfall pit:zsc-not-normal (Una curva che non va bene)
I tempi di attesa dell'@ex:nor-waits hanno media 10 minuti e deviazione standard 8.15 minuti. La curva normale con questi numeri dà l'area $\Phi\left(\frac{0 - 10}{8.15}\right) = 0.11$ sotto 0 minuti. Nessun tempo di attesa è negativo, quindi questa percentuale è sbagliata. Prima di usare $\Phi$ per una lista, chiediti se la lista è vicina alla normale. La @sec:zsc-checking dà due verifiche.
:::

::: example ex:zsc-two-sided (Lontano dalla media)
Per le altezze dell'@ex:zsc-heights, quale percentuale di donne si discosta dalla media di più di 9 cm?

Le altezze 149 e 167 cm distano 9 cm dalla media, con punteggi z $-1.5$ e 1.5. L'area tra loro è $2\Phi(1.5) - 1 = 0.8664$ per la @prop:nor-rules. Quindi l'area esterna è $1 - 0.8664 = 0.1336$, circa il 13%. Per la simmetria della curva, ogni coda ne ha la metà, il 6.7%, come nella parte (a) dell'@ex:zsc-heights.
:::

::: check chk:zsc-percents
Le masse delle uova di una fattoria seguono una curva normale con media 60 g e deviazione standard 5 g (numeri inventati). Quale percentuale di uova pesa (a) meno di 52 g, (b) tra 58 e 68 g?
:::
