---
title: Funzioni che separano insiemi chiusi
source: content/N3-real-analysis/05-continuous-maps/06-mcont-urysohn.md
source_hash: "023cea24"
translator: agent
reviewed_by: ""
---

Su uno spazio metrico esistono molte funzioni reali continue. Le funzioni distanza dell'@ex:mcont-distance sono continue, e si possono combinare in funzioni che assumono valori prefissati su insiemi dati. Questa sezione costruisce una funzione continua che vale $0$ su un insieme chiuso e $1$ su un altro.

Il punto di partenza è la distanza da un insieme. Per la definizione di chiusura (@def:mtop-closure), $d(x, A) = 0$ esattamente quando $x \in \overline{A}$. Quindi per un insieme chiuso $A$,
$$ d(x, A) = 0 \quad \text{esattamente quando} \quad x \in A . $$ {#eq:mcont-zero-set}

::: proposition prop:mcont-urysohn (Una funzione che separa due insiemi chiusi)
Siano $A$ e $B$ due insiemi chiusi non vuoti e disgiunti di uno spazio metrico $X$, e poniamo
$$ g(x) = \frac{d(x, A)}{d(x, A) + d(x, B)} , \qquad x \in X . $$
Allora $g$ è una funzione continua da $X$ a $[0, 1]$, con $g(x) = 0$ esattamente quando $x \in A$ e $g(x) = 1$ esattamente quando $x \in B$.
:::

::: proof
Il denominatore è positivo in ogni punto: se $d(x, A) + d(x, B) = 0$, allora entrambe le distanze sono $0$, e per l'@eq:mcont-zero-set il punto $x$ appartiene a $A \cap B$, che è vuoto. Il numeratore e il denominatore sono continui per l'@ex:mcont-distance, quindi $g$ è continua per la @prop:mcont-composition. I valori appartengono a $[0, 1]$ poiché il numeratore è minore o uguale al denominatore. Infine $g(x) = 0$ esattamente quando $d(x, A) = 0$, e $g(x) = 1$ esattamente quando $d(x, B) = 0$. Per l'@eq:mcont-zero-set questi sono i punti di $A$ e di $B$.
:::

::: lean prop:mcont-urysohn
:::

La @fig:mcont-urysohn mostra le curve di livello di $g$ per un quadrato $A$ e un disco $B$ del piano. La funzione $a + (b - a) g$ è continua, uguale a $a$ su $A$ e a $b$ su $B$, per due numeri qualsiasi $a$ e $b$.

::: figure fig:mcont-urysohn {fig=n3-mcont-urysohn width=0.95}
Le curve di livello di $g(x) = d(x, A)/(d(x, A) + d(x, B))$ per un quadrato chiuso $A$ e un disco chiuso $B$ del piano, ai valori $0.1$, $0.2$, $0.5$, $0.8$ e $0.9$. La funzione vale $0$ su $A$ e $1$ su $B$. Lontano da entrambi gli insiemi è vicina a $\tfrac12$, poiché le due distanze sono allora quasi uguali.
:::

Funzioni di questo tipo portano il nome di Pavel Urysohn, che dimostrò che esistono in una classe più ampia di spazi, dove non è disponibile una metrica. Lì la dimostrazione è molto più difficile. In uno spazio metrico la distanza la riduce a una formula.

## Conseguenze

La proposizione e l'@eq:mcont-zero-set danno tre proprietà degli insiemi chiusi di uno spazio metrico.

::: corollary cor:mcont-closed-sets (Insiemi chiusi di uno spazio metrico)
Sia $X$ uno spazio metrico.

1. Ogni insieme chiuso $A$ di $X$ è l'insieme degli zeri $\{ x : f(x) = 0 \}$ di una funzione continua $f \colon X \to [0, \infty)$.
2. Ogni insieme chiuso $A$ è l'intersezione degli insiemi aperti $U_n = \{ x : d(x, A) < 1/n \}$, che sono una quantità numerabile.
3. Due insiemi chiusi disgiunti $A$ e $B$ stanno in aperti disgiunti $U \supseteq A$ e $V \supseteq B$.
:::

::: proof
1. Prendiamo $f(x) = d(x, A)$ quando $A$ non è vuoto, e $f = 1$ quando $A$ è vuoto.
2. Ogni $U_n$ è aperto per il @thm:mcont-open-preimage e contiene $A$. Un punto che appartiene a tutti gli $U_n$ ha $d(x, A) = 0$, quindi appartiene ad $A$ per l'@eq:mcont-zero-set.
3. Quando $A$ o $B$ è vuoto, prendiamo $U = A$ e $V = X$, o viceversa. Altrimenti prendiamo $U = \{ g < \tfrac12 \}$ e $V = \{ g > \tfrac12 \}$, con $g$ della @prop:mcont-urysohn. Entrambi sono aperti per il @thm:mcont-open-preimage, e sono disgiunti.
:::

::: lean cor:mcont-closed-sets
:::

Il punto 2 dice che ogni insieme chiuso è un'intersezione numerabile di insiemi aperti. Passando ai complementari, ogni insieme aperto è un'unione numerabile di insiemi chiusi. Il Capitolo 9 e il Capitolo 13 tornano su insiemi di questo tipo.

Una funzione continua su un insieme $A \subseteq X$ non sempre si estende a una funzione continua su $X$ quando $A$ non è chiuso. Per esempio, la funzione $\sin(1/x)$ su $(0, 1]$ non ha estensione continua a $[0, 1]$. Su un insieme chiuso, ogni funzione reale continua e limitata si estende a tutto lo spazio con le stesse limitazioni. È il teorema di Tietze, e l'@exr:mcont-tietze lo dimostra a partire dalla @prop:mcont-urysohn.

::: check chk:mcont-urysohn
1. Per $A = \{ 0 \}$ e $B = \{ 1 \}$ in $\mathbb{R}$, scrivi $g$ della @prop:mcont-urysohn come formula su ciascuno degli intervalli $(-\infty, 0]$, $[0, 1]$ e $[1, \infty)$.
2. Sia $A$ l'insieme dei numeri interi. Trova una funzione continua su $\mathbb{R}$ il cui insieme degli zeri sia $A$, senza usare distanze.
3. Trova una funzione continua $f \colon \mathbb{R}^2 \to [0, 1]$ con $f = 0$ sull'asse $x$ e $f = 1$ sull'iperbole $xy = 1$. Una $f$ di questo tipo può essere uniformemente continua?
:::
