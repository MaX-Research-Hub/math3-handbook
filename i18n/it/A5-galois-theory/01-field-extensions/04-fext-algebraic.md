---
title: Elementi algebrici e trascendenti
source: content/A5-galois-theory/01-field-extensions/04-fext-algebraic.md
source_hash: "86b854c4"
translator: agent
reviewed_by: ""
---

Il numero $\sqrt[3]{2}$ è una radice di $x^3 - 2$, e il campo $\mathbb{Q}(\sqrt[3]{2})$ ha la base $1, \sqrt[3]{2}, \sqrt[3]{4}$ di tre elementi. Il numero $\pi$ non è radice di alcun polinomio non nullo a coefficienti razionali, e $\mathbb{Q}(\pi)$ ha grado infinito. Questa sezione mostra che questi sono gli unici due casi e che nel primo caso un polinomio controlla l'intero campo.

## L'applicazione di valutazione

Sia $L/K$ un'estensione e $\alpha \in L$. L'applicazione di valutazione
$$ \operatorname{ev}_\alpha \colon K[x] \to L, \qquad f \mapsto f(\alpha), $$
è un omomorfismo di anelli e la sua immagine è l'anello $K[\alpha]$ della @sec:fext-adjoin. Il suo kernel è l'ideale dei polinomi che si annullano in $\alpha$. L'anello $K[x]$ è un dominio a ideali principali (@cor:ufd-polynomial-field), quindi il kernel è $(0)$ oppure $(m)$ per un polinomio $m$ di grado almeno 1, che possiamo assumere monico. La @fig:fext-evaluation mostra l'applicazione.

::: figure fig:fext-evaluation {fig=a5-fext-evaluation width=0.9}
L'applicazione di valutazione $f \mapsto f(\alpha)$ da $K[x]$ a $L$ per un $\alpha$ algebrico. I polinomi che si annullano in $\alpha$ formano l'ideale $(m)$, evidenziato a sinistra. Ogni classe $f + (m)$ va a un elemento dell'immagine $K(\alpha)$ a destra, quindi $K[x]/(m) \cong K(\alpha)$.
:::

::: definition def:fext-algebraic (Elementi algebrici e trascendenti)
Sia $L/K$ un'estensione e $\alpha \in L$. Allora $\alpha$ è **algebrico** su $K$ quando $f(\alpha) = 0$ per un certo $f \in K[x]$ non nullo, e **trascendente** su $K$ altrimenti.
:::

::: lean def:fext-algebraic
:::

::: definition def:fext-minimal-polynomial (Polinomio minimo di un elemento)
Sia $\alpha$ algebrico su $K$. Il **polinomio minimo di un elemento** $\alpha$ su $K$ è il polinomio monico $m_\alpha$ che genera il kernel di $\operatorname{ev}_\alpha$. Quando il campo conta scriviamo $m_{\alpha, K}$. Il **grado di un elemento algebrico** $\alpha$ su $K$ è $\deg m_\alpha$.
:::

::: lean def:fext-minimal-polynomial
:::

Quindi $m_\alpha(\alpha) = 0$, e ogni $f \in K[x]$ con $f(\alpha) = 0$ è un multiplo di $m_\alpha$. Le parole «algebrico» e «trascendente» si riferiscono sempre a un campo. I numeri complessi che sono algebrici su $\mathbb{Q}$ sono i [[algebraic-number|numeri algebrici]] dei volumi scolastici. Ogni $\alpha \in K$ è algebrico su $K$, con $m_\alpha = x - \alpha$, e $\pi$ è algebrico su $\mathbb{R}$, benché sia trascendente su $\mathbb{Q}$.

::: proposition prop:fext-minpoly-unique (Riconoscere il polinomio minimo)
Sia $\alpha$ algebrico su $K$.

1. $m_\alpha$ è irriducibile su $K$.
2. Se $f \in K[x]$ è monico, irriducibile e $f(\alpha) = 0$, allora $f = m_\alpha$.
3. $m_\alpha$ è il polinomio monico di grado minimo che ha $\alpha$ come radice.
:::

