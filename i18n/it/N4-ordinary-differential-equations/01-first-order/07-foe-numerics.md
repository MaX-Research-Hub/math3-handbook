---
title: Risolvere con un programma
source: content/N4-ordinary-differential-equations/01-first-order/07-foe-numerics.md
source_hash: "b0301a6a"
translator: agent
reviewed_by: ""
---

La maggior parte delle equazioni di questo libro non ha una formula per le soluzioni, e il nostro esempio $y' = y^2 - t$ è una di queste. Un programma calcola valori approssimati. N1 dà due metodi (l'@alg:euler-method e l'@alg:heun-method): il [[euler-method|metodo di Eulero]] ha ordine 1, quindi raddoppiando il passo si dimezza l'errore, e il metodo di Heun ha ordine 2. Questa sezione aggiunge il metodo che la maggior parte dei programmi usa per i problemi non rigidi, e verifica i tre metodi su un'equazione con soluzione nota.

## Il metodo di Runge-Kutta classico

Il metodo di Eulero usa la pendenza all'inizio di un passo. Il metodo di Heun usa la media delle pendenze all'inizio e alla fine prevista. Il metodo di ordine 4 usa quattro pendenze: una all'inizio, due nel punto medio e una alla fine.

::: algorithm alg:foe-rk4 (Il metodo di Runge-Kutta classico)
1. dati: la funzione $f$, il punto iniziale $(t_0, y_0)$, il passo $h > 0$ e il numero di passi $n$
2. per $k = 0, 1, \dots, n - 1$:
3. $\quad$ poni $s_1 = f(t_k, y_k)$ e $s_2 = f(t_k + \tfrac12 h, y_k + \tfrac12 h s_1)$
4. $\quad$ poni $s_3 = f(t_k + \tfrac12 h, y_k + \tfrac12 h s_2)$ e $s_4 = f(t_k + h, y_k + h s_3)$
5. $\quad$ poni $y_{k+1} = y_k + \tfrac16 h (s_1 + 2 s_2 + 2 s_3 + s_4)$ e $t_{k+1} = t_0 + (k + 1) h$
6. restituisci $y_0, y_1, \dots, y_n$
:::

Il pacchetto Go `rk` di questo volume contiene i tre metodi per $y$ in $\mathbb{R}^n$. Un campo è una funzione `Field` di $t$ e un vettore $y$, e un metodo fa un passo. I passi da 3 a 5 sono queste righe della funzione `RK4`.

```go file=examples/N4/rk/rk.go region=rk4
k1 := f(t, y)
k2 := f(t+h/2, axpy(y, h/2, k1))
k3 := f(t+h/2, axpy(y, h/2, k2))
k4 := f(t+h, axpy(y, h, k3))
z := make([]float64, len(y))
for i := range y {
    z[i] = y[i] + h/6*(k1[i]+2*k2[i]+2*k3[i]+k4[i])
}
return z
```

Qui `axpy(y, a, x)` è $y + a x$. La funzione `Solve` applica un metodo sulla griglia ed è il ciclo del passo 2.

```go file=examples/N4/rk/rk.go region=solve
h := (t1 - t0) / float64(n)
ts := make([]float64, n+1)
ys := make([][]float64, n+1)
ts[0], ys[0] = t0, append([]float64(nil), y0...)
for k := 0; k < n; k++ {
    ys[k+1] = m(f, ts[k], ys[k], h)
    ts[k+1] = t0 + float64(k+1)*h
}
return ts, ys
```

