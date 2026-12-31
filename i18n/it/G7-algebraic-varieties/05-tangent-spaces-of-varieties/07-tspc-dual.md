---
title: La curva duale e la liscezza generica
source: content/G7-algebraic-varieties/05-tangent-spaces-of-varieties/07-tspc-dual.md
source_hash: "2609be5b"
translator: agent
reviewed_by: ""
---

## La curva delle tangenti

Quando un punto percorre una curva in $\mathbb{P}^2$, la sua tangente percorre una curva nel piano duale $\check{\mathbb{P}}^2$.

::: definition def:tspc-dual (Varietà duale)
Sia $X \subsetneq \mathbb{P}^n$ una varietà proiettiva irriducibile. La **varietà duale** $X^* \subseteq \check{\mathbb{P}}^n$ è la chiusura dell'insieme di tutti gli iperpiani che contengono $\mathbb{T}_pX$ per un qualche punto liscio $p$ di $X$. Se $X$ è una curva in $\mathbb{P}^2$, chiamiamo $X^*$ la **curva duale**.
:::

::: lean def:tspc-dual
:::

Gli iperpiani cattivi nella dimostrazione del @thm:tspc-bertini sono i punti di $X^*$. Per una conica possiamo trovare $X^*$ con una matrice. In caratteristica diversa da $2$, scriviamo la forma quadratica come $v^{\mathsf{T}}Av$ con una matrice simmetrica $A$. Le derivate della forma in $v$ sono le componenti di $2Av$. Se sono tutte nulle, allora anche $v^{\mathsf{T}}Av = 0$. Quindi la forma è liscia esattamente quando $A$ è invertibile, e allora la conica è irriducibile (@thm:pvar-quadrics).

::: proposition prop:tspc-dual-conic (La duale di una conica) {lean="none: the dual of a conic needs the tangent lines of a conic and the closure in the dual plane, a computation with Projectivization that Mathlib does not give as a short proof"}
Sia $\operatorname{char} k \ne 2$, e sia $C = \{ [v] \in \mathbb{P}^2 : v^{\mathsf{T}}Av = 0 \}$ con una matrice simmetrica invertibile $A$. Allora
$$ C^* = \{ [w] \in \check{\mathbb{P}}^2 : w^{\mathsf{T}}A^{-1}w = 0 \} , $$
e $C^{**} = C$.
:::

::: proof
Il vettore $2Av$ delle derivate parziali in $v$ non è $0$. Quindi la retta tangente in $[v]$ ha vettore dei coefficienti $w = Av$. L'applicazione $[v] \mapsto [Av]$ è un isomorfismo $\mathbb{P}^2 \to \check{\mathbb{P}}^2$ e $w^{\mathsf{T}}A^{-1}w = v^{\mathsf{T}}Av$. Quindi l'insieme delle rette tangenti è la conica a destra, ed è già chiuso. La matrice di $C^*$ è $A^{-1}$, quindi la matrice di $C^{**}$ è $A$.
:::

L'equazione $C^{**} = C$ ha un significato geometrico (@fig:tspc-dual). I punti $q$ di $\mathbb{P}^2$ sono le rette del piano duale. Una retta così è tangente a $C^*$ esattamente quando $q$ appartiene a $C$. Quindi una conica è determinata dalle sue tangenti.

::: figure fig:tspc-dual {fig=g7-tspc-dual width=0.95}
La conica $x^2 + 4y^2 = 1$ e la sua duale $u^2 + v^2/4 = 1$, dove $(u, v)$ è la retta $ux + vy = 1$. Tre tangenti a sinistra sono tre punti a destra. Le due tangenti per $q$ danno due punti sulla retta che corrisponde a $q$.
:::

Per calcolare con interi o in un campo finito usiamo la matrice aggiunta $\operatorname{adj} A$ al posto di $A^{-1} = \operatorname{adj} A/\det A$. Dà la stessa conica.

::: algorithm alg:tspc-dual (Conica duale)
*Input:* una matrice simmetrica $3 \times 3$ $A$ su $\mathbb{F}_p$ con $p \ne 2$ e $\det A \ne 0$. *Output:* la matrice della conica duale.

