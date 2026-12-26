---
title: Esercizi
source: content/A9-lie-algebras/09-dynkin-classification/exercises.md
source_hash: "baea1051"
translator: agent
reviewed_by: ""
---

Salvo indicazioni contrarie, $\Phi$ è un sistema di radici nello spazio euclideo $E$ con base $\alpha_1, \dots, \alpha_n$ e matrice di Cartan $C$. I numeri dei vertici sono quelli della @fig:dynk-opening.

::: exercise exr:dynk-b3-c3 {level=1}
Scrivi le matrici di Cartan di $B_3$ e $C_3$ a partire dalle basi della @prop:rsys-classical. Verifica che ciascuna è la trasposta dell'altra e spiega il fatto con il sistema di radici duale.
:::

::: exercise exr:dynk-det-an {level=1}
Calcola il determinante della matrice di Cartan di $A_n$ per $n = 1, 2, 3, 4$ con operazioni per righe o sviluppi, senza usare la ricorsione della @prop:dynk-det. Confronta con $n + 1$.
:::

::: exercise exr:dynk-rank-two-dim {level=1}
Dimostra che le algebre di Lie semplici di rango $2$ su $\mathbb{C}$ hanno dimensioni $8$, $10$ e $14$. Qual è la dimensione dell'algebra semisemplice di rango $2$ che non è semplice?
:::

::: exercise exr:dynk-delete {level=1}
Per ogni vertice del diagramma $E_8$ elimina il vertice e i suoi archi. Scrivi i tipi delle componenti che restano.
:::

::: exercise exr:dynk-connected {level=2}
Dai una seconda dimostrazione della prima affermazione della @prop:dynk-connected senza usare la @prop:rsys-irreducible-base.

1. Supponi che il diagramma sia connesso. Dimostra che $\alpha_1 + \dots + \alpha_n$ è una radice.
2. Concludi che $\Phi$ è irriducibile.
3. Supponi che il diagramma sia l'unione di due parti non vuote senza archi tra loro. Dimostra che $\Phi$ è riducibile.
:::

::: exercise exr:dynk-rules {level=2}
Dimostra di nuovo le regole 3 e 4 del @lem:dynk-admissible-rules con il metodo del singolo vettore, e trova una regola per una catena intera. Sia $U$ un insieme ammissibile.

1. Dimostra che la somma $x$ dei vertici di un ciclo soddisferebbe $(x, x) \leq 0$. Questo dà la regola 3.
2. Sia $v_1, \dots, v_k$ una catena di archi semplici e siano $u_1, \dots, u_l$ i vertici fuori dalla catena uniti a essa, $u_j$ con $m_j$ archi. Calcola $(x, x)$ per $x = 2\sum_i v_i + \sum_j \sqrt{m_j}\,u_j$ e concludi che $m_1 + \dots + m_l \leq 3$.
3. Spiega perché il punto 2 contiene la regola 4 e come essa sostituisce la regola 5 nella dimostrazione del @thm:dynk-diagrams.
:::

::: exercise exr:dynk-highest-g2 {level=2}
Dimostra che la radice massima di $G_2$ è $3\alpha_1 + 2\alpha_2$ con $\alpha_1$ corta. Usa solo la matrice di Cartan e la @prop:dynk-highest. Quale delle radici corte è la più alta?
:::

::: exercise exr:dynk-so6 {level=2}
Sia $V = \mathbb{C}^4$ e facciamo agire $\mathfrak{sl}_4$ sul [[exterior-power|quadrato esterno]] $\Lambda^2V$ (@def:wedge-exterior-power) mediante $x(v \wedge w) = xv \wedge w + v \wedge xw$.

1. Dimostra che $\omega \wedge \omega' = B(\omega, \omega')\,e_1 \wedge e_2 \wedge e_3 \wedge e_4$ definisce una forma bilineare simmetrica $B$ su $\Lambda^2V$ e che $B$ non è degenere.
2. Dimostra che $B(x\omega, \omega') + B(\omega, x\omega') = 0$ per ogni $x \in \mathfrak{sl}_4$.
3. Concludi che $\mathfrak{sl}_4 \cong \mathfrak{so}_6$.
:::

