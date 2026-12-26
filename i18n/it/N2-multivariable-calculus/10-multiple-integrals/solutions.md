---
title: Soluzioni
source: content/N2-multivariable-calculus/10-multiple-integrals/solutions.md
source_hash: "affc5937"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:mult-boxes
1. Le quattro sottoscatole sono $[0, \tfrac12] \times [0, 1]$, $[\tfrac12, 1] \times [0, 1]$, $[0, \tfrac12] \times [1, 2]$ e $[\tfrac12, 1] \times [1, 2]$, ciascuna con area $\tfrac12$. La funzione cresce in $x$ e in $y$, quindi il suo valore minimo su una sottoscatola è nell'angolo in basso a sinistra e il suo valore massimo è nell'angolo in alto a destra. I valori minimi sono $0, \tfrac12, 1, \tfrac32$, quindi $L(f, P) = \tfrac12 \cdot 3 = \tfrac32$. I valori massimi sono $\tfrac32, 2, \tfrac52, 3$, quindi $U(f, P) = \tfrac12 \cdot 9 = \tfrac92$. L'integrale, 3, è compreso tra i due.
2. Per ogni partizione $P$ di $Q$, ogni $m_R$ e ogni $M_R$ è $c$, quindi $L(c, P) = U(c, P) = c \sum_R v(R) = c \, v(Q)$ per il @lem:mult-volume-sum. Quindi l'integrale inferiore e quello superiore sono entrambi $c \, v(Q)$.
:::

::: answer chk:mult-continuous
1. Sia $\eta = f(\mathbf{a})/2 > 0$. Per la continuità esiste una scatola $R \subseteq Q$ con $v(R) > 0$ che contiene $\mathbf{a}$, su cui $f \ge \eta$. Prendi una partizione $P$ di $Q$ che ha $R$ come una delle sue sottoscatole. Allora $\int_Q f \ge L(f, P) \ge \eta \, v(R) > 0$, perché $f \ge 0$ sulle altre sottoscatole.
2. Su una sottoscatola di diametro $\delta$, il valore massimo e il valore minimo di $f$ differiscono al più di $2\sqrt2 \, \delta$. Quindi $U(f, P) - L(f, P) \le 2\sqrt2 \, \delta \, v(Q) = 2\sqrt2 \, \delta$, e $\delta \le 0.01/(2\sqrt2) \approx 0.0035$ è sufficiente. Per quadrati di lato $h$ il diametro è $h\sqrt2$, quindi $h \le 0.0025$ è sufficiente, il che corrisponde a 400 intervalli su ciascun lato.
:::

::: answer chk:mult-content
1. Il bordo è l'unione di tre segmenti rettilinei. Ciascun segmento è il grafico di una funzione continua su un intervallo, $y = 0$ e $y = 1 - x$ per $x \in [0, 1]$, oppure $x = 0$ per $y \in [0, 1]$. Per la @prop:content-zero-graph ciascuno ha contenuto nullo e l'unione di tre insiemi di contenuto nullo ha contenuto nullo.
2. La funzione è limitata ed è continua tranne che sulla circonferenza, che ha contenuto nullo. Quindi per il @thm:mult-integrable-content-zero è integrabile su $D$. La funzione $f - 1$ è nulla fuori dalla circonferenza, quindi il suo integrale è 0, e $\int_D f = \int_D 1 = v(D)$. Il valore 5 non altera l'integrale, che è l'area $\pi$ del disco.
:::

::: answer chk:mult-fubini
1. Con $y$ all'interno: $\int_0^1 \int_1^2 (x^2 + y) \, dy \, dx = \int_0^1 (x^2 + \tfrac32) \, dx = \tfrac13 + \tfrac32 = \tfrac{11}{6}$. Con $x$ all'interno: $\int_1^2 \int_0^1 (x^2 + y) \, dx \, dy = \int_1^2 (\tfrac13 + y) \, dy = \tfrac13 + \tfrac32 = \tfrac{11}{6}$.
2. Per l'@ex:mult-product, $\iiint_{[0,1]^3} xyz \, dV = (\tfrac12)^3 = \tfrac18$. Inoltre $\iiint x \, dV = \tfrac12$ e $\iiint yz \, dV = \tfrac14$, quindi il secondo integrale è $\tfrac34$.
:::

