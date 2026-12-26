---
title: Il teorema di Poincaré-Birkhoff-Witt
source: content/A9-lie-algebras/10-enveloping-pbw/04-pbw-theorem.md
source_hash: "ff44c08a"
translator: agent
reviewed_by: ""
---

## L'enunciato

Sia $(x_i)_{i \in I}$ una base di $L$ e scegliamo un ordine totale sull'insieme degli indici $I$. Ogni spazio vettoriale ammette una base e ogni insieme ammette un ordine totale, quindi questo è possibile per ogni algebra di Lie, anche in dimensione infinita. Un monomio ordinato è un prodotto
$$ x_{i_1}x_{i_2} \cdots x_{i_p} \qquad \text{con } i_1 \le i_2 \le \dots \le i_p , \quad p \ge 0 , $$ {#eq:pbw-ordered}
di elementi della base in $U(L)$, dove $x_i$ sta per $\iota(x_i)$. Per $p = 0$ è $1$.

::: theorem thm:pbw-theorem (Poincaré-Birkhoff-Witt) {lean="none: Mathlib has no Poincaré Birkhoff Witt theorem in v4.36.0"}
Sia $L$ un'algebra di Lie su un campo $k$, di dimensione qualsiasi.

1. L'omomorfismo $\varphi \colon S(L) \to \operatorname{gr} U(L)$ della @prop:pbw-surjection è un isomorfismo.
2. Per ogni base $(x_i)_{i \in I}$ di $L$ e per ogni ordine totale su $I$, i monomi ordinati formano una base di $U(L)$. Quelli con $p \le m$ formano una base di $U_m(L)$.
:::

Questo è il **teorema di Poincaré-Birkhoff-Witt**, o teorema PBW. Sappiamo dalla @prop:pbw-surjection che i monomi ordinati generano. Per vedere che sono linearmente indipendenti, li facciamo agire sull'algebra dei polinomi.

## Un modulo sui polinomi

Sia $z_i$ l'immagine di $x_i$ in $S = S(L)$. Allora $S$ è l'algebra dei polinomi nelle variabili $z_i$, $i \in I$. (Per una base finita questa è la seconda parte del @thm:talg-polynomials, e la stessa dimostrazione funziona per ogni $I$.) Per una successione $M = (i_1, \dots, i_p)$ con $i_1 \le \dots \le i_p$ poniamo $z_M = z_{i_1} \cdots z_{i_p}$ e $|M| = p$. I $z_M$ formano una base di $S$. Scriviamo $i \le M$ quando $i \le i_1$, e anche quando $M$ è vuoto. Sia $S_p$ il sottospazio generato dai $z_M$ con $|M| \le p$.

::: lemma lem:pbw-module-on-s (L'azione sui polinomi) {lean="none: a step in the proof of the PBW theorem, which Mathlib does not have"}
Esiste una struttura di $L$-modulo su $S$ con
$$ x_i \cdot z_M = z_iz_M \quad \text{se } i \le M , \qquad x_i \cdot z_M - z_iz_M \in S_p \quad \text{per ogni } i \text{ e } |M| = p . $$ {#eq:pbw-action}
:::

::: proof
Dimostriamo per induzione su $p$ che esiste esattamente un'applicazione bilineare $L \times S_p \to S_{p+1}$, $(x, s) \mapsto x \cdot s$, tale che

1. $(A_p)$: $x_i \cdot z_M = z_iz_M$ per $i \le M$ e $|M| \le p$;
2. $(B_p)$: $x_i \cdot z_M - z_iz_M \in S_q$ per ogni $i$ e ogni $M$ con $|M| = q \le p$;
3. $(C_p)$: $x_i \cdot (x_j \cdot z_N) = x_j \cdot (x_i \cdot z_N) + [x_i, x_j] \cdot z_N$ per ogni $i, j$ e $|N| \le p - 1$.

Per $(B_p)$ i termini in $(C_p)$ sono ben definiti. La restrizione dell'applicazione per $p$ a $S_{p-1}$ soddisfa le condizioni per $p - 1$, quindi per unicità coincide con l'applicazione per $p - 1$. Così le applicazioni si incollano in un'unica applicazione $L \times S \to S$. Per $(C_p)$ per ogni $p$ si tratta di una struttura di modulo, e $(A_p)$ e $(B_p)$ danno l'@eq:pbw-action.

*Inizio.* Per $p = 0$ la condizione $(A_0)$ dice $x_i \cdot 1 = z_i$. Questo definisce l'applicazione, e le altre condizioni valgono.

*Definizione.* Sia $p \ge 1$ e supponiamo che l'applicazione per $p - 1$ esista ed sia unica. Dobbiamo definire $x_i \cdot z_M$ per $|M| = p$. Se $i \le M$, allora $(A_p)$ lascia solo $z_iz_M$. Altrimenti scriviamo $M = (j, N)$, dove $j$ è il primo indice. Allora $j \le N$, $j < i$ e $|N| = p - 1$. Per $(A_{p-1})$, $z_M = x_j \cdot z_N$. Per $(B_{p-1})$, $x_i \cdot z_N = z_iz_N + w$ con $w \in S_{p-1}$. La condizione $(C_p)$ richiede
$$ x_i \cdot z_M = x_i \cdot (x_j \cdot z_N) = x_j \cdot (z_iz_N) + x_j \cdot w + [x_i, x_j] \cdot z_N . $$
Qui $z_iz_N$ è il monomio degli indici $i$ e $N$ in ordine crescente, e $j$ è minore o uguale a ciascuno di essi. Allora $(A_p)$ dà $x_j \cdot (z_iz_N) = z_jz_iz_N = z_iz_M$. Quindi l'unica scelta è
$$ x_i \cdot z_M = z_iz_M + x_j \cdot w + [x_i, x_j] \cdot z_N . $$ {#eq:pbw-define}
Gli ultimi due termini sono noti dall'applicazione per $p - 1$, e appartengono a $S_p$. Estendiamo per linearità. Allora $(A_p)$ e $(B_p)$ valgono, e l'unicità è dimostrata. Resta da verificare $(C_p)$ per $|N| = p - 1$, poiché per $N$ più corti si ha $(C_{p-1})$.

*Condizione $(C_p)$, i casi facili.* Se $i = j$, entrambi i membri coincidono, poiché $[x_i, x_i] = 0$. Se $(C_p)$ vale per $(i, j)$, vale per $(j, i)$, poiché $[x_j, x_i] = -[x_i, x_j]$. Sia quindi $i > j$. Se $j \le N$, poniamo $M = (j, N)$. Allora $x_i \cdot (x_j \cdot z_N) = x_i \cdot z_M$ è dato dall'@eq:pbw-define. Inoltre
$$ x_j \cdot (x_i \cdot z_N) = x_j \cdot (z_iz_N) + x_j \cdot w = z_iz_M + x_j \cdot w . $$
La differenza è $[x_i, x_j] \cdot z_N$, come afferma $(C_p)$. Quindi $(C_p)$ vale ogni volta che almeno uno dei due indici è $\le N$.

*Il caso con l'identità di Jacobi.* Ora né $i \le N$ né $j \le N$. Allora $N$ non è vuoto. Scriviamo $N = (l, Q)$ con $l \le Q$, quindi $l < i$, $l < j$ e $|Q| = p - 2$. Omettiamo i punti e leggiamo $xys$ come $x \cdot (y \cdot s)$. Per $(A_{p-1})$ e $(C_{p-1})$,
$$ x_jz_N = x_jx_lz_Q = x_lx_jz_Q + [x_j, x_l]z_Q . $$ {#eq:pbw-first-swap}
Applichiamo $x_i$. Nel primo termine, $x_jz_Q = z_jz_Q + w'$ con $w' \in S_{p-2}$. Il monomio $z_jz_Q$ ha grado $p - 1$, e $l$ è minore o uguale a ciascuno dei suoi indici. Quindi $(C_p)$ per la coppia $(i, l)$ vale su $z_jz_Q$ per i casi facili. Su $w'$ vale per $(C_{p-1})$. Nel secondo termine dell'@eq:pbw-first-swap usiamo $(C_{p-1})$ su $z_Q$. Il risultato è
$$ x_ix_jz_N = x_lx_ix_jz_Q + [x_i, x_l]x_jz_Q + [x_j, x_l]x_iz_Q + [x_i, [x_j, x_l]]z_Q . $$
Lo stesso vale con $i$ e $j$ scambiati. Sottraiamo le due equazioni. I due termini centrali si scambiano tra loro, quindi si eliminano, e
$$ (x_ix_j - x_jx_i)z_N = x_l(x_ix_j - x_jx_i)z_Q + [x_i, [x_j, x_l]]z_Q - [x_j, [x_i, x_l]]z_Q . $$
Per $(C_{p-1})$ il primo termine a destra è $x_l[x_i, x_j]z_Q$. Ancora per $(C_{p-1})$ questo è $[x_i, x_j]x_lz_Q + [x_l, [x_i, x_j]]z_Q$, e $x_lz_Q = z_N$. Quindi
$$ (x_ix_j - x_jx_i)z_N = [x_i, x_j]z_N + \bigl([x_l, [x_i, x_j]] + [x_i, [x_j, x_l]] + [x_j, [x_l, x_i]]\bigr)z_Q . $$
Per l'identità di Jacobi la somma nelle parentesi grandi è $0$. Questa è la condizione $(C_p)$.
:::

L'identità di Jacobi entra in gioco in un punto, dove tre lettere stanno in ordine sbagliato. L'@ex:pbw-no-jacobi ha mostrato che non si può ometterla.

## La dimostrazione del teorema

::: proof (Dimostrazione del @thm:pbw-theorem)
Dimostriamo prima il punto 2. Per la @prop:pbw-surjection le classi dei monomi ordinati di lunghezza $p$ generano $\operatorname{gr}_p U(L)$, poiché i $z_M$ con $|M| = p$ generano $S^p(L)$. Per induzione su $m$, i monomi ordinati di lunghezza al più $m$ generano $U_m(L)$.

Per la @prop:pbw-modules il modulo $S$ del lemma è un $U(L)$-modulo sinistro. Sia $M = (i_1, \dots, i_p)$ con $i_1 \le \dots \le i_p$, e poniamo $x_M = x_{i_1} \cdots x_{i_p}$. La prima regola dell'@eq:pbw-action, applicata $p$ volte da destra, dà
$$ x_M \cdot 1 = x_{i_1} \cdots x_{i_{p-1}} \cdot z_{i_p} = \dots = z_{i_1} \cdots z_{i_p} = z_M . $$ {#eq:pbw-on-one}
I $z_M$ sono linearmente indipendenti in $S$. Quindi i $x_M$ sono linearmente indipendenti in $U(L)$.

Per il punto 1 dobbiamo dimostrare che $\varphi$ è iniettiva su ogni $S^p(L)$. Sia $\varphi(\sum_M c_Mz_M) = 0$ con $|M| = p$ per ogni $M$. Ciò significa che $\sum_M c_Mx_M$ appartiene a $U_{p-1}(L)$. Quindi è una combinazione di monomi ordinati più corti. Per il punto 2 tutti i $c_M$ sono $0$.
:::

::: definition def:pbw-basis (Base PBW)
Una **base PBW** di $U(L)$ è la base dei monomi ordinati @eq:pbw-ordered per una base di $L$ con un ordine totale.
:::

::: lean def:pbw-basis
:::

## Prime conseguenze

::: corollary cor:pbw-injective ($L$ è contenuta in $U(L)$) {lean="none: Mathlib does not prove that a Lie algebra embeds in its enveloping algebra over a field"}
1. L'applicazione $\iota \colon L \to U(L)$ è iniettiva. Quindi ogni algebra di Lie su un campo è isomorfa a una sottoalgebra di un'algebra associativa con la parentesi $ab - ba$.
2. Se $M$ è una sottoalgebra di $L$, allora $U(M) \to U(L)$ è iniettiva, e $U(L)$ è un $U(M)$-modulo sinistro libero.
:::

::: proof
1. I $x_i = \iota(x_i)$ sono monomi ordinati di lunghezza $1$, quindi sono linearmente indipendenti.
2. Scegliamo una base di $M$, estendiamola a una base di $L$, e poniamo per primi gli elementi di base di $M$. Allora ogni monomio ordinato di $L$ è $x_Ax_B$ in un unico modo, con un monomio ordinato $x_A$ di $M$ e un monomio ordinato $x_B$ negli altri elementi di base. Quindi $U(M) \to U(L)$ manda una base in elementi linearmente indipendenti, e i $x_B$ sono una base di $U(L)$ su $U(M)$.
:::

D'ora in poi scriviamo $x$ per $\iota(x)$ e consideriamo $L$ come un sottospazio di $U(L)$. Per $\dim L = n$ la stima dell'@ex:pbw-upper-bound è un'uguaglianza:
$$ \dim U_p(L) = \binom{n+p}{p} . $$ {#eq:pbw-dimension}

::: corollary cor:pbw-domain (Niente divisori dello zero) {lean="none: needs the PBW theorem, which Mathlib does not have"}
L'algebra $U(L)$ non ha divisori dello zero, e il grado di un prodotto è la somma dei gradi.
:::

::: proof
Per il teorema $\operatorname{gr} U(L) \cong S(L)$ è un'algebra dei polinomi su un campo. Due polinomi coinvolgono solo un numero finito di variabili, e un anello dei polinomi in un numero finito di variabili su un campo non ha divisori dello zero. Ora usiamo il @lem:pbw-leading.
:::

La dimostrazione del @thm:pbw-theorem usa il campo $k$ solo per scegliere una base di $L$. Quindi il teorema vale per un'algebra di Lie su un anello commutativo $R$ se $L$ è un $R$-modulo libero.

La @fig:pbw-staircase mostra la base per $\mathfrak{sl}_2$ come punti di un reticolo.

::: figure fig:pbw-staircase {fig=a9-pbw-staircase width=0.95}
La base PBW di $U(\mathfrak{sl}_2)$ fino al grado $3$. Il monomio $f^ah^be^c$ è il punto $(a, b, c)$, disegnato negli strati $b = 0, 1, 2, 3$. Gli strati hanno $10$, $6$, $3$ e $1$ punti, quindi ci sono in tutto $20 = \binom{6}{3}$.
:::

Il numero $N(d, p)$ di monomi ordinati in $d$ lettere di lunghezza al più $p$ soddisfa $N(d, p) = N(d - 1, p) + N(d, p - 1)$: o l'ultima lettera non compare, oppure compare e la togliamo una volta.

::: algorithm alg:pbw-count (Conteggio dei monomi ordinati)
Ingressi: $d = \dim L$ e un limite $m$. Uscita: $\dim U_p(L)$ per $p = 0, \dots, m$.

1. Poni $n_p = 1$ per ogni $p$: sono i numeri senza lettere.
2. Per ciascuna delle $d$ lettere, sostituisci $n_p$ con $n_p + n_{p-1}$ per $p = 1, 2, \dots, m$ in questo ordine.
3. Restituisci $n_0, \dots, n_m$.
:::

```go file=examples/A9/pbw/pbw.go region=count
n := make([]*big.Int, top+1) // with no letter there is only the monomial 1
for k := range n {
    n[k] = big.NewInt(1)
}
for range d { // one more letter: use it no time, or once more
    for k := 1; k <= top; k++ {
        n[k].Add(n[k], n[k-1])
    }
}
return n
```

Per $d = 3$ e $m = 5$ il programma restituisce $1, 4, 10, 20, 35, 56$.

::: check chk:pbw-theorem
1. Sia $L$ come nell'@ex:pbw-affine. Quale tra $1, x, y, xy, yx, x^2, y^2$ puoi eliminare per ottenere una base di $U_2(L)$?
2. Siano $x, y \in L$ linearmente indipendenti. Dimostra che $xy \neq 0$ in $U(L)$. Quando $xy$ e $yx$ sono linearmente indipendenti?
3. Dove la dimostrazione del @lem:pbw-module-on-s usa $[x, x] = 0$?
:::
