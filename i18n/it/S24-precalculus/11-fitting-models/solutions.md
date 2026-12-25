---
title: Soluzioni
source: content/S24-precalculus/11-fitting-models/solutions.md
source_hash: "f91f6da8"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:fit-differences
1. Le prime differenze sono tutte 3 e $y = 5$ per $x = 0$. Quindi $y = 3x + 5$.
2. Le prime differenze sono $8, 24, 40, 56$ e le seconde differenze sono tutte 16. Con $h = 2$, $a = \frac{16}{2 \cdot 4} = 2$. Togliendo $2x^2$ restano $1, 1, 1, 1, 1$, quindi $y = 2x^2 + 1$.
3. Per la @prop:fit-degree sono tutte $3! \cdot 1 \cdot 2^3 = 48$.
4. Le differenze di $1, 2, 4, 8, 16$ sono $1, 2, 4, 8$, di nuovo la stessa successione. Per la @prop:fit-exp-differences, prendere le differenze di $2^x$ con $h = 1$ moltiplica per $2 - 1 = 1$, quindi le differenze non diventano mai costanti.
:::

::: answer chk:fit-ratios
1. I rapporti sono tutti 3, quindi $y = 5 \cdot 3^x$.
2. I rapporti sono tutti $\frac14$ per passi di 2, quindi $b = \left(\frac14\right)^{1/2} = \frac12$ e $y = 80 \cdot \left(\frac12\right)^x$.
3. $a = 10^{0.3} \approx 2.0$ e $b = 10^{0.05} \approx 1.122$, quindi $y \approx 2 \cdot 1.122^x$. La crescita è di circa il 12 per cento per ogni unità, e il tempo di raddoppio è $\frac{\log 2}{0.05} \approx 6.0$ unità.
4. Il caffè tende alla temperatura dell'ambiente, 20 gradi, non a 0. Solo l'eccesso $T - 20$ viene moltiplicato ogni volta per lo stesso fattore.
:::

::: answer chk:fit-power-laws
1. Per il @thm:fit-loglog, $y = 10^{0.5}\,x^2 \approx 3.16\,x^2$.
2. Per la @prop:fit-scaling, raddoppiare $x$ moltiplica $y$ per $2^3 = 8$, e moltiplicare $x$ per 10 moltiplica $y$ per $10^3 = 1000$.
3. Ogni raddoppio di $x$ moltiplica $y$ per 4, che è $2^2$. Quindi è il modello di potenza $y = 3x^2$, e infatti $3 \cdot 8^2 = 192$.
4. Per la legge di Keplero, $T = 4^{3/2} = 8$ anni.
:::

::: answer chk:fit-laws
1. Per la @prop:fit-one-point, $V = 113 \cdot 2^3 = 904$ cm³.
2. (a) Lineare. (b) Esponenziale. (c) Un modello sinusoidale. (d) Un modello $R + (T_0 - R)\,b^t$ che si stabilizza alla temperatura dell'ambiente.
3. $1.04^{1/12} \approx 1.0033$, circa $0.33$ per cento al mese.
4. $D = \frac{25 + 5}{2} = 15$ e $A = \frac{25 - 5}{2} = 10$.
:::

::: answer chk:fit-residuals
1. Il modello dà 3, 5 e 7, quindi i residui sono $0.4$, $-0.2$ e $0.3$.
2. I residui hanno una regolarità: positivi alle estremità e negativi in mezzo, una U. Prova un modello quadratico, oppure un grafico semilogaritmico.
3. $10^{-0.02} \approx 0.955$, quindi il valore misurato è circa il $4.5$ per cento inferiore al modello.
4. Per la @prop:fit-mean-best, $c$ è la media $\frac{2 + 5 + 8 + 9}{4} = 6$. Il valore minimo è $16 + 1 + 4 + 9 = 30$.
:::

## Esercizi

::: solution exr:fit-which-table
(a) Le prime differenze sono tutte 3: $y = 3x + 7$. (b) I rapporti sono tutti 3: $y = 2 \cdot 3^x$. (c) Le prime differenze sono $-1, 3, 7, 11$ e le seconde differenze sono tutte 4, quindi $a = 2$. Togliendo $2x^2$ restano $5, 2, -1, -4, -7$, che è $-3x + 5$. Quindi $y = 2x^2 - 3x + 5$. (d) I rapporti sono tutti $0.75$: $y = 64 \cdot 0.75^x$.
:::

