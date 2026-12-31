---
title: Verificare un generatore e un campionatore
source: content/P1-probability/13-simulation/08-sim-testing.md
source_hash: "e23569da"
translator: agent
reviewed_by: ""
---

Ogni metodo di questo capitolo è corretto per numeri uniformi ideali, e ogni programma può comunque essere sbagliato. Il generatore può essere debole, il campionatore può avere un errore, un inviluppo può essere troppo basso (@pit:sim-wrong-envelope). I test individuano questi difetti. Confrontano l'uscita di un programma con la legge che dovrebbe avere.

## La statistica chi-quadrato

Un campionatore estrae $n$ valori, ognuno in una di $k$ celle. La legge dice che un valore cade nella cella $i$ con probabilità $p_i$. Sia $O_i$ il numero di valori nella cella $i$, il conteggio osservato, e $E_i = n p_i$ il conteggio atteso.

::: definition def:sim-chi-squared (Statistica chi-quadrato)
La **statistica chi-quadrato** dei conteggi $O_1, \dots, O_k$ rispetto alle probabilità $p_1, \dots, p_k$ è
$$ X^2 = \sum_{i=1}^{k} \frac{(O_i - E_i)^2}{E_i} , \qquad E_i = n p_i . $$
:::

::: lean def:sim-chi-squared
:::

Un $X^2$ grande indica che alcuni conteggi sono lontani dai loro valori attesi, rispetto alla scala naturale di ogni cella. La media di $X^2$ è facile da calcolare.

::: proposition prop:sim-chi-squared-mean (La media della statistica)
Se gli $n$ valori sono indipendenti e ognuno cade nella cella $i$ con probabilità $p_i > 0$, allora $\mathbb{E}[X^2] = k - 1$.
:::

::: proof
Ogni $O_i$ è il numero di successi in $n$ prove indipendenti con probabilità $p_i$, quindi $O_i$ è binomiale con media $n p_i$ e varianza $n p_i (1 - p_i)$ (@thm:binomial-mean-variance). Quindi $\mathbb{E}[(O_i - E_i)^2] = n p_i (1 - p_i)$ e
$$ \mathbb{E}[X^2] = \sum_{i=1}^{k} \frac{n p_i (1 - p_i)}{n p_i} = \sum_{i=1}^{k} (1 - p_i) = k - 1 . $$
:::

::: lean prop:sim-chi-squared-mean
:::

Karl Pearson dimostrò nel 1900 che la legge di $X^2$ tende alla legge chi-quadrato con $k - 1$ gradi di libertà, $\chi^2(k - 1)$ della @def:cl-chi-squared, per $n \to \infty$ [@pearson1900]. Enunciamo questo risultato senza dimostrazione. L'approssimazione è buona quando ogni $E_i$ è almeno 5. I punti al 95% di queste leggi, i numeri $c$ con $\mathbb{P}(\chi^2(k - 1) > c) = 0.05$, sono:

| $k - 1$ | 1 | 2 | 3 | 4 | 5 | 9 |
|---|---:|---:|---:|---:|---:|---:|
| $c$ | $3.84$ | $5.99$ | $7.81$ | $9.49$ | $11.07$ | $16.92$ |

Il test rifiuta la legge al livello $0.05$ quando $X^2 > c$. Anche un campionatore corretto supera $c$ nel 5% delle esecuzioni, per sfortuna. La funzione `ChiSquared` del pacchetto calcola $X^2$.

## La funzione di ripartizione empirica

Per una legge continua non ci sono celle. Il Capitolo 3 ha confrontato un campione $x_1, \dots, x_n$ con $F$ con la funzione di ripartizione empirica $F_n(x) = \frac1n \#\{k : x_k \le x\}$ e la distanza
$$ D_n = \sup_x |F_n(x) - F(x)| , $$
che un programma calcola dal campione ordinato (@fig:rv-ecdf). La funzione `KS` di `examples/P1/sampling` la calcola.

::: proposition prop:sim-ks-free (La legge della distanza non dipende da F)
Siano $X_1, \dots, X_n$ indipendenti con una funzione di ripartizione continua $F$. Allora la legge di $D_n$ è la stessa per tutte le $F$ di questo tipo: è la legge di $\sup_{0 \le t \le 1} |G_n(t) - t|$, dove $G_n$ è la funzione di ripartizione empirica di $n$ variabili uniformi indipendenti su $(0, 1)$.
:::

