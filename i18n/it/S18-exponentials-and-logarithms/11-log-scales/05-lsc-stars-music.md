---
title: Stelle e musica
source: content/S18-exponentials-and-logarithms/11-log-scales/05-lsc-stars-music.md
source_hash: "9689d913"
translator: agent
reviewed_by: ""
---

Due altre scale moltiplicative sono molto più antiche del decibel. Gli astronomi hanno classificato le stelle per luminosità da circa duemila anni, e i musicisti hanno costruito le loro scale da rapporti tra frequenze. Tutte e due usano i logaritmi e mostrano che la base del logaritmo e il verso della scala sono scelte nostre.

## Le magnitudini delle stelle

Gli astronomi antichi classificarono le stelle visibili a occhio nudo in sei classi. Le stelle più brillanti erano di prima magnitudine, e le più deboli di sesta. L'occhio giudica la luminosità per rapporti, come l'orecchio giudica il suono, quindi passi uguali di magnitudine corrispondevano a fattori di luminosità più o meno uguali. Nel 1856 Norman Pogson misurò le stelle con strumenti e propose una regola esatta: cinque passi di magnitudine corrispondono a un fattore 100 in luminosità [@pogson1856].

Siano $F_1$ e $F_2$ le luminosità di due stelle, misurate come la potenza della loro luce che arriva su un metro quadrato sulla Terra, e siano $m_1$ e $m_2$ le loro magnitudini. La regola di Pogson è
$$ m_1 - m_2 = -2.5 \log \frac{F_1}{F_2}, \qquad \frac{F_1}{F_2} = 10^{-0.4 (m_1 - m_2)}. $$
Il segno meno fa funzionare la scala al contrario: una stella più brillante ha una magnitudine minore. Per $m_1 - m_2 = -5$ il rapporto è $10^{2} = 100$, come voleva Pogson.

::: proposition prop:lsc-pogson (Rapporto di Pogson)
Da una stella più brillante di una magnitudine rispetto a un'altra arrivano $100^{1/5} = 10^{0.4} \approx 2.512$ volte più luce.
:::

::: proof
Poniamo $m_1 - m_2 = -1$ nella regola: $\frac{F_1}{F_2} = 10^{0.4} = (10^2)^{1/5} = 100^{1/5}$, per le proprietà delle potenze. Una calcolatrice dà $10^{0.4} \approx 2.512$.
:::

Quindi, dalla sesta alla prima magnitudine, la luce cresce come $1, 2.51, 6.31, 15.8, 39.8, 100$. La scala va anche oltre i suoi estremi antichi. Gli oggetti più brillanti nel cielo hanno magnitudini negative, come mostra la @fig:lsc-stars.

::: figure fig:lsc-stars {fig=s18-lsc-stars width=1}
Magnitudini arrotondate di alcuni oggetti nel cielo, visti dalla Terra. Gli oggetti più brillanti sono a sinistra. Le stelle più deboli visibili a occhio nudo in una notte buia hanno magnitudine circa 6.
:::

::: example ex:lsc-sun-moon (Il Sole e la Luna piena)
Il Sole ha magnitudine $-26.7$ e la Luna piena ha $-12.7$. Quante volte è più brillante il Sole rispetto alla Luna piena?

La differenza è $m_1 - m_2 = -26.7 - (-12.7) = -14$. Il rapporto è $10^{0.4 \cdot 14} = 10^{5.6} \approx 400\,000$.
:::

::: pitfall pit:lsc-backwards
Sulla scala delle stelle, un numero più grande significa una stella più debole. Sirio, con $-1.5$, è più brillante della Stella polare, con $2.0$, per un fattore $10^{0.4 \cdot 3.5} \approx 25$. Se ti dimentichi il segno meno, ottieni il fattore $\frac{1}{25}$ e la Stella polare sembra la stella più brillante.
:::

## Semitoni e cent

Una nota musicale è una vibrazione con frequenza $f$, in hertz (vibrazioni al secondo). L'orchestra accorda il La4 a 440 Hz. La nota un'ottava più alta, La5, ha frequenza doppia, 880 Hz. I pianoforti moderni dividono l'ottava in 12 semitoni uguali. «Uguali» significa rapporti uguali, perché l'orecchio giudica i rapporti tra frequenze: ogni semitono moltiplica la frequenza per $2^{1/12} \approx 1.0595$. La @fig:lsc-semitones mostra le 13 note dal La4 al La5. I passi in hertz crescono da circa 26 a circa 49, ma suonano uguali.

::: figure fig:lsc-semitones {fig=s18-lsc-semitones width=0.85}
La frequenza $f = 440 \cdot 2^{n/12}$ Hz della nota $n$ semitoni sopra il La4. Passi uguali in $n$ moltiplicano $f$ per $2^{1/12}$.
:::

Quindi il numero di semitoni da una frequenza $f_1$ a una frequenza $f_2$ è
$$ n = 12 \log_2 \frac{f_2}{f_1} = 12 \, \frac{\log(f_2/f_1)}{\log 2}, $$
per il [[change-of-base|cambiamento di base]]. I musicisti dividono ogni semitono in 100 cent, quindi l'ottava ha 1200 cent e l'intervallo da $f_1$ a $f_2$ ha $1200 \log_2 \frac{f_2}{f_1}$ cent. Questa è una scala come il decibel con base 2: un fattore 2 corrisponde a 12 semitoni, come un fattore 10 corrisponde a 10 dB.

::: example ex:lsc-piano (L'estensione di un pianoforte)
La nota più bassa di un pianoforte ha frequenza 27.5 Hz e la più alta circa 4186 Hz. Quanti semitoni e ottave ci sono tra loro?

Calcoliamo $12 \log_2 \frac{4186}{27.5} = 12 \cdot \frac{\log 152.2}{\log 2} \approx 12 \cdot 7.25 = 87$. Quindi l'estensione è di 87 semitoni, circa 7.25 ottave. Il pianoforte ha $87 + 1 = 88$ note.
:::

Nel Capitolo 7 abbiamo dimostrato che $\log_2 3$ è irrazionale (@prop:logd-irrational), quindi nessun numero di semitoni uguali dà esattamente la quinta pura $\frac32$. In cent la quinta pura è $1200 \log_2 1.5 \approx 701.96$, mentre la quinta del pianoforte è 700. La differenza di circa 2 cent è troppo piccola perché la maggior parte degli ascoltatori la noti.

## Uno schema

Tutte le scale di questo capitolo misurano un rapporto tramite il suo logaritmo. In ciascuna di esse, sommare un numero fisso moltiplica la quantità per un fattore fisso. Un passo di 10 dB corrisponde a un fattore 10 in potenza, e un passo di pH corrisponde a un fattore $\frac{1}{10}$ nella concentrazione. Un passo di magnitudo di un terremoto corrisponde a un fattore 10 in ampiezza. Un passo di magnitudine di una stella corrisponde a un fattore $\frac{1}{2.512}$ in luminosità, e un semitono corrisponde a un fattore $2^{1/12}$ in frequenza. Lo zero di ogni scala è un riferimento scelto.

::: check chk:lsc-stars-music
1. Vega ha magnitudine 0 e una stella ha magnitudine 5. Quale delle due è più brillante, e quante volte?
2. Venere può raggiungere $-4.6$. Confrontala con Sirio a $-1.5$.
3. Quanti semitoni ci sono da 440 Hz a 660 Hz?
4. Quale frequenza sta 3 semitoni sopra 440 Hz?
:::
