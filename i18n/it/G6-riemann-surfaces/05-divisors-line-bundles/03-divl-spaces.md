---
title: Lo spazio L(D)
source: content/G6-riemann-surfaces/05-divisors-line-bundles/03-divl-spaces.md
source_hash: "24cf3fb9"
translator: agent
reviewed_by: ""
---

Un divisore può servire come elenco di permessi: in ogni punto dice quanto può essere grande l'ordine di un polo, o quanto deve esserlo quello di uno zero.

## Definizione e prime proprietà

::: definition def:divl-space (Lo spazio L(D))
Sia $D$ un divisore sulla superficie di Riemann compatta $X$. Lo **spazio di Riemann-Roch** di $D$ è
$$ L(D) = \{ f : f \text{ è una funzione meromorfa non nulla su } X \text{ con } \operatorname{div} f + D \geq 0 \} \cup \{ 0 \} . $$ {#eq:divl-space}
La sua dimensione come spazio vettoriale complesso si indica con $l(D)$.
:::

::: lean def:divl-space
:::

Sia $D = \sum_p n_p \, p$. Una funzione $f \neq 0$ appartiene a $L(D)$ se $\operatorname{ord}_p f \geq - n_p$ per ogni $p$. Dove $n_p > 0$ è ammesso un polo di ordine al più $n_p$. Dove $n_p < 0$ è richiesto uno zero di ordine almeno $- n_p$. In tutti gli altri punti $f$ deve essere olomorfa. Poiché $\operatorname{ord}_p(f + g) \geq \min(\operatorname{ord}_p f, \operatorname{ord}_p g)$ quando $f$, $g$ e $f + g$ non sono $0$, $L(D)$ è uno spazio vettoriale. Se $D \leq E$, allora $L(D) \subseteq L(E)$. Per $D = 0$ è formato dalle funzioni olomorfe, quindi $L(0) = \mathbb{C}$ e $l(0) = 1$.

::: theorem thm:divl-dimension-bound (Prime maggiorazioni per l(D)) {lean="none: the proof needs that a principal divisor has degree 0, which rests on the degree of a holomorphic map that Mathlib does not have"}
Siano $D$ ed $E$ divisori sulla superficie di Riemann compatta $X$.

1. Se $D \sim E$, allora $l(D) = l(E)$.
2. Se $\deg D < 0$, allora $L(D) = 0$.
3. Per ogni punto $p$, $L(D - p)$ è un sottospazio di $L(D)$, e $\dim L(D)/L(D - p) \leq 1$.
4. Se $\deg D \geq 0$, allora $l(D) \leq \deg D + 1$.
:::

::: proof
1. Sia $D = E + \operatorname{div} h$. Per $f \neq 0$ si ha $\operatorname{div}(f h) + E = \operatorname{div} f + D$. Quindi l'applicazione $f \mapsto f h$ manda $L(D)$ in $L(E)$, e la divisione per $h$ è l'applicazione inversa.
2. Se $f \in L(D)$ non è $0$, allora $0 \leq \deg(\operatorname{div} f + D) = \deg D$ per il @thm:divl-principal-degree.
3. Sia $n = D(p)$ e sia $z$ una carta centrata in $p$. Ogni $f \in L(D)$ è $c z^{-n} + (\text{potenze superiori di } z)$ vicino a $p$, con un numero $c = c(f)$ che può essere $0$. L'applicazione $f \mapsto c(f)$ è lineare, e il suo nucleo è $L(D - p)$. Quindi il quoziente ha dimensione al più $1$.
4. Sia $d = \deg D$ e scegli un punto qualsiasi $p$. Per la parte 2, $L(D - (d + 1) p) = 0$. Per la parte 3, ognuno dei $d + 1$ passi da $D - (d + 1) p$ a $D$ aggiunge al più $1$ alla dimensione. Quindi $l(D) \leq d + 1$, e in particolare $L(D)$ ha dimensione finita.
:::

Quindi $l(D)$ dipende solo dalla classe di $D$. La maggiorazione della parte 4 è raggiunta sulla sfera. Per l'@exr:divl-dimension-equality non è raggiunta per nessun divisore di grado positivo su nessuna altra superficie.

## La sfera

::: proposition prop:divl-sphere-spaces (Gli spazi sulla sfera) {lean="none: the spaces L(D) on the Riemann sphere need the sphere as a complex manifold, which Mathlib does not have"}
Per $n \geq 0$ lo spazio $L(n \infty)$ su $\mathbb{P}^1$ è formato dai polinomi di grado al più $n$. Per ogni divisore $D$ su $\mathbb{P}^1$ di grado $d \geq 0$, $l(D) = d + 1$.
:::

::: proof
Una funzione in $L(n \infty)$ è razionale senza poli in $\mathbb{C}$, quindi è un polinomio. Il suo ordine in $\infty$ è meno il suo grado. Questo dimostra la prima affermazione, e $l(n \infty) = n + 1$. Per la @prop:divl-sphere-classes, $D \sim d \, \infty$. Ora usa la parte 1 del @thm:divl-dimension-bound.
:::

## Il toro

::: proposition prop:divl-torus-spaces (Gli spazi su un toro) {lean="none: the proof needs the count of the zeros and the poles of an elliptic function, which Mathlib does not have"}
Sia $X = \mathbb{C}/\Lambda$.

1. $L(0) = L([0]) = \mathbb{C}$. Per $n \geq 2$ le funzioni $1, \wp, \wp', \dots, \wp^{(n - 2)}$ formano una base di $L(n [0])$. Quindi $l(n [0]) = n$ per $n \geq 1$.
2. Per ogni divisore $D$ di grado $n \geq 1$, $l(D) = n$. Se $\deg D = 0$, allora $l(D) = 1$ quando $D$ è principale, e $l(D) = 0$ altrimenti.
:::

::: proof
1. Una funzione in $L([0])$ ha al più un polo semplice, quindi è costante per il @cor:ell-no-order-one. Sia $n \geq 2$. La funzione $\wp^{(k)}$ ha un polo di ordine $k + 2$ in $[0]$ e nessun altro polo. Quindi queste $n$ funzioni appartengono a $L(n [0])$, e sono linearmente indipendenti, poiché i loro ordini in $[0]$ sono diversi. Sia $f \in L(n [0])$ con un polo di ordine $m \geq 2$ in $[0]$. Sottraendo un multiplo di $\wp^{(m - 2)}$ si abbassa l'ordine del polo. Dopo un numero finito di passi il polo ha ordine al più $1$, e il resto è costante. Quindi le funzioni generano $L(n [0])$.
2. Sia $n \geq 1$ e scegli $b \in \mathbb{C}/\Lambda$ con $n b = S(D)$. Allora $D - n [b]$ ha grado $0$ e somma $0$, quindi $D \sim n [b]$ per la @prop:divl-torus-classes. L'applicazione $f(z) \mapsto f(z + b)$ è un isomorfismo $L(n [b]) \to L(n [0])$, quindi $l(D) = n$. Sia $\deg D = 0$ e sia $f \in L(D)$ non nulla. Allora $\operatorname{div} f + D$ è effettivo di grado $0$, quindi è $0$, e $D = \operatorname{div}(1/f)$ è principale. In tal caso $l(D) = l(0) = 1$.
:::

Sul toro $l(D) = \deg D$ per grado positivo, uno in meno che sulla sfera.

## Superfici iperellittiche

Sia $h$ un polinomio di grado $2g + 1$ con radici distinte, $g \geq 1$, e sia $X$ la superficie compatta $y^2 = h(x)$ di genere $g$. Ha un punto $\infty$ sopra $x = \infty$. Nelle carte @eq:sdf-hyperelliptic-charts la funzione $v$ è una carta lì, $u = 1/x$ ha ordine $2$ e $y = v/u^{g + 1}$ ha ordine $1 - 2(g + 1)$. Quindi
$$ \operatorname{ord}_\infty x = -2 , \qquad \operatorname{ord}_\infty y = -(2g + 1) . $$ {#eq:divl-hyperelliptic-orders}

::: proposition prop:divl-hyperelliptic-basis (Funzioni con poli solo all'infinito) {lean="none: the proof needs the orders of x and y at the points of y² = h(x), read in charts that Mathlib does not have"}
Sia $X$ la superficie $y^2 = h(x)$ con $\deg h = 2g + 1$. Le funzioni meromorfe su $X$ senza poli fuori da $\infty$ sono le funzioni $a(x) + b(x) \, y$ con polinomi $a$ e $b$. Per $n \geq 0$ le funzioni
$$ x^i y^j , \qquad i \geq 0 , \quad j \in \{ 0, 1 \} , \quad 2i + (2g + 1) j \leq n , $$ {#eq:divl-hyperelliptic-basis}
formano una base di $L(n \infty)$.
:::

::: proof
Sia $\sigma(x, y) = (x, -y)$, che si estende a un'applicazione biolomorfa di $X$ con $\sigma(\infty) = \infty$. Sia $f$ meromorfa senza poli fuori da $\infty$. Allora $A = \frac{1}{2} (f + f \circ \sigma)$ e $B = \frac{1}{2} (f - f \circ \sigma)$ non hanno poli fuori da $\infty$, $f = A + B$, $A \circ \sigma = A$ e $B \circ \sigma = - B$.

*La parte $A$ è un polinomio in $x$.* Per $t \in \mathbb{C}$ i punti con $x = t$ sono scambiati da $\sigma$, quindi $A$ ha un valore $a(t)$ su di essi. Dove $h(t) \neq 0$, $x$ è una carta, quindi $a$ è olomorfa vicino a $t$. Vicino a una radice $t_0$ di $h$ la funzione $a$ è limitata, poiché $A$ è continua nel punto sopra $t_0$ e $x$ è un rivestimento ramificato, quindi i punti sopra $t$ tendono a questo punto per $t \to t_0$. Per il teorema di Riemann sulle singolarità eliminabili $a$ è olomorfa su $\mathbb{C}$. Poiché $A$ ha al più un polo in $\infty$, $|a(t)| \leq C |t|^m$ per $|t|$ grande per certi $C$ e $m$. Quindi $a$ è un polinomio, per le disuguaglianze di Cauchy.

*La parte $B$ è $b(x) \, y$.* In un punto con $y = 0$ si ha $B = B \circ \sigma = - B$, quindi $B$ si annulla lì, mentre $y$ ha uno zero semplice. Quindi $B/y$ non ha poli fuori da $\infty$. È invariante per $\sigma$, quindi è un polinomio $b(x)$ per la prima parte.

*La base.* Per l'@eq:divl-hyperelliptic-orders $x^i$ ha l'ordine pari $-2i$ in $\infty$ e $x^i y$ ha l'ordine dispari $-2i - 2g - 1$. Quindi le funzioni $x^i y^j$ con $j \leq 1$ hanno ordini diversi in $\infty$. Perciò l'ordine di una combinazione lineare è il minimo degli ordini dei suoi termini, e la combinazione appartiene a $L(n \infty)$ esattamente quando ci sta ogni suo termine. Lo stesso fatto mostra che le funzioni sono linearmente indipendenti.
:::

La @fig:divl-pole-orders conta queste funzioni per $g = 2$, cioè per $y^2 = x^5 - 1$. Gli ordini di polo possibili in $\infty$ sono $2i + 5j$, cioè $0, 2, 4, 5, 6, 7, \dots$, e gli ordini $1$ e $3$ non compaiono. Quindi
$$ l(n \infty) = 1, 1, 2, 2, 3, 4, 5 \qquad \text{per } n = 0, 1, \dots, 6 . $$ {#eq:divl-genus-two-dimensions}

::: figure fig:divl-pole-orders {fig=g6-divl-pole-orders width=0.85}
Le funzioni $x^i y^j$ su $y^2 = x^5 - 1$ come punti $(i, j)$, con accanto l'ordine $2i + 5j$ del polo in $\infty$. La retta obliqua è $2i + 5j = 7$. I sei punti su di essa e alla sua sinistra sono la base $1, x, x^2, x^3, y, xy$ di $L(7 \infty)$.
:::

Per $n = 3$ la maggiorazione del @thm:divl-dimension-bound è $4$, ma $l(3 \infty) = 2$. Per $n \geq 2g - 1$ la base @eq:divl-hyperelliptic-basis ha $n + 1 - g$ elementi, quindi la maggiorazione è troppo grande esattamente di $g$. L'@exr:divl-compute lo verifica per $g = 2$, e il Capitolo 6 lo spiega per ogni superficie compatta.

::: algorithm alg:divl-basis (Una base di $L(n \infty)$ su $y^2 = h(x)$)
In ingresso: il genere $g \geq 1$ della superficie $y^2 = h(x)$ con $\deg h = 2g + 1$, e un intero $n$.

In uscita: le coppie $(i, j)$ per cui le funzioni $x^i y^j$ formano una base di $L(n \infty)$, in ordine crescente dell'ordine del polo $2i + (2g + 1) j$ in $\infty$.

1. Per $m = 0, 1, \dots, n$: se $m$ è pari, restituisci $(m/2, 0)$.
2. Se $m$ è dispari e $m \geq 2g + 1$, restituisci $((m - 2g - 1)/2, 1)$.
:::

::: lean alg:divl-basis
:::

Nel passo 2 non viene restituita nessuna coppia per i valori dispari $m < 2g + 1$. Sono i $g$ numeri $1, 3, \dots, 2g - 1$, le lacune nell'elenco degli ordini dei poli. La funzione `Basis` del pacchetto Go `divisors` fa questo calcolo.

```go file=examples/G6/divisors/divisors.go region=basis
// Monomial is the function x^I y^J on a surface y^2 = h(x).
type Monomial struct{ I, J int }

// Pole returns the order of the pole of m at oo when deg h = 2g + 1.
func (m Monomial) Pole(g int) int { return 2*m.I + (2*g+1)*m.J }

// Basis returns the functions x^i y^j that form a basis of L(n oo) on
// y^2 = h(x) with deg h = 2g + 1, by increasing order of the pole.
func Basis(g, n int) []Monomial {
    var b []Monomial
    for m := 0; m <= n; m++ {
        if m%2 == 0 {
            b = append(b, Monomial{m / 2, 0})
        } else if m >= 2*g+1 {
            b = append(b, Monomial{(m - 2*g - 1) / 2, 1})
        }
    }
    return b
}
```

## Zeri con la norma

Per una funzione $f = a(x) + b(x) \, y \neq 0$ la norma $N = f \cdot (f \circ \sigma) = a^2 - b^2 h$ è un polinomio in $x$. Permette di trovare gli zeri di $f$. Supponi che $a$ e $b$ non abbiano radici comuni, e sia $r$ una radice di $N$ di molteplicità $k$. Se $b(r) = 0$, allora $a(r)^2 = N(r) = 0$, il che è escluso. Quindi $b(r) \neq 0$, e $f$ si annulla sopra $x = r$ nel punto $P = (r, - a(r)/b(r))$ e in nessun altro punto. Se $h(r) \neq 0$, allora $f(\sigma(P)) \neq 0$ e $x - r$ ha ordine $1$ in $P$, quindi $\operatorname{ord}_P f = \operatorname{ord}_P N(x) = k$. Se $h(r) = 0$, allora $\sigma(P) = P$ e $x - r$ ha ordine $2$ in $P$, quindi $2 \operatorname{ord}_P f = 2k$ e di nuovo $\operatorname{ord}_P f = k$. In tutti e due i casi $P$ è uno zero di ordine $k$.

::: algorithm alg:divl-divisor (Il divisore di una funzione) {lean="none: this library has only the orders of functions of x, not the case a + b y"}
In ingresso: una funzione razionale $p/q$ su $\mathbb{P}^1$ con polinomi $p$ e $q$ non nulli, oppure una funzione $a(x) + b(x) \, y \neq 0$ su $y^2 = h(x)$, dove $\deg h = 2g + 1$ e $h$ ha radici distinte. Tutti i coefficienti sono razionali.

In uscita: il divisore, come elenco di punti con ordini.

1. Per $p/q$: dividi $p$ e $q$ per il loro massimo comun divisore. Restituisci le radici di $p$ con le loro molteplicità, le radici di $q$ con le molteplicità negative, e $\infty$ con l'ordine $\deg q - \deg p$.
2. Per $a + b y$: sia $G$ il massimo comun divisore di $a$ e $b$, e $a = G a_1$, $b = G b_1$.
3. Per ogni radice $r$ di $G$ di molteplicità $m$: se $h(r) \neq 0$, aggiungi $m$ agli ordini in tutti e due i punti $(r, \pm \sqrt{h(r)})$. Se $h(r) = 0$, aggiungi $2m$ all'ordine in $(r, 0)$.
4. Per ogni radice $r$ di $N_1 = a_1^2 - b_1^2 h$ di molteplicità $k$: aggiungi $k$ all'ordine in $(r, - a_1(r)/b_1(r))$.
5. Restituisci i punti dei passi 3 e 4 con i loro ordini, e $\infty$ con l'ordine $- \max(2 \deg a, \, 2 \deg b + 2g + 1)$, dove un polinomio nullo è escluso dal massimo.
:::

Il programma calcola in modo esatto i massimi comuni divisori e le molteplicità, e in modo numerico solo le radici. Per esempio, $f = x - 1 + y$ su $y^2 = x^5 - 1$ ha la norma
$$ (x - 1)^2 - x^5 + 1 = - (x - 1)(x^4 + x^3 + x^2 + 2) . $$
Quindi $f$ ha zeri semplici in $Q_0 = (1, 0)$ e nei quattro punti $(r, 1 - r)$ con $r^4 + r^3 + r^2 + 2 = 0$, e un polo di ordine $5$ in $\infty$.

::: check chk:divl-spaces
1. Trova basi di $L(2 [0])$ e di $L(\infty - [1])$ su $\mathbb{P}^1$.
2. Su un toro sia $a \neq 0$. Trova una funzione che generi lo spazio $L([a] + [-a] - 2 [0])$.
3. Su $y^2 = x^5 - 1$ trova $l(2 \infty - P_+)$ e $l(2 \infty - P_+ - P_-)$.
:::