::: lean prop:sim-ks-free
:::

Lasciamo la dimostrazione all'@exr:sim-ks-free. Il suo piano è scrivere $X_k = F^{-1}(U_k)$ con il @thm:inverse-transform, così che $F_n(x) = G_n(F(x))$.

Quindi una sola tabella serve per tutte le leggi continue. Andrej Kolmogorov trovò il limite nel 1933 [@kolmogorov1933b]: per ogni $x > 0$,
$$ \mathbb{P}\big( \sqrt n \, D_n \le x \big) \to K(x) = 1 - 2 \sum_{j=1}^{\infty} (-1)^{j-1} e^{-2 j^2 x^2} . $$
Enunciamo questo risultato senza dimostrazione. Poiché $K(1.36) \approx 0.95$, il test di Kolmogorov-Smirnov rifiuta al livello $0.05$ quando $D_n > 1.36 / \sqrt n$. Per $n = 10^5$ la soglia è $0.00430$. I campionatori di questo capitolo passano il test:

| campionatore | legge | $D_n$ per $n = 10^5$ |
|---|---|---:|
| trasformazione inversa | $\operatorname{Exp}(2)$ | $0.00209$ |
| rifiuto dall'esponenziale | $\mathcal N(0, 1)$ | $0.00173$ |
| Box-Muller, prima coordinata | $\mathcal N(0, 1)$ | $0.00142$ |

Il test richiede una legge fissa. Se i parametri di $F$ sono stimati dallo stesso campione, allora $D_n$ è più piccolo di quanto indica la tabella e la soglia $1.36 / \sqrt n$ è troppo generosa.

## Il grafico quantile-quantile

Un numero come $D_n$ dice quanto un campione è lontano da una legge, ma non in che modo. Un'immagine lo mostra. Ordina il campione, $x_{(1)} \le \dots \le x_{(n)}$, e traccia i punti
$$ \Big( F^{-1}\Big( \frac{k - \frac12}{n} \Big), \ x_{(k)} \Big) , \qquad k = 1, \dots, n . $$
Il $k$-esimo valore in ordine crescente dovrebbe essere vicino al quantile di ordine $\frac{k - 1/2}{n}$, quindi per un campione da $F$ i punti stanno vicino alla retta $y = x$. Questo è il grafico quantile-quantile, o Q-Q (@fig:qq-plot). La forma di una deviazione ne rivela il tipo. Una curva convessa, sopra la retta a tutte e due le estremità, indica una coda destra lunga e una coda sinistra corta. Una curva a S indica code troppo pesanti o troppo leggere su tutti e due i lati. Una retta con un'altra pendenza indica una scala sbagliata.

::: figure fig:qq-plot {fig=p1-qq-plot width=0.9}
Grafici quantile-quantile rispetto a $\mathcal N(0, 1)$, con la retta $y = x$ (linea tratteggiata). (a) 200 campioni di Box-Muller: i punti seguono la retta. (b) 200 campioni $E - 1$ con $E \sim \operatorname{Exp}(1)$, di media 0 e varianza 1. L'estremità sinistra resta sopra $-1$, e l'estremità destra sale ben oltre la retta, segno di una coda destra lunga.
:::

Per una legge normale con media e varianza sconosciute, il grafico rispetto a $\mathcal N(0, 1)$ è comunque una retta, di pendenza $\sigma$ e intercetta $\mu$ (@thm:normal-affine).

## Un generatore cattivo: RANDU

I test di un campionatore presuppongono un buon generatore. I test di un generatore verificano che i suoi numeri si comportino come numeri uniformi indipendenti. Donald Knuth raccolse test di questo tipo nel 1969 [@knuth1997]. George Marsaglia pubblicò la raccolta Diehard nel 1995, e Pierre L'Ecuyer e Richard Simard la libreria TestU01 nel 2007 [@lecuyer2007]. I generatori di Go le superano.