::: answer chk:mult-regions
1. Le curve si incontrano in $x = 0$ e $x = 1$, e tra loro vale $x^2 \le x$. Come regione del primo tipo, l'area è $\int_0^1 (x - x^2) \, dx = \tfrac12 - \tfrac13 = \tfrac16$. Come regione del secondo tipo, $y \le x \le \sqrt y$ per $0 \le y \le 1$, e l'area è $\int_0^1 (\sqrt y - y) \, dy = \tfrac23 - \tfrac12 = \tfrac16$.
2. La regione è il triangolo $0 \le y \le x \le 1$. Nell'altro ordine,
$$ \int_0^1 \int_0^x \sin(x^2) \, dy \, dx = \int_0^1 x \sin(x^2) \, dx = \Big[ -\tfrac12 \cos(x^2) \Big]_0^1 = \frac{1 - \cos 1}{2} \approx 0.2298 . $$
:::

::: answer chk:mult-mass
1. L'area è $\tfrac12$ e $\iint x \, dA = \int_0^1 x (1 - x) \, dx = \tfrac16$. Quindi $\bar x = \tfrac13$ e per la simmetria $x \leftrightarrow y$ anche $\bar y = \tfrac13$. Il baricentro è $(\tfrac13, \tfrac13)$, la media dei tre vertici.
2. La massa è $\iint (x + y) \, dA = \tfrac12 + \tfrac12 = 1$. Inoltre $\iint x (x + y) \, dA = \tfrac13 + \tfrac14 = \tfrac{7}{12}$, quindi $\bar x = \tfrac{7}{12}$ e per simmetria $\bar y = \tfrac{7}{12}$. Il centro di massa si sposta da $(\tfrac12, \tfrac12)$ verso il vertice più pesante $(1, 1)$.
:::

::: answer chk:mult-cubature
1. Con $k = 1$ l'unico punto è $(\tfrac12, \tfrac12)$ e la regola dà $\tfrac12$, con errore $\tfrac23 - \tfrac12 = \tfrac16$. Con $k = 2$ i punti sono $(\tfrac14, \tfrac14)$, $(\tfrac34, \tfrac14)$, $(\tfrac14, \tfrac34)$ e $(\tfrac34, \tfrac34)$, con i valori $\tfrac18, \tfrac58, \tfrac58, \tfrac98$. La loro media è $\tfrac58 = 0.625$, con errore $\tfrac{1}{24}$. Dimezzando i lati l'errore si divide per 4, come prevede la @prop:mult-midpoint-error.
2. La regola usa $2^{20} = 1\,048\,576$ punti. Monte Carlo ha errore standard $\sigma \, v(Q)/\sqrt N = 1/\sqrt N$, che vale $0.01$ per $N = 10^4$, in ogni dimensione.
:::

::: answer chk:mult-improper
1. Sul quadrato $Q_a$, l'@ex:mult-product dà $\int_{-a}^a e^{-x^2} \, dx \cdot \int_{-a}^a e^{-4y^2} \, dy$. Con $u = 2y$ il secondo fattore è $\tfrac12 \int_{-2a}^{2a} e^{-u^2} \, du$. Quando $a \to \infty$ il prodotto tende a $\sqrt\pi \cdot \tfrac12 \sqrt\pi = \tfrac{\pi}{2}$.
2. Su $[1, a]^2$ l'integrale è $\big( \int_1^a x^{-2} \, dx \big)^2 = (1 - 1/a)^2$, che tende a 1. Quindi l'integrale è finito e vale 1.
:::

## Esercizi

::: solution exr:mult-box-practice
1. $\int_0^2 \int_0^1 (x^2 y + 3y^2) \, dy \, dx = \int_0^2 (\tfrac12 x^2 + 1) \, dx = \tfrac43 + 2 = \tfrac{10}{3}$.
2. Per l'@ex:mult-product l'integrale è $\int_0^\pi \sin x \, dx \cdot \int_0^{\pi/2} \cos y \, dy = 2 \cdot 1 = 2$.
3. Il volume della scatola è 6, e $\iiint x \, dV = 6 \cdot \tfrac12$, $\iiint y \, dV = 6 \cdot 1$, $\iiint z \, dV = 6 \cdot \tfrac32$. Quindi l'integrale è $3 + 6 + 9 = 18$.
:::

