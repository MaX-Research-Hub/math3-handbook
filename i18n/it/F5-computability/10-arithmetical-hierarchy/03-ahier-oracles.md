---
title: Macchine con oracolo
source: content/F5-computability/10-arithmetical-hierarchy/03-ahier-oracles.md
source_hash: "b4361b37"
translator: agent
reviewed_by: ""
---

Una riduzione molti-uno pone una sola domanda e restituisce la risposta. Turing permise a una macchina di porre molte domande [@turing1939].

::: definition def:ahier-oracle (Macchina con oracolo)
Una **macchina con oracolo** è una macchina a registri con le istruzioni della @def:rgm-program più un'altra, $\mathrm{ask}(r, k)$. I suoi programmi sono i programmi con oracolo. Un'esecuzione ha un oracolo, un insieme $A \subseteq \mathbb{N}$: $\mathrm{ask}(r, k)$ passa all'istruzione successiva se $R_r \in A$, e salta all'istruzione $k$ se $R_r \notin A$.
:::

::: lean def:ahier-oracle
:::

I programmi con oracolo sono numerati come nella @prop:rgm-numbering, con nuovi numeri per le istruzioni: $0$ per $\mathrm{halt}$, $3r + 1$ per $\mathrm{inc}(r)$, $3 \pi(r, k) + 2$ per $\mathrm{dec}(r, k)$ e $3 \pi(r, k) + 3$ per $\mathrm{ask}(r, k)$. Il programma con oracolo $e$, usato con l'oracolo $A$, calcola una funzione parziale $\varphi^A_e$, con dominio $W^A_e$. Un insieme è calcolabile in $A$ se la sua funzione indicatrice è qualche $\varphi^A_e$, ed è ricorsivamente enumerabile in $A$ se è qualche $W^A_e$.

::: definition def:ahier-turing-reducible (Turing-riducibilità)
Un insieme $B$ è **Turing-riducibile** ad $A$, e si scrive $B \le_T A$, se $B$ è calcolabile in $A$. Un programma con oracolo che calcola $\chi_B$ con oracolo $A$ è una **riduzione di Turing**. Scriviamo $A \equiv_T B$ se $A \le_T B$ e $B \le_T A$, e $A <_T B$ se $A \le_T B$ e non $B \le_T A$.
:::

::: lean def:ahier-turing-reducible
:::

Il programma `NextIn` è $\mathrm{ask}(1, 5), \mathrm{dec}(1, 7), \mathrm{inc}(0), \mathrm{dec}(2, 2), \mathrm{inc}(1), \mathrm{dec}(2, 1)$. Il registro $2$ resta $0$, quindi $\mathrm{dec}(2, k)$ è un salto a $k$. Le istruzioni $1$, $5$ e $6$ aumentano $x$ finché l'oracolo risponde sì, e le istruzioni da $2$ a $4$ spostano $R_1$ in $R_0$. Quindi `NextIn` restituisce il minimo $y \ge x$ nell'oracolo (@fig:ahier-oracle).

::: figure fig:ahier-oracle {fig=f5-ahier-oracle width=1.0}
Il programma `NextIn` sull'ingresso $8$, con i primi come oracolo; le celle in ombra sono i primi minori di $16$. Ottiene «no» a $8$, $9$ e $10$ e «sì» a $11$, e si ferma dopo $44$ passi con uscita $11$.
:::

::: algorithm alg:ahier-oracle (Esecuzione con oracolo)
Ingressi: un programma con oracolo $P$, una procedura per «$x \in A$?», un ingresso e un limite di passi.

1. Esegui $P$ come nel Capitolo 1.
2. In $\mathrm{ask}(r, k)$, chiedi se $x = R_r$ appartiene ad $A$, e registra $x$ e la risposta. Prosegui se sì, e salta a $k$ se no.
:::

