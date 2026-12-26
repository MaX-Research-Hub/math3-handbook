---
title: Blocchi
source: content/A8-representations-of-finite-groups/11-modular-representations/07-modr-blocks.md
source_hash: "22444d16"
translator: agent
reviewed_by: ""
---

La matrice $C_{S_3, 2} = \operatorname{diag}(2, 1)$ si spezza in due blocchi, mentre $C_{S_4, 2}$ no. Questa scomposizione deriva dal centro di $k[G]$.

## Blocchi di $k[G]$

Un idempotente centrale $f \ne 0$ è **primitivo** se non è la somma di due idempotenti centrali non nulli ortogonali. Poiché $Z(k[G])$ ha dimensione finita, $1 = f_1 + \dots + f_s$ con idempotenti centrali primitivi ortogonali $f_i$. Sono unici: per un idempotente centrale primitivo $f$, ogni $ff_i$ è $0$ oppure $f$ e anche $0$ oppure $f_i$, quindi $f$ è uno degli $f_i$.

::: definition def:modr-block (Blocco)
Il **blocco dell'algebra di gruppo** $k[G]$ associato a $f_i$ è l'ideale bilatero $B_i = k[G]f_i$. Allora $k[G] = B_1 \times \dots \times B_s$ come anelli.
:::

::: lean def:modr-block
:::

Un modulo $M$ è $f_1M \oplus \dots \oplus f_sM$, quindi un modulo indecomponibile appartiene a un solo blocco: un $f_i$ vi agisce come $1$ e gli altri come $0$. Allora $f_i$ agisce come $1$ su tutti i suoi fattori di composizione. Quindi ogni $P_j$ e i suoi fattori appartengono a un solo blocco, e $C$ è diagonale a blocchi.

I blocchi suddividono anche $\operatorname{Irr}(G)$. Sia $\rho$ con le sue matrici in $\mathrm{GL}_d(R)$. Una somma di classe $z_K$ agisce come lo scalare $\omega_\chi(z_K)$ (@def:chor-central-character), e $\rho(z_K)$ ha elementi in $R$, quindi $\omega_\chi(z_K) \in R$. La riduzione di $z_K$ è la somma di classe in $k[G]$, che agisce su $k^d$ come $\theta(\omega_\chi(z_K))$. Le somme di classe generano $Z(k[G])$, per la dimostrazione della @prop:chor-class-sums. Quindi il centro agisce su $k^d$ con scalari, ed esattamente un $f_i$ agisce come $1$. Quindi tutti i fattori di composizione di $\bar\chi$ appartengono a un solo blocco, che è il blocco di $\chi$.

Per $S_3$ con $p = 2$ ci sono due blocchi, $\{1, \operatorname{sgn}\}$ e $\{\chi_2\}$. Per $S_3$ con $p = 3$ e $S_4$ con $p = 2$ ce n'è uno, poiché $C$ non è diagonale a blocchi. Per $S_4$ con $p = 3$, la @fig:modr-blocks ne mostra tre: $\{1, \operatorname{sgn}, \chi_2\}$, $\{\chi_3\}$ e $\{\chi_3'\}$.

::: figure fig:modr-blocks {fig=a8-modr-blocks width=0.9}
I caratteri irriducibili di $S_4$, raggruppati in blocchi per $p = 2$ e per $p = 3$, con i moduli semplici di ogni blocco sotto di essi.
:::

## Difetto zero

::: theorem thm:modr-defect-zero (Blocchi di difetto zero) {lean="none: Mathlib has no theory of Brauer characters and modular representations of finite groups, and the proof is left to a later pass"}
Sia $|G| = p^am$ con $p \nmid m$, e sia $\chi \in \operatorname{Irr}(G)$ con $p^a \mid \chi(1)$. Allora $\chi$ è l'unico carattere irriducibile nel suo blocco. La sua riduzione $\bar\chi$ è un modulo semplice e proiettivo, ed è l'unico modulo semplice del blocco.
:::