::: solution exr:mult-region-practice
1. Il triangolo è $0 \le x \le 2$, $0 \le y \le 2 - x$. Per la simmetria $x \leftrightarrow y$, l'integrale è $2 \iint_D x \, dA = 2 \int_0^2 x (2 - x) \, dx = 2 \cdot \tfrac43 = \tfrac83$.
2. $\int_0^4 \int_0^{\sqrt x} y \, dy \, dx = \int_0^4 \tfrac12 x \, dx = 4$.
3. Le parabole si incontrano dove $x^2 = 2 - x^2$, cioè per $x = \pm 1$. L'area è $\int_{-1}^1 (2 - 2x^2) \, dx = 4 - \tfrac43 = \tfrac83$.
:::

::: solution exr:mult-sums-practice
1. La funzione cresce in entrambe le variabili, quindi su ogni quadrato unitario è minima nell'angolo in basso a sinistra e massima nell'angolo in alto a destra. Sui quadrati $[0,1] \times [0,1]$, $[1,2] \times [0,1]$, $[0,1] \times [1,2]$ e $[1,2] \times [1,2]$ i valori minimi sono $0, 1, 2, 3$ e i valori massimi sono $3, 4, 5, 6$. Ogni quadrato ha area 1, quindi $L(f, P) = 6$ e $U(f, P) = 18$.
2. I centri sono $(\tfrac12, \tfrac12)$, $(\tfrac32, \tfrac12)$, $(\tfrac12, \tfrac32)$ e $(\tfrac32, \tfrac32)$, con i valori $\tfrac32, \tfrac52, \tfrac72, \tfrac92$. La somma per il punto medio vale $12$.
3. $\int_0^2 \int_0^2 (x + 2y) \, dy \, dx = \int_0^2 (2x + 4) \, dx = 4 + 8 = 12$, e $6 \le 12 \le 18$. La funzione ha grado 1, quindi $f(\mathbf{c} + \mathbf{v}) - f(\mathbf{c}) = -\big( f(\mathbf{c} - \mathbf{v}) - f(\mathbf{c}) \big)$ per il centro $\mathbf{c}$ di un quadrato. I punti $\mathbf{c} + \mathbf{v}$ e $\mathbf{c} - \mathbf{v}$ appartengono entrambi al quadrato, quindi l'integrale sul quadrato è la sua area moltiplicata per $f(\mathbf{c})$. Questa è anche la @prop:mult-midpoint-error con $M = 0$.
:::

::: solution exr:mult-mass-practice
1. $m = \int_0^1 \int_0^1 (1 + x) \, dy \, dx = 1 + \tfrac12 = \tfrac32$.
2. $\iint x (1 + x) \, dA = \tfrac12 + \tfrac13 = \tfrac56$, quindi $\bar x = \tfrac56 / \tfrac32 = \tfrac59$. Per l'@ex:mult-product, $\iint y (1 + x) \, dA = \tfrac12 \cdot \tfrac32 = \tfrac34$, quindi $\bar y = \tfrac12$. Il centro di massa $(\tfrac59, \tfrac12)$ si trova a destra del centro $(\tfrac12, \tfrac12)$ del quadrato, perché la densità cresce con $x$, quindi la metà destra è più pesante. La densità non dipende da $y$, per cui $\bar y$ è il centro in quella direzione.
3. Il quadrato della distanza dall'asse $z$ è $x^2 + y^2$. Quindi
$$ I = \iint (x^2 + y^2)(1 + x) \, dA = \int_0^1 (x^2 + x^3) \, dx + \int_0^1 (1 + x) \, dx \int_0^1 y^2 \, dy = \frac{7}{12} + \frac32 \cdot \frac13 = \frac{13}{12} . $$
:::

