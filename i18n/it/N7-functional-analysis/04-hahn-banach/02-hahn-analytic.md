---
title: La forma analitica
source: content/N7-functional-analysis/04-hahn-banach/02-hahn-analytic.md
source_hash: "7dd7a3dd"
translator: agent
reviewed_by: ""
---

La norma di un'estensione è controllata dalla disuguaglianza $F(x) \le \lVert f \rVert \lVert x \rVert$. Il membro di destra non è lineare in $x$, ma conserva due proprietà di una funzione lineare: è subadditiva ed è omogenea per fattori positivi. Hahn e Banach scoprirono che queste due proprietà sono tutto ciò che serve alla dimostrazione. Le note di N3 promettevano i teoremi di Hahn e Banach, e questa sezione dimostra il primo.

## Funzionali sublineari

::: definition def:hahn-sublinear (Funzionale sublineare)
Sia $X$ uno spazio vettoriale reale. Un **funzionale sublineare** su $X$ è un'applicazione $p \colon X \to \mathbb{R}$ tale che
$$ p(x + y) \le p(x) + p(y) \quad \text{e} \quad p(t x) = t \, p(x) $$
per ogni $x, y \in X$ e per ogni reale $t \ge 0$.
:::

::: lean def:hahn-sublinear
:::

Una seminorma su $X$ è un'applicazione $p \colon X \to [0, \infty)$ con $p(x + y) \le p(x) + p(y)$ e $p(t x) = |t| \, p(x)$. È simile a una norma, ma può valere $p(x) = 0$ anche per $x \ne 0$. Ogni seminorma è sublineare, quindi ogni norma è sublineare. Ogni funzionale lineare è sublineare. Su $\mathbb{R}^n$ l'applicazione $p(x) = \max(x_1, \dots, x_n)$ è sublineare e assume anche valori negativi. Su $\ell^\infty$ l'applicazione $p(x) = \limsup_k x_k$ è sublineare, poiché il limite superiore di una somma è al più la somma dei limiti superiori. La somma di due funzionali sublineari è sublineare, e anche il loro massimo.

Ogni $p$ sublineare soddisfa $p(0) = 0$, per $t = 0$. Da $0 = p(x - x) \le p(x) + p(-x)$ si ricava $-p(-x) \le p(x)$. Una $F$ lineare con $F \le p$ soddisfa inoltre $F(x) = -F(-x) \ge -p(-x)$. Quindi
$$ -p(-x) \le F(x) \le p(x) \quad \text{per ogni } x . $$
Per una norma questo significa $|F(x)| \le \lVert x \rVert$. Il grafico di una $p$ sublineare su $\mathbb{R}^2$ è un cono convesso con vertice nell'origine. Una $F$ lineare con $F \le p$ ha come grafico un piano passante per l'origine, e questo piano sta sotto il cono, come nella @fig:hahn-sublinear.

::: figure fig:hahn-sublinear {fig=n7-hahn-sublinear width=0.6}
Il grafico del funzionale sublineare $p(x, y) = \lVert (x, y) \rVert_2$ è un cono, e il grafico del funzionale lineare $F(x, y) = 0.5 x + 0.3 y$ è un piano. Il piano sta sotto il cono, poiché $F(x, y) \le \sqrt{0.34} \, \lVert (x, y) \rVert_2$, e i due grafici si incontrano solo nell'origine.
:::

## Un passo dell'estensione

La dimostrazione estende $f$ di una dimensione alla volta. La proposizione seguente determina tutti i valori che un passo può dare.

::: proposition prop:hahn-one-step (Un passo)
Sia $p$ un funzionale sublineare su uno spazio vettoriale reale $X$, sia $M$ un sottospazio e sia $f$ un funzionale lineare su $M$ con $f \le p$ su $M$. Sia $x_0 \in X$ con $x_0 \notin M$ e sia
$$ a = \sup_{y \in M} \big( f(y) - p(y - x_0) \big) , \qquad b = \inf_{z \in M} \big( p(z + x_0) - f(z) \big) . $$
Allora $a$ e $b$ sono numeri reali con $a \le b$. Per $c$ reale, il funzionale $F(m + t x_0) = f(m) + t c$ su $M + \mathbb{R} x_0$ soddisfa $F \le p$ esattamente quando $a \le c \le b$.
:::

