---
title: Grado
source: content/G6-riemann-surfaces/02-branched-coverings/02-brc-degree.md
source_hash: "fd6dd464"
translator: agent
reviewed_by: ""
---

Le quattro applicazioni della Sezione 2.1 assumono quasi ogni valore lo stesso numero di volte. Questa sezione mostra che questo vale per ogni applicazione olomorfa non costante tra superfici compatte, una volta contate le controimmagini con la loro molteplicità.

## Molteplicità

In questa sezione $X$ e $Y$ sono superfici di Riemann e $f \colon X \to Y$ è un'applicazione olomorfa non costante. Per il @thm:rsurf-local-normal-form, ogni punto $p \in X$ ha una carta $z$ con $z(p) = 0$, e $f(p)$ ha una carta $w$ con $w(f(p)) = 0$, tali che $w \circ f = z^k$ vicino a $p$ per un intero $k \ge 1$.

::: definition def:brc-multiplicity (Molteplicità)
Sia $p \in X$ e siano $z$ e $w$ carte in $p$ e $f(p)$ che vi si annullano. L'ordine $k \ge 1$ dello zero di $w \circ f$ in $p$, espresso nella carta $z$, è la molteplicità di $f$ in $p$. Si indica con $e_p$, oppure $e_p(f)$, e si chiama anche **indice di ramificazione** di $f$ in $p$.
:::

::: lean def:brc-multiplicity
:::

