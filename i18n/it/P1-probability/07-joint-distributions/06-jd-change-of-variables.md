---
title: Funzioni di due variabili e il paradosso di Bertrand
source: content/P1-probability/07-joint-distributions/06-jd-change-of-variables.md
source_hash: "419f9161"
translator: agent
reviewed_by: ""
---

Un dardo cade nel punto $(X, Y)$, dove $X$ e $Y$ sono indipendenti e normali standard, come nella @fig:jd-joint-density-surface. La distanza $R = \sqrt{X^2 + Y^2}$ e l'angolo $\Theta$ del punto sono due nuove variabili aleatorie, funzioni della coppia $(X, Y)$. In questa sezione determiniamo la loro legge congiunta. Per una variabile, il @thm:density-transform ha dato la densità di $g(X)$ per una funzione monotona $g$, con il fattore $|h'|$ dell'inversa $h$. Nel piano il fattore è un determinante. Poi torniamo alle corde di Bertrand.

## Il cambio di variabili nel piano {#sec:jd-plane-link link=N2}

Questa parte usa il cambio di variabili negli integrali doppi di N2, Capitolo 11. Più avanti in P1 lo usa solo la trasformazione di Box-Muller della @sec:sim-normal.

Siano $D$ ed $E$ aperti del piano, e sia $T : D \to E$ una biiezione con inversa $S : E \to D$. Scrivi $S(u, v) = (x(u, v), y(u, v))$ e supponi che $T$ e $S$ abbiano derivate parziali continue. Lo jacobiano di $S$ è il determinante
$$ J_S(u, v) = \frac{\partial x}{\partial u} \frac{\partial y}{\partial v} - \frac{\partial x}{\partial v} \frac{\partial y}{\partial u} . $$
In un intorno di un punto, $S$ è vicina a una funzione lineare, e trasforma un piccolo rettangolo di lati $du$ e $dv$ quasi in un parallelogramma di area $|J_S(u, v)| \, du \, dv$.

::: theorem thm:jd-change-of-variables (Cambio di variabili nel piano)
Sia $(X, Y)$ con densità congiunta $f$ nulla fuori da $D$, e siano $T$, $S$ come sopra. Allora $(U, V) = T(X, Y)$ ha densità congiunta
$$ g(u, v) = f\big(S(u, v)\big) \, |J_S(u, v)| \quad \text{per } (u, v) \in E , \qquad g = 0 \text{ fuori da } E . $$
:::

::: proof
Il Capitolo 11 di N2 dimostra la formula di cambio di variabili $\iint_{S(B)} f(x, y) \, dx \, dy = \iint_B f(S(u, v)) \, |J_S(u, v)| \, du \, dv$ per regioni $B \subseteq E$. Con $B$ un rettangolo, $\{(U, V) \in B\} = \{(X, Y) \in S(B)\}$, quindi
$$ \mathbb{P}\big((U, V) \in B\big) = \iint_{S(B)} f = \iint_B g , $$
che è la @def:joint-density per $g$.
:::

::: lean thm:jd-change-of-variables
:::

Per le applicazioni lineari basta l'analisi in una variabile. Prendi lo scorrimento $U = X + cY$, $V = Y$, con inversa $S(u, v) = (u - cv, v)$ e $J_S = 1$. Sostituisci $x = s - cy$ nell'integrale interno, per $y$ fisso:
$$ \mathbb{P}(U \le u, V \le v) = \int_{-\infty}^{v} \int_{-\infty}^{u - cy} f(x, y) \, dx \, dy = \int_{-\infty}^{v} \int_{-\infty}^{u} f(s - cy, y) \, ds \, dy . $$
Quindi $(U, V)$ ha densità congiunta $f(u - cv, v)$, come afferma il teorema. Cambi di scala e lo scambio tra $X$ e $Y$ si trattano allo stesso modo. Ogni matrice invertibile $2 \times 2$ è prodotto di queste applicazioni elementari (A1), e i fattori $|J|$ si moltiplicano come i determinanti.

