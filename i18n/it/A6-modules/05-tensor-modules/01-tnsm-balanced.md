---
title: Applicazioni bilanciate
source: content/A6-modules/05-tensor-modules/01-tnsm-balanced.md
source_hash: "90f1a924"
translator: agent
reviewed_by: ""
---

## Dagli spazi vettoriali ai moduli

Il Capitolo 11 di A2 ha costruito il [[tensor-product|prodotto tensoriale]] $V \otimes W$ di due spazi vettoriali su un campo $F$. Ogni applicazione bilineare $\beta : V \times W \to U$ si fattorizza attraverso un'unica applicazione lineare $\tilde\beta : V \otimes W \to U$, con $\tilde\beta(v \otimes w) = \beta(v, w)$ (per la @def:tp-tensor-product). Se $V$ e $W$ hanno basi $e_1, \dots, e_m$ e $f_1, \dots, f_n$, i $mn$ tensori $e_i \otimes f_j$ formano una base di $V \otimes W$ (per il @thm:tp-basis).

Un modulo in genere non ha base, e il suo prodotto tensoriale può essere molto più piccolo. Per un caso su $\mathbb{Z}$, sia $\beta : \mathbb{Z}/4 \times \mathbb{Z}/6 \to A$ un'applicazione in un gruppo abeliano $A$ additiva in ciascuna variabile, e poniamo $g = \beta(1, 1)$. L'additività dà $\beta(a, b) = ab\, g$. Inoltre $4g = \beta(4, 1) = \beta(0, 1) = 0$ e $6g = \beta(1, 6) = \beta(1, 0) = 0$, quindi $2g = 6g - 4g = 0$. Così $\beta(a, b)$ dipende solo da $ab \bmod 2$.

L'applicazione $\mu(a, b) = ab \bmod 2$ da $\mathbb{Z}/4 \times \mathbb{Z}/6$ a $\mathbb{Z}/2$ è ben definita. Una variazione di $a$ di un multiplo di $4$, o di $b$ di un multiplo di $6$, cambia $ab$ di un numero pari. È additiva in ciascuna variabile. Ogni $\beta$ è $h \circ \mu$, dove $h : \mathbb{Z}/2 \to A$ è l'omomorfismo con $h(1) = g$, che esiste poiché $2g = 0$. Quindi $\mu$ è l'applicazione più generale di questo tipo, e il prodotto tensoriale di $\mathbb{Z}/4$ e $\mathbb{Z}/6$ sarà $\mathbb{Z}/2$, benché $4 \cdot 6 = 24$ (per la @prop:tnsm-cyclic-groups nella @sec:tnsm-over-z).

Su un anello $R$, cambiano due cose. Le applicazioni su $M \times N$ prendono valori in un gruppo abeliano. Quando $R$ non è commutativo, $R$ deve agire su $M$ a destra e su $N$ a sinistra. La @fig:tnsm-opening mostra la proprietà universale che la @sec:tnsm-construction dimostra.


## Applicazioni bilanciate

Un $R$-modulo destro $M$, scritto $M_R$, ha un'azione $M \times R \to M$ con $m(rs) = (mr)s$ (per la @def:lmod-right-module).

::: definition def:tnsm-balanced-map (Applicazione bilanciata)
Siano $R$ un anello, $M$ un $R$-modulo destro, $N$ un $R$-modulo sinistro e $A$ un gruppo abeliano. Un'applicazione $\beta : M \times N \to A$ è un'**applicazione bilanciata**, o un'applicazione $R$-bilanciata, quando per ogni $m, m' \in M$, $n, n' \in N$ e $r \in R$:

1. $\beta(m + m', n) = \beta(m, n) + \beta(m', n)$;
2. $\beta(m, n + n') = \beta(m, n) + \beta(m, n')$;
3. $\beta(mr, n) = \beta(m, rn)$.
:::

::: lean def:tnsm-balanced-map
:::

Le regole 1 e 2 dicono che $\beta$ è additiva in ciascuna variabile. Danno $\beta(0, n) = \beta(m, 0) = 0$ e $\beta(km, n) = k\, \beta(m, n) = \beta(m, kn)$ per ogni intero $k$. La regola 3 sposta uno scalare attraverso la virgola.

