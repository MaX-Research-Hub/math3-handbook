---
title: Estensione di applicazioni al completamento
source: content/N3-real-analysis/03-complete-spaces/06-cmpl-extension.md
source_hash: "26ee8ea5"
translator: agent
reviewed_by: ""
---

Una funzione su un insieme denso ammette spesso un'unica estensione naturale allo spazio intero. La funzione $q \mapsto 2^q$ sui numeri razionali è definita tramite radici e potenze, e i suoi valori nei razionali vicini a $\sqrt 2$ suggeriscono un valore per $2^{\sqrt 2}$. Questa sezione mostra quando un'estensione di questo tipo esiste ed è unica. La condizione è la continuità uniforme.

Un'applicazione $f \colon A \to Y$ tra spazi metrici è [uniformemente continua]{.idx} quando per ogni $\varepsilon > 0$ esiste un $\delta > 0$ tale che $d_Y(f(a), f(a')) < \varepsilon$ per ogni $a, a' \in A$ con $d(a, a') < \delta$. Per le funzioni reali questa è la @def:uniformly-continuous, e il Capitolo 5 studia queste applicazioni in generale. Ogni immersione isometrica è uniformemente continua, con $\delta = \varepsilon$. Qui ci serve una sola proprietà: un'applicazione uniformemente continua trasforma successioni di Cauchy in successioni di Cauchy. Infatti, se $(a_n)$ è una successione di Cauchy e $\delta$ va bene per $\varepsilon$, allora $d(a_m, a_n) < \delta$ per $m$ e $n$ grandi, e quindi $d_Y(f(a_m), f(a_n)) < \varepsilon$.

::: theorem thm:cmpl-extension (Estensione di applicazioni uniformemente continue)
Sia $A$ un sottoinsieme denso di uno spazio metrico $X$, sia $Y$ uno spazio metrico completo e sia $f \colon A \to Y$ uniformemente continua. Esiste una e una sola applicazione uniformemente continua $g \colon X \to Y$ tale che $g(a) = f(a)$ per ogni $a \in A$. Per ogni $x \in X$ e per ogni successione $a_n \in A$ con $a_n \to x$,
$$ g(x) = \lim_{n \to \infty} f(a_n) . $$
:::

::: proof
Sia $x \in X$. Poiché $A$ è denso, il @thm:mtop-closure-limits fornisce una successione $a_n \in A$ con $a_n \to x$. Questa successione è di Cauchy per la @prop:cmpl-cauchy-bounded, quindi $(f(a_n))$ è una successione di Cauchy in $Y$ e ammette un limite poiché $Y$ è completo. Il limite non dipende dalla successione. Se inoltre $b_n \to x$ con $b_n \in A$, allora la successione intrecciata $a_1, b_1, a_2, b_2, \dots$ converge a $x$. Dunque la sua immagine tramite $f$ converge, e le sue due sottosuccessioni $(f(a_n))$ e $(f(b_n))$ hanno lo stesso limite. Poniamo $g(x)$ uguale a tale limite. Per $x \in A$ la successione costante dà $g(x) = f(x)$.

