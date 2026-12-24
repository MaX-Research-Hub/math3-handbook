---
title: "Il grafico di un logaritmo"
source: content/S18-exponentials-and-logarithms/07-logarithms/04-logd-graphs.md
source_hash: "ab7d5f72"
translator: agent
reviewed_by: ""
---

Per una base fissata $b$, ogni numero positivo $x$ ha un logaritmo $\log_b x$. Quindi il logaritmo è una funzione di $x$ e possiede un grafico. In questa sezione lo tracciamo come immagine simmetrica del grafico di $b^x$.

## Il logaritmo come inversa

::: definition def:logd-function (Funzione logaritmica)
Sia $b > 0$ con $b \ne 1$. La **funzione logaritmica** con base $b$ è la funzione $x \mapsto \log_b x$, che ha per dominio l'insieme di tutti i numeri $x > 0$.
:::

Per il @thm:expf-shape la funzione $f(x) = b^x$ è iniettiva e per il @thm:expf-range il suo immagine è l'insieme di tutti i numeri positivi. Quindi $f$ ha una funzione [[inverse-of-function|inversa]] $f^{-1}$, che ha per dominio l'insieme di tutti i numeri positivi (@def:finv-inverse). Per $y > 0$, $f^{-1}(y)$ è il numero $x$ tale che $b^x = y$, cioè $\log_b y$. Quindi la funzione logaritmica è l'inversa della funzione esponenziale.

