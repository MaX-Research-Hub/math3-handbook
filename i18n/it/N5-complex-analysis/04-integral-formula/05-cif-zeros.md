---
title: Gli zeri e il teorema d'identità
source: content/N5-complex-analysis/04-integral-formula/05-cif-zeros.md
source_hash: "2b7520b1"
translator: agent
reviewed_by: ""
---

Un polinomio di grado $n$ ha al massimo $n$ radici, quindi un polinomio che si annulla in infiniti punti è $0$. Le funzioni olomorfe su una regione obbediscono a una versione di questa regola: i loro zeri non possono accumularsi all'interno della regione a meno che la funzione non sia $0$. Quindi una funzione olomorfa su una regione è determinata dai suoi valori su qualunque insieme con un punto di accumulazione in essa.

## L'ordine di uno zero

Sia $f$ olomorfa in un intorno di $a$ con $f(a) = 0$. Per il @thm:cif-analytic, $f(z) = \sum_n a_n (z - a)^n$ su un disco centrato in $a$. O tutti i coefficienti si annullano, e $f = 0$ sul disco, oppure esiste un primo coefficiente non nullo.

::: definition def:cif-order-of-zero (Ordine di uno zero)
Sia $f$ olomorfa su un insieme aperto $U$, sia $a \in U$ e supponi che $f$ non sia identicamente $0$ su alcun disco centrato in $a$. L'**ordine di uno zero** di $f$ in $a$ è il minimo $m \ge 0$ tale che $f^{(m)}(a) \neq 0$. Uno zero di ordine $1$ è uno zero semplice. Diciamo che $f$ ha uno zero di ordine $m$ in $a$ quando $m \ge 1$.
:::

::: lean def:cif-order-of-zero
:::

::: proposition prop:cif-factor (Raccoglimento di uno zero)
Sia $f$ olomorfa su $U$ con uno zero di ordine $m$ in $a$. Allora $f(z) = (z - a)^m g(z)$ con $g$ olomorfa su $U$ e $g(a) \neq 0$. Esiste un disco $D(a, r)$ sul quale $f$ non ha zeri tranne $a$.
:::

::: proof
In un intorno di $a$, $f(z) = \sum_{n \ge m} a_n (z - a)^n = (z - a)^m \sum_{k \ge 0} a_{m + k} (z - a)^k$ con $a_m \neq 0$. Poniamo $g(z) = f(z)/(z - a)^m$ per $z \neq a$ e $g(a) = a_m$. Allora $g$ è olomorfa su $U \setminus \{a\}$, e in un intorno di $a$ coincide con la serie di potenze $\sum_k a_{m + k} (z - a)^k$, quindi è olomorfa anche in $a$. Poiché $g$ è continua con $g(a) \neq 0$, non ha zeri su un opportuno disco $D(a, r)$, e lì $f(z) = 0$ solo per $z = a$.
:::

::: lean prop:cif-factor
:::

Ad esempio, $\sin z$ ha uno zero semplice in $0$, poiché $\sin' 0 = 1$, e $1 - \cos z = z^2/2 - z^4/24 + \dots$ ha uno zero di ordine $2$. La funzione $z^3 \sin z$ ha uno zero di ordine $4$ in $0$, poiché gli ordini si sommano nei prodotti.

## Zeri isolati

Il fatto locale della @prop:cif-factor diventa globale su una regione.

::: proposition prop:cif-zeros-isolated (Gli zeri sono isolati)
Sia $U$ una regione e $f$ olomorfa su $U$, non identicamente $0$. Allora ogni zero di $f$ ha ordine finito, e l'insieme degli zeri di $f$ non ha punti di accumulazione in $U$.
:::

::: proof
Sia $A$ l'insieme dei punti $a \in U$ tali che $f^{(n)}(a) = 0$ per ogni $n \ge 0$. Se $a \in A$, la serie di Taylor di $f$ centrata in $a$ è $0$, quindi $f = 0$ su un disco centrato in $a$, e il disco è contenuto in $A$. Dunque $A$ è aperto. Se $a_k \in A$ e $a_k \to a \in U$, allora $f^{(n)}(a) = \lim f^{(n)}(a_k) = 0$ per ogni $n$, poiché $f^{(n)}$ è continua. Dunque $A$ è chiuso in $U$. Una regione è connessa (@def:mcon-connected), quindi $A$ è vuoto oppure coincide con $U$. Non coincide con $U$, poiché $f$ non è identicamente $0$. Dunque $A$ è vuoto, e ogni zero ha ordine finito.

