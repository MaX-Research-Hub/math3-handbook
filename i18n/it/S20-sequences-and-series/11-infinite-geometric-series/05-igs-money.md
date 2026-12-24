---
title: "Pagamenti per sempre"
source: content/S20-sequences-and-series/11-infinite-geometric-series/05-igs-money.md
source_hash: "a679e206"
translator: agent
reviewed_by: ""
---

Nel Capitolo 5 abbiamo trovato il valore attuale di $n$ pagamenti uguali (@thm:gsm-present). Ora i pagamenti non finiscono mai.

## Il valore attuale di una rendita perpetua

::: definition def:igs-perpetuity (Rendita perpetua)
Una **rendita perpetua** è un pagamento $P$ alla fine di ogni periodo, per sempre.
:::

::: theorem thm:igs-perpetuity (Il valore di una rendita perpetua)
Al tasso $i > 0$ per un periodo, una rendita perpetua di $P$ a ogni periodo ha valore attuale $\frac{P}{i}$.
:::

::: proof
Il pagamento alla fine del periodo $k$ ha valore attuale $P(1 + i)^{-k}$ (@def:gsm-present-value). I valori attuali formano una serie geometrica con primo termine $\frac{P}{1 + i}$ e ragione $\frac{1}{1 + i}$, che sta tra 0 e 1. Per il @thm:igs-sum la somma è
$$ \frac{P/(1 + i)}{1 - \frac{1}{1 + i}} = \frac{P/(1 + i)}{i/(1 + i)} = \frac{P}{i}. $$
:::

Il valore attuale dei primi $n$ pagamenti è $\frac{P}{i}\left(1 - (1 + i)^{-n}\right)$ (@thm:gsm-present). È minore di $\frac{P}{i}$ e gli si avvicina quanto si vuole. I pagamenti lontani aggiungono quasi niente, perché i loro valori attuali sono piccolissimi (@fig:igs-perpetuity).

::: figure fig:igs-perpetuity {fig=s20-igs-perpetuity width=0.95}
Una rendita perpetua di 100 all'anno al 5%. (a) I valori attuali dei pagamenti degli anni da 1 a 40, come barre; ogni anno si moltiplicano per $\frac{1}{1.05}$. (b) Le somme delle barre: dopo 40 anni raggiungono circa 1716, e si avvicinano alla linea tratteggiata a 2000.
:::

C'è un secondo modo di vedere $\frac{P}{i}$. Metti $\frac{P}{i}$ in un fondo al tasso $i$. Dopo un periodo l'interesse è $\frac{P}{i} \cdot i = P$. Prelevalo, e il fondo contiene di nuovo $\frac{P}{i}$. Quindi il fondo paga $P$ ogni periodo per sempre e non si esaurisce mai.

::: example ex:igs-prize (Un premio per sempre)
Una scuola vuole un premio di 600 ogni anno per sempre. Al 4% all'anno la scuola ha bisogno di un fondo di $\frac{600}{0.04} = 15\,000$. Per un premio di soli 30 anni servirebbero $600 \cdot \frac{1 - 1.04^{-30}}{0.04} \approx 10\,375$, circa due terzi.
:::

Se a ogni periodo i pagamenti si moltiplicano per $1 + g$, la ragione della serie è $\frac{1 + g}{1 + i}$. Per $g < i$ questa ragione è minore di 1, e il @thm:igs-sum dà il valore attuale $\frac{P}{i - g}$ (@exr:igs-growing). Per $g \ge i$ la ragione è maggiore o uguale a 1 e la serie non ha somma.

## Obbligazioni senza data di scadenza

Uno Stato può chiedere un prestito con un'obbligazione. Chi la compra paga subito, e lo Stato paga un interesse fisso ogni anno. La maggior parte delle obbligazioni ha una data in cui il governo rimborsa il prestito, ma alcune non ce l'hanno. In Gran Bretagna queste obbligazioni senza scadenza si chiamavano *consol*. Il *Consolidated Loan* al 4% fu emesso per la prima volta nel 1927, in parte per rimborsare le obbligazioni della Prima guerra mondiale. Nel 2014 era una delle otto obbligazioni governative senza scadenza ancora in circolazione, e le più antiche risalivano a obbligazioni emesse per la prima volta nel 1752 [@hmtreasury2014]. Il governo ha rimborsato il prestito al 4% nel 2015 [@hmtreasury2014], e le ultime obbligazioni senza scadenza il 5 luglio 2015 [@dmo2015].

