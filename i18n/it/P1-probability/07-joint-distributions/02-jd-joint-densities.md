---
title: Funzioni di massa congiunte, densità congiunte e marginali
source: content/P1-probability/07-joint-distributions/02-jd-joint-densities.md
source_hash: "1cd018c9"
translator: agent
reviewed_by: ""
---

Lancia tre volte una moneta equilibrata. Sia $X$ il numero di teste nei primi due lanci e $Y$ il numero di teste in tutti e tre. Ognuna delle 8 sequenze ha probabilità $\frac18$. La coppia $(X, Y)$ assume solo sei valori, e possiamo elencare la loro probabilità in una tabella.

## Funzioni di massa congiunte

::: definition def:jd-joint-pmf (Funzione di massa congiunta)
Un vettore aleatorio $(X, Y)$ è discreto se assume i suoi valori in un insieme numerabile $S \subseteq \mathbb{R}^2$. La sua **funzione di massa congiunta** è
$$ p_{X,Y}(x, y) = \mathbb{P}(X = x, \ Y = y) , \qquad (x, y) \in \mathbb{R}^2 . $$
:::

::: lean def:jd-joint-pmf
:::

La coppia è discreta esattamente quando $X$ e $Y$ sono discrete: se $X$ assume valori in $S_1$ e $Y$ in $S_2$, allora $(X, Y)$ assume valori nell'insieme numerabile $S_1 \times S_2$. La funzione di massa congiunta è almeno 0, è 0 fuori da $S$, e la somma dei suoi valori è 1 per l'additività numerabile. Per un insieme $B$ del piano,
$$ \mathbb{P}\big((X, Y) \in B\big) = \sum_{(x, y) \in B \cap S} p_{X,Y}(x, y) . $$

Nell'esempio della moneta, $X = Y$ quando il terzo lancio dà croce, e $Y = X + 1$ quando dà testa. Quindi $p_{X,Y}(x, x) = p_{X,Y}(x, x + 1) = \frac12 \, \mathbb{P}(X = x)$, che vale $\frac18$, $\frac28$, $\frac18$ per $x = 0, 1, 2$. La @fig:jd-joint-pmf-table mostra la tabella.

::: figure fig:jd-joint-pmf-table {fig=p1-joint-pmf-table width=0.8}
La funzione di massa congiunta di $X$, il numero di teste nei primi due lanci su tre, e $Y$, il numero di teste in tutti e tre, in unità di $\frac18$. La somma di ogni riga è la probabilità di $X$ (margine destro), la somma di ogni colonna è la probabilità di $Y$ (margine inferiore). Le celle vuote hanno probabilità 0.
:::

## Marginali

::: definition def:marginal (Distribuzione marginale)
Sia $(X, Y)$ un vettore aleatorio. La distribuzione di $X$ e la distribuzione di $Y$ sono le **distribuzioni marginali** di $(X, Y)$, o le marginali. Allo stesso modo, le marginali di $(X_1, \ldots, X_n)$ sono le distribuzioni delle coordinate $X_i$.
:::

::: lean def:marginal
:::

::: proposition prop:jd-marginal-pmf (Funzioni di massa marginali)
Sia $(X, Y)$ discreto con valori in $S_1 \times S_2$. Allora
$$ p_X(x) = \sum_{y \in S_2} p_{X,Y}(x, y) , \qquad p_Y(y) = \sum_{x \in S_1} p_{X,Y}(x, y) . $$
:::

::: proof
L'evento $\{X = x\}$ è unione disgiunta degli eventi $\{X = x, Y = y\}$ con $y \in S_2$, un'infinità al più numerabile, poiché $Y$ assume un valore in $S_2$. L'additività numerabile dà la prima formula. La seconda è identica con i ruoli scambiati.
:::

::: lean prop:jd-marginal-pmf
:::

Nell'esempio della moneta, $p_X = (\frac14, \frac12, \frac14)$ su $\{0, 1, 2\}$ e $p_Y = (\frac18, \frac38, \frac38, \frac18)$ su $\{0, 1, 2, 3\}$. Queste sono le leggi $\operatorname{Bin}(2, \frac12)$ e $\operatorname{Bin}(3, \frac12)$ del Capitolo 5.

## Densità congiunte

Per un punto in una regione del piano, come il dardo della @sec:jd-random-vectors, una tabella non funziona: ogni singolo punto ha probabilità 0. Come per una variabile, usiamo una densità, ora una funzione di due variabili, e calcoliamo le probabilità come volumi sotto il suo grafico.

Ci servono integrali doppi. Qui non hai bisogno della loro teoria. Ti basta sapere come calcolare un integrale su una regione come due integrali singoli, uno dopo l'altro, e N2, Capitolo 10 dà le dimostrazioni. Una funzione $f$ sul piano è continua a tratti se è continua tranne che su un numero finito di rette e grafici di funzioni continue. Per una funzione $f \ge 0$ di questo tipo e una regione $B$ delimitata da queste curve, l'integrale doppio $\iint_B f(x, y) \, dx \, dy$ è il volume sotto il grafico di $f$ su $B$. Per calcolarlo, fissa $x$ e integra rispetto a $y$, poi integra il risultato rispetto a $x$. L'altro ordine dà lo stesso valore. Questo vale anche per $B$ non limitata, e il valore può essere $\infty$. Lo usiamo solo per $f \ge 0$ o per integrali assolutamente convergenti.