::: solution exr:mult-order-practice
1. La regione è $0 \le y \le 1$, $\sqrt y \le x \le 1$, che è anche $0 \le x \le 1$, $0 \le y \le x^2$. Quindi l'integrale è $\int_0^1 x^2 \sqrt{1 + x^3} \, dx = \big[ \tfrac29 (1 + x^3)^{3/2} \big]_0^1 = \tfrac29 (2\sqrt2 - 1) \approx 0.4063$.
2. La regione è $0 \le x \le 1$, $0 \le y \le 2x$. Quindi l'integrale è $\int_0^1 2x \, e^{x^2} \, dx = e - 1$.
3. La regione è $0 \le x \le y \le 1$. Quindi l'integrale è $\int_0^1 \frac{\sin y}{y} \cdot y \, dy = 1 - \cos 1 \approx 0.4597$. La funzione $\frac{\sin y}{y}$ non ha primitiva elementare, quindi il primo ordine non può essere calcolato a mano.
:::

::: solution exr:mult-cone
1. $\int_0^1 \int_0^{1-x} \int_0^{1-x-y} dz \, dy \, dx = \int_0^1 \int_0^{1-x} (1 - x - y) \, dy \, dx = \int_0^1 \tfrac12 (1 - x)^2 \, dx = \tfrac16$, come nell'@ex:mult-tetrahedron con $a = b = c = 1$.
2. Mettiamo il vertice nell'origine e l'asse sull'asse $z$. La sezione alla quota $z$ è un disco di raggio $rz/h$, con area $\pi r^2 z^2/h^2$. Per l'@eq:mult-slices il volume è $\int_0^h \pi r^2 z^2/h^2 \, dz = \tfrac13 \pi r^2 h$.
3. La sezione alla quota $z$ è un quadrato di lato $sz/h$, quindi il volume è $\int_0^h s^2 z^2/h^2 \, dz = \tfrac13 s^2 h$. In entrambi i casi il volume è un terzo di base per altezza.
:::

::: solution exr:mult-centroid
1. L'area è $\int_0^\pi \sin x \, dx = 2$. La regione è simmetrica rispetto alla retta $x = \pi/2$, quindi $\bar x = \pi/2$. Inoltre,
$$ \iint_D y \, dA = \int_0^\pi \int_0^{\sin x} y \, dy \, dx = \int_0^\pi \tfrac12 \sin^2 x \, dx = \frac{\pi}{4} , $$
quindi $\bar y = \pi/8 \approx 0.39$.
2. Per simmetria $\bar x = \bar y = 0$. La fetta all'altezza $z$ è un disco di raggio $\sqrt{1 - z^2}$, quindi
$$ \iiint z \, dV = \int_0^1 z \, \pi (1 - z^2) \, dz = \pi \Big( \frac12 - \frac14 \Big) = \frac{\pi}{4} , $$
e $\bar z = \frac{\pi/4}{2\pi/3} = \frac38$.
:::

::: solution exr:mult-parallel-axis
1. La distanza da $\mathbf{x} = (x, y, z)$ a $L_0$ è $\sqrt{x^2 + y^2}$, e quella da $L$ è $\sqrt{(x - s)^2 + y^2}$. Quindi
$$ I_L = \int_D \big( (x - s)^2 + y^2 \big) \rho = \int_D (x^2 + y^2) \rho - 2s \int_D x \rho + s^2 \int_D \rho = I_{L_0} - 0 + m s^2 , $$
perché $\int_D x \rho = m \bar x = 0$ quando il centro di massa sta sull'asse $z$.
2. Rispetto allo spigolo, $I = \iiint (x^2 + y^2) \, dV = \tfrac13 + \tfrac13 = \tfrac23$. Rispetto all'asse parallelo passante per il centro, $I_0 = \iiint \big( (x - \tfrac12)^2 + (y - \tfrac12)^2 \big) dV = \tfrac{1}{12} + \tfrac{1}{12} = \tfrac16$. I due assi distano $s = \sqrt2/2$, e $\tfrac16 + 1 \cdot \tfrac12 = \tfrac23$, come afferma il punto 1.
:::

