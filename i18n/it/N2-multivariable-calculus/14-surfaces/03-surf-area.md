---
title: Area di una superficie
source: content/N2-multivariable-calculus/14-surfaces/03-surf-area.md
source_hash: "c21484a2"
translator: agent
reviewed_by: ""
---

Sia $\mathbf{r}$ una parametrizzazione regolare su $D$ e dividiamo $D$ in piccoli rettangoli di lati $\Delta u$ e $\Delta v$. Vicino a un vertice $(u_0, v_0)$ l'applicazione è vicina alla sua approssimazione lineare,
$$ \mathbf{r}(u_0 + s, \ v_0 + t) \approx \mathbf{r}(u_0, v_0) + s \, \mathbf{r}_u(u_0, v_0) + t \, \mathbf{r}_v(u_0, v_0) . $$
Questa applicazione affine manda il rettangolo $[u_0, u_0 + \Delta u] \times [v_0, v_0 + \Delta v]$ nel parallelogramma generato dai vettori $\Delta u \, \mathbf{r}_u$ e $\Delta v \, \mathbf{r}_v$. Per la @prop:cross-orthogonal la sua area è
$$ \lVert \Delta u \, \mathbf{r}_u \times \Delta v \, \mathbf{r}_v \rVert = \lVert \mathbf{N}(u_0, v_0) \rVert \, \Delta u \, \Delta v . $$
Quindi l'immagine del piccolo rettangolo ha un'area vicina a $\lVert \mathbf{N} \rVert \, \Delta u \, \Delta v$, come mostra la @fig:surf-area-element. La somma di questi numeri è una somma di Riemann dell'integrale di $\lVert \mathbf{N} \rVert$ su $D$, e prendiamo questo integrale come definizione di area.

::: definition def:surface-area (Area di una superficie)
Sia $\mathbf{r}$ una parametrizzazione regolare con dominio dei parametri $D$, e sia $S = \mathbf{r}(D)$. L'**area** di $S$ è
$$ \operatorname{area}(S) = \iint_D \lVert \mathbf{r}_u \times \mathbf{r}_v \rVert \, dA . $$ {#eq:surf-area}
Scriviamo $dS = \lVert \mathbf{r}_u \times \mathbf{r}_v \rVert \, du \, dv$ per l'[elemento d'area]{.idx}. L'area di una superficie costituita da un numero finito di parametrizzazioni le cui immagini si incontrano solo lungo i bordi è la somma delle aree delle parametrizzazioni.
:::

::: lean def:surface-area
:::

L'integrando è continuo sulla regione chiusa e limitata $D$, quindi l'integrale esiste per il Capitolo 10. Nella @sec:surf-reparametrization dimostriamo che l'area non dipende dalla parametrizzazione regolare che usiamo per $S$. Per una parametrizzazione piatta $\mathbf{r}(u, v) = (u, v, 0)$ otteniamo $\mathbf{N} = (0, 0, 1)$ e l'area di $D$, come deve essere.

## Sfere e grafici

::: proposition prop:sphere-area (Area della sfera)
La sfera di raggio $a$ ha area $4\pi a^2$.
:::

::: proof
Per l'@ex:surf-sphere-normal, la parametrizzazione dell'@ex:surf-sphere ha $\lVert \mathbf{N} \rVert = a^2 \sin\varphi$, che non è negativo per $0 \le \varphi \le \pi$. Per il teorema di Fubini,
$$ \operatorname{area} = \int_0^{2\pi} \int_0^\pi a^2 \sin\varphi \, d\varphi \, d\theta = 2\pi a^2 \big[ -\cos\varphi \big]_0^\pi = 4\pi a^2 . $$
:::

::: lean prop:sphere-area
:::

Lo stesso calcolo su $0 \le \varphi \le \varphi_0$ dà l'area di una calotta polare, $2\pi a^2 (1 - \cos\varphi_0)$. La calotta scende fino alla quota $a \cos\varphi_0$, quindi la sua area è $2\pi a$ volte la sua altezza $a - a\cos\varphi_0$. Archimede lo sapeva: una fascia di sfera compresa tra due piani paralleli ha area $2\pi a$ volte la distanza dei piani. L'@exr:surf-hat-box ti chiede di dimostrarlo.

::: proposition prop:graph-surface-area (Area di un grafico)
Sia $f$ di classe $C^1$ su un aperto che contiene la regione $D$. Il grafico di $f$ sopra $D$ ha area
$$ \iint_D \sqrt{1 + f_x^2 + f_y^2} \, dA . $$
:::

::: proof
Per l'@eq:surf-graph-normal il grafico ha $\mathbf{N} = (-f_x, -f_y, 1)$, la cui lunghezza è $\sqrt{f_x^2 + f_y^2 + 1}$.
:::

::: lean prop:graph-surface-area
:::

