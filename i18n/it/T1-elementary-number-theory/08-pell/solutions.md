---
title: Soluzioni
source: content/T1-elementary-number-theory/08-pell/solutions.md
source_hash: "63b95dad"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pell-history
1. $y = 1$ dà $7$ e $y = 2$ dà $25 = 5^2$, quindi $(5, 2)$ è la soluzione positiva minima.
2. $x^2 - 4y^2 = (x - 2y)(x + 2y) = 1$ impone $x - 2y = x + 2y = \pm 1$, quindi $y = 0$.
3. $|17/12 - \sqrt 2| = 1/(12(17 + 12\sqrt 2)) < 1/(12 \cdot 33) = 1/396$. Il valore esatto è circa $0.00245$.
:::

::: answer chk:pell-composition
1. $(2 \cdot 2 + 3 \cdot 1 \cdot 1, 2 \cdot 1 + 1 \cdot 2) = (7, 4)$, e $49 - 3 \cdot 16 = 1$.
2. $(3 + 2\sqrt 2)^{-1} = 3 - 2\sqrt 2$, e $(3 + 2\sqrt 2)^3 = (17 + 12\sqrt 2)(3 + 2\sqrt 2) = 99 + 70\sqrt 2$.
3. $(1 + 2, 1 + 1) = (3, 2)$. La norma è $(-1)(-1) = 1$, quindi risolve $x^2 - 2y^2 = 1$.
:::

::: answer chk:pell-from-cf
1. Il periodo ha lunghezza 4 e le convergenti sono $2/1$, $3/1$, $5/2$, $8/3$. Quindi $(x_1, y_1) = (p_3, q_3) = (8, 3)$.
2. Le convergenti $p_n/q_n$ con $n + 1$ multiplo di 5 risolvono $\pm 1$: $n = 4, 14, 24, \dots$ danno $-1$ e $n = 9, 19, \dots$ danno $+1$. Le prime sono $18/5$ e $649/180$.
3. Per $x^2 - d y^2 = 2$ l'errore è $2/(y(x + y\sqrt d))$ e il criterio di Legendre richiede $x + y\sqrt d > 4y$. Poiché $x > y\sqrt d$, questo vale per $d \geq 5$ ma può fallire per $d = 2$ (per $d = 3$ l'equazione non ha nessuna soluzione): la soluzione $(2, 1)$ di $x^2 - 2y^2 = 2$ non è una convergente di $\sqrt 2$.
:::

::: answer chk:pell-all
1. Con $u_{n+1} = 4u_n - u_{n-1}$: $(2, 1)$, $(7, 4)$, $(26, 15)$, $(97, 56)$.
2. Sì, $9 - 8 = 1$, e $-3 + 2\sqrt 2 = -(3 - 2\sqrt 2) = -\varepsilon^{-1}$.
3. $y_0 = 0$ e $y_{n+1} = 2x_n + 3y_n$, quindi ogni $y_n$ è pari per induzione.
:::

::: answer chk:pell-chakravala
1. Le terne sono $(4, 1, 3)$, $(7, 2, -3)$, $(18, 5, -1)$, $(137, 38, -3)$, $(256, 71, 3)$, $(649, 180, 1)$, con $m = 2, 4, 4, 2, 4$. Sono 5 passi.
2. Da $(41, 5, 6)$ serve $6 \mid 41 + 5m$, quindi $5m \equiv 1$ e $m \equiv 5 \pmod 6$. I candidati $5$ e $11$ danno $|m^2 - 67| = 42$ e $54$, quindi $m = 5$ e $k' = -42/6 = -7$.
3. La classe di $m$ è $-a b^{-1}$ modulo $|k|$, il che richiede che $b$ sia invertibile modulo $k$. La dimostrazione che $k \mid m^2 - d$ elimina anche $b^2$.
:::

::: answer chk:pell-general
1. Modulo 7 afferma $x^2 \equiv -1$, impossibile poiché $7 \equiv 3 \pmod 4$. Inoltre $\sqrt 7 = [2; \overline{1, 1, 1, 4}]$ ha periodo pari.
2. $\sqrt{17} = [4; \overline{8}]$ ha periodo 1, e $(4, 1)$ dà $16 - 17 = -1$.
3. $\varepsilon = 2 + \sqrt 3$ e $|N| = 2$ danno $|v| \leq (3 + \sqrt 3)\sqrt 2/(2\sqrt 3) \approx 1.93$, quindi $|v| \leq 1$.
:::