::: example ex:tnsm-balanced (Quattro applicazioni bilanciate)
1. L'azione. Facciamo agire $R$ su se stesso a destra, e sia $N$ un $R$-modulo sinistro. L'applicazione $R \times N \to N$, $(r, n) \mapsto rn$, è bilanciata: le regole 1 e 2 sono le leggi distributive di $N$, e la regola 3 è $(rs)n = r(sn)$.
2. Righe e colonne. Sia $M = R^{1 \times d}$ il modulo delle righe su $R$, un modulo destro tramite $(x_1, \dots, x_d)r = (x_1 r, \dots, x_d r)$, e sia $N = R^{d \times 1}$ il modulo delle colonne, un modulo sinistro. Il prodotto $\beta(x, y) = \sum_i x_i y_i$ è bilanciato, poiché $\sum_i (x_i r) y_i = \sum_i x_i (r y_i)$. Ciò vale su qualsiasi anello, come i quaternioni $\mathbb{H}$.
3. Su $\mathbb{Z}$. La regola 3 per $r = k$ segue dalle regole 1 e 2. Quindi un'applicazione $\mathbb{Z}$-bilanciata è un'applicazione additiva in ciascuna variabile, come $\mu$ sopra.
4. Un codominio senza azione. L'applicazione $\beta : \mathbb{C} \times \mathbb{C} \to \mathbb{R}$, $\beta(z, w) = \operatorname{Re}(zw)$, è $\mathbb{C}$-bilanciata, poiché $\operatorname{Re}((zr)w) = \operatorname{Re}(z(rw))$. Ma un fattore $i$ non si può portare fuori: $\beta(i, 1) = 0$, mentre $i\,\beta(1, 1) = i$.
:::

Quando $R$ è commutativo, un'applicazione [[bilinear-map|bilineare]] $\beta : M \times N \to P$ in un $R$-modulo $P$ è bilanciata, perché $\beta(mr, n) = r\beta(m, n) = \beta(m, rn)$. Il caso 4 mostra che il viceversa non vale.

## Perché il lato conta

Su un anello commutativo un modulo sinistro è anche un modulo destro, con $mr = rm$. Altrimenti questa regola non funziona: $m(rs) = (rs)m$ e $(mr)s = s(rm) = (sr)m$ differiscono quando $rs \neq sr$. Un $R$-modulo destro è un modulo sinistro sull'anello opposto $R^{\mathrm{op}}$ (@def:lmod-opposite-ring, @prop:lmod-right-is-left).

Perché non prendere due moduli sinistri e chiedere $\beta(rm, n) = \beta(m, rn)$? Sia $\beta$ additiva in ciascuna variabile con questa regola, e spostiamo $r$ e poi $s$ attraverso la virgola:
$$ \beta((rs)m, n) = \beta(r(sm), n) = \beta(sm, rn) = \beta(m, s(rn)) = \beta(m, (sr)n). $$
La regola applicata una volta a $rs$ dà $\beta((rs)m, n) = \beta(m, (rs)n)$. Sottraendo, $\beta(m, (rs - sr)n) = 0$ per ogni $m$, $n$, $r$ e $s$. Nei quaternioni, $ij - ji = 2k$ è invertibile, quindi ogni $n$ è della forma $(ij - ji)n'$ con $n' = (2k)^{-1} n$, e $\beta(m, n) = 0$. Quindi su $\mathbb{H}$, con entrambi i moduli sinistri, l'unica applicazione di questo tipo è $0$.

Con $M$ a destra, lo stesso calcolo non produce alcuna condizione:
$$ \beta(m(rs), n) = \beta((mr)s, n) = \beta(mr, sn) = \beta(m, r(sn)) = \beta(m, (rs)n), $$
che è la regola 3 per lo scalare $rs$. Scriviamo $\beta(m, n)$ come prodotto $m \cdot n$. Allora la regola 3 è la legge associativa $(m r) n = m (r n)$, come per il prodotto riga per colonna nel caso 2. Il prodotto tensoriale $M \otimes_R N$ è il luogo dove vivono questi prodotti.

In generale $m \cdot n$ non si può moltiplicare dall'esterno per uno scalare, a meno che $M$ non sia un bimodulo (per la @def:lmod-bimodule).

::: check chk:tnsm-balanced
1. L'applicazione $\mathbb{Z}/4 \times \mathbb{Z}/6 \to \mathbb{Z}/3$, $(a, b) \mapsto ab \bmod 3$, è ben definita?
2. Dimostra che $\beta(m, n) = m + n$ su $\mathbb{Z} \times \mathbb{Z}$ non è bilanciata, e che $\beta(m, n) = 5mn$ lo è.
3. Sia $R = M_2(\mathbb{R})$, sia $M = \mathbb{R}^{1 \times 2}$ con l'azione $x \mapsto xB$ per $B \in R$, e sia $N = \mathbb{R}^{2 \times 1}$ con $y \mapsto By$. Dimostra che $(x, y) \mapsto xy$ è $R$-bilanciata.
4. Dimostra che ogni applicazione $\mathbb{Z}/2 \times \mathbb{Z}/3 \to A$ additiva in ciascuna variabile è $0$.
:::
