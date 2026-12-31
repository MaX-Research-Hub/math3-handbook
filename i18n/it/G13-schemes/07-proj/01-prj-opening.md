---
title: Eliminazione dei denominatori
source: content/G13-schemes/07-proj/01-prj-opening.md
source_hash: "0bc7a452"
translator: agent
reviewed_by: ""
---

## Un vettore per tutti i primi

Sia $P = (2/3 : 5/7)$ in $\mathbb{P}^1(\mathbb{Q})$. Moltiplica per $21$ e otteniamo $P = (14 : 15)$. Gli interi $14$ e $15$ non hanno fattore comune. Quindi per ogni primo $p$ il vettore $(14, 15)$ è non nullo modulo $p$ e determina un punto della retta proiettiva su $\mathbb{F}_p$:

| $p$ | $2$ | $3$ | $5$ | $7$ | $11$ |
|---|---|---|---|---|---|
| $(14 : 15)$ | $(0 : 1)$ | $(1 : 0)$ | $(1 : 0)$ | $(0 : 1)$ | $(3 : 4)$ |

Il numero $15/14$ non ha valore modulo $2$ e modulo $7$. Il punto $P$ ne ha uno, precisamente il punto $(0 : 1)$ all'infinito. Ogni vettore non nullo di $\mathbb{Q}^{n + 1}$ è multiplo di un vettore intero con massimo comun divisore $1$, e tale vettore è unico a meno di segno. Lo chiamiamo il *vettore intero primitivo* del punto. Nell'@ex:schm-integer-points abbiamo visto cosa questo significa per gli schemi:
$$ \mathbb{P}^n_{\mathbb{Z}}(\mathbb{Z}) = \mathbb{P}^n_{\mathbb{Z}}(\mathbb{Q}) , \qquad \mathbb{A}^n_{\mathbb{Z}}(\mathbb{Z}) = \mathbb{Z}^n \ne \mathbb{Q}^n = \mathbb{A}^n_{\mathbb{Z}}(\mathbb{Q}) \quad (n \ge 1) . $$ {#eq:prj-integral-points}

Il numero $24$ di punti nella @fig:prj-opening è $4(\varphi(1) + \varphi(2) + \varphi(3) + \varphi(4))$, con la funzione di Eulero $\varphi$. Il motivo è che esistono $\varphi(b)$ vettori primitivi $(a, b)$ con $0 < a < b$ per $b \ge 2$, e le simmetrie del quadrato completano il conteggio.

## La regola per le frazioni

Considera un primo $p$ alla volta. Il vettore $(2/3, 5/7)$ ha valori $3$-adici $-1$ e $0$. Dividi per l'elemento di valore minimo e otteniamo $(1, 15/14)$, un vettore sull'anello locale $\mathbb{Z}_{(3)}$ con un elemento invertibile tra le sue componenti. Questo è il lift nel criterio valutativo per l'anello di valutazione $\mathbb{Z}_{(3)}$ (@ex:vlc-projective-space). In $2$ dividiamo invece per $5/7$. Eliminare i denominatori fa questo contemporaneamente per ogni primo. Funziona perché $\mathbb{Z}$ è un dominio a ideali principali. Su un dominio di Dedekind i punti sull'anello e sul suo campo delle frazioni sono ancora gli stessi (@prop:vlc-dedekind), ma potrebbe non esistere un vettore comune.

Un'equazione omogenea ha le stesse soluzioni dopo aver moltiplicato un vettore per un numero. Quindi il ragionamento vale per ogni sottoinsieme di $\mathbb{P}^n$ definito da equazioni omogenee a coefficienti in $\mathbb{Z}$. La circonferenza $u^2 + v^2 = 1$ ha il punto razionale $(3/5, 4/5)$, che non è intero. L'equazione omogenea $x^2 + y^2 = z^2$ lo trasforma nel punto intero $(3 : 4 : 5)$. Modulo $5$ questo punto è $(3 : 4 : 0)$ e giace all'infinito.

Quali sono le funzioni su uno schema di questo tipo? Sulla porzione $U_i$ di $\mathbb{P}^n_A$ sono i polinomi nei quozienti $x_j/x_i$ (@eq:schm-pieces). Ciascuna è una frazione $F/x_i^m$, dove $F$ è una forma di grado $m$. Il valore di una tale frazione non cambia quando si moltiplica il vettore per un'unità. Questa è la regola dell'intero capitolo: *una funzione è localmente una frazione di due elementi omogenei dello stesso grado.* La regola usa solo il grado. Ha un significato per ogni anello graduato, per i quozienti di $A[x_0, \dots, x_n]$, per variabili di gradi diversi e per anelli non generati da un numero finito di elementi.

::: check chk:prj-opening
1. Trova i vettori interi primitivi di $(1/2 : 1/3 : 1/4)$ e di $(-3/5 : 9/10)$.
2. Per quali primi $(14 : 15)$ e $(1 : 0)$ hanno la stessa riduzione?
3. Quali tra $x_0^2/x_1^2$, $x_0^2/x_1$ e $(x_0^2 + x_1^2)/(x_0x_1)$ sono funzioni su un aperto di $\mathbb{P}^1$, e su quale?
4. Quanti punti di $\mathbb{P}^1(\mathbb{Q})$ hanno un vettore intero primitivo con ingressi di valore assoluto al più $5$?
:::
