---
title: Esercizi
source: content/P1-probability/01-probability-spaces/exercises.md
source_hash: "e551fd61"
translator: agent
reviewed_by: ""
---

::: exercise exr:ps-axioms-compute {level=1}
Siano $A$ e $B$ eventi con $\mathbb{P}(A) = 0.5$, $\mathbb{P}(B) = 0.4$ e $\mathbb{P}(A \cap B) = 0.1$. Usa il @thm:probability-properties per trovare

1. $\mathbb{P}(A \cup B)$;
2. $\mathbb{P}(A^c \cap B^c)$, la probabilità che nessuno dei due eventi si verifichi;
3. $\mathbb{P}(A \setminus B)$;
4. la probabilità che si verifichi esattamente uno tra $A$ e $B$.
:::

::: exercise exr:ps-sigma-check {level=1}
Sia $\Omega = \{1, 2, 3, 4\}$. Quali di queste famiglie sono σ-algebre su $\Omega$? Per ogni famiglia che non lo è, indica una condizione della @def:sigma-algebra che non è soddisfatta.

1. $\{\varnothing, \{1, 2\}, \{3, 4\}, \Omega\}$.
2. $\{\varnothing, \{1\}, \{2, 3, 4\}, \{1, 2\}, \Omega\}$.
3. $\{\varnothing, \{1\}, \{2\}, \{1, 2\}, \{3, 4\}, \{1, 3, 4\}, \{2, 3, 4\}, \Omega\}$.
4. $\{\{1\}, \{2, 3, 4\}, \Omega\}$.
:::

::: exercise exr:ps-impossible-values {level=1}
Dimostra che non esiste nessuno spazio di probabilità con eventi $A$ e $B$ che assumano i valori dati.

1. $\mathbb{P}(A) = 0.6$, $\mathbb{P}(B) = 0.7$ e $\mathbb{P}(A \cap B) = 0.2$.
2. $\mathbb{P}(A) = 0.3$ e $\mathbb{P}(A \cap B) = 0.4$.
3. $\mathbb{P}(A) = 0.5$, $\mathbb{P}(B) = 0.2$ e $\mathbb{P}(A \cup B) = 0.4$.
:::

::: exercise exr:ps-dice-events {level=1}
Lancia un dado rosso e uno blu, con i 36 esiti della @fig:ps-sample-space equiprobabili. Scrivi ogni evento come insieme, oppure conta i suoi esiti, e trova la sua probabilità.

1. Il più grande dei due numeri è 4.
2. Il prodotto dei due numeri è pari.
3. La somma è almeno 10.
4. I due numeri differiscono di esattamente 1.
:::

::: exercise exr:ps-discrete-weights {level=1}
Su $\Omega = \{1, 2, 3, \ldots\}$ sia $p(n) = c \cdot 4^{-n}$.

1. Trova la costante $c$ che rende $p$ una funzione di massa.
2. Trova la probabilità che l'esito sia dispari.
3. Trova la probabilità che l'esito sia almeno 3.
:::

::: exercise exr:ps-union-bound-use {level=2}
Una serie di test comprende 20 test. Ogni test dà un falso allarme con probabilità $0.002$, e i test possono dipendere l'uno dall'altro in modo qualsiasi.

1. Trova una maggiorazione della probabilità di almeno un falso allarme.
2. Dimostra che per tutti gli eventi $A_1, \ldots, A_n$,
$$ \mathbb{P}(A_1 \cap \cdots \cap A_n) \ge 1 - \sum_{k=1}^{n} \mathbb{P}(A_k^c) . $$
3. Usa la parte 2 per dare una minorazione della probabilità che tutti e 20 i test siano superati.
:::

::: exercise exr:ps-first-head-even {level=2}
Una moneta mostra testa con probabilità $p \in (0, 1)$ a ogni lancio, e i lanci sono indipendenti, quindi la prima testa esce al lancio $n$ con probabilità $(1 - p)^{n-1} p$.

1. Dimostra che la prima testa esce a un lancio di posto pari con probabilità $\frac{1 - p}{2 - p}$.
2. Verifica che questo dà $\frac13$ per una moneta equilibrata, e che è minore di $\frac12$ per ogni $p$. Spiega a parole il secondo fatto.
3. Trova la probabilità che la prima testa esca a un lancio di posto divisibile per 3.
:::

