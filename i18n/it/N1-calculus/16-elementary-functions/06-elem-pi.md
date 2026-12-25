---
title: Il numero pi greco
source: content/N1-calculus/16-elementary-functions/06-elem-pi.md
source_hash: "e5b27dbe"
translator: agent
reviewed_by: ""
---

A scuola $\pi$ è il rapporto tra la lunghezza di una circonferenza e il suo diametro. Questo richiede la lunghezza di una curva, che non abbiamo. Ma $\pi$ compare anche nel seno e nel coseno: a scuola, $\cos(\pi/2) = 0$, e $\pi/2$ è il primo zero positivo del coseno. Ribaltiamo il ragionamento e lo usiamo come definizione. Prima dobbiamo dimostrare che il coseno ha un primo zero positivo.

::: theorem thm:pi-well-defined (Il primo zero del coseno)
Il coseno ha esattamente uno zero $z$ nell'intervallo $[0, 2]$, e $\cos x > 0$ per $0 \le x < z$. Inoltre $\sqrt 2 < z < 1.5925$.
:::

::: proof
Per l'@eq:elem-sin-cos-bounds, $\cos 2 \le 1 - 2 + \tfrac{16}{24} = -\tfrac13 < 0$, mentre $\cos 0 = 1 > 0$. Il coseno è continuo, quindi il @thm:intermediate-value garantisce uno zero in $(0, 2)$.

Per $0 < x \le 2$, l'@eq:elem-sin-cos-bounds dà $\sin x \ge x - x^3/6 = x(1 - x^2/6) \ge x(1 - \tfrac46) > 0$. Quindi $\cos' = -\sin < 0$ su $(0, 2]$, e per la @prop:derivative-sign-monotone il coseno è strettamente decrescente su $[0, 2]$. Quindi lì ha un solo zero $z$, ed è positivo su $[0, z)$.

Per le stime di $z$: $\cos \sqrt 2 \ge 1 - \tfrac22 = 0$, e in realtà $\cos \sqrt 2 > 0$, poiché nella serie a segni alterni il termine $x^4/24$ è maggiore del successivo. Il coseno è decrescente, quindi $z > \sqrt 2$. Il polinomio di quarto grado $1 - x^2/2 + x^4/24$ ha il suo zero in $[0, 2]$ in $x^2 = 6 - 2\sqrt 3$, cioè in $x = 1.59245$, ed è un maggiorante per il coseno. Quindi $\cos 1.5925 < 0$, e $z < 1.5925$.
:::

::: lean thm:pi-well-defined
:::

::: definition def:pi (Il numero pi greco)
Il numero **pi greco** è $\pi = 2z$, dove $z$ è lo zero del coseno in $[0, 2]$ del @thm:pi-well-defined. Quindi $\cos(\pi/2) = 0$, e $2.828 < \pi < 3.185$.
:::

La @fig:elem-first-zero-cos illustra la dimostrazione: le due somme parziali della serie del coseno chiudono in mezzo il suo zero. Due termini in più della serie danno, nello stesso modo, $1.56990 < \pi/2 < 1.57083$, quindi $3.1398 < \pi < 3.1417$. Il valore esatto è $\pi = 3.14159265\dots$.

::: figure fig:elem-first-zero-cos {fig=n1-first-zero-cos width=0.8}
Su $[0, 2]$ il coseno (colore) sta tra le somme parziali $1 - x^2/2$ (tratteggiata) e $1 - x^2/2 + x^4/24$ (punteggiata) della sua serie. I loro zeri $\sqrt 2 = 1.41421$ e $1.59245$ chiudono in mezzo lo zero $\pi/2 = 1.57080$ del coseno.
:::

## Periodicità

