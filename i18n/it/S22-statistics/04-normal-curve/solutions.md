---
title: Soluzioni
source: content/S22-statistics/04-normal-curve/solutions.md
source_hash: "b4306aa5"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:nor-density
1. La regione è un rettangolo di area $4 \times 0.25 = 1$. La proporzione da 1 a 2.5 è $1.5 \times 0.25 = 0.375$.
2. No. L'area sotto la curva è $3 \times 0.5 = 1.5$, non 1.
3. La curva è simmetrica rispetto a $x = 5$, quindi per la @prop:nor-symmetric-median la mediana è 5 minuti. Verifica: l'area a sinistra di 5 è $5 \times 0.1 = 0.5$.
:::

::: answer chk:nor-standard
1. $\varphi(2) = \frac{e^{-2}}{\sqrt{2\pi}} \approx \frac{0.1353}{2.5066} \approx 0.0540$.
2. $\varphi(-0.7) = \varphi(0.7)$ per simmetria, e $\varphi(0.7) > \varphi(0.9)$ perché $\varphi$ decresce per $z \ge 0$. Quindi $\varphi(-0.7)$ è più grande.
3. No. Il valore massimo di $\varphi$ è $\varphi(0) \approx 0.3989$, che è minore di 0.5.
:::

::: answer chk:nor-areas
1. A sinistra di $-0.4$: $1 - \Phi(0.4) = 1 - 0.6554 = 0.3446$. A destra di $-0.4$: $1 - 0.3446 = 0.6554$. Tra $-0.4$ e $1.1$: $0.8643 - 0.3446 = 0.5197$.
2. $2\big(1 - \Phi(2.5)\big) = 2 \times 0.0062 = 0.0124$.
3. Per la @prop:nor-rules, punto 3, $\Phi(-0.3) = 1 - \Phi(0.3)$. Il motivo è la riflessione rispetto all'asse $y$, che manda l'area a sinistra di $-0.3$ sull'area a destra di $0.3$.
:::

::: answer chk:nor-any
1. $184 = 170 + 2 \times 7$, due deviazioni standard sopra la media. Circa il 95% si trova entro due deviazioni standard e il restante 5% è diviso equamente tra le due code. Quindi circa il 2.5% supera 184 cm.
2. Gli estremi hanno $z = \frac{163 - 170}{7} = -1$ e $z = \frac{180.5 - 170}{7} = 1.5$. La proporzione è $\Phi(1.5) - \Phi(-1) = 0.9332 - 0.1587 = 0.7745$.
3. L'altezza di una curva di densità non è una proporzione. La curva con $\sigma = 0.5$ è larga la metà della curva standard e alta il doppio, quindi la sua area è comunque 1.
:::

::: answer chk:nor-data
1. «Al massimo 90» corrisponde all'area a sinistra di 90.5, con $z = \frac{90.5 - 100}{9.13} \approx -1.04$. La tabella dà $\Phi(1.04) \approx 0.851$, quindi la probabilità è circa $1 - 0.851 = 0.149$. Un computer dà il valore esatto 0.1487.
2. Il valore 100 ha $z = \frac{100 - 85}{12} = 1.25$. La curva normale colloca $1 - \Phi(1.25) = 0.1056$ della sua area sopra 100, dove nessun voto può trovarsi. Quindi l'istogramma non è vicino alla normale; ha una coda lunga a sinistra.
3. Un conteggio ha probabilità positiva in ogni numero intero, e la sua barra copre mezzo numero da ciascuna parte. Per una curva di densità un singolo numero ha area 0, quindi non c'è nulla da correggere.
:::

## Esercizi

::: solution exr:nor-density-check
(a) Sì: l'area è $5 \times 0.2 = 1$. (b) No: l'area è $3 \times 0.5 = 1.5$. (c) Sì: $f \ge 0$ e la regione è un triangolo con base 2 e altezza 1, di area 1. (d) No: la regione è un triangolo di area $\frac12 \times 1 \times 1 = \frac12$.
:::

::: solution exr:nor-uniform
(a) $4 \times \frac18 = 0.5$. (b) $1 \times \frac18 = 0.125$. (c) 0, per la @prop:nor-point. (d) La curva è simmetrica rispetto a 4, quindi la mediana è 4.
:::

::: solution exr:nor-table
(a) $0.7257$. (b) $1 - 0.9192 = 0.0808$. (c) $1 - 0.9893 = 0.0107$. (d) $0.6915 - 0.1587 = 0.5328$. (e) $0.9332 - 0.6915 = 0.2417$. (f) $2(1 - 0.9641) = 0.0718$.
:::

