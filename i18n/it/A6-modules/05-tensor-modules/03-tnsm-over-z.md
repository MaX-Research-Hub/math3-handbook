---
title: Calcoli sugli interi
source: content/A6-modules/05-tensor-modules/03-tnsm-over-z.md
source_hash: "b518b2ba"
translator: agent
reviewed_by: ""
---

## Gruppi ciclici

In questa sezione $\otimes$ significa $\otimes_{\mathbb{Z}}$, e un'applicazione bilanciata è un'applicazione additiva in ciascuna variabile (caso 3 dell'@ex:tnsm-balanced). Il ragionamento per $\mathbb{Z}/4 \times \mathbb{Z}/6$ nella @sec:tnsm-balanced funziona per due gruppi ciclici qualsiasi.

::: proposition prop:tnsm-cyclic-groups (Prodotto tensoriale di gruppi ciclici)
Siano $m, n \geq 1$ e $d = \gcd(m, n)$. Allora $\mathbb{Z}/m \otimes \mathbb{Z}/n \cong \mathbb{Z}/d$, con l'isomorfismo $a \otimes b \mapsto ab \bmod d$. In particolare, $\mathbb{Z}/m \otimes \mathbb{Z}/n = 0$ quando $m$ e $n$ sono coprimi.
:::

::: proof
L'applicazione $\mu(a, b) = ab \bmod d$ è ben definita, poiché $d$ divide $m$ e $n$, ed è additiva in ciascuna variabile. Quindi il @thm:tnsm-universal fornisce $\tilde\mu$ con $\tilde\mu(a \otimes b) = ab \bmod d$, e $\tilde\mu$ è suriettiva, poiché $\tilde\mu(1 \otimes 1) = 1$.

Ogni tensore puro è $a \otimes b = ab\,(1 \otimes 1)$, quindi $1 \otimes 1$ genera il gruppo. Per Bézout, $d = um + vn$ con $u, v \in \mathbb{Z}$, e
$$ d\,(1 \otimes 1) = u\,(m \otimes 1) + v\,(1 \otimes n) = u\,(0 \otimes 1) + v\,(1 \otimes 0) = 0 . $$
Quindi il gruppo ha al più $d$ elementi, e l'applicazione suriettiva $\tilde\mu$ è una biiezione.
:::

::: lean prop:tnsm-cyclic-groups
:::

In $\mathbb{Z}/4 \otimes \mathbb{Z}/6$, $d = 2$, quindi un tensore puro $a \otimes b$ è $1 \otimes 1$ quando $ab$ è dispari e $0$ altrimenti (@fig:tnsm-cyclic).

::: figure fig:tnsm-cyclic {fig=a6-tnsm-cyclic width=0.95}
I tensori puri $a \otimes b$ per le $24$ coppie $(a, b)$ in $\mathbb{Z}/4 \otimes \mathbb{Z}/6$, con $a$ lungo le righe e $b$ lungo le colonne. Ognuno è $ab\,(1 \otimes 1)$, e $2\,(1 \otimes 1) = 0$, quindi le sei caselle evidenziate con $a$ e $b$ dispari sono $1 \otimes 1$ e le altre $18$ caselle sono $0$.
:::

Per ordini coprimi, come in $\mathbb{Z}/4 \otimes \mathbb{Z}/9$, il risultato è $0$. Inoltre $\mathbb{Z} \otimes \mathbb{Z}/n \cong \mathbb{Z}/n$ per la @prop:tnsm-unit, che è la proposizione con $\mathbb{Z}$ letto come $\mathbb{Z}/0$.

## Torsione e numeri razionali

In un gruppo di torsione ogni elemento ha ordine finito (@def:modh-torsion).

::: proposition prop:tnsm-q-torsion (I razionali annullano la torsione)
Sia $T$ un gruppo abeliano di torsione. Allora $\mathbb{Q} \otimes T = 0$. In particolare $\mathbb{Q} \otimes \mathbb{Z}/n = 0$ per ogni $n \geq 1$.
:::

::: proof
Basta mostrare che $q \otimes t = 0$ per i tensori puri. Sia $n \geq 1$ con $nt = 0$. Allora
$$ q \otimes t = \Bigl(n \cdot \frac{q}{n}\Bigr) \otimes t = \frac{q}{n} \otimes nt = \frac{q}{n} \otimes 0 = 0 . $$
:::

::: lean prop:tnsm-q-torsion
:::

La @fig:tnsm-torsion mostra la catena per $\frac12 \otimes 1$. La dimostrazione usa solo che ogni elemento di $\mathbb{Q}$ è $n$ volte un qualche elemento, per ogni $n \geq 1$. Quindi dimostra che $D \otimes T = 0$ per ogni gruppo $D$ con questa proprietà, come $\mathbb{R}$ o $\mathbb{Q}/\mathbb{Z}$. Il Capitolo 7 chiama questi gruppi divisibili.

::: figure fig:tnsm-torsion {fig=a6-tnsm-torsion width=0.95}
Perché $\mathbb{Q} \otimes \mathbb{Z}/n = 0$. In alto: in $\mathbb{Q} \otimes \mathbb{Z}/3$, il tensore $\frac12 \otimes 1$ diventa $0$ in quattro passaggi. In basso: gli stessi passaggi per $q \otimes t$ con $nt = 0$, e la regola usata in ogni passaggio.
:::

::: example ex:tnsm-q-q (Il gruppo $\mathbb{Q} \otimes \mathbb{Q}$)
Il prodotto $\mu(x, y) = xy$ dà $\tilde\mu : \mathbb{Q} \otimes \mathbb{Q} \to \mathbb{Q}$ con $\tilde\mu(x \otimes y) = xy$. Per $y = c/e$ con interi $c$ ed $e \geq 1$,
$$ x \otimes \frac{c}{e} = \Bigl(e \cdot \frac{x}{e}\Bigr) \otimes \frac{c}{e} = \frac{x}{e} \otimes c = \frac{cx}{e} \otimes 1 = xy \otimes 1 . $$
Quindi ogni tensore è $z \otimes 1$ per un qualche $z$, e $\psi(z) = z \otimes 1$ è suriettiva. Poiché $\tilde\mu\psi(z) = z$, $\psi$ è un isomorfismo con inversa $\tilde\mu$.
:::

In $\mathbb{Z} \otimes \mathbb{Z}/3 \cong \mathbb{Z}/3$, $1 \otimes 1 \neq 0$, ma in $\mathbb{Q} \otimes \mathbb{Z}/3$, $1 \otimes 1 = 0$. Quindi il fatto che $1 \otimes 1$ sia $0$ dipende dal modulo che contiene il primo fattore $1$, $\mathbb{Z}$ o $\mathbb{Q}$, e non dall'elemento $1$.

::: example ex:tnsm-2z (Il tensore $2 \otimes 1$)
In $\mathbb{Z} \otimes \mathbb{Z}/2$, $2 \otimes 1 = 1 \otimes 2 = 1 \otimes 0 = 0$. In $2\mathbb{Z} \otimes \mathbb{Z}/2$ ciò non vale, poiché $1 \notin 2\mathbb{Z}$, e $2 \otimes 1 \neq 0$: l'applicazione $(2k, b) \mapsto kb \bmod 2$ su $2\mathbb{Z} \times \mathbb{Z}/2$ è bilanciata e manda $(2, 1)$ in $1$.
:::

Quindi l'inclusione $\iota : 2\mathbb{Z} \to \mathbb{Z}$ è iniettiva, ma $\iota \otimes \mathrm{id}$ manda in $0$ l'elemento non nullo $2 \otimes 1$ (@sec:tnsm-right-exact).

## Quozienti per un ideale

La @prop:tnsm-cyclic-groups si estende da $\mathbb{Z}/m\mathbb{Z}$ a un anello quoziente qualsiasi. Per un ideale bilatero $I$ di $R$ e un $R$-modulo sinistro $M$, sia $IM$ il sottogruppo generato dagli elementi $am$ con $a \in I$ e $m \in M$. È un sottomodulo, poiché $r(am) = (ra)m$.

::: theorem thm:tnsm-quotient (Prodotto tensoriale con un anello quoziente)
Sia $R$ un anello, $I$ un ideale bilatero e $M$ un $R$-modulo sinistro. Allora
$$ R/I \otimes_R M \cong M/IM $$
come $R$-moduli sinistri, tramite l'isomorfismo $(r + I) \otimes m \mapsto rm + IM$.
:::

::: proof
Il membro sinistro è un $R$-modulo sinistro per la @prop:tnsm-bimodule. L'applicazione $\beta(r + I, m) = rm + IM$ è ben definita, poiché $(r - r')m \in IM$ per $r - r' \in I$. È bilanciata, poiché $\beta((r + I)s, m) = rsm + IM = \beta(r + I, sm)$. Quindi il @thm:tnsm-universal fornisce $\varphi$ con $\varphi((r + I) \otimes m) = rm + IM$, e $\varphi$ è $R$-lineare, poiché $\varphi(sx) = s\varphi(x)$ per i tensori puri $x$.

