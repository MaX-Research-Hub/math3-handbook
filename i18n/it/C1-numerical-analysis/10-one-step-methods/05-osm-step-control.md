---
title: Stima dell'errore e controllo del passo
source: content/C1-numerical-analysis/10-one-step-methods/05-osm-step-control.md
source_hash: "235d20b8"
translator: agent
reviewed_by: ""
---

Un passo fisso è una cattiva scelta quando la soluzione cambia velocità. Un passo abbastanza piccolo per la parte veloce spreca lavoro sulla parte lenta. Un buon programma sceglie il passo man mano che avanza, in modo che ogni passo produca un errore vicino a una tolleranza data dall'utente. Per questo ha bisogno di una stima dell'errore locale che costi poco.

## Due stime

Il primo modo ripete un passo. Da $(t_n, y_n)$ si esegue un passo di ampiezza $h$, con risultato $y_h$, e due passi di ampiezza $h/2$, con risultato $w$. Se l'errore locale di un metodo di ordine $p$ è $C h^{p + 1}$ con una $C$ liscia, allora
$$ y(t_n + h) - w \approx \frac{w - y_h}{2^{p} - 1} . $$ {#eq:osm-half-steps}
L'@exr:osm-half-steps ricava questa relazione. La stima è affidabile, ma costa un secondo calcolo del passo.

Il secondo modo usa due metodi di Runge-Kutta che condividono i loro stadi. Una **coppia incorporata** è una coppia di metodi di Runge-Kutta espliciti con gli stessi $c$ e $A$, e due vettori di pesi $b$ e $\hat b$, di ordini $p$ e $q = p - 1$. I due risultati
$$ y_{n + 1} = y_n + h \sum_i b_i k_i , \qquad \hat y_{n + 1} = y_n + h \sum_i \hat b_i k_i $$
usano le stesse pendenze, e la loro differenza $h \sum_i (b_i - \hat b_i) k_i$ non richiede alcuna nuova valutazione di $f$.

::: theorem thm:osm-embedded-estimate (La stima dell'errore di una coppia incorporata)
Siano $y_{n + 1}$ e $\hat y_{n + 1}$ ottenuti da metodi di ordini $p$ e $q < p$, entrambi partendo da $y_n = y(t_n)$, e sia $\hat\tau_{n + 1} = y(t_{n + 1}) - \hat y_{n + 1}$ l'errore locale del metodo di ordine $q$. Allora
$$ y_{n + 1} - \hat y_{n + 1} = \hat\tau_{n + 1} + O(h^{p + 1}) . $$
:::

::: proof
La differenza è $(y(t_{n + 1}) - \hat y_{n + 1}) - (y(t_{n + 1}) - y_{n + 1}) = \hat\tau_{n + 1} - \tau_{n + 1}$, e $\tau_{n + 1} = O(h^{p + 1})$ per l'ordine del primo metodo.
:::

::: lean thm:osm-embedded-estimate
:::

Quindi la differenza stima l'errore del risultato di ordine inferiore, che è di grandezza $h^{q + 1}$. I programmi comunque proseguono con il risultato di ordine superiore $y_{n + 1}$, il cui errore è ancora più piccolo. Questo si chiama [estrapolazione locale]{.idx}. La stima è quindi pessimistica per $h$ piccolo, cioè prudente.

## La coppia di Dormand-Prince

La coppia di J. R. Dormand e P. J. Prince [@dormand1980] ha 7 stadi, ordine $p = 5$ per $b$ e ordine $q = 4$ per $\hat b$:
$$ \begin{array}{c|ccccccc} 0 & & & & & & & \\ \frac{1}{5} & \frac{1}{5} & & & & & & \\ \frac{3}{10} & \frac{3}{40} & \frac{9}{40} & & & & & \\ \frac{4}{5} & \frac{44}{45} & -\frac{56}{15} & \frac{32}{9} & & & & \\ \frac{8}{9} & \frac{19372}{6561} & -\frac{25360}{2187} & \frac{64448}{6561} & -\frac{212}{729} & & & \\ 1 & \frac{9017}{3168} & -\frac{355}{33} & \frac{46732}{5247} & \frac{49}{176} & -\frac{5103}{18656} & & \\ 1 & \frac{35}{384} & 0 & \frac{500}{1113} & \frac{125}{192} & -\frac{2187}{6784} & \frac{11}{84} & \\ \hline b & \frac{35}{384} & 0 & \frac{500}{1113} & \frac{125}{192} & -\frac{2187}{6784} & \frac{11}{84} & 0 \\ \hat b & \frac{5179}{57600} & 0 & \frac{7571}{16695} & \frac{393}{640} & -\frac{92097}{339200} & \frac{187}{2100} & \frac{1}{40} \end{array} $$ {#eq:osm-dopri}
L'ultima riga di $A$ coincide con $b$, quindi il valore all'ultimo stadio è $y_{n + 1}$ stesso, e $k_7 = f(t_{n + 1}, y_{n + 1})$ è la prima pendenza del passo successivo. Questo trucco, detto [primo uguale all'ultimo]{.idx} (FSAL), riduce il costo a 6 valutazioni per passo accettato, il minimo possibile per l'ordine 5 per la @prop:osm-butcher-barrier. Dormand e Prince scelsero i coefficienti liberi in modo che le costanti d'errore del metodo di ordine 5 siano piccole, poiché questo è il risultato che il programma conserva.

## Scegliere il passo

Sia $\mathrm{tol}$ la tolleranza. Il programma divide ogni componente della stima per la scala $\mathrm{sc}_i = \mathrm{tol} \, (1 + \max(\lvert y_{n, i} \rvert, \lvert y_{n + 1, i} \rvert))$, così $\mathrm{tol}$ agisce come tolleranza assoluta per componenti piccole e come tolleranza relativa per componenti grandi. Misura il risultato nella norma a radice quadrata della media dei quadrati:
$$ \mathrm{err} = \Big( \frac{1}{n} \sum_{i = 1}^{n} \Big( \frac{y_{n + 1, i} - \hat y_{n + 1, i}}{\mathrm{sc}_i} \Big)^{2} \Big)^{1/2} . $$
Se $\mathrm{err} \le 1$ il passo viene accettato, altrimenti viene respinto e ripetuto con un passo più piccolo. In entrambi i casi l'ampiezza del passo successivo deriva dal modello $\mathrm{err} \approx C h^{q + 1}$. Il passo $h_{\mathrm{new}}$ con $C h_{\mathrm{new}}^{q + 1} = 1$ è $h \, \mathrm{err}^{-1/(q + 1)}$, e il programma usa
$$ h_{\mathrm{new}} = h \cdot \min\big( 5, \; \max\big( 0.2, \; 0.9 \cdot \mathrm{err}^{-1/(q + 1)} \big) \big) . $$ {#eq:osm-step-formula}
Il fattore $0.9$ mira leggermente al di sotto della tolleranza, così che il passo successivo non venga respinto per una piccola variazione di $C$. I limiti $0.2$ e $5$ impediscono al passo di cambiare troppo rapidamente, poiché il modello è valido solo per piccole variazioni di $h$. Dopo un passo respinto il passo non cresce. Questo è il **controllo del passo**. Ecco il nucleo del programma Go, con $q + 1 = 5$:

```go file=examples/C1/ode/ode.go region=dopri
err := 0.0
for m := 0; m < n; m++ {
    e := 0.0 // the difference of the values of order 5 and order 4
    for j := 0; j < 7; j++ {
        e += h * (dpB5[j] - dpB4[j]) * k[j][m]
    }
    sc := tol * (1 + math.Max(math.Abs(y[m]), math.Abs(z[m])))
    err += (e / sc) * (e / sc)
}
err = math.Sqrt(err / float64(n)) // the estimate divided by the tolerance
hnew := h * math.Min(facmax, math.Max(facmin, fac*math.Pow(1/err, 0.2)))
if err <= 1 { // accept the step
    t, y = t+h, z
    r.T, r.Y = append(r.T, t), append(r.Y, z)
    k[0] = k[6] // the first slope of the next step costs nothing
} else {
    r.Rejected++
    hnew = math.Min(hnew, h) // do not grow after a rejection
}
h = hnew
```

## L'orbita di Arenstorf

Un veicolo spaziale di massa trascurabile si muove nel piano della Terra e della Luna. In coordinate che ruotano con i due corpi, con la Terra in $(-\mu, 0)$ e la Luna in $(\nu, 0)$, $\nu = 1 - \mu$, la sua posizione soddisfa
$$ \begin{aligned} y_1'' &= y_1 + 2 y_2' - \nu \frac{y_1 + \mu}{D_1} - \mu \frac{y_1 - \nu}{D_2} , & D_1 &= ((y_1 + \mu)^{2} + y_2^{2})^{3/2} , \\ y_2'' &= y_2 - 2 y_1' - \nu \frac{y_2}{D_1} - \mu \frac{y_2}{D_2} , & D_2 &= ((y_1 - \nu)^{2} + y_2^{2})^{3/2} , \end{aligned} $$ {#eq:osm-arenstorf}
con $\mu = 0.012277471$. R. Arenstorf trovò orbite periodiche di questo problema. Con $y(0) = (0.994, 0)$ e $y'(0) = (0, -2.00158510637908)$ l'orbita si chiude dopo il periodo $T = 17.0652165601580$ [@hairer1993, Sezione II.0].

La @fig:osm-arenstorf mostra l'orbita e i passi della coppia di Dormand-Prince con $\mathrm{tol} = 10^{-6}$. Il programma richiede 134 passi accettati e 40 respinti, con in totale 1045 valutazioni di $f$. Dei 134 passi, 35 iniziano entro una distanza 0.1 dalla Luna, ma coprono solo l'1.7 per cento del periodo.

::: figure fig:osm-arenstorf {fig=c1-osm-arenstorf width=0.9}
L'orbita di Arenstorf su un periodo, in coordinate che ruotano con la Terra (punto sinistro) e la Luna (punto destro). La curva è calcolata con la coppia di Dormand-Prince con $\mathrm{tol} = 10^{-12}$. I punti sono i 135 punti che la coppia accetta con $\mathrm{tol} = 10^{-6}$: fitti vicino alla Luna, radi sulle anse ampie.
:::

La @fig:osm-step-sizes mostra le ampiezze dei passi in funzione di $t$. Con $\mathrm{tol} = 10^{-6}$ il passo è tra $0.09$ e $0.3$ sulle anse ampie, e cala a ogni passaggio vicino alla Terra. Vicino alla Luna, all'inizio e alla fine del periodo, scende a circa $10^{-3}$. Il passo più grande è più di 200 volte il più piccolo. Con $\mathrm{tol} = 10^{-10}$ la curva ha la stessa forma, spostata verso il basso di un fattore circa 6, e non ci sono passi respinti. Il fattore 6 è vicino a $10^{4/5} = 6.3$, come prevede il modello $\mathrm{err} \approx C h^{5}$.

::: figure fig:osm-step-sizes {fig=c1-osm-step-sizes width=0.8}
Le ampiezze dei passi scelte dalla coppia di Dormand-Prince sull'orbita di Arenstorf, in funzione di $t$, in scala logaritmica, con $\mathrm{tol} = 10^{-6}$ (in nero) e $\mathrm{tol} = 10^{-10}$ (in colore). I cerchi vuoti segnano i passi respinti della prima esecuzione. I passi sono piccoli a entrambe le estremità del periodo, vicino alla Luna, e calano nei passaggi vicino alla Terra.
:::

Il controllo del passo conviene. La @fig:osm-work confronta il lavoro e l'errore dopo un periodo del problema di Keplero con eccentricità $0.8$, dove il pianeta passa vicino al sole. Il metodo di Eulero ha ancora un errore di $0.15$ con un milione di valutazioni. RK4 con passo fisso ha bisogno di 16 384 valutazioni per l'errore $1.5 \cdot 10^{-6}$. La coppia di Dormand-Prince raggiunge $3 \cdot 10^{-6}$ con 883 valutazioni, circa 18 volte meno per un errore analogo, e $1.5 \cdot 10^{-9}$ con 3511.

::: figure fig:osm-work {fig=c1-osm-work width=0.8}
L'errore dopo un periodo del problema di Keplero con eccentricità $0.8$, in funzione del numero di valutazioni di $f$, in scala logaritmica sui due assi. Il metodo di Eulero e il RK4 usano passi fissi, e la coppia di Dormand-Prince usa $\mathrm{tol} = 10^{-3}, \dots, 10^{-12}$. La coppia adattiva richiede molte meno valutazioni a parità di errore.
:::

::: pitfall pit:osm-tolerance
La tolleranza controlla l'errore locale di ogni passo, non l'errore globale. Gli errori locali si propagano e possono crescere, come nel @thm:osm-convergence. Sull'oscillatore $y_1' = y_2$, $y_2' = -y_1$ su $0 \le t \le 20$, i test del programma Go trovano errori globali fino a 11 volte $\mathrm{tol}$. Per verificare un risultato, risolvi di nuovo con una tolleranza 10 o 100 volte più piccola e confronta.
:::

::: check chk:osm-step-control
1. Due mezzi passi di RK4 danno $w$, e un passo intero dà $y_h$, con $w - y_h = 3 \cdot 10^{-8}$. Stima l'errore di $w$.
2. Un passo della coppia di Dormand-Prince dà $\mathrm{err} = 32$. Viene accettato? Qual è l'ampiezza del passo successivo?
3. Perché la coppia di Dormand-Prince costa 6 e non 7 valutazioni per passo accettato?
:::
