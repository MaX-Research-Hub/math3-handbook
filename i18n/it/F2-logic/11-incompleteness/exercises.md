---
title: Esercizi
source: content/F2-logic/11-incompleteness/exercises.md
source_hash: "0176a7a6"
translator: agent
reviewed_by: ""
---

::: exercise exr:inc-code {level=1}
1. Scrivi le stringhe ufficiali delle formule $\forall x \, (x = x)$, $0 < S(0)$ e $(\bot \to \bot)$, e i loro numeri di Gödel come prodotti di potenze di primi.
2. Quale formula ha il numero di Gödel $2^3 \cdot 3^{10} \cdot 5^{13} \cdot 7^{13}$?
:::

::: exercise exr:inc-decode {level=1}
Per ciascun numero, stabilisci se è il codice di una successione, se è il numero di Gödel di una stringa di simboli e se è il numero di Gödel di una formula. Indica la formula quando esiste.

1. $72$
2. $100$
3. $108$
4. $2 \cdot 3$
5. $2^{10} \cdot 3^{18} \cdot 5^{13}$
:::

::: exercise exr:inc-beta-values {level=1}
1. Calcola $\beta(1000, 3, i)$ per $i = 0, 1, 2, 3$.
2. Verifica che $\beta(763\,101, 6, i)$ vale $3, 1, 4, 1, 5$ per $i = 0, \dots, 4$.
3. Dimostra che $\beta(c, 0, i) = 0$ per ogni $c$ e $i$.
:::

::: exercise exr:inc-injective {level=2}
Modifica la @def:inc-godel-number e usa l'esponente $a_i$ al posto di $a_i + 1$.

1. Dimostra che le successioni $(1)$ e $(1, 0)$ hanno allora lo stesso codice.
2. Dimostra che il nuovo codice è ancora iniettivo sulle successioni i cui elementi sono tutti almeno $1$, e quindi sulle stringhe di simboli.
3. Dimostra che è iniettivo sulle successioni il cui ultimo elemento non è $0$. I codici delle derivazioni determinano ancora le derivazioni?
:::

::: exercise exr:inc-find-beta {level=2}
1. Esegui a mano l'@alg:inc-beta sulla successione $2, 0, 1$. Indica $s$, $d$, i moduli e i valori di $t$, $c$ e $M$ dopo ogni passo.
2. Il risultato è il più piccolo $c$ tale che $\beta(c, d, i) = 2, 0, 1$ per questo $d$?
:::

::: exercise exr:inc-double {level=2}
1. Dimostra che la formula $y = x + x$ rappresenta la funzione $n \mapsto 2n$ in $\mathsf{Q}$.
2. Dimostra che la formula $x_1 < x_2$ rappresenta l'insieme $\{ (n, m) : n < m \}$ in $\mathsf{Q}$.
3. I numeri di Fibonacci sono $F_0 = 0$, $F_1 = 1$ e $F_{i + 2} = F_i + F_{i + 1}$. Scrivi una formula nello stile della @sec:inc-beta che definisce l'insieme $\{ (x, y) : y = F_x \}$ in $\mathfrak{N}$.
:::

::: exercise exr:inc-formula-codes {level=2}
Descrivi programmi che decidono l'appartenenza a ciascun insieme, e indica dove usano la @prop:inc-coding-injective.

1. L'insieme dei numeri di Gödel delle formule.
2. L'insieme dei numeri di Gödel degli enunciati.
3. L'insieme dei numeri di Gödel degli assiomi di $\mathsf{Q}$.
:::

::: exercise exr:inc-con-pa {level=2}
Sia $T = \mathsf{PA} \cup \{\neg \mathrm{Con}_{\mathsf{PA}}\}$.

1. Dimostra che $T$ è coerente.
2. Dimostra che $T$ non è $\omega$-coerente.
3. $T$ è vera in $\mathfrak{N}$? Che cosa dice questo riguardo al punto 2 del @thm:inc-first?
:::