::: exercise exr:ps-two-sided-bound {level=2}
Siano $A$, $B$ e $C$ eventi. Poni $S_1 = \mathbb{P}(A) + \mathbb{P}(B) + \mathbb{P}(C)$ e $S_2 = \mathbb{P}(A \cap B) + \mathbb{P}(A \cap C) + \mathbb{P}(B \cap C)$. Dimostra che
$$ S_1 - S_2 \le \mathbb{P}(A \cup B \cup C) \le S_1 . $$
Puoi usare la formula per tre eventi della @sec:ps-rules. Quando le due maggiorazioni sono vicine?
:::

::: exercise exr:ps-uniform-events {level=2}
Un punto $x$ è uniforme in $[0, 1]$. Trova la probabilità di ogni evento.

1. $x^2 < \frac12$.
2. Le prime due cifre decimali di $x$ sono uguali.
3. $\sin(\pi x) > \frac12$.
4. $x$ appartiene a uno degli intervalli $[\frac{1}{2k + 1}, \frac{1}{2k}]$ per $k = 1, 2, 3, \ldots$. Usa che $1 - \frac12 + \frac13 - \frac14 + \cdots = \ln 2$.
:::

::: exercise exr:ps-inclusion-exclusion-three {level=2}
1. Dimostra la formula per $\mathbb{P}(A \cup B \cup C)$ della @sec:ps-rules a partire dalla parte 4 del @thm:probability-properties.
2. Scegli a caso, in modo uniforme, un numero di $\{1, 2, \ldots, 1000\}$. Trova la probabilità che sia divisibile per 2, per 3 o per 5.
:::

::: exercise exr:ps-lean-union-bound {level=2 lean=true}
In Mathlib uno spazio di probabilità è un tipo `Ω` con una `MeasurableSpace` e una misura `P` con `IsProbabilityMeasure P`. La disuguaglianza di Boole per una successione di insiemi è il teorema `MeasureTheory.measure_iUnion_le`. Completa la dimostrazione.

```lean
open MeasureTheory

example {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) [IsProbabilityMeasure P]
    (A : ℕ → Set Ω) : P (⋃ n, A n) ≤ ∑' n, P (A n) := by
  sorry
```