::: proof
Siano $y, z \in M$. Allora
$$ f(y) + f(z) = f(y + z) \le p(y + z) = p\big( (y - x_0) + (z + x_0) \big) \le p(y - x_0) + p(z + x_0) . $$
Quindi $f(y) - p(y - x_0) \le p(z + x_0) - f(z)$. Il membro di sinistra non dipende da $z$ e quello di destra non dipende da $y$. Prendiamo l'estremo superiore rispetto a $y$ e l'estremo inferiore rispetto a $z$. Ogni membro è limitato da un valore dell'altro, quindi $a$ e $b$ sono reali e $a \le b$.

Ogni vettore di $M + \mathbb{R} x_0$ ha una e una sola forma $m + t x_0$ con $m \in M$, poiché $x_0 \notin M$. Quindi $F$ è ben definito e lineare. La condizione $F \le p$ dice che $f(m) + t c \le p(m + t x_0)$ per ogni $m \in M$ e ogni reale $t$. Per $t = 0$ è $f \le p$ su $M$, che vale. Per $t > 0$, dividi per $t$ e poni $z = m/t$. La condizione diventa $f(z) + c \le p(z + x_0)$ per ogni $z \in M$, cioè $c \le b$. Per $t < 0$, dividi per $s = -t > 0$ e poni $y = m/s$. La condizione diventa $f(y) - c \le p(y - x_0)$ per ogni $y \in M$, cioè $c \ge a$. Quindi $F \le p$ esattamente quando $a \le c \le b$.
:::

::: lean prop:hahn-one-step
:::

Per l'esempio iniziale prendi $X = \mathbb{R}^2$, $M$ il primo asse, $f(t, 0) = t$, $x_0 = (0, 1)$ e $p$ la norma. Con $z = y = (t, 0)$ i due estremi sono
$$ b = \inf_t \big( p(t, 1) - t \big) , \qquad a = \sup_t \big( t - p(t, -1) \big) . $$
Per $\lVert \cdot \rVert_1$ si ha $p(t, 1) - t = |t| + 1 - t \ge 1$, con uguaglianza per $t \ge 0$, quindi $b = 1$, e nello stesso modo $a = -1$. Per $\lVert \cdot \rVert_2$ si ha $\sqrt{t^2 + 1} - t > 0$, con limite $0$ per $t \to \infty$, quindi $b = 0$. Nello stesso modo $a = 0$. La @fig:hahn-one-step mostra le due curve.

::: figure fig:hahn-one-step {fig=n7-hahn-one-step width=0.95}
La curva superiore è $p(t, 1) - t$ e quella inferiore è $t - p(t, -1)$, per $\lVert \cdot \rVert_1$ a sinistra e $\lVert \cdot \rVert_2$ a destra. I valori ammissibili di $c$ stanno sopra la curva inferiore e sotto la curva superiore per ogni $t$. Per $\lVert \cdot \rVert_1$ formano la striscia $[-1, 1]$. Per $\lVert \cdot \rVert_2$ le due curve tendono a $0$ dai due lati, e resta solo $c = 0$.
:::

## Calcolo di un passo

In $\mathbb{R}^n$, un funzionale sublineare della forma $p(x) = \max_j \langle u_j, x \rangle$ con un numero finito di vettori $u_1, \dots, u_r$ si dice poliedrale. Le norme $\lVert \cdot \rVert_1$ e $\lVert \cdot \rVert_\infty$ sono poliedrali. Per esempio, $\lVert x \rVert_1$ su $\mathbb{R}^2$ è il massimo di $\pm x_1 \pm x_2$. Per un $p$ poliedrale e una retta $M = \mathbb{R} m$, l'intervallo della @prop:hahn-one-step ha una formula finita.

