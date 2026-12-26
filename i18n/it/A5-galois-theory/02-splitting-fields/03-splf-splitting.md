---
title: Campi di spezzamento
source: content/A5-galois-theory/02-splitting-fields/03-splf-splitting.md
source_hash: "9038dc60"
translator: agent
reviewed_by: ""
---

Il campo del @thm:splf-existence contiene tutte le radici di $f$ e nulla più di ciò che le radici impongono. I campi di questo tipo hanno un nome.

::: definition def:splf-splitting-field (Campo di spezzamento)
Sia $f \in K[x]$ di grado $n \geq 1$. Un'estensione $L/K$ è un **campo di spezzamento** di $f$ su $K$ quando $f$ si spezza su $L$ come $c(x - \alpha_1) \cdots (x - \alpha_n)$ e $L = K(\alpha_1, \dots, \alpha_n)$.
:::

::: lean def:splf-splitting-field
:::

Quindi il @thm:splf-existence dice che ogni $f$ ha un campo di spezzamento. Quando $f$ si spezza già su un campo grande $M \supseteq K$, le sue radici $\alpha_1, \dots, \alpha_n$ appartengono a $M$, e $K(\alpha_1, \dots, \alpha_n) \subseteq M$ è un campo di spezzamento. Per $K = \mathbb{Q}$ prendiamo sempre $M = \mathbb{C}$, dove ogni polinomio si spezza per il teorema fondamentale dell'algebra. Un campo di spezzamento $L$ è anche il più piccolo campo su cui $f$ si spezza: se $f$ si spezza su $E$ con $K \subseteq E \subseteq L$, allora $E$ contiene tutte le radici, quindi $E = L$.

::: proposition prop:splf-degree-bound (Il grado di un campo di spezzamento)
Sia $L$ un campo di spezzamento di $f \in K[x]$ di grado $n$. Allora $L/K$ è finita e $[L : K] \le n!$. Se $f$ ha un fattore irriducibile di grado $d$, allora $d$ divide $[L : K]$.
:::

::: proof
La limitazione è la seconda parte del @thm:splf-existence. Se $p$ è un fattore irriducibile di grado $d$, allora $p$ ha una radice $\alpha$ in $L$, poiché $p$ si spezza su $L$ per la @prop:splf-split-factors. Il polinomio minimo di $\alpha$ è $p$ diviso per il suo coefficiente direttore, quindi $[K(\alpha) : K] = d$, e $d$ divide $[L : K]$ per il @cor:fext-degree-divides.
:::

::: lean prop:splf-degree-bound
:::

Un'estensione $L/K$ è un'**estensione algebrica** quando ogni elemento di $L$ è algebrico su $K$. Un'estensione finita è algebrica (@thm:fext-finite-algebraic). Quindi un campo di spezzamento è un'estensione algebrica di grado finito. Il campo $\overline{\mathbb{Q}}$ dei numeri algebrici è algebrico su $\mathbb{Q}$ e non è finito.

## Sei campi di spezzamento su Q

Gli esempi seguenti tornano in tutto il volume. La @fig:splf-degrees mostra i loro gradi accanto alla limitazione $n!$.

::: figure fig:splf-degrees {fig=a5-splf-degrees width=0.95}
I gradi su $\mathbb{Q}$ dei campi di spezzamento di sei polinomi, come barre, con la limitazione $n!$ della @prop:splf-degree-bound indicata da un segno su ogni barra. Solo $x^2 - 2$ e $x^3 - 2$ la raggiungono.
:::

::: example ex:splf-six (Sei campi di spezzamento)
1. $x^2 - 2$ ha le radici $\pm\sqrt 2$, e il suo campo di spezzamento è $\mathbb{Q}(\sqrt 2)$, di grado 2.
2. $x^3 - 2$ ha le radici $\theta, \omega\theta, \omega^2\theta$ con $\theta = \sqrt[3]{2}$. Il suo campo di spezzamento è $\mathbb{Q}(\theta, \omega\theta, \omega^2\theta) = \mathbb{Q}(\theta, \omega)$, di grado 6 (@ex:fext-cbrt2-omega).
3. $x^4 - 2$ ha le radici $\pm\delta$ e $\pm i\delta$ con $\delta = \sqrt[4]{2}$. Il suo campo di spezzamento contiene $\delta$ e $i = i\delta/\delta$, quindi è $\mathbb{Q}(\delta, i)$. L'@exr:splf-x4-minus-2 mostra che il suo grado è 8.
4. Sia $p$ un primo e $\zeta = e^{2\pi i/p}$. Le radici di $x^p - 1$ sono le potenze $1, \zeta, \dots, \zeta^{p-1}$, quindi il campo di spezzamento è $\mathbb{Q}(\zeta)$. Poiché $x^p - 1 = (x - 1)\Phi_p$ con $\Phi_p = x^{p-1} + \dots + x + 1$ irriducibile (@prop:irrt-cyclotomic-prime), il suo grado è $p - 1$.
5. $x^4 + 1$: vedi l'@ex:splf-x4-plus-1. Il suo campo di spezzamento è $\mathbb{Q}(i, \sqrt 2)$, di grado 4.
6. $x^3 - 3x + 1$: vedi l'@ex:splf-cubic-one-root. Il suo campo di spezzamento ha grado 3.
:::