::: exercise exr:dynk-serre-sl3 {level=2}
Dimostra che $e_1 = E_{12}$, $e_2 = E_{23}$, $f_1 = E_{21}$, $f_2 = E_{32}$ e $h_i = [e_i, f_i]$ soddisfano le relazioni di Serre di $A_2$ in $\mathfrak{sl}_3$, e che generano $\mathfrak{sl}_3$.
:::

::: exercise exr:dynk-serre-so5 {level=2}
Siano $e_1, e_2$ vettori radice di $\mathfrak{so}_5$ relativi alle radici semplici $\alpha_1 = \varepsilon_1 - \varepsilon_2$ e $\alpha_2 = \varepsilon_2$ di $B_2$. Decidi con le radici e senza matrici quali dei seguenti elementi sono uguali a $0$: $[e_1, [e_1, e_2]]$, $[e_2, [e_2, e_1]]$, $[e_2, [e_2, [e_2, e_1]]]$. Trova i numeri $[h_1, e_2]/e_2$ e $[h_2, e_1]/e_1$ e confronta con l'@ex:dynk-serre-sp4.
:::

::: exercise exr:dynk-diagrams {level=3}
Dimostra il @thm:dynk-diagrams in un secondo modo, senza gli angoli dell'@eq:dynk-arm-angle. Sia $U$ un insieme ammissibile con grafo connesso.

1. Usa il punto 2 dell'@exr:dynk-rules per dimostrare che il grafo è una catena con al più un arco doppio, oppure una coppia con un arco triplo, oppure un albero $T_{p,q,r}$.
2. Per ciascuno degli alberi $T_{3,3,3}$, $T_{4,4,2}$ e $T_{6,3,2}$ trova una combinazione dei vertici con coefficienti positivi e lunghezza $0$.
3. Fai lo stesso per la catena di cinque vertici con l'arco doppio tra il terzo e il quarto.
4. Concludi che restano solo i grafi dei nove tipi e trova le frecce.
:::

::: exercise exr:dynk-cartan-determines {level=3}
Dimostra il @thm:dynk-cartan-determines in un secondo modo, con le riflessioni. Sia $f$ l'applicazione lineare tale che $f(\alpha_i) = \alpha'_i$ e siano $s_i$ e $s'_i$ le riflessioni di $\alpha_i$ e $\alpha'_i$. Dimostra che $f \circ s_i = s'_i \circ f$, poi che $f(\Phi) = \Phi'$ con il punto 3 della @prop:rsys-add-simple, e infine che $f$ conserva tutti gli accoppiamenti.
:::

::: exercise exr:dynk-f4 {level=3}
Sia $\Phi_l$ l'insieme dei $24$ vettori lunghi del punto 1 della @prop:dynk-exceptional-roots e $\Phi_s$ l'insieme dei $24$ corti. Sia $T$ l'applicazione lineare di $\mathbb{R}^4$ definita da $T(x) = \tfrac12(x_1 + x_2, x_1 - x_2, x_3 + x_4, x_3 - x_4)$.

1. Dimostra che $T$ moltiplica tutte le lunghezze per $1/\sqrt2$, che $T(\Phi_l) = \Phi_s$ e che $2T(\Phi_s) = \Phi_l$.
2. Dimostra con $T$ che $\Phi_l \cup \Phi_s$ è un sistema di radici. Devi verificare a mano solo le riflessioni delle radici lunghe.
3. Dimostra che è irriducibile e trova il suo tipo contando.
:::

::: exercise exr:dynk-e8 {level=3}
In $\mathbb{R}^9$, sia $E$ lo spazio dei vettori con somma delle coordinate $0$, sia $h = \tfrac13(1, \dots, 1)$ e
$$ \Psi = \{\varepsilon_i - \varepsilon_j : i \neq j\} \cup \{\pm(h - \varepsilon_i - \varepsilon_j - \varepsilon_k) : i < j < k\} . $$

