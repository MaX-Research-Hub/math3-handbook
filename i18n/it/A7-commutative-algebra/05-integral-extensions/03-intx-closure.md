---
title: Chiusura integrale
source: content/A7-commutative-algebra/05-integral-extensions/03-intx-closure.md
source_hash: "6efede4c"
translator: agent
reviewed_by: ""
---

Per la @prop:intx-tower gli elementi interi di $B$ formano un anello. Questo anello è l'oggetto principale del capitolo.

::: definition def:intx-closure (Chiusura integrale)
Sia $A \subseteq B$. La **chiusura integrale** di $A$ in $B$ è il sottoanello degli elementi di $B$ che sono interi su $A$. L'anello $A$ è integralmente chiuso in $B$ quando la sua chiusura integrale in $B$ è $A$ stesso. Per un dominio $A$ con campo delle frazioni $K$, per chiusura integrale di $A$ si intende la sua chiusura integrale $\overline{A}$ in $K$.
:::

::: lean def:intx-closure
:::

::: definition def:intx-normal (Dominio integralmente chiuso)
Un dominio $A$ è un **dominio integralmente chiuso** quando è integralmente chiuso nel suo campo delle frazioni, cioè quando $\overline{A} = A$. Si dice anche dominio normale.
:::

::: lean def:intx-normal
:::

La chiusura integrale $C$ di $A$ in $B$ è integralmente chiusa in $B$. Infatti un elemento di $B$ intero su $C$ è intero su $A$ per il punto 4 della @prop:intx-tower, quindi appartiene a $C$. Per un campo numerico $K$, la chiusura integrale di $\mathbb{Z}$ in $K$ è l'anello degli interi di $K$ che Dedekind scelse (@sec:intx-opening), e si scrive $\mathcal{O}_K$.

## Domini a fattorizzazione unica

::: proposition prop:intx-ufd-normal (Un dominio a fattorizzazione unica è integralmente chiuso)
Ogni dominio a fattorizzazione unica è un dominio integralmente chiuso.
:::

::: proof
Sia $A$ un dominio a fattorizzazione unica con campo delle frazioni $K$. Sia $x \in K$ intero su $A$, con un'equazione come l'@eq:intx-integral-equation. Scriviamo $x = a/b$ con $a, b \in A$, $b \neq 0$, e nessun elemento primo che divida entrambi. Moltiplicando l'equazione per $b^n$ si ottiene
$$ a^n = -b\,(a_1 a^{n-1} + a_2 a^{n-2} b + \dots + a_n b^{n-1}) . $$
Se $b$ non è invertibile, un elemento primo $p$ divide $b$, quindi divide $a^n$, quindi divide $a$. Questo contraddice la scelta di $a$ e $b$. Dunque $b$ è invertibile e $x \in A$.
:::

::: lean prop:intx-ufd-normal
:::

Quindi $\mathbb{Z}$, $k[x_1, \dots, x_n]$ e $\mathbb{Z}[i]$ sono integralmente chiusi. In particolare un numero razionale che è intero su $\mathbb{Z}$ è un intero, e $\tfrac12$ non è intero. L'anello $k[x^2, x^3]$ non è integralmente chiuso, poiché $x = x^3/x^2$ appartiene al suo campo delle frazioni ed è radice di $T^2 - x^2$ (@exr:intx-cusp).

Su un dominio integralmente chiuso, il polinomio minimo di un elemento intero ha i suoi coefficienti nel dominio. È lo strumento con cui faremo tutti i calcoli espliciti.

::: lemma lem:intx-minpoly (Polinomi minimi di elementi interi)
Sia $A$ un dominio integralmente chiuso con campo delle frazioni $K$, sia $L$ un campo che contiene $K$ e sia $b \in L$ intero su $A$. Allora $b$ è algebrico su $K$ e il suo polinomio minimo $m_b$ su $K$ appartiene ad $A[x]$.
:::

::: proof
Sia $f \in A[x]$ monico con $f(b) = 0$. Dunque $b$ è algebrico su $K$ e $m_b$ divide $f$ in $K[x]$ per la @def:fext-minimal-polynomial. In un campo di spezzamento $M$ di $m_b$ su $L$, scriviamo $m_b = (x - b_1) \cdots (x - b_r)$. Ciascun $b_j$ è una radice di $f$, quindi è intero su $A$. I coefficienti di $m_b$ sono, a meno del segno, i polinomi simmetrici elementari in $b_1, \dots, b_r$. Per il punto 3 della @prop:intx-tower sono interi su $A$. Appartengono a $K$, quindi appartengono ad $A$.
:::

::: lean lem:intx-minpoly
:::

## Campi quadratici

