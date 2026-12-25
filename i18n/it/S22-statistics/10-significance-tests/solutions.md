---
title: Soluzioni
source: content/S22-statistics/10-significance-tests/solutions.md
source_hash: "566c3289"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:tst-hypotheses
1. $H_0\colon \mu = 1000$ e $H_a\colon \mu < 1000$, dove $\mu$ è la durata media di tutte le lampadine della fabbrica.
2. $\binom{6}{3} = 20$.
3. Solo un insieme di 3 tazze è quello giusto, quindi la probabilità è $\frac{1}{20} = 0.05$.
:::

::: answer chk:tst-pvalue
1. Se l'ipotesi nulla fosse vera, un risultato estremo almeno quanto quello osservato si presenterebbe circa 2 volte su 1000.
2. No. Il valore p $\frac{1}{70} \approx 0.014$ non è inferiore a 0.01.
3. Il valore p è calcolato supponendo che $H_0$ sia vera. Non è una probabilità di $H_0$ né di $H_a$.
:::

::: answer chk:tst-proportion
1. $\hat{p} = 0.56$ e l'errore standard sotto $H_0$ è $\sqrt{0.25/400} = 0.025$, quindi $z = \frac{0.06}{0.025} = 2.4$.
2. Unilaterale: $1 - \Phi(2.4) \approx 0.008$. Bilaterale: circa 0.016.
3. Il valore p è una probabilità calcolata come se $H_0$ fosse vera. Sotto $H_0$ l'errore standard è $\sqrt{p_0(1 - p_0)/n}$.
:::

::: answer chk:tst-mean
1. $\operatorname{SE} = \frac{1.0}{10} = 0.1$ e $z = \frac{6.8 - 7}{0.1} = -2$. Il valore p bilaterale è $2\bigl(1 - \Phi(2)\bigr) \approx 0.046$, significativo al 5%.
2. I valori 12 e 14.6 sono fuori dall'intervallo, quindi vengono rifiutati. Il valore 13 è dentro, quindi non viene rifiutato.
3. L'intervallo esclude valori da entrambe le parti di $\bar{x}$. Un test unilaterale rifiuta solo da una parte, quindi corrisponde a un limite unilaterale, non all'intervallo.
:::

::: answer chk:tst-errors
1. Un errore di tipo I: decidiamo che il medicinale funziona quando non ha effetto. Un errore di tipo II: decidiamo che non ha effetto quando invece funziona.
2. L'errore standard per $p = 0.65$ è $\sqrt{0.65 \cdot 0.35/100} \approx 0.0477$. La potenza è $1 - \Phi\left(\frac{0.582 - 0.65}{0.0477}\right) = 1 - \Phi(-1.42) \approx 0.92$.
3. Solo un $n$ più grande. Un $\alpha$ più piccolo sposta la soglia, e un $p$ più vicino a 0.5 avvicina la curva alla soglia; entrambi riducono la potenza.
:::

::: answer chk:tst-important
1. È significativo, poiché $0.001 < 0.05$. Non è importante: 0.3 punti su 100 è una differenza minima. La grande dimensione del campione rende significativa una piccola differenza.
2. $1 - 0.95^{10} \approx 0.40$.
3. Un intervallo mostra l'entità dell'effetto e l'incertezza su di esso. Un valore p mostra solo quanto è forte l'evidenza contro $H_0$.
:::

## Esercizi

::: solution exr:tst-state
(a) $H_0\colon p = \frac16$, $H_a\colon p > \frac16$, unilaterale. (b) $H_0\colon \mu = 165$, $H_a\colon \mu \neq 165$, bilaterale. (c) $H_0\colon p = 0.5$, $H_a\colon p < 0.5$, unilaterale.
:::

::: solution exr:tst-read-p
(a) Vero: questa è l'interpretazione corretta di un valore p. (b) Falso: il valore p non è una probabilità di $H_0$. (c) Falso, poiché $0.08 > 0.05$. (d) Vero, poiché $0.08 < 0.10$.
:::

::: solution exr:tst-z-compute
$\hat{p} = \frac{315}{900} = 0.35$, e l'errore standard sotto $H_0$ è $\sqrt{0.4 \cdot 0.6/900} \approx 0.0163$. Quindi $z = \frac{0.35 - 0.40}{0.0163} \approx -3.06$.
:::

::: solution exr:tst-sides-p
Unilaterale: $1 - \Phi(1.5) \approx 0.067$. Bilaterale: circa 0.134. Nessuno dei due è inferiore a 0.05.
:::

::: solution exr:tst-level-decide
Al livello 0.05: 0.003 e 0.04. Al livello 0.01: solo 0.003.
:::

::: solution exr:tst-errors-name
Un errore di tipo I è un allarme quando non c'è un incendio. Un errore di tipo II è il silenzio durante un incendio. L'errore di tipo II è più grave, perché può costare vite umane; per questo gli allarmi sono progettati per suonare facilmente.
:::

