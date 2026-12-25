---
title: Le equazioni di Hermite e di Airy
source: content/N4-ordinary-differential-equations/06-series-solutions/03-frob-hermite-airy.md
source_hash: "7b97dfd2"
translator: agent
reviewed_by: ""
---

Altre due equazioni a coefficienti polinomiali mostrano le due cose che una soluzione in serie può fare. Nell'equazione di Hermite la serie si interrompe per valori speciali di un parametro. Nell'equazione di Airy non si interrompe mai, e le soluzioni cambiano carattere in $t = 0$.

## L'equazione di Hermite

L'equazione
$$ y'' - 2t y' + 2\mu y = 0 $$ {#eq:frob-hermite}
con un parametro reale $\mu$ è l'**equazione di Hermite**. I suoi coefficienti sono polinomi, quindi per il @thm:frob-analytic ogni soluzione è la somma della sua serie di Taylor su tutto $\mathbb{R}$. I termini danno a $t^k$ i contributi $(k + 2)(k + 1) a_{k+2}$, $-2k a_k$ e $2\mu a_k$, quindi
$$ a_{k+2} = \frac{2(k - \mu)}{(k + 2)(k + 1)} \, a_k . $$ {#eq:frob-hermite-recurrence}
Anche qui c'è una soluzione pari e una dispari. Se $\mu = n$ è un intero non negativo, la serie della stessa parità di $n$ si ferma al grado $n$. La soluzione polinomiale con coefficiente direttore $2^n$ è il polinomio di Hermite $H_n$:
$$ H_0 = 1 , \quad H_1 = 2t , \quad H_2 = 4t^2 - 2 , \quad H_3 = 8t^3 - 12 t , \quad H_4 = 16 t^4 - 48 t^2 + 12 . $$
Per questi polinomi vale una formula di tipo Rodrigues, $H_n(t) = (-1)^n e^{t^2} \frac{d^n}{dt^n} e^{-t^2}$, e sono ortogonali rispetto al peso $e^{-t^2}$ su $\mathbb{R}$, come dimostrano l'@exr:frob-hermite-recurrence e l'@exr:frob-hermite-orthogonal.

L'equazione di Hermite viene dall'oscillatore armonico della meccanica quantistica. Poniamo $u = e^{-t^2/2} y$. Allora $u' = e^{-t^2/2} (y' - t y)$ e $u'' = e^{-t^2/2} (y'' - 2t y' + (t^2 - 1) y)$, quindi l'@eq:frob-hermite diventa
$$ -u'' + t^2 u = (2\mu + 1) \, u . $$ {#eq:frob-oscillator}
Nelle unità della fisica, $-u'' + t^2 u$ è l'energia di una particella nel potenziale $t^2$, e uno stato è una soluzione $u$ con $\int u^2 < \infty$. Le funzioni $H_n e^{-t^2/2}$ sono stati di questo tipo, con energie $2n + 1$. La @fig:frob-hermite mostra i primi quattro.

::: figure fig:frob-hermite {fig=n4-frob-hermite width=0.9}
Le funzioni $H_n(t) \, e^{-t^2/2}$ per $n = 0, 1, 2, 3$, divise per $\sqrt{2^n n!}$, così che il quadrato abbia per tutte lo stesso integrale. La funzione $n$-esima ha $n$ zeri. Tutte decrescono come $e^{-t^2/2}$ per $|t|$ grande.
:::

Per altri valori di $\mu$ nessuna delle due serie si interrompe. Il rapporto $a_{k+2}/a_k$ nell'@eq:frob-hermite-recurrence è allora vicino a $2/k$ per $k$ grande. Questo è il rapporto tra i coefficienti di $t^k$ in $e^{t^2} = \sum_m t^{2m}/m!$, il che suggerisce che le soluzioni crescono come $e^{t^2}$ e che $u$ cresce come $e^{t^2/2}$. Tutto questo si può rendere preciso. I polinomi sono allora le uniche soluzioni che danno stati, e le energie dell'oscillatore sono i numeri dispari.

## L'equazione di Airy

L'**equazione di Airy** $y'' = t y$ è l'equazione più semplice le cui soluzioni oscillano da una parte di un punto e crescono o decrescono dall'altra. È il modello di ogni equazione $y'' = Q(t) y$ vicino a uno zero semplice di $Q$. La @sec:frob-ordinary ha trovato le sue due serie $y_1$ e $y_2$ nell'@eq:frob-airy-series.

Le soluzioni usate nella pratica sono altre combinazioni. Sia
$$ c_1 = \frac{3^{-2/3}}{\Gamma(\frac23)} = 0.355028\ldots , \qquad c_2 = \frac{3^{-1/3}}{\Gamma(\frac13)} = 0.258819\ldots , $$
con la [[gamma-function|funzione gamma]] di N1. Le funzioni di Airy sono
$$ \mathrm{Ai} = c_1 y_1 - c_2 y_2 , \qquad \mathrm{Bi} = \sqrt{3} \, ( c_1 y_1 + c_2 y_2 ) . $$ {#eq:frob-ai-bi}
Il loro wronskiano è $W(\mathrm{Ai}, \mathrm{Bi}) = 2\sqrt{3} \, c_1 c_2 = 1/\pi$, per la formula di riflessione $\Gamma(\frac13) \Gamma(\frac23) = 2\pi/\sqrt{3}$. I fattori sono scelti in base al comportamento a $+\infty$: $\mathrm{Ai}$ è la soluzione che lì decade, a meno di un fattore. $\mathrm{Bi}$ è una soluzione crescente che ha lo stesso ordine di grandezza di $\mathrm{Ai}$ per $t < 0$.

I due regimi si leggono direttamente dall'equazione. Per $t > 0$ una soluzione positiva è convessa, quindi una soluzione positiva e crescente in un certo $t_0 > 0$ resta tale e cresce. Per $t < 0$ l'equazione è $y'' + |t| y = 0$, un oscillatore la cui frequenza $\sqrt{|t|}$ cresce verso sinistra, quindi gli zeri si avvicinano e l'ampiezza diminuisce.

Le forme precise vengono dalla teoria degli sviluppi asintotici, che N23 sviluppa. Con $\zeta = \frac23 t^{3/2}$, per $t \to +\infty$,
$$ \mathrm{Ai}(t) \sim \frac{e^{-\zeta}}{2 \sqrt{\pi} \, t^{1/4}} , \qquad \mathrm{Bi}(t) \sim \frac{e^{\zeta}}{\sqrt{\pi} \, t^{1/4}} , $$ {#eq:frob-airy-plus}
e
$$ \mathrm{Ai}(-t) \sim \frac{\cos(\zeta - \frac{\pi}{4})}{\sqrt{\pi} \, t^{1/4}} , \qquad \mathrm{Bi}(-t) \sim -\frac{\sin(\zeta - \frac{\pi}{4})}{\sqrt{\pi} \, t^{1/4}} , $$ {#eq:frob-airy-minus}
dove $f \sim g$ significa $f/g \to 1$, e per le funzioni oscillanti significa che la differenza è piccola rispetto a $t^{-1/4}$ [@olver2026, 9.7]. La @fig:frob-airy confronta le funzioni con queste forme.

::: figure fig:frob-airy {fig=n4-frob-airy width=0.9}
$\mathrm{Ai}$ (tratto pieno) e $\mathrm{Bi}$ (linea tratteggiata) per $-12 \le t \le 2.5$, con l'inviluppo $\pm 1/(\sqrt{\pi} \, |t|^{1/4})$ dell'@eq:frob-airy-minus per $t < 0$ (tratto sottile). Entrambe le funzioni oscillano dentro l'inviluppo e lo toccano a turno. Per $t > 0$ le curve punteggiate sono le forme dell'@eq:frob-airy-plus, il cui rapporto con le funzioni tende a $1$ quando $t$ cresce; in $t = 2.5$ lo scarto è entro il 4 per cento.
:::

::: example ex:frob-airy-ratio (Quanto è grande la crescita)
In $t = 2$ le forme dell'@eq:frob-airy-plus danno $\mathrm{Ai}(2) \approx 0.0360$ e $\mathrm{Bi}(2) \approx 3.13$, contro i valori veri $0.0349$ e $3.30$. In $t = 10$ il rapporto $\mathrm{Bi}/\mathrm{Ai}$ è circa $2 e^{2\zeta} = 2 e^{42.2}$, cioè circa $4 \cdot 10^{18}$. Un programma che integra $y'' = t y$ da $0$ a $10$ con i valori iniziali di $\mathrm{Ai}$ commette un errore dell'ordine di $10^{-16}$ nei valori iniziali, e l'errore cresce come $\mathrm{Bi}$. La soluzione calcolata è quindi dominata dalla parte crescente. Per calcolare $\mathrm{Ai}$ per $t$ grande si integra da destra verso sinistra, dove $\mathrm{Ai}$ è la soluzione crescente, oppure si usa l'@eq:frob-airy-plus con più termini.
:::

::: check chk:frob-hermite-airy
1. Trova $H_4$ dall'@eq:frob-hermite-recurrence e verifica il suo coefficiente direttore.
2. Verifica che $u = e^{-t^2/2}$ risolve l'@eq:frob-oscillator, e trova la sua energia.
3. Trova il primo zero di $\mathrm{Ai}(-t)$ previsto dall'@eq:frob-airy-minus, e confrontalo con $2.33811$.
:::
