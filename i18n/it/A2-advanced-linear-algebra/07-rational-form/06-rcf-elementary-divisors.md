---
title: Divisori elementari e forma di Jordan, ancora
source: content/A2-advanced-linear-algebra/07-rational-form/06-rcf-elementary-divisors.md
source_hash: "6cdcc347"
translator: agent
reviewed_by: ""
---

Un blocco compagno $C(d)$ si può scomporre ulteriormente quando $d$ ha fattori coprimi. Per farlo si usa la fattorizzazione di $d$ in polinomi irriducibili (@prop:minp-unique-factorization). Fornisce una seconda forma canonica e, quando $\chi_A$ si spezza, fornisce la forma di Jordan.

::: proposition prop:rcf-companion-split (Una matrice compagna si spezza secondo i fattori coprimi) {lean="none: Mathlib has no companion matrix of a polynomial"}
Sia $p = q_1^{e_1} \cdots q_r^{e_r}$, con $q_1, \dots, q_r$ polinomi irriducibili monici distinti. Allora
$$ C(p) \sim C(q_1^{e_1}) \oplus \dots \oplus C(q_r^{e_r}). $$
:::

::: proof
Sia $R$ il membro di destra. Per il @lem:rcf-companion-smith, $xI - R$ è equivalente a una matrice diagonale con elementi $q_1^{e_1}, \dots, q_r^{e_r}$ e uni. Un minore non nullo di ordine $n - 1$ di una matrice diagonale è il prodotto di tutti gli elementi diagonali tranne uno. Omettendo $q_j^{e_j}$ si ottiene un prodotto che $q_j$ non divide. Quindi nessun polinomio irriducibile divide tutti questi minori, e $D_{n-1} = 1$. Allora $D_j = 1$ per $j < n$, e $D_n = p$. Quindi $R$ ha l'unico fattore invariante $p$, come $C(p)$, e per il @thm:rcf-similarity si ha $C(p) \sim R$.
:::

Applichiamo ora questo risultato a ogni blocco della forma canonica razionale.

::: definition def:rcf-elementary-divisors (Divisori elementari)
Sia $A$ con fattori invarianti $d_1, \dots, d_s$. Scriviamo ogni $d_i$ come prodotto di potenze $q^e$ di polinomi irriducibili monici distinti $q$, con $e \geq 1$. L'elenco di tutte queste potenze, un elemento per ogni coppia $(i, q)$, è l'elenco dei **divisori elementari** di $A$.
:::

::: lean def:rcf-elementary-divisors
:::

::: theorem thm:rcf-elementary-form (La forma dei divisori elementari) {lean="none: Mathlib has no companion matrix of a polynomial and no elementary divisors of a matrix"}
Ogni $A$ è simile alla somma diretta delle matrici compagne $C(q^e)$ dei suoi divisori elementari. Due matrici sono simili esattamente quando hanno lo stesso elenco di divisori elementari.
:::

::: proof
La prima affermazione è il @thm:rcf-rational-form con la @prop:rcf-companion-split su ogni blocco. Per la seconda, i fattori invarianti danno i divisori elementari per definizione. Viceversa, la lista dei divisori elementari dà i fattori invarianti. Per ogni $q$ disponiamo le sue potenze in ordine, $e_1 \geq e_2 \geq \dots$. Allora $d_s$ è il prodotto dei $q^{e_1}$, $d_{s-1}$ è il prodotto dei $q^{e_2}$, e così via, con $q^0 = 1$ dove la lista relativa a $q$ termina. Questo vale perché $d_{s-1} \mid d_s$ impone che ogni esponente in $d_{s-1}$ sia al massimo quello in $d_s$. Quindi due matrici con gli stessi divisori elementari hanno gli stessi fattori invarianti, e il @thm:rcf-similarity si applica.
:::

La @fig:rcf-elementary-grid mostra il passo in entrambe le direzioni per la scala della @fig:rcf-divisibility-ladder. Le righe sono i fattori invarianti, le colonne sono i polinomi irriducibili, e ogni cella contiene un esponente.

::: figure fig:rcf-elementary-grid {fig=a2-rcf-elementary-grid width=0.8}
Gli esponenti di $x - 1$ e $x^2 + 1$ nei fattori invarianti $d_1, d_2, d_3$ della @fig:rcf-divisibility-ladder. Ogni cella non nulla è un divisore elementare: $x - 1$, $x - 1$, $(x - 1)^2$, $x^2 + 1$ e $x^2 + 1$. Ogni colonna cresce dall'alto in basso. Leggendo le righe si ricostruiscono i $d_i$.
:::

## La forma di Jordan, ancora

