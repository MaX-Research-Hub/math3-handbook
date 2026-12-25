---
title: "Media o mediana?"
source: content/S22-statistics/02-distributions/05-dst-centre.md
source_hash: "10a39361"
translator: agent
reviewed_by: ""
---

Le rilevazioni dell'ozono a New York nel 1973 hanno media 42.1 ppb e [[data-median|mediana]] 31.5 ppb [@chambers1983]. Tutti e due i numeri vogliono descrivere il centro, ma il primo supera il secondo di un terzo. Quale dovrebbe riportare una relazione? La risposta dipende dalla forma della distribuzione e dalla domanda a cui il numero deve rispondere. In questa sezione vediamo quale dei due numeri funziona meglio in quali casi.

## Che cosa rende minimo la mediana

La media è il punto di equilibrio. Anche la mediana ha una sua proprietà: è il numero più vicino ai dati, in termini di somma delle distanze.

::: proposition prop:dst-median-min (La mediana rende minima la somma delle distanze)
Sia $x_1 \leq x_2 \leq \cdots \leq x_n$ una lista in ordine, e sia
$$ S(c) = \sum_{i=1}^{n} |x_i - c| $$
per ogni numero $c$. Se $n$ è dispari, $S(c)$ è minimo esattamente nella mediana $c = x_{(n+1)/2}$. Se $n$ è pari, $S(c)$ è minimo esattamente per i numeri $c$ da $x_{n/2}$ a $x_{n/2+1}$, e la mediana è uno di questi.
:::

::: proof
Consideriamo prima due numeri $a \leq b$ e un qualsiasi $c$. Se $a \leq c \leq b$, allora $|a - c| + |b - c| = (c - a) + (b - c) = b - a$. Se $c < a$, allora $|a - c| + |b - c| = (b - a) + 2(a - c) > b - a$. Se $c > b$, allora nello stesso modo la somma è $(b - a) + 2(c - b) > b - a$. Quindi la somma delle due distanze è almeno $b - a$, con uguaglianza esattamente quando $c$ è compreso tra $a$ e $b$.

Ora accoppia i valori dall'esterno verso l'interno: $x_1$ con $x_n$, $x_2$ con $x_{n-1}$, e così via. Se $n$ è pari, ci sono $\frac{n}{2}$ coppie, e per il primo passo
$$ S(c) \geq (x_n - x_1) + (x_{n-1} - x_2) + \cdots + (x_{n/2+1} - x_{n/2}) . $$
Il secondo membro non dipende da $c$. L'uguaglianza vale esattamente quando $c$ appartiene a ogni intervallo da $x_i$ a $x_{n+1-i}$. Questi intervalli sono contenuti uno nell'altro, quindi significa che $c$ appartiene al più interno, da $x_{n/2}$ a $x_{n/2+1}$. La mediana, cioè la media di questi due valori, vi appartiene.

Se $n$ è dispari, il valore centrale $m = x_{(n+1)/2}$ resta senza compagno. Allora $S(c)$ è la somma sulle $\frac{n-1}{2}$ coppie più $|m - c|$. La somma sulle coppie è minima per ogni $c$ nell'intervallo più interno, che contiene $m$, e $|m - c| \geq 0$ è minimo solo per $c = m$. Quindi $S(c)$ è minimo esattamente per $c = m$.
:::

La @fig:dst-absdev mostra $S(c)$ per la lista 1, 2, 4, 7, 11. Il grafico è formato da tratti rettilinei con punti angolosi nei dati. Il suo punto più basso è nella mediana 4, con $S(4) = 15$. Alla media 5 la somma è 16. Il Capitolo 3 mostra che la media rende minima una somma diversa: la somma dei quadrati degli scarti.

::: figure fig:dst-absdev {fig=s22-dst-absdev width=0.85}
La somma $S(c)$ delle distanze dalla lista 1, 2, 4, 7, 11 al numero $c$. È minima nella mediana 4.
:::

## Quanto tira una coda lunga

Le due proprietà spiegano come i due numeri reagiscono ai valori lontani. Sposta il valore massimo di una lista molto a destra. Per la @prop:mid-outlier di S13, la mediana non si muove, e la media si sposta di $\frac{d}{n}$ quando il valore si sposta di $d$. Lo stesso vale per la media quando si sposta un qualsiasi valore.

::: proposition prop:dst-move-one (Spostare un valore)
Se un valore di una lista di $n$ valori aumenta di $d$ e gli altri valori restano invariati, la media aumenta di $\frac{d}{n}$.
:::

::: proof
La somma dei valori aumenta di $d$, e il numero di valori resta $n$. Quindi la media, cioè la somma divisa per $n$, aumenta di $\frac{d}{n}$.
:::

Quindi un singolo valore può spostare la media quanto si vuole, se va abbastanza lontano. La mediana di una lista di $n \geq 3$ valori non può essere spostata oltre i suoi vicini da un solo valore. Diamo un nome a questa proprietà.

::: definition def:dst-resistant (Statistica robusta)
Una statistica è **robusta** quando pochi valori estremi dei dati non possono cambiarla molto, per quanto siano lontani dal resto.
:::

La mediana e i quartili sono robusti. La media non lo è. In una distribuzione asimmetrica a destra, la coda lunga attira la media verso di essa, e la media è di solito maggiore della mediana. La @fig:dst-skew lo mostra per l'ozono. In una distribuzione asimmetrica a sinistra, la media è di solito minore della mediana. In una distribuzione simmetrica media e mediana sono uguali (@prop:mid-symmetric).

::: figure fig:dst-skew {fig=s22-dst-skew width=1}
Le rilevazioni dell'ozono di 116 giorni a New York nel 1973 su scala di densità [@chambers1983]. La distribuzione è asimmetrica a destra, e la media si trova a destra della mediana.
:::

::: pitfall pit:dst-skew-rule (La regola dell'asimmetria non è un teorema)
«Asimmetrica a destra, quindi la media è maggiore della mediana» è una regola che di solito vale, non un teorema. Considera la lista 0, 0, 0, 0, 1, 1, 1, 1, 1, 3. La sua coda lunga è a destra, in 3. Ma la sua mediana è 1 e la sua media è 0.8. La regola fallisce più spesso per i conteggi con pochi valori, dove molti valori sono uguali alla mediana [@vonhippel2005].
:::

## Quale numero riportare

Scegli il numero che risponde alla domanda. La mediana risponde alla domanda «qual è un valore tipico?» per una lista asimmetrica. Metà dei valori è minore o uguale alla mediana e metà è maggiore o uguale, qualunque cosa faccia la coda. Ecco perché le relazioni sui redditi e sui prezzi delle case riportano la mediana. La media risponde a domande sui totali, perché il totale della lista è $n \bar{x}$. Una città che deve pagare l'acqua di tutte le sue abitazioni ha bisogno del consumo medio, non del consumo mediano. Quando i due numeri differiscono molto, riporta entrambi e, se puoi, riporta anche l'istogramma.

::: check chk:dst-centre
1. Per la lista 2, 3, 3, 8, 20, calcola $S(c)$ per $c = 3$ e per $c = 7.2$, la media.
2. Una lista di 50 valori ha media 12. Il valore massimo, 40, era un errore e dovrebbe essere 90. Qual è la media corretta?
3. Un'azienda ha 9 lavoratori che guadagnano 2000 al mese e un proprietario che ne guadagna 20 000. Calcola la media e la mediana, e indica quale delle due descrive lo stipendio di una persona tipica dell'azienda.
:::
