---
title: "Caratteristiche che distinguono i grafici"
source: content/S24-precalculus/01-twelve-functions/05-twf-features.md
source_hash: "a166899a"
translator: agent
reviewed_by: ""
---

Questa sezione raccoglie le caratteristiche di un grafico che usiamo lungo tutto il libro. Sono il dominio e l'immagine, gli zeri, la simmetria, dove la funzione cresce, se resta compresa tra due rette e che cosa fa lontano, a destra e a sinistra. Poi elenca le caratteristiche di tutte e dodici le funzioni fondamentali e le usa per identificare i grafici della @fig:twf-opening.

## Funzioni limitate

I valori di $\sin x$ non escono mai dalla fascia tra le rette $y = -1$ e $y = 1$. I valori di $x^2$ escono da ogni fascia, per larga che sia.

::: definition def:twf-bounded (Funzione limitata)
Una funzione $f$ è limitata superiormente se esiste un numero $M$ tale che $f(x) \le M$ per ogni $x$ del suo dominio. È limitata inferiormente se esiste un numero $m$ tale che $f(x) \ge m$ per ogni $x$ del suo dominio. È una **funzione limitata** se è limitata sia superiormente sia inferiormente, cioè se esiste un numero $M$ tale che $|f(x)| \le M$ per ogni $x$ del suo dominio.
:::

Il grafico di una funzione limitata si trova in una fascia orizzontale, tra le rette $y = -M$ e $y = M$. La @fig:twf-bounded mostra due funzioni limitate e una che non lo è.

::: figure fig:twf-bounded {fig=s24-twf-bounded width=0.95}
Il seno resta nella fascia $-1 \le y \le 1$ e la funzione logistica resta nella fascia $0 < y < 1$. La parabola $y = x^2$ esce dalla fascia $-3 \le y \le 3$, e da qualsiasi altra fascia.
:::

::: example ex:twf-bounded-three (Tre funzioni limitate)
Per la @sec:twf-waves, $|\sin x| \le 1$ e $|\cos x| \le 1$ per ogni $x$. Per la @sec:twf-exp-log, $0 < L(x) < 1$ per ogni $x$. Quindi $\sin x$, $\cos x$ e la funzione logistica sono limitate, tutte con $M = 1$.
:::

Per dimostrare che una funzione non è limitata, mostriamo che nessun numero $M$ va bene: per ogni $M$ troviamo un $x$ con $|f(x)| > M$.

::: proposition prop:twf-square-unbounded (Il quadrato non è limitato)
La funzione $x^2$ è limitata inferiormente, ma non è limitata superiormente.
:::

::: proof
Poiché $x^2 \ge 0$ per ogni $x$, il numero $m = 0$ mostra che $x^2$ è limitata inferiormente. Sia $M$ un numero qualsiasi e poniamo $x = |M| + 1$. Allora $x \ge 1$, quindi $x^2 \ge x = |M| + 1 > M$. Quindi nessun numero $M$ è maggiore o uguale a tutti i valori di $x^2$.
:::

Lo stesso tipo di dimostrazione mostra che $x$, $x^3$, $\sqrt{x}$, $e^x$, $\ln x$, $|x|$ e $\lfloor x \rfloor$ non sono limitate superiormente, e che $\frac{1}{x}$ non è limitata né superiormente né inferiormente (@exr:twf-unbounded). Tra le dodici funzioni fondamentali, esattamente tre sono limitate: $\sin x$, $\cos x$ e la funzione logistica.

::: pitfall pit:twf-growing-bounded (Crescente non vuol dire illimitata)
Una funzione può crescere su tutta la retta reale ed essere comunque limitata. La funzione logistica cresce a ogni passo ma non supera mai 1. E una funzione può essere illimitata e crescere lentamente: $\ln x$ cresce così lentamente che $\ln x = 20$ richiede $x = e^{20} \approx 485$ milioni, eppure alla fine supera ogni limite. Per stabilire se una funzione è limitata, cerca una fascia, non guardare se sale o scende.
:::

## Comportamento agli estremi

In S17 il [[end-behaviour|comportamento agli estremi]] di un polinomio diceva se il suo grafico sale o scende a ciascuna estremità. Per le dodici funzioni fondamentali ci sono più possibilità. A destra, quando $x$ cresce senza limite, un grafico può fare una di quattro cose, mostrate nella @fig:twf-ends.

1. Può crescere senza limite, come fanno $x$, $x^2$, $x^3$, $\sqrt{x}$, $e^x$, $\ln x$, $|x|$ e $\lfloor x \rfloor$.
2. Può avvicinarsi a una retta orizzontale $y = c$ con $c \neq 0$, come fa la funzione logistica avvicinandosi a $y = 1$.
3. Può avvicinarsi all'asse $x$, come fa $\frac{1}{x}$.
4. Può oscillare e non avvicinarsi ad alcuna retta, come fanno $\sin x$ e $\cos x$.

Scriviamo $f(x) \to \infty$ quando $x \to \infty$ per il primo caso, e $f(x) \to c$ quando $x \to \infty$ per il secondo e per il terzo. Il Capitolo 8 rende queste espressioni più precise per le successioni, e N1, *Analisi*, le rende esatte.

::: figure fig:twf-ends {fig=s24-twf-ends width=1.0}
Quattro modi in cui un grafico può terminare a destra: crescere senza limite, avvicinarsi a una retta orizzontale, avvicinarsi all'asse $x$ oppure oscillare.
:::

