---
title: La FFT in virgola mobile
source: content/C1-numerical-analysis/05-trigonometric-fft/07-tgi-rounding.md
source_hash: "687d7fd4"
translator: agent
reviewed_by: ""
---

La FFT esegue molte meno operazioni della somma diretta. Paga la sua velocità in termini di accuratezza? Ogni risultato della FFT passa attraverso $\log_2 N$ farfalle, mentre ogni risultato della somma diretta è una somma di $N$ prodotti. Il Capitolo 1 ha mostrato che l'errore della somma ricorsiva può crescere con il numero di termini (@thm:flp-recursive-sum). Ci si aspetta quindi che la FFT sia il metodo più accurato dei due, e in effetti lo è.

## Il limite

Ogni stadio della FFT in base 2 applica $N/2$ farfalle. Scritta come matrice, una farfalla con $\lvert w \rvert = 1$ è $\sqrt{2}$ volte un'applicazione unitaria di $\mathbb{C}^{2}$, quindi ogni stadio è $\sqrt{2}$ volte una matrice unitaria e non amplifica gli errori relativi nella norma 2. Nel modello standard della @def:flp-standard-model una farfalla calcolata presenta un errore relativo di poche unità $u$, più l'errore $\mu$ del fattore di rotazione calcolato. Su $\log_2 N$ stadi questi errori relativi si sommano. Higham [@higham2002] rende precisa questa idea. Se i fattori di rotazione calcolati hanno errori al più $\mu$, la trasformata calcolata $\hat{y}$ di $x$ soddisfa
$$ \frac{\lVert \hat{y} - y \rVert_2}{\lVert y \rVert_2} \le \frac{\eta \log_2 N}{1 - \eta \log_2 N}, \qquad \eta = \mu + \gamma_4 (\sqrt{2} + \mu), \qquad \gamma_4 = \frac{4u}{1 - 4u} . $$ {#eq:tgi-fft-error}
Con fattori di rotazione accurati, $\mu$ è un piccolo multiplo di $u$, e il limite è circa $10 u \log_2 N$. Per $N = 2^{20}$ questo dà $200 u \approx 2 \cdot 10^{-14}$. Il test del pacchetto Go confronta l'errore di andata e ritorno con $10 u \log_2 N$.

Per la somma diretta, il @thm:flp-recursive-sum limita l'errore di ciascun risultato a circa $N u \sum_j \lvert x_j \rvert \le N^{3/2} u \lVert x \rVert_2$. Sommando i quadrati sugli $N$ risultati e dividendo per $\lVert y \rVert_2 = \sqrt{N} \lVert x \rVert_2$, che vale per la @prop:cip-dft-unitary, si ottiene un limite relativo dell'ordine di $N^{3/2} u$. Quindi il limite nel caso peggiore della somma diretta cresce come una potenza di $N$, mentre quello della FFT cresce come $\log N$.

## Una misurazione

Limiti di questo tipo sono pessimisti, perché gli errori di arrotondamento hanno segni casuali e in parte si cancellano. La @fig:tgi-rounding misura l'errore di una trasformata seguita dalla sua inversa per vettori complessi casuali.

::: figure fig:tgi-rounding {fig=c1-tgi-rounding width=0.95}
L'errore relativo $\lVert x' - x \rVert_2/\lVert x \rVert_2$, in unità di $u$, di una trasformata seguita dalla sua inversa per un vettore complesso casuale $x$ di lunghezza $N$, in scala logaritmica sui due assi. La FFT (in colore, $N = 4, \dots, 2^{16}$) ha errori da $0.8u$ a $4.4u$, che crescono come $\log N$. La somma diretta (in nero, $N$ fino a $2^{12}$) raggiunge $13.9u$ a $N = 4096$, crescendo come $\sqrt{N}$.
:::

L'errore misurato della FFT è ben al di sotto del limite dell'@eq:tgi-fft-error e cresce lentamente, all'incirca come $\log_2 N$: è $2.1u$ per $N = 64$ e $4.4u$ per $N = 65536$. La somma diretta cresce come $\sqrt{N}$, la crescita tipica di una somma di $N$ termini con errori di arrotondamento casuali, e per $N = 4096$ è già 4 volte peggiore della FFT. La velocità e l'accuratezza vanno insieme.

Il limite riguarda la norma. Un caso contrario mostra che non dice niente sugli elementi piccoli. Nella @fig:tgi-coefficients i coefficienti di $e^{\sin x}$ per $k \ge 16$ sono inferiori a $10^{-18}$ in aritmetica esatta, ma quelli calcolati si disperdono intorno a $10^{-16}$. Il loro errore relativo è del 100 per cento o superiore, mentre l'errore dell'intero vettore, misurato rispetto ai suoi elementi più grandi, è di poche unità $u$. Allo stesso modo la derivata spettrale calcolata della @sec:tgi-spectral non può scendere sotto $10^{-14}$, e l'errore cresce poi lentamente con $N$, come mostra la @fig:tgi-spectral.

## I fattori di rotazione

La funzione Go calcola ciascun fattore $e^{-2\pi i k/m}$ a partire da un coseno e un seno, il che dà un $\mu$ dell'ordine di $u$ nell'@eq:tgi-fft-error. Una scorciatoia che fa gola usa la ricorrenza $w^{k + 1} = w \cdot w^{k}$.

::: pitfall pit:tgi-twiddle-recurrence
Non calcolare i fattori di rotazione per moltiplicazione ripetuta. L'errore di $w^{k}$ calcolato per ricorrenza cresce come $k u$. Misurato su $k < N/2$, raggiunge $1.8 \cdot 10^{-14}$ per $N = 2^{10}$, $6.8 \cdot 10^{-13}$ per $N = 2^{16}$ e $2.3 \cdot 10^{-11}$ per $N = 2^{20}$, circa $2 \cdot 10^{5} u$. Allora $\mu$ domina l'@eq:tgi-fft-error e la FFT perde la sua accuratezza. Calcola ogni fattore direttamente, oppure con una ricorrenza che riparte da un valore diretto ogni pochi passi.
:::

::: check chk:tgi-rounding
1. Calcola il limite $10 u \log_2 N$ per $N = 2^{30}$ in doppia precisione.
2. Perché una fase di $N/2$ farfalle non amplifica gli errori relativi nella norma 2?
3. Una trasformata ha gli elementi $F_0 = 10^{3}$ e $F_5 = 10^{-12}$. Quante cifre corrette puoi aspettarti nel valore calcolato di $F_5$?
:::