::: example ex:igs-consol (Il prezzo di un'obbligazione senza scadenza)
Un'obbligazione paga 4 ogni anno, per sempre, per ogni 100 di valore nominale. Se altrove si può ottenere il 5% all'anno, l'obbligazione vale $\frac{4}{0.05} = 80$. Se il tasso scende al 3%, vale $\frac{4}{0.03} \approx 133.33$. Quando i tassi salgono, il prezzo dell'obbligazione scende.
:::

Il modello tratta l'obbligazione come una rendita perpetua. Un'obbligazione reale senza scadenza potrebbe essere rimborsata, quindi il suo prezzo dipendeva anche dalla possibilità di un rimborso.

## Il moltiplicatore

Una città spende 100 000 per costruire una strada, e li paga in salari. I lavoratori spendono una parte del loro nuovo reddito nei negozi locali, i negozianti spendono una parte del loro nuovo reddito, e così via. Supponiamo che ogni persona spenda la stessa frazione $c$ del nuovo reddito, con $0 < c < 1$.

::: proposition prop:igs-multiplier (Il moltiplicatore)
Una spesa iniziale $X$ mette in moto giri di spesa, e ogni giro è la frazione $c$ del giro precedente, con $0 < c < 1$. Allora tutti i giri insieme valgono $\frac{X}{1 - c}$. Il numero $k = \frac{1}{1 - c}$ è il moltiplicatore.
:::

::: proof
I giri sono $X, cX, c^2X, \dots$, una serie geometrica con ragione $c$. Per il @thm:igs-sum la somma è $\frac{X}{1 - c}$. La @fig:igs-multiplier mostra i giri per $X = 100\,000$ e $c = 0.8$.
:::

::: figure fig:igs-multiplier {fig=s20-igs-multiplier width=0.9}
I giri di spesa per $X = 100\,000$ e $c = 0.8$, in migliaia. (a) Ogni giro è una barra, 0.8 volte la barra precedente. (b) Le barre impilate una sull'altra. Dopo dieci giri raggiungono circa 446 000, e l'intera pila si avvicina a 500 000.
:::

Per $c = 0.8$ il moltiplicatore è $\frac{1}{0.2} = 5$, e la strada mette in moto una spesa totale di 500 000. Per $c = 0.5$ è solo 2. Nel 1936 Keynes scrisse che il moltiplicatore fu introdotto per la prima volta nella teoria economica da R. F. Kahn [@keynes1936, Capitolo 10], in un articolo del 1931 [@kahn1931]. Nella notazione di Keynes $1 - \frac1k$ è la frazione spesa, che qui è $c$ [@keynes1936, Capitolo 10]. Il modello è semplice: in una città reale le persone risparmiano, pagano le tasse e comprano beni da fuori, quindi ogni giro è più piccolo e i giri richiedono tempo.

## Uno sguardo indietro e uno avanti

Questo è l'ultimo capitolo del libro. La @fig:igs-map mostra come i capitoli si appoggiano l'uno all'altro. I Capitoli da 1 a 3 hanno trovato regole per successioni e somme, dagli schemi alla somma di Gauss. I Capitoli 4 e 5 hanno moltiplicato invece di sommare, per la crescita, i risparmi e i prestiti. I Capitoli da 6 a 9 hanno dato gli strumenti della notazione di sommatoria, della ricorsione e dell'induzione, e li hanno usati per somme di potenze. I Capitoli 10 e 11 hanno lasciato crescere il numero di termini senza fine.

::: figure fig:igs-map {fig=s20-igs-map width=1}
Gli undici capitoli del libro come caselle. Una freccia va da un capitolo a uno successivo che lo usa. I percorsi si incontrano nel Capitolo 11.
:::

Le idee proseguono nei libri successivi. S21, *Calcolo combinatorio e probabilità*, lavora con le probabilità, e le serie geometriche ne trovano già alcune. Due giocatori lanciano una moneta a turno, e vince chi ottiene testa per primo. Il primo giocatore vince al lancio 1, 3, 5, ..., quindi con probabilità $\frac12 + \frac18 + \frac{1}{32} + \dots = \frac{1/2}{3/4} = \frac23$. S23, *Vettori e numeri complessi*, moltiplica una somma per la sua ragione, come nel Capitolo 5, per mostrare che le radici dell'unità hanno somma 0. N1, *Analisi*, studia i limiti di ogni tipo di successione e serie, trova le aree sotto le curve come fece Archimede, e tratta $1 + x + x^2 + \dots = \frac{1}{1 - x}$ come una funzione di $x$.

::: check chk:igs-money
1. Trova il valore attuale di 250 all'anno per sempre al 4% all'anno.
2. Una rendita perpetua al 6% all'anno ha valore attuale 5000. Trova il pagamento annuale.
3. Con $c = 0.75$, trova il moltiplicatore e la spesa totale a partire da una spesa iniziale di 40 000.
:::
