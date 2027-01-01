---
title: Il lemma di Johnson e Lindenstrauss
source: content/C5-data-analysis/10-random-projections/04-jll-lemma.md
source_hash: "b16b4034"
translator: agent
reviewed_by: ""
---

La stima dell'@eq:jll-one-vector vale per un singolo vettore fissato. Un insieme di $n$ punti ha $n(n - 1)/2$ differenze, e la disuguaglianza di Boole le controlla tutte, poiché la coda decresce esponenzialmente in $k$.

## Il lemma

::: theorem thm:jll-lemma (Johnson e Lindenstrauss) {lean="none: the proof rests on the tail bound thm:jll-chi-squared, and Mathlib has no chi-squared law"}
Sia $0 < \varepsilon < 1$ e $n \ge 2$, siano $x_1, \dots, x_n \in \mathbb{R}^d$, e sia $k$ un intero tale che
$$ k \ge \frac{4 \ln n}{\varepsilon^2/2 - \varepsilon^3/3} . $$ {#eq:jll-bound}
Sia $f$ una proiezione casuale gaussiana con $k$ righe. Allora con probabilità almeno $1/n$, l'applicazione $f$ soddisfa l'@eq:jll-keep per tutti gli $i$ e $j$. In particolare, esiste un'applicazione lineare da $\mathbb{R}^d$ a $\mathbb{R}^k$ che conserva tutte le distanze al quadrato degli $n$ punti entro i fattori $1 - \varepsilon$ e $1 + \varepsilon$.
:::

::: proof
Prendi una coppia $i < j$. Se $x_i = x_j$, entrambi i membri dell'@eq:jll-keep sono 0, e la coppia non può fallire. Altrimenti sia $v = x_i - x_j \ne 0$. Poiché $f$ è lineare, $f(x_i) - f(x_j) = f(v)$. Per l'@eq:jll-one-vector e l'@eq:jll-bound, la coppia fallisce con probabilità al più
$$ 2 e^{-k (\varepsilon^2/2 - \varepsilon^3/3)/2} \le 2 e^{-2 \ln n} = \frac{2}{n^2} . $$
Ci sono $n(n - 1)/2$ coppie. Per la disuguaglianza di Boole (@thm:union-bound), la probabilità che almeno una coppia fallisca è al più
$$ \frac{n(n - 1)}{2} \cdot \frac{2}{n^2} = 1 - \frac{1}{n} . $$
Quindi la condizione vale per tutte le coppie con probabilità almeno $1/n$. Questa probabilità è positiva, quindi esiste un valore di $G$ che fornisce un'applicazione con la proprietà richiesta.
:::

Questo è il **lemma di Johnson-Lindenstrauss**. W. Johnson e J. Lindenstrauss lo dimostrarono nel 1984 per una proiezione su un sottospazio casuale [@johnson1984]. S. Dasgupta e A. Gupta trovarono la costante dell'@eq:jll-bound per tale proiezione [@dasgupta2003], e la dimostrazione gaussiana qui riportata dà la stessa costante. La dimensione $d$ non compare nell'@eq:jll-bound.

## Il numero di righe

Per le bitmap, $n = 1797$. Con $\varepsilon = 0.5$ il denominatore dell'@eq:jll-bound è $\frac18 - \frac1{24} = \frac1{12}$, e il secondo membro è $48 \ln 1797 = 359.706$, quindi 360 righe bastano. Con $\varepsilon = 1$ il secondo membro è 179.853, quindi per $k \le 179$ il lemma non dà nulla. Risolvendo l'@eq:jll-bound rispetto a $\varepsilon$ si ottiene la curva tratteggiata della @fig:jll-distortion, con $\varepsilon = 0.4997$ per $k = 360$ e $0.4664$ per $k = 400$.

Il numero di righe cresce come $\ln n$ e come $\varepsilon^{-2}$. Per $n = 10^6$ e $\varepsilon = 0.1$, l'@eq:jll-bound richiede 11842 righe. Quindi il lemma è utile quando $d$ è molto maggiore di $\varepsilon^{-2} \ln n$, ma non per i 64 conteggi del Capitolo 1.

## La probabilità di successo

Il lemma promette la probabilità $1/n$, che vale $1/1797$ per le bitmap. Per alzarla, estrai di nuovo e controlla ogni estrazione con tutte le distanze proiettate: $T$ estrazioni indipendenti falliscono tutte con probabilità al più $(1 - 1/n)^T \le e^{-T/n}$. Anche più righe la alzano (@exr:jll-beta). In pratica una sola estrazione di solito basta, come nella @fig:jll-distortion.

## Nessuna applicazione può fare molto meglio

Un'applicazione che osserva i punti e non è necessariamente lineare potrebbe usare meno righe? K. Larsen e J. Nelson hanno dimostrato che non è possibile, a meno di un fattore costante [@larsen2017].

::: proposition prop:jll-lower-bound (Larsen e Nelson) {lean="none: the proof of Larsen and Nelson is an encoding argument over a large family of point sets, and Mathlib has no lower bounds of this kind for embeddings"}
Esiste una costante $c > 0$ con la seguente proprietà. Siano $n, d \ge 2$ interi, e sia $\min\{n, d\}^{-0.4999} < \varepsilon < 1$. Allora esiste un insieme di $n$ punti in $\mathbb{R}^d$ con la proprietà che ogni applicazione $f$ dall'insieme a $\mathbb{R}^m$ che soddisfa l'@eq:jll-keep ha $m \ge c \, \varepsilon^{-2} \ln n$.
:::

## Applicazioni più veloci

Un'applicazione gaussiana richiede $kd$ moltiplicazioni per ogni punto, e i segni sparsi della @prop:jll-signs ne richiedono un terzo. La trasformazione veloce di N. Ailon e B. Chazelle moltiplica $x$ per segni casuali, poi per una matrice di Hadamard in circa $d \log_2 d$ operazioni, e infine per una matrice aleatoria sparsa [@ailon2009]. I primi due passaggi distribuiscono la lunghezza di $x$ su tutte le sue coordinate, e dopo questo una matrice sparsa è sufficiente.

::: check chk:jll-lemma
1. Perché le coppie con $x_i = x_j$ non contano nella disuguaglianza di Boole? Dove la dimostrazione usa che $f$ è lineare?
2. Se $n$ diventa $n^2$, come cambia il secondo membro dell'@eq:jll-bound? E se $\varepsilon$ passa da 0.5 a 0.25?
3. Per quali $n$ il lemma con $\varepsilon = 0.5$ dà meno righe di $d = 1024$?
:::
