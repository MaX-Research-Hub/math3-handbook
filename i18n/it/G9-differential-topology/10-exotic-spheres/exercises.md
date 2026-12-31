---
title: Esercizi
source: content/G9-differential-topology/10-exotic-spheres/exercises.md
source_hash: "48747ccb"
translator: agent
reviewed_by: ""
---

::: exercise exr:exot-zero-bundle {level=1}
Dimostra che $M_{0,0} \cong S^4 \times S^3$ e scrivi i suoi gruppi di omologia con il teorema di Künneth. Confrontali con la @prop:exot-homology-sphere. Quali altre $M_{h,j}$ hanno gli stessi gruppi di omologia?
:::

::: exercise exr:exot-seven-values {level=1}
Calcola $\ell(M_{h,1-h})$ per $h = 1, 2, \dots, 7$. Per quali di questi valori di $h$ il numero dimostra che la varietà è esotica?
:::

::: exercise exr:exot-chain-determinant {level=1}
Fai il plumbing di $m$ copie del fibrato in dischi di $TS^4$ lungo una catena con $m$ vertici. Dimostra che la matrice della forma di intersezione ha determinante $m + 1$. Qual è il gruppo $H_3$ del bordo?
:::

::: exercise exr:exot-standard-classes {level=1}
Dimostra che $28\mu(M_{h,1-h}) = 0$ esattamente quando $h$ è $0$, $1$, $8$ o $49$ modulo $56$. Trova il più piccolo $h > 1$ per cui $M_{h,1-h}$ è diffeomorfa a $S^7$.
:::

::: exercise exr:exot-mirror-bundle {level=2}
1. Dimostra che $(u, v) \mapsto (\bar{u}, v)$ nella prima carta si prolunga a un diffeomorfismo $M_{h,j} \to M_{-h,-j}$ che inverte l'orientazione. L'orientazione deriva dalle coordinate $u$ e $v$ della prima carta in tutte e due le varietà.
2. Fai lo stesso con $(u, v) \mapsto (u, \bar{v})$. Qual è l'immagine?
3. Concludi che $M_{h,1-h}$ e $M_{1-h,h}$ sono diffeomorfe conservando l'orientazione. Confronta con il numero $\ell$.
:::

::: exercise exr:exot-euler-number {level=2}
Sia $e = h + j > 0$ e siano $c_1, \dots, c_e$ numeri reali distinti. Poni
$$ v = s(u) = \frac{(\bar{u} - c_1) \cdots (\bar{u} - c_e)}{(1 + |u|^2)^{e/2}} . $$

1. Dimostra che $s$ si prolunga a una sezione liscia di $E_{h,j}$ su tutto $S^4$. Dimostra che non si annulla nel punto $u' = 0$.
2. Trova i suoi zeri e il segno di ogni zero. Dimostra che il numero di Eulero di $E_{h,j}$ è $\pm e$. Qual è il segno?
3. Trova una sezione per $e < 0$ e per $e = 0$.
:::

::: exercise exr:exot-tree-boundary {level=2}
Sia $W$ il plumbing di fibrati in dischi su $S^m$ lungo un albero, con fibrati vettoriali orientati arbitrari di rango $m$ nei vertici, $m \geq 3$. Dimostra con il teorema di van Kampen che $\partial W$ è semplicemente connesso. Non usare manici duali. Quale passo non funziona per $m = 2$? Dai un esempio.

*Suggerimento.* Taglia $\partial W$ lungo i prodotti $S^{m-1} \times S^{m-1}$ sopra i bordi dei dischi.
:::

::: exercise exr:exot-times-line {level=2}
Sia $\Sigma$ una sfera esotica di dimensione $7$. Dimostra che $\Sigma \times \mathbb{R}$ è omeomorfa ma non diffeomorfa a $S^7 \times \mathbb{R}$.

*Suggerimento.* Supponi che $F$ sia un diffeomorfismo. Considera il pezzo tra $F(\Sigma \times 0)$ e una sfera $S^7 \times a$ lontana.
:::

