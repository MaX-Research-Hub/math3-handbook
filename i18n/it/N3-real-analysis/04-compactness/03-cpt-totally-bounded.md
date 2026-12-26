---
title: Insiemi totalmente limitati
source: content/N3-real-analysis/04-compactness/03-cpt-totally-bounded.md
source_hash: "fd7cf589"
translator: agent
reviewed_by: ""
---

Un insieme limitato è contenuto in una palla. In $\mathbb{R}^m$ un insieme limitato è contenuto anche in un numero finito di palle di raggio $\varepsilon$, per ogni $\varepsilon > 0$, poiché un cubo può essere suddiviso in cubetti piccoli. Nella palla unitaria di $\ell^2$ ciò non vale. La proprietà più forte che vale in $\mathbb{R}^m$ è l'oggetto di questa sezione.

::: definition def:cpt-epsilon-net (ε-rete)
Sia $A$ un sottoinsieme di uno spazio metrico $X$ e sia $\varepsilon > 0$. Un insieme $S \subseteq X$ è una **ε-rete** di $A$ quando ogni punto di $A$ si trova a distanza minore di $\varepsilon$ da qualche punto di $S$. In altri termini, $A \subseteq \bigcup_{s \in S} B(s, \varepsilon)$.
:::

::: lean def:cpt-epsilon-net
:::

::: definition def:cpt-totally-bounded (Insieme totalmente limitato)
Un sottoinsieme $A$ di uno spazio metrico è **totalmente limitato** quando per ogni $\varepsilon > 0$ ammette una $\varepsilon$-rete finita.
:::

::: lean def:cpt-totally-bounded
:::

I punti di una $\varepsilon$-rete possono trovarsi fuori da $A$. Ciò rende evidente che un sottoinsieme di un insieme totalmente limitato è totalmente limitato, poiché una $\varepsilon$-rete dell'insieme maggiore è anche una dell'insieme minore. Nelle dimostrazioni che seguono spesso vorremo i punti dentro $A$, e la proposizione successiva mostra che si perde solo un fattore 2.