::: theorem thm:logd-inverse (Il logaritmo è l'inversa della potenza)
Sia $b > 0$ con $b \ne 1$ e sia $f(x) = b^x$. Allora $f^{-1}(x) = \log_b x$ per ogni $x > 0$ e:

1. il [[function-domain|dominio]] di $\log_b$ è l'insieme di tutti i numeri positivi;
2. l'[[function-range|immagine]] di $\log_b$ è l'insieme di tutti i numeri reali;
3. il grafico di $y = \log_b x$ è l'immagine simmetrica del grafico di $y = b^x$ rispetto alla retta $y = x$;
4. per $b > 1$ la funzione $\log_b$ è crescente e per $0 < b < 1$ è decrescente.
:::

::: proof
Il primo enunciato segue dall'osservazione precedente. Il dominio di $f^{-1}$ è l'immagine di $f$, che per il @thm:expf-range è l'insieme di tutti i numeri positivi. L'immagine di $f^{-1}$ è il dominio di $f$, cioè l'insieme di tutti i numeri reali: ogni numero reale $t$ è il logaritmo $\log_b b^t$ (@prop:logd-cancel). Il punto 3 è il @thm:finv-mirror. Per il punto 4, $f$ è crescente per $b > 1$ (@thm:expf-shape) e decrescente per $0 < b < 1$, e l'inversa di una funzione crescente o decrescente ha la stessa proprietà (@prop:finv-increasing).
:::

La @fig:logd-mirror mostra la simmetria per la base 2. Il punto $(3, 8)$ sul grafico di $2^x$ diventa il punto $(8, 3)$ sul grafico di $\log_2 x$. Il punto $(0, 1)$ diventa $(1, 0)$. L'asintoto orizzontale $y = 0$ di $2^x$ a sinistra diventa la retta verticale $x = 0$ in basso.

::: figure fig:logd-mirror {fig=s18-logd-mirror width=0.6}
I grafici di $y = 2^x$ e $y = \log_2 x$ sono immagini simmetriche rispetto alla retta tratteggiata $y = x$. I punti $(0, 1)$, $(1, 2)$ e $(2, 4)$ sul primo grafico corrispondono ai punti $(1, 0)$, $(2, 1)$ e $(4, 2)$ sul secondo.
:::

Il punto 4 è utile per le disuguaglianze. Per $b > 1$ e $0 < u < v$ si ha $\log_b u < \log_b v$, e per $0 < b < 1$ l'ordine si inverte. Per esempio, $\log_2 5 < \log_2 8 = 3$ e $\log_{1/2} 5 > \log_{1/2} 8 = -3$.

## L'asintoto e la lenta crescita

::: proposition prop:logd-asymptote (Giù lungo l'asse $y$, su lentamente)
Sia $b > 1$ e sia $n$ un numero intero. Allora $\log_b x < -n$ per ogni $x$ con $0 < x < b^{-n}$, e $\log_b x > n$ per ogni $x > b^n$.
:::

::: proof
Sia $0 < x < b^{-n}$. Poiché $\log_b$ è crescente (@thm:logd-inverse), $\log_b x < \log_b b^{-n} = -n$. Allo stesso modo, $x > b^n$ implica $\log_b x > \log_b b^n = n$.
:::

Quindi vicino all'asse $y$ il grafico di $\log_b x$ scende sotto ogni numero. L'asse $y$ è un [[vertical-asymptote|asintoto verticale]] del grafico, ma solo dal lato destro, poiché il dominio non contiene alcun $x \le 0$ (confronta la @def:rfn-vertical). A destra il grafico sale sopra ogni numero, quindi non ha asintoto orizzontale. Ma sale lentamente. Per raggiungere l'altezza $n$, il grafico di $\log_2 x$ deve estendersi fino a $x = 2^n$. La @fig:logd-slow mostra che $\log_2 x$ vale solo 10 in $x = 1024$. Il logaritmo decimale di un milione vale solo 6.

::: figure fig:logd-slow {fig=s18-logd-slow width=1}
La lenta crescita del logaritmo. (a) Il grafico di $y = \log_2 x$ per $0 < x \le 1100$. Raggiunge l'altezza 10 solo in $x = 1024$. (b) Vicino all'asse $y$ lo stesso grafico scende ripidamente, attraverso $\left(\frac{1}{2}, -1\right)$ e $\left(\frac{1}{16}, -4\right)$. Raggiunge $-10$ in $x = \frac{1}{1024}$.
:::

::: pitfall pit:logd-ceiling
Uno studente guarda la @fig:logd-slow e dice: «Il grafico di $\log_2 x$ si appiattisce, quindi resta sotto un certo valore, per esempio 12». Questo è falso. Per la @prop:logd-asymptote, $\log_2 x > 12$ per ogni $x > 2^{12} = 4096$, e allo stesso modo per ogni altezza. Crescere lentamente non vuol dire restare sotto un limite.
:::

## La famiglia dei logaritmi

La @fig:logd-family mostra i logaritmi con basi 2, $e$, 10 e $\frac{1}{2}$. Tutti i grafici passano per $(1, 0)$, perché $\log_b 1 = 0$, e per $(b, 1)$, perché $\log_b b = 1$. Una base più grande dà un grafico più piatto per $x > 1$.

::: figure fig:logd-family {fig=s18-logd-family width=0.85}
I grafici di $y = \log_2 x$, $y = \ln x$, $y = \log x$ e $y = \log_{1/2} x$. Tutti passano per $(1, 0)$. Il grafico di $\log_{1/2} x$ è l'immagine simmetrica del grafico di $\log_2 x$ rispetto all'asse $x$.
:::

::: proposition prop:logd-flip (La base 1/b)
Sia $b > 0$ con $b \ne 1$. Allora $\log_{1/b} x = -\log_b x$ per ogni $x > 0$.
:::

::: proof
Poniamo $t = -\log_b x$. Allora $\left(\frac{1}{b}\right)^t = b^{-t} = b^{\log_b x} = x$, per la @prop:logd-cancel. Quindi $t$ è l'esponente che trasforma $\frac{1}{b}$ in $x$, cioè $t = \log_{1/b} x$.
:::

Quindi il grafico di $\log_{1/b} x$ è il [[reflection-x-axis|simmetrico rispetto all'asse x]] del grafico di $\log_b x$ (@thm:tr-mirror-x). In particolare ogni funzione logaritmica con base compresa tra 0 e 1 è decrescente, con lo stesso dominio, la stessa immagine e lo stesso asintoto.

## Grafici traslati

Le traslazioni di S17 agiscono sui logaritmi come su ogni grafico. Il grafico di $y = \log_2 (x - 3)$ è il grafico di $\log_2 x$ traslato di 3 a destra. Il suo dominio è $x > 3$ e il suo asintoto verticale è la retta $x = 3$.

::: example ex:logd-shift
Trova il dominio, l'asintoto e due punti di $g(x) = \log_2 (x - 3) + 1$.

Il logaritmo richiede $x - 3 > 0$, quindi il dominio è $x > 3$ e l'asintoto è la retta $x = 3$. In $x = 4$, $g(4) = \log_2 1 + 1 = 1$. In $x = 7$, $g(7) = \log_2 4 + 1 = 3$. Il grafico è quello di $\log_2 x$ traslato di 3 a destra e 1 in alto (@fig:logd-shift). Dove interseca l'asse $x$? Serve $\log_2 (x - 3) = -1$, quindi $x - 3 = \frac{1}{2}$ e $x = 3.5$.
:::

::: figure fig:logd-shift {fig=s18-logd-shift width=0.85}
Il grafico di $y = \log_2 x$ e il grafico traslato $y = \log_2 (x - 3) + 1$, con asintoto $x = 3$. I punti $(1, 0)$ e $(4, 2)$ passano in $(4, 1)$ e $(7, 3)$. Il grafico traslato interseca l'asse $x$ in $x = 3.5$.
:::

::: check chk:logd-graphs
1. Trova il dominio e l'immagine di $y = \log_5 x$. Attraverso quale punto di altezza 1 passa il suo grafico?
2. Qual è maggiore, $\log_3 10$ o $\log_3 9$? Qual è maggiore, $\log_{1/3} 10$ o $\log_{1/3} 9$?
3. Trova il dominio e l'asintoto di $y = \log (x + 2)$.
4. Per quali $x$ si ha $\log_2 x > 20$?
:::
