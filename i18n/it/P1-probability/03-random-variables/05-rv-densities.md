---
title: Densità
source: content/P1-probability/03-random-variables/05-rv-densities.md
source_hash: "9a3ca5ae"
translator: agent
reviewed_by: ""
---

Lancia un dardo su un bersaglio rotondo di raggio 1, in modo che il punto sia uniforme nel disco, e sia $R$ la sua distanza dal centro. Ogni singolo valore di $R$ ha probabilità 0, quindi una funzione di massa non serve a niente. Ma un intervallo breve ha una probabilità. Il dardo arriva a una distanza al più $r$ quando cade nel disco di raggio $r$, quindi $F_R(r) = \frac{\pi r^2}{\pi} = r^2$ per $0 \le r \le 1$. L'anello sottile tra i raggi $r$ e $r + h$ ha probabilità
$$ F_R(r + h) - F_R(r) = 2rh + h^2 \approx 2r \cdot h . $$
Quindi vicino a $r$ la probabilità è circa $2r$ per unità di lunghezza. La funzione $f(r) = 2r$ è una densità di probabilità, proprio come la massa per unità di lunghezza è la densità di un filo. Una probabilità è quindi un integrale della densità, come la massa del filo.

## Variabili aleatorie con una densità

::: definition def:density (Densità)
Una **densità** di una variabile aleatoria $X$ è una funzione $f : \mathbb{R} \to [0, \infty)$ integrabile secondo Riemann su ogni intervallo limitato, tale che
$$ F_X(x) = \int_{-\infty}^{x} f(t) \, dt \qquad \text{per ogni } x \in \mathbb{R} . $$
Scriviamo $f_X$ per una densità di $X$ e diciamo che $X$ ha una densità, o che $X$ è continua. Una densità è chiamata anche densità di probabilità.
:::

::: lean def:density
:::

L'integrale è un [[riemann-integral|integrale di Riemann]] improprio su una semiretta (N1, Capitolo 12). La funzione $f$ può anche essere illimitata in un numero finito di punti, purché gli integrali impropri convergano. Passando al limite per $x \to \infty$ e usando la parte 3 del @thm:cdf-properties ottieni $\int_{-\infty}^{\infty} f(t) \, dt = 1$.

::: proposition prop:rv-density-facts (Probabilità da una densità)
Sia $X$ una variabile aleatoria con densità $f$. Allora:

1. $\mathbb{P}(a < X \le b) = \int_a^b f(t) \, dt$ per ogni $a < b$;
2. $F_X$ è continua, quindi $\mathbb{P}(X = x) = 0$ per ogni $x$, e i quattro intervalli con estremi $a$ e $b$ hanno tutti probabilità $\int_a^b f(t) \, dt$;
3. in ogni punto $x$ dove $f$ è continua, $F_X$ è derivabile e $F_X'(x) = f(x)$.

Viceversa, sia $F$ la funzione di ripartizione di $X$. Se $F$ è continua e derivabile con derivata continua tranne in un numero finito di punti, allora $f = F'$, con valori arbitrari in quei punti, è una densità di $X$.
:::

::: proof
1. Per definizione, $F_X(b) - F_X(a) = \int_{-\infty}^{b} f - \int_{-\infty}^{a} f = \int_a^b f$.

2. Per $h > 0$, la parte 1 dà $F_X(x + h) - F_X(x) = \int_x^{x + h} f$, e questo tende a 0 per $h \to 0$, perché un integrale su un intervallo che si riduce di una funzione integrabile tende a 0 (N1, Capitolo 11). Lo stesso vale da sinistra. Quindi $F_X$ è continua, e la parte 4 del @thm:cdf-properties dà $\mathbb{P}(X = x) = 0$. Aggiungere o togliere un estremo non cambia alcuna probabilità.

3. Questo è il teorema fondamentale del calcolo (N1, Capitolo 11), applicato a $x \mapsto \int_{a}^{x} f(t) \, dt$ per ogni $a < x$.

Per il viceversa, siano $c_1 < \cdots < c_m$ i punti eccezionali. Su ogni intervallo tra loro, $F$ ha la derivata continua $f$, quindi il teorema fondamentale dà $F(y) - F(x) = \int_x^y f$ per $x < y$ in quell'intervallo. Tutti e due i membri sono continui in $x$ e $y$, quindi la formula vale anche sull'intervallo chiuso, e sommando i pezzi la si ottiene per ogni $x < y$. Ora fai tendere $x \to -\infty$: allora $F(x) \to 0$, e quindi $F(y) = \int_{-\infty}^{y} f$.
:::

::: lean prop:rv-density-facts
:::

La parte 1 dice che una probabilità è un'area sotto il grafico della densità. La @fig:rv-density-area lo mostra per il tempo di attesa della @sec:rv-distribution-functions, la cui funzione di ripartizione $1 - e^{-t}$ ha derivata $e^{-t}$ per $t > 0$.

::: figure fig:rv-density-area {fig=p1-density-area width=1.0}
Il tempo di attesa $T$ con densità $f(t) = e^{-t}$ per $t \ge 0$. (a) La probabilità $\mathbb{P}(0.5 < T \le 1.5)$ è l'area in grigio $e^{-0.5} - e^{-1.5} \approx 0.383$. (b) Lo stesso numero è l'incremento $F(1.5) - F(0.5)$ della funzione di ripartizione.
:::

