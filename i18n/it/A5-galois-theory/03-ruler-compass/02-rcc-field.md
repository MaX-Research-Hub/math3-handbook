---
title: I numeri costruibili formano un campo
source: content/A5-galois-theory/03-ruler-compass/02-rcc-field.md
source_hash: "bfc76b9c"
translator: agent
reviewed_by: ""
---

In S16 abbiamo visto che le quattro operazioni e la radice quadrata trasformano lunghezze costruibili in lunghezze costruibili (@thm:cns-field). Estendiamo dapprima questo risultato ai numeri complessi. Poi dimostriamo il viceversa: un passo con riga e compasso non fa mai più di estrarre una radice quadrata.

## Somme, prodotti e radici quadrate

::: proposition prop:rcc-field (I numeri costruibili formano un campo) {lean="none: the proof rests on the link between the steps of ruler and compass and quadratic extensions, which is long and left to a later pass"}
I numeri costruibili formano un sottocampo di $\mathbb{C}$. Se $z$ è costruibile, allora lo sono entrambe le radici quadrate di $z$ e il complesso coniugato $\bar z$.
:::

::: proof
Siano anzitutto $a$ e $b$ numeri reali costruibili. Se entrambi sono positivi, allora $a + b$, $ab$, $a/b$ e $\sqrt a$ sono lunghezze costruibili per il @thm:cns-field, e anche $\lvert a - b\rvert$ lo è. Il punto $-a$ è il secondo punto in cui la circonferenza di centro 0 passante per $a$ incontra l'asse reale. Dunque i segni non creano problemi, e i numeri reali costruibili formano un sottocampo di $\mathbb{R}$ in cui ogni elemento positivo ha una radice quadrata costruibile.

Ora siano $z = a + bi$ e $w = c + di$ costruibili, con $a, b, c, d$ reali. Per la @prop:rcc-coordinates, $a, b, c, d$ sono costruibili. I numeri
$$ z \pm w = (a \pm c) + (b \pm d)i, \qquad zw = (ac - bd) + (ad + bc)i, \qquad \frac1z = \frac{a}{a^2 + b^2} - \frac{b}{a^2 + b^2}\,i $$
hanno coordinate costruibili, quindi sono costruibili, e lo è anche $\bar z = a - bi$. Per la radice quadrata, poni $r = \sqrt{a^2 + b^2}$, un numero reale costruibile. Poni
$$ x = \sqrt{\frac{r + a}{2}}, \qquad y = \pm\sqrt{\frac{r - a}{2}} , $$
con il segno di $y$ uguale al segno di $b$ (entrambi i segni se $b = 0$). Entrambi i radicandi sono almeno 0, poiché $r \geq \lvert a\rvert$, quindi $x$ e $y$ sono costruibili. Allora $x^2 - y^2 = a$ e $(2xy)^2 = r^2 - a^2 = b^2$ con $2xy$ dello stesso segno di $b$, dunque $(x + iy)^2 = a + bi$. L'altra radice quadrata è $-(x + iy)$.
:::

La @fig:rcc-square-root mostra le due radici quadrate nel piano. Quella reale è la costruzione di S16 (@prop:cns-root) riportata sugli assi. Quella complessa dimezza l'angolo ed estrae la radice quadrata del modulo: è la formula qui sopra in forma polare.

::: figure fig:rcc-square-root {fig=a5-rcc-square-root width=0.95}
A sinistra: la circonferenza di diametro da $-a$ a 1 incontra l'asse immaginario in $i\sqrt a$, qui con $a = 2{,}5$. È il triangolo rettangolo della @prop:cns-root. A destra: una radice quadrata di $z = re^{i\varphi}$ è $\sqrt r\,e^{i\varphi/2}$, ottenuta dimezzando l'angolo ed estraendo la radice quadrata del modulo.
:::

Ogni numero razionale è costruibile, poiché $\mathbb{Q}$ è il più piccolo sottocampo di $\mathbb{C}$. Lo sono anche numeri come $\sqrt{2 + \sqrt 3}$, $\sqrt[4]{5} = \sqrt{\sqrt 5}$ e $\sqrt{1 + i}$.