1. Calcola i nove cofattori di $A$. L'elemento in riga $i$ e colonna $j$ è il cofattore di $a_{ji}$.
:::

La funzione `mod` riduce modulo $p$.

```go file=examples/G7/tangent/tangent.go region=dual
var b [3][3]int
for i := range 3 {
    for j := range 3 {
        i1, i2 := (i+1)%3, (i+2)%3 // the other two rows
        j1, j2 := (j+1)%3, (j+2)%3 // the other two columns
        b[j][i] = mod(a[i1][j1]*a[i2][j2]-a[i1][j2]*a[i2][j1], p)
    }
}
return b
```

Gli indici modulo $3$ danno i segni dei cofattori. Se applichiamo il programma due volte, otteniamo $\operatorname{adj}(\operatorname{adj} A) = \det(A) \cdot A$, che è di nuovo la conica $C$.

In caratteristica $2$ la proposizione non vale. Sia $F$ una forma quadratica liscia in tre variabili e $C = V(F)$. Le derivate di $F$ in $v$ formano un vettore $Bv$, dove $B$ è simmetrica con zeri sulla diagonale, poiché la derivata di $x^2$ è $0$. Una matrice così di ordine $3$ ha $\det B = 2b_{12}b_{13}b_{23} = 0$. Quindi esiste un vettore $u \ne 0$ con $Bu = 0$. Allora $u^{\mathsf{T}}(Bv) = (Bu)^{\mathsf{T}}v = 0$ per ogni $v$: tutte le tangenti passano per il punto $[u]$. Quindi $C^*$ sta su una retta di $\check{\mathbb{P}}^2$, e $C$ non si può ricavare da essa. Per $xz = y^2$ la tangente in $[a : b : c]$ è $cx + az = 0$, e il punto comune è $[0 : 1 : 0]$ (@fig:tspc-char2).

::: figure fig:tspc-char2 {fig=g7-tspc-char2 width=0.62}
La conica $xz = y^2$ sul campo $\mathbb{F}_4 = \{ 0, 1, \omega, \omega^2 \}$, nella carta $z = 1$, con la retta all'infinito in alto. Ha cinque punti. Le loro cinque tangenti passano per un punto comune, che non appartiene alla conica.
:::

In caratteristica $0$ vale l'uguaglianza $X^{**} = X$ per ogni varietà proiettiva irriducibile $X \subsetneq \mathbb{P}^n$ con $X \ne \emptyset$. Questo è il teorema di bidualità (@exr:tspc-biduality).

## Fibre generali

Sia $\varphi : X \to Y$ un morfismo con $X$ liscia. Le fibre generali sono lisce?

::: example ex:tspc-cusp-family (Una famiglia di cuspidi)
Sia $\varphi : \mathbb{A}^2 \to \mathbb{A}^1$, $\varphi(x, y) = y^2 - x^3$. La fibra sopra $t$ è la curva $y^2 = x^3 + t$, e il suo ideale è generato da $y^2 - x^3 - t$. Le derivate sono $-3x^2$ e $2y$.

- Se $\operatorname{char} k \ne 2, 3$, un punto singolare ha $x = y = 0$, e quindi $t = 0$. Quindi solo la fibra sopra $0$ è singolare.
- Sia $\operatorname{char} k = 3$ e $\tau^3 = t$. Allora $x^3 + t = (x + \tau)^3$. La fibra è la cuspide $y^2 = (x + \tau)^3$ con il punto singolare $(-\tau, 0)$, per ogni $t$.
- Sia $\operatorname{char} k = 2$ e $\tau^2 = t$. Allora $y^2 - t = (y - \tau)^2$. La fibra è la cuspide $(y - \tau)^2 = x^3$ con il punto singolare $(0, \tau)$, per ogni $t$.

Quindi in caratteristica $2$ e $3$ ogni fibra è singolare, benché il piano sia liscio.
:::

