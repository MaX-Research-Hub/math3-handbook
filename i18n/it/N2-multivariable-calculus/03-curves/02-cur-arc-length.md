---
title: Lunghezza d'arco
source: content/N2-multivariable-calculus/03-curves/02-cur-arc-length.md
source_hash: "195be35a"
translator: agent
reviewed_by: ""
---

Quanto è lunga una curva? Per un segmento la risposta è la distanza tra gli estremi. Per un poligono sommiamo le lunghezze dei suoi lati. Per una curva che si piega l'approssimiamo con poligoni i cui vertici stanno sulla curva, e prendiamo la migliore approssimazione.

## Poligoni inscritti

Sia $\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$ una curva e sia $P$ una partizione $a = t_0 < t_1 < \dots < t_m = b$ di $[a, b]$ come in N1 (@def:mesh). I punti $\boldsymbol{\gamma}(t_0), \dots, \boldsymbol{\gamma}(t_m)$ sono i vertici di un poligono inscritto nella curva, e la sua lunghezza è
$$ \ell(\boldsymbol{\gamma}, P) = \sum_{i=1}^{m} \lVert \boldsymbol{\gamma}(t_i) - \boldsymbol{\gamma}(t_{i-1}) \rVert . $$ {#eq:cur-polygon-length}

Se aggiungiamo un punto $u$ tra $t_{i-1}$ e $t_i$, il lato da $\boldsymbol{\gamma}(t_{i-1})$ a $\boldsymbol{\gamma}(t_i)$ diventa due lati passanti per $\boldsymbol{\gamma}(u)$. Per la disuguaglianza triangolare i due nuovi lati insieme sono lunghi almeno quanto il vecchio. Quindi un raffinamento $Q$ di $P$, cioè una partizione che contiene tutti i punti di $P$, dà $\ell(\boldsymbol{\gamma}, Q) \ge \ell(\boldsymbol{\gamma}, P)$. I poligoni più fini seguono la curva più da vicino e sono più lunghi, come nella @fig:cur-inscribed-polygons.

::: figure fig:cur-inscribed-polygons {fig=n2-inscribed-polygons width=0.95}
Poligoni inscritti in un arco della cicloide dell'@eq:cur-cycloid, con 2, 4 e 8 lati a passi di parametro uguali. Le loro lunghezze sono circa 7.45, 7.82 e 7.95. Ogni raffinamento rende il poligono più lungo, e le lunghezze crescono verso la lunghezza d'arco 8 dell'@ex:cur-cycloid-length.
:::

::: definition def:arc-length (Lunghezza d'arco)
La **lunghezza d'arco** di una curva $\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$ è
$$ L(\boldsymbol{\gamma}) = \sup_P \ell(\boldsymbol{\gamma}, P) , $$
l'estremo superiore su tutte le partizioni $P$ di $[a, b]$. La curva è **rettificabile** se $L(\boldsymbol{\gamma})$ è finita.
:::

::: lean def:arc-length
:::

La partizione $\{a, b\}$ dà $L(\boldsymbol{\gamma}) \ge \lVert \boldsymbol{\gamma}(b) - \boldsymbol{\gamma}(a) \rVert$: nessuna curva è più corta del segmento tra i suoi estremi. Per il segmento $\boldsymbol{\gamma}(t) = \mathbf{p} + t(\mathbf{q} - \mathbf{p})$ su $[0, 1]$, ogni lato di un poligono inscritto è la parte $(t_i - t_{i-1})\lVert \mathbf{q} - \mathbf{p} \rVert$ del segmento. Quindi ogni $\ell(\boldsymbol{\gamma}, P)$ è uguale a $\lVert \mathbf{q} - \mathbf{p} \rVert$, e questa è la lunghezza.

::: proposition prop:cur-length-additive (Le lunghezze d'arco si sommano)
Sia $\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$ una curva e sia $a < c < b$. Allora la lunghezza di $\boldsymbol{\gamma}$ su $[a, b]$ è la somma delle sue lunghezze su $[a, c]$ e su $[c, b]$.
:::

::: proof
Una partizione $P_1$ di $[a, c]$ e una partizione $P_2$ di $[c, b]$ formano insieme una partizione $P$ di $[a, b]$ con $\ell(\boldsymbol{\gamma}, P) = \ell(\boldsymbol{\gamma}, P_1) + \ell(\boldsymbol{\gamma}, P_2)$. Prendiamo l'estremo superiore su $P_1$ e poi su $P_2$, e otteniamo che la lunghezza su $[a, b]$ è almeno la somma. Per la disuguaglianza opposta, sia $P$ una partizione di $[a, b]$ e aggiungiamo il punto $c$. Questo non rende il poligono più corto, e la nuova partizione si divide nelle partizioni $P_1$ di $[a, c]$ e $P_2$ di $[c, b]$. Quindi $\ell(\boldsymbol{\gamma}, P)$ è al più la somma delle due lunghezze, e lo è anche il suo estremo superiore.
:::

::: lean prop:cur-length-additive
:::

## La lunghezza di una curva liscia

Per una curva di classe $C^1$ la lunghezza è un integrale. Ci serve prima una disuguaglianza. L'integrale di una funzione continua $\mathbf{f} \colon [a, b] \to \mathbb{R}^n$ è il vettore degli integrali delle sue componenti, $\int_a^b \mathbf{f} = \big( \int_a^b f_1, \dots, \int_a^b f_n \big)$. È lineare, e il teorema fondamentale del calcolo in N1 (@thm:ftc-second) dà $\int_a^b \boldsymbol{\gamma}' = \boldsymbol{\gamma}(b) - \boldsymbol{\gamma}(a)$ per una curva di classe $C^1$, componente per componente.

::: lemma lem:cur-integral-norm (La norma di un integrale)
Per una funzione continua $\mathbf{f} \colon [a, b] \to \mathbb{R}^n$,
$$ \Big\lVert \int_a^b \mathbf{f}(t) \, dt \Big\rVert \le \int_a^b \lVert \mathbf{f}(t) \rVert \, dt . $$
:::

::: proof
Sia $\mathbf{v} = \int_a^b \mathbf{f}$. Se $\mathbf{v} = \mathbf{0}$ non c'è nulla da dimostrare. Altrimenti la linearità dell'integrale e la disuguaglianza di Cauchy-Schwarz dell'@eq:rn-cauchy-schwarz danno
$$ \lVert \mathbf{v} \rVert^2 = \mathbf{v} \cdot \int_a^b \mathbf{f} = \int_a^b \mathbf{v} \cdot \mathbf{f}(t) \, dt \le \int_a^b \lVert \mathbf{v} \rVert \, \lVert \mathbf{f}(t) \rVert \, dt = \lVert \mathbf{v} \rVert \int_a^b \lVert \mathbf{f}(t) \rVert \, dt , $$
dove la disuguaglianza tra gli integrali è la monotonia dell'integrale (@thm:integral-properties). Dividiamo per $\lVert \mathbf{v} \rVert > 0$.
:::

::: lean lem:cur-integral-norm
:::

::: theorem thm:arc-length-integral (Lunghezza d'arco come integrale)
Una curva $\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$ di classe $C^1$ è rettificabile, e la sua lunghezza è l'integrale della sua velocità scalare:
$$ L(\boldsymbol{\gamma}) = \int_a^b \lVert \boldsymbol{\gamma}'(t) \rVert \, dt . $$ {#eq:cur-arc-length}
:::

::: proof
Scriviamo $I = \int_a^b \lVert \boldsymbol{\gamma}' \rVert$. L'integrale esiste, perché la velocità scalare è continua (@thm:continuous-integrable).

Prima, $L(\boldsymbol{\gamma}) \le I$. Sia $P$ una partizione. Su ogni tratto, il teorema fondamentale e il @lem:cur-integral-norm danno
$$ \lVert \boldsymbol{\gamma}(t_i) - \boldsymbol{\gamma}(t_{i-1}) \rVert = \Big\lVert \int_{t_{i-1}}^{t_i} \boldsymbol{\gamma}'(t) \, dt \Big\rVert \le \int_{t_{i-1}}^{t_i} \lVert \boldsymbol{\gamma}'(t) \rVert \, dt . $$
La somma su $i$ dà $\ell(\boldsymbol{\gamma}, P) \le I$. Questo vale per ogni $P$, quindi $L(\boldsymbol{\gamma}) \le I$, e la curva è rettificabile.

Poi, $L(\boldsymbol{\gamma}) \ge I$. Sia $\varepsilon > 0$. La velocità $\boldsymbol{\gamma}'$ è continua sul compatto $[a, b]$, quindi è uniformemente continua per il @thm:uniform-continuity-rn. Prendiamo $\delta > 0$ tale che $\lVert \boldsymbol{\gamma}'(t) - \boldsymbol{\gamma}'(u) \rVert < \varepsilon$ quando $|t - u| < \delta$. Sia $P$ una partizione di maglia minore di $\delta$, e scriviamo $\Delta t_i = t_i - t_{i-1}$. Sul tratto $[t_{i-1}, t_i]$ scriviamo $\boldsymbol{\gamma}'(t) = \boldsymbol{\gamma}'(t_i) + (\boldsymbol{\gamma}'(t) - \boldsymbol{\gamma}'(t_i))$ e integriamo:
$$ \boldsymbol{\gamma}(t_i) - \boldsymbol{\gamma}(t_{i-1}) = \Delta t_i \, \boldsymbol{\gamma}'(t_i) + \int_{t_{i-1}}^{t_i} \big( \boldsymbol{\gamma}'(t) - \boldsymbol{\gamma}'(t_i) \big) \, dt . $$
Per il @lem:cur-integral-norm l'ultimo integrale ha norma al più $\varepsilon \Delta t_i$. Quindi la disuguaglianza triangolare inversa dà $\lVert \boldsymbol{\gamma}(t_i) - \boldsymbol{\gamma}(t_{i-1}) \rVert \ge \lVert \boldsymbol{\gamma}'(t_i) \rVert \Delta t_i - \varepsilon \Delta t_i$. Sommiamo su $i$:
$$ L(\boldsymbol{\gamma}) \ge \ell(\boldsymbol{\gamma}, P) \ge \sum_{i=1}^{m} \lVert \boldsymbol{\gamma}'(t_i) \rVert \, \Delta t_i - \varepsilon (b - a) . $$
La somma è una somma di Riemann della velocità scalare (@def:riemann-sum). Quando la maglia di $P$ tende a 0, essa tende a $I$ (@thm:riemann-sums-converge), e la disuguaglianza resta valida per ogni tale $P$. Quindi $L(\boldsymbol{\gamma}) \ge I - \varepsilon(b - a)$ per ogni $\varepsilon > 0$, e dunque $L(\boldsymbol{\gamma}) \ge I$.
:::

::: lean thm:arc-length-integral
:::

L'@eq:cur-arc-length dice che la distanza è l'integrale della velocità scalare. Per un punto mobile è quello che ci si aspetta: in un tempo breve $dt$ il punto si muove di circa $\lVert \boldsymbol{\gamma}'(t) \rVert \, dt$. La dimostrazione spiega anche perché i poligoni funzionano. Una corda breve è quasi la velocità per l'intervallo di tempo, e l'errore va a 0 con la maglia perché la velocità è uniformemente continua.

::: example ex:cur-cycloid-length (Lunghezze di un'elica, di una cicloide e di un grafico)
1. Un giro dell'elica $(r\cos t, r\sin t, ct)$, $0 \le t \le 2\pi$, ha velocità scalare costante $\sqrt{r^2 + c^2}$, quindi la sua lunghezza è $2\pi\sqrt{r^2 + c^2}$. Se tagliamo un cilindro lungo una retta e lo stendiamo su un piano, il giro diventa l'ipotenusa di un triangolo rettangolo con cateti $2\pi r$ e $2\pi c$.
2. Un arco della cicloide dell'@eq:cur-cycloid ha velocità scalare $2\sin(t/2)$ per $0 \le t \le 2\pi$, quindi la sua lunghezza è
$$ \int_0^{2\pi} 2\sin\tfrac{t}{2} \, dt = \Big[ -4\cos\tfrac{t}{2} \Big]_0^{2\pi} = 8 . $$
L'arco è 8 volte il raggio della ruota, un po' più della distanza $2\pi$ che la ruota percorre rotolando.
3. Il grafico di $f \in C^1([a, b])$ è la curva $(t, f(t))$ con velocità scalare $\sqrt{1 + f'(t)^2}$, quindi la sua lunghezza è $\int_a^b \sqrt{1 + f'(t)^2} \, dt$. Per $f(t) = \tfrac{2}{3} t^{3/2}$ su $[0, 3]$ la velocità scalare è $\sqrt{1 + t}$, e la lunghezza è $\big[ \tfrac{2}{3}(1 + t)^{3/2} \big]_0^3 = \tfrac{14}{3}$.
:::

Pochi integrali di questo tipo hanno una forma chiusa. L'ellisse $(2\cos t, \sin t)$ ha velocità scalare $\sqrt{4\sin^2 t + \cos^2 t}$, e la sua lunghezza $9.6884482205\dots$ è un integrale ellittico che non ha espressione con funzioni elementari. Allora calcoliamo la lunghezza con una formula di quadratura numerica di N1, oppure con poligoni inscritti.

::: algorithm alg:arc-length (Lunghezza d'arco con poligoni e con la regola di Simpson)
1. data una curva $\boldsymbol{\gamma}$ su $[a, b]$, la sua velocità scalare $v = \lVert \boldsymbol{\gamma}' \rVert$ e un numero pari $m$
2. Poni $h = (b - a)/m$, $p = 0$ e $\mathbf{x} = \boldsymbol{\gamma}(a)$
3. per $i = 1, \ldots, m$
4. | poni $\mathbf{y} = \boldsymbol{\gamma}(a + ih)$, aggiungi $\lVert \mathbf{y} - \mathbf{x} \rVert$ a $p$, e poni $\mathbf{x} = \mathbf{y}$
5. Poni $s$ uguale alla regola di Simpson per $v$ su $[a, b]$ con $m$ pannelli (@alg:simpson)
6. restituisci la lunghezza del poligono $p$ e l'integrale $s$
:::

La lunghezza del poligono $p$ è sempre al più la lunghezza vera. Per una curva di classe $C^2$ il suo errore cala come $h^2$, perché la corda di un tratto di lunghezza $h$ è più corta del tratto di una quantità dell'ordine di $h^3$. La regola di Simpson su una velocità scalare liscia ha un errore di ordine $h^4$. Per l'ellisse il test Go stampa $m$, la lunghezza del poligono e il suo errore, poi il valore di Simpson e il suo errore:

```text
m=8  9.4498195444  2.4e-01  9.7646514975  7.6e-02
m=16  9.6263503568  6.2e-02  9.6913221492  2.9e-03
m=32  9.6728923825  1.6e-02  9.6884601615  1.2e-05
m=64  9.6845578547  3.9e-03  9.6884482212  6.2e-10
```

L'errore del poligono cala di un fattore circa 4 a ogni riga. L'errore di Simpson cala molto più in fretta, perché la velocità scalare dell'ellisse è liscia e periodica. La funzione che calcola la lunghezza del poligono segue l'algoritmo.

```go file=examples/N2/arclength/arclength.go region=polygon
h := (b - a) / float64(m)
p := 0.0
x := gamma(a)
for i := 1; i <= m; i++ {
    y := gamma(a + float64(i)*h)
    p += dist(x, y)
    x = y
}
return p
```

## Una curva senza lunghezza

Una curva continua non è sempre rettificabile. I suoi poligoni possono crescere senza limite quando la curva oscilla in fretta.

::: example ex:cur-non-rectifiable (Una curva di lunghezza infinita)
Sia $\boldsymbol{\gamma}(t) = (t, \, t\sin(1/t))$ per $0 < t \le 1$ e $\boldsymbol{\gamma}(0) = (0, 0)$. Poiché $|t\sin(1/t)| \le t$, la curva è continua in 0, ed è continua altrove come composizione. La sua immagine oscilla tra le rette $y = t$ e $y = -t$, come nella @fig:cur-non-rectifiable.

Prendiamo i tempi $t_k = 2/((2k + 1)\pi)$, dove $\sin(1/t_k) = \pm 1$ con segni alterni. Allora le seconde componenti di $\boldsymbol{\gamma}(t_k)$ e $\boldsymbol{\gamma}(t_{k+1})$ sono $\pm t_k$ e $\mp t_{k+1}$, quindi il lato tra loro è più lungo di $t_k$. La partizione dei tempi $0 < t_m < \dots < t_1 < 1$ dà un poligono di lunghezza almeno
$$ \sum_{k=1}^{m-1} t_k = \frac{2}{\pi} \sum_{k=1}^{m-1} \frac{1}{2k + 1} , $$
che tende all'infinito con $m$, come la serie armonica. Quindi $L(\boldsymbol{\gamma}) = \infty$. La curva è derivabile in ogni $t > 0$, ma $\boldsymbol{\gamma}'$ non è limitata vicino a 0, e il @thm:arc-length-integral non si applica.
:::

::: figure fig:cur-non-rectifiable {fig=n2-non-rectifiable width=0.8}
La curva $(t, t\sin(1/t))$ per $0 \le t \le 0.4$, tra le rette tratteggiate $y = \pm t$. I punti segnati corrispondono ai tempi $t_k = 2/((2k + 1)\pi)$, dove la curva tocca le rette. Il poligono per i punti ha lunghezza infinita, benché resti in un insieme limitato.
:::

::: check chk:cur-arc-length
1. Calcola la lunghezza della curva $(e^t\cos t, e^t\sin t)$ per $0 \le t \le 1$.
2. Dimostra che $\ell(\boldsymbol{\gamma}, P) \le L(\boldsymbol{\gamma})$ è un'uguaglianza per ogni $P$ se $\boldsymbol{\gamma}$ è un segmento, e dai una curva per cui è una disuguaglianza stretta con $P = \{a, b\}$.
:::