Quando $q = x - \lambda$, il blocco $C((x - \lambda)^k)$ è simile al blocco di Jordan del Capitolo 6.

::: lemma lem:rcf-jordan-block (Un blocco di Jordan è una matrice compagna) {lean="none: Mathlib has no companion matrix of a polynomial"}
$J_k(\lambda) \sim C\big((x - \lambda)^k\big)$.
:::

::: proof
In $xI - J_k(\lambda)$, eliminiamo la prima colonna e l'ultima riga. Ciò che resta ha $-1$ sulla diagonale e zeri sopra di essa, quindi questo minore è $(-1)^{k-1}$, e $D_{k-1} = 1$. Il determinante è $(x - \lambda)^k$. Quindi $J_k(\lambda)$ ha l'unico fattore invariante $(x - \lambda)^k$, come la matrice compagna (@lem:rcf-companion-smith), e si applica il @thm:rcf-similarity.
:::

::: corollary cor:rcf-jordan-again (La forma di Jordan dai divisori elementari) {lean="none: the proof needs the elementary divisor form, which Mathlib does not have"}
Se $\chi_A$ si spezza su $F$, allora ogni divisore elementare di $A$ è $(x - \lambda)^k$ per un autovalore $\lambda$, e
$$ A \sim \bigoplus J_k(\lambda), $$
con un blocco per ogni divisore elementare $(x - \lambda)^k$. La forma di Jordan è unica a meno dell'ordine dei blocchi.
:::

::: proof
Se $\chi_A$ si spezza, gli unici fattori irriducibili monici di $\chi_A = d_1 \cdots d_s$ sono gli $x - \lambda$. Sostituiamo ogni blocco $C((x - \lambda)^k)$ del @thm:rcf-elementary-form con $J_k(\lambda)$, per il @lem:rcf-jordan-block. I blocchi restituiscono i divisori elementari, e questi sono invarianti per similitudine, quindi la forma è unica.
:::

Questo è il teorema del Capitolo 6, con una nuova dimostrazione. Il Capitolo 6 costruiva catene di vettori all'interno di ogni autospazio generalizzato. Questo capitolo ha calcolato la forma di Smith su $F[x]$ e poi l'ha spezzata. La @fig:rcf-two-paths disegna i due percorsi. Il secondo fornisce anche il dizionario tra i due insiemi di invarianti. Il numero di blocchi $J_\cdot(\lambda)$ è il numero di fattori invarianti che $x - \lambda$ divide. Il blocco più grande per $\lambda$ ha dimensione pari all'esponente di $x - \lambda$ in $d_s = m_A$.

::: figure fig:rcf-two-paths {fig=a2-rcf-two-paths width=0.9}
Due percorsi da una matrice $A$ il cui $\chi_A$ si spezza alla sua forma di Jordan. Il percorso del Capitolo 6 (a sinistra) passa per gli autospazi generalizzati e i ranghi di $(A - \lambda I)^k$. Il percorso di questo capitolo (a destra) passa per la forma di Smith di $xI - A$, i fattori invarianti e i divisori elementari.
:::

::: example ex:rcf-elementary-jordan (Dai fattori invarianti alla forma di Jordan)
Sia $A$ con fattori invarianti $x - 1$, $(x - 1)(x + 2)$ e $(x - 1)^2 (x + 2)^2$. I suoi divisori elementari sono $x - 1$, $x - 1$, $(x - 1)^2$, $x + 2$ e $(x + 2)^2$. Quindi
$$ A \sim J_1(1) \oplus J_1(1) \oplus J_2(1) \oplus J_1(-2) \oplus J_2(-2). $$
Su $\mathbb{Q}$, la forma canonica razionale ha i tre blocchi $C(x - 1)$, $C(x^2 + x - 2)$ e $C\big((x - 1)^2 (x + 2)^2\big)$, di dimensioni $1$, $2$ e $4$.
:::

::: pitfall pit:rcf-elementary-field (I divisori elementari dipendono dal campo)
I fattori invarianti non dipendono dal campo (Sezione 7.7), ma i divisori elementari sì. La rotazione $C(x^2 + 1)$ ha il divisore elementare $x^2 + 1$ su $\mathbb{R}$, e i due divisori elementari $x - i$ e $x + i$ su $\mathbb{C}$.
:::

::: check chk:rcf-elementary-divisors
Una matrice su $\mathbb{Q}$ ha i divisori elementari $x$, $x^2$, $x^2$, $x - 1$ e $x^2 - 2$. Trova i suoi fattori invarianti e la sua dimensione. Qual è la sua forma di Jordan su $\mathbb{R}$?
:::