Il fattore $\sqrt{1 + f_x^2 + f_y^2}$ è almeno 1, ed è 1 dove il piano tangente è orizzontale. Vale $1 / \cos\alpha$, dove $\alpha$ è l'angolo tra la normale $\mathbf{N}$ e l'asse $z$, poiché $\mathbf{N} \cdot \mathbf{e}_3 = 1$. Un piccolo pezzo di un piano inclinato è più grande della sua ombra sul piano $xy$ di questo fattore.

::: example ex:surf-paraboloid-area (Un paraboloide)
Il paraboloide $z = x^2 + y^2$ sopra il disco unitario ha $f_x = 2x$ e $f_y = 2y$, quindi la sua area è $\iint \sqrt{1 + 4x^2 + 4y^2} \, dA$. In coordinate polari (@thm:polar-integral),
$$ \int_0^{2\pi} \int_0^1 \sqrt{1 + 4r^2} \, r \, dr \, d\theta = 2\pi \Big[ \tfrac{1}{12} (1 + 4r^2)^{3/2} \Big]_0^1 = \frac{\pi}{6} \big( 5\sqrt{5} - 1 \big) \approx 5.3304 . $$
Il disco sottostante ha area $\pi \approx 3.1416$.
:::

::: example ex:surf-torus-area (Il toro)
Per l'@ex:surf-torus-normal, il toro ha $\lVert \mathbf{N} \rVert = a(R + a \cos v)$. La sua area è
$$ \int_0^{2\pi} \int_0^{2\pi} a (R + a \cos v) \, du \, dv = 2\pi \cdot a \cdot 2\pi R = 4\pi^2 a R , $$
poiché $\int_0^{2\pi} \cos v \, dv = 0$. Questa è la lunghezza $2\pi a$ della circonferenza piccola per la lunghezza $2\pi R$ della circonferenza descritta dal suo centro. L'@exr:surf-pappus spiega perché.
:::

