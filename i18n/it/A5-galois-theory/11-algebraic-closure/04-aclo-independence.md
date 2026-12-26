---
title: Indipendenza algebrica
source: content/A5-galois-theory/11-algebraic-closure/04-aclo-independence.md
source_hash: "aedc1bff"
translator: agent
reviewed_by: ""
---

Il numero $e$ è trascendente, e lo è anche $e^2$. Ma i due sono legati dall'equazione $y = x^2$, quindi insieme non sono più trascendenti di quanto lo sia $e$. Questa sezione definisce la nozione corretta di «diversi trascendenti indipendenti». Riprende l'indipendenza lineare di A1, con le equazioni polinomiali al posto di quelle lineari.

## Elementi indipendenti

::: definition def:aclo-independent (Elementi algebricamente indipendenti)
Sia $L/K$ un'estensione. Gli elementi $t_1, \dots, t_n \in L$ sono **algebricamente indipendenti** su $K$ quando l'unico polinomio $f \in K[x_1, \dots, x_n]$ tale che $f(t_1, \dots, t_n) = 0$ è $f = 0$. Altrimenti si dicono algebricamente dipendenti. Un sottoinsieme $S \subseteq L$ è algebricamente indipendente quando ogni elenco finito di elementi distinti di $S$ lo è.
:::

::: lean def:aclo-independent
:::

Equivalentemente, l'omomorfismo $K[x_1, \dots, x_n] \to L$ che manda $x_i$ in $t_i$ è iniettivo. Allora è un isomorfismo su $K[t_1, \dots, t_n]$ e si estende a un isomorfismo tra i campi delle frazioni
$$ K(x_1, \dots, x_n) \cong K(t_1, \dots, t_n) . $$
Quindi gli elementi algebricamente indipendenti si comportano esattamente come variabili. Per un solo elemento, «algebricamente indipendente» significa trascendente, e l'isomorfismo è quello della @prop:fext-transcendental.

::: example ex:aclo-independent (Elementi indipendenti e dipendenti)
1. In $K(x_1, \dots, x_n)$ le variabili $x_1, \dots, x_n$ sono algebricamente indipendenti su $K$, per la definizione di anello dei polinomi.
2. In $\mathbb{Q}(x)$ gli elementi $x$ e $x^2$ sono algebricamente dipendenti, poiché $f = x_1^2 - x_2$ è un polinomio non nullo con $f(x, x^2) = 0$. Allo stesso modo $e$ ed $e^2$ sono dipendenti su $\mathbb{Q}$.
3. Sia $z = \sqrt{x^2 + y^2}$ in un'estensione di $\mathbb{Q}(x, y)$. Allora $x$, $y$ e $z$ sono dipendenti, poiché $z^2 - x^2 - y^2 = 0$. Invece $x$ e $z$ sono indipendenti, per il criterio che segue il @lem:aclo-adjoin.
4. Gli elementi $x + y$ e $xy$ di $\mathbb{Q}(x, y)$ sono indipendenti. Sono i coefficienti di $(T - x)(T - y)$, e l'@exr:aclo-symmetric-independent dimostra la loro indipendenza confrontando i gradi di trascendenza.
5. Su $\mathbb{Q}$, ogni elenco che contiene un numero algebrico è dipendente: se $\alpha$ è una radice di $m$, allora $f = m(x_i)$, con $x_i$ la variabile associata ad $\alpha$, è un polinomio non nullo che si annulla. Quindi $\sqrt 2$ e $\pi$ sono dipendenti.
:::

## Aggiungere un elemento

L'algebra lineare di A1 si fonda su un fatto: un elenco resta indipendente quando si aggiunge un vettore che non sta nel sottospazio generato. Lo stesso vale qui, con il sottospazio generato sostituito dagli elementi algebrici su $K(S)$.

::: lemma lem:aclo-adjoin (Aggiungere un elemento trascendente)
Sia $S \subseteq L$ algebricamente indipendente su $K$ e sia $t \in L \setminus S$. Allora $S \cup \{t\}$ è algebricamente indipendente su $K$ esattamente quando $t$ è trascendente su $K(S)$.
:::

::: proof
Supponiamo che $t$ sia algebrico su $K(S)$, con $h(t) = 0$ per un opportuno $h \in K(S)[x]$ non nullo. Moltiplichiamo $h$ per un denominatore comune dei suoi coefficienti. I coefficienti diventano elementi di $K[S]$, polinomi in un numero finito di $s_1, \dots, s_m \in S$, e $h$ resta non nullo. Si ottiene così un polinomio non nullo $f(x_1, \dots, x_m, x)$ con $f(s_1, \dots, s_m, t) = 0$. Quindi $S \cup \{t\}$ è dipendente.

Viceversa, supponiamo che $f(s_1, \dots, s_m, t) = 0$ per un $f$ non nullo e per $s_i \in S$ distinti. Scriviamo $f = \sum_j g_j(x_1, \dots, x_m)\,x^j$ con alcuni $g_j \neq 0$. Poiché $S$ è indipendente, $g_j(s_1, \dots, s_m) \neq 0$. Quindi $h = \sum_j g_j(s_1, \dots, s_m)\,x^j$ è un polinomio non nullo di $K(S)[x]$ con $h(t) = 0$. Dunque $t$ è algebrico su $K(S)$.
:::

