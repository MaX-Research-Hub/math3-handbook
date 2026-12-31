---
title: Numeri perfetti
source: content/T1-elementary-number-theory/05-arithmetic-functions/03-arf-perfect.md
source_hash: "2974ea48"
translator: agent
reviewed_by: ""
---

I Greci chiamavano perfetto un numero quando è la somma dei suoi divisori propri, cioè dei divisori diversi dal numero stesso. Così $6 = 1 + 2 + 3$ e $28 = 1 + 2 + 4 + 7 + 14$ sono perfetti. Con $\sigma$, la condizione si scrive $\sigma(n) - n = n$.

::: definition def:arf-perfect (Numero perfetto)
Un intero positivo $n$ è perfetto se $\sigma(n) = 2n$. È abbondante se $\sigma(n) > 2n$, e difettivo se $\sigma(n) < 2n$.
:::

Un $n$ di questo tipo è un **numero perfetto**. Ogni primo è difettivo, poiché $\sigma(p) = p + 1$, e lo è ogni potenza di primo. La @fig:arf-sigma-ratio mostra il rapporto $\sigma(n)/n$ per $n \leq 200$. Solo 6 e 28 stanno sulla retta dei numeri perfetti. La maggior parte dei numeri sta sotto, e in questo intervallo quelli abbondanti, che stanno sopra, sono tutti pari.

::: figure fig:arf-sigma-ratio {fig=t1-arf-sigma-ratio width=0.95}
Il rapporto $\sigma(n)/n$ per $n \leq 200$. I numeri perfetti 6 e 28 stanno sulla linea tratteggiata ad altezza 2. I 46 numeri abbondanti (arancione) stanno sopra, il minore è 12; sono tutti pari. I primi formano la fascia più bassa, a $1 + 1/p$.
:::

Il più piccolo numero abbondante dispari è $945 = 3^3 \cdot 5 \cdot 7$, con $\sigma(945) = 40 \cdot 6 \cdot 8 = 1920$. Il rapporto $\sigma(n)/n = \sum_{d \mid n} 1/d$ non è limitato: per $n = k!$ è almeno $1 + \frac12 + \dots + \frac1k$, che cresce senza limite.

## Euclide ed Eulero

L'ultima proposizione del Libro IX degli Elementi di Euclide, scritta intorno al 300 a.C., dà una regola per i numeri perfetti [@joyce1996ix36]. Con le nostre parole: se $2^p - 1$ è primo, allora $2^{p-1}(2^p - 1)$ è perfetto. Circa duemila anni dopo, Eulero dimostrò che ogni numero perfetto pari si ottiene così [@euler1849].

::: theorem thm:arf-euclid-euler (Euclide ed Eulero)
Un numero pari $n$ è perfetto se e solo se $n = 2^{p-1}(2^p - 1)$ con $2^p - 1$ primo.
:::

::: proof
Sia $q = 2^p - 1$ primo e $n = 2^{p-1} q$. Poiché $\sigma$ è moltiplicativa e $q$ è dispari,
$$
\sigma(n) = \sigma(2^{p-1}) \sigma(q) = (2^p - 1)(q + 1) = q \cdot 2^p = 2n .
$$
Viceversa, sia $n$ pari e perfetto. Scrivi $n = 2^{k-1} m$ con $k \geq 2$ e $m$ dispari. Allora
$$
2^k m = 2n = \sigma(n) = \sigma(2^{k-1}) \sigma(m) = (2^k - 1) \sigma(m) .
$$
Il numero dispari $2^k - 1$ divide $2^k m$ ed è coprimo con $2^k$, quindi divide $m$. Scrivi $m = (2^k - 1) c$. Allora l'equazione dà $\sigma(m) = 2^k c = m + c$. Poiché $k \geq 2$, si ha $c < m$, quindi $m$ e $c$ sono due divisori distinti di $m$ la cui somma è già $\sigma(m)$. Quindi $m$ non ha altri divisori. Un numero con esattamente due divisori è primo e i suoi divisori sono 1 e il numero stesso, quindi $c = 1$ e $m = 2^k - 1$ è primo. Così $n = 2^{k-1}(2^k - 1)$, e $k$ è primo per la proposizione successiva.
:::

I numeri $2^p - 1$ portano il nome di Marin Mersenne, un frate francese del XVII secolo che li studiò. Un **numero di Mersenne** è un numero $M_k = 2^k - 1$, e un **primo di Mersenne** è un numero di Mersenne che è primo.

::: proposition prop:arf-mersenne-prime-exponent (L'esponente di un primo di Mersenne)
Se $2^k - 1$ è primo, allora $k$ è primo.
:::

::: proof
Sia $k = ab$ con $1 < a < k$. Poiché $x - 1$ divide $x^b - 1$, il numero $2^a - 1$ divide $(2^a)^b - 1 = 2^k - 1$. Inoltre $1 < 2^a - 1 < 2^k - 1$, quindi $2^k - 1$ è composto.
:::

Il viceversa è falso: $2^{11} - 1 = 2047 = 23 \cdot 89$. I numeri perfetti pari corrispondono così in biiezione ai primi di Mersenne. La @fig:arf-perfect-history elenca i primi otto.

::: figure fig:arf-perfect-history {fig=t1-arf-perfect-history width=0.95}
I primi otto primi di Mersenne $2^p - 1$ e i loro numeri perfetti $2^{p-1}(2^p - 1)$. I primi quattro numeri perfetti erano noti nell'antichità. L'ultima colonna dà l'anno in cui è stato scoperto ogni primo di Mersenne, secondo l'elenco del GIMPS [@gimps].
:::

Per i grandi numeri di Mersenne c'è un test di primalità rapido, dovuto a Lucas e Lehmer, che il Capitolo 11 dimostra. Dal 1996 il Great Internet Mersenne Prime Search (GIMPS) lo ha eseguito su molti computer. Nel 2024 ha trovato il 52º primo di Mersenne noto, $2^{136279841} - 1$, con 41 024 320 cifre [@gimps]. Era allora il più grande primo noto. Nessuno sa se i primi di Mersenne siano infiniti.

## Numeri perfetti dispari e coppie amichevoli

Non si conosce alcun numero perfetto dispari, e nessuno ha dimostrato che non ne esistano. L'@exr:arf-odd-perfect mostra che un numero perfetto dispari ha almeno tre fattori primi distinti, e molto altro si conosce. La questione è uno dei problemi aperti più antichi della matematica.

Una questione affine risale ai Pitagorici. Due numeri distinti $m$ e $n$ formano una coppia amichevole se ognuno è la somma dei divisori propri dell'altro, cioè se $\sigma(m) - m = n$ e $\sigma(n) - n = m$. La coppia più piccola è $(220, 284)$:
$$
220 = 2^2 \cdot 5 \cdot 11, \quad \sigma(220) = 7 \cdot 6 \cdot 12 = 504 = 220 + 284; \qquad 284 = 2^2 \cdot 71, \quad \sigma(284) = 7 \cdot 72 = 504 .
$$
L'@exr:arf-amicable dà una regola di Thābit ibn Qurra che produce questa coppia e altre. Il lavoro di Eulero [@euler1849] ne trovò molte altre.

::: check chk:arf-perfect
1. Verifica con la @prop:arf-tau-sigma-formulas che $496$ e $8128$ sono perfetti.
2. Trova un fattore di $2^{15} - 1$ e di $2^{21} - 1$ senza computer.
3. È perfetto $n = 2^{k-1} m$ con $m$ dispari quando $m$ è una potenza di 3? Usa la dimostrazione del @thm:arf-euclid-euler.
:::