Sia $f(t m) = t \varphi$. Siano $a_j = \langle u_j, m \rangle - \varphi$ e $b_j = \langle u_j, x_0 \rangle$. Allora
$$ p(t m + x_0) - t \varphi = \max_j (a_j t + b_j) , \qquad t \varphi - p(t m - x_0) = - \max_j (a_j t - b_j) . $$
Quindi entrambi gli estremi dell'intervallo sono il minimo di una funzione $g(t) = \max_j (a_j t + \beta_j)$, con $\beta_j = b_j$ per $b$ e $\beta_j = -b_j$ per $-a$. La condizione $f \le p$ su $M$ dice che $t \varphi \le \max_j \langle u_j, m \rangle t$ per ogni reale $t$. Quindi qualche $a_j \ge 0$ e qualche $a_k \le 0$.

La funzione $g$ è convessa e lineare a tratti, con la pendenza massima $\ge 0$ e la pendenza minima $\le 0$. Quindi è limitata inferiormente e raggiunge il minimo in un punto $t_*$. In $t_*$ i tratti che raggiungono il valore $g(t_*)$ comprendono uno con pendenza $\ge 0$ e uno con pendenza $\le 0$, altrimenti uno spostamento piccolo di $t$ abbasserebbe $g$. Se uno di essi ha pendenza $0$, allora $g(t_*) = \beta_j$. Altrimenti un tratto crescente $j$ e un tratto decrescente $k$ si intersecano in $t_*$, e $g(t_*)$ è il loro valore comune
$$ v_{jk} = \frac{a_j \beta_k - a_k \beta_j}{a_j - a_k} . $$
Viceversa $g \ge \beta_j$ per ogni $j$ con $a_j = 0$, e $g \ge v_{jk}$ per ogni coppia con $a_j > 0 > a_k$, poiché il massimo dei due tratti è minimo nel loro punto di intersezione. Quindi $\min g$ è il massimo di questi numeri.

::: algorithm alg:hahn-one-step (Un passo per un funzionale sublineare poliedrale)
1. dati i vettori $u_1, \dots, u_r$ in $\mathbb{R}^n$, un vettore $m \ne 0$, un numero $\varphi$ con $\min_j \langle u_j, m \rangle \le \varphi \le \max_j \langle u_j, m \rangle$, e $x_0 \notin \mathbb{R} m$
2. poni $a_j = \langle u_j, m \rangle - \varphi$ e $b_j = \langle u_j, x_0 \rangle$ per ogni $j$
3. per i numeri $\beta_j$, sia $\mu(\beta)$ il massimo dei $\beta_j$ con $a_j = 0$ e dei $v_{jk}$ con $a_j > 0 > a_k$
4. restituisci l'intervallo $[-\mu(-b), \mu(b)]$
:::

```go file=examples/N7/hahnbanach/hahnbanach.go region=infmax
best := math.Inf(-1)
for j := range a {
    if a[j] == 0 {
        best = math.Max(best, b[j])
    }
    for k := range a {
        if a[j] > 0 && a[k] < 0 {
            // the value where the rising piece j meets the falling piece k
            best = math.Max(best, (a[j]*b[k]-a[k]*b[j])/(a[j]-a[k]))
        }
    }
}
return best
```

```go file=examples/N7/hahnbanach/hahnbanach.go region=onestep
a := make([]float64, len(u))
b := make([]float64, len(u))
nb := make([]float64, len(u))
for j, uj := range u {
    var um, ux float64
    for i := range uj {
        um += uj[i] * m[i]
        ux += uj[i] * x0[i]
    }
    a[j], b[j], nb[j] = um-phi, ux, -ux
}
hi = infMax(a, b)   // inf over t of p(t m + x0) - t phi
lo = -infMax(a, nb) // sup over t of t phi - p(t m - x0)
return lo, hi
```

Per l'esempio iniziale con $\lVert \cdot \rVert_1$, i quattro vettori $(\pm 1, \pm 1)$, $m = (1, 0)$, $\varphi = 1$ e $x_0 = (0, 1)$ danno l'intervallo $[-1, 1]$. Con $\lVert \cdot \rVert_\infty$, i quattro vettori $(\pm 1, 0)$ e $(0, \pm 1)$ danno $[0, 0]$. Entrambi si accordano con l'@ex:hahn-plane. Il programma usa ogni coppia di tratti una volta sola, quindi fa circa $r^2$ passi.

