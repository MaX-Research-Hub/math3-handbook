---
title: Primitive e seconda forma
source: content/N1-calculus/11-fundamental-theorem-calculus/03-ftc-second.md
source_hash: "d2efe4e4"
translator: agent
reviewed_by: ""
---

La prima forma produce una funzione con una data derivata. Queste funzioni hanno un nome.

::: definition def:antiderivative (Primitiva)
Sia $f$ una funzione su un intervallo $I$. Una funzione $G$ su $I$ è una **primitiva** di $f$ su $I$ quando $G$ è derivabile su $I$ e $G'(x) = f(x)$ per ogni $x \in I$. Se $I$ contiene un estremo, la derivata in quell'estremo è unilaterale, come nella @def:differentiable-on.
:::

Ad esempio, $x^3/3$ e $x^3/3 + 7$ sono primitive di $x^2$ su $\mathbb{R}$, per la regola di derivazione delle potenze (@prop:power-rule). La prima forma fornisce primitive di ogni funzione continua.

::: corollary cor:ftc-antiderivative-exists (Le funzioni continue ammettono primitive)
Ogni funzione continua $f$ su $[a, b]$ ammette una primitiva su $[a, b]$, la sua funzione integrale $F(x) = \int_a^x f$.
:::

::: proof
Questo è il @cor:ftc-continuous.
:::

::: lean cor:ftc-antiderivative-exists
:::

## Due primitive differiscono per una costante

Se $G$ è una primitiva di $f$, allora anche $G + C$ lo è per ogni costante $C$, poiché una costante ha derivata 0. La @fig:ftc-antiderivative-family mostra una famiglia di questo tipo. Su un intervallo non esistono altre primitive.

::: figure fig:ftc-antiderivative-family {fig=n1-antiderivative-family width=0.8}
Le primitive $F(x) + C$ di $f(x) = x^2 - 1$ su $[-2, 2]$, con $F(x) = x^3/3 - x$ e $C = -1, -0.5, 0, 0.5, 1$. Ogni curva è una traslazione verticale di $F$. In $x_0 = 1.5$ le cinque tangenti sono parallele, con pendenza $f(1.5) = 1.25$.
:::

::: proposition prop:antiderivatives-differ-by-constant (Le primitive differiscono per una costante)
Siano $G$ e $H$ primitive della stessa funzione $f$ su un intervallo $I$. Allora esiste una costante $C$ tale che $G(x) = H(x) + C$ per ogni $x \in I$.
:::

::: proof
Sia $D = G - H$. Allora $D$ è derivabile su $I$, con $D' = f - f = 0$ (@thm:derivative-rules). Siano $x < y$ due punti di $I$. La funzione $D$ è continua su $[x, y]$, poiché una funzione derivabile è continua (@thm:differentiable-continuous), e il caso unilaterale in un estremo si dimostra allo stesso modo. Inoltre $D$ è derivabile su $(x, y)$. Il teorema di Lagrange (@thm:mean-value) fornisce un punto $c$ in $(x, y)$ tale che
$$ D(y) - D(x) = D'(c) (y - x) = 0 . $$
Quindi $D$ assume lo stesso valore $C$ in tutti i punti di $I$. Questa è la @prop:zero-derivative-constant per la funzione $D$.
:::

::: pitfall pit:ftc-not-an-interval
La proposizione richiede un intervallo. La funzione $D(x) = 0$ per $x < 0$ e $D(x) = 1$ per $x > 0$ ha derivata 0 in ogni punto del suo dominio $\mathbb{R} \setminus \{0\}$, ma non è costante. Quindi su un dominio con un buco, due primitive possono differire per una costante da una parte del buco e per un'altra costante dall'altra parte. Per $1/x^2$ su $\mathbb{R} \setminus \{0\}$, ogni funzione uguale a $-1/x + C_1$ per $x < 0$ e a $-1/x + C_2$ per $x > 0$ è una primitiva.
:::

## La seconda forma

