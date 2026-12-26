---
title: Tre domande
source: content/N8-fourier-analysis/04-series-at-work/01-fwrk-examples.md
source_hash: "8351094a"
translator: agent
reviewed_by: ""
---

Questo capitolo applica i Capitoli 1 e 2 a tre domande antiche e a una funzione famosa. Ogni domanda ha una risposta breve, enunciata subito e dimostrata più avanti.

## Curve di data lunghezza

Una curva chiusa di lunghezza $L$ racchiude una regione di area $A$. Quale curva rende $A$ massima? Se dilati una curva del fattore $c$, moltiplichi $L$ per $c$ e $A$ per $c^2$, quindi il rapporto $4\pi A/L^2$ non dipende dalle dimensioni. Per una circonferenza di raggio $r$ vale $4\pi \cdot \pi r^2/(2\pi r)^2 = 1$. Per il poligono regolare di $n$ lati vale $\frac{\pi}{n} \cot \frac{\pi}{n}$, cioè $0.78540$ per il quadrato, $0.90690$ per l'esagono e $0.97705$ per $n = 12$. I valori crescono verso $1$ ma non lo raggiungono mai.

La risposta è la circonferenza: ogni curva chiusa che non si interseca soddisfa $4\pi A \le L^2$, con uguaglianza solo per la circonferenza. Questa è la disuguaglianza isoperimetrica. La Sezione 4.3 la dimostra per curve di classe $C^1$ confrontando due somme di coefficienti di Fourier termine a termine.

## Multipli della radice quadrata di due

I numeri $n\sqrt2$ sono $1.41421$, $2.82843$, $4.24264$, $5.65685$, $7.07107$ per $n = 1, \dots, 5$. Tieni solo le parti frazionarie: $0.41421$, $0.82843$, $0.24264$, $0.65685$, $0.07107$. Saltano dentro $[0, 1)$ senza uno schema visibile. Conta quanti dei primi $N$ cadono in $[0, \frac12)$. Per $N = 100$, $1000$ e $10000$ i conteggi sono $51$, $501$ e $5002$, sempre vicini alla metà. La @fig:fwrk-weyl ordina le parti frazionarie in dieci classi di ampiezza $0.1$.

::: figure fig:fwrk-weyl {fig=n8-fwrk-weyl panels=3 width=1.0}
Le parti frazionarie di $n\sqrt2$, $n = 1, \dots, N$, in dieci classi di ampiezza $0.1$, con il numero di elementi di ogni classe diviso per $N/10$. (a)~$N = 100$: i conteggi sono fra $9$ e $11$. (b)~$N = 1000$: fra $99$ e $101$. (c)~$N = 10000$: fra $998$ e $1002$.
:::

Una successione con questa proprietà, in cui ogni intervallo riceve la sua giusta quota di termini, si dice uniformemente distribuita modulo $1$. La Sezione 4.4 la verifica con le medie di $e^{2\pi i k x_n}$, che per $x_n = n\alpha$ sono somme geometriche. Lo stesso criterio spiega perché il $30.1$ per cento delle potenze $2^n$ comincia con la cifra $1$.

## Calore in un anello

Il Capitolo 1 cominciava con la temperatura $u(\theta, t)$ di un anello sottile, che soddisfa l'@eq:fser-heat, $u_t = u_{\theta\theta}$. Ogni onda $e^{in\theta}$ decade con il proprio fattore $e^{-n^2 t}$. Quindi la temperatura che parte da $f$ dovrebbe essere
$$ u(\theta, t) = \sum_{n \in \mathbb{Z}} \hat f(n) e^{-n^2 t} e^{in\theta} . $$ {#eq:fwrk-heat-series}
Parti dall'onda quadra $w$, uguale a $1$ su $(0, \pi)$ e a $-1$ su $(-\pi, 0)$, come nel Capitolo 2. La sua serie ha termini $\frac{4}{\pi k} \sin k\theta$ per $k$ dispari. L'onda con $k = 1$ decade come $e^{-t}$ e la seguente come $e^{-9t}$, quindi dopo poco tempo nell'anello resta quasi solo una sinusoide.

## Il piano

La Sezione 4.2 dimostra la disuguaglianza di Wirtinger con l'identità di Parseval, e la Sezione 4.3 ne deduce la disuguaglianza isoperimetrica. La Sezione 4.4 dimostra il criterio di Weyl con il teorema di Fejér e lo applica. Le Sezioni 4.5 e 4.6 trattano l'equazione del calore e il suo nucleo. La Sezione 4.7 ritorna alla funzione di Weierstrass di N3 e mostra, con il nucleo di de la Vallée Poussin, che alcune di queste funzioni non hanno derivata in nessun punto. La Sezione 4.8 confronta la Sezione 4.4 con la dimostrazione ergodica del teorema di Weyl in N10, *Sistemi dinamici*.

::: check chk:fwrk-examples
1. Calcola $\frac{\pi}{n} \cot \frac{\pi}{n}$ per $n = 3$, il triangolo equilatero, e confrontalo con $4\pi A/L^2$ calcolato dal lato.
2. Quali delle cinque parti frazionarie elencate sopra cadono in $[0, \frac12)$?
3. Usa l'@eq:fwrk-heat-series per trovare la temperatura quando $f(\theta) = \cos\theta$.
:::
