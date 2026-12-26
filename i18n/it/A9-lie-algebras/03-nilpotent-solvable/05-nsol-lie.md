---
title: Il teorema di Lie
source: content/A9-lie-algebras/03-nilpotent-solvable/05-nsol-lie.md
source_hash: "aee1a823"
translator: agent
reviewed_by: ""
---

Ogni $x \in \mathfrak{b}_n$ soddisfa $x e_1 = x_{11} e_1$, quindi $e_1$ è un autovettore comune. Il teorema di Lie afferma che su $\mathbb{C}$ ogni algebra di Lie risolubile di matrici ne possiede uno. Un autovettore comune di un'algebra di Lie $L \subseteq \mathfrak{gl}(V)$ è un vettore $v \ne 0$ tale che $xv \in kv$ per ogni $x \in L$. Allora $xv = \lambda(x) v$ per una funzione $\lambda \colon L \to k$, e $\lambda$ è lineare, poiché $(sx + ty)v = (s\lambda(x) + t\lambda(y))v$.

Il passo principale della dimostrazione è il lemma seguente, e la caratteristica $0$ entra in gioco nell'ultima riga.

::: lemma lem:nsol-invariance (Lemma di invarianza) {lean="none: Mathlib uses the invariance lemma only inside its proof of Lie's theorem, in a private form"}
Sia $k$ un campo di caratteristica $0$, sia $L$ una sottoalgebra di $\mathfrak{gl}(V)$, sia $I$ un ideale di $L$ e sia $\lambda \colon I \to k$ lineare. Allora lo spazio

$$
W = \{w \in V : aw = \lambda(a) w \text{ per ogni } a \in I\}
$$

è invariante per ogni $x \in L$.
:::

::: proof
Sia $x \in L$ e $w \in W$, e sia $a \in I$. Poiché $[a, x] \in I$,

$$
a(xw) = x(aw) + [a, x]w = \lambda(a)\, xw + \lambda([a, x])\, w.
$$

Quindi $xw \in W$ purché $\lambda([a, x]) = 0$ per ogni $a \in I$. Se $W = 0$ non c'è nulla da dimostrare, quindi fissiamo $w \ne 0$ in $W$. Sia $U_j$ il sottospazio generato da $w, xw, \dots, x^{j-1}w$, con $U_0 = 0$. Sia $m$ il più piccolo $j$ tale che $x^j w \in U_j$. Allora $U = U_m$ ha base $w, xw, \dots, x^{m-1}w$, e $xU \subseteq U$.

Mostriamo che per ogni $a \in I$ e $1 \le j \le m$,

$$
a x^{j-1} w \in \lambda(a) x^{j-1} w + U_{j-1}.
$$

Per $j = 1$ ciò afferma che $aw = \lambda(a) w$. Supponiamo che valga per $j$ e per ogni $a \in I$. Allora $a x^j w = x(a x^{j-1}w) + [a, x] x^{j-1} w$. Il primo termine appartiene a $x(\lambda(a) x^{j-1}w + U_{j-1}) \subseteq \lambda(a) x^j w + U_j$. Il secondo termine appartiene a $U_j$, per l'enunciato relativo all'elemento $[a, x]$ di $I$. Ciò dimostra l'enunciato per $j + 1$.

Quindi ogni $a \in I$ manda $U$ in $U$, e la sua matrice nella base $w, \dots, x^{m-1}w$ è triangolare superiore con ogni elemento diagonale uguale a $\lambda(a)$. Dunque $\operatorname{tr}(a|_U) = m\lambda(a)$. Applichiamo ora questo a $[a, x] \in I$. Sia $a$ sia $x$ mandano $U$ in $U$, quindi $[a, x]|_U = a|_U x|_U - x|_U a|_U$ ha traccia $0$. Dunque $m\lambda([a, x]) = 0$. Poiché $k$ ha caratteristica $0$ e $m \ge 1$, $m \ne 0$ in $k$, e $\lambda([a, x]) = 0$.
:::