::: lemma lem:tspc-generic-surjective (Suriettiva in un punto generale) {lean="none: Mathlib has no separable function fields of varieties and no differentials of morphisms of varieties, so this lemma has no statement there"}
Sia $\operatorname{char} k = 0$, e sia $\varphi : X \to Y$ un morfismo dominante tra varietà quasi-proiettive irriducibili. Esiste un insieme aperto non vuoto di punti lisci $p$ di $X$ tale che $\varphi(p)$ sia un punto liscio di $Y$ e $d_p\varphi$ sia suriettiva.
:::

::: proof
Sia $r = \dim X$ e $s = \dim Y$. Possiamo sostituire $Y$ con un insieme aperto affine non vuoto di punti lisci, e $X$ con un insieme aperto affine non vuoto di punti lisci nella sua controimmagine. Consideriamo $k(Y)$ come sottocampo di $k(X)$ con $\varphi^*$. Tra i generatori di $k[Y]$ c'è una base di trascendenza $t_1, \dots, t_s$ di $k(Y)$. Con opportuni elementi $t_{s + 1}, \dots, t_r$ di $k[X]$ diventa una base di trascendenza di $k(X)$. Siano $x_1, \dots, x_m$ le coordinate su $X$. Ogni $x_j$ è algebrico su $k(t_1, \dots, t_r)$. Sia $P_j(T_1, \dots, T_r, U)$ un polinomio con $P_j(t_1, \dots, t_r, x_j) = 0$ in $k(X)$ di grado positivo in $U$, e sia questo grado il più piccolo possibile. Poiché $\operatorname{char} k = 0$, la derivata $\partial P_j/\partial U$ non è il polinomio nullo. Sia $e_j = \partial P_j/\partial U(t_1, \dots, t_r, x_j)$. Se $\partial P_j/\partial U$ ha grado positivo in $U$, allora $e_j \ne 0$ in $k(X)$, perché il grado di $P_j$ era il più piccolo possibile. Altrimenti è un polinomio non nullo in $T_1, \dots, T_r$. Allora $e_j \ne 0$, perché $t_1, \dots, t_r$ sono algebricamente indipendenti.

I punti $p \in X$ con $e_j(p) \ne 0$ per ogni $j$ formano un insieme aperto non vuoto. Sia $p$ uno di essi e sia $v \in T_pX$ un vettore tale che $d_pt_i(v) = 0$ per ogni $i$. Applica $d_p$ a $P_j(t_1, \dots, t_r, x_j) = 0$ e ottieni $e_j(p) \, d_px_j(v) = 0$. Quindi tutte le coordinate di $v$ sono $0$. Quindi le $r$ forme lineari $d_pt_1, \dots, d_pt_r$ sullo spazio $r$-dimensionale $T_pX$ non hanno zero comune diverso da $0$, e sono linearmente indipendenti. Per $i \le s$ si ha $d_pt_i = d_{\varphi(p)}t_i \circ d_p\varphi$ per la regola della catena. Quindi $d_p\varphi$ ha rango almeno $s$. Inoltre $s = \dim T_{\varphi(p)}Y$, poiché $\varphi(p)$ è un punto liscio.
:::

La caratteristica $0$ entra in gioco in un solo punto: la derivata $\partial P_j/\partial U$ non è $0$. Per l'applicazione di Frobenius $x \mapsto t = x^p$ la relazione è $P(T, U) = U^p - T$, e $\partial P/\partial U = 0$.

::: theorem thm:tspc-generic-smooth (Liscezza generica) {lean="none: Mathlib has no morphisms of varieties with differentials and no theorem on the dimension of fibres, so generic smoothness has no statement there"}
Sia $\operatorname{char} k = 0$. Sia $\varphi : X \to Y$ un morfismo dominante tra varietà quasi-proiettive irriducibili, con $X$ liscia, $r = \dim X$ e $s = \dim Y$. Esiste un insieme aperto non vuoto $V \subseteq Y$ di punti lisci di $Y$ tale che per ogni $q \in V$ la fibra $\varphi^{-1}(q)$ sia non vuota e liscia, di dimensione pura $r - s$. In ogni punto $p$ di una fibra così $d_p\varphi$ è suriettiva, con nucleo $T_p\varphi^{-1}(q)$.
:::

