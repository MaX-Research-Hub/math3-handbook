---
title: "La moneta è equilibrata?"
source: content/S21-counting-and-probability/12-binomial-distribution/05-bdi-decide.md
source_hash: "cd0b7ed4"
translator: agent
reviewed_by: ""
---

Un amico ti mostra una moneta e la lancia 20 volte. Esce testa 16 volte. La moneta è equilibrata? Una moneta equilibrata può mostrare 16 teste in 20 lanci, e una moneta non equilibrata può mostrarne 10. Quindi nessun risultato dà una certezza. Ma la distribuzione binomiale ci dice quanto è sorprendente un risultato, se la moneta è equilibrata. In questa sezione diamo un primo sguardo a questo tipo di ragionamento. S22 lo rende preciso.

## Quanto è sorprendente un risultato

Supponiamo che la moneta sia equilibrata. Allora il numero $X$ di teste in 20 lanci ha distribuzione $\operatorname{Bin}(20, \frac{1}{2})$, con media 10 e deviazione standard $\sqrt{5} \approx 2.24$. Il risultato 16 supera di 6 la media. Non chiediamo la probabilità di esattamente 16 teste, perché ogni singolo valore è improbabile. Chiediamo la probabilità di un risultato distante dalla media almeno quanto 16:
$$ P(X \ge 16) = \frac{\binom{20}{16} + \binom{20}{17} + \binom{20}{18} + \binom{20}{19} + \binom{20}{20}}{2^{20}} = \frac{4845 + 1140 + 190 + 20 + 1}{1\,048\,576} = \frac{6196}{1\,048\,576} \approx 0.0059. $$
Una moneta che favorisce croce è altrettanto sospetta di una che favorisce testa. Per la simmetria della @sec:bdi-shape, anche $P(X \le 4)$ è circa 0.0059. Quindi una moneta equilibrata dà un risultato distante da 10 almeno quanto 16 con probabilità di circa 0.012, cioè circa una volta ogni 85 serie di 20 lanci. La @fig:bdi-tail mostra questi risultati.

::: figure fig:bdi-tail {fig=s21-bdi-tail width=0.85}
La distribuzione $\operatorname{Bin}(20, \frac{1}{2})$ del numero di teste in 20 lanci di una moneta equilibrata. Le barre scure sono i risultati che distano almeno 6 dalla media 10: da 0 a 4 teste e da 16 a 20 teste. Insieme hanno probabilità di circa 0.012.
:::

Ora ci sono due modi per spiegare le 16 teste. O la moneta è equilibrata ed è successo qualcosa di raro, oppure la moneta non è equilibrata. Una probabilità di 0.012 è piccola, quindi la maggior parte delle persone dubita che la moneta sia equilibrata. Confronta con un risultato di 13 teste. Allora $P(X \ge 13) \approx 0.13$, e con l'altro lato circa 0.26. Con una moneta equilibrata un risultato di questo tipo si presenta circa una volta ogni quattro serie, quindi non dà un buon motivo per dubitare.

::: example ex:bdi-die (Un dado che ama il sei)
Un giocatore lancia un dado 30 volte e ottiene 10 sei. Se il dado è equilibrato, il numero di sei ha distribuzione $\operatorname{Bin}(30, \frac{1}{6})$, con media 5 e deviazione standard $\sqrt{30 \cdot \frac{1}{6} \cdot \frac{5}{6}} \approx 2.04$. Sommando la formula si ottiene $P(X \ge 10) \approx 0.020$. Quindi un dado equilibrato dà 10 o più sei circa una volta ogni 50 serie. Questo dà un motivo per dubitare del dado. Qui contiamo solo i risultati con troppi sei, perché il giocatore dice che il dado ama il sei.
:::

::: example ex:bdi-arbuthnot (Maschi e femmine a Londra)
Nel 1710 John Arbuthnot esaminò i registri delle nascite a Londra per gli 82 anni dal 1629 al 1710. In ogni anno nacquero più maschi che femmine [@arbuthnot1710]. Supponiamo che ogni anno ci siano più maschi con probabilità $\frac{1}{2}$, in modo indipendente. Allora il numero di anni con più maschi ha distribuzione $\operatorname{Bin}(82, \frac{1}{2})$, e 82 anni di questo tipo hanno probabilità
$$ \left(\frac{1}{2}\right)^{82} \approx 2 \cdot 10^{-25}. $$
Arbuthnot concluse che il caso non può spiegare i registri. Questo ragionamento è forse il primo test di significatività [@oconnor2005ar].
:::

## Che cosa dice la probabilità

Il numero 0.012 per la moneta è una [[conditional-probability-school|probabilità condizionata]], nel linguaggio del Capitolo 8. È la probabilità di un risultato così distante dalla media, dato che la moneta è equilibrata. Non è la probabilità che la moneta sia equilibrata, dato il risultato. Per trovare questa seconda probabilità, ti serve il teorema di Bayes del Capitolo 10 e una probabilità a priori che la moneta sia equilibrata.

S22 trasforma questo ragionamento in un test con una regola fissata in anticipo. Una regola comune è dubitare dell'affermazione quando la probabilità è minore di 0.05. S22 misura anche il rischio di una decisione sbagliata, nei due sensi.

::: pitfall pit:bdi-proof (Una probabilità grande non è una prova)
Se 20 lanci danno 11 teste, il risultato è vicino alla media e non dà motivo di dubitare della moneta. Ma non dimostra che la moneta sia equilibrata. Una moneta con $p = 0.55$ dà 10, 11 o 12 teste con frequenza simile a una moneta equilibrata. Pochi lanci non possono distinguere queste monete. Per vedere una piccola differenza da $\frac{1}{2}$ servono molti lanci, come mostra la deviazione standard $\sqrt{\frac{p(1 - p)}{n}}$ della @sec:bdi-mean.
:::

::: check chk:bdi-decide
1. Una moneta dà 15 teste in 20 lanci. Usa $P(X \ge 15) \approx 0.021$ per trovare la probabilità di un risultato distante da 10 almeno altrettanto, nei due sensi, per una moneta equilibrata. Dubiti della moneta?
2. Una moneta dà 7 teste in 10 lanci. Trova $P(X \ge 7)$ per una moneta equilibrata. Dubiti della moneta?
3. Spiega con parole tue perché calcoliamo $P(X \ge 16)$ e non $P(X = 16)$.
4. Una macchina produce bulloni, e il 5% è difettoso. In un campione di 20 bulloni, 4 sono difettosi. Trova la probabilità di almeno 4 bulloni difettosi, se la macchina funziona come dichiarato.
:::