Per una superficie di rotazione, l'@eq:surf-revolution-normal dà l'area
$$ 2\pi \int_c^d g(t) \sqrt{g'(t)^2 + h'(t)^2} \, dt . $$ {#eq:surf-revolution-area}
Il fattore $\sqrt{g'^2 + h'^2} \, dt$ è l'elemento di lunghezza d'arco della curva generatrice, e $2\pi g(t)$ è la lunghezza della circonferenza descritta da un punto a distanza $g(t)$ dall'asse.

## Area per quadratura

La maggior parte degli integrali di area non ha una forma chiusa. La funzione `Area` degli esempi approssima l'@eq:surf-area su un rettangolo $[a, b] \times [c, d]$ con la regola del punto medio mediante $m \times n$ celle. La funzione calcola $\mathbf{r}_u$ e $\mathbf{r}_v$ con differenze centrali con un passo piccolo $h$, quindi ha bisogno solo dell'applicazione $\mathbf{r}$:

```go file=examples/N2/surfacearea/surfacearea.go region=area
du, dv := (b-a)/float64(m), (d-c)/float64(n)
sum := 0.0
for i := 0; i < m; i++ {
    u := a + (float64(i)+0.5)*du
    for j := 0; j < n; j++ {
        v := c + (float64(j)+0.5)*dv
        ru := sub(r(u+h, v), r(u-h, v)) // 2h times r_u
        rv := sub(r(u, v+h), r(u, v-h)) // 2h times r_v
        sum += norm(cross(ru, rv)) / (4 * h * h)
    }
}
return sum * du * dv
```

Il suo test la applica alla sfera unitaria, al toro con $R = 2$ e $a = 1$, la cui area è $8\pi^2$, e all'ellissoide $x^2/4 + y^2/4 + z^2 = 1$, la cui area ha una forma chiusa con un logaritmo. Il test stampa il numero $m = n$ di celle per lato e gli errori:

```text
     m       sphere        torus    ellipsoid
    10     5.18e-02    -5.00e-09     2.09e-01
    20     1.29e-02    -4.31e-09     5.18e-02
    40     3.23e-03    -4.62e-09     1.29e-02
    80     8.07e-04    -4.67e-09     3.23e-03
```

Per la sfera e per l'ellissoide l'errore diminuisce di un fattore di circa 4 quando $m$ raddoppia, come per la regola del punto medio in una variabile. Per il toro l'errore è minuscolo per ogni $m$. Il suo integrando $a(R + a\cos v)$ è periodico in entrambi i parametri, e la regola del punto medio integra $\cos v$ su un periodo intero senza errore. Ciò che resta è l'errore delle differenze centrali.

## La lanterna di Schwarz

Nel Capitolo 3 abbiamo definito la lunghezza di una curva come l'estremo superiore delle lunghezze dei poligoni inscritti (@def:arc-length). La stessa idea per le superfici non funziona. I poliedri inscritti con facce sempre più piccole possono avere aree che non si avvicinano all'area della superficie, e persino aree che crescono senza limite.

Prendiamo il cilindro di raggio 1 e altezza 1 attorno all'asse $z$. Fissiamo due interi $m \ge 2$ e $n \ge 1$. Sulle $n + 1$ circonferenze del cilindro alle altezze $k/n$ per $k = 0, \dots, n$ segniamo $m$ punti equidistanti, e ruotiamo i punti di una circonferenza sì e una no dell'angolo $\pi/m$. Ciascun punto segnato e i due punti segnati più vicini sulla circonferenza successiva formano un triangolo, e lo stesso fa ciascun punto segnato con i due punti più vicini sulla circonferenza precedente. Questi $2mn$ triangoli formano un poliedro inscritto nel cilindro, la **lanterna di Schwarz** $L(m, n)$. La @fig:surf-schwarz-lantern ne mostra tre.

::: figure fig:surf-schwarz-lantern {fig=n2-schwarz-lantern width=0.95}
Tre lanterne di Schwarz inscritte nel cilindro di raggio 1 e altezza 1, ciascuna con $m = 8$ punti su ogni circonferenza. (a) $L(8, 1)$ ha area $6.14$. (b) $L(8, 4)$ ha area $6.40$. (c) $L(8, 16)$ ha area $9.65$. Il cilindro ha area $2\pi \approx 6.28$. Man mano che le circonferenze si avvicinano, i triangoli si piegano come un mantice e la loro area cresce.
:::

::: proposition prop:schwarz-lantern (Area della lanterna di Schwarz)
La lanterna di Schwarz $L(m, n)$ ha area
$$ A(m, n) = 2m \sin\frac{\pi}{m} \sqrt{1 + n^2 \Big( 1 - \cos\frac{\pi}{m} \Big)^2} . $$
:::

::: proof
Tutti i triangoli sono congruenti, quindi ne calcoliamo uno. Prendiamo la base da $(1, 0, 0)$ a $(\cos(2\pi/m), \sin(2\pi/m), 0)$ sulla circonferenza inferiore. La base ha lunghezza $2\sin(\pi/m)$, e il suo punto medio $\mathbf{q}$ si trova alla distanza $\cos(\pi/m)$ dall'asse nella direzione dell'angolo $\pi/m$. Il terzo vertice $\mathbf{c}$ si trova sulla circonferenza successiva all'angolo $\pi/m$, alla distanza 1 dall'asse e all'altezza $1/n$. Il vettore $\mathbf{c} - \mathbf{q}$ ha la componente orizzontale $1 - \cos(\pi/m)$ lungo la direzione dell'angolo $\pi/m$ e la componente verticale $1/n$, quindi è ortogonale alla base. L'altezza del triangolo è dunque
$$ \lVert \mathbf{c} - \mathbf{q} \rVert = \sqrt{\frac{1}{n^2} + \Big( 1 - \cos\frac{\pi}{m} \Big)^2} . $$
L'area dei $2mn$ triangoli è $2mn \cdot \tfrac{1}{2} \cdot 2\sin(\pi/m)$ per questa altezza, che è la formula.
:::

::: lean prop:schwarz-lantern
:::

Il fattore $2m \sin(\pi/m)$ tende a $2\pi$ al crescere di $m$. Il fattore sotto la radice dipende da quanto rapidamente $n$ cresce con $m$. Per la serie di Taylor del coseno, $1 - \cos(\pi/m)$ è vicino a $\pi^2 / (2m^2)$. Quindi facciamo tendere sia $m$ sia $n$ a $\infty$, così che tutti i triangoli diventano piccoli:

1. con $n = m$, il termine $n (1 - \cos(\pi/m))$ è vicino a $\pi^2/(2m)$, che tende a 0, e $A(m, m) \to 2\pi$;
2. con $n = m^2$, il termine tende a $\pi^2/2$, e $A(m, m^2) \to 2\pi \sqrt{1 + \pi^4/4} \approx 31.6$;
3. con $n = m^3$, il termine è vicino a $\pi^2 m / 2$, e $A(m, m^3) \to \infty$.

La funzione `Lantern` degli esempi valuta la formula, e il suo test stampa questi tre casi:

```text
     m        n = m      n = m^2      n = m^3
    10       6.8809      30.8737     302.5505
   100       6.2898      31.6288    3099.8691
  1000       6.2833      31.6364   31006.2008
```

Quindi l'estremo superiore delle aree dei poliedri inscritti è $\infty$, anche per un pezzo di cilindro. Ciò che non va è la direzione delle facce. Una faccia di $L(m, m^3)$ è quasi orizzontale: la sua normale forma un angolo grande con la normale del cilindro nei suoi vertici. I poligoni che si avvicinano a una curva hanno lati le cui direzioni si avvicinano alle direzioni tangenti, per il teorema di Lagrange, ma le facce di un poliedro inscritto non si avvicinano per forza ai piani tangenti. La @def:surface-area usa i piani tangenti, attraverso $\mathbf{r}_u \times \mathbf{r}_v$, ed evita così il problema.

::: check chk:surf-area
1. Calcola l'area della parte del piano $x + y + z = 1$ con $x, y, z \ge 0$ mediante la @prop:graph-surface-area.
2. Calcola $A(4, 1)$ e confrontalo con $2\pi$. La lanterna $L(4, 1)$ è più grande o più piccola del cilindro?
:::