La seconda forma calcola un integrale a partire da una qualsiasi primitiva. Non richiede la funzione integrale e non richiede che $f$ sia continua.

::: theorem thm:ftc-second (Teorema fondamentale del calcolo, seconda forma)
Sia $G$ derivabile su $[a, b]$ e sia la sua derivata $G'$ integrabile su $[a, b]$. Allora
$$ \int_a^b G'(x) \, dx = G(b) - G(a) . $$ {#eq:ftc-second}
:::

::: proof
Sia $P = \{x_0, \dots, x_n\}$ una partizione di $[a, b]$. Su ogni pezzo $[x_{k-1}, x_k]$ la funzione $G$ è continua e derivabile su $(x_{k-1}, x_k)$. Per il teorema di Lagrange (@thm:mean-value) esiste un punto $c_k$ in $(x_{k-1}, x_k)$ tale che
$$ G(x_k) - G(x_{k-1}) = G'(c_k) \, \Delta x_k . $$
Il valore $G'(c_k)$ sta tra l'estremo inferiore $m_k$ e l'estremo superiore $M_k$ di $G'$ sul pezzo. Moltiplichiamo per $\Delta x_k > 0$ e sommiamo su $k$. La somma centrale è telescopica:
$$ L(G', P) \le \sum_{k=1}^{n} \big( G(x_k) - G(x_{k-1}) \big) = G(b) - G(a) \le U(G', P) . $$
Quindi il numero $G(b) - G(a)$ sta tra la somma inferiore e la somma superiore di $G'$ per ogni partizione $P$. Poiché $G'$ è integrabile, il suo integrale è l'unico numero con questa proprietà (@def:riemann-integral). Quindi $\int_a^b G' = G(b) - G(a)$.
:::

La dimostrazione non usa alcun limite di somme. Per ogni partizione, il teorema di Lagrange sceglie un punto in ogni pezzo in modo che la somma di Riemann (@def:riemann-sum) sia esattamente $G(b) - G(a)$. La differenza $G(b) - G(a)$ è una somma di piccoli incrementi, e ogni piccolo incremento è una pendenza per una lunghezza.

Scriviamo
$$ [G]_a^b = G(b) - G(a) . $$
Per un'integranda continua la seconda forma segue anche dalla prima forma, come mostra l'osservazione seguente.

::: remark rem:ftc-second-from-first
Sia $f$ continua su $[a, b]$ e sia $G$ una primitiva di $f$ su $[a, b]$. Anche la funzione integrale $F$ è una primitiva (@cor:ftc-antiderivative-exists), quindi $G = F + C$ per la @prop:antiderivatives-differ-by-constant. Allora
$$ [G]_a^b = \big( F(b) + C \big) - \big( F(a) + C \big) = F(b) - F(a) = \int_a^b f . $$
Questa dimostrazione richiede che $f$ sia continua. La dimostrazione del @thm:ftc-second richiede solo che $G'$ sia integrabile.
:::

## Calcolo degli integrali

La seconda forma trasforma il calcolo di un integrale nella ricerca di una primitiva.

::: example ex:ftc-powers (Potenze)
Per ogni intero $n \ge 0$, la regola di derivazione delle potenze (@prop:power-rule) dà $(x^{n+1})' = (n + 1) x^n$. Quindi $x^{n+1}/(n+1)$ è una primitiva di $x^n$ su $\mathbb{R}$, e per ogni $a$ e $b$ reali
$$ \int_a^b x^n \, dx = \frac{b^{n+1} - a^{n+1}}{n + 1} . $$
Per $n = 1$ e $n = 2$ questo è l'@exr:ri-integral-x, che richiede le somme di quadrati quando si usa la definizione. Con la linearità, ogni polinomio ha una primitiva polinomiale. L'integrale di $f(x) = 0.6 + 1.2x - 0.35x^2$ su $[0, 3]$ della @fig:ri-riemann-sum-tags è
$$ \int_0^3 f = \Big[ 0.6x + 0.6x^2 - \frac{0.35}{3} x^3 \Big]_0^3 = 1.8 + 5.4 - 3.15 = 4.05 . $$
:::

