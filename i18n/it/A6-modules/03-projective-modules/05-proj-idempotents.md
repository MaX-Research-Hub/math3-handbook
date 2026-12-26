---
title: Matrici idempotenti
source: content/A6-modules/03-projective-modules/05-proj-idempotents.md
source_hash: "6521bcbb"
translator: agent
reviewed_by: ""
---

## Moduli proiettivi come matrici

Un modulo proiettivo finitamente generato è un addendo diretto di un certo $R^n$, e un addendo diretto è l'immagine di un endomorfismo idempotente. Su un anello qualsiasi, scriviamo gli elementi di $R^n$ come righe. Per il Capitolo 1 (@thm:lmod-end-free e la @sec:lmod-free), gli endomorfismi di $R^n$ sono le applicazioni $u \mapsto ua$ per $a \in M_n(R)$, e la composizione di $u \mapsto ua$ e poi $u \mapsto ub$ è $u \mapsto uab$. Quindi l'endomorfismo $u \mapsto ue$ è idempotente esattamente quando $e^2 = e$ in $M_n(R)$.

::: theorem thm:proj-idempotent (Moduli proiettivi e matrici idempotenti) {lean="none: this library has not stated parts 1 and 3 yet"}
Sia $R$ un anello.

1. Un $R$-modulo sinistro $P$ è finitamente generato e proiettivo esattamente quando $P \cong R^n e = \{ue : u \in R^n\}$ per un certo $n$ e un certo $e \in M_n(R)$ idempotente.
2. Per un $e \in M_n(R)$ idempotente, $R^n = R^n e \oplus R^n(1 - e)$.
3. Se $e \in M_n(R)$ è idempotente e $f = g^{-1}eg$ per un $g \in M_n(R)$ invertibile, allora $f$ è idempotente e $R^n f \cong R^n e$.
:::

::: proof
1. Se $P$ è generato da $n$ elementi ed è proiettivo, il punto 4 del @thm:proj-equivalent dà un endomorfismo idempotente di $R^n$ con immagine isomorfa a $P$, ed è $u \mapsto ue$ con $e^2 = e$. Viceversa $R^n e$ è generato dalle righe di $e$ ed è un addendo diretto di $R^n$ per il punto 2, quindi è proiettivo.

2. Questo è il @thm:lmod-summands-idempotents per l'idempotente $u \mapsto ue$.

3. $f^2 = g^{-1}e^2g = f$. L'applicazione $x \mapsto xg$ manda $R^n e$ in $R^n f$, poiché $ueg = ugf$, e $x \mapsto xg^{-1}$ rimanda $R^n f$ in $R^n e$ nello stesso modo. Le due applicazioni sono inverse l'una dell'altra e $R$-lineari.
:::

Su un anello commutativo possiamo usare le colonne invece delle righe. Allora $eR^n = \{ev : v \in R^n\}$ è l'immagine dell'idempotente $v \mapsto ev$, e il teorema vale con $eR^n$ al posto di $R^n e$. Per l'ideale $I$ della @sec:proj-ideal, la matrice $e$ dell'@eq:proj-ideal-idempotent soddisfa $eR^2 = \varphi(I) \cong I$.

Il viceversa del punto 3 non vale. Se $f = g^{-1}eg$, allora $x \mapsto xg$ manda anche $R^n(1 - e)$ su $R^n(1 - f)$, quindi idempotenti coniugati hanno immagini isomorfe e complementi isomorfi. Due idempotenti con immagini isomorfe e complementi non isomorfi non sono coniugati, e la @sec:proj-stably-free trova una tale coppia in $M_3(R)$ per l'anello $R$ delle funzioni polinomiali sulla sfera. Viceversa, $e$ e $f$ sono coniugati quando valgono sia $R^n e \cong R^n f$ sia $R^n(1 - e) \cong R^n(1 - f)$ (@exr:proj-conjugate).

## Traccia e rango su un campo

::: proposition prop:proj-trace-rank (La traccia di un idempotente)
Sia $k$ un campo e sia $e \in M_n(k)$ idempotente di rango $r$. Allora $e$ è coniugato a $\operatorname{diag}(1, \dots, 1, 0, \dots, 0)$ con $r$ elementi uguali a $1$, e $\operatorname{tr} e = r \cdot 1$ in $k$. Due idempotenti di $M_n(k)$ sono coniugati esattamente quando hanno lo stesso rango.
:::

::: proof
Agiamo sulle colonne. Per il punto 2 del @thm:proj-idempotent per le colonne, $k^n = ek^n \oplus (1 - e)k^n$, e $(1 - e)k^n = \ker e$. Su $ek^n$ l'applicazione $e$ è l'identità, poiché $e(ev) = ev$, e su $\ker e$ è $0$. Prendiamo una base di $ek^n$, di $r$ vettori, seguita da una base di $\ker e$. In questa base $e$ ha matrice $\operatorname{diag}(1, \dots, 1, 0, \dots, 0)$. La traccia non cambia per coniugio, quindi $\operatorname{tr} e = r \cdot 1$. Due idempotenti di rango $r$ sono entrambi coniugati alla stessa matrice diagonale, quindi sono coniugati. Matrici coniugate hanno lo stesso rango.
:::

