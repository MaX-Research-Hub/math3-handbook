---
title: Seno e coseno
source: content/N1-calculus/16-elementary-functions/05-elem-sin-cos.md
source_hash: "80a08709"
translator: agent
reviewed_by: ""
---

A scuola $\sin x$ è un rapporto tra due lati di un triangolo rettangolo con un angolo $x$, e l'angolo è misurato dalla lunghezza di un arco della circonferenza goniometrica. Ogni passo usa la geometria che questo libro non ha ancora costruito: la lunghezza di una curva richiede gli integrali del Capitolo 10 applicati alle curve, che arrivano in N2. Quindi definiamo seno e coseno come abbiamo definito $\exp$, con le serie, deduciamo le loro regole dalle serie e incontriamo la circonferenza alla fine, nella Sezione 6.

::: definition def:sin (Seno)
Il **seno** è la funzione $\sin : \mathbb{R} \to \mathbb{R}$ data da
$$ \sin x = \sum_{k=0}^\infty \frac{(-1)^k x^{2k+1}}{(2k + 1)!} = x - \frac{x^3}{6} + \frac{x^5}{120} - \frac{x^7}{5040} + \cdots . $$ {#eq:elem-sin-series}
:::

::: definition def:cos (Coseno)
Il **coseno** è la funzione $\cos : \mathbb{R} \to \mathbb{R}$ data da
$$ \cos x = \sum_{k=0}^\infty \frac{(-1)^k x^{2k}}{(2k)!} = 1 - \frac{x^2}{2} + \frac{x^4}{24} - \frac{x^6}{720} + \cdots . $$ {#eq:elem-cos-series}
:::

Entrambe le serie convergono assolutamente per ogni $x$: i loro termini sono, a meno del segno, termini della serie di $\exp |x|$, quindi si applica il @thm:comparison-test. Il seno ha solo potenze dispari, quindi $\sin(-x) = -\sin x$; il coseno ha solo potenze pari, quindi $\cos(-x) = \cos x$. In $0$, $\sin 0 = 0$ e $\cos 0 = 1$. La serie di $\exp$ si spezza nei suoi termini pari e dispari e, con i segni alterni, questi danno le serie di $\cos$ e $\sin$. Con i numeri complessi, che questo volume non usa, si ottiene la formula di Eulero $e^{ix} = \cos x + i \sin x$; le note del capitolo ne dicono di più.

## Le derivate

::: theorem thm:sin-cos-derivatives (Derivate di seno e coseno)
$\sin$ e $\cos$ sono derivabili su $\mathbb{R}$, con
$$ \sin' = \cos , \qquad \cos' = -\sin . $$
:::

::: proof
Entrambe sono serie di potenze con raggio di convergenza infinito. Per il @thm:power-series-differentiable possiamo derivarle termine a termine. La derivata del termine $(-1)^k x^{2k+1}/(2k + 1)!$ è $(-1)^k x^{2k}/(2k)!$, il termine della serie del coseno. La derivata di $(-1)^k x^{2k}/(2k)!$ è 0 per $k = 0$, e per $k \ge 1$ è
$$ \frac{(-1)^k x^{2k-1}}{(2k - 1)!} = -\frac{(-1)^{k-1} x^{2(k-1)+1}}{(2(k - 1) + 1)!} , $$
che è meno il termine di indice $k - 1$ della serie del seno.
:::

::: lean thm:sin-cos-derivatives
:::

Quindi $\sin'' = -\sin$ e $\cos'' = -\cos$. Entrambe le funzioni risolvono l'equazione $y'' + y = 0$. Il Capitolo 17 dimostra che ogni soluzione di questa equazione è $a \cos + b \sin$, e che $\sin$ e $\cos$ sono le soluzioni con valori iniziali $y(0) = 0, y'(0) = 1$ e $y(0) = 1, y'(0) = 0$.

Vale la pena di imparare il metodo della prossima dimostrazione. Per mostrare che due espressioni sono uguali, si mostra che la loro differenza ha derivata nulla e si annulla in un punto.

::: proposition prop:sin-sq-add-cos-sq (Pitagora per seno e coseno)
Per ogni $x$ reale, $\sin^2 x + \cos^2 x = 1$. In particolare $|\sin x| \le 1$ e $|\cos x| \le 1$.
:::

::: proof
Sia $f = \sin^2 + \cos^2$. Per il @thm:sin-cos-derivatives e la regola del prodotto, $f' = 2 \sin \cos + 2 \cos \cdot (-\sin) = 0$. Per la @prop:zero-derivative-constant, $f$ è costante, e $f(0) = 0 + 1 = 1$.
:::

La disuguaglianza $|\sin x| \le 1$ non è affatto evidente dalle serie. Per $x = 10$ i termini crescono fino a $10^9/9! = 2756$ prima di decrescere, e si annullano dando $\sin 10 = -0.544$.

## Le formule di addizione

::: proposition prop:elem-addition (Formule di addizione)
Per ogni $x$ e $y$ reali,
$$ \sin(x + y) = \sin x \cos y + \cos x \sin y , \qquad \cos(x + y) = \cos x \cos y - \sin x \sin y . $$ {#eq:elem-addition}
:::

::: proof
Fissiamo $y$ e poniamo
$$ f(x) = \sin(x + y) - \sin x \cos y - \cos x \sin y , \qquad g(x) = \cos(x + y) - \cos x \cos y + \sin x \sin y . $$
Per il @thm:sin-cos-derivatives e la regola della catena, $f' = g$ e $g' = -f$. Quindi $(f^2 + g^2)' = 2 f g - 2 g f = 0$, e $f^2 + g^2$ è costante. In $x = 0$, $f(0) = \sin y - \sin y = 0$ e $g(0) = \cos y - \cos y = 0$. Quindi $f^2 + g^2 = 0$ ovunque, e $f = g = 0$.
:::

Con $y = x$ si ottengono le formule di duplicazione $\sin 2x = 2 \sin x \cos x$ e $\cos 2x = \cos^2 x - \sin^2 x = 1 - 2 \sin^2 x$. Con $-y$ al posto di $y$ si ottiene $\cos(x - y) = \cos x \cos y + \sin x \sin y$. L'@exr:elem-addition-series chiede una seconda dimostrazione dell'@eq:elem-addition direttamente dalle serie, con il prodotto di Cauchy, come per $\exp$.

## Calcolo con le serie

Per $|x| \le 2$ i termini di entrambe le serie decrescono in valore assoluto a partire dal secondo termine, perché il rapporto tra due termini consecutivi è al massimo $x^2/6 \le \tfrac23$. Quindi il @thm:alternating-series-test dice che il valore sta tra due somme parziali consecutive. Per esempio, per $0 \le x \le 2$,
$$ 1 - \frac{x^2}{2} \le \cos x \le 1 - \frac{x^2}{2} + \frac{x^4}{24} , \qquad x - \frac{x^3}{6} \le \sin x \le x . $$ {#eq:elem-sin-cos-bounds}
Queste stime sono gli strumenti della sezione successiva. Per $x = 1$ danno $0.5 \le \cos 1 \le 0.5417$; il valore esatto è $\cos 1 = 0.540302$. Più termini si aggiungono, più cifre si ottengono: le somme parziali di $\cos 1$ fino a $x^6$ e fino a $x^8$ sono $0.5402778$ e $0.5403026$.

::: check chk:elem-sin-cos
1. Calcola la derivata di $\sin^2 x$ e di $\cos(x^2)$.
2. Usa l'@eq:elem-sin-cos-bounds per trovare una stima dall'alto e una dal basso di $\sin \tfrac12$.
3. Dimostra $\cos 2x = 2 \cos^2 x - 1$ dall'@eq:elem-addition e dalla @prop:sin-sq-add-cos-sq.
:::