::: proposition prop:cpt-net-inside (Reti con punti dell'insieme)
Se $A$ ammette una $\varepsilon$-rete finita con $n$ punti, allora $A$ ammette una $2\varepsilon$-rete con al più $n$ punti, tutti punti di $A$. Quindi un insieme $A$ è totalmente limitato esattamente quando per ogni $\varepsilon > 0$ ammette una $\varepsilon$-rete finita formata da punti di $A$.
:::

::: proof
Sia $S$ una $\varepsilon$-rete di $A$ con $n$ punti. Per ogni $s \in S$ la cui palla $B(s, \varepsilon)$ interseca $A$, scegliamo un punto $a_s \in A \cap B(s, \varepsilon)$. Ogni $x \in A$ appartiene a qualche $B(s, \varepsilon)$ e allora $d(x, a_s) \le d(x, s) + d(s, a_s) < 2\varepsilon$. Quindi i punti $a_s$ formano una $2\varepsilon$-rete di $A$.
:::

::: lean prop:cpt-net-inside
:::

Per un insieme $A$ e $\varepsilon > 0$, il numero minimo di punti di una $\varepsilon$-rete di $A$ formata da punti di $A$ è il [numero di ricoprimento]{.idx} $N(A, \varepsilon)$. È finito per ogni $\varepsilon$ esattamente quando $A$ è totalmente limitato, e cresce al diminuire di $\varepsilon$. Per l'intervallo $[0, 1]$, gli intervalli aperti di lunghezza $2\varepsilon$ centrati in $n$ punti possono ricoprire $[0, 1]$, con una scelta opportuna dei punti, esattamente quando $2\varepsilon n > 1$, quindi $N([0, 1], \varepsilon) = \lfloor 1/(2\varepsilon) \rfloor + 1$. La rete nella @fig:cpt-epsilon-net è formata da punti dell'insieme stesso, come consente la @prop:cpt-net-inside.

::: figure fig:cpt-epsilon-net {fig=n3-cpt-epsilon-net width=0.7}
Un insieme compatto $K$ del piano e una sua $\varepsilon$-rete, con il raggio $\varepsilon$ indicato a sinistra. I punti della rete appartengono a $K$ e i dischi aperti di raggio $\varepsilon$ centrati in essi ricoprono $K$. Due punti qualsiasi della rete distano almeno $\varepsilon$, perché sono stati scelti dal metodo goloso dell'@alg:cpt-greedy-net.
:::

## Limitati e totalmente limitati

Un insieme totalmente limitato $A$ è limitato. Prendiamo una $1$-rete finita $\{ s_1, \dots, s_n \}$ di $A$. Ogni punto di $A$ è a distanza minore di $1$ da qualche $s_i$, quindi $A$ è contenuto nella palla centrata in $s_1$ di raggio $1 + \max_i d(s_1, s_i)$. In $\mathbb{R}^m$ vale anche il viceversa.

::: proposition prop:cpt-rm-totally-bounded (Insiemi limitati di $\mathbb{R}^m$)
Ogni sottoinsieme limitato di $\mathbb{R}^m$, con una qualunque delle metriche $d_1$, $d_2$ e $d_\infty$, è totalmente limitato.
:::

::: proof
Sia $A$ limitato, per cui $A$ è contenuto in un cubo $[-R, R]^m$. Sia $\varepsilon > 0$, poniamo $h = \varepsilon / m$ e sia $G$ l'insieme dei punti le cui coordinate sono multipli interi di $h$ in $[-R - h, R + h]$. È finito. Ciascun $x \in A$ ha un punto $g \in G$ con $|x_j - g_j| \le h/2$ per ogni $j$, arrotondando ciascuna coordinata al multiplo di $h$ più vicino. Allora $d_\infty(x, g) \le d_2(x, g) \le d_1(x, g) \le mh/2 < \varepsilon$. Quindi $G$ è una $\varepsilon$-rete finita di $A$ per ciascuna delle tre metriche.
:::

::: lean prop:cpt-rm-totally-bounded
:::

In dimensione infinita, gli insiemi limitati non sono sempre totalmente limitati.

::: example ex:cpt-l2-ball-not-tb (La palla unitaria di $\ell^2$)
La palla unitaria chiusa di $\ell^2$ contiene i versori $e^{(n)}$, e $d_2(e^{(m)}, e^{(n)}) = \sqrt 2$ per $m \ne n$ (@fig:cpt-l2-unit-vectors). Una palla $B(s, \sqrt 2 / 2)$ ne contiene al più uno, poiché due punti della palla sono a distanza minore di $\sqrt 2$. Quindi un numero finito di palle di questo tipo contiene solo un numero finito dei vettori $e^{(n)}$, e non copre la palla unitaria. La palla unitaria chiusa di $\ell^2$ è limitata ma non totalmente limitata. Uno spazio discreto infinito è un altro esempio: è limitato, e le palle di raggio $\tfrac12$ sono insiemi di un punto.
:::

::: figure fig:cpt-l2-unit-vectors {fig=n3-cpt-l2-unit-vectors width=0.6}
I primi tre versori $e^{(1)}$, $e^{(2)}$ e $e^{(3)}$ di $\ell^2$, disegnati in tre dimensioni. Ciascuno ha lunghezza $1$, e due sono a distanza $\sqrt 2$. Lo stesso vale per tutti gli infiniti versori, quindi nessuna famiglia finita di palle di raggio $\sqrt 2/2$ li copre.
:::

## Una rete golosa

Un insieme finito di punti ammette sempre una $\varepsilon$-rete, cioè se stesso. Per trovarne una piccola, un computer può esaminare i punti una sola volta e conservare un punto soltanto quando è lontano da quelli conservati finora.

::: algorithm alg:cpt-greedy-net (Una ε-rete golosa)
1. dati i punti $p_1, \dots, p_n$ di uno spazio metrico e un numero $\varepsilon > 0$
2. Poni $S = \emptyset$
3. per $i = 1, 2, \dots, n$
4. | se $d(p_i, s) \ge \varepsilon$ per ogni $s \in S$, aggiungi $p_i$ a $S$
5. restituisci $S$
:::

::: proposition prop:cpt-greedy-net (La rete golosa è quasi la più piccola)
Sia $A = \{ p_1, \dots, p_n \}$ e sia $S$ il risultato dell'@alg:cpt-greedy-net. Allora $S$ è una $\varepsilon$-rete di $A$ formata da punti di $A$, due punti qualsiasi di $S$ distano almeno $\varepsilon$ e
$$ N(A, \varepsilon) \le |S| \le N(A, \varepsilon/2) . $$ {#eq:cpt-greedy-bound}
:::

::: proof
Ogni punto $p_i$ o viene aggiunto a $S$, oppure non viene aggiunto perché $d(p_i, s) < \varepsilon$ per qualche $s$ già in $S$. In entrambi i casi $p_i$ si trova a distanza minore di $\varepsilon$ da un punto di $S$. Quando un punto viene aggiunto, è a distanza almeno $\varepsilon$ da ogni punto precedente di $S$. Ciò dimostra le prime due affermazioni, e la prima disuguaglianza dell'@eq:cpt-greedy-bound segue dalla definizione di $N(A, \varepsilon)$.

Per la seconda disuguaglianza, sia $T \subseteq A$ una $(\varepsilon/2)$-rete di $A$ con $N(A, \varepsilon/2)$ punti. Ogni $s \in S$ appartiene a una palla $B(t, \varepsilon/2)$ con $t \in T$. Due punti distinti di $S$ non possono trovarsi nella stessa palla, poiché sarebbero a distanza minore di $\varepsilon$. Quindi associare a ogni $s$ un $t$ di questo tipo dà una funzione iniettiva da $S$ a $T$, e $|S| \le |T|$.
:::

Il pacchetto Go di questo capitolo funziona per punti di qualsiasi tipo con qualsiasi funzione di distanza. Il corpo del ciclo che decide se conservare un punto è:

```go file=examples/N3/cover/cover.go region=greedy
far := true
for _, j := range net {
    if d(x, pts[j]) < eps {
        far = false // x is covered by the ball about pts[j]
        break
    }
}
if far {
    net = append(net, i) // x starts a new ball
}
```

I test applicano il metodo a 1001 punti equidistanti di $[0, 1]$. Per $\varepsilon = \tfrac12$ conserva i tre punti $0$, $\tfrac12$ e $1$, mentre i due punti $\tfrac14$ e $\tfrac34$ formano già una $\tfrac12$-rete, quindi $N([0, 1], \tfrac12) = 2$. Per $\varepsilon = 0.1$ conserva dieci punti distanti circa $0.1$, mentre $N([0, 1], 0.1) = 6$. Quindi la rete golosa può essere vicina al doppio di quella minima, e il divario nell'@eq:cpt-greedy-bound si presenta davvero. Sui 50 versori di $\mathbb{R}^{50}$ con $\varepsilon = 1.4$ il metodo li conserva tutti e 50, come prevede l'@ex:cpt-l2-ball-not-tb, e con $\varepsilon = 1.5$ ne conserva uno.

Lo stesso procedimento goloso funziona per un insieme infinito $A$ privo di una $\varepsilon$-rete finita. Scegliamo un qualsiasi $x_1 \in A$. Dati $x_1, \dots, x_n$, questi punti non costituiscono una $\varepsilon$-rete di $A$, quindi esiste un $x_{n+1} \in A$ tale che $d(x_{n+1}, x_i) \ge \varepsilon$ per ogni $i \le n$. Si ottiene così una successione in $A$ i cui termini sono a distanza almeno $\varepsilon$ due a due. La @sec:cpt-equivalence usa questa successione.

::: check chk:cpt-totally-bounded
1. Calcola $N([0, 1]^2, \varepsilon)$ per $d_\infty$ e $\varepsilon = \tfrac14$.
2. Dimostra che la chiusura di un insieme totalmente limitato è totalmente limitata.
3. $\mathbb{Z}$ è totalmente limitato con la metrica $d(m, n) = |2^{-m} - 2^{-n}|$? È limitato?
:::