::: lean prop:proj-trace-rank
:::

La @fig:proj-idempotent mostra la scomposizione della dimostrazione per $e = \begin{pmatrix} 1 & 1 \\ 0 & 0 \end{pmatrix}$. Nella base $(1, 0)$, $(1, -1)$ la sua matrice è $\operatorname{diag}(1, 0)$, con traccia $1$ e rango $1$. In caratteristica $p$ la traccia dà il rango solo modulo $p$: su $\mathbb{F}_2$ l'identità di $M_2(\mathbb{F}_2)$ ha traccia $0$ e rango $2$.

::: figure fig:proj-idempotent {fig=a6-proj-idempotent width=0.85}
L'idempotente $e = \begin{pmatrix} 1 & 1 \\ 0 & 0 \end{pmatrix}$ proietta $k^2$ sulla sua immagine, la retta di $(1, 0)$, lungo il suo nucleo, la retta di $(1, -1)$. Ogni $v$ si spezza come $v = ev + (v - ev)$, quindi $k^2 = \operatorname{im} e \oplus \ker e$.
:::

Su un dominio $R$ con campo delle frazioni $K$, un idempotente $e \in M_n(R)$ è anche un idempotente di $M_n(K)$, e il suo rango lì è un numero che possiamo calcolare. Per la matrice @eq:proj-ideal-idempotent su $R = \mathbb{Z}[\sqrt{-5}]$, con $K = \mathbb{Q}(\sqrt{-5})$, la traccia è $1$, quindi il rango su $K$ è $1$: l'ideale $I$ ha rango $1$, come deve essere per un ideale.

## Verifica di un idempotente al calcolatore

::: algorithm alg:proj-idempotent (Verificare una matrice idempotente)
Ingressi: una matrice quadrata $e$ su $\mathbb{Z}$, $\mathbb{Q}$ o $\mathbb{Z}[\sqrt{-5}]$. Uscita: se $e^2 = e$ e, in caso affermativo, la traccia di $e$ e il suo rango sul campo delle frazioni.

1. Calcola $e^2$ e confrontala con $e$ elemento per elemento. Se differiscono, fermati.
2. Restituisci la somma degli elementi diagonali come traccia.
3. Su $\mathbb{Z}$ o $\mathbb{Q}$, calcola il rango su $\mathbb{Q}$ con l'eliminazione di Gauss. Su $\mathbb{Z}[\sqrt{-5}]$, sostituisci ogni elemento $a + b\sqrt{-5}$ con il blocco $2 \times 2$ $\begin{pmatrix} a & -5b \\ b & a \end{pmatrix}$, calcola il rango del risultato su $\mathbb{Q}$ e dividilo per $2$.
:::

::: lean alg:proj-idempotent
:::

Il blocco nel passo 3 è la matrice della moltiplicazione per $a + b\sqrt{-5}$ su $K = \mathbb{Q}(\sqrt{-5})$ nella base $1$, $\sqrt{-5}$. Quindi la matrice a blocchi è la matrice di $e$ come applicazione $\mathbb{Q}$-lineare di $K^n$. Poiché $K$ ha dimensione $2$ su $\mathbb{Q}$, il suo rango su $\mathbb{Q}$ è il doppio del rango di $e$ su $K$. Il caso $\mathbb{Z}[\sqrt{-5}]$ in `examples/A6/projective`:

```go file=examples/A6/projective/projective.go region=idempotent
if !IsIdempotent[Z5](Sqrt5{}, e) {
    return Idempotent[Z5]{}, ErrNotIdempotent
}
tr := Trace[Z5](Sqrt5{}, e)
rank := RankQ(RealForm(e)) / 2
```

I test verificano quattro idempotenti su $\mathbb{Q}$, tra cui $\begin{pmatrix} 1 & 1 \\ 0 & 0 \end{pmatrix}$ e uno di rango $2$ in $M_3(\mathbb{Q})$, e rifiutano la matrice con tutti gli elementi uguali a $1$. Su $\mathbb{Z}[\sqrt{-5}]$ verificano che la matrice $e$ dell'@eq:proj-ideal-idempotent è idempotente con traccia $1$ e rango $1$, e che $1 - e$ è idempotente di rango $1$. Verificano inoltre che la prima riga di $e$ è $-(2, 1 + \sqrt{-5})$ e che nessun elemento di piccola dimensione ha norma $2$.

::: check chk:proj-idempotents
1. Dimostra che $e = \begin{pmatrix} 2 & -2 \\ 1 & -1 \end{pmatrix}$ è idempotente su $\mathbb{Q}$, e trova la sua traccia, la sua immagine e il suo nucleo.
2. $\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$ è coniugata in $M_2(\mathbb{Q})$ a un idempotente di traccia $1$?
3. Su $\mathbb{Z}/6$, qual è l'immagine di $u \mapsto ue$ per $e = \operatorname{diag}(3, 1)$, e quest'immagine è libera?
:::
