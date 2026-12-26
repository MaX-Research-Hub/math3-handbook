---
title: Algebre di gruppo a mano
source: content/A6-modules/11-artin-wedderburn/06-artw-group-algebras.md
source_hash: "57c0ea08"
translator: agent
reviewed_by: ""
---

## Gruppi ciclici sui razionali e sui reali

Per un gruppo finito $G$ e un campo $k$ con $\operatorname{char} k \nmid |G|$, il teorema di Maschke afferma che $k[G]$ è semisemplice [@maschke1899]. Il Capitolo 10 lo ha enunciato e A8 ne dà la dimostrazione. Quindi $k[G]$ è un prodotto di anelli di matrici per il @thm:artw-artin-wedderburn. Questa sezione determina il prodotto per gruppi piccoli, a mano e con i programmi di `examples/A6/wedderburn`.

Per un gruppo ciclico, il @thm:ssm-cyclic-group dà $\mathbb{Q}[C_n] \cong \prod_{d \mid n} \mathbb{Q}[x]/(\Phi_d)$. Poiché $\Phi_d$ è il polinomio minimo di $\zeta_d$ (@thm:cycl-irreducible), ogni fattore è un campo:
$$ \mathbb{Q}[C_n] \cong \prod_{d \mid n} \mathbb{Q}(\zeta_d) , \qquad n = \sum_{d \mid n} \varphi(d) . $$ {#eq:artw-qcn}
Tutti gli $n_i$ valgono $1$, e i $D_i$ sono campi. Per $n = 12$ i gradi sono $1, 1, 2, 2, 2, 4$ (@fig:artw-qcn). I campi $\mathbb{Q}(\zeta_3)$ e $\mathbb{Q}(\zeta_6)$ sono uguali, poiché $\zeta_6 = -\zeta_3^2$. Eppure sono due fattori, corrispondenti a due moduli semplici non isomorfi: un generatore $g$ di $C_{12}$ agisce sull'uno come $\zeta_3$ e sull'altro come $\zeta_6$. Quindi i $D_i$ nel @thm:artw-artin-wedderburn possono ripetersi.

::: figure fig:artw-qcn {fig=a6-artw-qcn width=1.0}
L'anello $\mathbb{Q}[C_{12}]$ come prodotto di sei campi $\mathbb{Q}(\zeta_d)$, uno per ogni divisore $d$ di $12$, con $\zeta_1 = 1$, $\zeta_2 = -1$ e $\zeta_4 = i$. La larghezza di ogni casella è il grado $\varphi(d)$, e la somma delle larghezze è $12$.
:::

Su $\mathbb{R}$ il polinomio $x^n - 1$ ha le radici reali $1$ e $-1$ quando $n$ è pari. Le altre radici formano coppie $\zeta, \bar\zeta$, ciascuna con il fattore irriducibile $x^2 - 2\cos(2\pi j/n) x + 1$, e $\mathbb{R}[x]$ modulo un fattore di questo tipo è $\mathbb{C}$. Per il teorema cinese dei resti (@thm:rcrt-crt),
$$ \mathbb{R}[C_n] \cong \mathbb{R}^a \times \mathbb{C}^b , \qquad a + 2b = n , $$
con $a = 1$ per $n$ dispari e $a = 2$ per $n$ pari. Per esempio $\mathbb{R}[C_{12}] \cong \mathbb{R}^2 \times \mathbb{C}^5$. Ogni fattore $\mathbb{Q}(\zeta_d)$ con $d \geq 3$ dell'@eq:artw-qcn dà $\varphi(d)/2$ fattori $\mathbb{C}$.

## Il gruppo simmetrico $S_3$

Sia $S_3$ il gruppo delle permutazioni delle coordinate di $k^3$, e sia $V = \{ v \in k^3 : v_1 + v_2 + v_3 = 0 \}$, con la base standard $b_1, b_2, b_3$ di $k^3$ e la base $u_1 = b_1 - b_2$, $u_2 = b_2 - b_3$ di $V$. Per la trasposizione $t = (1\,2)$ e il $3$-ciclo $c = (1\,2\,3)$ si ottiene $tu_1 = -u_1$, $tu_2 = u_1 + u_2$, $cu_1 = u_2$ e $cu_2 = -u_1 - u_2$. Quindi
$$ \rho(t) = \begin{bmatrix} -1 & 1 \\ 0 & 1 \end{bmatrix} , \qquad \rho(c) = \begin{bmatrix} 0 & -1 \\ 1 & -1 \end{bmatrix} , \qquad \rho(tc) = \begin{bmatrix} 1 & 0 \\ 1 & -1 \end{bmatrix} . $$
Gli altri due moduli hanno dimensione $1$. Sul modulo banale $\varepsilon(g) = 1$ per ogni $g$, e sul modulo segno $g$ agisce come $\operatorname{sgn}(g) = \pm 1$.

::: proposition prop:artw-cs3 (L'algebra di gruppo di $S_3$) {lean="none: the isomorphism needs explicit matrices for the representation of dimension 2 and a dimension count, a long computation that is not in Lean yet"}
Sia $k$ uguale a $\mathbb{Q}$, $\mathbb{R}$ o $\mathbb{C}$. L'applicazione $\theta : x \mapsto (\varepsilon(x), \operatorname{sgn}(x), \rho(x))$ è un isomorfismo
$$ k[S_3] \cong k \times k \times M_2(k) . $$
Il modulo banale, il modulo segno e $V$, di dimensione $2$, sono i moduli semplici di $k[S_3]$, e $6 = 1^2 + 1^2 + 2^2$.
:::

::: proof
L'applicazione $\theta$ è un omomorfismo di anelli, poiché $\varepsilon$, $\operatorname{sgn}$ e $\rho$ rispettano i prodotti. Sia $e_1 = \tfrac{1}{6} \sum_g g$, $e_2 = \tfrac{1}{6} \sum_g \operatorname{sgn}(g) g$ e $e_3 = 1 - e_1 - e_2 = \tfrac{1}{3}(2 - c - c^2)$. Per $v \in V$, il vettore $w = \sum_g gv$ è fissato da $c$, quindi $w_1 = w_2 = w_3$, e $w = 0$ poiché $w \in V$. Dunque $\rho(\sum_g g) = 0$. Allo stesso modo $w = \sum_g \operatorname{sgn}(g) gv$ soddisfa $hw = \operatorname{sgn}(h) w$, quindi $c$ fissa $w$ e $w = 0$. Poiché $\sum_g \operatorname{sgn}(g) = 0$, si ottiene
$$ \theta(e_1) = (1, 0, 0) , \qquad \theta(e_2) = (0, 1, 0) , \qquad \theta(e_3) = (0, 0, I) . $$
Le matrici $I$, $\rho(t)$, $\rho(c)$, $\rho(tc)$ sono linearmente indipendenti: come vettori $(a_{11}, a_{12}, a_{21}, a_{22})$ il loro determinante è $-3 \neq 0$. Quindi $\rho$ manda $k[S_3]$ su $M_2(k)$, e $\theta(e_3 x) = (0, 0, \rho(x))$ riempie il terzo fattore. Con $\theta(e_1)$ e $\theta(e_2)$, l'applicazione $\theta$ è suriettiva. Entrambi i membri hanno dimensione $6$, quindi $\theta$ è un isomorfismo. I moduli semplici del prodotto sono $k$, $k$ e $k^2$ (@thm:artw-artin-wedderburn), e sono i tre moduli qui sopra.
:::

Su $\mathbb{C}$ questa è la situazione della @fig:artw-opening. La dimostrazione mostra anche che $V$ è semplice, poiché $M_2(k)$ agisce su $k^2$ senza rette invarianti. Gli idempotenti richiedono $1/6$, quindi non esistono su $\mathbb{F}_2$ e $\mathbb{F}_3$. Su $\mathbb{F}_3$ il determinante $-3$ è anche $0$, quindi le quattro matrici non sono più una base. Infatti $\mathbb{F}_2[S_3]$ e $\mathbb{F}_3[S_3]$ non sono semisemplici (@sec:artw-nilpotent).

## Il gruppo dei quaternioni

Sia $Q_8 = \{\pm 1, \pm i, \pm j, \pm k\}$ il gruppo dei quaternioni (@def:cos-quaternion), e poniamo $z = -1 \in Q_8$. In $\mathbb{R}[Q_8]$ l'elemento $z$ è un vettore della base, non il numero $-1$. È centrale con $z^2 = 1$, e gli idempotenti $\tfrac{1}{2}(1 \pm z)$ scompongono l'algebra in due parti (@fig:artw-rq8).

::: proposition prop:artw-rq8 (L'algebra di gruppo reale di $Q_8$) {lean="none: the isomorphism needs the quaternion representation and a dimension count, a long computation that is not in Lean yet"}
$\mathbb{R}[Q_8] \cong \mathbb{R}^4 \times \mathbb{H}$. Quindi $\mathbb{R}[Q_8]$ ha cinque moduli semplici: quattro di dimensione $1$, e $\mathbb{H}$ di dimensione $4$.
:::

::: proof
Sia $e_{\pm} = \tfrac{1}{2}(1 \pm z)$. Sono idempotenti centrali con $e_+ + e_- = 1$ e $e_+ e_- = 0$, quindi $\mathbb{R}[Q_8] = \mathbb{R}[Q_8] e_+ \times \mathbb{R}[Q_8] e_-$ come anelli. L'applicazione $g \mapsto g$ da $Q_8$ nei quaternioni si estende a un omomorfismo di algebre $\psi : \mathbb{R}[Q_8] \to \mathbb{H}$, che manda $z$ nel numero $-1$. È suriettiva, poiché $1, i, j, k$ appartengono all'immagine, e $\psi(e_+) = 0$. Ora $e_-(zg) = -e_- g$, quindi $\mathbb{R}[Q_8] e_-$ è generato da $e_-$, $e_- i$, $e_- j$, $e_- k$. Quindi $\psi$ manda questo fattore, di dimensione al più $4$, su $\mathbb{H}$, ed è un isomorfismo.

L'altro fattore è $\mathbb{R}[Q_8] e_+ \cong \mathbb{R}[Q_8/\langle z \rangle]$, poiché $g \mapsto g\langle z \rangle$ è suriettiva con nucleo $\mathbb{R}[Q_8] e_-$. Il quoziente è $C_2 \times C_2$, generato dalle immagini di $i$ e $j$. I suoi quattro caratteri segno $\chi$, con $\chi(i), \chi(j) \in \{\pm 1\}$, danno un'applicazione $\mathbb{R}[C_2 \times C_2] \to \mathbb{R}^4$. La sua matrice è una matrice $4 \times 4$ di segni con righe ortogonali, quindi è invertibile, e $\mathbb{R}[Q_8] e_+ \cong \mathbb{R}^4$.
:::

::: figure fig:artw-rq8 {fig=a6-artw-rq8 width=0.85}
I cinque fattori di $\mathbb{R}[Q_8]$. L'idempotente $e_+$ dà quattro copie di $\mathbb{R}$, una per ogni scelta di segni per $i$ e $j$. L'idempotente $e_-$ dà $\mathbb{H}$, di dimensione $4$.
:::

Il gruppo diedrale $D_4$ del quadrato ha anch'esso ordine $8$, e l'@exr:artw-d4-q8 mostra che $\mathbb{R}[D_4] \cong \mathbb{R}^4 \times M_2(\mathbb{R})$. Quindi le due algebre di gruppo reali sono diverse: $M_2(\mathbb{R})$ ha il nilpotente non nullo $E_{12}$, mentre $\mathbb{R}^4 \times \mathbb{H}$ non ne ha alcuno. Su $\mathbb{C}$ la differenza scompare, come mostra il teorema seguente.

## La somma dei quadrati

::: theorem thm:artw-sum-of-squares (La somma dei quadrati)
Sia $G$ un gruppo finito. Allora $\mathbb{C}[G] \cong M_{n_1}(\mathbb{C}) \times \dots \times M_{n_r}(\mathbb{C})$, dove $r$ è il numero delle classi di coniugio di $G$, e
$$ |G| = n_1^2 + \dots + n_r^2 . $$ {#eq:artw-sum-of-squares}
Le somme di classe $z_C = \sum_{g \in C} g$, una per ogni classe $C$, formano una base del centro di $\mathbb{C}[G]$.
:::

::: proof
Per il teorema di Maschke $\mathbb{C}[G]$ è un'algebra semisemplice su $\mathbb{C}$. Per il @cor:artw-closed quest'algebra è $\prod_{i=1}^{r} M_{n_i}(\mathbb{C})$ per un opportuno $r$, con $|G| = \sum n_i^2$. Il centro di $M_n(\mathbb{C})$ è $\mathbb{C} I$ (@prop:rng-matrix-center), quindi il centro del prodotto ha dimensione $r$. Sia $x = \sum_g a_g g$. Per $h \in G$, $hxh^{-1} = \sum_g a_g \, hgh^{-1}$. Poiché $G$ genera $\mathbb{C}[G]$, $x$ è centrale esattamente quando commuta con ogni $h \in G$. Poiché $G$ è una base, questo vale esattamente quando $a_{hgh^{-1}} = a_g$ per ogni $g$ e $h$, cioè quando $g \mapsto a_g$ è costante su ogni classe di coniugio (@def:act-conjugacy-class). Le somme di classe sono una base di questi $x$, quindi $r$ è il numero delle classi.
:::

::: lean thm:artw-sum-of-squares
:::

Il modulo banale dà un $n_i = 1$. Per $S_3$, con $3$ classi, $6 = 1 + n_2^2 + n_3^2$ impone $1 + 1 + 4$. I gruppi $D_4$ e $Q_8$ hanno entrambi $5$ classi, di dimensioni $1, 1, 2, 2, 2$. Allora $8 = 1 + n_2^2 + \dots + n_5^2$ impone $8 = 1 + 1 + 1 + 1 + 4$, quindi
$$ \mathbb{C}[D_4] \cong \mathbb{C}[Q_8] \cong \mathbb{C}^4 \times M_2(\mathbb{C}) . $$
I gruppi non sono isomorfi, poiché $D_4$ ha $5$ elementi di ordine $2$ e $Q_8$ ne ha uno (@fig:artw-dimensions). Quindi l'algebra di gruppo complessa non determina il gruppo.

::: figure fig:artw-dimensions {fig=a6-artw-dimensions width=0.95}
I gruppi $D_4$ e $Q_8$. A sinistra, le dimensioni $1, 1, 2, 2, 2$ delle loro classi di coniugio. A destra, i blocchi di $\mathbb{C}[G]$: quattro blocchi $1 \times 1$ e un blocco $2 \times 2$. Le due righe coincidono, benché $D_4$ abbia $5$ elementi di ordine $2$ e $Q_8$ ne abbia $1$.
:::

## Due algoritmi

La dimostrazione del @thm:artw-sum-of-squares dà il centro di un'algebra di gruppo a partire dalle classi. Funziona anche su $\mathbb{Q}$.

::: algorithm alg:artw-center (Il centro di un'algebra di gruppo) {lean="none: the proof that the method is correct needs that the class sums form a basis of the center of the group algebra, which is not in Lean yet"}
Ingressi: la tabella di moltiplicazione di un gruppo finito $G$. Uscita: una base del centro di $\mathbb{Q}[G]$.

1. dividi $G$ in classi di coniugio $C_1, \dots, C_r$
2. per ogni $j$, forma la somma di classe $z_j = \sum_{g \in C_j} g$
3. restituisci $z_1, \dots, z_r$
:::

Il metodo `Center` di `examples/A6/wedderburn` segue l'algoritmo. Verifichiamo inoltre che ogni somma di classe commuti con ogni $h \in G$, e che $r$ sia la dimensione del centro, calcolata come rango:

```go file=examples/A6/wedderburn/wedderburn.go region=center
var sums []Elem
for _, c := range g.Classes() {
    z := g.Zero()
    for _, a := range c {
        z[a].SetInt64(1) // the coefficients are constant on the class
    }
    for h := range g.Elems {
        if !Equal(g.Prod(g.Basis(h), z), g.Prod(z, g.Basis(h))) {
            panic("wedderburn: a class sum is not central")
        }
    }
    sums = append(sums, z)
}
if g.CenterDim() != len(sums) {
    panic("wedderburn: the center has the wrong dimension")
}
return sums
```

Per un gruppo abeliano $G = C_{n_1} \times \dots \times C_{n_k}$ l'anello $\mathbb{Q}[G]$ è commutativo, quindi tutti i suoi fattori sono campi. Ogni fattore $K$ è generato dall'immagine di $G$, un sottogruppo finito di $K^\times$. Questo sottogruppo è ciclico (@prop:fab-field-cyclic), di ordine $d$, quindi $K = \mathbb{Q}(\zeta)$ per una radice $d$-esima primitiva dell'unità $\zeta \in K$. Poiché $\Phi_d$ è irriducibile (@thm:cycl-irreducible), $K \cong \mathbb{Q}(\zeta_d)$. Contiamo gli omomorfismi di anelli $\mathbb{Q}[G] \to \mathbb{C}$. Corrispondono agli omomorfismi di gruppi $G \to \mathbb{C}^\times$, che mandano ogni generatore di $C_{n_i}$ in una radice $n_i$-esima dell'unità. Quindi formano un gruppo isomorfo a $G$, e le applicazioni con immagine di ordine $d$ sono tante quanti gli elementi di ordine $d$. D'altra parte, ogni applicazione di questo tipo si fattorizza attraverso un campo $\mathbb{Q}(\zeta_d)$, che ha $\varphi(d)$ immersioni in $\mathbb{C}$. Quindi $\mathbb{Q}(\zeta_d)$ compare $a_d$ volte, dove $a_d \varphi(d)$ è il numero degli elementi di ordine $d$ in $G$.

::: algorithm alg:artw-blocks (Blocchi di algebre di gruppo piccole) {lean="none: the proof needs the splitting of the rational group algebra of a cyclic group by cyclotomic polynomials, a long argument that is not in Lean yet"}
Ingressi: un gruppo abeliano $G = C_{n_1} \times \dots \times C_{n_k}$, oppure $G = S_3$. Uscita: i fattori di $\mathbb{Q}[G]$.

1. se $G$ è abeliano: per ogni $d$, sia $a_d$ il numero degli elementi di ordine $d$ diviso per $\varphi(d)$, e restituisci i fattori $\mathbb{Q}(\zeta_d)^{a_d}$
2. se $G = S_3$: forma $e_1 = \tfrac{1}{6} \sum_g g$, $e_2 = \tfrac{1}{6} \sum_g \operatorname{sgn}(g) g$ e $e_3 = 1 - e_1 - e_2$, e restituisci i blocchi $\mathbb{Q}[S_3] e_i$
3. controlla il risultato: per $G$ abeliano, $a_d$ è anche il numero dei sottogruppi ciclici di ordine $d$, poiché ciascuno ha $\varphi(d)$ generatori; per $G = S_3$, la somma delle dimensioni è $|G|$
:::

La funzione `AbelianQ` esegue il passo 1. Per $C_3 \times C_3$ restituisce $\mathbb{Q} \times \mathbb{Q}(\zeta_3)^4$, poiché $8$ elementi hanno ordine $3$ e $\varphi(3) = 2$. Per il passo 3 conta separatamente i sottogruppi ciclici e confronta i due elenchi ordinati di gradi $\varphi(d)$. `CyclicQ` confronta i gradi ordinati con quelli restituiti da `Dims` in `examples/A6/semisimple`.

```go file=examples/A6/wedderburn/wedderburn.go region=abelian
order := 1
for _, n := range ns {
    order *= n
}
count := map[int]int{} // count[d] = the number of elements of order d
for x := range order {
    count[elemOrder(x, ns)]++
}
blocks := map[int]int{}
for d, c := range count {
    if c%phi(d) != 0 {
        panic("wedderburn: phi(d) does not divide the count")
    }
    blocks[d] = c / phi(d)
}
err := sameDegrees(degrees(blocks), degrees(cyclicSubgroups(ns)))
if err != nil {
    panic(err)
}
return blocks
```

La funzione `S3Blocks` esegue il passo 2. Verifichiamo che gli $e_i$ siano idempotenti centrali ortogonali, e calcoliamo le dimensioni $1, 1, 4$ dei blocchi come ranghi:

```go file=examples/A6/wedderburn/wedderburn.go region=s3
e[0], e[1], e[2] = g.Zero(), g.Zero(), g.Basis(0)
for a, p := range g.Elems {
    e[0][a].SetFrac64(1, 6)
    e[1][a].SetFrac64(int64(sign(p)), 6)
}
for a := range e[2] {
    e[2][a].Sub(e[2][a], new(big.Rat).Add(e[0][a], e[1][a]))
}
total := 0
for i := range 3 {
    for j := range 3 {
        want := g.Zero()
        if i == j {
            want = e[i]
        }
        if !Equal(g.Prod(e[i], e[j]), want) {
            panic("wedderburn: the idempotents are not orthogonal")
        }
    }
    for h := range g.Elems {
        if !Equal(g.Prod(g.Basis(h), e[i]), g.Prod(e[i], g.Basis(h))) {
            panic("wedderburn: an idempotent is not central")
        }
    }
    dims[i] = g.LeftRank(e[i])
    total += dims[i]
}
if dims != [3]int{1, 1, 4} || total != g.Order() {
    panic("wedderburn: the blocks of Q[S_3] are not 1, 1, 4")
}
return e, dims
```

::: check chk:artw-group-algebras
1. Scrivi $\mathbb{Q}[C_8]$ e $\mathbb{R}[C_8]$ come prodotti di campi.
2. Quante classi di coniugio ha un gruppo di ordine $10$ con $\mathbb{C}[G] \cong \mathbb{C}^2 \times M_2(\mathbb{C})^2$? $G$ è abeliano?
3. Perché nessun gruppo di ordine $12$ può avere esattamente $2$ classi di coniugio?
:::