Un famoso insuccesso mostra perché i test esaminano le terne. I computer IBM System/360 degli anni Sessanta avevano una libreria che conteneva il generatore RANDU:
$$ x_{k+1} = 65539 \, x_k \bmod 2^{31} , \qquad u_k = \frac{x_k}{2^{31}} , $$
da un seme dispari. È l'@eq:sim-lcg con $a = 65539$, $c = 0$ e $m = 2^{31}$.

::: algorithm alg:randu (Il generatore RANDU)
Input: un seme dispari $x_0 < 2^{31}$. Output: i numeri $u_1, u_2, \dots$ in $(0, 1)$.

1. Per $k = 0, 1, 2, \dots$:
2. | Calcola $x_{k+1} = 65539 \, x_k \bmod 2^{31}$ e restituisci $u_{k+1} = x_{k+1} / 2^{31}$.
:::

::: lean alg:randu
:::

Il moltiplicatore fu scelto perché $65539 = 2^{16} + 3$, così il prodotto è uno spostamento di bit e due addizioni, veloce sulle macchine dell'epoca. Ha però una proprietà fatale. Il suo quadrato è
$$ 65539^2 = 2^{32} + 6 \cdot 2^{16} + 9 \equiv 6 \cdot 2^{16} + 9 = 6 \cdot 65539 - 9 \pmod{2^{31}} , $$
poiché $2^{32}$ è un multiplo di $2^{31}$. Quindi $x_{k+2} = 65539^2 x_k \equiv 6 x_{k+1} - 9 x_k$, e il numero $9 x_k - 6 x_{k+1} + x_{k+2}$ è un multiplo di $2^{31}$. Dividi per $2^{31}$:
$$ 9 u_k - 6 u_{k+1} + u_{k+2} \in \mathbb{Z} \quad \text{per ogni } k . $$ {#eq:sim-randu-planes}
Ogni terna $(u_k, u_{k+1}, u_{k+2})$ sta su un piano $9x - 6y + z = c$ con $c$ intero. Il primo membro dell'@eq:sim-randu-planes sta strettamente tra $-6$ e $10$, quindi $c$ è uno dei 15 interi da $-5$ a 9. L'@exr:sim-randu-planes mostra che tutti e 15 i piani compaiono.

Il test del pacchetto esegue $10^6$ terne dal seme 1. Ogni terna soddisfa l'@eq:sim-randu-planes, e tutti i 15 valori di $c$ compaiono. La @fig:bad-generator mostra le terne.

::: figure fig:bad-generator {fig=p1-bad-generator width=1}
3000 terne $(u_{3k}, u_{3k+1}, u_{3k+2})$ di RANDU dal seme 1. (a) Il cubo da una direzione qualsiasi: i punti sembrano distribuiti uniformemente. (b) Gli stessi punti visti lungo i piani $9x - 6y + z = c$: stanno su 15 piani, con spazio vuoto tra loro.
:::

Una simulazione in tre dimensioni con RANDU vede un reticolo al posto di una nuvola di punti. Ogni generatore congruenziale lineare ha un reticolo di questo tipo, per un teorema di Marsaglia (1968) [@marsaglia1968], ma un buon moltiplicatore rende i piani molti e vicini tra loro.

::: pitfall pit:sim-tests-not-proof (Superare i test non è una dimostrazione)
Un campionatore può superare il test chi-quadrato e il test di Kolmogorov-Smirnov con $10^5$ campioni ed essere comunque sbagliato. Il difetto può essere in una coda lontana, nella dipendenza tra campioni consecutivi, o in un parametro che i test non hanno esaminato. RANDU supera il test chi-quadrato per valori singoli e per coppie, e non lo supera solo quando il test esamina le terne. Dimostra che il campionatore è corretto, come fa questo capitolo, e poi verifica il programma, come fanno gli esempi.
:::

::: check chk:sim-testing
1. Un dado viene lanciato 600 volte con le frequenze $(90, 110, 100, 95, 105, 100)$. Calcola $X^2$. Il test rifiuta al livello $0.05$?
2. Per $n = 400$, quale valore di $D_n$ fa sì che il test di Kolmogorov-Smirnov rifiuti al livello $0.05$?
3. Un grafico Q-Q rispetto a $\mathcal N(0, 1)$ è una retta di pendenza 2 che passa per il punto $(0, 3)$. Che cosa ci dice sul campione?
:::
