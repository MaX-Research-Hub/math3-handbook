---
title: Il gruppo di Weyl
source: content/A9-lie-algebras/08-weyl-group/02-wgrp-definition.md
source_hash: "faf83c10"
translator: agent
reviewed_by: ""
---

Le riflessioni di un qualsiasi sistema di radici generano un gruppo. Mostriamo che è finito e lo determiniamo per i tipi classici.

## Definizione

::: definition def:wgrp-weyl-group (Gruppo di Weyl)
Il **gruppo di Weyl** $W = W(\Phi)$ di un sistema di radici $\Phi$ in $E$ è il gruppo delle applicazioni lineari di $E$ generato dalle riflessioni $s_\alpha$ con $\alpha \in \Phi$.
:::

::: lean def:wgrp-weyl-group
:::

Poiché $s_\alpha^{-1} = s_\alpha$, gli elementi di $W$ sono i prodotti $s_{\beta_1}s_{\beta_2}\cdots s_{\beta_k}$ con $\beta_1, \dots, \beta_k \in \Phi$. Il prodotto vuoto è $e$. Per il sistema di radici di un'algebra di Lie semisemplice, $W$ è detto gruppo di Weyl dell'algebra.

::: proposition prop:wgrp-finite (L'azione sulle radici)
Sia $w \in W$.

1. $w$ conserva il prodotto scalare, $w\Phi = \Phi$, e $\langle wv, w\alpha\rangle = \langle v, \alpha\rangle$ per $v \in E$ e $\alpha \in \Phi$.
2. Se $w\alpha = \alpha$ per ogni $\alpha \in \Phi$, allora $w = e$. Quindi $W$ è isomorfo a un gruppo di permutazioni di $\Phi$ ed è finito.
3. $ws_\alpha w^{-1} = s_{w\alpha}$ per ogni $\alpha \in \Phi$.
:::

::: proof
1. Una riflessione conserva il prodotto scalare e manda $\Phi$ su $\Phi$ per (R3). Entrambe le proprietà si estendono ai prodotti. Il numero $\langle v, \alpha\rangle$ è definito tramite il prodotto scalare, quindi $w$ lo conserva.

2. Per (R1) le radici generano $E$. Un'applicazione lineare che fissa un insieme generatore è l'identità. Quindi l'omomorfismo da $W$ al gruppo delle permutazioni di $\Phi$ è iniettivo. L'insieme $\Phi$ è finito, e lo è anche questo gruppo.

3. Per $v \in E$ si ha
$$ ws_\alpha w^{-1}(v) = w\bigl(w^{-1}v - \langle w^{-1}v, \alpha\rangle\alpha\bigr) = v - \langle v, w\alpha\rangle w\alpha = s_{w\alpha}(v) , $$ {#eq:wgrp-conjugate}
dove il punto 1 dà $\langle w^{-1}v, \alpha\rangle = \langle v, w\alpha\rangle$.
:::

::: lean prop:wgrp-finite
:::

Il punto 3 afferma che $w$ trasforma lo specchio di $\alpha$ nello specchio di $w\alpha$. Useremo questa formula in quasi ogni dimostrazione che segue.

## Parti ortogonali

Sia $\Phi$ l'unione ortogonale di $\Phi_1$ e $\Phi_2$, con $E = E_1 \oplus E_2$. Una riflessione rispetto a una radice di $\Phi_1$ fissa ogni vettore di $E_2$ e manda $E_1$ in sé, e vale lo stesso con le due parti scambiate. Quindi le riflessioni delle due parti commutano, e ogni $w \in W$ è un prodotto $w_1w_2$ con $w_i$ nel gruppo generato dalle riflessioni di $\Phi_i$. Il fattore $w_i$ è la restrizione di $w$ a $E_i$, estesa con l'identità. Quindi $w$ determina $w_1$ e $w_2$, e
$$ W(\Phi) \cong W(\Phi_1) \times W(\Phi_2) . $$ {#eq:wgrp-product}
Per la @prop:rsys-decomposition ogni gruppo di Weyl è un prodotto diretto di gruppi di Weyl di sistemi di radici irriducibili. Per esempio, $W(A_1) = \{e, -1\}$ ha ordine $2$, e $W(A_1 \times A_1)$ ha ordine $4$.

## I tipi classici

Usiamo i sistemi di radici della @prop:rsys-classical. Una permutazione segnata di $\mathbb{R}^n$ è un'applicazione lineare con $w\varepsilon_i = c_i\varepsilon_{\sigma(i)}$, dove $\sigma$ è una permutazione e ogni $c_i$ è $1$ oppure $-1$. Diciamo che $w$ ha un cambio di segno in $i$ se $c_i = -1$.

::: proposition prop:wgrp-classical (Gruppi di Weyl dei tipi classici) {lean="none: Mathlib does not compute the Weyl groups of the classical types"}

1. $W(A_n)$ è isomorfo a $S_{n+1}$. È costituito dalle applicazioni $\varepsilon_i \mapsto \varepsilon_{w(i)}$ con $w \in S_{n+1}$, ristrette ai vettori con somma delle coordinate $0$. Il suo ordine è $(n + 1)!$.
2. $W(B_n) = W(C_n)$ è il gruppo di tutte le permutazioni segnate di $\mathbb{R}^n$. Il suo ordine è $2^nn!$.
3. $W(D_n)$ con $n \geq 2$ è il gruppo delle permutazioni segnate con un numero pari di cambi di segno. Il suo ordine è $2^{n-1}n!$.
:::

::: proof
1. Per l'@eq:wgrp-swap la riflessione in $\varepsilon_i - \varepsilon_j$ scambia le coordinate $i$ e $j$. Quindi $W(A_n)$ è generato dalle trasposizioni, e per la @prop:alt-transpositions-generate queste generano tutte le permutazioni delle $n + 1$ coordinate. Se una permutazione $w$ fissa $\varepsilon_i - \varepsilon_j$, allora $w(i) = i$. Quindi due permutazioni diverse danno applicazioni diverse di $E$.

2. I vettori $\varepsilon_i$ e $2\varepsilon_i$ hanno lo stesso specchio, e le altre radici di $B_n$ e $C_n$ sono le stesse. Quindi entrambi i gruppi hanno gli stessi generatori. La riflessione in $\varepsilon_i$ cambia il segno di $v_i$. La riflessione in $\varepsilon_i - \varepsilon_j$ scambia $v_i$ e $v_j$. La riflessione in $\varepsilon_i + \varepsilon_j$ manda $v$ in $v - (v_i + v_j)(\varepsilon_i + \varepsilon_j)$, quindi mette $-v_j$ al posto $i$ e $-v_i$ al posto $j$. Tutte queste applicazioni sono permutazioni segnate. Viceversa, una permutazione segnata è una permutazione delle coordinate seguita da cambi di segno, ed entrambi sono prodotti di riflessioni di radici. Il numero delle permutazioni segnate è $2^nn!$ (@prop:sdp-hyperoctahedral-order).

3. Questo è l'@exr:wgrp-dn. Il prodotto delle riflessioni in $\varepsilon_i - \varepsilon_j$ e $\varepsilon_i + \varepsilon_j$ cambia i segni di $v_i$ e $v_j$, e nient'altro.
:::

In *Gruppi* il gruppo del punto 2 si chiama gruppo iperottaedrale e si scrive $B_n$. In questo volume $B_n$ è il sistema di radici.

::: example ex:wgrp-small-orders (Ordini piccoli)
$W(A_3)$ ha $4! = 24$ elementi, $W(B_3)$ ha $2^3 \cdot 3! = 48$ e $W(D_4)$ ha $2^3 \cdot 4! = 192$. Il gruppo $W(D_3)$ ha $2^2 \cdot 3! = 24$ elementi, come deve essere: $A_3$ e $D_3$ sono isomorfi (@exr:rsys-a3-d3), e un isomorfismo di sistemi di radici trasforma riflessioni in riflessioni.
:::

::: check chk:wgrp-definition
1. Sia $w \in W(A_3)$ il $4$-ciclo con $w(1) = 2$, $w(2) = 3$, $w(3) = 4$, $w(4) = 1$, e sia $\alpha = \varepsilon_1 - \varepsilon_2$. Trova $w\alpha$ e verifica il punto 3 della @prop:wgrp-finite con le trasposizioni.
2. Quanto è grande $W(\Phi)$ per l'unione ortogonale di $A_2$ e $B_2$?
3. L'applicazione $-1$ appartiene a $W(D_3)$? E a $W(D_4)$?
:::