## Un passo aggiunge al più una radice quadrata

Per il viceversa serve un campo che contenga le coordinate. Per un sottocampo $F$ di $\mathbb{R}$, diciamo che un punto sta sopra $F$ quando entrambe le sue coordinate appartengono a $F$.

::: proposition prop:rcc-new-point-degree (Un nuovo punto ha grado 1 o 2) {lean="none: the proof rests on the link between the steps of ruler and compass and quadratic extensions, which is long and left to a later pass"}
Sia $F$ un sottocampo di $\mathbb{R}$ e supponi che ogni punto che abbiamo costruito stia sopra $F$. Allora un punto ottenuto con un passo in più sta sopra $F(\sqrt d)$ per qualche $d \in F$ con $d \geq 0$. In particolare $[F(\sqrt d) : F]$ vale 1 oppure 2.
:::

::: proof
La retta per due punti $(x_1, y_1)$ e $(x_2, y_2)$ sopra $F$ ha equazione
$$ (y_2 - y_1)(x - x_1) - (x_2 - x_1)(y - y_1) = 0 , $$
cioè della forma $ax + by = c$ con $a, b, c \in F$. Una circonferenza di centro $(p, q)$ sopra $F$ e di raggio pari alla distanza tra due punti sopra $F$ ha $r^2 \in F$. La sua equazione $x^2 + y^2 - 2px - 2qy + (p^2 + q^2 - r^2) = 0$ ha i coefficienti in $F$. Consideriamo ora i tre casi della @fig:rcc-moves.

Due rette che si incontrano in un punto danno due equazioni lineari a coefficienti in $F$. La regola di Cramer le risolve in $F$, quindi il punto sta sopra $F$ e basta prendere $d = 1$.

Consideriamo una retta $ax + by = c$ e una circonferenza. Supponiamo $b \neq 0$, perché il caso $a \neq 0$ è identico con $x$ e $y$ scambiati. Sostituiamo $y = (c - ax)/b$ nell'equazione della circonferenza. Si ottiene $Ax^2 + Bx + C = 0$ con $A, B, C \in F$ e $A = 1 + a^2/b^2 \neq 0$. Una soluzione reale è
$$ x = \frac{-B \pm \sqrt d}{2A}, \qquad d = B^2 - 4AC \geq 0 , $$
quindi $x$ e poi $y$ stanno in $F(\sqrt d)$.

Per due circonferenze sottraiamo le loro equazioni. I termini $x^2 + y^2$ si cancellano e resta un'equazione lineare sopra $F$. Le circonferenze hanno centri diversi, poiché due circonferenze con lo stesso centro o coincidono o non si incontrano. Dunque l'equazione lineare non è banale, ed è la retta per i loro punti comuni. Quei punti sono i punti d'incontro di questa retta con una delle due circonferenze, cioè il caso precedente.

Infine, $\sqrt d$ è radice di $x^2 - d \in F[x]$. Quindi $[F(\sqrt d) : F] \leq 2$, con uguaglianza esattamente quando $\sqrt d \notin F$.
:::

## Torri di estensioni quadratiche

Una costruzione è una catena di passi, e ogni passo determina un'estensione di grado 1 o 2. I passi di grado 1 non cambiano nulla, e gli altri formano una catena di estensioni di grado 2.

::: definition def:rcc-quadratic-tower (Torre di estensioni quadratiche)
Una **torre di estensioni quadratiche** è una catena di sottocampi di $\mathbb{C}$
$$ \mathbb{Q} = K_0 \subset K_1 \subset \dots \subset K_n $$
con $[K_i : K_{i-1}] = 2$ per $i = 1, \dots, n$. Per la legge della torre, $[K_n : \mathbb{Q}] = 2^n$.
:::

::: lean def:rcc-quadratic-tower
:::