::: solution exr:nor-phi-values
(a) $\varphi(0.5) \approx 0.3521$ e $\varphi(-2.5) = \varphi(2.5) \approx 0.0175$.

(b) Per il punto 2 del @thm:nor-shape, $\varphi(-0.2) = \varphi(0.2)$ e $\varphi(-1) = \varphi(1)$. Per il punto 3, $\varphi$ decresce per $z \ge 0$, e $0.2 < 0.3 < 1$. Quindi $\varphi(-0.2) > \varphi(0.3) > \varphi(-1)$.
:::

::: solution exr:nor-test-scores
(a) $130 = 100 + 2 \times 15$, quindi circa $\frac{5\%}{2} = 2.5\%$. (b) Da $\mu - \sigma$ a $\mu + \sigma$: circa il 68%. (c) $70 = 100 - 2 \times 15$: circa il 2.5%. (d) Da $\mu$ a $\mu + 3\sigma$: la metà di 99.7%, circa 49.85%.
:::

::: solution exr:nor-apples
(a) $z = \frac{120 - 150}{20} = -1.5$, e $\Phi(-1.5) = 1 - 0.9332 = 0.0668$. (b) $z = -0.5$ e $z = 1.5$, e $0.9332 - (1 - 0.6915) = 0.6247$. (c) $z = 2.5$, e $1 - 0.9938 = 0.0062$.
:::

::: solution exr:nor-triangle-median
(a) $f(x) \ge 0$ su $[0, 2]$, e la regione sotto il grafico è un triangolo con base 2 e altezza $f(0) = 1$. La sua area è $\frac12 \times 2 \times 1 = 1$.

(b) La regione a sinistra di $t$ è un trapezio con lati paralleli $f(0) = 1$ e $f(t) = 1 - \frac{t}{2}$ e larghezza $t$. La sua area è $\frac{t}{2}\left(1 + 1 - \frac{t}{2}\right) = t - \frac{t^2}{4}$.

(c) Risolvi $t - \frac{t^2}{4} = \frac12$, cioè $t^2 - 4t + 2 = 0$. Le radici sono $2 \pm \sqrt{2}$, e solo $2 - \sqrt{2} \approx 0.586$ appartiene a $[0, 2]$. La mediana si trova a sinistra di 1, perché la curva è più alta a sinistra: lì c'è più area.
:::

::: solution exr:nor-coin-400
Prendiamo l'area da 189.5 a 210.5. Gli estremi hanno $z = \pm\frac{10.5}{10} = \pm 1.05$, quindi la stima è $2 \times 0.8531 - 1 = 0.7062$. Differisce dal valore esatto di 0.0001.
:::

::: solution exr:nor-same-for-all
(a) Il valore $\mu + \sigma$ ha $z = 1$ per ogni $\mu$ e $\sigma$. Per il @thm:nor-any, la proporzione al di sopra è $1 - \Phi(1) = 0.1587$ in ogni caso.

(b) Gli estremi hanno $z = -0.5$ e $z = 2$, quindi la proporzione è $\Phi(2) - \Phi(-0.5) = 0.9772 - 0.3085 = 0.6687$.
:::

::: solution exr:nor-check-list
(a) Gli scarti rispetto a 20 sono $-8, -5, -4, -2, -1, 0, 1, 2, 4, 13$. I loro quadrati hanno somma $64 + 25 + 16 + 4 + 1 + 0 + 1 + 4 + 16 + 169 = 300$. Quindi $\sigma^2 = \frac{300}{10} = 30$ e $\sigma = \sqrt{30} \approx 5.48$.

(b) Entro una deviazione standard, da 14.52 a 25.48, cadono 8 valori da 15 a 24: 80%. Entro due, da 9.05 a 30.95, ne cadono 9: 90%. La regola prevede 68% e 95%.

(c) Con 10 valori, un solo valore sposta la percentuale di 10 punti, quindi il confronto dice poco. Il valore 33 è lontano dagli altri, e gli altri nove valori sono approssimativamente simmetrici rispetto a 19.5. Non possiamo decidere; servono più dati.
:::

::: solution exr:nor-rule-reverse
L'intervallo è $\mu \pm 2\sigma$, quindi $\mu = \frac{40 + 80}{2} = 60$ e $4\sigma = 40$, $\sigma = 10$. Il valore 70 è $\mu + \sigma$, quindi la proporzione al di sopra è circa $\frac{100\% - 68\%}{2} = 16\%$.
:::