::: definition def:joint-density (Densità congiunta)
Una **densità congiunta** di un vettore aleatorio $(X, Y)$ è una funzione continua a tratti $f : \mathbb{R}^2 \to [0, \infty)$ tale che
$$ \mathbb{P}(a < X \le b, \ c < Y \le d) = \int_a^b \!\! \int_c^d f(x, y) \, dy \, dx $$
per ogni $a < b$ e $c < d$. Scriviamo $f_{X,Y}$ per una densità congiunta di $(X, Y)$. Una densità congiunta di $(X_1, \ldots, X_n)$ è definita allo stesso modo con rettangoli in $\mathbb{R}^n$.
:::

::: lean def:joint-density
:::

Dai rettangoli si passa alle altre regioni. Sia $B$ una regione delimitata da un numero finito di rette e grafici. Allora
$$ \mathbb{P}\big((X, Y) \in B\big) = \iint_B f_{X,Y}(x, y) \, dx \, dy . $$
Tutti e due i membri sono probabilità che coincidono sui rettangoli, e N6 dimostra che coincidono su tutti i boreliani. In particolare $F_{X,Y}(x, y) = \int_{-\infty}^x \int_{-\infty}^y f$, il volume totale sotto $f$ è 1, e in un punto dove $f$ è continua, $\partial^2 F_{X,Y} / \partial x \, \partial y = f$. La @fig:jd-joint-density-surface mostra una densità congiunta come superficie.

::: figure fig:jd-joint-density-surface {fig=p1-joint-density-surface width=0.85}
La densità congiunta $f(x, y) = \frac{1}{2\pi} e^{-(x^2 + y^2)/2}$ delle due coordinate di un dardo, sul quadrato $[-3, 3]^2$. Il volume sul quadrato scuro $(0, 1]^2$ è la probabilità che il dardo cada lì, $\big(\int_0^1 \varphi\big)^2 \approx 0.3413^2 \approx 0.117$, con la densità normale standard $\varphi$ del Capitolo 6.
:::

::: proposition prop:jd-marginal-density (Densità marginali)
Sia $(X, Y)$ con densità congiunta $f$. Allora $X$ e $Y$ hanno densità, e
$$ f_X(x) = \int_{-\infty}^{\infty} f(x, y) \, dy , \qquad f_Y(y) = \int_{-\infty}^{\infty} f(x, y) \, dx $$
sono densità di $X$ e $Y$, in ogni punto dove gli integrali sono funzioni continue a tratti.
:::

::: proof
L'evento $\{X \le x\}$ è $\{(X, Y) \in B\}$ per il semipiano $B = (-\infty, x] \times \mathbb{R}$. Calcola il volume su $B$ come integrale iterato con l'integrale in $y$ interno:
$$ F_X(x) = \iint_B f = \int_{-\infty}^{x} \Big( \int_{-\infty}^{\infty} f(u, y) \, dy \Big) du = \int_{-\infty}^{x} f_X(u) \, du . $$
Questa è la definizione di densità (@def:density). La dimostrazione per $Y$ è identica con l'integrale in $x$ interno.
:::

::: lean prop:jd-marginal-density
:::

::: example ex:jd-x-plus-y (Una densità sul quadrato)
Sia $(X, Y)$ con densità congiunta $f(x, y) = x + y$ sul quadrato unitario $[0, 1]^2$, e 0 all'esterno. Il volume totale è $\int_0^1 \int_0^1 (x + y) \, dy \, dx = \int_0^1 (x + \frac12) \, dx = 1$, quindi $f$ è una densità. L'integrale interno è la marginale: $f_X(x) = x + \frac12$ su $[0, 1]$, e per simmetria $f_Y(y) = y + \frac12$. La probabilità che $X + Y \le 1$ è il volume sul triangolo sotto la retta $x + y = 1$:
$$ \mathbb{P}(X + Y \le 1) = \int_0^1 \int_0^{1-x} (x + y) \, dy \, dx = \int_0^1 \Big( x(1 - x) + \frac{(1 - x)^2}{2} \Big) dx = \int_0^1 \frac{1 - x^2}{2} \, dx = \frac13 . $$
:::