Un'estensione di grado 2 è sempre ottenuta con una radice quadrata, purché $2 \neq 0$ nel campo. Sia $[L : K] = 2$ e sia $\alpha \in L \setminus K$. Allora $L = K(\alpha)$ e $\alpha$ ha un polinomio minimo $x^2 + bx + c$ sopra $K$. Completando il quadrato, $(\alpha + b/2)^2 = b^2/4 - c$. Dunque $L = K(\sqrt d)$ con $d = b^2/4 - c \in K$, dove $\sqrt d$ sta per $\alpha + b/2$.

::: theorem thm:rcc-tower (Costruibile significa una torre di radici quadrate) {lean="none: the proof rests on the link between the steps of ruler and compass and quadratic extensions, which is long and left to a later pass"}
Un numero complesso $z$ è costruibile esattamente quando esiste una torre di estensioni quadratiche $\mathbb{Q} = K_0 \subset \dots \subset K_n$ con $z \in K_n$.
:::

::: proof
Sia $z = x + iy$ costruibile, ottenuto da una costruzione i cui nuovi punti sono $P_1, \dots, P_m$ in ordine, con $P_m = z$. Poni $F_0 = \mathbb{Q}$ e sia $F_j$ il campo generato sopra $F_{j-1}$ dalle coordinate di $P_j$. Ogni $F_j$ è un sottocampo di $\mathbb{R}$. I punti $0, 1, P_1, \dots, P_{j-1}$ stanno sopra $F_{j-1}$, quindi per la @prop:rcc-new-point-degree, $[F_j : F_{j-1}]$ vale 1 oppure 2. Eliminiamo i passi di grado 1. Ciò che resta è una torre di estensioni quadratiche con cima $F_m \subset \mathbb{R}$, e $x, y \in F_m$. Poiché $F_m \subset \mathbb{R}$, il campo $F_m(i)$ ha grado 2 su $F_m$. Contiene $z$, e aggiunto in cima alla torre la completa.

Viceversa, dimostriamo per induzione su $i$ che ogni elemento di $K_i$ è costruibile. Per $i = 0$ vale per la @prop:rcc-field, poiché $K_0 = \mathbb{Q}$. Sia $i \geq 1$. Per l'osservazione precedente al teorema, $K_i = K_{i-1}(\sqrt d)$ con $d \in K_{i-1}$. Per induzione $d$ è costruibile, e lo è anche $\sqrt d$ per la @prop:rcc-field. Ogni elemento di $K_i$ ha la forma $a + b\sqrt d$ con $a, b \in K_{i-1}$, quindi è costruibile per la @prop:rcc-field.
:::

Dunque i numeri costruibili formano il più piccolo sottocampo di $\mathbb{C}$ chiuso rispetto alle radici quadrate. La @fig:rcc-tower segue una torre su tre livelli, con un nuovo punto a ogni livello.

::: figure fig:rcc-tower {fig=a5-rcc-tower width=0.95}
A sinistra: la torre $\mathbb{Q} \subset \mathbb{Q}(\sqrt 3) \subset \mathbb{Q}(\sqrt 3, \sqrt{2 + \sqrt 3}) \subset \mathbb{Q}(\sqrt 3, \sqrt{2 + \sqrt 3}, i)$, con grado 2 a ogni passo. A destra: un punto nuovo a ogni livello: $\sqrt 3$, poi $\sqrt{2 + \sqrt 3} = 2\cos 15^\circ$, poi $e^{i\pi/12}$ sulla circonferenza goniometrica.
:::

