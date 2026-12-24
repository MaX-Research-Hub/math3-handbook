---
title: "Somme parziali e somma di una serie"
source: content/S20-sequences-and-series/10-infinite-sums/02-inf-partial-sums.md
source_hash: "14f2d124"
translator: agent
reviewed_by: ""
---

Questa sezione dà un significato a una somma infinita. L'idea viene dalla @sec:inf-zeno: sommiamo i primi $n$ termini e ci chiediamo dove vanno queste somme al crescere di $n$.

## Serie e somme parziali

::: definition def:inf-series (Serie infinite e somme parziali)
Sia $a_1, a_2, a_3, \dots$ una successione. L'espressione $a_1 + a_2 + a_3 + \dots$, scritta anche come $\sum_{k=1}^{\infty} a_k$, è una **serie infinita**. La sua $n$-esima **somma parziale** è la somma dei primi $n$ termini:
$$ S_n = a_1 + a_2 + \dots + a_n = \sum_{k=1}^{n} a_k. $$
:::

Il simbolo $\infty$ sopra il segno di somma indica che i termini proseguono senza fine. Non è un numero e non lo si mette mai al posto di $k$. Le somme parziali $S_1, S_2, S_3, \dots$ formano una nuova successione. Ciascuna somma parziale è una somma finita, quindi gli strumenti dei Capitoli 3, 5 e 6 si possono usare. Inoltre
$$ S_n = S_{n-1} + a_n \quad \text{per } n \ge 2, $$
perché l'$n$-esima somma parziale aggiunge un termine a quella che la precede.

## La somma di una serie

::: definition def:inf-sum (La somma di una serie)
Un numero $S$ è la **somma della serie** $a_1 + a_2 + a_3 + \dots$ se le sue somme parziali si stabilizzano vicino a $S$: per ogni tolleranza $\varepsilon > 0$ esiste un numero intero $N$ tale che
$$ |S_n - S| < \varepsilon \quad \text{per ogni } n \ge N. $$
Allora diciamo che la serie ha una somma e scriviamo $a_1 + a_2 + a_3 + \dots = S$ oppure $\sum_{k=1}^{\infty} a_k = S$.
:::

Il numero $|S_n - S|$ è la distanza tra $S_n$ e $S$ sulla retta dei numeri. Quindi $|S_n - S| < \varepsilon$ dice che $S_n$ cade nella fascia da $S - \varepsilon$ a $S + \varepsilon$. Puoi leggere la definizione come un gioco. Un amico sceglie una tolleranza $\varepsilon$, piccola quanto vuole. Tu devi trovare un indice $N$ a partire dal quale tutte le somme parziali restano nella fascia. Se riesci a vincere per ogni tolleranza, allora $S$ è la somma. Una tolleranza più piccola di solito richiede un $N$ più grande.

Il Capitolo 1 ha descritto a parole successioni che si avvicinano a un numero. Questa definizione dice la stessa cosa in simboli, per la successione delle somme parziali.

::: theorem thm:inf-halves (La serie di Zenone)
$$ \frac12 + \frac14 + \frac18 + \dots = 1. $$
:::

::: proof
Per la @prop:dmn-halves, $S_n = 1 - \frac1{2^n}$, quindi $|S_n - 1| = \frac1{2^n}$. Sia $\varepsilon > 0$ una tolleranza, e scegliamo un numero intero $N > \frac1\varepsilon$. Per induzione, $2^n \ge n + 1$ per ogni $n \ge 1$, perché $2^{n+1} = 2 \cdot 2^n \ge 2n + 2 \ge n + 2$. Quindi per ogni $n \ge N$,
$$ |S_n - 1| = \frac1{2^n} \le \frac1{2^N} < \frac1N < \varepsilon. $$
:::

La @fig:inf-band mostra un turno del gioco, con la tolleranza $\varepsilon = 0.05$.

::: figure fig:inf-band {fig=s20-inf-band width=0.65}
Le somme parziali $S_n = 1 - \frac1{2^n}$ della serie di Zenone per $n = 1, \dots, 12$. La fascia colorata contiene i numeri da $0.95$ a $1.05$: è la fascia della tolleranza $\varepsilon = 0.05$. Da $n = 5$ in poi, ogni somma parziale cade nella fascia.
:::

La dimostrazione dà un $N$ che funziona, ma spesso funziona anche un $N$ più piccolo. Per $\varepsilon = 0.05$ serve $\frac1{2^n} < 0.05$, quindi $2^n > 20$, e $N = 5$ è la scelta più piccola (@fig:inf-band). Per $\varepsilon = 0.001$ serve $2^n > 1000$, quindi $N = 10$.

::: example ex:inf-unit (Frazioni unitarie che si ripiegano)
Nell'@ex:sig-unit-fractions del Capitolo 6 abbiamo trovato che
$$ \frac1{1 \cdot 2} + \frac1{2 \cdot 3} + \dots + \frac1{n(n + 1)} = 1 - \frac1{n + 1}. $$
Quindi le somme parziali di $\sum_{k=1}^{\infty} \frac{1}{k(k + 1)}$ sono $S_n = 1 - \frac1{n + 1}$, e $|S_n - 1| = \frac1{n + 1}$. Per una tolleranza $\varepsilon$, scegliamo un numero intero $N > \frac1\varepsilon$. Per $n \ge N$ si ha $\frac1{n + 1} < \frac1N < \varepsilon$. Quindi la serie ha somma 1. Per $\varepsilon = 0.01$ serve $n + 1 > 100$, quindi le somme parziali restano nella fascia da $n = 100$ in poi. Questa serie raggiunge la fascia molto più tardi della serie di Zenone.
:::