Per l'inversa, sia $\psi(m) = (1 + I) \otimes m$. Per $a \in I$, $\psi(am) = (a + I) \otimes m = 0$, quindi $\psi$ induce $\bar\psi : M/IM \to R/I \otimes_R M$. Allora $\varphi\bar\psi(m + IM) = m + IM$, e $\bar\psi\varphi((r + I) \otimes m) = (1 + I) \otimes rm = (r + I) \otimes m$. Quindi $\bar\psi\varphi$ è l'identità sui tensori puri, e dunque ovunque.
:::

::: lean thm:tnsm-quotient
:::

Per ideali $I$ e $J$ di un anello commutativo, con $M = R/J$ si ha $IM = (I + J)/J$, e quindi $R/I \otimes_R R/J \cong R/(I + J)$ (@thm:modh-isomorphism-theorems). Per esempio, $\mathbb{Q}[x]/(x - 1) \otimes_{\mathbb{Q}[x]} \mathbb{Q}[x]/(x + 1) = 0$, poiché $(x + 1) - (x - 1) = 2$ è un elemento invertibile di $\mathbb{Q}[x]$.

## Gruppi abeliani finiti

Un gruppo abeliano finito ha la forma $A \cong \mathbb{Z}/a_1 \oplus \dots \oplus \mathbb{Z}/a_s$ con fattori invarianti $1 < a_1 \mid \dots \mid a_s$ (@cor:snf-abelian-groups). Con $B \cong \bigoplus_j \mathbb{Z}/b_j$, la @prop:tnsm-cyclic-groups e la @prop:tnsm-direct-sums (dimostrata nella @sec:tnsm-right-exact) danno
$$ A \otimes B \cong \bigoplus_{i, j} \mathbb{Z}/\gcd(a_i, b_j) . $$ {#eq:tnsm-groups}

::: algorithm alg:tnsm-groups (Il prodotto tensoriale di due gruppi abeliani finiti) {lean="none: this library has only the step for two cyclic groups"}
Ingressi: i fattori invarianti $a_1 \mid \dots \mid a_s$ di $A$ e $b_1 \mid \dots \mid b_t$ di $B$. Uscita: i fattori invarianti di $A \otimes B$.

1. $L \gets$ l'elenco dei $\gcd(a_i, b_j)$ su tutte le coppie $(i, j)$
2. elimina da $L$ gli elementi uguali a $1$
3. scomponi ogni elemento di $L$ in potenze di primi $p^e$
4. per ogni primo $p$: ordina gli esponenti di $p$ come $e_1(p) \geq e_2(p) \geq \dots$
5. $u \gets$ il numero massimo di esponenti per un singolo primo
6. per $k = 1, \dots, u$: $d_{u + 1 - k} \gets \prod_p p^{e_k(p)}$, con $e_k(p) = 0$ oltre la fine dell'elenco di $p$
7. restituisci $d_1 \mid d_2 \mid \dots \mid d_u$

I passi da 4 a 6 corrispondono al punto 2 del @thm:snf-elementary. L'ordine di $A \otimes B$ è $\prod_{i, j} \gcd(a_i, b_j)$.
:::

Prendiamo $A = \mathbb{Z}/2 \oplus \mathbb{Z}/12$ e $B = \mathbb{Z}/4 \oplus \mathbb{Z}/18$. Il passo 1 dà $L = (2, 2, 4, 6)$. Il passo 3 dà $2$, $2$, $2^2$, $2$ e $3$. Gli esponenti di $2$ sono $2, 1, 1, 1$ e l'esponente di $3$ è $1$, quindi $u = 4$, $d_4 = 2^2 \cdot 3 = 12$ e $d_3 = d_2 = d_1 = 2$:
$$ (\mathbb{Z}/2 \oplus \mathbb{Z}/12) \otimes (\mathbb{Z}/4 \oplus \mathbb{Z}/18) \cong \mathbb{Z}/2 \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/12, $$
un gruppo di ordine $2 \cdot 2 \cdot 4 \cdot 6 = 96$.

La funzione `TensorGroups` in `examples/A6/tensor` colloca i numeri $\gcd(a_i, b_j)$ sulla diagonale di una matrice, che presenta il gruppo @eq:tnsm-groups. Legge i fattori invarianti dalla forma normale di Smith con `StructureOf` di `examples/A4/smith`:

```go file=examples/A6/tensor/tensor.go region=groups
var d []int64
for _, x := range a {
    for _, y := range b {
        d = append(d, gcd(x, y))
    }
}
if len(d) == 0 {
    return nil
}
m := make([][]int64, len(d))
for i := range m {
    m[i] = make([]int64, len(d))
    m[i][i] = d[i]
}
return smith.StructureOf(m).Invariant
```

I relativi test verificano che il programma restituisca i gruppi trovati sopra. Una parte libera aggiunge copie dell'altro gruppo: $\mathbb{Z}^r \otimes B \cong B^r$, per il @thm:tnsm-free.

::: check chk:tnsm-over-z
1. Calcola $\mathbb{Z}/6 \otimes \mathbb{Z}/15$ e l'ordine di $2 \otimes 5$ in esso.
2. Calcola $\mathbb{Q} \otimes \mathbb{Z}$ e $\mathbb{Q} \otimes (\mathbb{Z} \oplus \mathbb{Z}/5)$.
3. Usa il @thm:tnsm-quotient per mostrare che $\mathbb{Z}[x]/(x) \otimes_{\mathbb{Z}[x]} \mathbb{Z}[x]/(x - 2) \cong \mathbb{Z}/2$.
4. Calcola i fattori invarianti di $(\mathbb{Z}/2 \oplus \mathbb{Z}/4) \otimes \mathbb{Z}/6$.
:::
