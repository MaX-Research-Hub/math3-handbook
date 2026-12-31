---
title: La discesa più rapida
source: content/C8-classical-mechanics/03-variational-principles/01-varp-opening.md
source_hash: "6791f4db"
translator: agent
reviewed_by: ""
---

Nel giugno 1696 Johann Bernoulli chiese ai matematici d'Europa la curva di discesa più rapida tra due punti [@bernoulli1696]. La curva è la **brachistocrona**, dalle parole greche per «più breve» e «tempo». Scriviamo il problema come un integrale e calcoliamo questo integrale per i fili della @fig:varp-opening.

## Il tempo lungo un filo

La perlina ha massa $m$, e la profondità $y$ si misura verso il basso a partire dal punto iniziale. La forza del filo è normale al filo e non compie lavoro. Quindi l'energia $\frac12 m v^2 - mgy$ mantiene il suo valore iniziale, che è $0$, e la velocità alla profondità $y$ è $v = \sqrt{2gy}$.

Sia il filo $\sigma(s) = (x(s), y(s))$ per $0 \le s \le 1$, una curva di classe $C^1$ con $\sigma(0) = (0, 0)$ e $y(s) > 0$ per $s > 0$. Un tratto di lunghezza $\lvert\sigma'(s)\rvert \, ds$ richiede il tempo $\lvert\sigma'(s)\rvert \, ds/v$. Il tempo di discesa è
$$ T(\sigma) = \int_0^1 \frac{\lvert\sigma'(s)\rvert}{\sqrt{2g\,y(s)}} \, ds . $$ {#eq:varp-descent-time}
Vicino a $s = 0$ la funzione integranda può non essere limitata, poiché la perlina parte da ferma. Se $y'(0) > 0$, allora $y(s) \ge cs$ per qualche $c > 0$ e per ogni $s \in [0, 1]$. La funzione integranda è allora al più $C/\sqrt s$ con una costante $C$, e l'integrale improprio converge.

Il segmento rettilineo $\sigma(s) = (as, bs)$ verso il punto $(a, b)$, con $a \ge 0$ e $b > 0$, ha tempo
$$ T = \sqrt{\frac{a^2 + b^2}{2gb}} \int_0^1 \frac{ds}{\sqrt s} = \sqrt{\frac{2(a^2 + b^2)}{gb}} . $$ {#eq:varp-line-time}
Per la cicloide (@def:pmc-cycloid) $x = r(\theta - \sin\theta)$, $y = r(1 - \cos\theta)$ l'elemento di lunghezza è $r\sqrt{2 - 2\cos\theta} \, d\theta$ e la velocità è $\sqrt{2gr(1 - \cos\theta)}$. Il quoziente è costante, $\sqrt{r/g} \, d\theta$. Quindi la perlina raggiunge il punto di parametro $\theta_1$ al tempo
$$ T = \theta_1 \sqrt{r/g} . $$ {#eq:varp-cycloid-time}

## Calcolo del tempo

::: algorithm alg:varp-descent-time (Il tempo di discesa lungo una curva)
1. In ingresso: una curva di classe $C^1$ $(x(s), y(s))$ su $[0, 1]$ con $y(0) = 0$, $y'(0) > 0$ e $y > 0$ su $(0, 1]$; $g > 0$; il numero $n \ge 1$ di nodi
2. poni $\Sigma = 0$
3. per $i = 0, \dots, n - 1$: poni $u = (i + \frac12)/n$ e $s = u^2$, e aggiungi $2u\lvert\sigma'(s)\rvert/\sqrt{2g\,y(s)}$ a $\Sigma$
4. restituisci $\Sigma/n$
:::

La sostituzione $s = u^2$ trasforma @eq:varp-descent-time nell'integrale di $f(u) = 2u\lvert\sigma'(u^2)\rvert/\sqrt{2g\,y(u^2)}$ su $[0, 1]$. Poiché $y(u^2)/u^2 \to y'(0) > 0$, la funzione $f$ ha un limite finito per $u = 0$. Quindi $f$ si estende a una funzione continua e le sue somme di punto medio convergono al suo integrale. I nodi non sono mai $0$, quindi il passo 3 divide per un numero positivo. La funzione `DescentTime` del pacchetto `variational` esegue questi passi.

```go file=examples/C8/variational/variational.go region=descent
sum := 0.0
for i := 0; i < n; i++ {
    u := (float64(i) + 0.5) / float64(n)
    s := u * u
    speed := math.Sqrt(2 * g * y(s))
    sum += 2 * u * math.Hypot(dx(s), dy(s)) / speed
}
return sum / float64(n)
```

::: example ex:varp-descent-times (Quattro fili verso un punto)
Sia $(a, b) = (\pi, 2)$ e $g = 9.81$. La cicloide con $r = 1$ raggiunge questo punto in $\theta_1 = \pi$, il suo punto più basso. Per usare l'algoritmo, poni $\theta = \pi\sqrt s$. Allora $y'(0) = \pi^2/2 > 0$ e $f$ è costante.

| Filo | Tempo in s |
| --- | --- |
| segmento rettilineo, @eq:varp-line-time | $1.18904$ |
| arco di circonferenza con centro $(R, 0)$, $R = (\pi^2 + 4)/(2\pi) = 2.20742$ | $1.02848$ |
| parabola $y = 2\sqrt{x/\pi}$ | $1.01287$ |
| cicloide, $\pi/\sqrt g$ | $1.00303$ |

Il segmento rettilineo richiede circa il $19$ percento in più della cicloide. Una partenza ripida dà subito velocità, e quel guadagno è maggiore della perdita dovuta al percorso più lungo. Galileo sapeva che gli archi di circonferenza sono più rapidi delle loro corde e dedusse che l'arco di circonferenza è il percorso più rapido [@galilei1914, Terza Giornata]. La tabella mostra che non è così.
:::

Una tabella di esempi non può dimostrare che la cicloide è la migliore tra tutte le curve. Per questo serve una condizione che la curva ottimale deve soddisfare.

::: check chk:varp-opening
1. Verifica che l'@eq:varp-line-time dà il tempo di caduta libera dall'altezza $b$ quando $a = 0$.
2. L'estremità di un filo rettilineo deve stare sulla retta verticale $x = a$, con $a > 0$. Quale estremità dà il tempo minimo, e quanto vale questo tempo?
3. Un filo parte orizzontalmente, come $\sigma(s) = (s, s^2)$. Che cosa dà l'@eq:varp-descent-time, e che cosa fa la perlina?
:::