::: example ex:inf-thirds (Un numero periodico)
Il numero decimale $0.333\dots$ è la serie $0.3 + 0.03 + 0.003 + \dots$. Le sue somme parziali sono serie geometriche con $a = 0.3$ e $r = 0.1$, quindi per il @thm:gsm-sum
$$ S_n = 0.3 \cdot \frac{1 - 0.1^n}{1 - 0.1} = \frac13\left(1 - \frac1{10^n}\right). $$
Quindi $\left|S_n - \frac13\right| = \frac1{3 \cdot 10^n} < \frac1{10^n}$, e questa quantità è minore di $\varepsilon$ quando $10^n > \frac1\varepsilon$. La somma è $\frac13$.
:::

## Regole per le somme

Una serie può avere due somme? No, e la dimostrazione usa due fasce che non si incontrano.

::: proposition prop:inf-unique (Al più una somma)
Una serie ha al più una somma.
:::

::: proof
Supponiamo che i numeri $S$ e $T$ siano tutti e due somme della serie, con $S < T$. Sia $\varepsilon = \frac{T - S}{2}$ e sia $m = \frac{S + T}{2}$, il punto medio tra $S$ e $T$. Esiste un $N_1$ tale che $|S_n - S| < \varepsilon$ per $n \ge N_1$, ed esiste un $N_2$ tale che $|S_n - T| < \varepsilon$ per $n \ge N_2$. Sia $n$ maggiore sia di $N_1$ sia di $N_2$. Allora $S_n < S + \varepsilon = m$ e $S_n > T - \varepsilon = m$. Nessun numero è insieme minore di $m$ e maggiore di $m$, quindi questo è impossibile.
:::

Le somme delle serie seguono le regole del Capitolo 6 per le somme finite.

::: proposition prop:inf-rules (Somme e fattori)
Sia $\sum_{k=1}^{\infty} a_k = A$ e $\sum_{k=1}^{\infty} b_k = B$, e sia $c$ un numero. Allora
$$ \sum_{k=1}^{\infty} (a_k + b_k) = A + B \quad \text{e} \quad \sum_{k=1}^{\infty} c\,a_k = cA. $$
:::

::: proof
Siano $S_n$ e $T_n$ le somme parziali delle due serie. Per la @prop:sig-add, le somme parziali di $\sum (a_k + b_k)$ sono $S_n + T_n$. Sia $\varepsilon > 0$. Scegliamo $N$ abbastanza grande perché $|S_n - A| < \frac\varepsilon2$ e $|T_n - B| < \frac\varepsilon2$ per ogni $n \ge N$. La distanza da $S_n + T_n$ ad $A + B$ è minore o uguale alla somma delle due distanze, quindi per $n \ge N$
$$ |(S_n + T_n) - (A + B)| \le |S_n - A| + |T_n - B| < \frac\varepsilon2 + \frac\varepsilon2 = \varepsilon. $$
Per la @prop:sig-factor, le somme parziali di $\sum c\,a_k$ sono $c S_n$. Se $c = 0$, sono tutte 0. Se $c \ne 0$, scegliamo $N$ tale che $|S_n - A| < \frac{\varepsilon}{|c|}$ per $n \ge N$. Allora $|cS_n - cA| = |c| \cdot |S_n - A| < \varepsilon$.
:::

Per esempio, $\frac32 + \frac34 + \frac38 + \dots = 3 \cdot 1 = 3$, e
$$ \sum_{k=1}^{\infty} \left(\frac1{2^k} + \frac1{k(k + 1)}\right) = 1 + 1 = 2. $$

::: pitfall pit:inf-reach (La somma non è una somma parziale)
Tom dice: «$0.999\dots$ è un po' meno di 1. I numeri $0.9$, $0.99$, $0.999$ e tutti gli altri sono minori di 1.» Ogni somma parziale è minore di 1, ma la somma non è una delle somme parziali. La somma è il numero a cui le somme parziali si avvicinano. Per il @thm:gsm-sum, le somme parziali di $0.9 + 0.09 + 0.009 + \dots$ sono $1 - \frac1{10^n}$, e si avvicinano a 1. Quindi $0.999\dots = 1$. Puoi anche moltiplicare $0.333\dots = \frac13$ per 3 usando la @prop:inf-rules.
:::

::: check chk:inf-partial-sums
1. Scrivi le prime quattro somme parziali di $\sum_{k=1}^{\infty} \frac{1}{k(k + 1)}$ come frazioni.
2. Per la serie $\sum_{k=1}^{\infty} \frac{1}{k(k + 1)}$ e la tolleranza $\varepsilon = 0.001$, trova il più piccolo $N$ che funziona nella @def:inf-sum.
3. Usa la @prop:inf-rules per trovare la somma di $\frac52 + \frac54 + \frac58 + \dots$
4. Scrivi $0.777\dots$ come serie. Trova una formula per le sue somme parziali con il @thm:gsm-sum, e trova la sua somma.
:::