::: example ex:ftc-roots (Radici e potenze negative)
1. Per $x > 0$, il @cor:der-rational-power dà $\big( \tfrac23 x^{3/2} \big)' = x^{1/2}$. Quindi
$$ \int_1^4 \sqrt{x} \, dx = \Big[ \tfrac23 x^{3/2} \Big]_1^4 = \tfrac23 (8 - 1) = \tfrac{14}{3} . $$
2. Su $[0, 1]$ la funzione $G(x) = \tfrac23 x^{3/2}$ ha anche derivata destra in 0:
$$ \lim_{h \to 0^+} \frac{G(h) - G(0)}{h} = \lim_{h \to 0^+} \tfrac23 h^{1/2} = 0 = \sqrt{0} . $$
Quindi $G$ è una primitiva di $\sqrt{x}$ su $[0, 1]$, e $\int_0^1 \sqrt{x} \, dx = \tfrac23$. Il Capitolo 10 ha usato questo valore in un piccolo progetto.
3. Su $[1, 2]$, $(-1/x)' = 1/x^2$, quindi $\int_1^2 dx/x^2 = \big[ -1/x \big]_1^2 = -\tfrac12 + 1 = \tfrac12$.
:::

::: pitfall pit:ftc-unbounded
Il calcolo
$$ \int_{-1}^{1} \frac{dx}{x^2} = \Big[ -\frac1x \Big]_{-1}^{1} = -1 - 1 = -2 $$
è sbagliato. L'integranda è positiva, quindi un valore negativo è impossibile per la proprietà del confronto (@thm:integral-properties). La funzione $1/x^2$ non è definita in 0 ed non è limitata vicino a 0, quindi non è integrabile su $[-1, 1]$, e $-1/x$ non è una primitiva su $[-1, 1]$. Prima di usare la seconda forma, controlla che $G$ sia derivabile sull'intero intervallo chiuso. Il Capitolo 12 dà un significato all'integrale come integrale improprio, e mostra che esso è infinito.
:::

La seconda forma non richiede una derivata continua. Il Capitolo 7 ha studiato la funzione $G(x) = x^2 \sin(1/x)$ per $x \ne 0$ con $G(0) = 0$ (@exr:der-x2-sin). La sua derivata è
$$ G'(x) = 2x \sin(1/x) - \cos(1/x) \quad (x \ne 0) , \qquad G'(0) = 0 , $$
dove $\sin$ e $\cos$ sono le funzioni del Capitolo 16. Su $[-1, 1]$ la derivata è limitata in modulo da 3 ed è continua tranne che in 0, quindi è integrabile (@exr:ri-finitely-many-discontinuities). La seconda forma dà $\int_{-1}^1 G' = G(1) - G(-1) = 2 \sin 1$. La prima forma non fornisce informazioni in 0, poiché lì $G'$ non è continua.

::: remark rem:ftc-hypotheses
L'ipotesi che $G'$ sia integrabile non si può eliminare. Una derivata può non essere limitata su un intervallo chiuso (@exr:ftc-needs-integrable), e allora non è integrabile. Volterra trovò nel 1881 una funzione $G$ la cui derivata su $[0, 1]$ è limitata ma non integrabile (@exr:ftc-volterra). Per una tale $G$ il primo membro dell'@eq:ftc-second non ha significato nel senso del Capitolo 10. L'integrale di Lebesgue nel volume sulla misura e l'integrazione elimina il secondo problema ma non il primo.
:::

::: check chk:ftc-second
1. Calcola $\int_0^2 (3x^2 - 4x + 1) \, dx$ e $\int_1^9 \frac{dx}{\sqrt{x}}$.
2. Trova tutte le primitive di $f(x) = 2x$ su $\mathbb{R}$, e quella con $G(1) = 5$.
3. Perché non puoi usare la seconda forma per $\int_{-1}^1 x^{-1/3} \, dx$ con la primitiva $\tfrac32 x^{2/3}$?
:::
