---
title: "Per quanto tempo e quale offerta?"
source: content/S20-sequences-and-series/05-geometric-sums/05-gsm-how-long.md
source_hash: "e3de0a44"
translator: agent
reviewed_by: ""
---

Finora conoscevamo il numero di versamenti e cercavamo l'importo finale o la rata. Spesso la domanda va al contrario. Per quanti mesi devo risparmiare per raggiungere un obiettivo? Quanto tempo serve per rimborsare un debito con la rata che posso permettermi? Allora l'incognita $n$ è un esponente, e ci serve un [[logarithm|logaritmo]].

## Il numero di rate

::: example ex:gsm-months-goal (Mesi per un obiettivo)
Sara risparmia 200 alla fine di ogni mese allo 0.3% al mese. Quando avrà per la prima volta 20 000?

Per il @thm:gsm-annuity dopo $n$ mesi ha $200 \cdot \frac{1.003^n - 1}{0.003}$. Poniamolo uguale a 20 000 e ricaviamo la potenza:
$$ 1.003^n - 1 = \frac{20\,000 \cdot 0.003}{200} = 0.3, \qquad 1.003^n = 1.3. $$
Prendiamo i logaritmi, come in S18 (@thm:xeq-solve): $n = \frac{\log 1.3}{\log 1.003} \approx 87.6$. Dopo 87 mesi ha 19 848.03, dopo 88 mesi ha 20 107.58. Raggiunge quindi l'obiettivo con il versamento numero 88, dopo 7 anni e 4 mesi.
:::

Gli stessi passi valgono per un prestito. Se la rata $P$ è nota, il @thm:gsm-present dà un'equazione in $n$.

::: proposition prop:gsm-how-many (Quante rate estinguono un debito)
Un debito $L$ al tasso $i > 0$ per un periodo viene rimborsato con rate $P$ alla fine dei periodi.

1. Se $P \le iL$, il debito non scende mai sotto $L$.
2. Se $P > iL$, allora $n$ rate uguali estinguono il debito esattamente quando
$$ n = -\frac{\log\left(1 - \frac{iL}{P}\right)}{\log(1 + i)}. $$
:::

::: proof
1. In ogni periodo il debito prima cresce di $i$ volte sé stesso. Se il debito non è minore di $L$, l'interesse non è minore di $iL \ge P$, quindi la rata non porta il debito sotto il livello di partenza. Quindi il debito resta sempre $L$ o più.
2. Per il @thm:gsm-present, $n$ rate estinguono il debito esattamente quando $P \cdot \frac{1 - (1 + i)^{-n}}{i} = L$. Da ciò segue $(1 + i)^{-n} = 1 - \frac{iL}{P}$. Il secondo membro sta tra 0 e 1 perché $0 < iL < P$, quindi ha un logaritmo. Prendiamo i logaritmi: $-n \log(1 + i) = \log\left(1 - \frac{iL}{P}\right)$, e dividiamo per $-\log(1 + i)$.
:::

Di rado l'$n$ della formula è un numero intero. Allora si arrotonda per eccesso: l'ultima rata è minore delle altre e salda il resto del debito.

::: example ex:gsm-card (Un debito con la carta di credito)
Tom ha un debito di 3000 su una carta di credito che applica l'1.5% al mese. L'interesse del primo mese è $0.015 \cdot 3000 = 45$.

Se paga 100 al mese, allora $1 - \frac{45}{100} = 0.55$, e $n = -\frac{\log 0.55}{\log 1.015} \approx 40.2$. Gli servono quindi 41 rate: 40 da 100 e un'ultima di circa 15.49. Se paga 60 al mese, $n \approx 93.1$, quindi gli servono 94 rate, quasi 8 anni. Se paga 45 al mese o meno, non estingue mai il debito.
:::

La @fig:gsm-months mostra il numero di mesi per ogni rata. Intorno a 45 il numero di mesi cresce a dismisura, e una piccola variazione della rata produce una grande variazione del tempo. Ogni rata che supera l'interesse rimborsa il capitale, e la parte che rimborsa si moltiplica ogni volta per $1 + i$ (@prop:gsm-principal). Quindi una rata poco più alta dell'interesse estingue comunque il debito, ma solo dopo molto tempo.

::: figure fig:gsm-months {fig=s20-gsm-months width=0.9}
Il numero di mesi per estinguere un debito di 3000 all'1.5% al mese, con rate mensili da 50 a 200. La linea tratteggiata è all'interesse di un mese, 45. Con una rata di 100 servono 41 mesi, con 60 servono 94 mesi, con 50 servono 155 mesi.
:::

::: pitfall pit:gsm-rate (Tasso riferito al periodo sbagliato)
Un prestito di 6000 viene rimborsato con 12 rate mensili, al 12% annuo, con gli interessi accreditati ogni mese. Minh inserisce $i = 0.12$ e $n = 12$ nella @prop:gsm-payment e ottiene una rata di 968.62. Ma nella formula $i$ è il tasso relativo a un periodo. Qui il periodo è un mese, quindi $i = \frac{0.12}{12} = 0.01$ e la rata è $\frac{6000 \cdot 0.01}{1 - 1.01^{-12}} \approx 533.09$. Controlla l'ordine di grandezza: 12 rate da 968.62 sarebbero quasi il doppio del prestito. Con gli interessi accreditati ogni mese, il [[effective-rate|tasso annuo effettivo]] è $1.01^{12} - 1 \approx 12.68$ %, più del 12%.
:::

## Confrontare le offerte

Un'offerta che paga più tardi va confrontata con un'offerta che paga subito. Porta tutti gli importi allo stesso istante e confronta i totali. È quello che fanno i valori attuali.

::: example ex:gsm-offers (Pagare subito o pagare più tardi?)
Un'auto costa 18 000. Offerta A: pagare 18 000 subito. Offerta B: pagare 5000 subito e 4700 alla fine di ciascuno dei 3 anni successivi. Kim può risparmiare o prendere in prestito al 5% annuo. Quale offerta le conviene di più?

Il valore attuale dell'offerta B è $5000 + 4700 \cdot \frac{1 - 1.05^{-3}}{0.05} \approx 5000 + 12\,799.27 = 17\,799.27$. È meno di 18 000, quindi al 5% l'offerta B conviene di più, anche se in totale paga $5000 + 3 \cdot 4700 = 19\,100$.

Al 3% annuo il valore attuale dell'offerta B è circa 18 294.47, quindi conviene l'offerta A. La risposta dipende dal tasso.
:::

La @fig:gsm-offers mostra il valore attuale dell'offerta B per tassi da 0 a 10%. Allo 0% è 19 100, la semplice somma. Al crescere del tasso le rate più lontane valgono meno oggi, e la curva scende. Incrocia 18 000 intorno al 4.17%. Sotto quel tasso conviene pagare subito, sopra conviene pagare più tardi.

::: figure fig:gsm-offers {fig=s20-gsm-offers width=0.9}
Il valore attuale dell'offerta B, 5000 subito e 4700 alla fine di ciascuno dei 3 anni, al variare del tasso da 0 a 10% annuo. La linea tratteggiata è l'offerta A, 18 000 subito. La curva la incrocia a un tasso di circa 4.17%.
:::

::: check chk:gsm-how-long
1. Un debito di 5000 all'1% al mese viene rimborsato con 150 al mese. Quante rate servono?
2. Un debito di 8000 al 2% al mese viene rimborsato con 150 al mese. Che cosa succede?
3. L'offerta A è 10 000 subito. L'offerta B è 3600 alla fine di ciascuno dei 3 anni successivi. Quale offerta conviene al 4% annuo?
:::