::: answer chk:pell-cattle
1. $\frac56 \cdot 1602 + 891 = 1335 + 891 = 2226$, $\frac{9}{20} \cdot 1580 + 891 = 711 + 891 = 1602$ e $\frac{13}{42} \cdot 2226 + 891 = 689 + 891 = 1580$.
2. $T = n(n+1)/2$ dà $8T + 1 = (2n + 1)^2$. Viceversa, se $8T + 1 = h^2$, allora $h$ è dispari, $h = 2n + 1$ e $T = n(n+1)/2$.
3. $600 \cdot 7766 + 9 \cdot 7766 = 4659600 + 69894 = 4729494$.
:::

## Esercizi

::: solution exr:pell-small
$(3, 2)$, $(2, 1)$, $(9, 4)$, $(5, 2)$, $(8, 3)$. I periodi sono $\sqrt 2 = [1; \overline 2]$, $\sqrt 3 = [1; \overline{1, 2}]$, $\sqrt 5 = [2; \overline 4]$, $\sqrt 6 = [2; \overline{2, 4}]$ e $\sqrt 7 = [2; \overline{1, 1, 1, 4}]$. Per $k = 1$ dispari la risposta è $p_1/q_1$, che è $3/2$ e $9/4$; per $k = 2$ è $p_1/q_1$, che è $2/1$ e $5/2$; per $k = 4$ è $p_3/q_3 = 8/3$.
:::

::: solution exr:pell-next
Per $d = 2$, moltiplica per $3 + 2\sqrt 2$: $(17, 12)$, $(99, 70)$, $(577, 408)$. Per $d = 5$, moltiplica per $9 + 4\sqrt 5$, cioè $(x, y) \mapsto (9x + 20y, 4x + 9y)$: $(161, 72)$, $(2889, 1292)$, $(51841, 23184)$.
:::

::: solution exr:pell-identity
Sviluppando, tutti e due i membri danno $x^2u^2 + d^2y^2v^2 - d x^2 v^2 - d y^2 u^2$, poiché i termini misti $2dxyuv$ si annullano nel secondo membro. Comporre $(9, 4)$ con se stesso dà $(81 + 80, 72) = (161, 72)$. Comporre $(2, 1)$ con se stesso dà $(4 + 5, 4) = (9, 4)$, di norma $(-1)^2 = 1$: la soluzione fondamentale.
:::

::: solution exr:pell-13-29
Per $d = 13$ le convergenti sono $3/1, 4/1, 7/2, 11/3, 18/5$, e $18^2 - 13 \cdot 5^2 = -1$. Elevando al quadrato, $(18 + 5\sqrt{13})^2 = 649 + 180\sqrt{13}$. Per $d = 29$ le convergenti sono $5/1, 11/2, 16/3, 27/5, 70/13$, e $70^2 - 29 \cdot 13^2 = -1$. Elevando al quadrato, $(70 + 13\sqrt{29})^2 = 9801 + 1820\sqrt{29}$. In tutti e due i casi $k = 5$ è dispari, quindi si applica il @thm:pell-negative.
:::

::: solution exr:pell-near-isosceles
$a^2 + (a + 1)^2 = c^2$ è $2a^2 + 2a + 1 = c^2$. Moltiplica per 2: $(2a + 1)^2 + 1 = 2c^2$. Viceversa ogni soluzione positiva $(X, c)$ di $X^2 - 2c^2 = -1$ ha $X$ dispari, quindi $a = (X - 1)/2$. Per l'@exr:pell-group queste soluzioni sono le potenze dispari di $1 + \sqrt 2$: $(1, 1)$, $(7, 5)$, $(41, 29)$, $(239, 169)$, $(1393, 985)$. Escludendo $a = 0$, i triangoli sono $(3, 4, 5)$, $(20, 21, 29)$, $(119, 120, 169)$, $(696, 697, 985)$.
:::