L'applicazione $g$ è uniformemente continua. Sia $\varepsilon > 0$ e sia $\delta$ un valore che va bene per $\varepsilon$ e per $f$. Se $d(x, x') < \delta$, scegliamo $a_n \to x$ e $a'_n \to x'$ in $A$. Allora $d(a_n, a'_n) \to d(x, x') < \delta$, quindi $d(a_n, a'_n) < \delta$ per $n$ grande, e allora $d_Y(f(a_n), f(a'_n)) < \varepsilon$. Passando al limite si ha $d_Y(g(x), g(x')) \le \varepsilon$. Dunque $\delta$ va bene per $2\varepsilon$ rispetto a $g$.

Per l'unicità, sia $h \colon X \to Y$ uniformemente continua con $h = f$ su $A$. Se $a_n \to x$ con $a_n \in A$, allora $d(a_n, x) < \delta$ per $n$ grande implica $d_Y(h(a_n), h(x)) < \varepsilon$, quindi $h(a_n) \to h(x)$. Ma $h(a_n) = f(a_n) \to g(x)$. Dunque $h(x) = g(x)$.
:::

::: lean thm:cmpl-extension
:::

Nella dimostrazione di unicità si è usato solo che $h$ conserva i limiti delle successioni. L'estensione è quindi unica anche tra le applicazioni continue del Capitolo 5. Il teorema non vale senza la continuità uniforme, come mostra l'esempio seguente.

::: example ex:cmpl-no-extension (Applicazioni continue senza estensione)
1. Su $A = \mathbb{Q}$, sottoinsieme denso di $\mathbb{R}$, poniamo $f(q) = 0$ per $q < \sqrt 2$ e $f(q) = 1$ per $q > \sqrt 2$. Attorno a ogni numero razionale c'è un intervallo su cui $f$ è costante, quindi $f$ conserva i limiti delle successioni in $\mathbb{Q}$. Ma le immagini tramite $f$ delle approssimazioni di $\sqrt 2$ per difetto e per eccesso hanno limiti $0$ e $1$, quindi nessuna estensione conserva i limiti in $\sqrt 2$.
2. Su $A = (0, 1]$, denso in $[0, 1]$, la funzione $f(x) = 1/x$ è continua e non ammette estensione a valori reali su $[0, 1]$ che conservi i limiti, poiché $f(1/n) = n$ non ha limite.
:::

## Le potenze di 2

Il teorema di estensione definisce le potenze con esponente reale. Per un numero razionale $q = k/m$ con $m \ge 1$, poniamo $2^q$ uguale all'$m$-esima radice positiva di $2^k$ (@thm:reals-nth-root). Il valore non dipende dal modo in cui si scrive $q$ come frazione, e le regole $2^{q + r} = 2^q 2^r$ e $2^q < 2^r$ per $q < r$ valgono per esponenti razionali.

::: example ex:cmpl-power-extension (Estensione di $2^q$ agli esponenti reali)
Sul sottoinsieme denso $A = \mathbb{Q} \cap [0, 1]$ di $[0, 1]$, l'applicazione $q \mapsto 2^q$ è uniformemente continua. Intanto, $2^{1/n} \le 1 + \tfrac1n$, poiché $(1 + \tfrac1n)^n \ge 1 + n \cdot \tfrac1n = 2$ per il teorema binomiale. Ora siano $p < q$ numeri razionali in $[0, 1]$ con $q - p < \tfrac1n$. Allora
$$ 0 < 2^q - 2^p = 2^p (2^{q - p} - 1) < 2 \big(2^{1/n} - 1\big) \le \tfrac2n . $$
Dunque $\delta = \tfrac1n$ va bene per $\varepsilon = \tfrac2n$. Per il @thm:cmpl-extension esiste una e una sola funzione uniformemente continua su $[0, 1]$ che coincide con $2^q$ nei punti razionali, come nella @fig:cmpl-extension. Il suo valore in $x$ è il limite di $2^{a_n}$ per ogni razionale $a_n \to x$.
:::

::: figure fig:cmpl-extension {fig=n3-cmpl-extension width=0.45}
I valori $2^q$ nei numeri razionali $q$ di $[0, 1]$ con denominatore al più $12$, disegnati come punti. Stanno su un'unica curva, il grafico dell'estensione $2^x$, che colma le lacune tra loro.
:::

Lo stesso ragionamento funziona su ogni intervallo limitato e fornisce $2^x$ per ogni reale $x$. N1 definisce invece $2^x = \exp(x \ln 2)$ (@def:real-power). La funzione $\exp(x \ln 2)$ coincide con $2^q$ nei punti razionali ed è uniformemente continua su $[0, 1]$, quindi per la parte di unicità del teorema le due definizioni coincidono.

## Unicità del completamento

Ora dimostriamo il punto 2 del @thm:cmpl-completion-exists. Sia $(Y, j)$ un completamento di $X$. L'applicazione $f = j \circ \iota^{-1}$ è definita sul sottoinsieme denso $\iota(X)$ di $\widehat{X}$ e assume valori nello spazio completo $Y$. È un'immersione isometrica, quindi è uniformemente continua. Per il @thm:cmpl-extension si estende a un'applicazione $\varphi \colon \widehat{X} \to Y$ con $\varphi \circ \iota = j$, ed $\varphi$ è unica. L'applicazione $\varphi$ è un'immersione isometrica: per $\xi, \eta \in \widehat{X}$ scegliamo $\iota(x_n) \to \xi$ e $\iota(y_n) \to \eta$. Allora
$$ d_Y(\varphi(\xi), \varphi(\eta)) = \lim d_Y(j(x_n), j(y_n)) = \lim d(x_n, y_n) = \lim \widehat{d}(\iota(x_n), \iota(y_n)) = \widehat{d}(\xi, \eta) . $$
La sua immagine $\varphi(\widehat{X})$ è isometrica a $\widehat{X}$, quindi è completa, ed è chiusa in $Y$ per il @thm:cmpl-closed-subspace. Contiene l'insieme denso $j(X)$, quindi contiene la chiusura di $j(X)$, che è $Y$. Dunque $\varphi$ è suriettiva, ed è un'isometria.

::: check chk:cmpl-extension
1. La funzione $f(q) = q^2$ su $\mathbb{Q}$ si estende a una funzione uniformemente continua su $\mathbb{R}$? Si estende su $\mathbb{Q} \cap [0, 1]$?
2. Dimostra che $f(x) = \sin(1/x)$ su $(0, 1]$ non ammette estensione continua a $[0, 1]$.
3. Sia $f \colon A \to Y$ un'immersione isometrica di un sottoinsieme denso $A$ di $X$ in uno spazio completo $Y$. Dimostra che la sua estensione $g$ è un'immersione isometrica di $X$.
:::