A sinistra, quando $x$ scende verso i numeri negativi, si presentano gli stessi quattro casi. Lì $x$, $x^3$ e $\lfloor x \rfloor$ decrescono senza limite, $x^2$ e $|x|$ crescono senza limite, $e^x$ e la funzione logistica si avvicinano a 0, $\frac{1}{x}$ si avvicina a 0 dal basso, e le onde continuano a oscillare. Le funzioni $\sqrt{x}$ e $\ln x$ non hanno estremità sinistra, perché non sono definite per $x$ negativo. Per $\ln x$, il punto interessante è vicino al bordo del dominio: quando $x$ si avvicina a 0 da destra, $\ln x$ decresce senza limite.

## La tabella delle caratteristiche

La tabella elenca le proprietà di tutte le dodici funzioni fondamentali. La colonna «quando $x \to \infty$» indica il comportamento lontano a destra.

| $f(x)$ | dominio | immagine | zeri | simmetria | limitata | quando $x \to \infty$ |
| --- | --- | --- | --- | --- | --- | --- |
| $x$ | ogni $x$ | ogni $y$ | 0 | dispari | no | $\to \infty$ |
| $x^2$ | ogni $x$ | $y \ge 0$ | 0 | pari | no | $\to \infty$ |
| $x^3$ | ogni $x$ | ogni $y$ | 0 | dispari | no | $\to \infty$ |
| $\frac{1}{x}$ | $x \neq 0$ | $y \neq 0$ | nessuno | dispari | no | $\to 0$ |
| $\sqrt{x}$ | $x \ge 0$ | $y \ge 0$ | 0 | nessuna | no | $\to \infty$ |
| $e^x$ | ogni $x$ | $y > 0$ | nessuno | nessuna | no | $\to \infty$ |
| $\ln x$ | $x > 0$ | ogni $y$ | 1 | nessuna | no | $\to \infty$ |
| $\sin x$ | ogni $x$ | $-1 \le y \le 1$ | $k\pi$ | dispari | sì | oscilla |
| $\cos x$ | ogni $x$ | $-1 \le y \le 1$ | $\frac{\pi}{2} + k\pi$ | pari | sì | oscilla |
| $\lvert x \rvert$ | ogni $x$ | $y \ge 0$ | 0 | pari | no | $\to \infty$ |
| $\lfloor x \rfloor$ | ogni $x$ | interi | $0 \le x < 1$ | nessuna | no | $\to \infty$ |
| $L(x)$ | ogni $x$ | $0 < y < 1$ | nessuno | nessuna | sì | $\to 1$ |

Leggi la colonna della simmetria. Le funzioni dispari sono $x$, $x^3$, $\frac{1}{x}$ e $\sin x$. Le funzioni pari sono $x^2$, $\cos x$ e $|x|$. Le altre cinque non sono né dispari né pari, anche se la funzione logistica ha la simmetria di mezzo giro della @prop:twf-logistic.

Sei funzioni crescono su tutto il loro dominio: $x$, $x^3$, $\sqrt{x}$, $e^x$, $\ln x$ e $L(x)$. Le funzioni $x^2$ e $|x|$ decrescono per $x \le 0$ e crescono per $x \ge 0$. Il reciproco decresce su ciascuno dei suoi due rami. La parte intera non decresce mai. Le onde salgono e scendono senza fine.

## Identificare un grafico

Per identificare un grafico, cerca le caratteristiche che ha una sola delle dodici funzioni. Alcune domande fanno il lavoro in fretta:

1. Il grafico sta solo da una parte dell'asse $y$? Allora è $\sqrt{x}$ oppure $\ln x$, e $\ln x$ assume valori negativi.
2. Il grafico salta o ha due rami? Allora è $\lfloor x \rfloor$ oppure $\frac{1}{x}$.
3. Oscilla? Allora è $\sin x$ oppure $\cos x$, e il valore in 0 dice quale.
4. Rimane in una fascia e cresce? Allora è la funzione logistica.
5. Per il resto, usa la simmetria, l'angolo e la forma vicino all'origine.

::: example ex:twf-opening (I dodici grafici dell'apertura)
Nella @fig:twf-opening, i grafici (a) e (k) oscillano. Il grafico (a) passa per l'origine, quindi è $\sin x$, e (k) ha il suo massimo sull'asse $y$, quindi è $\cos x$. I grafici (c) e (j) esistono solo alla destra dell'asse $y$. Il grafico (c) assume valori negativi e attraversa l'asse $x$ lontano dall'origine, quindi è $\ln x$, e (j) è $\sqrt{x}$. Il grafico (h) fa salti, quindi è $\lfloor x \rfloor$, e (e) ha due rami, quindi è $\frac{1}{x}$. Il grafico (f) cresce e resta tra 0 e 1: è la funzione logistica. Il grafico (i) cresce, sta sopra l'asse $x$ e attraversa l'asse $y$ in 1: è $e^x$. Il grafico (d) ha un angolo, quindi è $|x|$. Degli ultimi tre, (g) è pari, quindi è $x^2$. I grafici (b) e (l) sono dispari. Il grafico (b) è piatto nell'origine, quindi è $x^3$, e (l) è la retta $y = x$.
:::

::: check chk:twf-features
1. Quali delle dodici funzioni fondamentali sono limitate inferiormente ma non superiormente?
2. Quali delle dodici assumono tutti i valori reali?
3. Identifica la funzione fondamentale con queste caratteristiche: il suo dominio è formato da tutti gli $x$, è pari, non è limitata e il suo grafico ha un angolo.
4. La funzione $\frac{1}{1 + x^2}$ è limitata? Indica una fascia che contiene il suo grafico.
:::