::: proof
Sia $n = \chi(1)$ e $e = e_\chi$ del @thm:chor-central-idempotents. Per il @thm:bpq-degree-divides, $n/|G| = 1/b$ con $b \mid m$, quindi $p \nmid b$. I valori $\overline{\chi(g)} = \chi(g^{-1})$ stanno in $\mathbb{Z}[\zeta]$, quindi $e \in R[G]$. Sia $\rho$ con le sue matrici in $\mathrm{GL}_n(R)$. Per $X \in M_n(R)$ poniamo
$$ a_X = \frac{n}{|G|}\sum_{g \in G}\operatorname{tr}\bigl(\rho(g^{-1})X\bigr)\,g \in R[G] . $$
Per il @thm:chor-fourier-inversion, $\rho(a_X) = X$, e $a_X$ agisce come $0$ sulle altre rappresentazioni irriducibili, quindi $a_Xe = a_X$. Quindi $\rho$ manda $R[G]e$ su $M_n(R)$, ed è iniettiva poiché lo è su $\mathbb{C}[G]e$. Poiché $e$ è un idempotente centrale, $R[G] = R[G]e \times R[G](1 - e)$. Applichiamo $\theta$ ai coefficienti. Il suo nucleo su $R[G]e$ è $\mathfrak{p}R[G]e$, quindi $F[G]\bar e \cong M_n(F)$. Allora $k[G] = k[G]\bar e \times k[G](1 - \bar e)$, con $k[G]\bar e \cong M_n(k)$. Il suo centro è $k\bar e$, quindi $\bar e$ è primitivo. Quindi $k[G]\bar e$ è un blocco con un solo modulo semplice, di dimensione $n$, e questo modulo è proiettivo poiché è un addendo diretto di $k[G]$. Su $\bar\chi$, $\bar e$ agisce come $\theta(\rho(e)) = I$, quindi $\bar\chi$ è questo modulo. Per $\psi \ne \chi$, $e$ agisce come $0$ su $\psi$, quindi $\bar e$ agisce come $0$ su $\bar\psi$.
:::

Diciamo che un blocco di questo tipo ha **difetto zero**. Esempi sono $\chi_2$ di $S_3$ con $p = 2$ e $\chi_3$, $\chi_3'$ di $S_4$ con $p = 3$. Per $S_5$, di ordine $2^3 \cdot 3 \cdot 5$, la @fig:modr-defect mostra i gradi: nessuno è divisibile per $8$, il grado $6$ è divisibile per $3$ e i due gradi $5$ sono divisibili per $5$.

::: figure fig:modr-defect {fig=a8-modr-defect width=0.9}
I sette gradi $1, 1, 4, 4, 5, 5, 6$ di $S_5$, con le potenze massime $8$, $3$ e $5$ dei primi. Un grado è contrassegnato per $p$ quando la potenza massima di $p$ lo divide.
:::

## Dove porta la teoria

Ogni blocco ha un **gruppo di difetto**, un $p$-sottogruppo che misura quanto si allontana dal difetto zero. La corrispondenza di Green mette in corrispondenza i moduli indecomponibili di $G$ con un vertice $Q$, un $p$-sottogruppo, con quelli di $N_G(Q)$. I teoremi principali di Brauer mettono in corrispondenza i blocchi di $G$ con un dato gruppo di difetto $Q$ con i blocchi di $N_G(Q)$ [@alperin1986]. Questi strumenti conducono ad A15 Teoria dei gruppi finiti (@fig:modr-map).

::: figure fig:modr-map {fig=a8-modr-map width=0.9}
Da questo capitolo alla corrispondenza di Green e ai teoremi principali di Brauer, e poi ad A15 Teoria dei gruppi finiti.
:::

::: check chk:modr-blocks
1. Quanti blocchi ha $k[C_p]$?
2. Quali caratteri di $A_4$ hanno difetto zero per $p = 3$?
3. Perché il carattere banale non può mai avere difetto zero quando $p$ divide $|G|$?
:::