::: exercise exr:exot-codimension-one {level=2}
Sia $\Sigma$ una sfera di omotopia di dimensione $n \geq 5$. Dimostra che le seguenti condizioni sono equivalenti.

1. $\Sigma$ è diffeomorfa a $S^n$.
2. $\Sigma$ è il bordo di una varietà compatta semplicemente connessa con l'omologia di un punto.
3. $\Sigma$ è diffeomorfa a una sottovarietà di $S^{n+1}$.

Quindi nessuna sfera esotica di dimensione $n \geq 5$ è un'ipersuperficie in $\mathbb{R}^{n+1}$.
:::

::: exercise exr:exot-other-functions {level=3}
1. Sia $h + j = -1$. Dimostra senza usare l'@exr:exot-mirror-bundle che $f = \operatorname{Re}(v)/\sqrt{1 + |u|^2}$ è una funzione liscia su $M_{h,j}$. Usa la coordinata $u'' = v'u'$. Trova i suoi punti critici, i suoi valori critici e gli indici.
2. Sia $h + j = 1$. Dimostra che $g = \operatorname{Re}(v')/\sqrt{1 + |u'|^2}$ è anch'essa una funzione liscia su $M_{h,j}$ con esattamente due punti critici, e che tutti e due sono non degeneri. Dove si trovano?
:::

::: exercise exr:exot-e8-minors {level=3}
Sia $T_q$ l'albero con un vertice centrale e tre rami di lunghezze $1$, $2$ e $q$. Sia $A_q$ la sua matrice, con $2$ sulla diagonale e $1$ per ogni lato. Quindi $T_4$ è il grafo $E_8$.

1. Numera i vertici in modo che l'unico vertice del primo ramo sia l'ultimo. Dimostra che i minori principali di testa sono $2, 3, \dots, q + 4$ e infine $\det A_q = 5 - q$.
2. Concludi di nuovo che $E_8$ è definita positiva, quindi la sua segnatura è $8$.
3. Fai il plumbing di copie del fibrato in dischi di $TS^4$ lungo $T_6$. Dimostra che il bordo è una sfera di omotopia e calcola il suo numero $\ell$. Quale classe orientata in $\Theta_7$ è, per il @thm:exot-eells-kuiper?
:::

::: exercise exr:exot-seven-classes {level=3}
Usa solo $\ell$, somme connesse e uno dei fibrati di Milnor.

1. Dimostra che esistono almeno sette sfere di omotopia orientate di dimensione $7$ tali che due di esse non sono mai diffeomorfe conservando l'orientazione.
2. Dimostra che la varietà topologica $S^7$ ha almeno quattro strutture lisce tali che due delle quattro varietà non sono mai diffeomorfe.
:::

::: exercise exr:exot-minus-point {level=3}
Sia $\Sigma$ una sfera di omotopia di dimensione $n \geq 6$ e sia $p \in \Sigma$. Dimostra che $\Sigma \setminus \{p\}$ è diffeomorfa a $\mathbb{R}^n$. Quindi una sfera esotica di dimensione $7$ è $\mathbb{R}^7$ con un punto in più. Che cosa c'è di esotico allora?
:::

::: exercise exr:exot-mapping-class {level=3}
Sia $G$ il gruppo di tutti i diffeomorfismi di $S^6$ che conservano l'orientazione, a meno di isotopia.

1. Dimostra che $\varphi \mapsto [\Sigma_\varphi]$ è un'applicazione ben definita da $G$ a $\Theta_7$.
2. Dimostra che $\Sigma_\varphi \# \Sigma_\psi \cong \Sigma_{\psi\varphi}$. Quindi l'applicazione è un omomorfismo.
3. Dimostra che è suriettiva. Quali diffeomorfismi rappresentano il suo nucleo?

*Suggerimento per la parte 2.* Rimuovi il secondo disco di $\Sigma_\varphi$ e il primo disco di $\Sigma_\psi$.
:::

