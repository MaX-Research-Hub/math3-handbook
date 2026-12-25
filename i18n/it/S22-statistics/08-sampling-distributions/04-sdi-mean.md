---
title: "La dispersione della media campionaria"
source: content/S22-statistics/08-sampling-distributions/04-sdi-mean.md
source_hash: "4b0767fc"
translator: agent
reviewed_by: ""
---

Una proporzione campionaria è la media di zeri e uni. Molte domande riguardano altri numeri: altezze, masse, tempi, voti. Per questi numeri usiamo la media campionaria $\bar{x}$. In questa sezione troviamo il centro e la dispersione della sua distribuzione campionaria, con lo stesso metodo della Sezione 3.

## Un'estrazione da una popolazione

Supponiamo che una popolazione abbia $N$ elementi con valori $v_1, v_2, \ldots, v_N$. Come nel Capitolo 3, la sua media è $\mu = \frac{v_1 + \cdots + v_N}{N}$ e la sua deviazione standard $\sigma$ è la radice quadrata di $\frac{(v_1 - \mu)^2 + \cdots + (v_N - \mu)^2}{N}$.

::: proposition prop:sdi-one-draw (Un'estrazione)
Sia $X$ il valore di un elemento estratto a caso dalla popolazione, dove ogni elemento ha probabilità $\frac{1}{N}$. Allora $E(X) = \mu$ e $\operatorname{Var}(X) = \sigma^2$.
:::

::: proof
$X$ assume il valore $v_k$ nell'evento «il elemento $k$ viene estratto», che ha probabilità $\frac1N$. Quindi $E(X) = \frac{v_1}{N} + \cdots + \frac{v_N}{N} = \mu$. Allo stesso modo $\operatorname{Var}(X) = E\big((X - \mu)^2\big) = \frac{(v_1 - \mu)^2}{N} + \cdots + \frac{(v_N - \mu)^2}{N} = \sigma^2$.
:::

Quindi la media e la deviazione standard della popolazione del Capitolo 3 sono il valore atteso e la deviazione standard di un'estrazione casuale. Qui usiamo il divisore $N$, perché conosciamo l'intera popolazione.

## Un campione di $n$ estrazioni

::: theorem thm:sdi-mean (Il centro e la dispersione di una media campionaria)
Sia $\bar{x}$ la media di un campione casuale di dimensione $n$, estratto con reinserimento da una popolazione di media $\mu$ e deviazione standard $\sigma$. Allora
$$ E(\bar{x}) = \mu \quad \text{e} \quad \operatorname{SE}(\bar{x}) = \frac{\sigma}{\sqrt{n}} . $$
:::

::: proof
Sia $X_i$ il valore dell'estrazione numero $i$. Le estrazioni sono indipendenti, quindi $X_1, \ldots, X_n$ sono indipendenti, e per la @prop:sdi-one-draw ciascuna ha $E(X_i) = \mu$ e $\operatorname{Var}(X_i) = \sigma^2$. Allora $\bar{x} = \frac{1}{n}(X_1 + \cdots + X_n)$. Per la linearità del valore atteso, $E(\bar{x}) = \frac{n\mu}{n} = \mu$. Per il @thm:sdi-variance-sum e $\operatorname{Var}(cX) = c^2\operatorname{Var}(X)$,
$$ \operatorname{Var}(\bar{x}) = \frac{1}{n^2}(\sigma^2 + \cdots + \sigma^2) = \frac{n\sigma^2}{n^2} = \frac{\sigma^2}{n} . $$
L'errore standard è la radice quadrata, $\frac{\sigma}{\sqrt{n}}$.
:::

Per i valori 0 e 1 con proporzione $p$ di uni, $\mu = p$ e $\sigma^2 = p(1 - p)^2 + (1 - p)p^2 = p(1 - p)$. Quindi il @thm:sdi-proportion è il caso particolare del @thm:sdi-mean per zeri e uni. La legge della radice quadrata vale anche per le medie: un campione quattro volte più grande dà la metà dell'errore standard.

::: example ex:sdi-die (La media di 25 lanci)
Un lancio di un dado equilibrato è un'estrazione dalla popolazione $1, 2, 3, 4, 5, 6$. Qui $\mu = 3.5$ e $\sigma^2 = \frac{(2.5^2 + 1.5^2 + 0.5^2) \cdot 2}{6} = \frac{35}{12} \approx 2.917$, quindi $\sigma \approx 1.708$. La media di 25 lanci ha valore atteso 3.5 e $\operatorname{SE}(\bar{x}) = \frac{1.708}{5} \approx 0.342$. Quindi la media di 25 lanci è di solito compresa tra circa 3.2 e 3.8, anche se un singolo lancio è spesso 1 o 6.
:::

La @fig:sdi-dice mostra le distribuzioni esatte, trovate sommando le probabilità di tutte le somme. Per $n = 2$ ci sono 36 coppie equiprobabili, e la media $\frac{7}{2}$ si ottiene da 6 di queste. La distribuzione uniforme di un lancio diventa un triangolo per due lanci, e quasi una campana per cinque lanci. La dispersione diminuisce come $\frac{1.708}{\sqrt{n}}$.

::: figure fig:sdi-dice {fig=s22-sdi-dice width=1}
La distribuzione campionaria esatta della media di $n$ lanci di un dado equilibrato: (a) $n = 1$, (b) $n = 2$, (c) $n = 5$. Tutte e tre hanno centro 3.5. Le deviazioni standard sono circa 1.71, 1.21 e 0.76.
:::

## Quando non conosciamo $\sigma$

La formula $\frac{\sigma}{\sqrt{n}}$ richiede la deviazione standard della popolazione, che è un parametro. In pratica mettiamo al suo posto la deviazione standard campionaria $s$ e usiamo $\frac{s}{\sqrt{n}}$. Per campioni grandi $s$ è vicina a $\sigma$. Il Capitolo 9 mostra quale correzione serve per i campioni piccoli.

::: example ex:sdi-heights-se (Di nuovo le altezze)
Nell'@ex:sdi-heights, un campione di 40 studenti aveva $\bar{x} = 163.2$ cm e $s = 8.1$ cm. L'errore standard di $\bar{x}$ è circa $\frac{8.1}{\sqrt{40}} \approx 1.28$ cm. Quindi l'altezza media di tutti i 1200 studenti è probabilmente entro pochi centimetri da 163.2 cm, mentre i singoli studenti si scostano dalla media di circa 8 cm.
:::

## Estrazione senza reinserimento

Le indagini reali non intervistano due volte la stessa persona. Allora le estrazioni non sono esattamente indipendenti. In una scuola di 2000 studenti con 800 pendolari, il primo studente estratto è un pendolare con probabilità $\frac{800}{2000} = 0.4$. Se il primo è un pendolare, il secondo è un pendolare con probabilità $\frac{799}{1999} \approx 0.3997$, che è quasi uguale. Quando il campione è una piccola parte della popolazione, le estrazioni sono quasi indipendenti e le formule di questo capitolo sono vicine alla verità. Senza reinserimento l'errore standard effettivo è un po' più piccolo, perché nessun elemento può comparire due volte.

::: pitfall
Non confondere $\sigma$ con $\frac{\sigma}{\sqrt{n}}$. La deviazione standard $\sigma$ descrive quanto i singoli elementi della popolazione differiscono tra loro. L'errore standard $\frac{\sigma}{\sqrt{n}}$ descrive quanto differiscono le medie dei campioni. Un campione più grande rende l'errore standard più piccolo, ma non cambia $\sigma$.
:::

::: check chk:sdi-mean
1. Le masse delle mele di un'azienda agricola hanno $\mu = 150$ g e $\sigma = 20$ g. Trova il valore atteso e l'errore standard della massa media di 16 mele estratte a caso.
2. Quanto deve essere grande il campione nella domanda 1 perché l'errore standard sia 2 g?
3. Una popolazione è $0, 0, 1, 1$, con valori 0 e 1 per i elementi. Trova $\mu$ e $\sigma$, e l'errore standard della media di 2 estrazioni con reinserimento.
:::
