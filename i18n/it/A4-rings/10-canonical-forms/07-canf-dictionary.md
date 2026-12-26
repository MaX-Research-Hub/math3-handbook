---
title: Due teoremi, una dimostrazione
source: content/A4-rings/10-canonical-forms/07-canf-dictionary.md
source_hash: "bbf7a3de"
translator: agent
reviewed_by: ""
---

A3 ha dimostrato il teorema di struttura per i gruppi abeliani finitamente generati (@thm:fab-structure), e A2 ha dimostrato le forme razionale e di Jordan. Il Capitolo 9 ha dimostrato un teorema valido su ogni dominio a ideali principali. Su $\mathbb{Z}$ è il teorema di A3, e su $F[x]$, applicato a $V_T$, è il teorema di A2. Quindi ogni nozione da un lato ha una controparte dall'altro.

| Gruppi abeliani, su $\mathbb{Z}$ | Operatori, su $F[x]$ |
| --- | --- |
| un intero $n > 0$ | un polinomio monico $f$ |
| un primo $p$ | un polinomio monico irriducibile $q$ |
| un gruppo abeliano finito $G$ | il modulo $V_T$ di un operatore |
| il gruppo ciclico $\mathbb{Z}/n$ | $F[x]/(f)$, con $x$ che agisce tramite la matrice compagna $C(f)$ |
| l'ordine $\lvert G \rvert$ | il polinomio caratteristico $\chi_T$ |
| l'esponente di $G$ | il polinomio minimo $m_T$ |
| l'ordine di un elemento | il polinomio minimo $m_{T,v}$ di un vettore |
| $G$ è ciclico: l'esponente è l'ordine | $T$ è ciclico: $m_T = \chi_T$ |
| la $p$-parte di $G$ | la componente primaria $\ker q(T)^k$ per $k$ abbastanza grande |
| $\mathbb{Z}/p^k$ | $C(q^k)$, oppure $J_k(\lambda)$ quando $q = x - \lambda$ |
| i fattori invarianti di $G$ | gli invarianti di similitudine di $T$ |
| i divisori elementari di $G$ | i divisori elementari di $T$ |
| gruppi di ordine $p^n$ | matrici nilpotenti $n \times n$, con $q = x$ |

Ogni riga deriva da un'unica dimostrazione. L'ordine di $G = \bigoplus \mathbb{Z}/(d_i)$ è $d_1 \cdots d_t$, e $\chi_T = d_1 \cdots d_s$ per il @thm:canf-cayley-hamilton. L'esponente di $G$ è $d_t$ (@prop:fab-exponent-element), e $m_T = d_s$. Entrambi gli enunciati sono la @prop:snf-annihilator. Le componenti primarie di A2 (@thm:minp-primary-decomposition) sono le $p$-parti, poiché entrambi sono gli addendi relativi a un elemento irriducibile nella @prop:snf-crt-split. La @fig:canf-dictionary mette le due colonne una accanto all'altra.

::: figure fig:canf-dictionary {fig=a4-canf-dictionary width=0.95}
Il dizionario tra gruppi abeliani finiti e operatori. A sinistra: le nozioni per $\mathbb{Z}$. A destra: le loro controparti per $F[x]$. La colonna centrale indica il risultato del Capitolo 9 che dimostra le due parti della riga.
:::

L'ultima riga fornisce un conteggio. Un gruppo abeliano di ordine $p^n$ è una somma diretta di gruppi $\mathbb{Z}/p^{e_i}$ con $e_1 \geq e_2 \geq \dots$ e $\sum e_i = n$. Una matrice nilpotente $n \times n$ ha $\chi = x^n$, e i suoi divisori elementari sono le potenze $x^{e_i}$ con $\sum e_i = n$. Su entrambi i lati le classi corrispondono alle partizioni di $n$.

::: example ex:canf-dictionary (Ordine $p$ alla quarta, dimensione quattro)
Le partizioni di $4$ sono $4$, $3 + 1$, $2 + 2$, $2 + 1 + 1$ e $1 + 1 + 1 + 1$. Esistono quindi $5$ gruppi abeliani di ordine $p^4$ a meno di isomorfismo (@prop:fab-count-p-power):
$$ \mathbb{Z}/p^4, \quad \mathbb{Z}/p^3 \oplus \mathbb{Z}/p, \quad \mathbb{Z}/p^2 \oplus \mathbb{Z}/p^2, \quad \mathbb{Z}/p^2 \oplus (\mathbb{Z}/p)^2, \quad (\mathbb{Z}/p)^4 . $$
Esistono $5$ matrici nilpotenti $4 \times 4$ a meno di similitudine, su ogni campo:
$$ J_4(0), \quad J_3(0) \oplus J_1(0), \quad J_2(0) \oplus J_2(0), \quad J_2(0) \oplus J_1(0)^{\oplus 2}, \quad 0 . $$
La partizione $2 + 2$ dà $\mathbb{Z}/p^2 \oplus \mathbb{Z}/p^2$ e la matrice $N_1$ dell'@ex:canf-similar-pair. La partizione $2 + 1 + 1$ dà $N_2$. Il numero di elementi annullati da $p$ nel gruppo, $p^{\,\text{numero di parti}}$, coincide con la dimensione del nucleo della matrice, il numero di parti.
:::

Il dizionario ha dei limiti. L'anello $\mathbb{Z}/p$ è un campo con $p$ elementi, ma $F[x]/(q)$ è un campo di dimensione $\deg q$ su $F$, ed è infinito quando $F$ lo è. Quindi l'ordine di un gruppo è un numero, mentre la sua controparte è un polinomio il cui grado è una dimensione. Gli elementi invertibili di $\mathbb{Z}$ sono $\pm 1$, mentre gli elementi invertibili di $F[x]$ sono tutte le costanti non nulle. Da qui viene una scelta diversa: generatori positivi da un lato, monici dall'altro.

::: pitfall
La corrispondenza riguarda i moduli, non i loro elementi uno per uno. Il gruppo $\mathbb{Z}/4$ ha $4$ elementi, mentre il suo corrispondente $F[x]/(x^2)$ per $F = \mathbb{Q}$ ne ha infiniti. Ciò che corrisponde è lo schema dei sottomoduli e gli invarianti del teorema di struttura.
:::

::: check chk:canf-dictionary
1. Quale operatore corrisponde al gruppo $\mathbb{Z}/2 \oplus \mathbb{Z}/4$, con $p = 2$ e $q = x$?
2. Traduci il fatto «un gruppo abeliano finito con un elemento il cui ordine è uguale all'esponente» nel linguaggio degli operatori.
3. Quanti gruppi abeliani di ordine $p^3$ esistono, e quante matrici nilpotenti $3 \times 3$ esistono a meno di similitudine?
:::