::: solution exr:mult-improper-practice
1. Per l'@ex:mult-product, $\iint_{[1,a]^2} (xy)^{-p} \, dA = \big( \int_1^a x^{-p} \, dx \big)^2$. Per $p > 1$ l'integrale interno è $\frac{1 - a^{1-p}}{p - 1} \to \frac{1}{p - 1}$, quindi l'integrale vale $\frac{1}{(p - 1)^2}$. Per $p = 1$ vale $(\ln a)^2$, e per $p < 1$ vale $\big( \frac{a^{1-p} - 1}{1 - p} \big)^2$. Entrambi tendono a infinito.
2. Sia $p > 2$. Per $x$ fisso,
$$ \int_1^a (x + y)^{-p} \, dy = \frac{(x + 1)^{1-p} - (x + a)^{1-p}}{p - 1} . $$
L'integrale del secondo termine su $1 \le x \le a$ è al più $(a - 1)(a + 1)^{1-p}$, che tende a 0 perché $p > 2$. Quindi
$$ \iint_{[1,\infty)^2} (x + y)^{-p} \, dA = \frac{1}{p - 1} \int_1^\infty (x + 1)^{1-p} \, dx = \frac{2^{2-p}}{(p - 1)(p - 2)} . $$
Per $p = 3$ si ottiene $\frac{1/2}{2 \cdot 1} = \frac14$.
3. Per $p = 2$ l'integrale interno è $\frac{1}{x + 1} - \frac{1}{x + a}$, e
$$ \int_1^a \Big( \frac{1}{x + 1} - \frac{1}{x + a} \Big) dx = \ln \frac{a + 1}{2} - \ln \frac{2a}{a + 1} = \ln \frac{(a + 1)^2}{4a} \to \infty . $$
Per $p < 2$ si ha $(x + y)^{-p} \ge (x + y)^{-2}$, perché $x + y \ge 2 > 1$, quindi gli integrali sono maggiori e anch'essi tendono a infinito. Per il confronto, $xy + 1 - x - y = (x - 1)(y - 1) \ge 0$ e $1 \le xy$ nella regione, quindi $x + y \le 2xy$ e $(x + y)^{-p} \ge 2^{-p} (xy)^{-p}$. L'integrando del punto 2 è quello maggiore, a meno del fattore $2^{-p}$, perciò richiede un esponente maggiore per avere un integrale finito. Per farsi un'idea: $x + y$ è più o meno la maggiore delle due coordinate, mentre $xy$ diventa grande appena entrambe le coordinate sono moderatamente grandi. Sul quadrato $[1, a]^2$ la funzione $(x + y)^{-p}$ è almeno $(2a)^{-p}$ su tutta l'area $(a - 1)^2$.
:::

::: solution exr:mult-differentiate-under
La funzione $\partial f/\partial x$ è continua su una scatola compatta, quindi è uniformemente continua (@thm:uniform-continuity-rn). Sia $\varepsilon > 0$ e scegliamo $\delta$ tale che $|\partial_x f(s, y) - \partial_x f(t, y)| < \varepsilon$ quando $|s - t| < \delta$. Allora $|G(s) - G(t)| \le \varepsilon (d - c)$ quando $|s - t| < \delta$, dunque $G$ è continua.

Fissiamo $x$ in $[a, b]$. La funzione $\partial_x f$ è continua su $[a, x] \times [c, d]$, quindi per il @thm:fubini-box possiamo cambiare l'ordine:
$$ \int_a^x G(t) \, dt = \int_c^d \int_a^x \frac{\partial f}{\partial x}(t, y) \, dt \, dy = \int_c^d \big( f(x, y) - f(a, y) \big) \, dy = F(x) - F(a) . $$
Il passaggio centrale è il teorema fondamentale del calcolo (@thm:ftc-second) per la funzione $t \mapsto f(t, y)$. Dunque $F(x) = F(a) + \int_a^x G(t) \, dt$. Poiché $G$ è continua, la prima forma del teorema fondamentale (@thm:ftc-first) afferma che $F$ è derivabile con $F' = G$.

Questo è il risultato del @lem:tech-differentiate-under. La dimostrazione qui sostituisce la stima con il teorema di Lagrange con un cambio di ordine.
:::