1. Dimostra che $\Psi$ ha $240$ elementi ed è un sistema di radici. Descrivilo come l'insieme di tutti i vettori di lunghezza $\sqrt2$ in un insieme chiuso rispetto alla somma.
2. Dimostra che $\varepsilon_i - \varepsilon_{i+1}$ per $1 \leq i \leq 7$ e $h - \varepsilon_1 - \varepsilon_2 - \varepsilon_3$ formano una base con diagramma $E_8$.
3. Concludi che $\Psi$ è isomorfo all'insieme dei $240$ vettori del punto 2 della @prop:dynk-exceptional-roots.
:::

::: exercise exr:dynk-octonions {level=4 source=baez2002}
Sia $\mathbb{O}$ lo spazio delle quadruple $(a, b, u, w)$ con $a, b \in \mathbb{C}$ e $u, w \in \mathbb{C}^3$, con il prodotto
$$ (a, b, u, w)(a', b', u', w') = (aa' + u \cdot w', \ bb' + w \cdot u', \ au' + b'u - w \times w', \ a'w + bw' + u \times u') . $$
Questi sono gli ottetti su $\mathbb{C}$. Siano $p = (1, 0, 0, 0)$ e $m = (0, 1, 0, 0)$, quindi $p + m$ è l'unità.

1. Per $A \in \mathfrak{sl}_3$ e $x, y \in \mathbb{C}^3$ dimostra che le seguenti applicazioni sono derivazioni: $D_A(a, b, u, w) = (0, 0, Au, -A^\mathsf{T}w)$, $D_x(a, b, u, w) = (-x \cdot w, x \cdot w, (a - b)x, x \times u)$ e $D^y(a, b, u, w) = (-y \cdot u, y \cdot u, y \times w, (a - b)y)$.
2. Dimostra che ogni derivazione di $\mathbb{O}$ è una somma $D_A + D_x + D^y$. Quindi $\operatorname{Der}(\mathbb{O})$ ha dimensione $14$.
3. Dimostra che $\operatorname{Der}(\mathbb{O})$ è semplice di tipo $G_2$.
:::

::: exercise exr:dynk-gabriel {level=4 source=gabriel1972}
Siano $f \colon V_1 \to V_2$ e $g \colon V_2 \to V_3$ una rappresentazione del quiver $1 \to 2 \to 3$ su un campo $k$, con spazi di dimensione finita.

1. Dimostra che è una somma diretta di copie delle sei rappresentazioni dell'@ex:dynk-quiver-a3.
2. Dimostra che queste sei sono indecomponibili e che i loro vettori delle dimensioni sono le radici positive di $A_3$.
3. Fai lo stesso per il quiver $1 \to 2 \leftarrow 3$.
:::

::: exercise exr:dynk-compute {level=2 compute=true}
Scrivi un programma che elenchi tutte le matrici connesse di tipo finito di rango al più $4$, con elementi $0$, $-1$, $-2$ o $-3$ fuori dalla diagonale (@alg:dynk-posdef). Verifica che ce ne sono $1$, $5$, $15$ e $88$, e $1$, $3$, $3$ e $5$ a meno di riordinamento. Per ogni tipo confronta il numero delle sue matrici con $n!$ diviso il numero di simmetrie del diagramma.
:::

::: exercise exr:dynk-lean {level=2 lean=true}
In Mathlib la classe `RootPairing.EmbeddedG2` afferma che un accoppiamento di radici ridotto cristallografico contiene due radici con accoppiamento $-3$. Dimostra in Lean che un accoppiamento di radici irriducibile con questa proprietà ha dodici radici. Usa `RootPairing.EmbeddedG2.card_index_eq_twelve`.

```lean
import Mathlib

example (ι R M N : Type*) [CommRing R] [CharZero R] [IsDomain R] [Finite ι]
    [AddCommGroup M] [Module R M] [AddCommGroup N] [Module R N]
    (P : RootPairing ι R M N) [P.EmbeddedG2] [P.IsIrreducible] :
    Nat.card ι = 12 := by
  sorry
```
:::