::: exercise exr:exot-brieskorn {level=4 source=brieskorn1966}
Dimostra che i link $\Sigma(6r - 1, 3, 2, 2, 2)$ dell'@eq:exot-brieskorn con $r = 1, \dots, 28$ sono sfere di omotopia e rappresentano i $28$ elementi di $\Theta_7$.
:::

::: exercise exr:exot-gromoll-meyer {level=4 source=gromollmeyer1974}
Sia $Sp(2)$ il gruppo di tutte le matrici quaternioniche $2 \times 2$ $A$ con $A\bar{A}^{T} = I$. Il gruppo $S^3$ agisce su di esso con
$$ q \cdot A = \begin{pmatrix} q & 0 \\ 0 & q \end{pmatrix} A \begin{pmatrix} \bar{q} & 0 \\ 0 & 1 \end{pmatrix} . $$
Dimostra che il quoziente è una sfera esotica di dimensione $7$ e che ammette una metrica la cui curvatura sezionale è ovunque non negativa.
:::

::: exercise exr:exot-boundary-orders {level=2 compute=true}
Prolunga la tabella della @sec:exot-computing. Calcola l'ordine di $bP_{4k}$ per tutte le dimensioni $4k - 1 \leq 99$. Per quali di questi valori di $k$ l'ordine è il prodotto di una potenza di $2$ e di un primo? Quante cifre ha l'ordine in dimensione $99$?
:::

::: exercise exr:exot-lean-values {level=2 lean=true}
Dimostra in Lean che $k^2 - 1$ modulo $7$ è $0$, $1$, $3$ o $6$ per ogni intero dispari $k$, e che $45 \cdot 8$ non è divisibile per $7$. Un insieme infinito di interi $k$ deve prima diventare un elenco finito. Come fai?

```lean
import Mathlib.LinearAlgebra.Matrix.Cartan.Basic
import Mathlib.Algebra.Ring.Parity
import Mathlib.Tactic

theorem milnor_values (k : ℤ) (hk : Odd k) :
    (k ^ 2 - 1) % 7 = 0 ∨ (k ^ 2 - 1) % 7 = 1 ∨
      (k ^ 2 - 1) % 7 = 3 ∨ (k ^ 2 - 1) % 7 = 6 := by
  sorry

theorem all_values : ∀ r ∈ ({0, 1, 3, 6} : Finset ℤ),
    ∃ k : ℤ, Odd k ∧ (k ^ 2 - 1) % 7 = r := by
  sorry

theorem plumbing_does_not_close (p₂ : ℤ) : 45 * 8 ≠ 7 * p₂ := by
  sorry
```
:::

## Approfondimenti

- Esiste un omeomorfismo $M_{2,-1} \to S^7$. Spiega a un amico come può accadere che nessuna applicazione di questo tipo sia liscia con inversa liscia. Dove aiuta l'immagine di uno «spigolo», e dove inganna?
- Milnor trovò le sfere esotiche mentre cercava qualcos'altro. Voleva capire le varietà di dimensione 8 con $H^4 = \mathbb{Z}$. In quale punto di questo capitolo puoi ancora vedere la prima domanda?
- La dimostrazione che una varietà è esotica è breve, una volta che si conosce $W$. Perché è così importante conoscere $W$, e non solo $M$?
- Per $n = 12$ c'è una sola sfera liscia e per $n = 11$ ce ne sono $992$. Quale parte di $\Theta_n$ fa la differenza?

*Progetto.* Scrivi un programma che prende un albero con numeri pari nei vertici. Calcola il determinante e la segnatura della matrice del plumbing. Se il determinante è $\pm 1$, calcola anche la classe del bordo in $\Theta_7$. Per questo servono fibrati su $S^4$ con altri numeri di Eulero e le loro classi $p_1$. Quali fibrati $E_{h,j}$ hanno $p_1 = 0$? Trova i più piccoli alberi per quante più delle $28$ classi puoi.
