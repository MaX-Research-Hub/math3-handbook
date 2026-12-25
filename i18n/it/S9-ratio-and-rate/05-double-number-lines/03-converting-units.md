---
title: Cambiare unità
source: content/S9-ratio-and-rate/05-double-number-lines/03-converting-units.md
source_hash: "86e8edbc"
translator: agent
reviewed_by: ""
---

Un cartello stradale dice che la prossima città dista 2.4 km. Quanti metri sono? Un corridore finisce una gara in 2.4 ore. Sono 2 ore e 40 minuti? Una doppia retta dei numeri risponde a entrambe le domande, perché due unità di una stessa grandezza stanno in un rapporto fisso.

## Il fattore di conversione

In 1 km ci sono 1000 m. Quindi una lunghezza in metri e la stessa lunghezza in chilometri stanno nel rapporto $1000 : 1$, qualunque sia la lunghezza. La @fig:dnl-km-m mostra le due unità su una doppia retta dei numeri.

::: figure fig:dnl-km-m {fig=s9-dnl-km-m width=1}
I chilometri sulla retta superiore e i metri sulla retta inferiore. La tacca di 1 km sta sopra 1000 m. La stessa figura mostra che 2.4 km sono 2400 m e che 650 m sono 0.65 km.
:::

Ogni coppia della figura è una stessa lunghezza, scritta in due unità. La coppia 1 km sopra 1000 m dà il fattore tra le due rette: il numero sulla retta inferiore è 1000 volte il numero sulla retta superiore. Quindi 2.4 km sono $2.4 \times 1000 = 2400$ m, e 650 m sono $650 \div 1000 = 0.65$ km.

::: definition def:dnl-conversion-factor (Fattore di conversione) {lean="none: the name of a number in a computation; the proposition of this section states the fact"}
Due unità misurano la stessa grandezza, e 1 unità del primo tipo vale $f$ unità del secondo. Il numero $f$ è il **fattore di conversione** dalla prima unità alla seconda.
:::

Il fattore di conversione dai chilometri ai metri è 1000. Il fattore di conversione dalle ore ai minuti è 60. Il fattore di conversione dai metri ai chilometri è $\tfrac{1}{1000} = 0.001$, perché 1 m è 0.001 km.

::: proposition prop:dnl-convert (Cambio di unità con il fattore di conversione)
Il fattore di conversione dall'unità A all'unità B è $f$. Allora $x$ unità A sono $f \times x$ unità B, e $y$ unità B sono $y \div f$ unità A. Il fattore di conversione da B ad A è $\tfrac{1}{f}$.
:::

::: proof
Disegniamo una doppia retta dei numeri con l'unità A sulla retta superiore e l'unità B sulla retta inferiore. Una coppia è una stessa quantità misurata nelle due unità, quindi 0 sta sopra 0, e 1 sta sopra $f$: è la coppia nota. Per la @prop:dnl-same-ratio con $a = 1$ e $b = f$, il corrispondente di $x$ sulla retta inferiore è $\tfrac{f}{1} \times x = f \times x$. Per la seconda affermazione, il corrispondente $x$ di $y$ soddisfa $y = f \times x$, quindi $x = y \div f$. In particolare 1 unità B è $1 \div f = \tfrac{1}{f}$ unità A, ed è il fattore di conversione da B ad A.
:::

Un breve controllo ti dice se devi moltiplicare o dividere. Un'unità grande contiene molte unità piccole. Quindi la stessa quantità, misurata con l'unità piccola, ha il numero più grande. 2.4 km sono 2400 m: il numero cresce quando passi all'unità più piccola. 650 m sono 0.65 km: il numero diminuisce quando passi all'unità più grande.

## Ore e minuti

Gli errori più frequenti si fanno con il tempo, perché un'ora ha 60 minuti e non 100. La @fig:dnl-hours mostra ore e minuti su una doppia retta dei numeri.