::: solution exr:fit-quadratic-table
Le prime differenze sono $58, 98, 138, 178$, e le seconde differenze sono tutte 40. Con $h = 10$, $a = \frac{40}{2 \cdot 100} = 0.2$. Togliendo $0.2x^2$ restano $6, 4, 2, 0, -2$, che diminuiscono di 2 a ogni passo di 10. Questa è la retta $-0.2x + 8$. Quindi $y = 0.2x^2 - 0.2x + 8$.
:::

::: solution exr:fit-ball
Le prime differenze sono $4.775$, $2.325$, $-0.125$ e $-2.575$, e le seconde differenze sono tutte $-2.45$. Con $h = 0.5$, $a = \frac{-2.45}{2 \cdot 0.25} = -4.9$. Aggiungendo $4.9t^2$ alle altezze si ottengono $1.5, 7.5, 13.5, 19.5, 25.5$, che è $12t + 1.5$. Quindi $h = 1.5 + 12t - 4.9t^2$. Il vertice è in $t = \frac{12}{9.8} \approx 1.22$ secondi, e il punto più alto è $1.5 + \frac{12^2}{4 \cdot 4.9} \approx 8.85$ metri.
:::

::: solution exr:fit-iodine
I rapporti sono $0.841$, $0.841$, $0.842$ e $0.840$, tutti circa $0.841$ per 2 giorni. Quindi $b = 0.841^{1/2} \approx 0.917$ al giorno. I conteggi scendono da 1000 a 500 in 8 giorni, quindi il tempo di dimezzamento è di 8 giorni. Infatti $0.917^8 \approx 0.50$.
:::

::: solution exr:fit-semilog-read
La retta è $\log y = 1.2 + 0.08x$. Per il @thm:fit-semilog, $a = 10^{1.2} \approx 15.8$ e $b = 10^{0.08} \approx 1.202$. Quindi $y \approx 15.8 \cdot 1.202^x$, una crescita di circa il 20 per cento per ogni passo. Il tempo di raddoppio è $\frac{\log 2}{0.08} \approx 3.76$.
:::

::: solution exr:fit-power-table
I fattori sono $\frac{14.1}{5} = 2.82$, $\frac{40}{14.1} = 2.84$ e $\frac{113}{40} = 2.83$. Sono tutti vicini a $2^{1.5} \approx 2.83$. Per la @prop:fit-scaling, $k = 1.5$, e $y = 5$ per $x = 1$ dà $y = 5x^{1.5}$.
:::

::: solution exr:fit-moons
La pendenza è $\frac{\log(16.689/1.769)}{\log(1882.7/421.7)} = \frac{0.9747}{0.6498} \approx 1.500$. I valori di $\frac{T^2}{a^3}$ sono $41.73$, $41.74$, $41.74$ e $41.74$, per $10^{-9}$. La legge di Keplero $T^2 = Ca^3$ vale per le lune di Giove come per i pianeti, con una costante $C$ diversa.
:::

::: solution exr:fit-soup
L'eccesso scende da 65 a 40 in 10 minuti, cioè di un fattore $\frac{40}{65}$. La minestra è a 40 gradi quando l'eccesso è 20, cioè quando $\left(\frac{40}{65}\right)^{t/10} = \frac{20}{65}$. Prendendo i logaritmi, $t = 10 \cdot \frac{\log(20/65)}{\log(40/65)} \approx 24.3$ minuti.
:::

::: solution exr:fit-tide
Per la @prop:fit-sine, $D = \frac{5.2 + 1.0}{2} = 3.1$ e $A = \frac{5.2 - 1.0}{2} = 2.1$. Il coseno è massimo quando il suo argomento è 0, quindi $t_0 = 3$ e
$$ h = 3.1 + 2.1\cos\left(\frac{2\pi}{12.4}(t - 3)\right). $$
A mezzogiorno, $t = 12$, l'altezza è $3.1 + 2.1\cos(4.560) \approx 2.78$ m. L'alta marea successiva arriva per $t = 15.4$, cioè alle 15:24.
:::

::: solution exr:fit-six-points
Il gruppo di sinistra ha il punto delle medie $(2, 5.033)$, e il gruppo di destra $(5, 10.967)$. La retta per questi due punti è $y \approx 1.978x + 1.078$. I residui sono $0.044$, $-0.233$, $0.189$, $-0.089$, $0.133$ e $-0.044$. Sono piccoli, la loro somma è 0 e i loro segni si alternano. Il grafico dei residui non mostra nessuna regolarità, quindi una retta è un buon modello.
:::