::: solution exr:pell-recurrence-3
La soluzione fondamentale è $(2, 1)$, quindi $2x_1 = 4$ nella @prop:pell-recurrence. Poiché $y_{n+1} = 4y_n - y_{n-1} \equiv y_{n-1} \pmod 2$ e $y_0 = 0$, $y_1 = 1$, ottieni $y_n \equiv n \pmod 2$.
:::

::: solution exr:pell-no-negative
Ogni fattore primo $p \equiv 3 \pmod 4$ di $d$ esclude $x^2 \equiv -1 \pmod p$, per il @thm:qres-supplements. Questo risolve i casi $3$, $6 = 2 \cdot 3$, $7$, $11$, $12$ e $21 = 3 \cdot 7$. Per $34 = 2 \cdot 17$ nessuna congruenza modulo un fattore primo aiuta, poiché $x^2 \equiv -1$ è risolvibile modulo 2 e 17. Il periodo $\sqrt{34} = [5; \overline{1, 4, 1, 10}]$ ha lunghezza pari 4, quindi per il @thm:pell-negative non c'è soluzione.
:::

::: solution exr:pell-brahmagupta-two
Componi $(a, b)$ con se stesso: $(a^2 + d b^2)^2 - d(2ab)^2 = (-2)^2 = 4$. Qui $d b^2 = a^2 + 2$, quindi $a^2 + d b^2 = 2(a^2 + 1)$. Dividendo per $2^2$ ottieni $(a^2 + 1)^2 - d(ab)^2 = 1$. Per $a^2 - d b^2 = 2$ gli stessi passaggi danno $(a^2 - 1)^2 - d(ab)^2 = 1$. Per $d = 83$: $(82, 9)$, e $6724 - 83 \cdot 81 = 1$. Per $d = 67$: $(221^2 + 1, 221 \cdot 27) = (48842, 5967)$, la soluzione fondamentale.
:::

::: solution exr:pell-classes-3
Qui $\varepsilon = 2 + \sqrt 3$ e $|v| \leq 1$ per il @chk:pell-general. Con $v = \pm 1$ serve $x^2 = 1$, e $v = 0$ non dà niente. Tra $\pm 1 \pm \sqrt 3$, solo $1 + \sqrt 3 \approx 2.73$ rientra nell'intervallo $[\sqrt 2, \varepsilon\sqrt 2) \approx [1.41, 5.28)$. Quindi c'è una sola classe, e le soluzioni sono $\pm(1 + \sqrt 3)\varepsilon^n$. Per $N = 6$ la stima è $|v| \leq 3$; solo $v = \pm 1$ dà un quadrato $x^2 = 9$, e solo $3 + \sqrt 3$ rientra nell'intervallo. Quindi c'è di nuovo una sola classe, quella di $3 + \sqrt 3$.
:::

::: solution exr:pell-prime-negative
Se $x_1$ fosse pari, allora $y_1$ sarebbe dispari e $x_1^2 - p y_1^2 \equiv -1 \pmod 4$; se tutti e due fossero dispari, sarebbe $\equiv 0$. Quindi $x_1$ è dispari e $y_1 = 2y$ è pari. I fattori $(x_1 - 1)/2$ e $(x_1 + 1)/2$ sono coprimi con prodotto $p y^2$. Quindi uno di essi è $s^2$ e l'altro è $p t^2$, con $st = y$. Se $x_1 + 1 = 2s^2$ e $x_1 - 1 = 2pt^2$, allora $s^2 - pt^2 = 1$ con $0 < t < y_1$, in contraddizione con la minimalità. Quindi $x_1 - 1 = 2s^2$ e $x_1 + 1 = 2pt^2$, e sottraendo ottieni $s^2 - pt^2 = -1$.
:::

::: solution exr:pell-chakravala-start
Sia $r = \lfloor \sqrt d \rfloor$. Se $a = r$, allora $d - r^2 \leq (r + 1)^2 - d$ dà $2(d - r^2) \leq 2r + 1$, quindi $|k| = d - r^2 \leq r < \sqrt d$. Se $a = r + 1$, allora $2((r + 1)^2 - d) < 2r + 1$ dà $|k| \leq r < \sqrt d$. Per la seconda affermazione, un primo che divide $b'$ e $k' = a'^2 - d b'^2$ divide anche $a'$, in contraddizione con $\gcd(a', b') = 1$.
:::