## Il teorema

L'estensione di un passo non fallisce mai, poiché il suo intervallo non è mai vuoto. Per raggiungere tutto $X$ servono in generale infiniti passi, e il lemma di Zorn (@thm:fld-zorn) li mette insieme.

::: theorem thm:hahn-dominated (Teorema di Hahn-Banach)
Sia $p$ un funzionale sublineare su uno spazio vettoriale reale $X$, sia $M$ un sottospazio di $X$ e sia $f$ un funzionale lineare su $M$ con $f \le p$ su $M$. Allora esiste un funzionale lineare $F$ su $X$ con $F = f$ su $M$ e $F \le p$ su $X$.
:::

::: proof
Sia $\mathcal{P}$ l'insieme delle coppie $(N, g)$, dove $N$ è un sottospazio con $M \subseteq N$ e $g$ è un funzionale lineare su $N$ con $g = f$ su $M$ e $g \le p$ su $N$. Scrivi $(N, g) \preceq (N', g')$ quando $N \subseteq N'$ e $g' = g$ su $N$. Questo è un ordine parziale su $\mathcal{P}$, e $(M, f) \in \mathcal{P}$.

Sia $\mathcal{C}$ una catena in $\mathcal{P}$. Se $\mathcal{C}$ è vuota, $(M, f)$ è un maggiorante. Altrimenti sia $N_1$ l'unione dei sottospazi $N$ delle coppie in $\mathcal{C}$. Due vettori qualsiasi di $N_1$ appartengono a un sottospazio $N$ della catena, poiché la catena è totalmente ordinata. Quindi $N_1$ è un sottospazio. Per $x \in N_1$ poni $g_1(x) = g(x)$ per una qualsiasi coppia $(N, g)$ della catena con $x \in N$. Due coppie di questo tipo sono confrontabili, quindi danno lo stesso valore. Allo stesso modo $g_1$ è lineare, $g_1 = f$ su $M$ e $g_1 \le p$. Quindi $(N_1, g_1) \in \mathcal{P}$ è un maggiorante di $\mathcal{C}$.

Per il lemma di Zorn, $\mathcal{P}$ ha un elemento massimale $(N, g)$. Supponi $N \ne X$ e sia $x_0 \in X$ con $x_0 \notin N$. La @prop:hahn-one-step estende $g$ a $N + \mathbb{R} x_0$ sotto $p$. Questo dà un elemento più grande di $\mathcal{P}$, in contraddizione con la massimalità. Quindi $N = X$, e $F = g$ è il funzionale che cerchiamo.
:::

::: lean thm:hahn-dominated
:::

Il @thm:hahn-dominated è il **teorema di Hahn-Banach** nella sua forma analitica. La dimostrazione non dà una formula per $F$ e in generale $F$ non è unico.

## Spazi separabili

Quando $X$ è uno spazio normato separabile, basta un'infinità numerabile di passi, e il lemma di Zorn non serve.

::: proposition prop:hahn-separable-case (Spazi separabili)
Sia $X$ uno spazio normato separabile, sia $M$ un sottospazio e sia $f \in M^*$. Allora esiste $F \in X^*$ con $F = f$ su $M$ e $\lVert F \rVert = \lVert f \rVert$. La dimostrazione non usa nessuna forma dell'assioma di scelta.
:::

::: proof
Sia $p(x) = \lVert f \rVert \lVert x \rVert$. Allora $p$ è sublineare e $f \le p$ su $M$. Sia $(x_n)_{n \ge 1}$ una successione densa in $X$. Poni $M_0 = M$ e $f_0 = f$, e poni $M_n = M_{n-1} + \mathbb{R} x_n$. Se $x_n \in M_{n-1}$, poni $f_n = f_{n-1}$. Altrimenti sia $f_n$ l'estensione della @prop:hahn-one-step con $c = b$, l'estremo superiore dell'intervallo. Allora $f_n \le p$ su $M_n$ e $f_n = f_{n-1}$ su $M_{n-1}$.

