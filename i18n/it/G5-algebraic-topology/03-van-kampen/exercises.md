---
title: Esercizi
source: content/G5-algebraic-topology/03-van-kampen/exercises.md
source_hash: "12ba13f5"
translator: agent
reviewed_by: ""
---

::: exercise exr:svk-reduce-words {level=1}
Riduci le tre parole $a b b^{-1} a^{-1} b a$, $a b a^{-1} a b^{-1} b a^{-1}$ e $b^{-1} a a^{-1} b a b a^{-1} b^{-1}$ del gruppo libero $F_2$ su $a$ e $b$. Quale delle parole ridotte viene mandata in $0$ con l'omomorfismo $F_2 \to \mathbb{Z}^2$ con $a \mapsto (1, 0)$ e $b \mapsto (0, 1)$? Quale di esse è $1$ in $F_2$?
:::

::: exercise exr:svk-theta {level=1}
Sia $\Theta$ il grafo theta, con due vertici $p$ e $q$ e tre archi $e_1$, $e_2$, $e_3$ da $p$ a $q$. Prendi l'albero massimale $T = e_1$ e scrivi i lacci $\gamma_{e_2}$ e $\gamma_{e_3}$ del @thm:svk-graph-free come cammini lungo gli archi. Dimostra che $\pi_1(\Theta, p) \cong F_2$. Quale elemento di questo gruppo è la classe del laccio che percorre $e_2$ e ritorna lungo $e_3$?
:::

::: exercise exr:svk-cube-rank {level=1}
Sia $X$ il grafo formato dagli spigoli di un cubo, con $8$ vertici e $12$ spigoli. Trova un albero massimale di $X$ ed elenca i lati che ne restano fuori. Qual è il rango di $\pi_1(X)$? Verifica la risposta confrontandola con $E - V + 1$.
:::

::: exercise exr:svk-lean-commutator {level=1 lean=true}
Dimostra in Lean che il commutatore dei due generatori del gruppo libero su due lettere non è $1$. In Mathlib, `FreeGroup (Fin 2)` è il gruppo libero sulle lettere $0$ e $1$, e `of i` è la lettera $i$. L'uguaglianza in questo gruppo è decidibile, con le parole ridotte di `FreeGroup.toWord`.

```lean
import Mathlib.GroupTheory.FreeGroup.Reduce

open FreeGroup

example : (of 0 * of 1 * (of 0)⁻¹ * (of 1)⁻¹ : FreeGroup (Fin 2)) ≠ 1 := by
  sorry
```
:::

::: exercise exr:svk-pseudo-projective {level=2}
Sia $n \ge 2$ e sia $X_n$ il quoziente del disco $D^2$ che incolla ogni punto $z$ di $S^1$ a $e^{2 \pi i / n} z$. Dimostra che $X_n$ è omeomorfo alla circonferenza con un disco attaccato lungo $z \mapsto z^n$, e che $\pi_1(X_n) \cong \mathbb{Z}/n$. Concludi che gli spazi $X_n$ per $n$ diversi hanno tipi omotopici diversi. Quale $X_n$ è il piano proiettivo?
:::

::: exercise exr:svk-sphere-wedge-circle {level=2}
Trova i gruppi fondamentali di $S^2 \vee S^1$ e di $S^1 \vee S^2 \vee \mathbb{R}P^2$, e verifica l'ipotesi della @prop:svk-wedge. Il secondo gruppo è abeliano?
:::

::: exercise exr:svk-two-lines {level=2}
Sia $X$ lo spazio $\mathbb{R}^3$ privato di due rette distinte per l'origine. Dimostra che $X$ si retrae per deformazione sulla sfera unitaria privata di quattro punti, e che $\pi_1(X) \cong F_3$. Qual è il gruppo quando le due rette sono parallele?
:::

::: exercise exr:svk-dihedral-index-two {level=2}
Nel gruppo diedrale infinito $\mathbb{Z}/2 \ast \mathbb{Z}/2 = \langle s, t \mid s^2, t^2 \rangle$, mostra che gli elementi le cui parole ridotte hanno lunghezza pari formano un sottogruppo di indice $2$. Dimostra che questo sottogruppo è generato da $s t$ ed è isomorfo a $\mathbb{Z}$. Usa l'@ex:svk-infinite-dihedral.
:::

::: exercise exr:svk-rp2-wedge {level=2}
Trova il gruppo fondamentale di $\mathbb{R}P^2 \vee \mathbb{R}P^2$ e verifica l'ipotesi della @prop:svk-wedge. Mostra che il gruppo è infinito, anche se il gruppo di ogni $\mathbb{R}P^2$ abbia ordine $2$, e trova un elemento di ordine infinito.
:::

::: exercise exr:svk-abelianize-compute {level=2 compute=true}
Usa le funzioni `Reduce` e `Abelianize` del pacchetto Go `freegroup`. Riduci le parole dell'@exr:svk-reduce-words. Poi calcola le abelianizzazioni dei gruppi $\langle a, b \mid a^3 b^{-2} \rangle$, $\langle a, b \mid a^2 b^2 \rangle$, $\langle a, b, c \mid a^2 b^4 c^6 \rangle$, $\langle a, b \mid a b a^{-1} b^{-2} \rangle$ e $\langle a, b, c \mid a b a^{-1} b^{-1}, a^2 c^{-3} \rangle$. Verifica a mano le prime due.
:::

