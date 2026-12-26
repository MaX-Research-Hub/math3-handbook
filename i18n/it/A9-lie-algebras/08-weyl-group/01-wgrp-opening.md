---
title: Le simmetrie dell'esagono
source: content/A9-lie-algebras/08-weyl-group/01-wgrp-opening.md
source_hash: "3c66f209"
translator: agent
reviewed_by: ""
---

Cominciamo con i tre sistemi di radici del piano le cui radici semplici non sono ortogonali, e moltiplichiamo le loro riflessioni.

## Tre specchi

Sia $A_2$ l'insieme dei vettori $\varepsilon_i - \varepsilon_j$ nel piano $v_1 + v_2 + v_3 = 0$. La base è $\alpha_1 = \varepsilon_1 - \varepsilon_2$ e $\alpha_2 = \varepsilon_2 - \varepsilon_3$. Per $\alpha = \varepsilon_i - \varepsilon_j$ si ha $(\alpha, \alpha) = 2$, quindi
$$ s_\alpha(v) = v - (v_i - v_j)(\varepsilon_i - \varepsilon_j) . $$ {#eq:wgrp-swap}
Questa riflessione scambia le coordinate $v_i$ e $v_j$. Dunque le tre riflessioni sono le tre trasposizioni delle coordinate, e i loro prodotti sono permutazioni delle coordinate. Ognuna delle $3! = 6$ permutazioni è un prodotto di trasposizioni. Le riflessioni di $A_2$ generano quindi un gruppo di ordine $6$, che è il gruppo simmetrico $S_3$.

Una permutazione $w$ agisce con $w\varepsilon_i = \varepsilon_{w(i)}$. La tabella elenca le sei applicazioni con $s_1 = s_{\alpha_1}$ e $s_2 = s_{\alpha_2}$.

| Prodotto | Permutazione | Applicazione del piano |
| --- | --- | --- |
| $e$ | $e$ | identità |
| $s_1$ | $(1\ 2)$ | riflessione |
| $s_2$ | $(2\ 3)$ | riflessione |
| $s_1s_2$ | $(1\ 2\ 3)$ | rotazione di $120^\circ$ |
| $s_2s_1$ | $(1\ 3\ 2)$ | rotazione di $240^\circ$ |
| $s_1s_2s_1 = s_2s_1s_2$ | $(1\ 3)$ | riflessione |

Due riflessioni bastano: la terza è $s_1s_2s_1$. Le sei applicazioni permutano i vertici dell'esagono nella @fig:wgrp-opening. Ma non sono tutte le simmetrie dell'esagono, che sono $12$. La rotazione di $60^\circ$ non appartiene al gruppo, e nemmeno $-1$.

## Il quadrato e $G_2$

Le riflessioni di $B_2$ mandano il quadrato con vertici $\pm\varepsilon_1 \pm \varepsilon_2$ in sé stesso. Il gruppo di simmetria di un quadrato è il gruppo diedrale della @def:grp-dihedral con $8$ elementi, quattro rotazioni e quattro riflessioni (@thm:grp-dihedral-elements). Gli specchi di $B_2$ sono le quattro rette per $0$ con direzioni $0^\circ$, $45^\circ$, $90^\circ$ e $135^\circ$, quindi tutte e quattro le riflessioni del quadrato appartengono alle radici. Il prodotto di due riflessioni rispetto a rette con angolo $45^\circ$ è una rotazione di $90^\circ$. Così le riflessioni di $B_2$ generano l'intero gruppo di ordine $8$.

In $G_2$ gli specchi sono sei rette a multipli di $30^\circ$. Le sei radici corte sono i vertici di un esagono regolare, e tutte e sei le riflessioni di questo esagono appartengono a radici. Il prodotto di due riflessioni vicine è una rotazione di $60^\circ$. Otteniamo così il gruppo diedrale di ordine $12$, il gruppo completo di simmetrie dell'esagono.

Per $A_2$ il gruppo è il gruppo di simmetrie di un triangolo equilatero, con i suoi vertici sugli specchi. La tabella seguente confronta i tre casi.

| Sistema di radici | Specchi | Angolo tra specchi vicini | Ordine del gruppo | Camere |
| --- | --- | --- | --- | --- |
| $A_2$ | $3$ | $60^\circ$ | $6$ | $6$ |
| $B_2$ | $4$ | $45^\circ$ | $8$ | $8$ |
| $G_2$ | $6$ | $30^\circ$ | $12$ | $12$ |

Le ultime due colonne coincidono. Seguono tre domande.

- Qual è il gruppo delle riflessioni in un sistema di radici di rango qualsiasi, e quanto è grande?
- Perché ha tanti elementi quante sono le camere?
- In ogni figura due riflessioni generano il gruppo. Quante ne servono in generale, e quali relazioni valgono tra loro?

::: check chk:wgrp-opening
1. Calcola $s_1s_2$ e $s_2s_1$ come permutazioni con la regola che il fattore di destra agisce per primo. Confronta con la tabella.
2. Quale dei tre gruppi contiene $-1$?
3. Indica le sei simmetrie dell'esagono che non appartengono al gruppo di $A_2$.
:::