I pesi $\frac16, \frac26, \frac26, \frac16$ vengono da una regola che conosci. Quando $f$ dipende solo da $t$, l'equazione è $y' = f(t)$ e la sua soluzione è un integrale. Allora $s_2 = s_3 = f(t_k + \frac12 h)$, e il passo è
$$ y_{k+1} = y_k + \frac{h}{6} \Big( f(t_k) + 4 f\big(t_k + \tfrac{h}{2}\big) + f(t_k + h) \Big) , $$ {#eq:foe-rk4-simpson}
che è la [[simpson-rule|regola di Simpson]] su $[t_k, t_k + h]$. Per il @thm:simpson-error il suo errore in un passo è al massimo una costante moltiplicata per $h^5$, e in $n = (t_1 - t_0)/h$ passi è al massimo una costante moltiplicata per $h^4$.

## Una prova con una soluzione nota

Per $y' = y$, $y(0) = 1$, il valore esatto in $t = 1$ è $e$. Un passo di ciascun metodo moltiplica $y$ per un polinomio in $h$:
$$ 1 + h , \qquad 1 + h + \frac{h^2}{2} , \qquad 1 + h + \frac{h^2}{2} + \frac{h^3}{6} + \frac{h^4}{24} . $$ {#eq:foe-rk-factors}
Questi sono i polinomi di Taylor di $e^h$ di grado $1$, $2$ e $4$. Con $h = 1/n$, il valore calcolato è la $n$-esima potenza del fattore. La tabella dà gli errori $|y_n - e|$ per $n$ passi di ampiezza $h = 1/n$.

| $n$ | Eulero | Heun | Runge-Kutta |
| --- | --- | --- | --- |
| 10 | $1.2454 \cdot 10^{-1}$ | $4.2010 \cdot 10^{-3}$ | $2.0843 \cdot 10^{-6}$ |
| 20 | $6.4984 \cdot 10^{-2}$ | $1.0908 \cdot 10^{-3}$ | $1.3580 \cdot 10^{-7}$ |
| 40 | $3.3218 \cdot 10^{-2}$ | $2.7788 \cdot 10^{-4}$ | $8.6662 \cdot 10^{-9}$ |
| 80 | $1.6797 \cdot 10^{-2}$ | $7.0127 \cdot 10^{-5}$ | $5.4731 \cdot 10^{-10}$ |
| 160 | $8.4463 \cdot 10^{-3}$ | $1.7614 \cdot 10^{-5}$ | $3.4385 \cdot 10^{-11}$ |

Ogni volta che $n$ raddoppia, l'errore del metodo di Eulero si divide per circa $2$, quello del metodo di Heun per circa $4$ e quello del metodo di Runge-Kutta per circa $16$. Quindi i tre metodi hanno ordine $1$, $2$ e $4$ su questo problema. Con $40$ passi, il metodo di ordine $4$ è più accurato del metodo di Eulero con dieci milioni di passi, a quattro valutazioni di $f$ per passo. La @fig:foe-rk-errors rappresenta la tabella su assi logaritmici, dove un errore $C h^p$ diventa una retta di pendenza $p$.

::: figure fig:foe-rk-errors {fig=n4-foe-rk-errors width=0.8}
Gli errori della tabella in funzione del passo $h$, su assi logaritmici, per $h = 1/10, \dots, 1/320$. I punti dei tre metodi si dispongono vicino a rette di pendenza $1$ (Eulero), $2$ (Heun) e $4$ (Runge-Kutta).
:::

Il test Go `TestOrder` del pacchetto applica i tre metodi a questo problema e verifica gli ordini misurati. Il test `TestSpring` risolve il sistema $x' = v$, $v' = -x$ in $\mathbb{R}^2$, la cui soluzione è $(\cos t, -\sin t)$ per $x(0) = 1$, $v(0) = 0$. I metodi funzionano sui sistemi senza modifiche, poiché i passi usano solo somme di vettori e multipli di vettori. Il Capitolo 2 mostra che ogni equazione di ordine $n$ è un sistema di $n$ equazioni del primo ordine, quindi lo stesso programma risolve anche equazioni di ordine superiore.

::: pitfall pit:foe-blow-up-numerics
Un programma dà un numero per ogni passo, anche dove la soluzione non esiste. La soluzione di $y' = y^2$, $y(0) = 1$ è $1/(1 - t)$, che tende all'infinito per $t \to 1$. Il metodo di Runge-Kutta con $h = 0.1$ dà $y(1) \approx 82.0$, e con $h = 0.05$ dà $y(1) \approx 164.0$. Entrambi sono finiti, e nessuno è vicino a un valore della soluzione. Il segnale di allarme è che il risultato cambia di molto quando si dimezza $h$. Non fidarti di un valore calcolato che non hai confrontato con quello a passo dimezzato.
:::

La tabella mostra l'ordine, ma non dimostra nulla per altre equazioni. Perché l'errore di un metodo di ordine $p$ su un intervallo limitato è al massimo una costante moltiplicata per $h^p$, e da che cosa dipende la costante? Come può un programma scegliere il passo da una stima dell'errore? Queste sono domande per il Capitolo 4, che dimostra che le soluzioni dipendono in modo regolare dai loro dati. È quella teoria a rendere possibili le stime dell'errore.

::: check chk:foe-numerics
1. Fai un passo del metodo di Runge-Kutta con $h = 1$ per $y' = 2t$, $y(0) = 0$. Perché il risultato è esatto?
2. Per $y' = -y$, $y(0) = 1$, trova il fattore di un passo di Runge-Kutta e la condizione su $h$ affinché i valori calcolati diminuiscano.
3. Con $n = 100$ un programma dà $2.4512$ e con $n = 200$ dà $2.4513$, sempre con il metodo di Runge-Kutta. Stima l'errore del secondo valore.
:::