::: proof
1. Supponi che $m_\alpha = gh$ con $g$ e $h$ di grado minore. Allora $g(\alpha)h(\alpha) = 0$ nel campo $L$, quindi $g(\alpha) = 0$ oppure $h(\alpha) = 0$. Allora $m_\alpha$ divide $g$ o $h$, che hanno grado minore e non sono nulli, il che è impossibile.
2. $f$ appartiene al kernel, quindi $m_\alpha$ divide $f$. Poiché $f$ è irriducibile e $m_\alpha$ non è costante, $f = c\,m_\alpha$ con $c \in K$, e $c = 1$ poiché entrambi sono monici.
3. Ogni polinomio non nullo che ha $\alpha$ come radice è un multiplo di $m_\alpha$, quindi ha grado almeno $\deg m_\alpha$.
:::

::: lean prop:fext-minpoly-unique
:::

Il punto 2 è il modo abituale di trovare un polinomio minimo: indovina un polinomio monico che ha $\alpha$ come radice e dimostra che è irriducibile.

::: example ex:fext-cbrt2-degree (La radice cubica di 2)
Il polinomio $x^3 - 2$ è irriducibile su $\mathbb{Q}$ per il criterio di Eisenstein con $p = 2$ (@thm:irrt-eisenstein). È monico e ha $\sqrt[3]{2}$ come radice, quindi è il polinomio minimo di $\sqrt[3]{2}$ su $\mathbb{Q}$, e $\sqrt[3]{2}$ ha grado 3. Allo stesso modo $x^n - 2$ è irriducibile per ogni $n \geq 1$, quindi $\sqrt[n]{2}$ ha grado $n$ su $\mathbb{Q}$.
:::

::: example ex:fext-minpoly-examples (Altri polinomi minimi)
1. Il polinomio minimo di $i$ su $\mathbb{Q}$ è $x^2 + 1$, e su $\mathbb{C}$ è $x - i$. Lo stesso elemento ha polinomi minimi diversi su campi diversi.
2. Il polinomio minimo di $\omega = e^{2\pi i/3}$ su $\mathbb{Q}$ è $x^2 + x + 1$: ha $\omega$ come radice e non ha radici razionali, quindi è irriducibile, poiché ha grado 2.
3. Il polinomio minimo di $\sqrt 2 + \sqrt 3$ su $\mathbb{Q}$ è $x^4 - 10x^2 + 1$. Elevando al quadrato $\theta - \sqrt 2 = \sqrt 3$ si ottiene $\theta^2 - 2\sqrt 2\theta - 1 = 0$, ed elevando al quadrato $\theta^2 - 1 = 2\sqrt 2\theta$ si ottiene $\theta^4 - 10\theta^2 + 1 = 0$. L'@exr:fext-sqrt23-minpoly dimostra che questo polinomio è irriducibile.
4. La classe $\alpha$ di $x$ in $\mathbb{F}_4$ ha polinomio minimo $x^2 + x + 1$ su $\mathbb{F}_2$.
:::

## La struttura di K(α)