::: example ex:rcc-tower-15 (L'angolo di 15 gradi)
Per la formula di dimezzamento dell'angolo, $\cos^2 15^\circ = \frac{1 + \cos 30^\circ}{2} = \frac{2 + \sqrt 3}{4}$. Dunque $2\cos 15^\circ = \sqrt{2 + \sqrt 3}$ e $2\sin 15^\circ = \sqrt{2 - \sqrt 3} = 1/\sqrt{2 + \sqrt 3}$, poiché il prodotto dei due radicandi è 1. Poni $K_1 = \mathbb{Q}(\sqrt 3)$ e $K_2 = K_1(\sqrt{2 + \sqrt 3})$. Poiché $\sqrt{2 + \sqrt 3} = (\sqrt 6 + \sqrt 2)/2$, il campo $K_2$ è $\mathbb{Q}(\sqrt 2, \sqrt 3)$, di grado 4 su $\mathbb{Q}$ (@ex:fext-degrees). Quindi $[K_2 : K_1] = 2$. Infine $K_3 = K_2(i)$ contiene $e^{i\pi/12} = \cos 15^\circ + i\sin 15^\circ$, e l'angolo di $15^\circ$ è costruibile.
:::

## Leggere una torre da una formula

Una formula con radici quadrate annidate determina una torre: elenca le radici quadrate dall'interno verso l'esterno. Ciascuna sta nel campo generato da quelle che la precedono, quindi ogni passo ha grado 1 o 2. Il pacchetto `construct` lo fa.

::: algorithm alg:rcc-tower-check (La torre di una radice quadrata annidata)
1. percorri l'espressione dall'interno verso l'esterno
2. | per ogni radice quadrata $\sqrt r$, salta se $r$ è il quadrato di un numero razionale o se l'hai già incontrata
3. | altrimenti aggiungi $r$ all'elenco
4. restituisci l'elenco $r_1, \dots, r_k$ e la limitazione $2^k$
:::

```go file=examples/A5/construct/construct.go region=tower
// Tower lists the radicands of the square roots that e needs, inner ones
// first, so that the i-th square root lies in the field generated over Q by
// the ones before it. A radicand that is the square of a rational number
// needs no step, and a radicand met twice is listed once. The degree of e
// over Q divides 2^k, where k is the length of the list.
func Tower(e Expr) []string {
    var out []string
    seen := map[string]bool{}
    var walk func(Expr)
    walk = func(e Expr) {
        switch x := e.(type) {
        case Bin:
            walk(x.L)
            walk(x.R)
        case Sqrt:
            walk(x.X)
            if n, ok := x.X.(Num); ok && rationalSquareRoot(n.R) {
                return
            }
            if s := x.X.String(); !seen[s] {
                seen[s] = true
                out = append(out, s)
            }
        }
    }
    walk(e)
    return out
}

// DegreeBound returns 2^k for the k steps of Tower(e).
func DegreeBound(e Expr) int { return 1 << len(Tower(e)) }

```

Il campo $\mathbb{Q}(\sqrt{r_1}, \dots, \sqrt{r_k})$ costruito in questo ordine è la cima di una catena in cui ogni passo ha grado 1 o 2. Quindi il grado del numero su $\mathbb{Q}$ divide $2^k$. Può essere minore, poiché una radice quadrata dell'elenco potrebbe già stare nel campo che la precede.

::: example ex:rcc-gauss-17 (La formula di Gauss per il poligono di 17 lati)
Nel 1796 Gauss scoprì che
$$ 16\cos\frac{2\pi}{17} = -1 + \sqrt{17} + \sqrt{34 - 2\sqrt{17}} + 2\sqrt{17 + 3\sqrt{17} - \sqrt{34 - 2\sqrt{17}} - 2\sqrt{34 + 2\sqrt{17}}} . $$
L'@alg:rcc-tower-check elenca quattro radicandi: $17$, $34 - 2\sqrt{17}$, $34 + 2\sqrt{17}$ e quello lungo. Dunque la limitazione è $2^4 = 16$, e il test `TestTowerHeptadecagon` verifica il valore a nove cifre decimali. Il grado effettivo è 8. Il prodotto della seconda e della terza radice quadrata è $\sqrt{34^2 - 4 \cdot 17} = 8\sqrt{17}$, quindi la terza sta nel campo delle prime due. Il Capitolo 7 spiega da dove deriva la formula.
:::

::: check chk:rcc-field
1. Scrivi $\sqrt{i}$ e $\sqrt{-3 + 4i}$ nella forma $x + iy$ con la formula della @prop:rcc-field.
2. Una retta per due punti sopra $F$ e la circonferenza $x^2 + y^2 = 2$ si incontrano. Su quale campo stanno i punti d'incontro tra $y = x$ e questa circonferenza?
3. Dai una torre di estensioni quadratiche la cui cima contenga $\sqrt{1 + \sqrt 2}$.
:::