::: solution exr:mult-graph-content-zero
1. Sia $\varepsilon > 0$ e prendiamo una partizione $P$ di $[a, b]$ tale che $U(f, P) - L(f, P) < \varepsilon$. Sull'intervallo $[x_{i-1}, x_i]$, il grafico è contenuto nel rettangolo $[x_{i-1}, x_i] \times [m_i, M_i]$, la cui area è $(M_i - m_i)(x_i - x_{i-1})$. La somma di queste aree è $U(f, P) - L(f, P) < \varepsilon$. (Una scatola con $m_i = M_i$ è degenere; allarghiamolo un po'.) Quindi il grafico ha contenuto nullo.
2. Dividiamo $[0, 1]$ nei $k$ intervalli $[\frac{j-1}{k}, \frac{j}{k}]$. Per $t$ nel $j$-esimo intervallo, $\lVert \boldsymbol{\gamma}(t) - \boldsymbol{\gamma}(\tfrac{j}{k}) \rVert \le K/k$, quindi l'immagine dell'intervallo è contenuta nel quadrato di lato $2K/k$ centrato in $\boldsymbol{\gamma}(\tfrac jk)$. L'area totale dei $k$ quadrati è $k \cdot 4K^2/k^2 = 4K^2/k$, che è minore di $\varepsilon$ per $k$ sufficientemente grande.
3. Entrambi gli insiemi sono limitati. Mostriamo che $\partial (D_1 \cap D_2) \subseteq \partial D_1 \cup \partial D_2$. Sia $\mathbf{x}$ un punto che non appartiene né a $\partial D_1$ né a $\partial D_2$. Allora $\mathbf{x}$ è un punto interno o un punto esterno di ciascun $D_i$. Se è interno a entrambi, una piccola palla attorno a $\mathbf{x}$ è contenuta in $D_1 \cap D_2$. Se è esterno a uno di essi, una piccola palla attorno a $\mathbf{x}$ non incontra $D_1 \cap D_2$. In entrambi i casi $\mathbf{x}$ non è un punto di bordo di $D_1 \cap D_2$. Un sottoinsieme dell'unione di due insiemi di contenuto nullo ha contenuto nullo, quindi $D_1 \cap D_2$ è di Jordan misurabile. Per $D_1 \setminus D_2 = D_1 \cap (\mathbb{R}^n \setminus D_2)$, si usa lo stesso ragionamento osservando che $\mathbb{R}^n \setminus D_2$ ha lo stesso bordo di $D_2$.
:::

::: solution exr:mult-iterated-differ
1. Per la regola del quoziente,
$$ \frac{\partial}{\partial y} \frac{y}{(x + y)^2} = \frac{(x + y) - 2y}{(x + y)^3} = \frac{x - y}{(x + y)^3} . $$
Per $x > 0$, $\int_0^1 f(x, y) \, dy = \frac{1}{(x + 1)^2}$, e $\int_0^1 \frac{dx}{(1 + x)^2} = 1 - \frac12 = \frac12$.
2. Poiché $f(y, x) = -f(x, y)$, l'altro ordine dà $-\frac12$. Non c'è contraddizione. La funzione non è limitata vicino all'origine: $f(x, 0) = 1/x^2$. Quindi non è integrabile su $[0, 1]^2$ nel senso di questo capitolo, e il @thm:fubini-box non si applica.
3. Il quadrato $[\delta, 1]^2$ non cambia rispetto alla riflessione $(x, y) \mapsto (y, x)$, e $f$ cambia segno. Quindi i contributi di un punto e del suo punto speculare si annullano a vicenda, e l'integrale è 0. I quadrati $[\delta, 1]^2$ e i due integrali iterati danno tre risposte diverse. È il @pit:mult-improper-sign che entra in gioco: $\iint |f| = \infty$ vicino all'origine.
:::

::: solution exr:mult-cubature-compute
Il file `examples/N2/cubature/exercise_test.go` calcola entrambe le parti. I suoi risultati sono riportati qui sotto.

