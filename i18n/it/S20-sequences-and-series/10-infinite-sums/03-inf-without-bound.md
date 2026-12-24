---
title: "Somme che crescono senza limite"
source: content/S20-sequences-and-series/10-infinite-sums/03-inf-without-bound.md
source_hash: "007baae6"
translator: agent
reviewed_by: ""
---

Alcune serie non hanno somma, perché le loro somme parziali superano ogni numero. Questa sezione dà un nome a queste serie e le riconosce tra le serie aritmetiche. Poi passa alla serie armonica, i cui termini diventano piccoli ma le cui somme parziali continuano a crescere senza limite.

## Somme parziali che superano ogni numero

La serie $1 + 1 + 1 + \dots$ ha somme parziali $S_n = n$. Supponiamo che un numero $S$ sia la sua somma. Prendiamo la tolleranza $\varepsilon = 1$. Per ogni $n > S + 1$, la somma parziale $S_n = n$ è maggiore di $S + 1$, quindi si trova fuori dalla fascia da $S - 1$ a $S + 1$. Nessun $N$ funziona, quindi $S$ non è la somma.

::: definition def:inf-divergent (Serie divergente)
Una serie che non ha somma è una **serie divergente**. Diciamo anche che la serie diverge.
:::

Il ragionamento per $1 + 1 + 1 + \dots$ funziona per ogni serie le cui somme parziali superano ogni numero.

::: proposition prop:inf-beyond (Somme parziali senza limite)
Supponiamo che per ogni numero $M$ esista un $N$ tale che $S_n > M$ per ogni $n \ge N$. Allora la serie è divergente.
:::

::: proof
Sia $S$ un numero qualsiasi e prendiamo $M = S + 1$. Esiste un $N$ tale che $S_n > S + 1$ per ogni $n \ge N$. Quindi, con la tolleranza $\varepsilon = 1$, le somme parziali da $N$ in poi si trovano fuori dalla fascia intorno a $S$. Nessuna somma parziale da $N$ in poi vi appartiene, quindi $S$ non è la somma della serie. Questo vale per ogni numero $S$, quindi la serie non ha somma.
:::

Se le somme parziali scendono sotto ogni numero allo stesso modo, la serie è anche in questo caso divergente. La dimostrazione è la stessa, con $M = S - 1$.

::: example ex:inf-arith (Serie aritmetiche)
Sia $a_1, a_2, \dots$ una progressione aritmetica con ragione $d > 0$. Per la @prop:ari-unbounded, esiste un $K$ tale che $a_k > 1$ per ogni $k \ge K$. Quindi per $n \ge K$ la somma parziale $S_n$ è maggiore o uguale a $S_{K-1} + (n - K + 1)$, che cresce oltre ogni numero. Per la @prop:inf-beyond, la serie è divergente. Per esempio, le somme parziali di $3 + 7 + 11 + \dots$ sono $S_n = n(2n + 1)$ per il @thm:gau-sum. Se $d < 0$, le somme parziali scendono sotto ogni numero. Se $d = 0$, allora $S_n = n a_1$. Quindi l'unica serie aritmetica con somma è $0 + 0 + 0 + \dots$
:::

## La serie armonica

La serie
$$ 1 + \frac12 + \frac13 + \frac14 + \dots = \sum_{k=1}^{\infty} \frac1k $$
è la serie armonica. I suoi termini diventano piccoli e le sue somme parziali $H_n$ crescono lentamente.

| $n$ | 1 | 2 | 4 | 8 | 10 | 100 | 1000 | $10^6$ |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| $H_n$ | $1$ | $1.5$ | $2.083$ | $2.718$ | $2.929$ | $5.187$ | $7.485$ | $14.393$ |

La tabella sembra dire che le somme parziali si stabilizzano. Da $n = 1000$ a $n = 1\,000\,000$ crescono di meno di 7. Ma superano ogni numero, come dimostrò Nicole Oresme intorno al 1350 [@mazet2003, pagine 70-71]. La sua idea è raccogliere i termini in gruppi, ciascuno con somma maggiore o uguale a $\frac12$, come nella @fig:inf-oresme:
$$ 1 + \frac12 + \underbrace{\frac13 + \frac14}_{\ge\, 2 \cdot \frac14} + \underbrace{\frac15 + \frac16 + \frac17 + \frac18}_{\ge\, 4 \cdot \frac18} + \underbrace{\frac19 + \dots + \frac1{16}}_{\ge\, 8 \cdot \frac1{16}} + \dots $$