Se $c \in U$ fosse un punto di accumulazione per gli zeri, allora $f(c) = 0$ per continuità, e $c$ sarebbe uno zero di ordine finito. Per la @prop:cif-factor, esiste un disco centrato in $c$ senza altri zeri, una contraddizione.
:::

::: lean prop:cif-zeros-isolated
:::

Quindi in ogni compatto $K \subseteq U$ una funzione olomorfa non nulla su una regione ha solo un numero finito di zeri: se fossero infiniti, avrebbero un punto di accumulazione in $K$ per il @thm:cpt-sequential-equivalence. L'insieme di tutti gli zeri è numerabile, poiché $U$ è un'unione numerabile di insiemi compatti.

## Il teorema d'identità

::: theorem thm:cif-identity (Teorema d'identità)
Sia $U$ una regione e siano $f$ e $g$ olomorfe su $U$. Se $f = g$ su un insieme $E \subseteq U$ che ha un punto di accumulazione in $U$, allora $f = g$ su tutta $U$.
:::

::: proof
Gli zeri di $f - g$ comprendono $E$, quindi hanno un punto di accumulazione in $U$. Per la @prop:cif-zeros-isolated, $f - g$ è identicamente $0$.
:::

::: lean thm:cif-identity
:::

Questo è il **teorema d'identità**. Una funzione olomorfa su una regione è determinata dai suoi valori su un segmento, su un piccolo disco, o su una successione convergente di punti distinti con il limite nella regione. In particolare ogni funzione su $\mathbb{R}$ ha al massimo un'estensione olomorfa a una regione che contiene $\mathbb{R}$, quindi $e^z$, $\sin z$ e $\cos z$ del Capitolo 2 sono le uniche estensioni possibili delle funzioni reali.

::: example ex:cif-permanence (Le identità si estendono)
L'identità $\sin^2 x + \cos^2 x = 1$ vale per $x$ reale. La funzione intera $\sin^2 z + \cos^2 z - 1$ si annulla su $\mathbb{R}$, che ha punti di accumulazione in $\mathbb{C}$, quindi si annulla su $\mathbb{C}$. In due passaggi lo stesso ragionamento estende la formula di addizione $\sin(x + y) = \sin x \cos y + \cos x \sin y$ di N1. Prima fissa un $y$ reale, e confronta i due membri come funzioni intere di $x$. Poi fissa un $x$ complesso, e confronta i due membri come funzioni di $y$. Ogni identità tra funzioni olomorfe che vale su un intervallo reale vale su tutta la regione.
:::

Il punto di accumulazione deve appartenere a $U$. La @fig:cif-zeros mostra gli zeri di $\sin(1/z)$ su $\mathbb{C} \setminus \{0\}$. Sono i punti $1/(k\pi)$ per gli interi $k$ non nulli, e hanno come punto di accumulazione $0$, che non appartiene alla regione. La funzione non è $0$, e il teorema d'identità non è violato.

::: figure fig:cif-zeros {fig=n5-cif-zeros width=1}
(a) Gli zeri $1/(k\pi)$ di $\sin(1/z)$ per $1 \le |k| \le 12$, che si affollano verso il punto $0$, disegnato come un buco. (b) Il grafico di $\sin(1/x)$ per $0.03 \le x \le 0.4$, che attraversa $0$ sempre più spesso quando $x$ si avvicina a $0$.
:::

::: pitfall
Il teorema d'identità richiede un dominio connesso. Su $U = \mathbb{D} \cup D(3, 1)$ la funzione uguale a $0$ su $\mathbb{D}$ e a $1$ su $D(3, 1)$ è olomorfa, e coincide con la funzione $0$ su tutta $\mathbb{D}$. Non vale nemmeno per le funzioni analitiche reali su aperti di $\mathbb{R}^2$ che non sono olomorfe: $xy$ si annulla su entrambi gli assi ma non è $0$.
:::

::: check chk:cif-zeros
1. Trova l'ordine dello zero in $0$ di $z^2 (e^z - 1)$, di $\sin z - z$ e di $\cos(z^2) - 1$.
2. Esiste una funzione olomorfa $f$ su $\mathbb{D}$ tale che $f(1/n) = (-1)^n / n$ per ogni $n \ge 2$?
3. Sia $f$ intera con $f(x) = x^3$ per $x \in [0, 1]$. Calcola $f(i)$.
:::