Per le coordinate polari, sia $D$ il piano privato della semiretta $\{(x, 0) : x \ge 0\}$, e $E = (0, \infty) \times (0, 2\pi)$, con $S(r, \theta) = (r \cos\theta, r \sin\theta)$. Allora
$$ J_S(r, \theta) = \cos\theta \cdot r \cos\theta - (-r \sin\theta) \cdot \sin\theta = r . $$
Qui il fattore si può verificare con geometria elementare. L'insieme $\{r_1 < r \le r_2, \ \theta_1 < \theta \le \theta_2\}$ è un pezzo di corona con area $\frac12 (\theta_2 - \theta_1)(r_2^2 - r_1^2) = \int_{\theta_1}^{\theta_2} \int_{r_1}^{r_2} r \, dr \, d\theta$. La semiretta che abbiamo tolto sta su una retta, quindi ha probabilità 0.

::: example ex:jd-polar-normal (Un esempio svolto: il dardo in coordinate polari)
Siano $X$ e $Y$ indipendenti e normali standard, con densità congiunta $f(x, y) = \frac{1}{2\pi} e^{-(x^2 + y^2)/2}$. Sia $(R, \Theta)$ le coordinate polari di $(X, Y)$. Per il @thm:jd-change-of-variables,
$$ g(r, \theta) = \frac{1}{2\pi} e^{-r^2/2} \cdot r = \frac{1}{2\pi} \cdot r e^{-r^2/2} , \qquad r > 0 , \ 0 < \theta < 2\pi . $$
La densità si fattorizza, quindi per il @thm:independence-product-density $R$ e $\Theta$ sono indipendenti, $\Theta$ è uniforme su $(0, 2\pi)$ e $R$ ha densità $r e^{-r^2/2}$. Il dardo cade entro la distanza $r$ con probabilità
$$ \mathbb{P}(R \le r) = \int_0^r s e^{-s^2/2} \, ds = 1 - e^{-r^2/2} . $$
Per $r = 1$ ottieni $0.39$, e per $r = 2$ ottieni $0.86$. Inoltre $\mathbb{P}(R^2 > t) = e^{-t/2}$, quindi $R^2 = X^2 + Y^2$ ha legge esponenziale di parametro $\frac12$.
:::

L'esempio funziona anche al contrario. Nel 1958 George Box e Mervin Muller lo usarono per generare numeri casuali normali a partire da numeri uniformi [@boxmuller1958]. Siano $U_1$ e $U_2$ indipendenti e uniformi su $(0, 1)$, e poni $R = \sqrt{-2 \log U_1}$ e $\Theta = 2\pi U_2$. Allora $\mathbb{P}(R > r) = \mathbb{P}(U_1 < e^{-r^2/2}) = e^{-r^2/2}$, quindi $R$ ha densità $r e^{-r^2/2}$ e $\Theta$ è uniforme su $(0, 2\pi)$. Per l'esempio, $X = R \cos\Theta$ e $Y = R \sin\Theta$ sono due variabili normali standard indipendenti. La @fig:jd-polar-normal mostra queste coppie. Il Capitolo 13 usa questo metodo per la simulazione.

::: figure fig:jd-polar-normal {fig=p1-polar-normal width=1}
Due variabili normali indipendenti in forma polare. (a) 400 coppie generate con il metodo di Box e Muller, con le circonferenze $r = 1$ e $r = 2$ e le coordinate polari di un punto. L'angolo è uniforme, quindi la nuvola ha lo stesso aspetto in ogni direzione. (b) Un istogramma delle 400 distanze $R$, con densità $r e^{-r^2/2}$.
:::

## Il paradosso di Bertrand

Torniamo alle corde della @fig:jd-bertrand-chords. Prendi la circonferenza unitaria. Una corda alla distanza $d \in [0, 1)$ dal centro ha lunghezza $2\sqrt{1 - d^2}$, poiché metà corda, la distanza $d$ e un raggio formano un triangolo rettangolo. Il lato del triangolo equilatero inscritto è $\sqrt3$, e $2\sqrt{1 - d^2} > \sqrt3$ esattamente quando $d < \frac12$. Quindi in ogni modello ci serve la probabilità che la distanza della corda dal centro sia minore di $\frac12$.

