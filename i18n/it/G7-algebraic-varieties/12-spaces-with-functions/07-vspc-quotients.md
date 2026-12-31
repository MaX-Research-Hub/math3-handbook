---
title: Quozienti per gruppi finiti
source: content/G7-algebraic-varieties/12-spaces-with-functions/07-vspc-quotients.md
source_hash: "6beb0063"
translator: agent
reviewed_by: ""
---

Quale spazio ha come punti le coppie $\{ p, -p \}$ di punti del piano? Una funzione su di esso è una funzione $f$ sul piano tale che $f(p) = f(-p)$. Se $\operatorname{char} k \ne 2$, i polinomi con questa proprietà sono quelli senza termini di grado dispari, quindi formano l'anello $k[x^2, xy, y^2]$. Questo è l'anello del cono. Quindi il piano modulo $\pm 1$ dovrebbe essere il cono $xz = y^2$ (@fig:vspc-quotient).

::: figure fig:vspc-quotient {fig=g7-vspc-quotient width=0.95}
L'applicazione $(s, t) \mapsto (s^2, st, t^2)$ dal piano al cono $xz = y^2$, con punti reali. Metà del piano ricopre una falda del cono, e le due metà del suo bordo vengono incollate. L'altra falda viene da punti con coordinate immaginarie.
:::

## L'anello degli invarianti

Sia $X$ una varietà affine e $G$ un gruppo finito che agisce su $X$ con automorfismi della varietà. Allora $G$ agisce su $A = k[X]$ con $(gf)(p) = f(g^{-1}p)$. Gli *invarianti* sono gli elementi della sottoalgebra $A^G = \{ f \in A : gf = f \text{ per ogni } g \in G \}$, cioè le funzioni che sono costanti su ogni orbita.

::: theorem thm:vspc-quotient (Il quoziente per un gruppo finito) {lean="none: Mathlib has invariant rings, but not their finite generation for a finite group acting on an affine algebra, nor the quotient variety"}
Un gruppo finito $G$ agisca sulla varietà affine $X$, e sia $A = k[X]$.

1. L'anello $A^G$ è un'algebra affine, e $A$ è un'algebra finita su $A^G$.
2. Sia $Y$ la varietà affine con anello $A^G$, e sia $\pi : X \to Y$ il morfismo dato dall'inclusione $A^G \subseteq A$. Allora $\pi$ è suriettivo, e le sue fibre sono le orbite di $G$.
3. Un insieme $V \subseteq Y$ è aperto se e solo se $\pi^{-1}(V)$ è aperto. Per $V$ aperto, una funzione $f : V \to k$ è regolare se e solo se $f \circ \pi$ è regolare su $\pi^{-1}(V)$.
4. Sia $\varphi : X \to T$ un morfismo verso uno spazio con funzioni che è costante su ogni orbita. Esiste esattamente un morfismo $\psi : Y \to T$ tale che $\varphi = \psi \circ \pi$.
:::

La varietà $Y$ con l'applicazione $\pi$ è il **quoziente per un gruppo finito**, scritto $X/G$. Non serve nessuna condizione sulla caratteristica.