::: figure fig:dnl-hours {fig=s9-dnl-hours width=1}
Le ore sulla retta superiore e i minuti sulla retta inferiore, con 1 h sopra 60 min. Un quarto d'ora, 0.25 h, sta sopra 15 min. Il tempo 0.4 h sta sopra 24 min, e 2.4 h sta sopra 144 min.
:::

Il corridore ha impiegato 2.4 ore. Il fattore di conversione dalle ore ai minuti è 60, quindi 2.4 h sono $2.4 \times 60 = 144$ min. Sono 120 min più 24 min, cioè 2 ore e 24 minuti. Quindi la risposta alla domanda dell'inizio è no.

::: pitfall pit:dnl-decimal-hours (Le cifre dopo la virgola non sono minuti)
Il tempo 2.4 h non è 2 ore e 40 minuti. La cifra 4 dopo la virgola significa 4 decimi d'ora, e un decimo d'ora è $60 \div 10 = 6$ minuti. Quindi 0.4 h sono $4 \times 6 = 24$ minuti. Allo stesso modo, 1.5 h sono 1 ora e 30 minuti, non 1 ora e 50 minuti. Per controllare un tempo espresso in ore, trova i minuti con il fattore 60.
:::

Il passaggio contrario funziona nello stesso modo. Per scrivere 45 minuti in ore, dividi per il fattore: $45 \div 60 = 0.75$ h. Puoi anche leggerlo nella figura: 45 min sono 3 passi da 15 min, e ogni passo è 0.25 h.

## Unità di un rapporto tra grandezze

Una [[speed|velocità]] ha due unità, una per la distanza e una per il tempo. Un'auto a 36 km/h percorre 36 km ogni ora. Quanti metri percorre ogni secondo? Cambia un'unità alla volta.

- 36 km sono $36 \times 1000 = 36{,}000$ m.
- 1 h è $60 \times 60 = 3600$ s.
- Quindi l'auto percorre $36{,}000$ m in 3600 s, cioè $36{,}000 \div 3600 = 10$ m in ogni secondo.

Quindi 36 km/h sono 10 m/s. La @fig:dnl-speed mostra altre coppie delle due unità.

::: figure fig:dnl-speed {fig=s9-dnl-speed width=1}
Le velocità in km/h sulla retta superiore e in m/s sulla retta inferiore. 36 km/h sta sopra 10 m/s, e ogni passo di 18 km/h sta sopra un passo di 5 m/s. Quindi 72 km/h sono 20 m/s e 90 km/h sono 25 m/s.
:::

I passi mostrano che 18 km/h sono 5 m/s. Ogni velocità in km/h è $18 \div 5 = 3.6$ volte il suo valore in m/s. Quindi il fattore di conversione da m/s a km/h è 3.6, e il fattore di conversione da km/h a m/s è $\tfrac{1}{3.6}$.

::: example ex:dnl-sprinter (Uno sprinter)
Uno sprinter corre 100 m in 10 s. Qual è la sua velocità in km/h?

La sua velocità è $100 \div 10 = 10$ m/s. Il fattore di conversione da m/s a km/h è 3.6, quindi la sua velocità è $10 \times 3.6 = 36$ km/h. Controlla con le unità: in 1 ora percorrerebbe $10 \times 3600 = 36{,}000$ m, cioè 36 km.
:::

::: example ex:dnl-fabric (Un prezzo al metro)
Un negozio vende stoffa a 6 al metro. A Mai servono 350 cm di stoffa. Quanto paga?

Il prezzo è al metro, quindi scriviamo la lunghezza in metri. Il fattore di conversione da centimetri a metri è $\tfrac{1}{100}$, quindi 350 cm sono $350 \div 100 = 3.5$ m. Mai paga $3.5 \times 6 = 21$.
:::

::: check chk:dnl-units
1. Scrivi 3.75 km in metri, e 420 m in chilometri.
2. Scrivi 0.2 h in minuti, e 50 minuti in ore come frazione.
3. Un treno va a 30 m/s. Qual è la sua velocità in km/h?
4. Qual è il fattore di conversione da grammi a chilogrammi?
:::