L'ordine non dipende dalle carte. Un'altra carta in $p$ è $\varphi(z)$ con $\varphi(0) = 0$ e $\varphi'(0) \ne 0$, e un'altra carta in $f(p)$ è $\psi(w)$ con $\psi(0) = 0$ e $\psi'(0) \ne 0$. Nessuna di queste modifiche altera l'ordine di uno zero. Sia $f$ una funzione meromorfa su $X$, vista come applicazione in $\mathbb{P}^1$ come nella @prop:rsurf-meromorphic-maps. Allora $e_p$ è l'ordine dello zero di $f - f(p)$ in $p$ quando $f(p) \ne \infty$, e l'ordine del polo quando $f(p) = \infty$. Se $g \colon Y \to Z$ è un'altra applicazione olomorfa non costante, gli ordini degli zeri si moltiplicano per composizione, quindi
$$ e_p(g \circ f) = e_{f(p)}(g) \, e_p(f) . $$ {#eq:brc-multiplicity-chain}

::: definition def:brc-branch-point (Punti di ramificazione e punti di diramazione)
Un punto $p \in X$ con $e_p \ge 2$ è un **punto di ramificazione** di $f$, e la sua immagine $f(p)$ è un **punto di diramazione** di $f$.
:::

::: lean def:brc-branch-point
:::

Nella forma normale $w = z^k$, la derivata $k z^{k-1}$ non è $0$ per $z \ne 0$, quindi ogni punto vicino a $p$ diverso da $p$ ha molteplicità $1$. Così i punti di ramificazione formano un insieme chiuso e discreto, e una compatta $X$ ne ha solo un numero finito.

## Il grado

::: theorem thm:brc-degree (Il grado) {lean="none: Mathlib has no local normal form of a holomorphic map between Riemann surfaces and no degree of such a map"}
Siano $X$ e $Y$ superfici di Riemann compatte e sia $f \colon X \to Y$ un'applicazione olomorfa non costante.

1. Per ogni $q \in Y$ la fibra $f^{-1}(q)$ è finita, e il numero
$$ d_q = \sum_{p \in f^{-1}(q)} e_p $$ {#eq:brc-fibre-sum}
non dipende da $q$.
2. Se $g \colon Y \to Z$ è un'applicazione olomorfa non costante in una superficie di Riemann compatta $Z$, allora $d(g \circ f) = d(g) \, d(f)$, dove $d$ è il numero della parte 1.
:::

::: proof
1. La fibra $f^{-1}(q)$ è chiusa, quindi è compatta. È discreta per la forma normale, poiché $p$ è l'unico punto vicino a $p$ con $z^k = 0$. Quindi è finita, diciamo $\{ p_1, \dots, p_r \}$, con $e_{p_i} = k_i$. Prendi intorni aperti $U_i$ dei punti $p_i$ a due a due disgiunti, con carte $z_i$ nelle quali $f$ è data da $z_i \mapsto z_i^{k_i}$, e una carta $w$ in $q$ con $w(q) = 0$. Fissa $\delta > 0$ piccolo e restringi $U_i$ al disco $|z_i| < \delta^{1/k_i}$. Allora $f$ manda ogni $U_i$ sull'insieme $V_0$ dove $|w| < \delta$.

Affermiamo che esiste un intorno $V \subseteq V_0$ di $q$ tale che $f^{-1}(V) \subseteq U_1 \cup \dots \cup U_r$. In caso contrario esistono punti $x_m \notin \bigcup U_i$ con $w(f(x_m)) \to 0$. L'insieme $X \setminus \bigcup U_i$ è compatto, quindi una sottosuccessione di $(x_m)$ converge a un punto $x$ esterno a $\bigcup U_i$, e per continuità $f(x) = q$. Questo contraddice $f^{-1}(q) \subseteq \bigcup U_i$.

Sia $q' \in V$ con $q' \ne q$ e $w(q') = c \ne 0$. In $U_i$ l'equazione $z_i^{k_i} = c$ ha $k_i$ soluzioni, e $k_i z_i^{k_i - 1} \ne 0$ in ognuna, quindi ognuna è un punto di molteplicità $1$. Poiché $f^{-1}(q') \subseteq \bigcup U_i$, questo dà $d_{q'} = k_1 + \dots + k_r = d_q$. Quindi $q \mapsto d_q$ è localmente costante, e lo è ovunque perché $Y$ è connessa.

2. Per la parte 1 applicata a $f$ e per l'@eq:brc-multiplicity-chain, la fibra di $g \circ f$ sopra $s \in Z$ dà
$$ \sum_{q \in g^{-1}(s)} \sum_{p \in f^{-1}(q)} e_q(g) \, e_p(f) = \sum_{q \in g^{-1}(s)} e_q(g) \, d(f) = d(g) \, d(f) . $$
:::

::: definition def:brc-degree (Grado)
Il numero $d_q$ del @thm:brc-degree è il **grado di un'applicazione olomorfa** $f$, che si scrive $\deg f$.
:::

::: lean def:brc-degree
:::

Quindi $f$ assume ogni valore di $Y$ esattamente $\deg f$ volte, contate con la molteplicità, e assume i valori che non sono punti di diramazione esattamente $\deg f$ volte (@fig:brc-fibre-count). Per una funzione meromorfa $f$ su una superficie compatta $X$, la fibra sopra $\infty$ dà $\deg f$ come numero dei poli, contati con i loro ordini. La fibra sopra $0$ dà il numero degli zeri, quindi una funzione meromorfa non costante su una superficie compatta ha tanti zeri quanti poli.

::: figure fig:brc-fibre-count {fig=g6-brc-fibre-count width=0.7}
Un'applicazione di grado $3$, disegnata con $X$ sopra $Y$. Sopra la maggior parte dei punti di $Y$ la fibra ha tre punti. Sopra il punto di diramazione $q$ due fogli si incontrano in un punto $p$ con $e_p = 2$, e la fibra è $\{ p, p' \}$ con $e_p + e_{p'} = 2 + 1 = 3$.
:::

Le applicazioni della Sezione 2.1 hanno gradi $n$, $2$, $2$ e $d$, e i punti di ramificazione trovati lì.

::: corollary cor:brc-simple-pole (Un polo semplice) {lean="none: the statement is about a map to the Riemann sphere, which Mathlib does not make a complex manifold"}
Sia $X$ una superficie di Riemann compatta con una funzione meromorfa $f$ che ha esattamente un polo, di ordine $1$. Allora $f \colon X \to \mathbb{P}^1$ è un'applicazione biolomorfa.
:::

::: proof
La fibra sopra $\infty$ dà $\deg f = 1$. Quindi ogni fibra è un punto $p$ con $e_p = 1$, e $f$ è una biiezione. Nella forma normale $f$ è data da $z \mapsto z$ vicino a ogni punto, quindi l'applicazione inversa è olomorfa.
:::

Quindi una superficie compatta di genere $g \ge 1$ non ha funzioni meromorfe con un solo polo semplice, poiché $\mathbb{P}^1$ ha genere $0$. Per un toro questo è il @cor:ell-no-order-one di N5.

## Funzioni razionali

Per la @prop:rsurf-sphere-functions, le funzioni meromorfe su $\mathbb{P}^1$ sono le funzioni razionali. Scrivi $f = p/q$ con $p$ e $q$ polinomi privi di radici comuni e $q \ne 0$.

::: proposition prop:brc-rational-degree (Grado di una funzione razionale) {lean="none: a rational function is a map of the Riemann sphere to itself, and Mathlib does not make the sphere a complex manifold"}
Sia $f = p/q$ una funzione razionale non costante ridotta ai minimi termini. Allora $f \colon \mathbb{P}^1 \to \mathbb{P}^1$ ha grado $\max(\deg p, \deg q)$.
:::

::: proof
Conta la fibra sopra $0$. Se $p(a) = 0$ con $a \in \mathbb{C}$, allora $q(a) \ne 0$, quindi $f$ ha uno zero in $a$ dello stesso ordine di $p$. Questi zeri contribuiscono in tutto $\deg p$. In $\infty$, nella carta $u = 1/z$,
$$ f(1/u) = u^{\deg q - \deg p} \, \frac{a_0 + a_1 u + \dots}{b_0 + b_1 u + \dots} , $$
dove $a_0$ e $b_0$ sono i coefficienti dominanti di $p$ e $q$. Quindi $f$ ha uno zero di ordine $\deg q - \deg p$ in $\infty$ se $\deg q > \deg p$, e $f(\infty) \ne 0$ altrimenti. La somma è $\deg p + \max(0, \deg q - \deg p) = \max(\deg p, \deg q)$.
:::

Le applicazioni di Möbius sono le funzioni razionali di grado $1$, quindi sono gli automorfismi di $\mathbb{P}^1$, come nel @thm:rsurf-automorphisms.

::: check chk:brc-degree
1. Trova i punti di ramificazione di $f(z) = z^2 + 1/z^2$ su $\mathbb{P}^1$ e le loro molteplicità, e verifica che la fibra sopra $\infty$ dia $\deg f = 4$.
2. Usa l'@eq:brc-multiplicity-chain per trovare $e_0$ di $z \mapsto (z^2)^3$ e confrontalo con il grado.
3. Sia $f$ una funzione meromorfa non costante su un toro $\mathbb{C}/\Lambda$. Perché $f$ ha almeno due poli, contati con l'ordine?
:::
