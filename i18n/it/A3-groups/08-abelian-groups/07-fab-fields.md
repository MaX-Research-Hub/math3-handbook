---
title: Su un campo e sugli interi
source: content/A3-groups/08-abelian-groups/07-fab-fields.md
source_hash: "55df11cc"
translator: agent
reviewed_by: ""
---

La forma di Smith di questo capitolo ha una gemella in A2, dove gli elementi sono polinomi al posto degli interi. Questa sezione confronta le due situazioni. Il resto del libro non dipende da essa.

## La forma di Smith su $F[x]$ {#sec:fab-fields-link link=A2}

A2, Capitolo 7 studia una matrice quadrata $M$ su un campo $F$ attraverso la matrice $xI - M$, i cui elementi sono polinomi in $F[x]$. L'anello $F[x]$ ammette una divisione con resto, in cui il grado svolge il ruolo del valore assoluto. Quindi l'algoritmo della @sec:fab-smith funziona su $F[x]$ senza modifiche: si sceglie un elemento di grado minimo, si divide, si ripete. Il risultato è la [[smith-form|forma di Smith]] su $F[x]$ della @def:rcf-smith-form, con polinomi monici $d_1 \mid d_2 \mid \dots$ sulla diagonale, e la sua unicità si dimostra con gli MCD dei minori, come nella @prop:fab-smith-minors.

I [[invariant-factors|fattori invarianti]] di $M$ sono gli elementi diagonali di questa forma di Smith, e danno la [[rational-canonical-form|forma canonica razionale]] di $M$ (@thm:rcf-rational-form). I [[elementary-divisors|divisori elementari]] di $M$ sono le potenze di polinomi irriducibili in cui si scompongono i fattori invarianti. Le due teorie corrispondono riga per riga.

| Su $\mathbb{Z}$, questo capitolo | Su $F[x]$, A2, Capitolo 7 |
| --- | --- |
| un gruppo abeliano finitamente generato $G$ | lo spazio $F^n$ con $x$ che agisce come $M$ |
| una matrice delle relazioni $A$ | la matrice $xI - M$ |
| $P$ e $Q$ unimodulari, $\det = \pm 1$ | $P$ e $Q$ invertibili con $\det$ costante non nullo |
| fattori invarianti $d_1 \mid \dots \mid d_t$ in $\mathbb{Z}$ | fattori invarianti $d_1 \mid \dots \mid d_s$ in $F[x]$ |
| $G \cong \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_t$ | $M$ è simile alla forma canonica razionale |
| divisori elementari $p^a$ | divisori elementari, potenze di polinomi irriducibili |
| $\lvert G \rvert = d_1 \cdots d_t$ | $\chi_M = d_1 \cdots d_s$ |
| l'esponente di $G$ è $d_t$ | il polinomio minimo di $M$ è $d_s$ |

L'ultima riga dice che l'esponente di un gruppo abeliano finito e il polinomio minimo di una matrice svolgono lo stesso ruolo: ciascuno è il più piccolo oggetto che annulla tutto. Il terreno comune delle due colonne è la teoria dei moduli su un dominio a ideali principali, un anello in cui ogni ideale è generato da un solo elemento, come $\mathbb{Z}$ e $F[x]$. A4, Capitolo 9 dimostra il teorema di struttura una volta sola per tutti gli anelli di questo tipo, ed entrambe le colonne della tabella ne sono casi particolari.