::: exercise exr:svk-klein-mobius {level=2}
Mostra che la sostituzione $x = a b$, $y = b^{-1}$ induce un isomorfismo da $\langle a, b \mid a b a b^{-1} \rangle$ a $\langle x, y \mid x^2 y^2 \rangle$. Quindi la bottiglia di Klein $K$ e la superficie $N_2$ della @prop:svk-surfaces hanno gruppi isomorfi. (Trova la sostituzione inversa e usa il @thm:pres-dyck in tutti e due i versi.)
:::

::: exercise exr:svk-arcs-circle {level=2}
Copri $S^1$ con gli archi aperti $U = S^1 \setminus \{ -1 \}$ e $V = S^1 \setminus \{ 1 \}$, con punto base $i$. Mostra che l'applicazione $\pi_1(U) \ast \pi_1(V) \to \pi_1(S^1)$ non è suriettiva. Trova il passaggio nella dimostrazione del @thm:svk-van-kampen che non funziona, e spiega perché il laccio che percorre una volta tutta la circonferenza non può essere scritto come prodotto di lacci in $U$ e in $V$ in $i$.
:::

::: exercise exr:svk-universal-proof {level=3}
Dimostra il @thm:svk-free-product-universal. Mostra che la formula per $\varphi$ sulle parole ridotte è un omomorfismo, con l'azione della @prop:svk-reduced-words o per induzione sulla lunghezza delle parole. Mostra che è l'unico omomorfismo che estende le applicazioni $\varphi_\alpha$.
:::

::: exercise exr:svk-tree-contractible {level=3}
Dimostra che ogni albero $T$ è contraibile, con un numero finito o infinito di lati. Fissa un vertice $x_0$ e sia $d(v)$ il numero minimo di lati di un cammino da $x_0$ al vertice $v$. Mostra che ogni lato unisce due vertici $v$ e $w$ con $d(w) = d(v) + 1$, e che ogni vertice $v \neq x_0$ appartiene a esattamente un lato $e_v$ verso un vertice più vicino a $x_0$. Usa il fatto che un cammino chiuso di lunghezza positiva che non torna mai indietro lungo il suo ultimo lato contiene un cammino chiuso attraverso lati distinti. Nell'intervallo di tempo $[2^{-n-1}, 2^{-n}]$, fai scivolare ogni lato $e_v$ con $d(v) = n + 1$ verso il suo estremo inferiore. Mostra che così ottieni una contrazione di $T$, con il @lem:htpy-quotient-product.
:::

::: exercise exr:svk-genus-onto-free {level=3}
Sia $g \ge 2$. Mostra che l'omomorfismo con $a_1 \mapsto a$, $a_2 \mapsto b$ e tutti gli altri generatori $\mapsto 1$ è ben definito dal gruppo di $M_g$ sul gruppo libero $F_2$ ed è suriettivo. Concludi che il gruppo di $M_g$ non è abeliano. Trova un'applicazione $M_g \to S^1 \vee S^1$ che induce questo omomorfismo.
:::

::: exercise exr:svk-torus-knot {level=3}
Siano $p, q \ge 1$ coprimi e sia $k_{p, q}$ la curva $\theta \mapsto (e^{i p \theta}, e^{i q \theta}) / \sqrt{2}$ in $S^3$. Adatta la dimostrazione della @prop:svk-trefoil per mostrare che $S^3 \setminus k_{p, q}$ ha il gruppo $\langle x, y \mid x^p = y^q \rangle$. Mostra che questo gruppo è $\mathbb{Z}$ quando $p = 1$, e non abeliano quando $p, q \ge 2$.
:::

::: exercise exr:svk-seifert {level=4 source=seifert1931}
Seifert costruì spazi di dimensione $3$ incollando pezzi semplici lungo i loro bordi e calcolò i loro gruppi. Siano $p \ge 0$ e $q$ interi coprimi. Incolla due tori pieni $S^1 \times D^2$ lungo i loro tori di bordo con un omeomorfismo $h$. Supponi che $h$ mandi la circonferenza $\{ 1 \} \times S^1$ del secondo su una curva del primo che percorre $p$ volte $S^1 \times \{ 1 \}$ e $q$ volte $\{ 1 \} \times S^1$. Mostra che il risultato ha il gruppo $\mathbb{Z}/p$, dove $\mathbb{Z}/0 = \mathbb{Z}$. Quale valore di $p$ dà il gruppo di $S^3$, visto come due tori pieni come nella @prop:svk-trefoil? (Attacca il secondo toro pieno come un disco e poi come una palla.)
:::

::: exercise exr:svk-van-kampen {level=4 source=vankampen1933}
Van Kampen trattò anche ricoprimenti la cui intersezione non è connessa. Sia $X = U \cup V$ con $U$ e $V$ aperti e connessi per archi, e sia $U \cap V$ composto da esattamente due componenti per archi $A$ e $B$. Sia $a \in A$ e $b \in B$, e sia $\gamma$ un cammino da $a$ a $b$ in $U$ seguito da un cammino da $b$ a $a$ in $V$. Mostra che $\pi_1(X, a)$ è generato da $[\gamma]$ e dalle immagini di $\pi_1(U, a)$ e $\pi_1(V, a)$. Applica il risultato al toro, coperto da due corone circolari aperte la cui intersezione è formata da due corone circolari. Se $U$ e $V$ sono semplicemente connessi, mostra che $\pi_1(X, a)$ è ciclico.
:::