::: exercise exr:inc-compute {level=2 compute=true}
Usa il pacchetto examples/F2/godel.

1. Calcola il numero di Gödel dell'assioma Q1, $\forall x \, \neg (S(x) = 0)$. Quante cifre decimali ha? Decodificalo di nuovo.
2. Calcola $\mathrm{num}(n)$ per $n = 0, \dots, 5$, e il numero di cifre di ciascuno.
3. Esegui l'@alg:inc-beta su $3, 1, 4, 1, 5$, e confronta il suo $c$ con il $c = 763\,101$ della @fig:inc-beta.
:::

::: exercise exr:inc-beta-lcm {level=3}
1. Mostra che la dimostrazione del @thm:inc-beta funziona anche con $d$ uguale al minimo comune multiplo di $1, 2, \dots, s$ al posto di $s!$.
2. Dimostra che $d = s$ non funziona sempre: per la successione $1, 0, 0, 0$, con $s = 3$, nessun $c$ soddisfa $\beta(c, 3, i) = 1, 0, 0, 0$.
:::

::: exercise exr:inc-diagonal-parameters {level=3}
Dimostra il lemma diagonale con parametri: per ogni formula $\psi(y, z_1, \dots, z_j)$ esiste una formula $\chi(z_1, \dots, z_j)$ tale che
$$ \mathsf{Q} \vdash \chi \leftrightarrow \psi(\overline{\ulcorner \chi \urcorner}, z_1, \dots, z_j) . $$
Definisci la funzione $\mathrm{diag}$ per le formule con variabili libere $x, z_1, \dots, z_j$, e segui la dimostrazione del @thm:inc-diagonal.
:::

::: exercise exr:inc-tarski-models {level=3}
1. Sia $\mathfrak{M}$ un modello di $\mathsf{Q}$. Dimostra che non esiste una formula $\mathrm{True}(y)$ tale che per ogni enunciato $\sigma$, $\mathfrak{M} \models \mathrm{True}(\overline{\ulcorner \sigma \urcorner})$ se e solo se $\mathfrak{M} \models \sigma$.
2. Concludi che nessuna formula $\mathrm{True}(y)$ soddisfa $\mathsf{Q} \vdash \mathrm{True}(\overline{\ulcorner \sigma \urcorner}) \leftrightarrow \sigma$ per ogni enunciato $\sigma$.
:::

::: exercise exr:inc-th-not-listable {level=3}
1. Dimostra che nessun programma elenca gli enunciati di $\operatorname{Th}(\mathfrak{N})$. Usa il fatto che la teoria è completa, la @prop:inc-representability e il @thm:inc-tarski.
2. Dimostra che un programma elenca gli enunciati $\Sigma_1$ veri di $\mathcal{L}_A$.
:::

::: exercise exr:inc-rosser {level=3}
Sia $z \leq x$ l'abbreviazione di $\exists v \, (v + z = x)$.

1. Dimostra per induzione su $n$ che per ogni $n \in \mathbb{N}$, $\mathsf{Q} \vdash \forall z \, (z \leq \bar{n} \to z = \bar{0} \vee \dots \vee z = \bar{n})$ e $\mathsf{Q} \vdash \forall x \, (x = \bar{0} \vee \dots \vee x = \bar{n} \vee \bar{n} \leq x)$.
2. Dimostra il @cor:inc-rosser.
:::

::: exercise exr:inc-godel-paper {level=4 source=godel1931}
Leggi la Sezione 2 di [@godel1931]. Confronta il suo codice dei simboli e delle successioni con la @def:inc-godel-number, e descrivi come arriva alla relazione «$x$ è una formula dimostrabile» attraverso una catena di definizioni.
:::

::: exercise exr:inc-smith {level=4 source=smith2013}
Leggi il trattamento delle condizioni di derivabilità in [@smith2013]. Spiega perché D1 vale per $\mathsf{Q}$, mentre la dimostrazione di D3 richiede gli assiomi di induzione di $\mathsf{PA}$.
:::
