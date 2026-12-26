---
title: Gruppi divisibili
source: content/A6-modules/07-injective-flat/03-injf-divisible.md
source_hash: "f8ac78fa"
translator: agent
reviewed_by: ""
---

## I gruppi di Prüfer

Possiamo pensare a $\mathbb{Q}/\mathbb{Z}$ come all'insieme dei punti razionali della circonferenza $\mathbb{R}/\mathbb{Z}$, così che $x \mapsto e^{2\pi i x}$ la manda sul gruppo delle radici dell'unità in $\mathbb{C}$. L'elemento $a/b + \mathbb{Z}$, con $a/b$ in termini ridotti, ha ordine $b$. Scriviamo $a/b$ per $a/b + \mathbb{Z}$ quando non c'è ambiguità. Gli elementi di ordine $1$, $2$, $4$ e $8$ sono $0$, $1/2$, $1/4$, $3/4$, $1/8$, $3/8$, $5/8$ e $7/8$. Il raddoppio manda $3/8$ in $3/4$, poi in $1/2$, poi in $0$ (@fig:injf-prufer).

::: definition def:injf-prufer-group (Gruppo di Prüfer)
Sia $p$ un primo. Il **gruppo di Prüfer** $\mathbb{Z}(p^\infty)$ è il sottogruppo di $\mathbb{Q}/\mathbb{Z}$ formato dagli elementi il cui ordine è una potenza di $p$:
$$ \mathbb{Z}(p^\infty) = \{ a/p^k + \mathbb{Z} : a \in \mathbb{Z},\ k \geq 0 \} . $$
Per $k \geq 0$, sia $H_k$ il sottogruppo generato da $1/p^k$.
:::

::: lean def:injf-prufer-group
:::

::: proposition prop:injf-prufer (I gruppi di Prüfer) {lean="none: this library has stated only that the group is divisible, not the list of its subgroups"}
Sia $p$ un primo.

1. $\mathbb{Z}(p^\infty)$ è divisibile, quindi è un $\mathbb{Z}$-modulo iniettivo.
2. $H_k \cong \mathbb{Z}/p^k$, e i sottogruppi di $\mathbb{Z}(p^\infty)$ diversi da $\mathbb{Z}(p^\infty)$ sono gli $H_k$. Formano una catena $0 = H_0 \subset H_1 \subset H_2 \subset \cdots$.
3. $\mathbb{Q}/\mathbb{Z} = \bigoplus_p \mathbb{Z}(p^\infty)$, la somma su tutti i primi $p$.
:::