::: example ex:jd-min-max-density (Un esempio svolto: il valore minore e il valore maggiore)
Nell'@ex:jd-min-max-cdf abbiamo trovato $F_{X,Y}(x, y) = 2xy - x^2$ per $0 \le x \le y \le 1$, dove $X$ e $Y$ sono la coordinata minore e la coordinata maggiore di un punto uniforme nel quadrato. Lì $\partial^2 F / \partial x \, \partial y = 2$. Quando $x > y$, la funzione $F = y^2$ non dipende da $x$, quindi la derivata mista è 0. Questo suggerisce la densità congiunta
$$ f_{X,Y}(x, y) = 2 \quad \text{per } 0 \le x \le y \le 1 , \qquad 0 \text{ altrimenti} . $$
Verifichiamo la definizione su un quadrante: per $0 \le x \le y \le 1$, $\int_0^x \int_u^y 2 \, dv \, du = \int_0^x 2(y - u) \, du = 2xy - x^2$, come richiesto, e la formula dei rettangoli del @thm:jd-joint-cdf-properties dà i rettangoli. Le marginali sono
$$ f_X(x) = \int_x^1 2 \, dy = 2(1 - x) , \qquad f_Y(y) = \int_0^y 2 \, dx = 2y , \qquad 0 \le x, y \le 1 . $$
Quindi il valore minore tende a essere vicino a 0 e il maggiore vicino a 1. La @fig:jd-marginal-projection mostra il triangolo e le due marginali.
:::

::: figure fig:jd-marginal-projection {fig=p1-marginal-projection width=0.8}
Il valore minore $X$ e il valore maggiore $Y$ di due numeri uniformi indipendenti. La densità congiunta è 2 sul triangolo in grigio, e i punti sono 300 coppie simulate. Sotto il triangolo c'è la densità marginale $f_X(x) = 2(1 - x)$, e a sinistra, ruotata di un angolo retto, la densità marginale $f_Y(y) = 2y$.
:::

Un controesempio: sia $X$ uniforme su $[0, 1]$ e $Y = X$. $X$ e $Y$ hanno tutti e due una densità, ma la coppia non ha densità congiunta. Tutta la probabilità è sulla diagonale $\{y = x\}$, quindi $\mathbb{P}((X, Y) \in D) = 1$ per la diagonale $D$. Se esistesse una densità congiunta $f$, la probabilità di una striscia sottile $D_\varepsilon = \{|y - x| \le \varepsilon\}$ dentro il quadrato sarebbe $\iint_{D_\varepsilon} f$, e questa tende a 0 per $\varepsilon \to 0$. Ma la striscia contiene $D$, quindi la sua probabilità è 1.

## Valori attesi di funzioni di due variabili

Per una variabile, la legge dello statistico inconsapevole (@thm:lotus) calcola $\mathbb{E}[g(X)]$ dalla legge di $X$. Lo stesso vale per una coppia.

::: theorem thm:jd-lotus (Valore atteso di una funzione di due variabili)
Sia $(X, Y)$ un vettore aleatorio e $g : \mathbb{R}^2 \to \mathbb{R}$ una funzione tale che $g(X, Y)$ sia una variabile aleatoria.

1. Se $(X, Y)$ è discreto con valori in $S$, allora $g(X, Y)$ è integrabile esattamente quando $\sum_{(x, y) \in S} |g(x, y)| \, p_{X,Y}(x, y) < \infty$, e allora $\mathbb{E}[g(X, Y)] = \sum_{(x, y) \in S} g(x, y) \, p_{X,Y}(x, y)$.
2. Se $(X, Y)$ ha densità congiunta $f$ e $g$ è continua a tratti, allora $g(X, Y)$ è integrabile esattamente quando $\iint |g| f < \infty$, e allora
$$ \mathbb{E}[g(X, Y)] = \iint_{\mathbb{R}^2} g(x, y) \, f(x, y) \, dx \, dy . $$
:::

::: proof
La parte 1 ha la stessa dimostrazione della parte 1 del @thm:lotus, parola per parola: raggruppa i punti $(x, y)$ di $S$ per il valore di $g$. La dimostrazione della parte 2 è in N6. Per una $g$ che assume un numero finito di valori $v_k$ su regioni $B_k$, segue da $\mathbb{P}(g(X, Y) = v_k) = \iint_{B_k} f$.
:::

::: lean thm:jd-lotus
:::

Per la densità $x + y$ dell'@ex:jd-x-plus-y, per esempio, $\mathbb{E}[XY] = \int_0^1 \int_0^1 xy(x + y) \, dy \, dx = 2 \int_0^1 \int_0^1 x^2 y \, dy \, dx = \frac13$.

::: pitfall pit:jd-no-joint-density (Due densità non danno una densità congiunta)
Se $X$ e $Y$ hanno ognuna una densità, la coppia $(X, Y)$ non ha per forza una densità congiunta, come mostra il controesempio $Y = X$. Inoltre, l'integrale di una densità congiunta deve essere 1 sul piano, non su una retta. Prima di integrare, controlla che la formula che usi sia una densità congiunta della coppia, e trova la regione dove non è 0.
:::

::: check chk:jd-joint-densities
1. Nell'esempio della moneta, trova $\mathbb{P}(X = Y)$ e $\mathbb{P}(Y - X = 1)$ dalla tabella.
2. Sia $f(x, y) = c\,xy$ su $[0, 1] \times [0, 2]$ e 0 all'esterno. Trova $c$ e le densità marginali.
3. Per il valore minore e il valore maggiore dell'@ex:jd-min-max-density, trova $\mathbb{P}(Y > 2X)$.
4. Usa il @thm:jd-lotus per trovare $\mathbb{E}[\max(X, Y)]$ per due dadi equilibrati.
:::
