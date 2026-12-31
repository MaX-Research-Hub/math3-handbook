---
title: Spazi tangenti proiettivi e teorema di Bertini
source: content/G7-algebraic-varieties/05-tangent-spaces-of-varieties/06-tspc-bertini.md
source_hash: "1f1a99fa"
translator: agent
reviewed_by: ""
---

## Lo spazio tangente nello spazio proiettivo

Sia $X \subseteq \mathbb{P}^n$ una varietà proiettiva e $p = [a]$ un punto di $X$, con $a \in k^{n + 1}$. Potremmo passare a un pezzo affine standard $U_i \cong \mathbb{A}^n$, che si chiama anche *carta*. Ma le coordinate omogenee danno una formula che non dipende dalla carta.

::: definition def:tspc-projective (Spazio tangente proiettivo)
Lo **spazio tangente proiettivo** di $X$ in $p = [a]$ è il sottospazio lineare
$$ \mathbb{T}_pX = \Big\{ [v] \in \mathbb{P}^n : \sum_{j = 0}^n \frac{\partial F}{\partial x_j}(a) \, v_j = 0 \text{ per tutte le forme } F \in I(X) \Big\} . $$
:::

::: lean def:tspc-projective
:::

Un altro vettore $a$ per $p$ moltiplica ogni equazione per una costante. Come prima, basta che le forme generino $I(X)$. Il punto $p$ appartiene a $\mathbb{T}_pX$ per l'identità di Eulero: una forma $F$ di grado $d$ soddisfa
$$ \sum_{j = 0}^n x_j \frac{\partial F}{\partial x_j} = d \cdot F . $$ {#eq:tspc-euler}
Per un monomio il primo membro conta le sue variabili, e queste sono $d$.

::: lemma lem:tspc-chart (Lo spazio tangente in una carta) {lean="none: Mathlib has no projective closure of an affine subspace, so the comparison of the projective and affine tangent spaces has no statement there"}
Sia $p \in X \cap U_0$. Allora $\mathbb{T}_pX$ è la chiusura proiettiva dello spazio affine $p + T_p(X \cap U_0)$ in $U_0 = \mathbb{A}^n$. In particolare $\dim \mathbb{T}_pX = \dim T_pX$.
:::

::: proof
Sia $a = (1, a_1, \dots, a_n)$. L'ideale di $X \cap U_0$ è formato dai polinomi $f(x_1, \dots, x_n) = F(1, x_1, \dots, x_n)$ per le forme $F \in I(X)$. Infatti un $f$ di questo tipo si annulla su $X \cap U_0$. Viceversa, se $f$ si annulla lì, allora $x_0f^{\mathrm{h}}$ si annulla su $X$. Per $j \ge 1$ si ha $\partial f/\partial x_j(a_1, \dots, a_n) = \partial F/\partial x_j(a)$. Per l'@eq:tspc-euler e $F(a) = 0$, ottieni $\partial F/\partial x_0(a) = -\sum_{j \ge 1} a_j \, \partial F/\partial x_j(a)$. Quindi l'equazione di $F$ nella @def:tspc-projective è
$$ \sum_{j = 1}^n \frac{\partial f}{\partial x_j}(a_1, \dots, a_n) \, (v_j - a_jv_0) = 0 . $$
Per $v_0 = 1$ queste sono le equazioni di $p + T_p(X \cap U_0)$. Le equazioni definiscono un sottospazio lineare di $\mathbb{P}^n$ che contiene $p \in U_0$, quindi è la chiusura della sua parte in $U_0$.
:::

Quindi $X$ è liscia in $p$ esattamente quando $\dim \mathbb{T}_pX = \dim_p X$, e possiamo verificarlo con coordinate omogenee. Con una sola equazione si arriva a questo. Chiamiamo *forma liscia* una forma $F$ di grado $d \ge 1$ in $x_0, \dots, x_n$ se $F$ e tutte le sue derivate parziali non hanno uno zero comune in $\mathbb{P}^n$. Altrimenti è una *forma singolare*.

::: proposition prop:tspc-smooth-form (Forme lisce) {lean="none: Mathlib has no Jacobian criterion for hypersurfaces and no smooth hypersurfaces in P^n, so this criterion has no statement there"}
Sia $n \ge 1$ e sia $F$ una forma di grado $d \ge 1$. Allora $F$ è una forma liscia esattamente quando $F$ non ha fattori multipli e l'ipersuperficie $V(F)$ è una varietà liscia. Per una forma liscia, $I(V(F)) = (F)$ e $V(F)$ ha dimensione pura $n - 1$.
:::

::: proof
Se $F = G^2H$ con $\deg G \ge 1$, allora $F$ e le sue derivate si annullano su $V(G)$, che non è vuoto. Quindi una forma liscia non ha fattori multipli. Ora supponi che $F$ non abbia fattori multipli. Allora $V(F)$ non è vuoto e ha dimensione pura $n - 1$ (@thm:vdim-hypersurface). Per il @thm:pvar-nullstellensatz l'ideale $I(V(F))$ è il radicale di $(F)$. Per la fattorizzazione unica in $k[x_0, \dots, x_n]$ questo coincide con $(F)$. Quindi $\mathbb{T}_pV(F)$ è dato da una sola equazione e la sua dimensione è $n - 1$ esattamente quando qualche $\partial F/\partial x_j$ non è $0$ in $p$.
:::

::: example ex:tspc-fermat (La superficie cubica di Fermat)
Sia $F = x^3 + y^3 + z^3 + w^3$. Le derivate parziali sono $3x^2, 3y^2, 3z^2, 3w^2$. Se $\operatorname{char} k \ne 3$, non hanno uno zero comune in $\mathbb{P}^3$. Quindi $F$ è una forma liscia e $V(F)$ è una superficie liscia. Se $\operatorname{char} k = 3$, allora $F = (x + y + z + w)^3$. La forma è singolare in ogni punto di $V(F)$. L'insieme $V(F)$ è allora un piano. Quindi la cubica di Fermat è liscia esattamente quando la caratteristica non è $3$.
:::

Se $d$ non è $0$ in $k$, uno zero comune delle derivate è anche uno zero di $F$ (@exr:tspc-euler). Altrimenti questo può non valere.

::: pitfall pit:tspc-euler (Identità di Eulero in caratteristica $p$)
Supponi $\operatorname{char} k = 2$ e $F = x^2 + yz$ in $\mathbb{P}^2$. Le derivate parziali sono $0$, $z$ e $y$. Hanno lo zero comune $[1 : 0 : 0]$. Ma lì $F = 1$, quindi il punto non appartiene alla conica e $F$ è una forma liscia. Se la caratteristica divide il grado, controlla sempre anche $F = 0$.
:::

## Sezioni iperpiane generali

Un piano generale taglia una quadrica liscia in $\mathbb{P}^3$ in una conica liscia. Solo i piani tangenti fanno eccezione: la tagliano in due rette (@fig:tspc-bertini). I piani cattivi formano una famiglia di dimensione $2$, uno per ogni punto, mentre la famiglia di tutti i piani ha dimensione $3$.

Un iperpiano $c_0x_0 + \dots + c_nx_n = 0$ di $\mathbb{P}^n$ è un punto $[c_0 : \dots : c_n]$ dello *spazio proiettivo duale* $\check{\mathbb{P}}^n$, un'altra copia di $\mathbb{P}^n$. Diciamo che un iperpiano *generale* ha una proprietà se esiste un sottoinsieme aperto non vuoto di $\check{\mathbb{P}}^n$ in cui tutti gli iperpiani ce l'hanno.

::: figure fig:tspc-bertini {fig=g7-tspc-bertini width=0.95}
Sezioni piane della quadrica $x^2 + y^2 - z^2 = 1$. A sinistra: un piano generale la taglia in una conica liscia. A destra: il piano tangente in $p$ la taglia in due rette che si incontrano in $p$.
:::

::: theorem thm:tspc-bertini (Teorema di Bertini) {lean="none: Mathlib has no theorem on the dimension of fibres and no incidence varieties of hyperplanes, which Bertini's theorem needs"}
Sia $X \subseteq \mathbb{P}^n$ una varietà proiettiva liscia e irriducibile di dimensione $r \ge 1$. Esiste un insieme aperto non vuoto $U \subseteq \check{\mathbb{P}}^n$ tale che per ogni iperpiano $H \in U$ la varietà $X \cap H$ è non vuota e liscia, di dimensione pura $r - 1$.
:::

Il **teorema di Bertini** vale in ogni caratteristica. La dimostrazione conta le coppie formate da un punto e un iperpiano cattivo.

::: proof
Sia $Z = \{ (p, H) \in X \times \check{\mathbb{P}}^n : \mathbb{T}_pX \subseteq H \}$.

*L'insieme $Z$ è chiuso.* Siano $F_1, \dots, F_m$ le forme che generano $I(X)$ e sia $J(a)$ la matrice delle loro derivate parziali in $p = [a]$. Il suo rango è $n - r$, poiché $X$ è liscia. L'iperpiano con vettore dei coefficienti $c$ contiene $\mathbb{T}_pX$ esattamente quando $c$ è una combinazione delle righe di $J(a)$. Questo significa che la matrice $J(a)$ con la riga aggiuntiva $c$ ha rango al più $n - r$. Quindi tutti i minori di ordine $n - r + 1$ si annullano, e sono polinomi omogenei in $a$ e in $c$. Per la @prop:mrat-product definiscono un sottoinsieme chiuso di $X \times \check{\mathbb{P}}^n$.

*La sua dimensione.* La fibra di $Z \to X$ sopra $p$ è formata dai $c \ne 0$ nello spazio delle righe di $J(a)$. È uno spazio lineare di dimensione $n - r - 1$. Se $r = n$, è vuoto. Sia $Z'$ una componente di $Z$. Per il @thm:vdim-fibres, per l'applicazione da $Z'$ alla chiusura della sua immagine in $X$, si ha $\dim Z' \le r + (n - r - 1) = n - 1$. Quindi $\dim Z \le n - 1$.

*Gli iperpiani cattivi.* L'immagine di $Z$ in $\check{\mathbb{P}}^n$ è chiusa (per il @cor:mrat-image) e la sua dimensione è al più $n - 1$. Quindi il suo complementare $U$ è aperto e non vuoto.

*Gli iperpiani buoni.* Sia $H \in U$. Allora $X \not\subseteq H$, altrimenti $\mathbb{T}_pX \subseteq H$ per ogni $p \in X$. Per il @thm:vdim-hypersurface, $X \cap H$ non è vuoto e ha dimensione pura $r - 1$. Sia $p \in X \cap H$. Lo spazio $\mathbb{T}_pX$ non è contenuto in $H = \mathbb{T}_pH$. In una carta questo dice che $T_pX$ non è contenuto nell'iperpiano $T_pH$ di $T_p\mathbb{P}^n$. Quindi la loro somma è $T_p\mathbb{P}^n$, e $X$ e $H$ si incontrano trasversalmente in $p$. Per la @prop:tspc-transversal $p$ è un punto liscio di $X \cap H$.
:::

Se $X$ è un punto, un iperpiano generale non lo incontra, quindi supponi $r \ge 1$. Se $X$ sta in un iperpiano $H_0$, allora $H_0$ è uno degli iperpiani cattivi. Il teorema non afferma che $X \cap H$ sia irriducibile. Una retta generale incontra una conica liscia in due punti, e questi formano una varietà liscia di dimensione $0$. Per $r \ge 2$ la sezione è di nuovo irriducibile [@hartshorne1977], ma noi non usiamo questo fatto.

Le forme di grado $d$ su $X$ sono forme lineari dopo l'embedding di Veronese (@prop:mrat-veronese). Quindi il teorema vale anche per le sezioni con un'ipersuperficie generale di grado $d$.

## Ipersuperfici generali

Le forme di grado $d$ in $x_0, \dots, x_n$, a meno di fattori costanti, sono i punti di uno spazio proiettivo $\mathbb{P}^N$ con $N = \binom{n + d}{d} - 1$. Quanti di questi sono singolari?

::: proposition prop:tspc-general-hypersurface (Le forme lisce sono generali) {lean="none: Mathlib has no discriminant of forms of degree d and no incidence variety of singular forms, so this statement is not there"}
Sia $n \ge 1$ e $d \ge 1$. Le forme lisce formano un sottoinsieme aperto non vuoto di $\mathbb{P}^N$. Se $d \ge 2$, le forme singolari formano un sottoinsieme chiuso irriducibile di dimensione $N - 1$ e sono l'insieme degli zeri di un polinomio nei coefficienti.
:::

::: proof
Per $d = 1$ tutte le forme sono lisce. Sia $d \ge 2$ e sia $\Sigma \subseteq \mathbb{P}^n \times \mathbb{P}^N$ l'insieme delle coppie $(p, F)$ tali che $F$ e tutte le sue derivate si annullano in $p$. È chiuso. Considera la fibra sopra $p = [1 : 0 : \dots : 0]$. Il valore in $p$ è il coefficiente di $x_0^d$ in $F$ e per $i \ge 1$ il valore di $\partial F/\partial x_i$ è il coefficiente di $x_0^{d - 1}x_i$. Il valore di $\partial F/\partial x_0$ è $d$ volte il primo numero. Quindi la fibra è data dall'annullarsi di $n + 1$ coefficienti. È uno spazio lineare di dimensione $N - n - 1 \ge 0$, in ogni caratteristica. Un cambio lineare di coordinate porta ogni punto in ogni altro punto e mantiene la condizione. Quindi tutte le fibre sono irriducibili di questa dimensione. Per il @thm:vdim-irreducible $\Sigma$ è irriducibile e $\dim \Sigma = n + N - n - 1 = N - 1$.

L'insieme $D \subseteq \mathbb{P}^N$ delle forme singolari è l'immagine di $\Sigma$. Quindi è chiuso e irriducibile, e $\dim D \le N - 1$. Quindi esistono forme lisce, per ogni $n \ge 1$ e $d \ge 1$.

*La dimensione di $D$.* Cerchiamo una forma con esattamente un punto singolare. Sia $G$ una forma liscia di grado $d$ nelle variabili $x_1, \dots, x_n$, e poni $F = G$ come forma in $x_0, \dots, x_n$. Per $n = 1$ prendiamo $G = x_1^d$. Se $F$ è singolare in $[v_0 : v_1 : \dots : v_n]$, allora $G$ e le sue derivate si annullano in $(v_1, \dots, v_n)$. Quindi questo vettore è $0$ e il punto è $[1 : 0 : \dots : 0]$. Quindi la fibra di $\Sigma \to D$ sopra $F$ è un punto. Per la parte 1 del @thm:vdim-fibres la sua dimensione è almeno $\dim \Sigma - \dim D$. Quindi $\dim D = N - 1$. Per l'@exr:vdim-codimension-one l'insieme chiuso $D$ è l'insieme degli zeri di una forma su $\mathbb{P}^N$.
:::

Per $n = 1$ e $d = 2$ la forma è $ax^2 + bxy + cy^2$. È singolare esattamente quando è un quadrato, e l'equazione di $D$ è $b^2 - 4ac = 0$. In caratteristica $2$ questo diventa $b^2 = 0$, quindi $D$ è la retta $b = 0$ in $\mathbb{P}^2$, sempre di dimensione $N - 1 = 1$. In generale il polinomio di $D$ è detto *discriminante*. Un programma può cercare punti singolari con coordinate in un campo finito.

::: algorithm alg:tspc-singular (Punti singolari su un campo finito)
*Input:* una forma $F$ in $n + 1$ variabili su $\mathbb{F}_p$, data dai suoi termini. *Output:* i punti singolari della forma con coordinate in $\mathbb{F}_p$.

1. Considera i punti di $\mathbb{P}^n(\mathbb{F}_p)$, ognuno con la prima coordinata non nulla uguale a $1$.
2. Tieni il punto se $F$ e tutte le sue derivate parziali si annullano lì.
:::

`Points(n, p)` elenca i punti e `Partial(f, i)` è la derivata rispetto a $x_i$.

```go file=examples/G7/tangent/tangent.go region=singular
var sing [][]int
for _, a := range Points(n, p) {
    ok := Eval(f, a, p) == 0
    for i := range a {
        ok = ok && Eval(Partial(f, i), a, p) == 0
    }
    if ok {
        sing = append(sing, a)
    }
}
return sing
```

Per la superficie cubica di Fermat il programma non trova alcun punto singolare su $\mathbb{F}_2$, $\mathbb{F}_5$ e $\mathbb{F}_7$, e trova tutti i $13$ punti del piano $x + y + z + w = 0$ su $\mathbb{F}_3$. Una risposta vuota non è una dimostrazione di liscezza. Un punto singolare può avere le coordinate in un campo più grande, come nell'@exr:tspc-cubic-count.

::: check chk:tspc-bertini
1. Sia $X = V(xz - y^2) \subseteq \mathbb{P}^2$. Trova $\mathbb{T}_pX$ in $p = [1 : 1 : 1]$ e tutte le rette $H$ per cui $X \cap H$ è un solo punto, in caratteristica diversa da $2$.
2. Per quali $d$ e in quali caratteristiche $x^d + y^d + z^d$ è una forma liscia?
3. Sia $X \subseteq \mathbb{P}^3$ il cono $xz = y^2$. Dimostra che una sezione piana generale è liscia, benché $X$ sia singolare. Perché la dimostrazione del @thm:tspc-bertini non si applica?
:::