::: solution exr:tst-tea-six
I conteggi sono $\binom{3}{k}\binom{3}{3 - k}$ = 1, 9, 9, 1 su 20, quindi le probabilità sono 0.05, 0.45, 0.45 e 0.05. Il risultato migliore, tutte e 3 indovinate, ha valore p $\frac{1}{20} = 0.05$, che non è inferiore a 0.05. Quindi questo esperimento non può mai dare un risultato significativo al 5%.
:::

::: solution exr:tst-dice
$\hat{p} = 0.2$, e l'errore standard sotto $H_0$ è $\sqrt{\frac16 \cdot \frac56/600} \approx 0.0152$. Quindi $z = \frac{0.2 - 0.1667}{0.0152} \approx 2.19$, e il valore p è $1 - \Phi(2.19) \approx 0.014$. Il dado mostra troppi sei per un dado equilibrato, al livello 0.05.
:::

::: solution exr:tst-mean-test
$\operatorname{SE} = \frac{8}{10} = 0.8$ e $z = \frac{52.1 - 50}{0.8} \approx 2.63$. Il valore p bilaterale è $2\bigl(1 - \Phi(2.63)\bigr) \approx 0.009$. I dati rifiutano l'affermazione $\mu = 50$ al 5% e all'1%; le batterie durano più di quanto dichiarato.
:::

::: solution exr:tst-interval-test
I valori 3.0 e 5.0 sono fuori dall'intervallo e vengono rifiutati. I valori 3.5 e 4.0 sono dentro e non vengono rifiutati.
:::

::: solution exr:tst-restate
Ecco una riformulazione. Se $H_0$ è vera, il valore p indica con quale frequenza osserviamo dati almeno tanto lontani da $H_0$ quanto i nostri. (a) Il valore p suppone che agisca solo il caso; non è la probabilità di tale ipotesi. (b) Un valore p grande mostra solo che i dati sono compatibili con $H_0$; altri valori del parametro possono essere compatibili anch'essi.
:::

::: solution exr:tst-power-200
L'errore standard sotto $H_0$ è $\sqrt{0.25/200} \approx 0.0354$, quindi la soglia è $0.5 + 1.645 \cdot 0.0354 \approx 0.558$. Per $p = 0.6$ l'errore standard è $\sqrt{0.24/200} \approx 0.0346$. La potenza è $1 - \Phi\left(\frac{0.558 - 0.6}{0.0346}\right) = 1 - \Phi(-1.21) \approx 0.89$, come nella figura.
:::

::: solution exr:tst-many-10
$1 - 0.95^{10} \approx 0.40$. Con il livello 0.005 per ogni test, $1 - 0.995^{10} \approx 0.049$.
:::

::: solution exr:tst-big-n
Con 100 lanci l'errore standard è 0.05, quindi $z = 0.2$ e il valore p è circa 0.84. Con 10 000 lanci l'errore standard è 0.005, quindi $z = 2$ e il valore p è circa 0.046. La stessa differenza di 0.01 si spiega con il caso in un campione piccolo ed è significativa in uno grande, perché l'errore standard si riduce come $\frac{1}{\sqrt{n}}$.
:::

::: solution exr:tst-t-small
$\bar{x} = 498$, e gli scarti $0, 4, -1, -3, 0$ danno $s = \sqrt{26/4} \approx 2.55$. Quindi $\operatorname{SE} \approx 1.14$ e $t = \frac{498 - 500}{1.14} \approx -1.75$. Poiché $|t| < 2.776$, il test non è significativo al 5%.
:::

::: hint exr:tst-duality-level
Segui la dimostrazione del @thm:tst-duality. Il test è significativo quando $2\bigl(1 - \Phi(|z|)\bigr) < 1 - C$, cioè quando $\Phi(|z|) > \frac{1 + C}{2} = \Phi(z^{*})$.
:::

::: hint exr:tst-half
Per $z > 0$, il valore p bilaterale è $2\bigl(1 - \Phi(z)\bigr)$ per la @prop:tst-two-sided. Per $z < 0$, il valore p unilaterale $1 - \Phi(z)$ è maggiore di $\frac12$.
:::

::: hint exr:tst-tea-general
Ognuno dei $\binom{2m}{m}$ insiemi di $m$ tazze ha la stessa probabilità, e solo uno è quello giusto. Allora $\binom{8}{4} = 70$ e $\binom{10}{5} = 252$.
:::

::: hint exr:tst-bonferroni
Sia $A_i$ l'evento che il test $i$ sia significativo. Dimostra $P(A_1 \text{ oppure } \cdots \text{ oppure } A_k) \le P(A_1) + \cdots + P(A_k)$ per induzione su $k$.
:::

::: hint exr:tst-power-grow
Il test rifiuta quando $\hat{p} > 0.5 + 1.645\sqrt{0.25/n}$. Standardizza con il centro 0.6 e l'errore standard $\sqrt{0.24/n}$. Nota che $1.645 \cdot 0.5 = 0.8225$, e che $\Phi(w)$ tende a 0 quando $w$ tende a $-\infty$.
:::
