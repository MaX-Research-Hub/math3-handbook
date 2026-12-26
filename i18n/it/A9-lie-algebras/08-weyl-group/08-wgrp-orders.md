---
title: Ordini e numero di Coxeter
source: content/A9-lie-algebras/08-weyl-group/08-wgrp-orders.md
source_hash: "2bb00a24"
translator: agent
reviewed_by: ""
---

Conosciamo l'ordine di $W$ per i tipi classici. Ora lo calcoliamo per ogni sistema di radici, anche per quelli grandi.

## L'ordine da una catena di sottogruppi

Per $0 \leq k \leq \ell$ sia $W_k$ il sottogruppo di $W$ generato da $s_1, \dots, s_k$. Quindi $W_0 = \{e\}$ e $W_\ell = W$. Le radici nel sottospazio $E_k$ generato da $\alpha_1, \dots, \alpha_k$ formano un sistema di radici in $E_k$ con questa base: (B2) per $\Delta$ dice che i loro coefficienti sono interi di un solo segno. Per il @thm:wgrp-generated il suo gruppo di Weyl è generato da $s_1, \dots, s_k$. Quindi $W_k$ è questo gruppo di Weyl, esteso con l'identità sui vettori ortogonali a $E_k$.

Sia $k \geq 1$ e sia $v \in E_k$ il vettore con $\langle v, \alpha_k\rangle = 1$ e $\langle v, \alpha_j\rangle = 0$ per $j < k$. Si trova nella camera fondamentale chiusa di $W_k$. Per la @prop:wgrp-stabilizer il suo stabilizzatore in $W_k$ è generato da $s_1, \dots, s_{k-1}$, quindi è $W_{k-1}$. Per il teorema orbita-stabilizzatore (@thm:act-orbit-stabilizer)
$$ \lvert W_k\rvert = \lvert W_kv\rvert \cdot \lvert W_{k-1}\rvert . $$ {#eq:wgrp-chain}

::: algorithm alg:wgrp-order (L'ordine del gruppo di Weyl)
Ingressi: gli interi $a_{ij} = \langle\alpha_i, \alpha_j\rangle$. Uscita: $\lvert W\rvert$.

1. Per $k = \ell, \ell - 1, \dots, 1$ prendi il punto con $p_k = 1$ e $p_j = 0$ per $j \neq k$. Trova la sua orbita per $s_1, \dots, s_k$ con l'@alg:wgrp-orbit.
2. Restituisci il prodotto delle dimensioni delle $\ell$ orbite.
:::

Il punto dell'algoritmo ha $p_j = 0$ anche per $j > k$, quindi può differire da $v$ di un vettore ortogonale a $E_k$. Il gruppo $W_k$ fissa questa differenza, quindi le orbite hanno la stessa dimensione.

```go file=examples/A9/weyl/weyl.go region=chain
for k := len(a); k > 0; k-- {
    p := make([]int, len(a))
    p[k-1] = 1
    orbit, _ := Orbit(a, p, k)
    sizes = append(sizes, len(orbit))
}
```

::: example ex:wgrp-chain-d4 (La catena per $D_4$)
Le radici semplici sono $\varepsilon_1 - \varepsilon_2$, $\varepsilon_2 - \varepsilon_3$, $\varepsilon_3 - \varepsilon_4$ e $\varepsilon_3 + \varepsilon_4$. Per $k = 4$ il punto è $v = \tfrac12(1, 1, 1, 1)$. È ortogonale alle prime tre radici semplici, e $\langle v, \alpha_4\rangle = 1$. Gli elementi di $W(D_4)$ permutano le coordinate e cambiano un numero pari di segni. Quindi l'orbita consiste nei vettori $\tfrac12(\pm1, \pm1, \pm1, \pm1)$ con un numero pari di segni meno. Ce ne sono $1 + 6 + 1 = 8$.

Le prime tre riflessioni semplici scambiano coordinate vicine, quindi $W_3$, $W_2$ e $W_1$ sono $S_4$, $S_3$ e $S_2$. Per $k = 3$ possiamo prendere il punto $(0, 0, 0, -1)$, e la sua orbita ha $4$ punti. Per $k = 2$ e $k = 1$ le orbite hanno $3$ e $2$ punti nello stesso modo. Quindi $\lvert W(D_4)\rvert = 8 \cdot 4 \cdot 3 \cdot 2 = 192$. Questo è coerente con $2^3 \cdot 4!$ della @prop:wgrp-classical.
:::

## I tipi eccezionali

Il Capitolo 9 costruisce $F_4$, $E_6$, $E_7$ ed $E_8$. Per questa sezione ci servono solo le loro radici semplici, come dati:

- $F_4$ in $\mathbb{R}^4$: $\varepsilon_2 - \varepsilon_3$, $\varepsilon_3 - \varepsilon_4$, $\varepsilon_4$, $\tfrac12(\varepsilon_1 - \varepsilon_2 - \varepsilon_3 - \varepsilon_4)$;
- $E_8$ in $\mathbb{R}^8$: $\alpha_1 = \tfrac12(\varepsilon_1 - \varepsilon_2 - \varepsilon_3 - \dots - \varepsilon_7 + \varepsilon_8)$, $\alpha_2 = \varepsilon_1 + \varepsilon_2$, e $\alpha_i = \varepsilon_{i-1} - \varepsilon_{i-2}$ per $3 \leq i \leq 8$;
- $E_7$ ed $E_6$: le prime sette e le prime sei radici semplici di $E_8$.

I numeri $\langle\alpha_i, \alpha_j\rangle$ di questi vettori sono interi. Il nostro programma applica le riflessioni semplici finché non compare nulla di nuovo. Trova $48$, $72$, $126$ e $240$ vettori, e i coefficienti di ogni vettore hanno un solo segno.

Questo basta per sapere che abbiamo sistemi di radici con queste basi. Ogni vettore $w\alpha_i$ nell'insieme $\Phi$ è una combinazione intera di $\Delta$. Il calcolo dell'@eq:wgrp-conjugate usa solo il fatto che $w$ conserva il prodotto scalare. Quindi la riflessione in $w\alpha_i$ è $ws_iw^{-1}$, che conserva $\Phi$. Questo dà (R1) e (R3). Il numero $\langle w\alpha_i, w'\alpha_j\rangle = \langle w'^{-1}w\alpha_i, \alpha_j\rangle$ è un intero, e questo è (R4). Per (R2) basta trattare una radice semplice, poiché ogni elemento di $\Phi$ è $w\alpha_i$ e possiamo applicare $w^{-1}$. Se $\alpha_i$ e $c\alpha_i = w\alpha_j$ sono entrambi in $\Phi$, allora $c$ è un intero, e anche $1/c$, poiché $w^{-1}\alpha_i = \tfrac1c\alpha_j$. Quindi $c = \pm1$, e (R2) segue.

Ora l'@alg:wgrp-order dà gli ordini. Per $E_8$ le dimensioni delle otto orbite sono $240, 56, 27, 16, 10, 3, 2, 2$, e il loro prodotto è $696729600$. Per $F_4$ le dimensioni sono $24, 8, 3, 2$ con prodotto $1152$. La tabella raccoglie gli ordini, insieme al numero $N$ di radici positive e a un numero $h_W$ che definiamo di seguito.

| Tipo | $N$ | $\lvert W\rvert$ | $h_W$ |
| --- | --- | --- | --- |
| $A_1$, $A_2$, $A_3$, $A_4$ | $1$, $3$, $6$, $10$ | $2$, $6$, $24$, $120$ | $2$, $3$, $4$, $5$ |
| $B_2$, $B_3$, $B_4$ | $4$, $9$, $16$ | $8$, $48$, $384$ | $4$, $6$, $8$ |
| $D_4$, $D_5$ | $12$, $20$ | $192$, $1920$ | $6$, $8$ |
| $G_2$ | $6$ | $12$ | $6$ |
| $F_4$ | $24$ | $1152$ | $12$ |
| $E_6$ | $36$ | $51840$ | $12$ |
| $E_7$ | $63$ | $2903040$ | $18$ |
| $E_8$ | $120$ | $696729600$ | $30$ |

## Il prodotto di tutte le riflessioni semplici

::: definition def:wgrp-coxeter-number (Numero di Coxeter)
Sia $\Phi$ un sistema di radici irriducibile con la base $\alpha_1, \dots, \alpha_\ell$. Il **numero di Coxeter di un sistema di radici** $\Phi$ è l'ordine $h_W$ dell'elemento $c = s_1s_2\cdots s_\ell$ di $W$.
:::

::: lean def:wgrp-coxeter-number
:::

In $A_2$ l'elemento $c = s_1s_2$ è una rotazione di $120^\circ$, quindi $h_W = 3$ (@fig:wgrp-coxeter-element-a2).

::: figure fig:wgrp-coxeter-element-a2 {fig=a9-wgrp-coxeter-element-a2 width=0.55}
L'elemento $c = s_1s_2$ di $W(A_2)$. Lo specchio di $\alpha_2$ manda $v$ in $s_2v$, in grigio, e lo specchio di $\alpha_1$ manda $s_2v$ in $cv$. Questa è una rotazione di $120^\circ$. Dopo tre rotazioni, attraverso $cv$ e $c^2v$, si torna a $v$.
:::

Il numero $h_W$ dipende dalle nostre scelte? La definizione usa una base e un ordine dei suoi elementi.

- *La base.* Per il @thm:wgrp-regular ogni altra base è $u\Delta$ con $u \in W$. Le sue riflessioni sono $us_iu^{-1}$, e il loro prodotto è $ucu^{-1}$ se numeriamo la base nello stesso modo. Questo ha lo stesso ordine di $c$.
- *L'ordine delle riflessioni semplici.* Spostare il primo fattore in fondo dà $s_2\cdots s_\ell s_1 = s_1cs_1$, un coniugato di $c$. L'ordine opposto dà $c^{-1}$. Quindi queste modifiche non contano. Per tutti gli altri ordini usiamo il teorema seguente.

::: theorem thm:wgrp-coxeter-conjugate (Prodotti di tutte le riflessioni semplici, senza dimostrazione) {lean="none: Mathlib has no Coxeter elements, and the book gives no proof"}
Sia $\Delta$ una base di un sistema di radici $\Phi$. Due qualsiasi prodotti di tutte le riflessioni semplici di $\Delta$, ciascuna usata una volta e in due ordini qualsiasi, sono coniugati in $W$. Una dimostrazione si trova in [@humphreys1990, Proposizione 3.16]; si veda anche [@armstrong2009, Lemma 2.6.2].
:::

Quindi $h_W$ dipende solo da $\Phi$. Il nostro test calcola l'ordine per venti ordini casuali dei fattori in ogni tipo irriducibile di rango al più $8$, e non trova nessun altro valore.

::: proposition prop:wgrp-coxeter-table (Numeri di Coxeter) {lean="none: a computation of the Coxeter numbers of all types; Mathlib does not construct the root systems of each type"}
I sistemi di radici irriducibili dei seguenti tipi hanno questi numeri di Coxeter.

| Tipo | $A_n$ | $B_n$, $C_n$ | $D_n$, $n \geq 3$ | $G_2$ | $F_4$ | $E_6$ | $E_7$ | $E_8$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $h_W$ | $n + 1$ | $2n$ | $2n - 2$ | $6$ | $12$ | $12$ | $18$ | $30$ |

In ciascuno di questi tipi $2N = \ell h_W$.
:::

::: proof
Usiamo le basi della @prop:rsys-classical.

*$A_n$.* Qui $c$ è il prodotto $(1\ 2)(2\ 3)\cdots(n\ \ n{+}1)$ di trasposizioni, e l'ultimo fattore agisce per primo. Manda $i$ in $i + 1$ per $i \leq n$, e $n + 1$ in $1$. Quindi è un ciclo di $n + 1$ lettere, e il suo ordine è $n + 1$.

*$B_n$ e $C_n$.* L'ultimo fattore cambia il segno dell'ultima coordinata. Quindi $c\varepsilon_i = \varepsilon_{i+1}$ per $i < n$, e $c\varepsilon_n = -\varepsilon_1$. Le potenze di $c$ mandano $\varepsilon_1$ in $\varepsilon_2, \dots, \varepsilon_n, -\varepsilon_1, \dots, -\varepsilon_n$ e poi di nuovo in $\varepsilon_1$. Quindi l'ordine è $2n$.

*$D_n$.* Il prodotto $s_{n-1}s_n$ cambia i segni delle ultime due coordinate. Quindi $c\varepsilon_i = \varepsilon_{i+1}$ per $i < n - 1$, $c\varepsilon_{n-1} = -\varepsilon_1$ e $c\varepsilon_n = -\varepsilon_n$. Come prima, $c$ ha ordine $2(n - 1)$ sulle prime $n - 1$ coordinate. Questo è pari, quindi $c^{2n-2}\varepsilon_n = \varepsilon_n$, e l'ordine è $2n - 2$.

*Gli altri tipi.* In $G_2$ l'ordine di $s_1s_2$ è $m_{12} = 6$. Per $F_4$, $E_6$, $E_7$ ed $E_8$ il nostro programma applica $c$ alle radici semplici finché tutte sono tornate al punto di partenza.

*L'equazione.* Il numero di radici $2N$ è $n(n + 1)$, $2n^2$ e $2n(n - 1)$ nei tipi classici. Per gli altri è $12 = 2 \cdot 6$, $48 = 4 \cdot 12$, $72 = 6 \cdot 12$, $126 = 7 \cdot 18$ e $240 = 8 \cdot 30$.
:::

Il Capitolo 9 dimostra che questo elenco di tipi è completo. Quindi l'equazione vale per ogni sistema di radici irriducibile. Esiste anche una dimostrazione con gli autovalori di $c$, senza l'elenco.

::: theorem thm:wgrp-coxeter-roots (Radici e numero di Coxeter, senza dimostrazione) {lean="none: Mathlib has no Coxeter numbers, and the book gives no proof"}
Sia $\Phi$ un sistema di radici irriducibile di rango $\ell$ con $N$ radici positive. Allora $2N = \ell h_W$. Steinberg ha dato una dimostrazione che tratta tutti i tipi insieme [@steinberg1959]. Una breve deduzione dal teorema di Coxeter sugli autovalori di $c$ si trova in [@armstrong2009, Sezione 2.7], dove il teorema di Coxeter è enunciato senza dimostrazione.
:::

L'ipotesi «irriducibile» è necessaria. In $A_1 \times A_2$ l'elemento $s_1s_2s_3$ ha ordine $6$, ma $2N = 8$ e $\ell = 3$.

L'ordine di $W$ è anche il prodotto dei gradi di $\ell$ polinomi su $E$, per il teorema di Chevalley sui polinomi che $W$ non cambia. Per $A_2$ i gradi sono $2$ e $3$. Non usiamo questo fatto. La formula del prodotto si trova in [@humphreys1990, Sezione 3.9].

::: check chk:wgrp-orders
1. Calcola a mano le dimensioni delle orbite nell'@alg:wgrp-order per $A_3$, e verifica l'ordine $24$.
2. Un sistema di radici di rango $7$ è irriducibile e ha numero di Coxeter $18$. Quante radici ha?
3. In $B_2$ calcola $c = s_1s_2$ e tutte le sue potenze. Quale di esse è $w_0$?
:::