::: figure fig:inf-oresme {fig=s20-inf-oresme width=0.8}
I termini $\frac1k$ per $k = 1, \dots, 16$ come barre. I gruppi di barre da $2^{m} + 1$ a $2^{m+1}$ hanno colori alternati. La linea tratteggiata in ogni gruppo si trova all'altezza dell'ultima barra del gruppo. Ogni barra del gruppo raggiunge questa linea, quindi il gruppo aggiunge $\frac12$ o più.
:::

::: theorem thm:inf-oresme (Il raggruppamento di Oresme)
Per ogni numero intero $m \ge 0$,
$$ H_{2^m} = 1 + \frac12 + \dots + \frac1{2^m} \ge 1 + \frac m2. $$
:::

::: proof
Usiamo l'induzione su $m$. Passo base: per $m = 0$, $H_1 = 1 = 1 + \frac02$.

Passo induttivo. Supponiamo $H_{2^m} \ge 1 + \frac m2$ per un certo $m \ge 0$. La somma parziale $H_{2^{m+1}}$ aggiunge a $H_{2^m}$ i termini da $\frac1{2^m + 1}$ a $\frac1{2^{m+1}}$. Questi termini sono $2^{m+1} - 2^m = 2^m$, e ciascuno è maggiore o uguale all'ultimo, $\frac1{2^{m+1}}$. Quindi aggiungono un numero maggiore o uguale a $2^m \cdot \frac1{2^{m+1}} = \frac12$, e
$$ H_{2^{m+1}} \ge 1 + \frac m2 + \frac12 = 1 + \frac{m + 1}2. $$
Per induzione, la disuguaglianza vale per ogni $m \ge 0$.
:::

::: theorem thm:inf-harmonic (La serie armonica diverge)
La serie armonica $1 + \frac12 + \frac13 + \dots$ è divergente.
:::

::: proof
I termini sono positivi, quindi le somme parziali crescono: $H_{n+1} = H_n + \frac1{n+1} > H_n$. Sia $M$ un numero, e scegliamo un numero intero $m > 2M$. Allora $H_{2^m} \ge 1 + \frac m2 > M$ per il @thm:inf-oresme. Per ogni $n \ge 2^m$, $H_n \ge H_{2^m} > M$. Per la @prop:inf-beyond, la serie è divergente.
:::

## Quanto è lenta la crescita della serie armonica

Il teorema dice che $H_n \ge 10$ da $n = 2^{18} = 262\,144$ in poi, poiché $1 + \frac{18}{2} = 10$. In realtà $H_n$ supera 10 per la prima volta per $n =  12\,367$. Per superare 100 servono più di $10^{43}$ termini. Un raggruppamento fatto al contrario dà un limite superiore: $H_{2^m} \le 1 + m$ (@exr:inf-upper). Quindi $H_{2^m}$ sta tra $1 + \frac m2$ e $1 + m$, e le somme parziali crescono come l'esponente $m$, non come $2^m$.

Si può essere più precisi. In un articolo scritto nel 1734 Eulero dimostrò che la differenza $H_n - \ln n$ si stabilizza vicino a una costante, e la calcolò con cinque cifre decimali [@euler1740]. Oggi scriviamo
$$ H_n \approx \ln n + 0.5772. $$

| $n$ | 10 | 100 | 1000 | $10^6$ |
|:-:|:-:|:-:|:-:|:-:|
| $H_n - \ln n$ | $0.6264$ | $0.5822$ | $0.5777$ | $0.5772$ |

La @fig:inf-harmonic-log confronta le somme parziali con la curva $y = \ln x + 0.5772$.

::: figure fig:inf-harmonic-log {fig=s20-inf-harmonic-log width=0.65}
Le somme parziali $H_n$ della serie armonica per $n = 1, \dots, 40$, come punti, e la curva $y = \ln x + 0.5772$. I punti salgono lentamente ma senza mai fermarsi, e si avvicinano alla curva.
:::

Non dimostriamo qui questo fatto. Il logaritmo cresce oltre ogni numero, ma lentamente: $\ln n > 100$ richiede $n > e^{100}$. La serie armonica ci avverte che una tabella di somme parziali non può dire se una serie ha una somma.

::: check chk:inf-without-bound
1. Scrivi le somme parziali di $2 + 2 + 2 + \dots$. Spiega con la @prop:inf-beyond perché la serie non ha somma.
2. Trova una formula per le somme parziali di $5 + 8 + 11 + \dots$. Da quale $n$ in poi sono maggiori di 1000?
3. Usa il @thm:inf-oresme per dare un numero intero $n$ con $H_n > 6$.
4. Ana dice: «I termini della serie armonica tendono a 0, quindi la serie ha una somma.» Ha ragione? Spiega perché.
:::
