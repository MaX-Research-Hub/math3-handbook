---
title: Distribuzioni condizionate e valore atteso condizionato
source: content/P1-probability/08-conditional-expectation/index.md
source_hash: "c257e83c"
translator: agent
reviewed_by: ""
---

Lancia un dado equilibrato, poi lancia una moneta equilibrata tante volte quante sono i punti del dado. Sia $N$ il numero sul dado e $H$ il numero di teste. Quante teste ottieni in media? Puoi trovare prima la distribuzione $\mathbb{P}(H = h) = \frac16 \sum_{n=1}^{6} \binom{n}{h} 2^{-n}$ e poi calcolare $\sum_h h \, \mathbb{P}(H = h)$: una pagina di frazioni.

C'è un modo più breve. Supponi di conoscere già il dado. Se mostra $n$, allora lanci $n$ volte e il numero medio di teste è $\frac{n}{2}$. Così la media è $\frac12$ nel gruppo di giochi in cui il dado mostra 1, è 1 nel gruppo in cui il dado mostra 2, e così via fino a 3. Ogni gruppo ha peso $\frac16$, quindi la media di tutti i giochi è la media delle medie dei gruppi:
$$ \mathbb{E}[H] = \frac16 \Big( \frac12 + 1 + \frac32 + 2 + \frac52 + 3 \Big) = \frac{21}{12} = \frac74 . $$
La @fig:ce-tower mostra i due passaggi. Prima facciamo la media all'interno di ogni gruppo, poi facciamo la media delle medie dei gruppi.

::: figure fig:ce-tower {fig=p1-tower width=1}
Media in due passaggi. (a) Per ogni faccia $n$ del dado, la distribuzione del numero di teste in $n$ lanci, con la sua media $\frac{n}{2}$ indicata da un triangolo. (b) Le sei medie dei gruppi, ognuna con peso $\frac16$. La loro media è $\frac74$, il numero medio di teste.
:::

La media del gruppo $\frac{n}{2}$ è il valore atteso condizionato di $H$ dato $N = n$. È una funzione di $n$. Quando sostituiamo la variabile $N$ al posto di $n$, otteniamo la variabile aleatoria $\frac{N}{2}$, il valore atteso condizionato di $H$ dato $N$. Il calcolo qui sopra dice che la media di questa variabile aleatoria è la media di $H$. Questa è la regola della torre, ed è lo strumento più usato di questo capitolo.

Le Sezioni 1 e 2 definiscono la distribuzione di $Y$ dato $X = x$, per una $X$ discreta e per una coppia con densità. La Sezione 3 trasforma $\mathbb{E}[Y \mid X = x]$ nella variabile aleatoria $\mathbb{E}[Y \mid X]$ e dimostra la regola della torre. La Sezione 4 scompone una varianza nella dispersione interna ai gruppi e tra i gruppi. La Sezione 5 mostra che $\mathbb{E}[Y \mid X]$ è la migliore previsione di $Y$ a partire da $X$, una proiezione ortogonale. La Sezione 6 dà la definizione generale e spiega perché condizionare a un evento di probabilità 0 richiede attenzione. La Sezione 7 applica tutto questo a somme con un numero casuale di termini, come $H$ qui sopra.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare una funzione di massa condizionata a partire da una tabella, e una densità condizionata a partire da una densità congiunta, e usarle nella probabilità totale e nel teorema di Bayes;
- calcolare $\mathbb{E}[Y \mid X = x]$ come funzione di $x$, e spiegare perché $\mathbb{E}[Y \mid X]$ è una variabile aleatoria;
- dimostrare e usare la regola della torre $\mathbb{E}[\mathbb{E}[Y \mid X]] = \mathbb{E}[Y]$, e risolvere problemi condizionando al primo passo;
- scomporre una varianza con la formula della varianza condizionata $\operatorname{Var}(Y) = \mathbb{E}[\operatorname{Var}(Y \mid X)] + \operatorname{Var}(\mathbb{E}[Y \mid X])$;
- spiegare perché $\mathbb{E}[Y \mid X]$ è il miglior predittore di $Y$ in media quadratica, e disegnarlo come proiezione;
- enunciare la definizione generale di valore atteso condizionato, e spiegare il paradosso di Borel e Kolmogorov;
- calcolare la media e la varianza di una somma con un numero casuale di termini con l'identità di Wald.

## Prerequisiti

Dal Capitolo 2 servono la probabilità condizionata, la formula della probabilità totale e il teorema di Bayes (@def:conditional-probability, @thm:total-probability, @thm:bayes). Dai Capitoli 3 e 4 servono le funzioni di massa, le densità, i valori attesi, la legge dello statistico inconsapevole e la varianza (@def:pmf, @def:density, @def:expectation-discrete, @def:expectation-density, @thm:lotus, @def:variance). Gli esempi usano la legge di Poisson del Capitolo 5 e le leggi esponenziale e normale del Capitolo 6 (@def:poisson, @def:exponential-law, @def:normal-law). Dal Capitolo 7 servono le funzioni di massa congiunte e le densità congiunte, le marginali, l'indipendenza tra variabili aleatorie, la covarianza e la legge normale bivariata (@def:joint-density, @def:marginal, @def:independent-random-variables, @def:covariance, @def:bivariate-normal). La Sezione 5 usa i prodotti scalari e le proiezioni ortogonali di A1, Capitolo 10 (@def:inner-product-space, @def:orthogonal-projection, @thm:best-approximation), ma spiega tutto quello che serve.