1. Le colonne sono $N$, l'errore della regola del punto medio, l'errore di Monte Carlo e l'errore standard di Monte Carlo. Il valore esatto è $\pi(1 - e^{-1}) \approx 1.98587$.
```text
N=100      +0.02273  +0.04705  0.12548
N=900      +0.01498  +0.06236  0.04192
N=10000    +0.00089  +0.00793  0.01217
N=90000    +0.00004  -0.00251  0.00407
N=1000000  +0.00009  +0.00084  0.00122
```
Nel piano la regola del punto medio vince per ogni $N$. I suoi errori non sono regolari, perché la funzione presenta un salto sulla circonferenza, ma sono molto più piccoli di quelli di Monte Carlo. Gli errori di Monte Carlo restano entro circa due errori standard, che decrescono come $1/\sqrt N$.

2. Le colonne sono $k$, $N = k^6$, l'errore relativo della regola del punto medio, l'errore relativo di Monte Carlo e il suo errore standard relativo.
```text
k=2  N=64      -0.0605  -0.0735  0.0820
k=3  N=729     -0.0274  +0.0181  0.0291
k=4  N=4096    -0.0155  +0.0000  0.0119
k=5  N=15625   -0.0099  -0.0013  0.0061
k=6  N=46656   -0.0069  +0.0024  0.0036
```
Da $N = 64$ a $N = 46\,656$, un fattore $729 = 3^6$, l'errore del punto medio cala di un fattore $8.8$, quindi la pendenza è $\ln 8.8/\ln 729 \approx 0.33$. Questo è il tasso $k^{-2} = N^{-2/6} = N^{-1/3}$ della @prop:mult-midpoint-error. L'errore standard cala di un fattore $23$, una pendenza di circa $0.48$, vicina a $\frac12$. L'errore standard di Monte Carlo è inferiore all'errore del punto medio a partire da circa $N = 4000$. In dimensione 6 Monte Carlo è già il metodo migliore, e il divario cresce con la dimensione.
:::

::: solution exr:mult-fubini-lean
```lean
import Mathlib.MeasureTheory.Integral.Prod
import Mathlib.MeasureTheory.Function.LocallyIntegrable

open MeasureTheory

example (f : ℝ × ℝ → ℝ) (hf : Continuous f) (a b c d : ℝ) :
    ∫ p in Set.Icc a b ×ˢ Set.Icc c d, f p
      = ∫ x in Set.Icc a b, ∫ y in Set.Icc c d, f (x, y) := by
  have hi : IntegrableOn f (Set.Icc a b ×ˢ Set.Icc c d) (volume.prod volume) :=
    hf.continuousOn.integrableOn_compact (isCompact_Icc.prod isCompact_Icc)
  exact setIntegral_prod f hi

example (f : ℝ × ℝ → ℝ) (hf : Continuous f) (a b c d : ℝ) :
    ∫ x in Set.Icc a b, ∫ y in Set.Icc c d, f (x, y)
      = ∫ y in Set.Icc c d, ∫ x in Set.Icc a b, f (x, y) := by
  have hi : IntegrableOn f (Set.Icc a b ×ˢ Set.Icc c d) (volume.prod volume) :=
    hf.continuousOn.integrableOn_compact (isCompact_Icc.prod isCompact_Icc)
  rw [IntegrableOn, ← Measure.prod_restrict] at hi
  exact integral_integral_swap hi
```
In entrambe le dimostrazioni il primo passo è l'integrabilità: una funzione continua su un insieme compatto è integrabile. Il lemma `Measure.prod_restrict` riscrive la misura sulla scatola come prodotto delle misure sui due lati, nella forma che richiede `integral_integral_swap`.
:::