Il teorema richiede che gli autovalori esistano, quindi lavoriamo su $\mathbb{C}$. Il risultato seguente è il **teorema di Lie**.

::: theorem thm:nsol-lie (Teorema di Lie)
Sia $V \ne 0$ uno spazio vettoriale di dimensione finita su $\mathbb{C}$ e sia $L$ una sottoalgebra risolubile di $\mathfrak{gl}(V)$. Allora $L$ ha un autovettore comune: esistono $v \ne 0$ in $V$ e un'applicazione lineare $\lambda \colon L \to \mathbb{C}$ tali che $xv = \lambda(x) v$ per ogni $x \in L$.
:::

::: proof
Per induzione su $\dim L$. Se $L = 0$, ogni $v \ne 0$ funziona con $\lambda = 0$. Supponiamo $\dim L \ge 1$ e che il teorema valga per dimensioni minori. Poiché $L$ è risolubile, $[L, L] \ne L$; altrimenti $L^{(i)} = L \ne 0$ per ogni $i$. Scegliamo un sottospazio $K$ di codimensione $1$ in $L$ che contenga $[L, L]$. Allora $K$ è un ideale, poiché $[L, K] \subseteq [L, L] \subseteq K$. È risolubile per la @prop:nsol-solvable-closed. Per induzione $K$ ha un autovettore comune $w$, con $aw = \lambda(a) w$ per $a \in K$. Per il @lem:nsol-invariance, lo spazio $W$ dei vettori sui quali ogni $a \in K$ agisce come $\lambda(a)$ è invariante rispetto a $L$, e $w \in W$. Scegliamo $z \in L$ fuori da $K$, in modo che $L = K + \mathbb{C}z$. Poiché $W \ne 0$ e $\mathbb{C}$ è algebricamente chiuso, $z|_W$ ha un autovettore $v \in W$, con $zv = cv$. Allora $(a + sz)v = (\lambda(a) + sc)v$ per $a \in K$ e $s \in \mathbb{C}$.
:::

::: lean thm:nsol-lie
:::

La dimostrazione usa due fatti su $\mathbb{C}$: la sua caratteristica è $0$, nel lemma, ed è algebricamente chiuso, per l'autovettore di $z$. Funziona quindi su ogni campo algebricamente chiuso di caratteristica $0$. La @fig:nsol-lie-eigenvector mostra l'ultimo passo.

::: figure fig:nsol-lie-eigenvector {fig=a9-nsol-lie-eigenvector width=0.85}
L'ultimo passo della dimostrazione del @thm:nsol-lie. Dentro $V$, lo spazio $W$ sul quale ogni $a$ dell'ideale $K$ agisce come il numero $\lambda(a)$. Il lemma di invarianza dice che $z$ manda $W$ in sé stesso. Un autovettore $v$ di $z$ dentro $W$ è allora un autovettore comune di $L = K + \mathbb{C}z$.
:::

