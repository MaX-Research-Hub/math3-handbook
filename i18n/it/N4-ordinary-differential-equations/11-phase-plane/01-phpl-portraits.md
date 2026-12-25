---
title: Ritratti di fase
source: content/N4-ordinary-differential-equations/11-phase-plane/01-phpl-portraits.md
source_hash: "7b95a481"
translator: agent
reviewed_by: ""
---

In questo capitolo $W$ è un insieme aperto di $\mathbb{R}^2$ e $\mathbf{f} = (f, g) \colon W \to \mathbb{R}^2$ è di classe $C^1$. Studiamo il sistema autonomo
$$ x' = f(x, y) , \qquad y' = g(x, y) . $$ {#eq:phpl-system}
Per ogni punto di $W$ passa una e una sola orbita (@def:exu-orbit), e due orbite sono uguali o disgiunte (@prop:exu-orbits-disjoint). Il ritratto di fase del sistema è la figura di $W$ suddivisa nelle sue orbite.

## Tre tipi di orbite

Sia $\mathbf{x}$ una soluzione massimale dell'@eq:phpl-system. Se $\mathbf{x}$ è costante, la sua orbita è un equilibrio, un punto $\mathbf{p}$ con $\mathbf{f}(\mathbf{p}) = \mathbf{0}$. Se $\mathbf{x}(t_1) = \mathbf{x}(t_2)$ per un certo $t_1 < t_2$ e $\mathbf{x}$ non è costante, allora per l'@exr:exu-periodic la soluzione è periodica e la sua orbita è una curva chiusa. Altrimenti $\mathbf{x}$ è iniettiva e la sua orbita è una curva che non ritorna mai in un punto già percorso. Quindi ci sono tre tipi di orbite: punti, curve chiuse e curve iniettive. Un'orbita chiusa non può ridursi a un punto né intersecarsi, poiché il campo non si annulla su di essa.

Nel piano un'orbita chiusa è una forte restrizione. È una curva chiusa semplice, quindi per il teorema di Jordan (@thm:jordan-curve) divide il piano in un interno e un esterno. Un'orbita che parte dall'interno vi resta, poiché non può attraversare l'orbita chiusa.

## Disegnare un ritratto a mano

Uno schizzo del ritratto segue cinque passi.

1. Trova gli equilibri, le soluzioni di $f(x, y) = 0$ e $g(x, y) = 0$.
2. Trova il tipo di ogni equilibrio $\mathbf{p}$ dalla matrice jacobiana $D\mathbf{f}(\mathbf{p})$ con il @thm:lsys-classification. Vicino a un punto di sella, un nodo o un fuoco il ritratto assomiglia a quello del sistema lineare $\mathbf{u}' = D\mathbf{f}(\mathbf{p}) \mathbf{u}$, come dimostra il Capitolo 9. Un centro del sistema lineare può diventare una spirale, quindi in quel caso il tipo lineare non decide nulla.
3. Disegna le nullcline, le curve $f = 0$, dove il campo è verticale, e $g = 0$, dove è orizzontale. La @sec:phpl-nullclines le tratta.
4. In ogni regione tra le nullcline, trova i segni di $f$ e $g$, e indica la direzione del campo.
5. Trova le orbite speciali: rette invarianti, orbite chiuse da un primo integrale, e le orbite che entrano o escono da ogni punto di sella.

Le orbite dell'ultimo passo hanno un nome. Un'orbita che tende a un punto di sella per $t \to \infty$ o per $t \to -\infty$, diversa dal punto di sella stesso, è una **separatrice**. Un punto di sella ne ha quattro: due che entrano lungo l'autovettore dell'autovalore negativo e due che escono lungo l'autovettore dell'autovalore positivo. Il Capitolo 9 lo dimostra con il teorema della varietà stabile. Le separatrici separano orbite che si comportano in modi diversi, come le curve in evidenza della @fig:phpl-opening separano le oscillazioni dalle rotazioni.

::: example ex:phpl-duffing (Una doppia buca con smorzamento)
Consideriamo l'equazione di Duffing $x'' + \frac14 x' = x - x^3$, il moto di una pallina in una valle con due buche e attrito. Come sistema è
$$ x' = y , \qquad y' = x - x^3 - \tfrac14 y . $$ {#eq:phpl-duffing}
Passo 1: $y = 0$ e $x - x^3 = 0$ danno gli equilibri $(0, 0)$ e $(\pm 1, 0)$. Passo 2: la matrice jacobiana è $\begin{pmatrix} 0 & 1 \\ 1 - 3x^2 & -\frac14 \end{pmatrix}$. In $(0, 0)$ il suo determinante è $-1$, quindi l'origine è un punto di sella, con autovalori $0.883$ e $-1.133$. In $(\pm 1, 0)$ la traccia è $-\frac14$ e il determinante è $2$, quindi entrambi sono fuochi stabili, con autovalori $-0.125 \pm 1.409 i$. Passo 3: la nullclina di $x'$ è l'asse $y = 0$, e quella di $y'$ è la cubica $y = 4(x - x^3)$. Passo 4: sopra l'asse $x$ cresce e sotto l'asse $x$ decresce; sopra la cubica $y$ decresce e sotto la cubica $y$ cresce. Passo 5: l'energia $E = \frac12 y^2 - \frac12 x^2 + \frac14 x^4$ soddisfa $\frac{d}{dt} E = -\frac14 y^2 \le 0$, quindi decresce lungo ogni orbita. Le due separatrici che entrano nel punto di sella dividono il piano nelle orbite che terminano in $(1, 0)$ e in quelle che terminano in $(-1, 0)$.
:::

Uno schizzo a mano mostra le separatrici solo approssimativamente. La @fig:phpl-duffing mostra il ritratto disegnato dal programma seguente.

## Un ritratto disegnato da un programma

Un programma disegna un ritratto seguendo le orbite da molti punti iniziali. A un certo punto deve fermare ogni orbita. Un'orbita che esce dalla finestra non conta più, e quella che si avvicina a un equilibrio rallenta e sprecherebbe passi.

::: algorithm alg:phpl-portrait (Un ritratto di fase da una griglia)
1. ingressi: il campo $\mathbf{f}$, una finestra $[x_0, x_1] \times [y_0, y_1]$, le dimensioni della griglia $n_x$, $n_y$, un passo $h > 0$, un numero $N$ di passi e una soglia $\varepsilon > 0$
2. per ogni centro $\mathbf{p}$ di una cella della griglia $n_x$ per $n_y$ della finestra:
3. $\quad$ segui la soluzione da $\mathbf{p}$ con $N$ passi dell'@alg:foe-rk4 di ampiezza $-h$, e fermati prima di un passo in un punto dove $\lVert \mathbf{f} \rVert < \varepsilon$ e dopo un passo che esce dalla finestra
4. $\quad$ fai lo stesso con il passo $h$
5. $\quad$ unisci i due pezzi, invertendo quello all'indietro, in una spezzata
6. restituisci le spezzate
:::

Il pacchetto Go `phase` di questo volume contiene il metodo come `Portrait`. Il passo 3 è la funzione `Orbit`, con queste righe.

```go file=examples/N4/phase/phase.go region=orbit
pts := [][2]float64{p}
y := []float64{p[0], p[1]}
for k := 0; k < n; k++ {
    v := f(0, y)
    if math.Hypot(v[0], v[1]) < eps {
        break // near an equilibrium
    }
    y = rk.RK4(f, 0, y, h)
    if !b.Contains(y) {
        break // left the frame
    }
    pts = append(pts, [2]float64{y[0], y[1]})
}
return pts
```

La verifica della soglia dice solo che l'orbita è lenta, non che tende a un equilibrio.

::: figure fig:phpl-duffing {fig=n4-phpl-duffing width=1.0}
Il ritratto del sistema di Duffing smorzato @eq:phpl-duffing su $[-2, 2] \times [-1.6, 1.6]$. Le orbite da una griglia (in grigio) vanno a spirale verso i fuochi $(\pm 1, 0)$ (punti). Le due separatrici che entrano nel punto di sella $(0, 0)$ (in colore) si avvolgono tra le orbite che terminano in $(1, 0)$ e quelle che terminano in $(-1, 0)$. Le due che escono dal punto di sella (tratteggiato) terminano nei fuochi.
:::

::: pitfall pit:phpl-grid-misses (Una griglia manca le separatrici)
Le orbite da una griglia non partono quasi mai da una separatrice, poiché una separatrice è una curva e i punti della griglia la mancano. La figura mostra allora due famiglie di orbite con un vuoto tra loro, e il lettore deve intuire il confine. Calcola le separatrici a parte: parti da $\mathbf{p} \pm \delta \mathbf{v}$ per un punto di sella $\mathbf{p}$, un $\delta$ piccolo e un autovettore $\mathbf{v}$ di $D\mathbf{f}(\mathbf{p})$. Segui l'orbita in avanti per l'autovettore dell'autovalore positivo e all'indietro per quello negativo.
:::

::: check chk:phpl-portraits
1. Trova gli equilibri di $x' = y$, $y' = -x + x^2$ e i loro tipi.
2. Un'orbita di un sistema piano può essere una figura a otto che passa due volte per uno stesso punto dove $\mathbf{f} \ne \mathbf{0}$?
3. Nell'@ex:phpl-duffing, in quale direzione punta il campo nel punto $(\frac12, 1)$?
:::