::: solution exr:nor-two-machines
(a) Per A, $z = \frac{990 - 1000}{8} = -1.25$. Per B, $z = \frac{990 - 1005}{12} = -1.25$. Entrambe producono una proporzione $1 - \Phi(1.25) = 0.1056$ di sacchetti sotto 990 g, la stessa proporzione.

(b) Per A, $z = \frac{20}{8} = 2.5$ e la proporzione è $1 - 0.9938 = 0.0062$. Per B, $z = \frac{15}{12} = 1.25$ e la proporzione è 0.1056. La macchina B produce molti più sacchetti pesanti.
:::

::: solution exr:nor-set-mean
Il 2.5% più basso si trova sotto $z = -1.96$, poiché $\Phi(-1.96) = 1 - 0.975 = 0.025$. Quindi dobbiamo avere $\frac{1000 - \mu}{8} = -1.96$, da cui $\mu = 1000 + 1.96 \times 8 = 1015.68$. Bisogna regolare la media su circa 1016 g.
:::

::: solution exr:nor-small-sigma
(a) Per il @thm:nor-any, punto 2, il vertice ha altezza $\frac{1}{\sigma\sqrt{2\pi}}$. È maggiore di 1 esattamente quando $\sigma\sqrt{2\pi} < 1$, cioè quando $\sigma < \frac{1}{\sqrt{2\pi}} \approx 0.399$.

(b) La curva è la curva standard dilatata del fattore $\sigma$ in larghezza e dilatata del fattore $\frac{1}{\sigma}$ in altezza. Ogni sottile rettangolo sotto di essa conserva la propria area, quindi l'area totale resta 1 (@thm:nor-any, punto 3).
:::

::: solution exr:nor-ten-coins
(a) $P(X \le 3) = \frac{\binom{10}{0} + \binom{10}{1} + \binom{10}{2} + \binom{10}{3}}{2^{10}} = \frac{1 + 10 + 45 + 120}{1024} = \frac{176}{1024} \approx 0.1719$.

(b) Prendiamo l'area a sinistra di 3.5, con $z = \frac{3.5 - 5}{\sqrt{2.5}} \approx -0.95$. La stima è $0.1711$.

(c) Per $p = \frac12$ la distribuzione binomiale è simmetrica rispetto a $\frac{n}{2}$, poiché $\binom{n}{k} = \binom{n}{n - k}$, e lo è anche la curva normale. L'asimmetria del @pit:nor-small-p deriva da una probabilità $p$ lontana da $\frac12$, e in tal caso servono molte più prove.
:::

::: hint exr:nor-rectangles
I punti medi sono 0.1, 0.3, 0.5, 0.7 e 0.9, e le altezze lì sono circa 0.3970, 0.3814, 0.3521, 0.3123 e 0.2661. Moltiplica la loro somma per 0.2. Dovresti ottenere circa 0.3418, vicino a $0.8413 - 0.5 = 0.3413$.
:::

::: hint exr:nor-mirror-general
Segui la dimostrazione della @prop:nor-symmetric-median. La riflessione rispetto alla retta $x = c$ manda la regione a sinistra di $c - t$ sulla regione a destra di $c + t$. Per (b), sottrai le due code dall'area totale 1.
:::

::: hint exr:nor-chebyshev
Scrivi $n\sigma^2 = \sum_{i=1}^{n} (x_i - \bar{x})^2$. Togli i termini dei valori entro $2\sigma$ dalla media, che non sono negativi. Ciascuno degli $m$ termini che restano è maggiore di $(2\sigma)^2 = 4\sigma^2$.
:::

::: hint exr:nor-galton-board
(a) $X$ è binomiale con $n = 10$ e $p = \frac12$, quindi $P(X = k) = \binom{10}{k} 2^{-10}$, e $\binom{10}{k} = \binom{10}{10 - k}$. (b) Usa $\binom{n}{k + 1} = \binom{n}{k} \cdot \frac{n - k}{k + 1}$. Il rapporto è maggiore di 1 esattamente quando $k < 4.5$. (c) $P(X = 5) = \frac{252}{1024} \approx 0.2461$, e l'area normale da 4.5 a 5.5 è circa 0.2482. $P(X \le 2) = \frac{56}{1024} \approx 0.0547$, e l'area normale a sinistra di 2.5 è circa 0.0569.
:::
