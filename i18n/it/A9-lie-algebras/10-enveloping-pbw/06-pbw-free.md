---
title: Algebre di Lie libere
source: content/A9-lie-algebras/10-enveloping-pbw/06-pbw-free.md
source_hash: "dea8268e"
translator: agent
reviewed_by: ""
---

## La costruzione

Un'algebra di Lie libera su un insieme $X$ contiene le parentesi di elementi di $X$, senza altre relazioni oltre a quelle imposte dagli assiomi. Siano $B_1 = X$ e, per $m \ge 2$ $B_m$ l'insieme di tutte le coppie $(u, v)$ con $u \in B_p$, $v \in B_q$ e $p + q = m$. Un elemento di $B_m$ è un albero binario con $m$ foglie, e ogni foglia porta un elemento di $X$ (@fig:pbw-brackets). Sia $N(X)$ lo spazio vettoriale con base $\bigcup_m B_m$ e sia $u \cdot v = (u, v)$ sugli elementi della base. Questo si estende a un prodotto bilineare su $N(X)$, che non è associativo.

::: definition def:pbw-free (Algebra di Lie libera)
Sia $R$ il sottospazio di $N(X)$ generato da tutti gli elementi che derivano da
$$ a \cdot a , \qquad a \cdot (b \cdot c) + b \cdot (c \cdot a) + c \cdot (a \cdot b) \qquad (a, b, c \in N(X)) $$ {#eq:pbw-free-relators}
per un numero qualsiasi di moltiplicazioni a sinistra o a destra per elementi di $N(X)$. L'**algebra di Lie libera** su $X$ è il quoziente $\mathcal{L}(X) = N(X)/R$, con la parentesi $[a + R, b + R] = a \cdot b + R$.
:::

::: lean def:pbw-free
:::

La parentesi è ben definita, poiché $R$ è chiuso rispetto alla moltiplicazione per $N(X)$. È alternata e soddisfa l'identità di Jacobi, perché gli elementi @eq:pbw-free-relators appartengono a $R$. Quindi $\mathcal{L}(X)$ è un'algebra di Lie, ed è generata dalle classi degli elementi di $X$.

Il grado viene conservato. Sia $N_m$ il sottospazio generato da $B_m$. Per $a = \sum_i a_i$ con $a_i \in N_i$, $a \cdot a$ è la somma degli $a_i \cdot a_i$ e degli $a_i \cdot a_j + a_j \cdot a_i$ con $i < j$. Qui $a_i \cdot a_j + a_j \cdot a_i = (a_i + a_j)^2 - a_i^2 - a_j^2$ appartiene a $R$ e a $N_{i+j}$. La somma di Jacobi è lineare in ciascuna delle variabili $a$, $b$, $c$. La moltiplicazione per un elemento di $N(X)$ è una somma di moltiplicazioni per le sue parti omogenee. Quindi $R$ è generato da elementi omogenei, e
$$ \mathcal{L}(X) = \bigoplus_{m \ge 1} \mathcal{L}_m(X) , \qquad [\mathcal{L}_p(X), \mathcal{L}_q(X)] \subseteq \mathcal{L}_{p+q}(X) , $$ {#eq:pbw-free-grading}
dove $\mathcal{L}_m(X)$ è l'immagine di $N_m$. Se $X$ è finito, ogni $B_m$ è finito, quindi ogni $\mathcal{L}_m(X)$ ha dimensione finita.

::: figure fig:pbw-brackets {fig=a9-pbw-brackets width=0.95}
Parentesi di $x$ e $y$ come alberi binari. Gli otto alberi danno una base delle parti di grado da $1$ a $4$ di $\mathcal{L}(\{x, y\})$. Il numero degli alberi è $2$, $1$, $2$, $3$.
:::

::: proposition prop:pbw-free-universal (La proprietà universale)
Sia $M$ un'algebra di Lie e $g \colon X \to M$ un'applicazione qualsiasi. Esiste esattamente un omomorfismo di algebre di Lie $\mathcal{L}(X) \to M$ che manda la classe di $x$ in $g(x)$ per ogni $x \in X$.
:::

::: proof
Definiamo $G$ sugli alberi ponendo $G(x) = g(x)$ e $G((u, v)) = [G(u), G(v)]$, per induzione sul numero delle foglie, e lo estendiamo linearmente a $N(X)$. Allora $G(a \cdot b) = [G(a), G(b)]$. Gli assiomi di $M$ dicono che $G$ manda gli elementi @eq:pbw-free-relators in $0$. Quindi manda tutto $R$ in $0$, e induce un omomorfismo su $\mathcal{L}(X)$. È l'unico, poiché $X$ genera $\mathcal{L}(X)$.
:::

::: lean prop:pbw-free-universal
:::

## Dentro l'algebra associativa libera

In questa definizione è difficile vedere quando un elemento è $0$. Il teorema PBW dà un quadro migliore. Nell'algebra libera $k\langle X \rangle$ (@def:talg-free-algebra) le parole formano una base, quindi lì possiamo calcolare.

::: theorem thm:pbw-free-envelope (L'algebra inviluppante di un'algebra di Lie libera)
1. Esiste un isomorfismo di algebre $U(\mathcal{L}(X)) \cong k\langle X \rangle$ che manda la classe di $x$ in $x$ per ogni $x \in X$.
2. L'algebra di Lie libera $\mathcal{L}(X)$ è isomorfa alla sottoalgebra dell'algebra di Lie $k\langle X \rangle$ generata da $X$, dove la parentesi è $[u, v] = uv - vu$.
:::

::: proof
1. Per la @prop:pbw-free-universal esiste un omomorfismo di algebre di Lie $j \colon \mathcal{L}(X) \to k\langle X \rangle$ con $x \mapsto x$. Per il @thm:pbw-universal questo si estende a un omomorfismo di algebre $F \colon U(\mathcal{L}(X)) \to k\langle X \rangle$. Nella direzione opposta, $k\langle X \rangle$ è l'algebra tensoriale dello spazio con base $X$. Quindi per il @thm:talg-universal esiste un omomorfismo $G \colon k\langle X \rangle \to U(\mathcal{L}(X))$ con $x \mapsto \iota(x)$. L'algebra $U(\mathcal{L}(X))$ è generata da $\iota(\mathcal{L}(X))$. Poiché $\iota$ è un omomorfismo di algebre di Lie, essa è generata dagli elementi $\iota(x)$ con $x \in X$. Sia $G \circ F$ sia $F \circ G$ fissano i generatori, quindi sono identità.
2. Abbiamo $j = F \circ \iota$. Qui $\iota$ è iniettiva per il @cor:pbw-injective, e $F$ è biiettiva. Quindi $j$ è iniettiva. La sua immagine è la sottoalgebra generata da $X$.
:::

::: lean thm:pbw-free-envelope
:::

Quindi possiamo leggere $[x, [x, y]]$ come l'elemento $xxy - 2xyx + yxx$ di $k\langle x, y \rangle$.

::: example ex:pbw-degree-four (Grado quattro in due lettere)
Poniamo $w = [x, y]$. Per l'identità di Jacobi
$$ [x, [y, w]] - [y, [x, w]] = [[x, y], w] = [w, w] = 0 . $$
Quindi $\mathcal{L}_4$ è generato da $[x, [x, w]]$, $[y, [x, w]]$ e $[y, [y, w]]$: una parentesi $[u, v]$ con $u, v$ di grado $2$ è $0$, e in grado $3$ ci sono solo $[x, w]$ e $[y, w]$. I tre hanno numeri diversi di lettere $x$. Nessuno di essi è $0$: i coefficienti di $xxxy$, $xxyy$ e $xyyy$ in essi sono $1$, $-1$ e $1$, in questo ordine. Quindi $\dim \mathcal{L}_4 = 3$.
:::

## La formula di Witt

Sia $X$ un insieme con $n$ elementi e sia $\ell_m = \dim \mathcal{L}_m(X)$. Contando i monomi ordinati si trovano tutti gli $\ell_m$. La funzione di Möbius $\mu(d)$ vale $(-1)^s$ quando $d$ è un prodotto di $s$ primi distinti, quindi $\mu(1) = 1$, e vale $0$ quando il quadrato di un primo divide $d$.

::: proposition prop:pbw-witt (Formula di Witt) {lean="none: needs the PBW theorem for free Lie algebras and Möbius inversion; Mathlib does not state Witt's formula"}
Sia $X$ un insieme con $n \ge 1$ elementi, su un campo qualsiasi $k$. Nella serie di potenze a coefficienti interi
$$ \prod_{d \ge 1} \frac{1}{(1 - t^d)^{\ell_d}} = \frac{1}{1 - nt} . $$ {#eq:pbw-witt-product}
Per ogni $m \ge 1$
$$ \sum_{d \mid m} d\,\ell_d = n^m \qquad \text{e} \qquad \ell_m = \frac1m \sum_{d \mid m} \mu(d)\, n^{m/d} . $$ {#eq:pbw-witt}
:::

::: proof
*Il prodotto.* Scegliamo una base di ogni $\mathcal{L}_d(X)$. Tutte insieme formano una base di $\mathcal{L}(X)$, e la ordiniamo in qualsiasi modo. Per il @thm:pbw-theorem i monomi ordinati sono una base di $U(\mathcal{L}(X))$. L'isomorfismo con $k\langle X \rangle$ manda un elemento di $\mathcal{L}_d(X)$ in una combinazione di parole di lunghezza $d$. Quindi i monomi ordinati i cui fattori hanno gradi con somma $m$ formano una base del sottospazio generato dalle parole di lunghezza $m$. Questo spazio ha dimensione $n^m$, il coefficiente di $t^m$ nel secondo membro dell'@eq:pbw-witt-product (confronta la @prop:talg-hilbert-series). Un monomio ordinato è determinato dagli esponenti $a_b \ge 0$ di ogni elemento della base $b$. Quindi il numero di questi monomi è il coefficiente di $t^m$ in
$$ \prod_b (1 + t^{\deg b} + t^{2 \deg b} + \cdots) = \prod_{d \ge 1} \frac{1}{(1 - t^d)^{\ell_d}} . $$
Per questo coefficiente contano solo i fattori, in numero finito, con $d \le m$.

*La somma sui divisori.* Per una serie formale $F$ con termine noto $1$ poniamo $D(F) = tF'/F$. Allora $D(FG) = D(F) + D(G)$. Abbiamo $D(1/(1 - t^d)) = d\,t^d/(1 - t^d)$. Applichiamo $D$ all'@eq:pbw-witt-product. Modulo $t^{m+1}$ contano solo i fattori con $d \le m$, quindi
$$ \sum_{d \ge 1} \ell_d\, d\,(t^d + t^{2d} + t^{3d} + \cdots) = nt + n^2t^2 + n^3t^3 + \cdots . $$
Il coefficiente di $t^m$ nel primo membro è la somma di $d\,\ell_d$ sui divisori $d$ di $m$.

*Inversione.* Per $r > 1$ con $s$ fattori primi distinti, $\sum_{d \mid r} \mu(d) = \sum_{i=0}^{s} \binom si (-1)^i = (1 - 1)^s = 0$. Per $r = 1$ la somma è $1$. Quindi
$$ \sum_{d \mid m} \mu(d)\, n^{m/d} = \sum_{d \mid m} \mu(d) \sum_{e \mid m/d} e\,\ell_e = \sum_{e \mid m} e\,\ell_e \sum_{d \mid m/e} \mu(d) = m\,\ell_m . $$
:::

Per $n = 2$ questo dà $\ell_4 = \tfrac14(16 - 4) = 3$ e $\ell_6 = \tfrac16(64 - 8 - 4 + 2) = 9$. Le dimensioni nei gradi da $1$ a $6$ sono $2, 1, 2, 3, 6, 9$ (@fig:pbw-free-dims).

::: figure fig:pbw-free-dims {fig=a9-pbw-free-dims width=0.8}
Le dimensioni $\ell_m$ delle parti omogenee dell'algebra di Lie libera su due lettere per $m = 1, \dots, 6$. Sotto ogni barra c'è la somma dei numeri $d\,\ell_d$ sui divisori $d$ di $m$, che è $2^m$.
:::

La prima formula nell'@eq:pbw-witt determina gli $\ell_m$ uno dopo l'altro, senza $\mu$.

::: algorithm alg:pbw-witt (Le dimensioni di un'algebra di Lie libera)
Ingressi: il numero $n$ di lettere e un limite $T$. Uscita: $\ell_1, \dots, \ell_T$.

1. Per $m = 1, \dots, T$, parti da $r = n^m$.
2. Sottrai $d\,\ell_d$ da $r$ per ogni divisore $d < m$ di $m$.
3. Poni $\ell_m = r/m$.
:::

```go file=examples/A9/pbw/pbw.go region=witt
l := make([]*big.Int, top+1)
power := big.NewInt(1)
for m := 1; m <= top; m++ {
    power.Mul(power, big.NewInt(n)) // n^m, the number of words
    rest := new(big.Int).Set(power)
    for d := 1; d < m; d++ {
        if m%d == 0 { // take away d l_d for the proper divisors
            rest.Sub(rest, new(big.Int).Mul(big.NewInt(int64(d)), l[d]))
        }
    }
    l[m] = rest.Div(rest, big.NewInt(int64(m)))
}
return l
```

::: check chk:pbw-free
1. Quanto è $\mathcal{L}(X)$ quando $X$ ha un elemento?
2. Calcola $\ell_1, \ell_2, \ell_3$ per $n = 3$.
3. Scrivi $[y, [x, y]]$ come combinazione di parole in $k\langle x, y \rangle$.
:::
