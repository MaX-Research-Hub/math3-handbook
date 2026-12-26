---
title: Esercizi
source: content/A2-advanced-linear-algebra/01-vector-spaces/exercises.md
source_hash: "7ff128cb"
translator: agent
reviewed_by: ""
---

::: exercise exr:fld-arithmetic {level=1}
1. In $\mathbb{F}_5$, calcola $3 + 4$, $3 \cdot 4$, $3 - 4$ e $2^{-1}$, e risolvi $3x + 4 = 1$.
2. Scrivi gli inversi di $1, \dots, 6$ in $\mathbb{F}_7$.
3. Calcola $2^6$ e $3^6$ in $\mathbb{F}_7$.
:::

::: exercise exr:fld-solve-f5 {level=1}
1. Risolvi $x + y + z = 0$, $x + 2y + 3z = 1$, $x + 3y + 4z = 2$ su $\mathbb{F}_5$.
2. Trova tutte le soluzioni di $x + y + z = 1$, $x + 2y = 0$ su $\mathbb{F}_3$. Quante sono?
3. Risolvi $2x + 3y = 1$, $4x + y = 3$ su $\mathbb{Q}$, su $\mathbb{F}_5$ e su $\mathbb{F}_7$.
:::

::: exercise exr:fld-plane-design {level=1}
Sia $q$ il numero di elementi di un campo finito $F$ e considera il piano $F^2$.

1. Dimostra che ogni retta ha $q$ punti.
2. Dimostra che per ogni punto passano $q + 1$ rette.
3. Ogni coppia di punti sta su esattamente una retta. Verifica questa relazione per $q = 3$: il numero di coppie di punti è uguale al numero di rette moltiplicato per il numero di coppie su ciascuna retta.
:::

::: exercise exr:fld-euclid-inverses {level=2}
1. Esegui a mano l'@alg:fld-inverse-mod-p per trovare l'inverso di 17 modulo 101. Scrivi i resti e i coefficienti $s$ a ogni passo.
2. Trova l'inverso di 7 in $\mathbb{F}_{31}$.
3. Dimostra che il ciclo dell'@alg:fld-inverse-mod-p mantiene vera la relazione $r_i \equiv s_i a \pmod n$ a ogni passo.
:::

::: exercise exr:fld-dim-hom {level=2}
1. Trova $\dim \operatorname{Hom}(\mathbb{R}^2, \mathcal{P}_3)$ e $\dim \operatorname{End}(\mathbb{R}^{2 \times 2})$.
2. Quante applicazioni lineari ci sono da $\mathbb{F}_2^2$ a $\mathbb{F}_2^3$?
3. Dei 16 operatori su $\mathbb{F}_2^2$, quanti sono invertibili? Conta gli operatori invertibili su $\mathbb{F}_q^2$ in generale.
:::

::: exercise exr:fld-q-sqrt2-field {level=2}
1. Trova l'inverso di $3 + \sqrt{2}$ in $\mathbb{Q}(\sqrt{2})$.
2. Dimostra che $1$, $\sqrt{2}$ è una base di $\mathbb{Q}(\sqrt{2})$ su $\mathbb{Q}$.
3. Sia $c = \sqrt[3]{2}$. Dimostra che l'insieme dei numeri $a + bc$ con $a$, $b$ razionali non è chiuso rispetto alla moltiplicazione: mostra che $c^2$ non è di questa forma. Puoi usare il fatto che $c$ è irrazionale.
:::

::: exercise exr:fld-rank-mod-p {level=2}
Sia $A = \begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 10 \end{bmatrix}$.

1. Calcola $\det A$ e il rango di $A$ su $\mathbb{Q}$.
2. Per quali primi $p$ il rango di $A$ su $\mathbb{F}_p$ è minore? Trova quel rango.
3. Spiega perché il rango di una matrice a coefficienti interi su $\mathbb{F}_p$ non è mai maggiore del suo rango su $\mathbb{Q}$.
:::

::: exercise exr:fld-gaussian-binomial {level=3}
Indica con $\binom{n}{k}_q$ il numero dell'@eq:fld-gaussian-binomial.

1. Dimostra che $\binom{n}{k}_q = \binom{n}{n - k}_q$ a partire dalla formula.
2. Sia $H$ il sottospazio $x_n = 0$ di $\mathbb{F}_q^n$. Conta i sottospazi $W$ di dimensione $k$ secondo che valga $W \subseteq H$, e dimostra che $\binom{n}{k}_q = \binom{n - 1}{k}_q + q^{n - k}\binom{n - 1}{k - 1}_q$.
3. Trova il numero totale dei sottospazi di $\mathbb{F}_2^3$, di tutte le dimensioni.
:::

::: exercise exr:fld-r-over-q {level=3}
1. Dimostra che $1$, $\sqrt{2}$, $\sqrt{3}$ sono linearmente indipendenti su $\mathbb{Q}$.
2. Dimostra che $\ln 2$ e $\ln 3$ sono linearmente indipendenti su $\mathbb{Q}$.
3. Dimostra che i numeri $\ln p$, al variare di $p$ primo, formano una famiglia linearmente indipendente su $\mathbb{Q}$, e concludi di nuovo che $\mathbb{R}$ ha dimensione infinita su $\mathbb{Q}$.
:::