1. Due estremi. Siano gli estremi con angoli $A$ e $B$, indipendenti e uniformi su $[0, 2\pi)$. L'angolo $\Delta$ da $A$ a $B$, misurato in senso antiorario in $[0, 2\pi)$, è uniforme: per ogni valore fisso di $A$ è uniforme, e $A$ è indipendente da $B$. La corda ha lunghezza $2 \sin(\Delta / 2)$. Questa supera $\sqrt3$ esattamente quando $\Delta / 2 \in (\frac{\pi}{3}, \frac{2\pi}{3})$, un intervallo di lunghezza $\frac{2\pi}{3}$ per $\Delta$. La probabilità è $\frac13$.
2. Una distanza su un raggio. Scegli una direzione uniforme, e su un raggio in quella direzione una distanza $d$ uniforme su $[0, 1]$; prendi la corda perpendicolare al raggio in quel punto. Allora $\mathbb{P}(d < \frac12) = \frac12$.
3. Un punto medio. Scegli un punto $M$ uniforme nel disco, e prendi la corda con punto medio $M$. La sua distanza dal centro è $|M|$, e $|M| < \frac12$ significa che $M$ sta nel disco di raggio $\frac12$. La probabilità è il rapporto tra le aree, $\frac{\pi/4}{\pi} = \frac14$.

Il pacchetto `examples/P1/bertrand` disegna corde con i tre metodi. Ecco il secondo:

```go file=examples/P1/bertrand/bertrand.go region=radius
d := r.Float64() // the distance of the chord from the centre
return 2 * math.Sqrt(1-d*d)
```

Con $10^6$ corde per ogni modello, le frazioni di corde lunghe e le lunghezze medie sono:

| modello | corde lunghe | esatto | lunghezza media | esatto |
|---|---|---|---|---|
| due estremi | 0.3336 | $\frac13$ | 1.2730 | $4/\pi \approx 1.2732$ |
| distanza su un raggio | 0.4991 | $\frac12$ | 1.5699 | $\pi/2 \approx 1.5708$ |
| punto medio nel disco | 0.2500 | $\frac14$ | 1.3333 | $\frac43$ |

Ogni frazione è entro due deviazioni standard $\sqrt{p(1 - p)/10^6} \le 0.0005$ dal suo valore esatto, come prevede l'@ex:jd-sample-mean per la media di indicatrici indipendenti. Le lunghezze medie esatte derivano dal @thm:lotus.

Quale modello è quello giusto? Per Bertrand, nessuno. Nel 1973 Edwin Jaynes considerò lunghe cannucce lanciate su un cerchio disegnato per terra [@jaynes1973]. La risposta non dovrebbe cambiare quando il cerchio si sposta un po' o cambia un po' di grandezza. Solo il secondo modello ha questa proprietà, e i suoi lanci diedero circa $\frac12$.

::: pitfall pit:jd-uniform-depends-on-coordinates (Uniforme in quali coordinate?)
«Uniforme» ha un significato solo rispetto a un dato sistema di coordinate. Un punto con coordinate polari $R$ uniforme su $(0, 1)$ e $\Theta$ uniforme su $(0, 2\pi)$ non è uniforme nel disco. Metà di questi punti cade nel disco di raggio $\frac12$, che ha un quarto dell'area. La differenza tra il secondo e il terzo modello di Bertrand è questa: la distanza della corda è uniforme nel secondo modello, e l'area è uniforme nel terzo.
:::

::: check chk:jd-change-of-variables
1. Un punto $(X, Y)$ è uniforme nel disco unitario. Calcola $\mathbb{P}(R \le r)$ per $R = \sqrt{X^2 + Y^2}$ e la densità di $R$.
2. Per il dardo normale, con $X$ e $Y$ indipendenti e normali standard, calcola $\mathbb{P}(X^2 + Y^2 > 4)$ e $\mathbb{P}(Y > 0, \ X^2 + Y^2 \le 1)$.
3. Nel modello dei due estremi, calcola la probabilità che la corda sia più lunga del raggio.
:::
