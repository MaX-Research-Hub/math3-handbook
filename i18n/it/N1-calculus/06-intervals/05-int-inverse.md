---
title: Funzioni monotone e loro inverse
source: content/N1-calculus/06-intervals/05-int-inverse.md
source_hash: "ab4c7e3b"
translator: agent
reviewed_by: ""
---

La radice quadrata annulla l'effetto del quadrato: per $x \ge 0$, $\sqrt{x^2} = x$ e $(\sqrt x)^2 = x$. Quindi $\sqrt{\phantom{x}}$ è l'inversa della funzione $x^2$ su $[0, \infty)$. Il Capitolo 1 ha dimostrato che esistono le radici $n$-esime (@thm:reals-nth-root), e il Capitolo 5 ha dimostrato che $\sqrt x$ è continua con un calcolo (@ex:cont-sqrt). Questa sezione dimostra i due fatti per tutti gli $n$ in una volta sola, a partire da due proprietà di $x^n$ su $[0, \infty)$: è continua ed è strettamente crescente.

::: definition def:strictly-monotone (Funzioni strettamente monotone)
Sia $f : D \to \mathbb{R}$. La funzione $f$ è **strettamente crescente** su $D$ quando $x < y$ implica $f(x) < f(y)$ per ogni $x, y \in D$, e **strettamente decrescente** quando $x < y$ implica $f(x) > f(y)$. È strettamente monotona quando è strettamente crescente o strettamente decrescente.
:::

Una funzione strettamente monotona è iniettiva: $x \ne y$ dà $f(x) \ne f(y)$. Essa ammette quindi un'inversa $f^{-1}$, definita sull'immagine $f(D)$ da $f^{-1}(v) = x$ quando $f(x) = v$. Sul grafico, l'inversa scambia le due coordinate: il punto $(a, f(a))$ del grafico di $f$ è il punto $(f(a), a)$ del grafico di $f^{-1}$. La @fig:int-inverse mostra questa simmetria rispetto alla retta $y = x$.

::: figure fig:int-inverse {fig=n1-monotone-inverse width=0.6}
La funzione $f(x) = x^2$ su $[0, 1.5]$ e la sua inversa $\sqrt x$ su $[0, 2.25]$. Il grafico dell'inversa è l'immagine simmetrica del grafico di $f$ rispetto alla retta tratteggiata $y = x$. Il punto $(a, f(a))$, con $a = 1.2$, va nel punto $(f(a), a)$.
:::

Per le funzioni continue su un intervallo vale anche il viceversa: una funzione iniettiva è strettamente monotona. Senza continuità non è più vero. La funzione su $[0, 2]$ con $f(x) = x$ per $x \le 1$ e $f(x) = 5 - x$ per $x > 1$ è iniettiva, poiché i valori su $(1, 2]$ stanno in $[3, 4)$, ma non è monotona.

::: proposition prop:int-injective-monotone (Le funzioni continue iniettive sono monotone)
Sia $f$ continua e iniettiva su un intervallo $I$. Allora $f$ è strettamente monotona su $I$.
:::

::: proof
Per prima cosa, per tre punti qualsiasi $x < y < z$ di $I$, il valore $f(y)$ sta strettamente tra $f(x)$ e $f(z)$. Supponiamo invece che $f(y)$ sia maggiore di entrambi. Prendiamo $w$ con $\max(f(x), f(z)) < w < f(y)$. Per il @thm:intermediate-value esiste un $s \in (x, y)$ con $f(s) = w$, e un $t \in (y, z)$ con $f(t) = w$. Allora $s < t$ e $f(s) = f(t)$, contro l'iniettività. Se $f(y)$ è minore di entrambi, il ragionamento è lo stesso.

Ora fissiamo $a < b$ in $I$; allora $f(a) \ne f(b)$. Se $f(a) > f(b)$, sostituiamo $f$ con $-f$, così che $f(a) < f(b)$. Per $x \in I$, il primo passo applicato ai tre punti nel loro ordine dà: se $x < a$, allora $f(x) < f(a)$; se $a < x < b$, allora $f(a) < f(x)$; se $x > b$, allora $f(x) > f(b) > f(a)$. Insieme a $f(b) > f(a)$ questo mostra: per $x \ne a$ in $I$, $f(x) < f(a)$ quando $x < a$, e $f(x) > f(a)$ quando $x > a$.

Sia $x < y$ in $I$. Se $x \le a \le y$, questo dà $f(x) \le f(a) \le f(y)$, con almeno una disuguaglianza stretta. Se $x < y < a$, il primo passo applicato a $x < y < a$ dice che $f(y)$ sta tra $f(x)$ e $f(a)$, e $f(x) < f(a)$, quindi $f(x) < f(y)$. Se $a < x < y$, dice che $f(x)$ sta tra $f(a)$ e $f(y)$, e $f(a) < f(y)$, quindi $f(x) < f(y)$. Quindi $f$ è strettamente crescente.
:::

::: lean prop:int-injective-monotone
:::