::: solution exr:pell-square-triangular
Per l'@ex:pell-triangular, $u_n = m_n^2$ dove $X_n + m_n\sqrt 8 = \varepsilon^n$ con $\varepsilon = 3 + \sqrt 8$. Quindi $m_n = (\varepsilon^n - \varepsilon^{-n})/(2\sqrt 8)$ e $u_n = (s_n - 2)/32$ con $s_n = \varepsilon^{2n} + \varepsilon^{-2n}$. Poiché $\varepsilon^2 + \varepsilon^{-2} = 34$, lo stesso ragionamento della @prop:pell-recurrence dà $s_{n+1} = 34 s_n - s_{n-1}$. Allora
$$
u_{n+1} = \frac{34 s_n - s_{n-1} - 2}{32} = 34 u_n - u_{n-1} + \frac{68 - 2 - 2}{32} = 34 u_n - u_{n-1} + 2 .
$$
Verifica: $34 \cdot 36 - 1 + 2 = 1225$ e $34 \cdot 1225 - 36 + 2 = 41616$.
:::

::: solution exr:pell-group
Per $N(\alpha) = -1$ si ha $\alpha' = -1/\alpha$, e come nel @lem:pell-sizes, $\alpha > 1$ esattamente quando $x, y > 0$. Per il @thm:pell-from-cf il periodo $k$ è dispari, e la soluzione positiva minima di $\pm 1$ è $(p_{k-1}, q_{k-1})$, che ha norma $-1$; quindi è $\eta$. Sia $\alpha > 0$ di norma $\pm 1$ e scegli $n$ tale che $\eta^n \leq \alpha < \eta^{n+1}$. Allora $\beta = \alpha\eta^{-n}$ ha norma $\pm 1$ e $1 \leq \beta < \eta$, quindi $\beta = 1$. La norma di $\pm\eta^n$ è $(-1)^n$.
:::

::: solution exr:pell-cattle
Le tre equazioni per i tori hanno uno spazio unidimensionale di soluzioni razionali, generato da $(2226, 1602, 1580, 891)$, le cui componenti non hanno un fattore comune. Le quattro equazioni per le vacche danno quindi $(w, x, y, z) = (m/4657)(7206360, 4893246, 3515820, 5439213)$. Poiché 4657 è primo e non divide nessuna delle quattro componenti, $4657 \mid m$. La derivazione di $h^2 - D t^2 = 1$ è nella @sec:pell-cattle. Il numero di buoi cresce con $t$, quindi la soluzione minima ha il più piccolo $t$ positivo, cioè la soluzione fondamentale. Le soluzioni $u^n = X_n + Y_n \sqrt{D_0}$ con $9314 \mid Y_n$ formano un sottogruppo del gruppo $\{u^n\}$, le soluzioni dell'equazione per $D$. Quindi sono le potenze di $u^{n_0}$ per il più piccolo $n_0$ così scelto, e la soluzione fondamentale per $D$ è $u^{n_0}$. Lenstra spiega che $n_0$ divide $(4657 + 1)/2 = 2329 = 17 \cdot 137$, e provando i divisori si trova $n_0 = 2329$.
:::

::: solution exr:pell-williams
Il metodo di Amthor funziona con il numero molto più piccolo $D_0$: un periodo di 92 termini dà $u$, e $u^{2329}$ richiede 11 elevamenti al quadrato e 4 moltiplicazioni. Il periodo completo di $\sqrt D$ ha 203254 termini, e le convergenti vicino alla fine hanno ognuna circa 100000 cifre, quindi calcolarlo richiede centinaia di migliaia di passi su numeri enormi. Un intero con 206545 cifre decimali ha circa $206545 \log_2 10 \approx 686100$ bit, quindi richiede circa 19060 parole di 36 bit.
:::

::: solution exr:pell-table
La soluzione fondamentale più grande per $d \leq 1000$ si ha per $d = 661$, con $x_1 = 16421658242965910275055840472270471049$, che ha 38 cifre. Dei 969 valori $d \leq 1000$ non quadrati, 152 hanno periodo dispari. Il metodo chakravala richiede meno passi (@fig:pell-chakravala), ma ogni passo costa un inverso modulare; confronta i tempi sulla tua macchina.
:::