::: example ex:nsol-lie-r2 (La dimostrazione applicata all'algebra con $[x, y] = y$)
Sia $L$ con base $x, y$ tale che $[x, y] = y$, e facciamola agire su sé stessa tramite $\operatorname{ad}$. Nella base $x, y$,

$$
\operatorname{ad} x = \begin{pmatrix} 0 & 0 \\ 0 & 1 \end{pmatrix}, \qquad \operatorname{ad} y = \begin{pmatrix} 0 & 0 \\ -1 & 0 \end{pmatrix}.
$$

Qui $[L, L] = \mathbb{C} y$ ha codimensione $1$, quindi $K = \mathbb{C} y$. L'autovettore comune $w = y$ di $K$ ha $\lambda(y) = 0$. Lo spazio $W$ è il nucleo di $\operatorname{ad} y$, la retta $\mathbb{C} y$. È invariante per $\operatorname{ad} x$, come afferma il lemma, poiché $[x, y] = y$. Quindi $z = x$ ha l'autovettore $v = y$ in $W$ con autovalore $1$. L'autovettore comune è $y$, con $\lambda(x) = 1$ e $\lambda(y) = 0$.
:::

La dimostrazione è un algoritmo quando gli autovalori sono razionali.

::: algorithm alg:nsol-common-eigenvector (Un autovettore comune mediante i passi della dimostrazione di Lie)
Ingressi: una base di un'algebra di Lie risolubile $L \subseteq \mathfrak{gl}_n(\mathbb{Q})$ e una base di un sottospazio $W$ di $\mathbb{Q}^n$ che $L$ manda in sé stesso; all'inizio $W = \mathbb{Q}^n$. Uscita: un autovettore comune di $L$ in $W$, oppure una segnalazione che $[L, L] = L$ o che un autovalore non è razionale.

1. Se $L = 0$, restituisci il primo vettore della base di $W$.
2. Calcola una base di $[L, L]$. Se ha $\dim L$ elementi, segnala che $L$ non è risolubile.
3. Estendila a una base di $L$. Sia $K$ il sottospazio generato da tutti tranne l'ultimo vettore $z$; contiene $[L, L]$.
4. Chiama l'algoritmo su $K$ e $W$, e ottieni $w$ con $aw = \lambda(a)w$ per $a \in K$.
5. Risolvi il sistema lineare $aw' = \lambda(a)w'$, per $a$ nella base di $K$ e $w'$ in $W$. Questo dà una base dello spazio di peso $W'$. Verifica che $z$ mandi $W'$ in $W'$.
6. Prendi $u \ne 0$ in $W'$. Trova la prima relazione $m(z)u = 0$ tra $u, zu, z^2u, \dots$. Trova una radice razionale $c$ di $m$ con il criterio delle radici razionali. Restituisci $q(z)u$, dove $q = m/(t - c)$.
:::

Nel passo 6, $q(z)u \ne 0$, poiché $q$ ha grado minore di $m$, e $(z - c)q(z)u = m(z)u = 0$. Il controllo nel passo 5 riesce sempre su $\mathbb{Q}$, per il @lem:nsol-invariance.

```go file=examples/A9/series/series.go region=common-eigenvector
if len(l) == 0 {
    return w[0], nil // L = 0
}
d := BracketSpace(l, l)
if len(d) == len(l) {
    return nil, ErrNotSolvable
}
all := Basis(append(append([]Mat{}, d...), l...))
// K is an ideal of codimension 1.
k, z := all[:len(all)-1], all[len(all)-1]
u, err := lieStep(k, w) // a common eigenvector of K
if err != nil {
    return nil, err
}
ws := weightSpace(k, u, w)
for _, x := range ws { // the invariance lemma
    if !inSpan(ws, z.Apply(x)) {
        return nil, ErrNotInvariant
    }
}
return eigenvectorIn(z, ws)
```

::: corollary cor:nsol-triangular (Le algebre risolubili sono triangolari) {lean="none: the flag form of Lie's theorem; Mathlib gives a common eigenvector, not a full flag"}
Sia $V$ di dimensione $n \ge 1$ su $\mathbb{C}$.

1. Se $L \subseteq \mathfrak{gl}(V)$ è risolubile, allora esiste una bandiera $0 = V_0 \subset V_1 \subset \dots \subset V_n = V$ con $x V_i \subseteq V_i$ per ogni $x \in L$ e ogni $i$. In una base adattata alla bandiera, ogni elemento di $L$ è triangolare superiore.
2. Se $L$ è un'algebra di Lie risolubile di dimensione $n$ su $\mathbb{C}$, allora esistono ideali $0 = L_0 \subset L_1 \subset \dots \subset L_n = L$ con $\dim L_i = i$.
:::

::: proof
1. Per induzione su $n$. Il teorema di Lie dà un autovettore comune $v_1$, e $V_1 = \mathbb{C}v_1$ è invariante per $L$. Le applicazioni indotte su $V/V_1$ formano una sottoalgebra risolubile di $\mathfrak{gl}(V/V_1)$, l'immagine di $L$, per la @prop:nsol-solvable-closed. Per induzione essa ha una bandiera invariante, e le controimmagini in $V$ danno la bandiera di $V$.
2. L'immagine $\operatorname{ad} L \subseteq \mathfrak{gl}(L)$ è risolubile. Il punto 1 con $V = L$ dà una bandiera di sottospazi $L_i$ con $[x, L_i] \subseteq L_i$ per ogni $x \in L$. Questi sono ideali.
:::

Due operatori che commutano $S$ e $T$ generano un'algebra di Lie abeliana, quindi risolubile. In questo caso il @thm:nsol-lie e il @cor:nsol-triangular danno la @prop:inv-common-eigenvector e la @prop:inv-simultaneous-triangular su $\mathbb{C}$. Il lemma diventa allora il fatto che $T$ manda ogni autospazio di $S$ in sé stesso.

::: corollary cor:nsol-derived-nilpotent (L'algebra derivata è nilpotente) {lean="none: needs the flag form of Lie's theorem, which Mathlib does not state"}
Sia $L$ un'algebra di Lie risolubile di dimensione finita su $\mathbb{C}$. Allora $[L, L]$ è nilpotente.
:::

::: proof
Per il @cor:nsol-triangular, punto 1, applicato all'algebra risolubile $\operatorname{ad} L \subseteq \mathfrak{gl}(L)$, esiste una base di $L$ in cui ogni $\operatorname{ad} x$ è triangolare superiore. Il commutatore di due matrici triangolari superiori è strettamente triangolare superiore, come nella @sec:nsol-opening, e $\operatorname{ad}[x, y] = [\operatorname{ad} x, \operatorname{ad} y]$. Quindi $\operatorname{ad}_L u$ è strettamente triangolare superiore, dunque nilpotente, per ogni $u \in [L, L]$. La restrizione di $\operatorname{ad}_L u$ a $[L, L]$ è allora anch'essa nilpotente. Per il @thm:nsol-engel, $[L, L]$ è nilpotente.
:::

Ad esempio $[\mathfrak{b}_n, \mathfrak{b}_n] = \mathfrak{n}_n$ è nilpotente. Il viceversa vale su ogni campo. Se $[L, L]$ è nilpotente, è risolubile per la @prop:nsol-nilpotent-solvable. Inoltre $L/[L, L]$ è abeliana, quindi $L$ è risolubile per la @prop:nsol-solvable-closed.

::: corollary cor:nsol-irreducible-one (Moduli irriducibili di algebre risolubili) {lean="none: needs Lie's theorem over an algebraically closed field in the form of irreducible modules; Mathlib does not state it"}
Sia $L$ un'algebra di Lie risolubile su $\mathbb{C}$ e sia $V$ un $L$-modulo irriducibile di dimensione finita. Allora $\dim V = 1$.
:::

::: proof
L'immagine di $L$ in $\mathfrak{gl}(V)$ è risolubile per la @prop:nsol-solvable-closed. Per il @thm:nsol-lie essa ha un autovettore comune $v$. La retta $\mathbb{C}v$ è un sottomodulo non nullo, quindi coincide con $V$.
:::

::: check chk:nsol-lie
1. Trova tutti gli autovettori comuni di $\mathfrak{b}_2$ che agisce su $\mathbb{C}^2$.
2. Nella dimostrazione del @lem:nsol-invariance, perché la traccia di $[a, x]|_U$ è uguale a $0$?
3. È nilpotente $[L, L]$ per $L = \mathfrak{gl}_2(\mathbb{C})$? Perché non si applica il @cor:nsol-derived-nilpotent?
:::
