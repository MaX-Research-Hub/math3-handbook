---
title: Dove sono le radici?
source: content/A5-galois-theory/02-splitting-fields/01-splf-roots.md
source_hash: "4712656c"
translator: agent
reviewed_by: ""
---

Un polinomio a coefficienti in un campo $K$ può non avere radici in $K$. Nel Capitolo 1 abbiamo aggiunto una radice alla volta. In questa sezione cerchiamo tutte le radici insieme, e cominciamo con tre piccoli polinomi.

1. Il polinomio $x^2 + 1$ non ha radici in $\mathbb{R}$, poiché un quadrato reale non è negativo. In $\mathbb{C} = \mathbb{R}(i)$ si scompone come $(x - i)(x + i)$.
2. Il polinomio $x^2 - 2$ non ha radici in $\mathbb{Q}$. In $\mathbb{Q}(\sqrt 2)$ si scompone come $(x - \sqrt 2)(x + \sqrt 2)$.
3. Il polinomio $x^2 + x + 1$ non ha radici in $\mathbb{F}_2$, poiché assume il valore 1 in 0 e in 1. In $\mathbb{F}_4 = \mathbb{F}_2(\alpha)$ con $\alpha^2 = \alpha + 1$ si scompone come $(x - \alpha)(x - \alpha - 1)$. Infatti $\alpha + (\alpha + 1) = 1$ e $\alpha(\alpha + 1) = \alpha^2 + \alpha = 1$, e questi sono i coefficienti, poiché $-1 = 1$ in $\mathbb{F}_2$.

In ogni caso una radice è bastata. Una volta che il campo contiene una radice di un polinomio monico di secondo grado, l'altra radice è il coefficiente di $x$ cambiato di segno, meno la prima radice. Quindi il campo contiene entrambe le radici.

::: definition def:splf-splits (Spezzamento di un polinomio)
Sia $L/K$ un'estensione e $f \in K[x]$ un polinomio di grado $n \geq 1$. Allora $f$ **si spezza** su $L$ quando
$$ f = c\,(x - \alpha_1)(x - \alpha_2) \cdots (x - \alpha_n) $$
con $c \in K$ e $\alpha_1, \dots, \alpha_n \in L$. Diciamo anche che $f$ è un polinomio spezzato su $L$.
:::

::: lean def:splf-splits
:::

Gli $\alpha_i$ non devono essere distinti, e $c$ è il coefficiente direttore di $f$. Se $f$ si spezza su $L$, allora $\alpha_1, \dots, \alpha_n$ sono tutte le sue radici in $L$, e in ogni campo più grande. Una radice $\beta$ in un campo più grande dà $c\prod(\beta - \alpha_i) = 0$, quindi $\beta$ è uno degli $\alpha_i$. Per il teorema del fattore (@prop:pring-factor-theorem), $f$ si spezza su $L$ esattamente quando ha $n$ radici in $L$ contate con molteplicità.

::: proposition prop:splf-split-factors (Spezzamento e fattori)
Sia $L/K$ un'estensione e $f = gh$ con $g, h \in K[x]$ di grado almeno 1. Allora $f$ si spezza su $L$ esattamente quando sia $g$ sia $h$ si spezzano su $L$.
:::

::: proof
Se $g$ e $h$ si spezzano, moltiplicando le loro scomposizioni si ottiene una scomposizione di $f$. Viceversa, supponi che $f$ si spezza come nella @def:splf-splits. L'anello $L[x]$ è un dominio a ideali principali, quindi ammette fattorizzazione unica (@thm:ufd-pid-ufd), e i fattori irriducibili di $f$ in $L[x]$ sono gli $x - \alpha_i$. Quindi ogni fattore di $f$ in $L[x]$, e in particolare $g$ e $h$, è una costante per un prodotto di alcuni di essi.
:::

::: lean prop:splf-split-factors
:::

## Le radici cubiche di 2

Ora prendi $f = x^3 - 2$ su $\mathbb{Q}$ e $\theta = \sqrt[3]{2}$. In $\mathbb{Q}(\theta)$ il polinomio ha la radice $\theta$, e la divisione per $x - \theta$ dà
$$ x^3 - 2 = (x - \theta)(x^2 + \theta x + \theta^2) . $$
Il fattore di secondo grado ha discriminante $\theta^2 - 4\theta^2 = -3\theta^2 < 0$, quindi non ha radici reali. Il campo $\mathbb{Q}(\theta)$ è contenuto in $\mathbb{R}$, quindi $x^3 - 2$ non si spezza su $\mathbb{Q}(\theta)$. Le altre due radici sono $\omega\theta$ e $\omega^2\theta$, agli angoli del triangolo della @fig:splf-opening. Qui una radice non è bastata.

Partire da un'altra radice non cambia nulla. L'applicazione $\mathbb{Q}[x]/(x^3 - 2) \to \mathbb{Q}(\omega\theta)$ che manda la classe di $x$ in $\omega\theta$ è un isomorfismo (@thm:fext-simple-structure). Componila con l'inversa dell'applicazione analoga per $\theta$. Il risultato è un isomorfismo $\mathbb{Q}(\theta) \to \mathbb{Q}(\omega\theta)$ che manda $\theta$ in $\omega\theta$. Se $x^3 - 2$ si spezzasse su $\mathbb{Q}(\omega\theta)$, allora, tramite l'isomorfismo inverso, si spezzerebbe anche su $\mathbb{Q}(\theta)$. Quindi nessun campo di grado 3 su $\mathbb{Q}$ contiene tutte e tre le radici.

Un campo con tutte e tre le radici contiene $\theta$ e $\omega = \omega\theta/\theta$, quindi contiene $\mathbb{Q}(\theta, \omega)$. Quel campo ha grado 6 su $\mathbb{Q}$ (@ex:fext-cbrt2-omega). Quindi la risposta alla domanda iniziale è 6, il doppio del grado di una radice.

::: pitfall pit:splf-one-root (Una radice non dà tutte le radici)
Per un polinomio di secondo grado, una radice dà l'altra. Per un polinomio di terzo grado potrebbe non essere così: $\mathbb{Q}(\sqrt[3]{2})$ contiene una radice di $x^3 - 2$ e ne manca due. Per alcuni polinomi di terzo grado una radice basta. L'@ex:splf-cubic-one-root mostra che ogni radice di $x^3 - 3x + 1$ è un polinomio in un'altra qualsiasi.
:::

::: check chk:splf-roots
1. $x^2 + 1$ si spezza su $\mathbb{F}_2$? Su $\mathbb{F}_3$? Su $\mathbb{F}_5$?
2. Scomponi $x^4 - 4$ su $\mathbb{Q}$, su $\mathbb{Q}(\sqrt 2)$ e su $\mathbb{Q}(\sqrt 2, i)$. Su quali di questi campi si spezza?
3. Sia $f \in K[x]$ di grado 2 con una radice $\alpha \in L$. Scrivi l'altra radice in termini di $\alpha$ e dei coefficienti di $f$.
:::