L'unione $D$ dei sottospazi $M_n$ è un sottospazio, e gli $f_n$ definiscono un unico funzionale lineare $F_0$ su $D$ con $F_0 \le p$. Quindi $|F_0(x)| \le \lVert f \rVert \lVert x \rVert$ su $D$. Il sottospazio $D$ contiene ogni $x_n$, quindi è denso in $X$. Per la Sezione 4.1, $F_0$ ha un'estensione $F \in X^*$ con $\lVert F \rVert = \lVert F_0 \rVert \le \lVert f \rVert$. Inoltre $\lVert F \rVert \ge \lVert f \rVert$, poiché $F$ estende $f$. Ogni passo usa una regola, non una scelta, quindi non serve nessuna forma dell'assioma di scelta.
:::

::: lean prop:hahn-separable-case
:::

## Spazi complessi

Su uno spazio vettoriale complesso, un funzionale lineare complesso è determinato dalla sua parte reale. Con questa idea Bohnenblust e Sobczyk portarono il teorema agli spazi complessi [@bohnenblustsobczyk1938]. Qui $p$ deve essere una seminorma, in modo che $p(\lambda x) = |\lambda| p(x)$ per ogni complesso $\lambda$.

::: theorem thm:hahn-complex (Teorema di Hahn-Banach complesso)
Sia $X$ uno spazio vettoriale complesso, sia $p$ una seminorma su $X$, sia $M$ un sottospazio e sia $f$ un funzionale lineare complesso su $M$ con $|f| \le p$ su $M$. Esiste allora un funzionale lineare complesso $F$ su $X$ con $F = f$ su $M$ e $|F| \le p$ su $X$.
:::

::: proof
Considera $X$ e $M$ come spazi vettoriali reali. La parte reale $u = \operatorname{Re} f$ è un funzionale lineare reale su $M$, e $u \le |f| \le p$. Per il @thm:hahn-dominated esiste un funzionale lineare reale $U$ su $X$ con $U = u$ su $M$ e $U \le p$. Poni
$$ F(x) = U(x) - i \, U(i x) . $$

L'applicazione $F$ è additiva e omogenea rispetto ai reali, poiché lo è $U$. Inoltre $F(i x) = U(i x) - i U(-x) = i \big( U(x) - i U(i x) \big) = i F(x)$. Quindi $F$ è lineare complesso. Per $x \in M$, la parte immaginaria di $f(x)$ è $\operatorname{Im} f(x) = - \operatorname{Re} \big( i f(x) \big) = - u(i x)$. Quindi $f(x) = u(x) - i u(i x) = F(x)$.

Sia $x \in X$ e scrivi $F(x) = |F(x)| e^{i \theta}$ con $\theta$ reale. Allora $F(e^{-i \theta} x) = |F(x)|$ è reale, quindi è uguale alla sua parte reale $U(e^{-i \theta} x)$. Perciò
$$ |F(x)| = U(e^{-i \theta} x) \le p(e^{-i \theta} x) = p(x) . $$
:::

::: lean thm:hahn-complex
:::

Tutti i risultati delle sezioni seguenti hanno forme complesse, con le stesse dimostrazioni e questo teorema al posto del @thm:hahn-dominated. Noi scriviamo quelle per gli scalari reali.

::: check chk:hahn-analytic
1. Quali di queste applicazioni su $\mathbb{R}^2$ sono sublineari: $|x| + 2|y|$, $\max(x, 0)$, $x^2 + y^2$, $|x - y| - x$?
2. Sia $p(x, y) = \max(x, y)$ su $\mathbb{R}^2$, sia $M$ il primo asse e sia $f(t, 0) = \varphi t$. Per quali $\varphi$ vale $f \le p$ su $M$? Per $\varphi = \frac12$ e $x_0 = (0, 1)$, trova l'intervallo della @prop:hahn-one-step.
3. Nella dimostrazione del @thm:hahn-dominated, dove si usa che $\mathcal{C}$ è una catena?
:::