::: solution exr:mult-basel
1. Per $0 \le x, y \le a$ si ha $0 \le xy \le a^2 < 1$, quindi $\frac{1}{1 - xy} = \sum_{n \ge 1} (xy)^{n-1}$ e la serie converge uniformemente su $[0, a]^2$. Possiamo quindi integrare termine per termine e, per l'@ex:mult-product
$$ \iint_{[0,a]^2} (xy)^{n-1} \, dA = \Big( \frac{a^n}{n} \Big)^2 = \frac{a^{2n}}{n^2} . $$
Quando $a$ tende a $1$ il primo membro tende all'integrale improprio, perché l'integrando è positivo. Ciascun termine $a^{2n}/n^2$ tende a $1/n^2$ ed è al più $1/n^2$, quindi la somma tende a $\sum 1/n^2$. (Fissato $N$, la somma è almeno $\sum_{n \le N} a^{2n}/n^2$, che tende a $\sum_{n \le N} 1/n^2$, ed è al più $\sum 1/n^2$.)
2. Allo stesso modo $\frac{1}{1 - x^2 y^2} = \sum_{k \ge 0} (xy)^{2k}$ e $\iint_{[0,a]^2} (xy)^{2k} \, dA = \frac{a^{4k+2}}{(2k + 1)^2}$.
3. Sia $S = \sum 1/n^2$ e sia $O$ la somma sugli $n$ dispari. La somma sugli $n$ pari $n = 2m$ è $\sum 1/(4m^2) = S/4$. Quindi $S = O + S/4$ e $S = \frac43 O$.
4. Sia $(u, v)$ in $T$. Allora $0 < v < \frac{\pi}{2} - u$, quindi $\cos v > \cos(\frac{\pi}{2} - u) = \sin u > 0$ e $0 < x < 1$. Allo stesso modo $0 < y < 1$. Per invertire $\Phi$, eleviamo al quadrato $x \cos v = \sin u$ e $y \cos u = \sin v$. Con $p = \sin^2 u$ e $q = \sin^2 v$ si ottiene $x^2 (1 - q) = p$ e $y^2 (1 - p) = q$, quindi
$$ p = \frac{x^2 (1 - y^2)}{1 - x^2 y^2} , \qquad q = \frac{y^2 (1 - x^2)}{1 - x^2 y^2} . $$
Entrambi appartengono a $(0, 1)$ e determinano $u$ e $v$ in $(0, \frac{\pi}{2})$. Quindi $\Phi$ è iniettiva. Per $(x, y)$ in $(0, 1)^2$ questi $u$ e $v$ soddisfano $\cos v = \sin u / x > \sin u$, quindi $u + v < \frac{\pi}{2}$, e $\Phi$ manda $T$ sul quadrato. La matrice jacobiana è
$$ \begin{pmatrix} \frac{\cos u}{\cos v} & \frac{\sin u \sin v}{\cos^2 v} \\[2pt] \frac{\sin u \sin v}{\cos^2 u} & \frac{\cos v}{\cos u} \end{pmatrix} , $$
con determinante $1 - \frac{\sin^2 u \sin^2 v}{\cos^2 u \cos^2 v} = 1 - x^2 y^2$. Per il @thm:change-of-variables sulle parti compatte di $T$ che $\Phi$ manda sui quadrati $[0, a]^2$, e facendo tendere $a$ a $1$,
$$ \iint_{[0,1]^2} \frac{dA}{1 - x^2 y^2} = \iint_T \frac{1 - x^2 y^2}{1 - x^2 y^2} \, du \, dv = v(T) = \frac12 \Big( \frac{\pi}{2} \Big)^2 = \frac{\pi^2}{8} . $$
5. Per i punti 2 e 4, $O = \pi^2/8$, e per il punto 3, $S = \frac43 \cdot \frac{\pi^2}{8} = \frac{\pi^2}{6}$.
:::

::: hint exr:mult-differentiate-under
Scrivi $f(x, y) - f(a, y)$ come integrale di $\partial f/\partial x$ nella prima variabile, poi cambia l'ordine.
:::

::: hint exr:mult-graph-content-zero
Nel punto 1, l'area della scatola su un intervallo di $P$ è il contributo di quell'intervallo a $U - L$. Nel punto 3, un punto interno o esterno a entrambi gli insiemi non può essere un punto di bordo della loro intersezione.
:::

::: hint exr:mult-iterated-differ
La funzione cambia segno quando $x$ e $y$ si scambiano di posto.
:::

::: hint exr:mult-basel
Nel punto 4, la disuguaglianza $\cos v > \sin u$ equivale a $v < \frac{\pi}{2} - u$ per angoli in $(0, \frac{\pi}{2})$. Per il determinante, scrivi gli elementi fuori dalla diagonale con $x$ e $y$: il prodotto delle due è $x^2 y^2$ per $\frac{\cos u \cos v}{\cos u \cos v}$.
:::