::: proof
1. Sia $x = a/p^k$ e $n = p^j m$ con $p \nmid m$. Poiché $m$ è coprimo con $p^{k+j}$, esiste $m'$ tale che $mm' \equiv 1 \pmod{p^{k+j}}$. Poniamo $y = m'a/p^{k+j}$. Allora $ny = mm'a/p^k$, e $ny - x = (mm' - 1)a/p^k$ è un intero, poiché $p^{k+j}$ divide $mm' - 1$. Quindi $ny = x$ in $\mathbb{Q}/\mathbb{Z}$, e il @thm:injf-pid-divisible dà l'iniettività.

2. L'elemento $1/p^k$ ha ordine $p^k$, quindi $H_k \cong \mathbb{Z}/p^k$. Sia $H$ un sottogruppo e sia $a/p^k \in H$ con $p \nmid a$. Scegliamo $b$ tale che $ab \equiv 1 \pmod{p^k}$. Allora $b \cdot a/p^k = 1/p^k$ in $\mathbb{Q}/\mathbb{Z}$, quindi $H_k \subseteq H$. Ogni elemento non nullo di $H$ ha questa forma per un certo $k$. Quindi $H$ è l'unione degli $H_k$ che contiene. Se questi $k$ hanno un valore massimo $K$, allora $H = H_K$. Altrimenti $H = \mathbb{Z}(p^\infty)$.

3. Sia $x = a/n$ con $n = p_1^{e_1} \cdots p_s^{e_s}$. I numeri $n/p_i^{e_i}$ hanno massimo comune divisore $1$, quindi $\sum_i c_i n/p_i^{e_i} = 1$ per opportuni interi $c_i$. Allora $a/n = \sum_i c_i a/p_i^{e_i}$, una somma di elementi dei gruppi $\mathbb{Z}(p_i^\infty)$. Quindi questi gruppi generano $\mathbb{Q}/\mathbb{Z}$. Sia $x_1 + \dots + x_s = 0$ con $x_i \in \mathbb{Z}(p_i^\infty)$ di ordine $p_i^{f_i}$, per primi distinti $p_i$. Moltiplichiamo per $N = p_2^{f_2} \cdots p_s^{f_s}$. Si ottiene $N x_1 = 0$. L'ordine di $x_1$ divide $N$ e $p_1^{f_1}$, quindi è $1$, e $x_1 = 0$. Allo stesso modo ogni $x_i = 0$, quindi la somma è diretta.
:::

::: figure fig:injf-prufer {fig=a6-injf-prufer width=0.75}
Il gruppo di Prüfer $\mathbb{Z}(2^\infty)$ sulla circonferenza $\mathbb{R}/\mathbb{Z}$. I punti di $H_1$, $H_2$ e $H_3$, il cui ordine divide rispettivamente $2$, $4$ e $8$, sono disegnati su tre circonferenze, la più esterna per $H_3$. Il raddoppio manda $H_{k+1}$ su $H_k$, due punti su ciascuno. Le frecce seguono $3/8 \mapsto 3/4 \mapsto 1/2 \mapsto 0$.
:::

Quindi $\mathbb{Z}(p^\infty)$ è l'unione della catena di gruppi ciclici $\mathbb{Z}/p \subset \mathbb{Z}/p^2 \subset \cdots$ nella @fig:injf-prufer. Non è finitamente generato, poiché un insieme finito di elementi appartiene a un solo $H_k$. La dimostrazione del punto 1 è un algoritmo.

::: algorithm alg:injf-prufer (Divisione in un gruppo di Prüfer) {lean="none: the proof needs the subgroups of the Prüfer group, which are not in Lean yet"}
Ingressi: un primo $p$, un elemento $x = a/p^k$ di $\mathbb{Z}(p^\infty)$, e $n \geq 1$. Uscita: tutti gli $y \in \mathbb{Z}(p^\infty)$ con $ny = x$.

1. scrivi $n = p^j m$ con $p \nmid m$
2. $m' \gets$ l'inverso di $m$ modulo $p^{k+j}$
3. $y_0 \gets m'a/p^{k+j}$
4. restituisci $y_0 + i/p^j$ per $i = 0, 1, \dots, p^j - 1$, ciascuno ridotto modulo $1$
:::

La dimostrazione del punto 1 mostra che $ny_0 = x$. Le altre soluzioni differiscono da $y_0$ per le soluzioni di $ny = 0$ in $\mathbb{Z}(p^\infty)$. Un elemento di ordine $p^l$ soddisfa $ny = 0$ esattamente quando $p^l$ divide $n$, cioè quando $l \leq j$. Quindi queste soluzioni sono i $p^j$ elementi di $H_j$. Per $4y = 1/2$ in $\mathbb{Z}(2^\infty)$, si ha $j = 2$ e $m = 1$, e le soluzioni sono $1/8$, $3/8$, $5/8$ e $7/8$ (@fig:injf-divisible). Per $6y = 1/4$, si ha $j = 1$, $m = 3$ e $m' = 3$, poiché $9 \equiv 1 \pmod 8$. Le soluzioni sono $3/8$ e $7/8$. In $\mathbb{Q}/\mathbb{Z}$ la stessa equazione ha sei soluzioni $(1 + 4t)/24$, $t = 0, \dots, 5$, e $3/8$ e $7/8$ sono le due di queste il cui ordine è una potenza di $2$. La funzione `Divide` in `examples/A6/injflat` segue l'algoritmo, e il test `TestDivide` verifica queste soluzioni.

```go file=examples/A6/injflat/injflat.go region=divide
j, m := int64(0), n
for m%p == 0 {
    j, m = j+1, m/p
}
pk, pj := power(p, k), power(p, j)
mod := pk * pj
y0 := inverse(m, mod) * (a % mod) % mod
var ys []Frac
for i := int64(0); i < pj; i++ {
    ys = append(ys, NewFrac(y0+i*pk, mod))
}
```

::: figure fig:injf-divisible {fig=a6-injf-divisible width=0.6}
Divisione per $4$ in $\mathbb{Q}/\mathbb{Z}$. L'equazione $4y = 1/2$ ha le quattro soluzioni $1/8$, $3/8$, $5/8$ e $7/8$, a un quarto di giro l'una dall'altra. La moltiplicazione per $4$ quadruplica l'angolo di ciascuna, e tutte arrivano in $1/2$.
:::

Ogni gruppo divisibile è una somma diretta di copie di $\mathbb{Q}$ e di gruppi di Prüfer, e il numero di copie di ciascuno è determinato dal gruppo [@rotman1995, Capitolo 10]. Questo risultato non ci servirà, e l'@exr:injf-baer1940 lo dimostra.

## Ogni modulo è contenuto in un modulo iniettivo

Il gruppo $\mathbb{Z}/n$ è contenuto nel gruppo divisibile $\mathbb{Q}/\mathbb{Z}$ con $1 \mapsto 1/n$, e $\mathbb{Z}$ è contenuto in $\mathbb{Q}$. Quindi ogni gruppo abeliano finitamente generato è contenuto in un gruppo $\mathbb{Q}^r \oplus (\mathbb{Q}/\mathbb{Z})^s$, che è divisibile e quindi iniettivo. Le applicazioni in $\mathbb{Q}/\mathbb{Z}$ permettono di farlo per ogni modulo.

::: definition def:injf-character-module (Modulo dei caratteri)
Sia $R$ un anello e $M$ un $R$-modulo sinistro. Il **modulo dei caratteri** di $M$ è il gruppo abeliano
$$ M^+ = \operatorname{Hom}_{\mathbb{Z}}(M, \mathbb{Q}/\mathbb{Z}) , $$
che è un $R$-modulo destro tramite $(\varphi r)(m) = \varphi(rm)$. Per un'applicazione lineare $u: M \to N$, l'applicazione $u^+: N^+ \to M^+$ è $\varphi \mapsto \varphi u$. Il modulo dei caratteri di un $R$-modulo destro è un $R$-modulo sinistro nello stesso modo.
:::

::: lean def:injf-character-module
:::

Per un gruppo abeliano finito $A$, $A^+ \cong A$ (@exr:hadj-pontryagin), e $\mathbb{Z}^+ \cong \mathbb{Q}/\mathbb{Z}$ tramite $\varphi \mapsto \varphi(1)$.

::: proposition prop:injf-character (I caratteri separano gli elementi)
Sia $M$ un $R$-modulo sinistro.

1. Per ogni $m \in M$ non nullo esiste $\varphi \in M^+$ con $\varphi(m) \neq 0$.
2. Un'applicazione lineare $u: M \to N$ è iniettiva esattamente quando $u^+: N^+ \to M^+$ è suriettiva.
:::

::: proof
1. Il sottogruppo $\mathbb{Z}m$ è isomorfo a $\mathbb{Z}$ oppure a $\mathbb{Z}/n$ con $n \geq 2$. Definiamo $\varphi_0(km) = k/2$ nel primo caso e $\varphi_0(km) = k/n$ nel secondo. Questo è un omomorfismo ben definito $\mathbb{Z}m \to \mathbb{Q}/\mathbb{Z}$ con $\varphi_0(m) \neq 0$. Poiché $\mathbb{Q}/\mathbb{Z}$ è iniettivo, $\varphi_0$ si estende a $\varphi: M \to \mathbb{Q}/\mathbb{Z}$.

2. Se $u$ è iniettiva, allora ogni $\varphi: M \to \mathbb{Q}/\mathbb{Z}$ è $\psi u$ per un certo $\psi$, poiché $\mathbb{Q}/\mathbb{Z}$ è iniettivo. Quindi $u^+$ è suriettiva. Se $u(m) = 0$ con $m \neq 0$, prendiamo $\varphi$ come nel punto 1. Ogni $\psi u$ è $0$ in $m$, quindi $\varphi$ non è della forma $\psi u$.
:::

::: lean prop:injf-character
:::

::: theorem thm:injf-enough-injectives (Ci sono abbastanza moduli iniettivi)
Sia $R$ un anello.

1. Per ogni gruppo divisibile $D$, il gruppo $\operatorname{Hom}_{\mathbb{Z}}(R, D)$ è un $R$-modulo sinistro iniettivo, con $(rg)(s) = g(sr)$.
2. Ogni $R$-modulo sinistro $M$ è un sottomodulo di un $R$-modulo sinistro iniettivo.
:::

::: proof
1. Sia $i: A \to B$ iniettiva e $f: A \to \operatorname{Hom}_{\mathbb{Z}}(R, D)$ lineare. L'applicazione $f_0(a) = f(a)(1)$ è un omomorfismo $A \to D$. Poiché $D$ è un $\mathbb{Z}$-modulo iniettivo, $f_0 = g_0 i$ per un opportuno omomorfismo $g_0: B \to D$. Poniamo $g(b)(s) = g_0(sb)$. Allora $g(rb)(s) = g_0(srb) = g(b)(sr) = (r\,g(b))(s)$, quindi $g$ è lineare. Per $a \in A$, $g(i(a))(s) = g_0(i(sa)) = f(sa)(1) = (s f(a))(1) = f(a)(s)$, quindi $gi = f$.

2. Sia $D = \prod_{\varphi \in M^+} \mathbb{Q}/\mathbb{Z}$, un prodotto di copie di $\mathbb{Q}/\mathbb{Z}$, una per ogni carattere di $M$. È divisibile, poiché si può dividere in ogni coordinata. L'omomorfismo $j: M \to D$, $j(m) = (\varphi(m))_\varphi$, è iniettivo per il punto 1 della @prop:injf-character. Sia $J(m)$ l'applicazione $s \mapsto j(sm)$ in $\operatorname{Hom}_{\mathbb{Z}}(R, D)$. Allora $J(rm)(s) = j(srm) = (r J(m))(s)$, quindi $J$ è lineare, e $J$ è iniettiva poiché $J(m)(1) = j(m)$. Per il punto 1, $J$ immerge $M$ in un modulo iniettivo.
:::

::: lean thm:injf-enough-injectives
:::

Il punto 1 è l'aggiunzione del @thm:hadj-adjunction, con $R$ visto come $(\mathbb{Z}, R)$-bimodulo: le applicazioni $A \to \operatorname{Hom}_{\mathbb{Z}}(R, D)$ corrispondono alle applicazioni $R \otimes_R A \cong A \to D$, e la dimostrazione estende il secondo tipo. Per $D = \mathbb{Q}/\mathbb{Z}$, il modulo $\operatorname{Hom}_{\mathbb{Z}}(R, D)$ è il modulo dei caratteri di $R$ come $R$-modulo destro. Per $R = \mathbb{Z}$, $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}, D) \cong D$, e la dimostrazione immerge $M$ in un prodotto di copie di $\mathbb{Q}/\mathbb{Z}$. Per $M = \mathbb{Z}/n$ basta un solo carattere: l'applicazione $1 \mapsto 1/n$ è iniettiva.

::: check chk:injf-divisible
1. Elenca gli elementi di $H_2$ in $\mathbb{Z}(3^\infty)$, e risolvi $3y = 1/3$ in $\mathbb{Z}(3^\infty)$.
2. Scrivi $1/12$ come somma di un elemento di $\mathbb{Z}(2^\infty)$ e un elemento di $\mathbb{Z}(3^\infty)$.
3. Trova un carattere $\varphi$ di $\mathbb{Z} \oplus \mathbb{Z}/6$ con $\varphi(0, 3) \neq 0$.
:::