L'inversa di una funzione continua strettamente crescente su un intervallo è a sua volta continua. Un'immagine spiega perché: il grafico dell'inversa è un'immagine simmetrica, e l'immagine simmetrica di un grafico senza salti non ha salti. Un salto di $f^{-1}$ sarebbe un vuoto verticale nel suo grafico, quindi un vuoto orizzontale nel grafico di $f$, e per il @cor:int-image-interval l'immagine di $f$ non ha vuoti.

::: theorem thm:continuous-inverse (Continuità dell'inversa)
Sia $f$ continua e strettamente crescente su un intervallo $I$, e sia $J = f(I)$. Allora $J$ è un intervallo, e l'inversa $f^{-1} : J \to I$ è continua e strettamente crescente. Lo stesso vale con «decrescente» al posto di «crescente».
:::

::: proof
$J$ è un intervallo per il @cor:int-image-interval. Sia $g = f^{-1}$. Se $u < v$ in $J$ e $g(u) \ge g(v)$, allora $u = f(g(u)) \ge f(g(v)) = v$, perché $f$ è crescente; ciò è falso, quindi $g$ è strettamente crescente.

Sia $v \in J$, $c = g(v)$ e $\varepsilon > 0$. Supponiamo prima che $c$ non sia un estremo di $I$. Scegliamo $\eta$ con $0 < \eta \le \varepsilon$ e $c \pm \eta \in I$. Allora $f(c - \eta) < v < f(c + \eta)$. Sia $\delta$ il più piccolo tra $v - f(c - \eta)$ e $f(c + \eta) - v$. Per $u \in J$ con $|u - v| < \delta$ si ottiene $f(c - \eta) < u < f(c + \eta)$. Poiché $g$ è crescente, $c - \eta < g(u) < c + \eta$, quindi $|g(u) - g(v)| < \varepsilon$. Se $c$ è l'estremo sinistro di $I$, allora $v$ è l'estremo sinistro di $J$; usiamo solo $c + \eta$ e $\delta = f(c + \eta) - v$. L'estremo destro è analogo. Per una funzione decrescente $f$, applichiamo questo a $-f$.
:::

::: example ex:int-roots-inverse (Radici e logaritmi)
1. Sia $n \ge 1$. La funzione $x^n$ è continua e strettamente crescente su $[0, \infty)$. La sua immagine è $[0, \infty)$: per $y \ge 0$, poniamo $b = \max(1, y)$; allora $0^n \le y \le b \le b^n$, e il @thm:intermediate-value dà un $x \in [0, b]$ con $x^n = y$. Quindi la radice $n$-esima $\sqrt[n]{y}$ esiste, il che è una seconda dimostrazione del @thm:reals-nth-root, e per il @thm:continuous-inverse essa è continua su $[0, \infty)$.
2. Per $n$ dispari, $x^n$ è strettamente crescente su tutto $\mathbb{R}$, con immagine $\mathbb{R}$, quindi $\sqrt[n]{y}$ è definita e continua su $\mathbb{R}$. Per esempio $\sqrt[3]{-8} = -2$.
3. Con $\exp$ del Capitolo 16: $\exp$ è continua e strettamente crescente su $\mathbb{R}$, con immagine $(0, \infty)$. Quindi la sua inversa $\ln$ è continua su $(0, \infty)$. Allo stesso modo $\sin$ è strettamente crescente su $[-\pi/2, \pi/2]$, e la sua inversa $\arcsin$ è continua su $[-1, 1]$.
:::

Il teorema richiede un intervallo come dominio. Sia $D = [0, 1) \cup [2, 3]$, e sia $f(x) = x$ su $[0, 1)$ e $f(x) = x - 1$ su $[2, 3]$. Allora $f$ è continua e strettamente crescente su $D$, e la sua immagine è l'intervallo $[0, 2]$. L'inversa manda $v < 1$ in $v$ e $v \ge 1$ in $v + 1$, quindi in $v = 1$ salta da valori vicini a 1 al valore 2, e lì non è continua.

::: pitfall pit:int-inverse-notation
L'inversa $f^{-1}$ non è il reciproco $1/f$. Per $f(x) = x^3$ su $\mathbb{R}$, $f^{-1}(8) = 2$, mentre $1/f(8) = 1/512$. Inoltre, una funzione che non è iniettiva non ha inversa finché non si riduce il suo dominio: $x^2$ su $\mathbb{R}$ assume il valore 4 due volte, e $\sqrt{\phantom{x}}$ è l'inversa di $x^2$ solo su $[0, \infty)$.
:::

::: check chk:int-inverse
1. Dimostra che $f(x) = x^3 + x$ è strettamente crescente su $\mathbb{R}$, e trova la sua immagine. Perché $f^{-1}$ è continua?
2. Trova $f^{-1}(2)$ e $f^{-1}(10)$ per questa $f$.
3. Dai un esempio di funzione su $[0, 1]$ che sia strettamente crescente ma non continua. La sua immagine è un intervallo?
:::