Le radici di $x^4 - 2$ formano un quadrato nel piano (@fig:splf-x4-minus-2-roots). Il suo campo di spezzamento è generato da una radice reale $\delta$ e dal quarto di giro $i$ che porta un vertice al successivo.

::: figure fig:splf-x4-minus-2-roots {fig=a5-splf-x4-minus-2-roots width=0.55}
Le quattro radici $\pm\delta$ e $\pm i\delta$ di $x^4 - 2$, con $\delta = \sqrt[4]{2}$, ai vertici di un quadrato sulla circonferenza di raggio $\delta$. Due vertici appartengono a $\mathbb{R}$. La moltiplicazione per $i$ ruota il quadrato di un quarto di giro e porta ogni radice alla successiva.
:::

## Radici dell'unità di ordine 8

Sia $\zeta = e^{2\pi i/8} = (1 + i)/\sqrt 2$. Allora $\zeta^4 = e^{\pi i} = -1$, quindi $\zeta$ è una radice di $x^4 + 1$. Le quattro radici sono le potenze dispari $\zeta, \zeta^3, \zeta^5, \zeta^7$, i vertici di un quadrato sulla circonferenza goniometrica (@fig:splf-x4-plus-1).

::: figure fig:splf-x4-plus-1 {fig=a5-splf-x4-plus-1 width=0.9}
A sinistra: le radici $\zeta, \zeta^3, \zeta^5, \zeta^7$ di $x^4 + 1$ sulla circonferenza goniometrica, con $\zeta = e^{2\pi i/8}$, e le potenze pari $\pm 1, \pm i$ come punti vuoti. A destra: il campo $\mathbb{Q}(\zeta) = \mathbb{Q}(i, \sqrt 2)$ e i suoi tre sottocampi di grado 2, ciascuno con un suo generatore scritto tramite $\zeta$.
:::

::: example ex:splf-x4-plus-1 (Il campo di spezzamento di x⁴ + 1)
Il campo di spezzamento è $\mathbb{Q}(\zeta)$, poiché le altre radici sono potenze di $\zeta$. Mostriamo che $\mathbb{Q}(\zeta) = \mathbb{Q}(i, \sqrt 2)$. Intanto $\zeta^2 = i$, e $\zeta + \zeta^7 = \zeta + \overline{\zeta} = 2\cos(\pi/4) = \sqrt 2$, poiché $\zeta^7 = \zeta^{-1} = \overline\zeta$. Quindi $i$ e $\sqrt 2$ appartengono a $\mathbb{Q}(\zeta)$. Viceversa $\zeta = (1 + i)/\sqrt 2$ appartiene a $\mathbb{Q}(i, \sqrt 2)$. Il campo $\mathbb{Q}(i, \sqrt 2)$ ha grado 4, poiché $\mathbb{Q}(\sqrt 2) \subset \mathbb{R}$ non contiene $i$. Quindi $x^4 + 1$ è il polinomio minimo di $\zeta$, ed è irriducibile su $\mathbb{Q}$. I tre sottocampi di grado 2 sono $\mathbb{Q}(i)$, $\mathbb{Q}(\sqrt 2)$ e $\mathbb{Q}(i\sqrt 2)$, con $i\sqrt 2 = \zeta + \zeta^3$.
:::

## Un polinomio di terzo grado con tre radici reali

::: example ex:splf-cubic-one-root (Un polinomio di terzo grado le cui radici sono polinomi in una radice)
Sia $f = x^3 - 3x + 1$. Non ha radici razionali, poiché $f(1) = -1$ e $f(-1) = 3$, quindi è irriducibile su $\mathbb{Q}$. Poniamo $x = 2\cos\phi$. L'identità $\cos 3\phi = 4\cos^3\phi - 3\cos\phi$ dà
$$ f(2\cos\phi) = 2\cos 3\phi + 1 , $$
che si annulla quando $\cos 3\phi = -1/2$. Quindi le radici sono
$$ r_1 = 2\cos\tfrac{2\pi}{9}, \qquad r_2 = 2\cos\tfrac{4\pi}{9}, \qquad r_4 = 2\cos\tfrac{8\pi}{9} , $$
circa $1.532$, $0.347$ e $-1.879$. Ora $(2\cos\phi)^2 - 2 = 2\cos 2\phi$. Quindi $r_1^2 - 2 = r_2$, $r_2^2 - 2 = r_4$, e $r_4^2 - 2 = 2\cos\frac{16\pi}{9} = r_1$. Ogni radice è un polinomio in ciascuna delle altre radici, quindi il campo di spezzamento è $\mathbb{Q}(r_1)$, di grado 3, metà di $3! = 6$.
:::

La differenza tra $x^3 - 2$ e $x^3 - 3x + 1$ non è il numero di radici reali. Il Capitolo 10 mostra che è il discriminante: $-108$ per $x^3 - 2$ e $81 = 9^2$ per $x^3 - 3x + 1$, un quadrato.

::: check chk:splf-splitting
1. Trova il campo di spezzamento su $\mathbb{Q}$ di $x^4 - 5x^2 + 6$ e il suo grado.
2. Qual è il campo di spezzamento di $x^3 - 1$ su $\mathbb{Q}$? Di $x^4 - 1$?
3. $\mathbb{R}$ è un'estensione algebrica di $\mathbb{Q}$? $\mathbb{C}$ è un'estensione algebrica di $\mathbb{R}$?
4. Verifica numericamente che $1.532^2 - 2 \approx 0.347$.
:::