Qui `⋃ n, A n` è l'unione della successione, e `∑' n` è la somma di una serie. Confronta l'enunciato con il @thm:union-bound. Quale ipotesi del teorema non serve nell'enunciato di Lean?
:::

::: lean exr:ps-lean-union-bound
:::

::: exercise exr:ps-buffon-simulation {level=2 compute=true}
Usa il pacchetto Go `examples/P1/buffon` della @sec:ps-uniform-interval, oppure scrivi il tuo programma dopo l'@alg:buffon.

1. Dalla tabella della @sec:ps-uniform-interval, calcola l'errore di ogni stima di $\pi$. L'errore si riduce di un fattore 10 quando $n$ cresce di un fattore 10?
2. Esegui la simulazione con $\ell = d = 1$ per $n = 10^6$ aghi e semi diversi. Confronta la frazione di attraversamenti con $\frac{2}{\pi}$.
3. Modifica il programma in modo che $\sin\theta$ sia uniforme in $[0, 1]$, come nel @pit:ps-uniform-which. Verifica che la frazione di attraversamenti tenda a $\frac{\ell}{2d}$.
:::

::: exercise exr:ps-continuity-full {level=3}
Sia $\mathcal{F}$ una σ-algebra su $\Omega$, e sia $\mathbb{P} : \mathcal{F} \to [0, 1]$ tale che $\mathbb{P}(\Omega) = 1$ e $\mathbb{P}(A \cup B) = \mathbb{P}(A) + \mathbb{P}(B)$ per $A$ e $B$ disgiunti.

1. Supponi che $\mathbb{P}(A_n) \to \mathbb{P}(A)$ per ogni successione crescente di eventi con unione $A$. Dimostra che $\mathbb{P}$ è numerabilmente additiva.
2. Supponi invece che $\mathbb{P}(A_n) \to 0$ per ogni successione decrescente di eventi con $\bigcap_n A_n = \varnothing$. Dimostra che $\mathbb{P}$ è numerabilmente additiva.

Insieme al @thm:continuity-of-probability, questo mostra che l'additività numerabile equivale alla continuità.
:::

::: exercise exr:ps-generated-partition {level=3}
Sia $\Omega$ un insieme e sia $C_1, \ldots, C_k$ una partizione di $\Omega$ in $k$ insiemi non vuoti.

1. Dimostra che $\sigma(\{C_1, \ldots, C_k\})$ è la famiglia di tutte le unioni di alcuni degli insiemi $C_i$, e che ha esattamente $2^k$ elementi.
2. Dimostra che ogni σ-algebra finita su $\Omega$ si ottiene in questo modo. Quindi il numero di elementi di una σ-algebra finita è una potenza di 2.
:::

::: exercise exr:ps-countable-null {level=3}
Sia $\mathbb{P}$ la probabilità uniforme su $[0, 1]$.

1. Sia $C = \{x_1, x_2, \ldots\} \subseteq [0, 1]$ un insieme numerabile e sia $\varepsilon > 0$. Copri $x_k$ con un intervallo di lunghezza $\varepsilon 2^{-k}$, e usa la disuguaglianza di Boole per dimostrare che $\mathbb{P}(C) \le \varepsilon$. Questo dimostra che $\mathbb{P}(C) = 0$ senza conoscere il valore di $\mathbb{P}$ sui punti.
2. Rimuovi il terzo aperto centrale $(\frac13, \frac23)$ da $[0, 1]$, poi i terzi aperti centrali dei due pezzi rimasti, e così via. Sia $K$ l'insieme dei punti che non vengono mai rimossi. Dimostra che $K$ è un boreliano e che $\mathbb{P}(K) = 0$.
3. Dimostra che $K$ non è numerabile. Quindi un insieme di probabilità 0 non è per forza numerabile.
:::

::: exercise exr:ps-atoms-countable {level=3}
Sia $(\Omega, \mathcal{F}, \mathbb{P})$ uno spazio di probabilità in cui ogni insieme $\{\omega\}$ è un evento. Dimostra che l'insieme degli esiti $\omega$ con $\mathbb{P}(\{\omega\}) > 0$ è numerabile. Concludi che il modello del dardo della @sec:ps-beyond-finite non può essere uno spazio di probabilità discreto per nessuna scelta di pesi.
:::

::: exercise exr:ps-buffon {level=4 source=buffon1777}
Questo è il problema di Buffon, del 1777. Su un pavimento ci sono linee parallele a distanza $d$ l'una dall'altra, e un ago di lunghezza $\ell \le d$ cade a caso, nel modello della @sec:ps-uniform-interval.

1. Spiega perché l'ago attraversa una linea esattamente quando $x \le \frac{\ell}{2} \sin\theta$, dove $x$ è la distanza dal centro alla linea più vicina e $\theta$ è l'angolo acuto con le linee. Perché la condizione $\ell \le d$ garantisce che l'ago attraversi al più una linea, tranne con probabilità 0?
2. Dimostra che la probabilità di un attraversamento è $\frac{2\ell}{\pi d}$.
3. In $n$ lanci si ottengono $h$ attraversamenti. Spiega come $h$ dà una stima di $\pi$ e che cosa succede quando $h = 0$.
4. Ora supponi che $\ell > d$. Trova la probabilità di un attraversamento. Verifica che la tua risposta tenda a 1 per $\ell / d \to \infty$.
:::

## Parliamone

- Spiega a qualcuno perché ogni singolo punto del bersaglio ha probabilità 0, eppure il dardo cade da qualche parte. Usa la @fig:ps-dart.
- Discuti con un compagno: «probabilità 0» è la stessa cosa di «impossibile»? Trova un esempio dalla vita quotidiana in cui la distinzione conta.
- Gli assiomi di Kolmogorov non dicono niente sul significato della probabilità. La probabilità è una frequenza, un grado di fiducia o qualcos'altro? Raccogli argomenti a favore di ogni visione.
- Molti dicono «scegli un numero intero a caso». Spiega a un gruppo perché questa frase non ha senso senza altre informazioni, con l'argomento della @sec:ps-discrete.
- Piccolo progetto: lancia un bastoncino su un pavimento con linee parallele, come le assi di un parquet, 100 volte. Conta gli attraversamenti, calcola la tua stima di $\pi$, e mostra i tuoi dati e la formula agli altri.