Sia $d \neq 0, 1$ un intero privo di quadrati. Ogni elemento di $\mathbb{Q}(\sqrt d)$ è della forma $x = r + s\sqrt d$ con $r$ e $s$ razionali. Il suo coniugato è $\bar x = r - s\sqrt d$, e la sua traccia e la sua norma sono
$$ t = x + \bar x = 2r , \qquad n = x\bar x = r^2 - ds^2 . $$ {#eq:intx-trace-norm}
Dunque $x$ è una radice di $X^2 - tX + n$. Per $s \neq 0$ questo è il suo polinomio minimale sopra $\mathbb{Q}$. Fino alla fine della dimostrazione della @prop:intx-quadratic $n$ indica questa norma, non un grado.

::: proposition prop:intx-quadratic (Gli interi dei campi quadratici)
Sia $d \neq 0, 1$ privo di quadrati. La chiusura integrale di $\mathbb{Z}$ in $\mathbb{Q}(\sqrt d)$ è
$$ \mathcal{O} = \begin{cases} \mathbb{Z}[\sqrt d] & \text{se } d \equiv 2, 3 \pmod 4, \\ \mathbb{Z}\bigl[\tfrac{1 + \sqrt d}{2}\bigr] & \text{se } d \equiv 1 \pmod 4. \end{cases} $$ {#eq:intx-quadratic}
:::

::: proof
Il caso $d \equiv 0 \pmod 4$ non si presenta, poiché $d$ è privo di quadrati. Per $d \equiv 1 \pmod 4$, il numero $(1 + \sqrt d)/2$ ha $t = 1$ e $n = (1 - d)/4$, quindi è una radice del polinomio monico a coefficienti interi $X^2 - X + (1 - d)/4$. Il numero $\sqrt d$ è una radice di $X^2 - d$. Dunque l'anello a destra dell'@eq:intx-quadratic è intero, per il punto 3 della @prop:intx-tower.

Viceversa, sia $x = r + s\sqrt d$ intero su $\mathbb{Z}$. Se $s = 0$, allora $x$ è un numero razionale intero su $\mathbb{Z}$, quindi $x \in \mathbb{Z}$ per la @prop:intx-ufd-normal. Se $s \neq 0$, il @lem:intx-minpoly dà $t, n \in \mathbb{Z}$. Poniamo $w = 2s$, così che $4n = t^2 - dw^2$ e $dw^2 \in \mathbb{Z}$. Scriviamo $w = u/v$ ridotta ai minimi termini, con $v > 0$. Allora $v^2$ divide $du^2$, quindi $v^2$ divide $d$, e $v = 1$ poiché $d$ è privo di quadrati. Dunque $t, w \in \mathbb{Z}$ con
$$ t^2 \equiv d w^2 \pmod 4 . $$
I quadrati sono $0$ o $1$ modulo $4$. Se $d \equiv 2, 3 \pmod 4$ e $w$ è dispari, allora $t^2 \equiv d$ è impossibile. Dunque $w$ è pari, allora $t$ è pari, e $x = t/2 + (w/2)\sqrt d \in \mathbb{Z}[\sqrt d]$. Se $d \equiv 1 \pmod 4$, allora $t^2 \equiv w^2$, quindi $t \equiv w \pmod 2$, e
$$ x = \frac{t + w\sqrt d}{2} = \frac{t - w}{2} + w \cdot \frac{1 + \sqrt d}{2} \in \mathbb{Z}\Bigl[\frac{1 + \sqrt d}{2}\Bigr] . $$
:::

::: lean prop:intx-quadratic
:::

Per $d = -1$ e $d = -5$ l'anello degli interi è $\mathbb{Z}[i]$ e $\mathbb{Z}[\sqrt{-5}]$. Per $d = -3$ è $\mathbb{Z}[\omega]$, come nella @sec:intx-opening, e per $d = 5$ è $\mathbb{Z}[(1 + \sqrt 5)/2]$, quindi $\mathbb{Z}[\sqrt 5]$ non è integralmente chiuso (@fig:intx-quadratic).

::: figure fig:intx-quadratic {fig=a7-intx-quadratic width=0.95}
Gli anelli degli interi di $\mathbb{Q}(\sqrt{-1})$, $\mathbb{Q}(\sqrt{-3})$, $\mathbb{Q}(\sqrt{-5})$ e $\mathbb{Q}(\sqrt 2)$. I primi tre sono disegnati nel piano complesso. Per $\mathbb{Q}(\sqrt 2)$ il punto $a + b\sqrt 2$ è disegnato in $(a, b)$. Per $d = -3$ i punti vuoti sono gli interi esterni a $\mathbb{Z}[\sqrt{-3}]$.
:::

La dimostrazione dà un criterio: $x$ è intero esattamente quando la sua traccia e la sua norma sono interi. Per $s = 0$ il criterio vale comunque, poiché allora $t = 2x$ e $n = x^2$, e un razionale $x$ con $x^2 \in \mathbb{Z}$ è un intero.

::: algorithm alg:intx-quadratic (È $(a + b\sqrt d)/c$ intero su $\mathbb{Z}$?)
Ingressi: interi $a, b, c, d$ con $c > 0$ e $d$ non quadrato. Uscita: la traccia $t$ e la norma $n$ di $x = (a + b\sqrt d)/c$, e la risposta: $x$ è intero su $\mathbb{Z}$ oppure no.

```go file=examples/A7/integral/integral.go region=quadratic
t = Trace(x) // the sum of x and its conjugate
n = Norm(x)  // the product of x and its conjugate
// x is a root of the monic X^2 - tX + n, and x is integral exactly when t and n are integers
return t, n, t.IsInt() && n.IsInt()
```
:::

I test in `examples/A7/integral` trovano $t = n = 1$ per $\omega$, la norma $\tfrac34$ per $\sqrt{-3}/2$ e la norma $\tfrac32$ per $(1 + \sqrt{-5})/2$. Eseguono anche il programma su ogni $(a + b\sqrt d)/c$ con $c \le 6$ e $\lvert a \rvert, \lvert b \rvert \le 12$, per quindici valori di $d$, e confrontano la risposta con l'@eq:intx-quadratic.

## La chiusura integrale è locale

::: proposition prop:intx-normal-local (Chiusura integrale e localizzazione)
1. Sia $A \subseteq B$, sia $C$ la chiusura integrale di $A$ in $B$ e sia $S \subseteq A$ un insieme moltiplicativo. Allora $S^{-1}C$ è la chiusura integrale di $S^{-1}A$ in $S^{-1}B$.
2. Per un dominio $A$ le seguenti condizioni sono equivalenti: $A$ è integralmente chiuso; $A_{\mathfrak{p}}$ è integralmente chiuso per ogni primo $\mathfrak{p}$; $A_{\mathfrak{m}}$ è integralmente chiuso per ogni ideale massimale $\mathfrak{m}$.
:::

::: proof
1. La localizzazione conserva le applicazioni iniettive (@prop:injf-localization-exact), quindi $S^{-1}A \subseteq S^{-1}C \subseteq S^{-1}B$. Supponiamo che $c \in C$ soddisfi l'@eq:intx-integral-equation e sia $s \in S$. Dividendo per $s^n$ si ottiene
$$ \Bigl(\frac cs\Bigr)^n + \frac{a_1}{s}\Bigl(\frac cs\Bigr)^{n-1} + \dots + \frac{a_n}{s^n} = 0 , $$
quindi $c/s$ è intero su $S^{-1}A$. Viceversa, sia $b/s \in S^{-1}B$ intero su $S^{-1}A$, con un'equazione i cui coefficienti hanno denominatori $s_1, \dots, s_n$. Moltiplichiamola per $(st)^n$ con $t = s_1 \cdots s_n$. Si ottiene $(tb)^n + \alpha_1 (tb)^{n-1} + \dots + \alpha_n = 0$ in $S^{-1}B$ con $\alpha_i \in A$. Dunque un $u \in S$ annulla il membro sinistro in $B$, per l'@eq:lclz-equivalence. Moltiplicando per $u^{n-1}$ si mostra che $utb$ è una radice di $X^n + u\alpha_1 X^{n-1} + \dots + u^n \alpha_n$. Dunque $utb \in C$, e $b/s = utb/(uts) \in S^{-1}C$.
2. Sia $K$ il campo delle frazioni di $A$ e $C$ la chiusura integrale di $A$ in $K$. Per un primo $\mathfrak{p}$ e $S = A \setminus \mathfrak{p}$ si ha $S^{-1}K = K$, quindi per il punto 1 la chiusura integrale di $A_{\mathfrak{p}}$ è $C_{\mathfrak{p}}$. Se $C = A$, allora $C_{\mathfrak{p}} = A_{\mathfrak{p}}$ per ogni $\mathfrak{p}$. La seconda condizione implica la terza. Se $C_{\mathfrak{m}} = A_{\mathfrak{m}}$ per ogni ideale massimale $\mathfrak{m}$, allora l'$A$-modulo $C/A$ ha $(C/A)_{\mathfrak{m}} = C_{\mathfrak{m}}/A_{\mathfrak{m}} = 0$, quindi $C/A = 0$ per la @prop:lclz-exact-local.
:::

::: lean prop:intx-normal-local
:::

Dunque tra i domini, essere integralmente chiuso è una proprietà locale (@def:lclz-local-property), come annunciato nel Capitolo 2. L'anello deve essere un dominio fin dall'inizio: gli anelli locali di $k \times k$ sono campi, ma $k \times k$ non è un dominio. Il Capitolo 10 usa questo fatto per ridurre le domande sugli anelli degli interi agli anelli locali.

::: check chk:intx-closure
1. $(3 + \sqrt{-7})/2$ è intero su $\mathbb{Z}$? E $(1 + \sqrt{-7})/4$?
2. Quali tra $\mathbb{Z}[\sqrt 3]$, $\mathbb{Z}[\sqrt{13}]$ e $\mathbb{Z}[\sqrt{-6}]$ sono integralmente chiusi?
3. Dimostra che $\mathbb{Z}_{(2)}[\sqrt{-3}]$ non è integralmente chiuso, mentre $\mathbb{Z}_{(3)}[\sqrt{-3}]$ lo è. Usa il punto 1 della @prop:intx-normal-local.
:::