```go file=examples/F5/hier/oracle.go region=ask
if ins := p[c.L-1]; ins.Op == Ask {
    x := c.Reg(ins.R)
    ans := in(x)
    qs = append(qs, Query{Step: t, X: x, In: ans})
    if ans {
        c.L++
    } else {
        c.L = ins.K
    }
    continue
}
p.Step(&c) // inc, dec and halt as in regm
```

Un'esecuzione che si ferma pone un numero finito di domande, e qualsiasi oracolo con le stesse risposte produce la stessa esecuzione. Questo è il **principio dell'uso**. Una stringa finita $\sigma = \sigma(0) \cdots \sigma(m - 1)$ di $0$ e $1$ è una parte di $A$, e si scrive $\sigma \subseteq A$, se $\sigma(i) = 1 \iff i \in A$ per ogni $i < m$.

::: proposition prop:ahier-use (Principio dell'uso) {lean="none: this library has oracle machines, but not the link between their runs and Mathlib's RecursiveIn"}
Se $\varphi^A_e(x) = y$, allora qualche $\sigma \subseteq A$ soddisfa: $\varphi^B_e(x) = y$ per ogni $B$ con $\sigma \subseteq B$. Inoltre, «l'esecuzione di $e$ su $x$ si ferma entro $t$ passi con uscita $y$, chiedendo solo di numeri minori della lunghezza di $\sigma$, con risposte date da $\sigma$» è decidibile in $e, x, y, t, \sigma$.
:::

::: proof
Sia $\sigma$ più lunga di ogni numero chiesto nell'esecuzione. Per la seconda parte, esegui $t$ passi e leggi le risposte da $\sigma$.
:::

::: proposition prop:ahier-preorder (La Turing-riducibilità è un preordine)
1. $A \le_T A$, e $A \le_T B$ e $B \le_T C$ implicano $A \le_T C$.
2. $A \le_m B$ implica $A \le_T B$. Ogni insieme decidibile è $\le_T$ di ogni insieme, e $A \equiv_T \overline{A}$.
3. Se $A$ è ricorsivamente enumerabile in $B$ e $B \le_T C$, allora $A$ è ricorsivamente enumerabile in $C$.
:::

::: proof
1. Il programma $\mathrm{ask}(1, 3)$, $\mathrm{inc}(0)$, $\mathrm{halt}$ calcola $\chi_A$ con oracolo $A$. Per la transitività, sia $P$ un programma che calcola $\chi_A$ con oracolo $B$, e sia $Q$ un programma che calcola $\chi_B$ con oracolo $C$. In $P$, sostituiamo ogni $\mathrm{ask}(r, k)$ con una chiamata di $Q$ su $R_r$: se l'uscita è $1$ prosegui, se è $0$ salta a $k$. Le macro (@prop:rgm-macro) si espandono come prima.
2. Calcola $f(x)$ e chiedi se appartiene a $B$; un insieme decidibile non richiede domande; per $\overline{A}$, inverti le risposte.
3. Come nella parte 1, con $P$ che si ferma esattamente su $A$.
:::

::: lean prop:ahier-preorder
:::

## Relativizzazione

Le dimostrazioni dei Capitoli da 6 a 8 si limitano a eseguire e trasformare programmi, quindi valgono anche quando ogni programma può interrogare un oracolo fisso $A$. Questa è la *relativizzazione*. In particolare:

- esiste un programma universale con oracolo (@alg:halt-universal);
- il teorema s-m-n (@thm:halt-smn) e il lemma di riempimento (@prop:halt-padding) valgono per i programmi con oracolo;
- $B$ è calcolabile in $A$ se e solo se $B$ e $\overline{B}$ sono ricorsivamente enumerabili in $A$ (@thm:cenum-complement).

::: check chk:ahier-oracles
1. Che cosa restituisce `NextIn` sull'ingresso $14$ con i primi come oracolo, e quante domande pone?
2. Perché un programma con oracolo non può chiedere se $\varphi_e(e)$ si ferma quando il suo oracolo è $\emptyset$?
3. Ogni insieme è $\le_T$ del suo complementare? È $\le_m$ del suo complementare?
:::