::: example ex:rv-density-examples (Densità)
1. Un punto uniforme su $[a, b]$, con $a < b$, ha densità $f(x) = \frac{1}{b - a}$ su $[a, b]$ e $f(x) = 0$ altrove. Questa è la distribuzione uniforme su $[a, b]$.
2. Per $\lambda > 0$, la funzione $f(t) = \lambda e^{-\lambda t}$ per $t \ge 0$, e $f(t) = 0$ per $t < 0$, è una densità con funzione di ripartizione $1 - e^{-\lambda t}$ per $t \ge 0$. Questa è la distribuzione esponenziale di parametro $\lambda$. Il tempo di attesa $T$ sopra ha $\lambda = 1$.
3. La distanza $R$ del dardo dal centro ha $F_R(r) = r^2$ su $[0, 1]$. Questa $F_R$ è continua, con derivata continua tranne in 0 e 1, quindi $f_R(r) = 2r$ su $[0, 1]$, e 0 altrove, è una densità.
:::

## Che cosa non è una densità

Una densità non è una probabilità. La distribuzione uniforme su $[0, \frac12]$ ha densità 2 su quell'intervallo. Una densità può anche essere illimitata: $f(x) = \frac{1}{2\sqrt{x}}$ su $(0, 1]$ è una densità, poiché $\int_0^1 \frac{dx}{2\sqrt x} = 1$, e la incontreremo nella @sec:rv-transformations. Ciò che è vero è che $f(x) \cdot h$ è approssimativamente la probabilità di un intervallo breve di lunghezza $h$ in $x$, quando $f$ è continua in $x$.

Una densità non è nemmeno unica. Se si modifica $f$ in un numero finito di punti, nessun integrale cambia, quindi la nuova funzione è ancora una densità di $X$. Perciò diciamo «una densità» e non «la densità», anche se di solito si sceglie la più semplice.

Non ogni variabile aleatoria ha una densità. Una variabile aleatoria discreta non ce l'ha: per la parte 2 della @prop:rv-density-facts, una variabile aleatoria con densità ha $\mathbb{P}(X = x) = 0$ per ogni $x$. L'attesa $W$ al semaforo non ha una densità neanche lei, perché $\mathbb{P}(W = 0) = \frac13$. Più sorprendente, una funzione di ripartizione continua non viene per forza da una densità. La @fig:rv-cantor mostra una funzione di ripartizione descritta da Georg Cantor nel 1884 [@cantor1884]. È continua e cresce da 0 a 1. Ma è costante su intervalli di lunghezza totale 1, quindi la sua derivata è 0 fuori da un insieme di lunghezza 0. Una densità dovrebbe coincidere con questa derivata, e allora il suo integrale sarebbe 0, non 1. L'@exr:rv-cantor costruisce una variabile aleatoria con questa funzione di ripartizione e dimostra che non ha densità.

::: figure fig:rv-cantor {fig=p1-cantor-function width=0.8}
La funzione di ripartizione di Cantor. Vale $\frac12$ su $[\frac13, \frac23]$, $\frac14$ e $\frac34$ sui terzi centrali di $[0, \frac13]$ e $[\frac23, 1]$, e così via. Non ha salti, ma cresce solo su un insieme di lunghezza totale 0.
:::

::: example ex:rv-density-constant (Un esempio svolto: trovare una costante)
Sia $f(x) = c x (1 - x)$ per $0 \le x \le 1$ e $f(x) = 0$ altrove. Trova $c$ in modo che $f$ sia una densità, poi trova $F$ e le probabilità $\mathbb{P}(X > \frac12)$ e $\mathbb{P}(X \le \frac14)$.

La funzione deve avere integrale 1. Poiché $\int_0^1 x(1 - x) \, dx = \frac12 - \frac13 = \frac16$, serve $c = 6$. Per $0 \le x \le 1$,
$$ F(x) = \int_0^x 6t(1 - t) \, dt = 3x^2 - 2x^3 , $$
con $F = 0$ a sinistra e $F = 1$ a destra. Allora $\mathbb{P}(X > \frac12) = 1 - F(\frac12) = 1 - \frac34 + \frac14 = \frac12$, come dice la simmetria di $f$ rispetto a $\frac12$. E $\mathbb{P}(X \le \frac14) = 3 \cdot \frac{1}{16} - 2 \cdot \frac{1}{64} = \frac{5}{32}$.
:::

::: pitfall pit:rv-density-value (Leggere una densità come probabilità)
«La densità in 0.3 è 1.26» non significa «$\mathbb{P}(X = 0.3) = 1.26$». Quella probabilità è 0. L'unità di misura di una densità è «probabilità per unità di $x$», e solo il suo integrale su un intervallo è una probabilità. Se cambi l'unità di $x$ da metri a centimetri, ogni valore della densità viene diviso per 100, mentre ogni probabilità resta la stessa.
:::

::: check chk:rv-densities
1. Trova $c$ in modo che $f(x) = c e^{-2\lvert x \rvert}$ sia una densità su $\mathbb{R}$, e trova $\mathbb{P}(X > 1)$.
2. Sia $F(x) = x^3$ su $[0, 1]$, con $F = 0$ a sinistra e $F = 1$ a destra. Trova una densità e $\mathbb{P}(\frac12 < X < 1)$.
3. La variabile aleatoria $\min(T, 1)$ ha una densità, dove $T$ è il tempo di attesa con parametro 1?
:::