::: lean lem:aclo-adjoin
:::

Il lemma dà un criterio che si applica un elemento alla volta. L'elenco $x$, $x^2$ non passa al secondo passo, poiché $x^2$ è algebrico su $\mathbb{Q}(x)$. L'elenco $x$, $\sqrt{x^2 + y^2}$ dell'@ex:aclo-independent passa: $\sqrt{x^2 + y^2}$ è trascendente su $\mathbb{Q}(x)$, altrimenti $y$ sarebbe algebrico su $\mathbb{Q}(x)$.

## Il lemma di scambio

In A1 lo scambio di Steinitz (si veda la discussione dopo il @thm:exchange) sostituisce un vettore di un elenco generante con un nuovo vettore. La sua forma algebrica sostituisce un elemento di $S$ con un nuovo elemento $t$.

::: proposition prop:aclo-exchange (Lemma di scambio)
Sia $S \subseteq L$, sia $s \in S$ e sia $S' = S \setminus \{s\}$. Supponi che $t \in L$ sia algebrico su $K(S)$ e trascendente su $K(S')$. Allora $s$ è algebrico su $K(S' \cup \{t\})$.
:::

::: proof
Poiché $t$ è algebrico su $K(S')(s)$, esiste un polinomio non nullo $F(y, x)$ a coefficienti in $K(S')$ tale che $F(s, t) = 0$. Abbiamo eliminato i denominatori dei coefficienti, che sono funzioni razionali di $s$, così che $F$ è un polinomio in $y$ e $x$ su $K(S')$. Scriviamo
$$ F(y, x) = \sum_i h_i(x)\,y^i , \qquad h_i \in K(S')[x] . $$
Se $F$ non contenesse $y$, allora $F = h_0(x)$ sarebbe un polinomio non nullo su $K(S')$ con $h_0(t) = 0$ e $t$ sarebbe algebrico su $K(S')$. Quindi qualche $h_i$ con $i \geq 1$ è non nullo. Allora $h_i(t) \neq 0$, poiché $t$ è trascendente su $K(S')$. Quindi $F(y, t)$ è un polinomio non nullo in $y$ su $K(S' \cup \{t\})$ e si annulla in $y = s$.
:::

::: lean prop:aclo-exchange
:::

La @fig:aclo-exchange mostra uno scambio che funziona e uno che non funziona.

::: figure fig:aclo-exchange {fig=a5-aclo-exchange width=0.95}
Il lemma di scambio in $\mathbb{Q}(x, y)$ con $S = \{x, y\}$ e $t = x^2 + y^2$. L'elemento $t$ è trascendente su $\mathbb{Q}(y)$, quindi $x$ si può scambiare con $t$: $x$ è una radice di $X^2 - (t - y^2)$ su $\mathbb{Q}(y, t)$, e $\mathbb{Q}(x, y)$ è algebrico su $\mathbb{Q}(t, y)$. L'elemento $y$ non si può scambiare con $x + 1$, poiché $x + 1$ è algebrico su $\mathbb{Q}(x)$.
:::

I due risultati dicono che «algebrico su $K(S)$» si comporta come «nel sottospazio generato da $S$». Indichiamo con $\operatorname{cl}(S)$ l'insieme degli elementi di $L$ algebrici su $K(S)$. Valgono allora le proprietà seguenti.

1. $S \subseteq \operatorname{cl}(S)$, e $S \subseteq T$ implica $\operatorname{cl}(S) \subseteq \operatorname{cl}(T)$.
2. $\operatorname{cl}(\operatorname{cl}(S)) = \operatorname{cl}(S)$, per il @thm:fext-algebraic-tower.
3. Se $t \in \operatorname{cl}(S)$, allora $t \in \operatorname{cl}(S_0)$ per un $S_0 \subseteq S$ finito, poiché un polinomio ha un numero finito di coefficienti.
4. La proprietà di scambio della @prop:aclo-exchange.

Il sottospazio generato in uno spazio vettoriale ha le stesse quattro proprietà, e la sezione seguente usa solo queste, seguendo la dimostrazione che tutte le basi di uno spazio vettoriale hanno lo stesso numero di elementi (@thm:dimension-well-defined).

::: check chk:aclo-independence
1. Dimostra che $x^2$ e $y^3$ sono algebricamente indipendenti in $\mathbb{Q}(x, y)$, e che $x^2$, $y^3$ e $xy$ non lo sono.
2. Usa il @lem:aclo-adjoin per dimostrare che $x$, $y$, $x + y$ è un elenco dipendente in $\mathbb{Q}(x, y)$, e trova un polinomio non nullo che si annulla su di esso.
3. Nella @prop:aclo-exchange prendi $L = \mathbb{Q}(x, y)$, $S = \{x, y\}$, $s = y$ e $t = xy$. Verifica le ipotesi e trova un polinomio su $\mathbb{Q}(x, t)$ che abbia $y$ come radice.
:::