::: exercise exr:fld-four-elements {level=3}
Sia $\mathbb{F}_4 = \{0, 1, a, a + 1\}$, dove gli elementi si sommano come vettori su $\mathbb{F}_2$ con base $1$, $a$, e si moltiplicano secondo le regole abituali con $a^2 = a + 1$.

1. Scrivi la tavola moltiplicativa e trova l'inverso di ogni elemento non nullo.
2. Spiega perché $\mathbb{Z}/4\mathbb{Z}$ non è un campo, benché anch'esso abbia 4 elementi.
3. Usa la legge della torre per dimostrare che un campo con 8 elementi non contiene un campo con 4 elementi, e che un campo con 16 elementi non contiene un campo con 8 elementi.
:::

::: exercise exr:fld-complements {level=3}
1. Sia $U$ un sottospazio di $V$. Usa il @thm:fld-basis-exists per dimostrare che $U$ ammette un complemento $W$ tale che $V = U \oplus W$.
2. Dimostra che una retta per l'origine in $\mathbb{R}^2$ ha infiniti complementi.
3. Quanti complementi ha una retta per l'origine in $\mathbb{F}_2^2$? E in $\mathbb{F}_q^2$?
:::

::: exercise exr:fld-hamel-cauchy {level=4 source=hamel1905}
Una funzione $f \colon \mathbb{R} \to \mathbb{R}$ è additiva se $f(x + y) = f(x) + f(y)$ per ogni $x$, $y$.

1. Dimostra che una funzione additiva $f$ soddisfa $f(qx) = qf(x)$ per ogni $q$ razionale, e quindi è $\mathbb{Q}$-lineare.
2. Dimostra che una funzione additiva continua è della forma $f(x) = cx$ con $c = f(1)$.
3. Sia $(h_i)_{i \in I}$ una base di Hamel con $h_1 = 1$, e sia $f$ l'applicazione $\mathbb{Q}$-lineare definita da $f(h_1) = 1$ e $f(h_i) = 0$ per $i \neq 1$. Dimostra che $f$ è additiva e non continua.
4. Dimostra che una funzione additiva continua in un punto è continua ovunque. Concludi che la funzione $f$ del punto 3 non è continua in nessun punto.
:::

::: exercise exr:fld-dehn {level=4 source=aigner2018}
Il terzo problema di Hilbert chiede se un tetraedro regolare possa essere sezionato in un numero finito di pezzi poliedrici che, ricomposti, formino un cubo con lo stesso volume. Max Dehn dimostrò nel 1900 che la risposta è no. Prendi come dati due fatti. Primo, l'angolo diedro $\theta = \arccos(1/3)$ del tetraedro regolare non è un multiplo razionale di $\pi$. Secondo, sia $f \colon \mathbb{R} \to \mathbb{Q}$ un'applicazione $\mathbb{Q}$-lineare con $f(\pi) = 0$, e sia $D_f(P) = \sum_e \ell(e) f(\theta_e)$, dove la somma è estesa agli spigoli $e$ di $P$ con lunghezza $\ell(e)$ e angolo diedro $\theta_e$. Allora $D_f$ è lo stesso per due poliedri sezionabili negli stessi pezzi [@aigner2018, Capitolo 10].

1. Dimostra che $\pi$ e $\theta$ sono linearmente indipendenti su $\mathbb{Q}$, e usa il @thm:fld-basis-exists e il @thm:fld-free-on-basis per trovare un'applicazione $\mathbb{Q}$-lineare $f$ con $f(\pi) = 0$ e $f(\theta) = 1$.
2. Calcola $D_f$ di un cubo.
3. Calcola $D_f$ del tetraedro regolare di spigolo 1 e concludi.
:::

::: exercise exr:fld-count-subspaces-f2 {level=2 compute=true}
Usa `CountSubspaces` e `GaussianBinomial` di `examples/A2/field` per calcolare il numero di sottospazi di ogni dimensione di $\mathbb{F}_2^n$ per $n = 1, \dots, 6$. Verifica che i due metodi diano lo stesso risultato e trova il numero totale di sottospazi di $\mathbb{F}_2^n$ per ogni $n$. Come cresce il tempo del metodo per forza bruta al crescere di $n$ per $k = n/2$?
:::

::: exercise exr:fld-lean-zmod5 {level=1 lean=true}
In Lean con Mathlib, `ZMod 5` è il campo $\mathbb{F}_5$, e la tattica `decide` verifica un enunciato sui suoi elementi, in numero finito, mediante calcolo. Dimostra con `decide` che $3 \cdot 2 = 1$ e $3 + 4 = 2$ in `ZMod 5`, che ogni elemento non nullo di `ZMod 5` ha un inverso, che esiste un elemento non nullo di `ZMod 4` che non ne ha, e che $a^5 = a$ per ogni $a$ in `ZMod 5`.
:::

::: lean exr:fld-lean-zmod5
:::