::: solution exr:fit-salary
Dopo $n$ anni l'impiego A paga $30\,000 + 1500n$ e l'impiego B paga $30\,000 \cdot 1.04^n$. Dopo 11 anni pagano 46 500 e circa 46 184, e dopo 12 anni 48 000 e circa 48 031. Quindi l'impiego B paga di più per la prima volta dopo 12 anni. L'aumento nell'impiego A è sempre 1500, mentre nell'impiego B è il 4 per cento di uno stipendio crescente. Da 37 500 in poi, quell'aumento è maggiore di 1500, e continua a crescere, quindi B deve superare A.
:::

::: hint exr:fit-room
Gli eccessi $T_0 - R$, $T_1 - R$ e $T_2 - R$ formano una successione geometrica, quindi il quadrato di quello di mezzo è uguale al prodotto degli altri due.
:::

::: solution exr:fit-room
Per la @prop:fit-newton gli eccessi hanno rapporti uguali, quindi $(50 - R)^2 = (80 - R)(35 - R)$. Questo dà $2500 - 100R = 2800 - 115R$, quindi $15R = 300$ e $R = 20$. In generale $(T_1 - R)^2 = (T_0 - R)(T_2 - R)$ dà $T_1^2 - 2T_1R = T_0T_2 - (T_0 + T_2)R$, quindi $R(T_0 + T_2 - 2T_1) = T_0T_2 - T_1^2$. Il fattore $T_0 + T_2 - 2T_1$ è la seconda differenza delle temperature. Non è 0, poiché gli eccessi formano una successione geometrica di ragione diversa da 1.
:::

::: hint exr:fit-wrong-plot
I punti del grafico bilogaritmico sono $(\log x, \log y)$. Con $\log 2 \approx 0.301$, tutti i logaritmi sono multipli di $0.301$.
:::

::: solution exr:fit-wrong-plot
I punti $(\log x, \log 2^x)$ sono $(0, 0.301)$, $(0.301, 0.602)$, $(0.602, 1.204)$ e $(0.903, 2.408)$. Le pendenze dei tre tratti sono 1, 2 e 4, quindi i punti stanno su una curva che si piega verso l'alto. Per $y = x^2$ i punti del grafico semilogaritmico $(x, \log x^2)$ sono $(1, 0)$, $(2, 0.602)$, $(3, 0.954)$ e $(4, 1.204)$. Le pendenze sono $0.602$, $0.352$ e $0.250$, quindi questi punti stanno su una curva che si piega verso il basso.
:::

::: hint exr:fit-hooke
Sviluppa ogni quadrato $(y_i - mx_i)^2$. Il risultato è una funzione di secondo grado di $m$, e il suo valore minimo è nel vertice.
:::

::: solution exr:fit-hooke
$(y_i - mx_i)^2 = y_i^2 - 2mx_iy_i + m^2x_i^2$. Sommando su $i$ si ottiene la formula per $S(m)$. È una funzione di secondo grado di $m$ con coefficiente direttore positivo $\sum x_i^2$, quindi il suo valore minimo è nel vertice $m = \frac{2\sum x_iy_i}{2\sum x_i^2} = \frac{\sum x_iy_i}{\sum x_i^2}$. Per la molla, $\sum x_iy_i = 2.0 + 8.2 + 17.7 + 32.4 = 60.3$ e $\sum x_i^2 = 30$, quindi $m = 2.01$ cm per newton.
:::

::: hint exr:fit-converse
Usa l'induzione su $k$. Togli $ax^k$ con $a = \frac{s}{k!\,h^k}$ e guarda le differenze $k$-esime di ciò che resta.
:::

::: solution exr:fit-converse
Dimostriamo per induzione su $k \ge 0$: se tutte le differenze $k$-esime sono uguali a $s$, i punti stanno su un polinomio di grado al massimo $k$, di grado esattamente $k$ quando $s \ne 0$. Per $k = 0$ i valori sono tutti $s$, un polinomio costante.

Sia $k \ge 1$, e sia $a = \frac{s}{k!\,h^k}$. Poni $z_i = y_i - ax_i^k$. Se si sottraggono due tabelle, si sottraggono anche le loro differenze. Per la @prop:fit-degree tutte le differenze $k$-esime di $ax_i^k$ sono $k!\,a\,h^k = s$, quindi tutte le differenze $k$-esime degli $z_i$ sono 0. Allora le differenze $(k-1)$-esime degli $z_i$ sono tutte uguali. Per induzione gli $z_i$ sono i valori di un polinomio $q$ di grado al massimo $k - 1$. Quindi $y_i = ax_i^k + q(x_i)$, un polinomio di grado $k$ quando $a \ne 0$, cioè quando $s \ne 0$.
:::