::: theorem thm:fext-simple-structure (La struttura di un'estensione algebrica semplice)
Sia $L/K$ un'estensione e sia $\alpha \in L$ algebrico su $K$ con polinomio minimo $m$ di grado $n$. Allora:

1. $K[\alpha] = K(\alpha)$;
2. l'applicazione $K[x]/(m) \to K(\alpha)$, $f + (m) \mapsto f(\alpha)$, è un isomorfismo di campi;
3. gli elementi $1, \alpha, \dots, \alpha^{n-1}$ formano una base di $K(\alpha)$ su $K$.
:::

::: proof
L'applicazione $\operatorname{ev}_\alpha$ ha kernel $(m)$ e immagine $K[\alpha]$. Per il primo teorema di isomorfismo per gli anelli (@thm:rquo-first-isomorphism) induce un isomorfismo $K[x]/(m) \to K[\alpha]$. Il polinomio $m$ è irriducibile per la @prop:fext-minpoly-unique, quindi $K[x]/(m)$ è un campo (@prop:rquo-irreducible-maximal). Dunque $K[\alpha]$ è un campo. Contiene $K$ e $\alpha$, ed è contenuto in ogni sottocampo che contiene $K$ e $\alpha$, quindi $K[\alpha] = K(\alpha)$. Questo dimostra i punti 1 e 2. Il punto 3 segue dalla base $1, x, \dots, x^{n-1}$ di $K[x]/(m)$ (@thm:rquo-adjoin-root), che l'isomorfismo manda in $1, \alpha, \dots, \alpha^{n-1}$.
:::

::: lean thm:fext-simple-structure
:::

::: theorem thm:fext-degree-minpoly (Il grado di K(α))
Sia $L/K$ un'estensione e $\alpha \in L$.

1. Se $\alpha$ è algebrico su $K$, allora $[K(\alpha) : K] = \deg m_\alpha$.
2. $\alpha$ è algebrico su $K$ esattamente quando $[K(\alpha) : K]$ è finito.
:::

::: proof
1. È il punto 3 del @thm:fext-simple-structure.
2. Se $\alpha$ è algebrico, allora il grado è finito per il punto 1. Se $[K(\alpha) : K] = n$ è finito, allora gli $n + 1$ elementi $1, \alpha, \dots, \alpha^n$ sono linearmente dipendenti su $K$. Una dipendenza $c_0 + c_1\alpha + \dots + c_n\alpha^n = 0$ con qualche $c_i \neq 0$ è un polinomio non nullo che ha $\alpha$ come radice.
:::

::: lean thm:fext-degree-minpoly
:::

Quindi il grado dell'elemento $\alpha$ e il grado dell'estensione $K(\alpha)/K$ sono lo stesso numero. Lo stesso teorema dice anche che due radici dello stesso polinomio irriducibile generano campi isomorfi. Per esempio $\mathbb{Q}(\sqrt[3]{2})$ e $\mathbb{Q}(\omega\sqrt[3]{2})$ sono entrambi isomorfi a $\mathbb{Q}[x]/(x^3 - 2)$, benché il primo sia contenuto in $\mathbb{R}$ e il secondo no. Il Capitolo 2 studia questi isomorfismi.

## Elementi trascendenti

::: proposition prop:fext-transcendental (Aggiungere un elemento trascendente)
Sia $t \in L$ trascendente su $K$. Allora $K[t] \cong K[x]$, e $K(t)$ è isomorfo al campo $K(x)$ delle funzioni razionali, tramite l'applicazione $f(x)/g(x) \mapsto f(t)/g(t)$. In particolare $[K(t) : K] = \infty$.
:::

::: proof
Il kernel di $\operatorname{ev}_t$ è $(0)$, quindi $\operatorname{ev}_t$ è un isomorfismo da $K[x]$ a $K[t]$. Per $g \neq 0$ si ha $g(t) \neq 0$, quindi $f/g \mapsto f(t)/g(t)$ è definita su $K(x)$. È ben definita: se $f/g = f'/g'$, allora $fg' = f'g$, quindi $f(t)g'(t) = f'(t)g(t)$. È un omomorfismo di campi, quindi è iniettivo per la @prop:fext-hom-injective. La sua immagine è $K(t)$ per la @prop:fext-adjoin-quotients.
:::

::: lean prop:fext-transcendental
:::

Hermite dimostrò nel 1873 che $e$ è trascendente su $\mathbb{Q}$ [@hermite1873], e Lindemann dimostrò lo stesso per $\pi$ nel 1882 [@lindemann1882]. Le loro dimostrazioni usano l'analisi ed vanno oltre questo capitolo. Il Capitolo 11 dimostra che il numero $\sum_{k \geq 1} 10^{-k!}$ è trascendente, e che quasi tutti i numeri reali lo sono, nel senso che quelli algebrici formano un insieme numerabile.

::: pitfall pit:fext-root-not-minpoly (Un polinomio che ha una data radice non è sempre il polinomio minimo)
Il numero $\alpha = 1 + i$ è una radice del polinomio monico $x^4 + 4$, ma $\alpha$ ha grado 2 su $\mathbb{Q}$, non 4. Il polinomio si scompone in $x^4 + 4 = (x^2 - 2x + 2)(x^2 + 2x + 2)$, e $m_\alpha = x^2 - 2x + 2$. Prima di dire che un polinomio è il polinomio minimo, dimostra che è irriducibile.
:::

::: check chk:fext-algebraic
1. Trova il polinomio minimo di $\sqrt 5$ su $\mathbb{Q}$ e su $\mathbb{Q}(\sqrt 5)$.
2. Qual è il grado di $\sqrt[5]{3}$ su $\mathbb{Q}$?
3. $\sqrt 2$ è algebrico su $\mathbb{Q}(\pi)$? $\pi$ è algebrico su $\mathbb{Q}(\pi^2)$?
4. Dai una base di $\mathbb{Q}(\sqrt[4]{2})$ su $\mathbb{Q}$.
:::