::: proof
Possiamo sostituire $Y$ con il suo insieme aperto di punti lisci e $X$ con la controimmagine. Sia $W \subseteq X$ l'insieme dei punti $p$ dove il rango di $d_p\varphi$ è minore di $s$.

*$W$ è chiuso.* Questo si può verificare in aperti affini, con $X \subseteq \mathbb{A}^m$ e $\varphi$ dato da polinomi. Sia $J(p)$ la matrice dell'@eq:tspc-kernel per $X$, e sia $M(p)$ la matrice @eq:tspc-jacobian di $\varphi$. Il nucleo di $d_p\varphi$ è il nucleo comune di $J(p)$ e $M(p)$. Quindi $d_p\varphi$ ha rango minore di $s$ esattamente quando la matrice con le righe di $J(p)$ e $M(p)$ ha rango minore di $m - r + s$. Questa è una condizione sui minori.

*Nessuna componente di $W$ domina $Y$.* Sia $W'$ una componente di $W$, e supponi che $\varphi(W')$ sia denso in $Y$. Per il @lem:tspc-generic-surjective applicato a $W' \to Y$ esiste un punto $p \in W'$ tale che $T_pW' \to T_{\varphi(p)}Y$ sia suriettiva. Questa applicazione è la restrizione di $d_p\varphi$ a $T_pW' \subseteq T_pX$. Quindi $d_p\varphi$ è suriettiva, e il suo rango è $s$. Questo contraddice $p \in W$.

*L'insieme $V$.* Per il @thm:vdim-fibres esiste un insieme aperto non vuoto sopra il quale le fibre sono non vuote di dimensione pura $r - s$. Da questo togliamo le chiusure delle immagini delle componenti di $W$, che sono in numero finito, e chiamiamo il resto $V$. Sia $q \in V$, $F = \varphi^{-1}(q)$ e $p \in F$. Allora $p \notin W$, quindi $d_p\varphi$ è suriettiva e il suo nucleo ha dimensione $r - s$. Per l'@eq:tspc-dim-bound e la @prop:tspc-fibre,
$$ r - s = \dim_p F \le \dim T_pF \le \dim \ker d_p\varphi = r - s . $$
Quindi $F$ è liscia in $p$, e $T_pF$ è il nucleo.
:::

La @fig:tspc-generic confronta la caratteristica $0$ con l'@ex:tspc-cusp-family.

::: figure fig:tspc-generic {fig=g7-tspc-generic width=0.95}
A sinistra: le fibre $x^2 + y^2 = t$ in caratteristica $0$. Solo la fibra sopra $0$ è singolare. A destra: sopra $\overline{\mathbb{F}}_2$ tutte le fibre di $y^2 - x^3$ sono cuspidi, disegnate come schizzo. L'insieme $W$ è la retta $x = 0$, e domina la base.
:::

Nell'esempio in caratteristica $2$ il differenziale di $\varphi$ è $(x^2, 0)$. È suriettivo in un punto generale, quindi la conclusione del lemma è vera per il piano. Ma $W$ è la retta $x = 0$, e $\varphi$ è l'applicazione di Frobenius $y \mapsto y^2$ su questa retta. Quindi il lemma non vale per $W$.

In caratteristica $0$ possiamo usare il @thm:tspc-generic-smooth per portare varietà in posizione trasversale. Siano $X$ e $Y$ sottovarietà lisce di $\mathbb{P}^n$ e $g$ una matrice generale in $\mathrm{GL}_{n + 1}(k)$. Allora $gX$ e $Y$ si incontrano trasversalmente. Questo teorema di Kleiman è l'@exr:tspc-kleiman.

::: check chk:tspc-dual
1. Trova la curva duale della conica $xz = y^2$ in caratteristica diversa da $2$, e verifica che la tangente in $[1 : 1 : 1]$ dà un suo punto.
2. Qual è la varietà duale di un punto di $\mathbb{P}^n$, e qual è la varietà duale di una retta in $\mathbb{P}^2$?
3. Sia $\varphi : \mathbb{A}^2 \to \mathbb{A}^1$, $\varphi(x, y) = xy$. Trova l'insieme $W$ della dimostrazione e il più grande $V$ possibile, in ogni caratteristica.
:::