::: proof
1. Ogni $a \in A$ è uno zero del polinomio $\prod_{g \in G} (T - ga)$. Ha coefficiente direttore $1$, e i suoi coefficienti sono invarianti. Sia $A = k[a_1, \dots, a_n]$, e sia $B \subseteq A^G$ la $k$-algebra generata dai coefficienti dei polinomi di $a_1, \dots, a_n$. Allora $A = B[a_1, \dots, a_n]$ è un $B$-modulo finitamente generato per la @prop:intx-tower. L'anello $B$ è noetheriano, quindi il $B$-sottomodulo $A^G$ di $A$ è finitamente generato. I generatori del modulo e quelli dell'algebra $B$ insieme generano la $k$-algebra $A^G$. I generatori di $A$ su $B$ generano anche $A$ su $A^G$.
2. Sia $\mathfrak{n}$ l'ideale massimale di $q \in Y$. Per il @thm:intx-lying-over esiste un ideale primo di $A$ sopra $\mathfrak{n}$, e un ideale massimale che lo contiene sta anche lui sopra $\mathfrak{n}$. Corrisponde a un punto $p$ con $\pi(p) = q$. Un invariante è costante sulle orbite, quindi $\pi$ è costante sulle orbite. Siano $p$ e $p'$ punti con orbite diverse. Le orbite sono insiemi finiti disgiunti, quindi per il teorema cinese dei resti (@thm:rcrt-crt) esiste $f \in A$ con valore $1$ su $Gp$ e valore $0$ su $Gp'$. La funzione $F = \prod_{g \in G} gf$ è un invariante con $F(p) = 1$ e $F(p') = 0$. Quindi $\pi(p) \ne \pi(p')$.
3. Il morfismo $\pi$ è continuo. Sia $\pi^{-1}(V)$ aperto. Poiché $\pi$ è finito, manda insiemi chiusi in insiemi chiusi (@prop:vdim-finite). L'immagine di $X \setminus \pi^{-1}(V)$ è $Y \setminus V$, perché $\pi$ è suriettivo. Quindi $V$ è aperto. Ora sia $f \circ \pi$ regolare su $\pi^{-1}(V)$. Possiamo verificare $f$ sugli aperti principali $D(h) \subseteq V$ con $h \in A^G$. Lì $f \circ \pi = a/h^m$ con $a \in A$. La funzione $f \circ \pi$ è costante sulle orbite, quindi $ga/h^m = a/h^m$ in $A_h$ per ogni $g \in G$. Quindi esiste $r \ge 0$ tale che $h^r(ga - a) = 0$ per ogni $g$. Allora $a' = h^ra$ è un invariante, e $f = a'/h^{m + r}$ è regolare su $D(h)$. L'altro verso è chiaro, poiché $\pi$ è un morfismo.
4. Poiché le fibre di $\pi$ sono le orbite, esiste esattamente un'applicazione $\psi$. Per $W \subseteq T$ aperto, l'insieme $\pi^{-1}(\psi^{-1}(W)) = \varphi^{-1}(W)$ è aperto, quindi $\psi^{-1}(W)$ è aperto per la parte 3. Per $f \in \mathcal{O}_T(W)$, la funzione $f \circ \psi \circ \pi = f \circ \varphi$ è regolare, quindi $f \circ \psi$ è regolare per la parte 3.
:::

Quindi $X/G$ è l'insieme delle orbite con la topologia quoziente, e le sue funzioni regolari sono le funzioni regolari su $X$ che sono costanti sulle orbite. Se $X$ è normale, allora $X/G$ è normale. Infatti sia $f \in k(X/G)$ intero su $A^G$. Come elemento di $k(X)$ è intero su $A$, quindi $f \in A$, e $f$ è invariante come funzione.

## Azioni diagonali

Sia $n \ge 1$ con $\operatorname{char} k \nmid n$, e sia $\omega \in k$ una radice $n$-esima primitiva dell'unità. Sia $G$ il gruppo ciclico di ordine $n$ che agisce su $\mathbb{A}^2$ con $(x, y) \mapsto (\omega x, \omega^{-1}y)$. Un monomio $x^ay^b$ viene moltiplicato per una potenza di $\omega$ con esponente $\pm(a - b)$. Quindi un polinomio è invariante se e solo se ognuno dei suoi monomi ha $a \equiv b \pmod n$. Questi monomi sono prodotti di $x^n$, $y^n$ e $xy$. Con $u = x^n$, $v = y^n$ e $w = xy$ gli invarianti sono $k[u, v, w]$ con $uv = w^n$, quindi $\mathbb{A}^2/G$ è la superficie

$$ uv = w^n \quad \text{in } \mathbb{A}^3 . $$ {#eq:vspc-an}

Per $n = 2$ questo è il cono. Per $n = 3$ la dimostrazione che non esiste un'altra equazione è l'@exr:vspc-cyclic-three.

Supponi che un gruppo abeliano finito agisca linearmente su $\mathbb{A}^n$ e che $\operatorname{char} k$ non divida il suo ordine. In coordinate opportune agisce con matrici diagonali, e troviamo gli invarianti contando gli esponenti. Scriviamo il gruppo come $\mathbb{Z}/n_1 \times \dots \times \mathbb{Z}/n_r$, dove il generatore del fattore $i$ moltiplica $x_j$ per $\omega_i^{w_{ij}}$, dove $\omega_i$ è una radice $n_i$-esima primitiva di $1$. Il monomio $x^a$ è invariante quando $\sum_j w_{ij}a_j \equiv 0 \pmod{n_i}$ per ogni $i$.

::: proposition prop:vspc-noether-bound (Gradi dei generatori) {lean="none: Mathlib has no bound by the group order on the degrees of generators of invariant rings, so Noether's bound has no statement there"}
Per un'azione così di un gruppo di ordine $N$, l'anello degli invarianti è generato dai monomi invarianti di grado al più $N$.
:::

::: proof
Gli invarianti sono le combinazioni lineari di monomi invarianti. Sia $x^a$ un monomio invariante di grado $d > N$. Scrivilo come prodotto di $d$ variabili, e sia $m_e$ il prodotto delle prime $e$ variabili. Il *peso* di un monomio è il suo vettore dei numeri $\sum_j w_{ij}a_j \bmod n_i$. Ci sono $N$ pesi possibili, quindi due dei monomi $m_1, \dots, m_{N + 1}$ hanno lo stesso peso, diciamo $m_e$ e $m_{e'}$ con $e < e'$. Allora $m_{e'}/m_e$ è un monomio invariante di grado almeno $1$ e al più $N$, e divide $x^a$. Il quoziente è invariante e ha grado minore. L'induzione su $d$ dà l'enunciato.
:::

::: algorithm alg:vspc-invariants (Generatori degli invarianti di un gruppo diagonale)
L'input è l'elenco dei numeri $n_i$ e la matrice dei $w_{ij}$. Elenca i monomi invarianti di grado $1, 2, \dots, N$. Tieni un monomio se nessun monomio già tenuto lo divide.
:::

```go file=examples/G7/gluing/gluing.go region=invariants
order := 1
for _, m := range n {
    order *= m
}
var kept [][]int
for d := 1; d <= order; d++ {
    for _, a := range monomials(len(w[0]), d) {
        old := func(b []int) bool { return divides(b, a) }
        if invariant(a, n, w) && !slices.ContainsFunc(kept, old) {
            kept = append(kept, a)
        }
    }
}
return kept
```

Se un monomio tenuto $m$ divide un monomio invariante $m'$, allora $m'/m$ è invariante, quindi $m'$ non serve. Per il gruppo di prima e $n = 5$ il programma restituisce gli esponenti $(1, 1)$, $(5, 0)$ e $(0, 5)$. Per $n = 1$ restituisce $(1, 0)$ e $(0, 1)$.

In caratteristica $2$ la matrice $-1$ è l'identità, e il quoziente del piano per $\pm 1$ è il piano. Il cono non è questo quoziente, ma è comunque una superficie normale per l'@ex:vspc-cone-normal.

::: check chk:vspc-quotients
1. Il gruppo $G = \{ \pm 1 \}$ agisce su $\mathbb{A}^1$ con $t \mapsto -t$, con $\operatorname{char} k \ne 2$. Che cos'è $\mathbb{A}^1/G$?
2. Quali monomi in $x, y$ generano gli invarianti di $(x, y) \mapsto (\omega x, \omega y)$ con $\omega$ una radice cubica primitiva dell'unità?
3. Il gruppo di tutti i $c \in k$, $c \ne 0$, agisce su $\mathbb{A}^2$ con $(cx, cy)$. Quali sono gli invarianti? Separano le orbite?
:::