Dallo zero del coseno ricaviamo tutti i valori noti. Per la @prop:sin-sq-add-cos-sq, $\sin^2(\pi/2) = 1$, e $\sin(\pi/2) > 0$ per la dimostrazione sopra, quindi $\sin(\pi/2) = 1$. Le formule di addizione con $y = \pi/2$ danno
$$ \sin\Bigl(x + \frac\pi2\Bigr) = \cos x , \qquad \cos\Bigl(x + \frac\pi2\Bigr) = -\sin x . $$ {#eq:elem-quarter-turn}
Applicandole due volte e quattro volte si ha
$$ \sin(x + \pi) = -\sin x , \quad \cos(x + \pi) = -\cos x , \quad \sin(x + 2\pi) = \sin x , \quad \cos(x + 2\pi) = \cos x . $$ {#eq:elem-periodic}

::: proposition prop:elem-periodic (Periodi e zeri)
1. $\sin$ e $\cos$ hanno periodo $2\pi$, e nessun periodo positivo più piccolo.
2. $\sin x = 0$ esattamente quando $x = k\pi$ per un intero $k$, e $\cos x = 0$ esattamente quando $x = \pi/2 + k\pi$.
3. $\sin \pi = 0$, $\cos \pi = -1$, $\sin(3\pi/2) = -1$ e $\cos(3\pi/2) = 0$.
:::

::: proof
Il punto 3 segue dall'@eq:elem-quarter-turn con $x = \pi/2$ e $x = \pi$. Per il punto 2: il coseno è pari e positivo su $[0, \pi/2)$, quindi è positivo su $(-\pi/2, \pi/2)$. Poiché $\sin x = \cos(x - \pi/2)$ per l'@eq:elem-quarter-turn, il seno è positivo su $(0, \pi)$. Per $\sin(x + \pi) = -\sin x$, è negativo su $(\pi, 2\pi)$. Quindi in $[0, 2\pi)$ il seno è zero solo in 0 e $\pi$, e per periodicità i suoi zeri sono i $k\pi$. Gli zeri di $\cos x = \sin(x + \pi/2)$ si ricavano da questi. Per il punto 1, il periodo $2\pi$ è nell'@eq:elem-periodic. Se $p > 0$ è un periodo di $\sin$, allora $\sin p = \sin 0 = 0$, quindi $p = k\pi$ con $k \ge 1$. Per $p = \pi$, $\sin(x + \pi) = -\sin x$ differisce da $\sin x$ in $x = \pi/2$; quindi $p \ge 2\pi$. Lo stesso vale per il coseno.
:::

La @fig:elem-sin-cos mostra le due funzioni su due periodi. Il grafico di $\cos$ è il grafico di $\sin$ traslato a sinistra di $\pi/2$, che è l'@eq:elem-quarter-turn.

::: figure fig:elem-sin-cos {fig=n1-sin-cos width=1}
$\sin x$ (colore) e $\cos x$ (tratteggiata) su $[-2\pi, 2\pi]$, calcolate dalle loro serie. Gli zeri del seno sono i multipli di $\pi$, e quelli del coseno sono i multipli dispari di $\pi/2$.
:::

## La circonferenza goniometrica

Il punto $(\cos t, \sin t)$ appartiene alla circonferenza goniometrica $x^2 + y^2 = 1$, per la @prop:sin-sq-add-cos-sq. Quando $t$ va da 0 a $2\pi$, il punto percorre una volta intera la circonferenza.

::: proposition prop:elem-circle (La circonferenza goniometrica)
Per ogni punto $(a, b)$ con $a^2 + b^2 = 1$ esiste esattamente un $t \in [0, 2\pi)$ tale che $(\cos t, \sin t) = (a, b)$.
:::

::: proof
Su $[0, \pi]$ il coseno è continuo e strettamente decrescente, poiché $\cos' = -\sin < 0$ su $(0, \pi)$, e va da $\cos 0 = 1$ a $\cos \pi = -1$. Esiste quindi esattamente un $s \in [0, \pi]$ con $\cos s = a$, e $\sin s = \sqrt{1 - a^2} = |b|$, poiché $\sin s \ge 0$. Se $b \ge 0$, prendiamo $t = s$. Se $b < 0$, allora $s \ne 0, \pi$; prendiamo $t = 2\pi - s \in (\pi, 2\pi)$, dove $\cos t = \cos s = a$ e $\sin t = -\sin s = b$. Per l'unicità: un $t \in [0, \pi]$ ha $\sin t \ge 0$ ed è determinato da $\cos t = a$; un $t \in (\pi, 2\pi)$ ha $\sin t < 0$, e $2\pi - t \in (0, \pi)$ è determinato da $\cos(2\pi - t) = a$.
:::

La @fig:elem-unit-circle mostra il punto per $t = 1$, in $(\cos 1, \sin 1) = (0.5403, 0.8415)$. In N2 calcoleremo la lunghezza dell'arco della circonferenza da $(1, 0)$ a $(\cos t, \sin t)$ e troveremo che è $t$. Allora $t$ è l'angolo in radianti, la lunghezza della circonferenza goniometrica è $2\pi$, e la definizione scolastica di $\pi$ coincide con la nostra. Fino a quel momento, l'angolo è il numero $t$ della @prop:elem-circle.

::: figure fig:elem-unit-circle {fig=n1-unit-circle width=0.5}
I punti $(\cos t, \sin t)$ per $t = k\pi/6$, $k = 0, \dots, 11$, sulla circonferenza goniometrica, e il punto per $t = 1$. Il cateto orizzontale del suo triangolo è lungo $\cos 1$ e quello verticale $\sin 1$.
:::

## Calcolo del seno

Il metodo dell'@alg:exp-series va bene anche per il seno, con il periodo al posto di $\ln 2$. Scrivi $x = k\pi/2 + r$ con $k$ intero e $|r| \le \pi/4$. Allora l'@eq:elem-quarter-turn, applicata $k$ volte, dice che $\sin x$ è uno tra $\sin r$, $\cos r$, $-\sin r$, $-\cos r$, a seconda del resto di $k$ nella divisione per 4.

::: algorithm alg:sin-series (seno con la riduzione dell'intervallo e le serie)
1. dato un numero reale $x$
2. poni $k$ = l'intero più vicino a $x/(\pi/2)$, e $r = x - k\pi/2$, quindi $|r| \le \pi/4$
3. calcola $\sin r$ e $\cos r$ con 12 termini delle loro serie, sommando dal termine più piccolo al più grande
4. in base al resto di $k$ nella divisione per 4, restituisci $\sin r$, $\cos r$, $-\sin r$ oppure $-\cos r$
:::

Per $|r| \le \pi/4$ il primo termine tralasciato è al massimo $(\pi/4)^{24}/24! = 4.9 \times 10^{-27}$. La funzione Go `Sin` memorizza $\pi/2$ come somma di tre numeri `float64`, per lo stesso motivo visto per $\ln 2$.

```go file=examples/N1/elementary/elementary.go region=sin
k := math.Round(x / (math.Pi / 2)) // x = k pi/2 + r with |r| <= pi/4
r := ((x - k*pio2A) - k*pio2B) - k*pio2C
s, c := sinCosSeries(r)
switch int(math.Mod(k, 4)+4) % 4 {
case 0:
    return s // sin(r)
case 1:
    return c // sin(r + pi/2) = cos r
case 2:
    return -s // sin(r + pi) = -sin r
default:
    return -c // sin(r + 3pi/2) = -cos r
}
```

I test confrontano `Sin` con `math.Sin` in circa 200000 punti di $[-10^5, 10^5]$, e l'errore massimo è di 1 unità nell'ultima cifra significativa. Alcuni valori:

| $x$ | $k$ | $k \bmod 4$ | `Sin(x)` | unità di scarto da `math.Sin` |
| ------ | ------ | -------- | ------------------------- | -------------- |
| 1 | 1 | 1 | $0.8414709848078965$ | 0 |
| 2 | 1 | 1 | $0.90929742682568171$ | 1 |
| 10 | 6 | 2 | $-0.54402111088936989$ | 0 |
| 100 | 64 | 0 | $-0.50636564110975879$ | 0 |
| 1000 | 637 | 1 | $0.82687954053200263$ | 0 |

::: check chk:elem-pi
1. Usa l'@eq:elem-quarter-turn per trovare $\sin(5\pi/2)$ e $\cos(7\pi/2)$.
2. Perché $\sin x > 0$ per $0 < x \le 2$? Quale disuguaglianza della dimostrazione lo mostra?
3. Per $x = 10$, trova $r$ dell'@alg:sin-series, e verifica che $\sin 10 = -\sin r$.
:::
