---
title: La magnitudo di un terremoto
source: content/S18-exponentials-and-logarithms/11-log-scales/04-lsc-earthquakes.md
source_hash: "6c0b2408"
translator: agent
reviewed_by: ""
---

Un sismografo disegna le scosse del terreno come una linea ondulata. Un piccolo terremoto sposta la penna dello strumento di una frazione di millimetro. Uno forte, alla stessa distanza, la sposta così tanto che la linea esce dalla carta. Nel 1935 Charles Richter, presso il laboratorio sismologico di Pasadena, voleva un solo numero per indicare quanto è forte ogni terremoto nella California meridionale [@richter1935]. Le ampiezze che misurò coprivano molti ordini di grandezza, quindi usò il loro logaritmo.

## Definizione di Richter

Richter usava un tipo di sismografo e correggeva ogni lettura alla distanza di 100 km dal centro del terremoto. Enunciamo la sua scala per questa distanza.

::: definition def:lsc-magnitude (Magnitudo di un terremoto)
Sia $A$ l'ampiezza massima, in millimetri, disegnata da un sismografo standard a 100 km dal centro di un terremoto. La **magnitudo di un terremoto** è
$$ M = \log \frac{A}{A_0}, \qquad A_0 = 0.001\ \mathrm{mm}. $$
:::

Un terremoto che sposta la penna di 1 mm a 100 km ha magnitudo $\log \frac{1}{0.001} = \log 1000 = 3$. Uno con 10 mm ha magnitudo 4. La @fig:lsc-seismogram mostra le due registrazioni su una stessa scala. Per altre distanze il sismologo corregge $A$ con una tabella, perché le onde si indeboliscono lungo il cammino.

::: figure fig:lsc-seismogram {fig=s18-lsc-seismogram width=1}
Due registrazioni disegnate sulla stessa scala, a 100 km dal centro. (a) L'oscillazione massima è 1 mm, quindi $M = 3$. (b) L'oscillazione massima è 10 mm, quindi $M = 4$.
:::

::: proposition prop:lsc-amplitude (Un passo equivale a un fattore 10 in ampiezza)
Due terremoti hanno magnitudo $M_1$ e $M_2$ e ampiezze $A_1$ e $A_2$ a 100 km. Allora
$$ M_1 - M_2 = \log \frac{A_1}{A_2}, \qquad \frac{A_1}{A_2} = 10^{M_1 - M_2}. $$
Quindi ogni passo di 1 nella magnitudo moltiplica l'ampiezza per 10.
:::

::: proof
Per la proprietà del quoziente (@thm:logl-quotient), $M_1 - M_2 = (\log A_1 - \log A_0) - (\log A_2 - \log A_0) = \log A_1 - \log A_2 = \log \frac{A_1}{A_2}$. La seconda formula segue dalla @prop:logd-cancel.
:::

Nella differenza il riferimento $A_0$ si semplifica. Una magnitudo può essere negativa: una scossa minuscola con $A = 0.0001$ mm a 100 km ha $M = -1$. Nella formula la magnitudo non ha un limite superiore, ma le rocce della Terra ne pongono uno. Il terremoto più grande mai registrato, in Cile nel 1960, ha avuto magnitudo di circa 9.5.

::: pitfall pit:lsc-twice
«Un terremoto di magnitudo 8 è forte il doppio di uno di magnitudo 4.» No. La differenza è di 4 passi, quindi l'ampiezza del primo è $10^4 = 10\,000$ volte l'ampiezza del secondo. Su una scala moltiplicativa non ha senso dire «magnitudo doppia, terremoto doppio».
:::

## L'energia di un terremoto

L'ampiezza non dice tutto. Un terremoto forte dura anche di più e scuote un'area più ampia. Negli anni 1950 Beno Gutenberg e Richter misero in relazione la magnitudo con l'energia $E$ delle onde [@gutenberg1956]. In joule, la loro relazione è circa
$$ \log E = 1.5 M + 4.8. $$

::: proposition prop:lsc-energy (Un passo equivale a un fattore 32 in energia)
Se due terremoti hanno magnitudo $M_1$ e $M_2$, il rapporto delle loro energie è
$$ \frac{E_1}{E_2} = 10^{1.5 (M_1 - M_2)}. $$
Un passo di magnitudo moltiplica l'energia per $10^{1.5} \approx 31.6$, e due passi la moltiplicano per $10^3 = 1000$.
:::

::: proof
Sottraiamo le due relazioni: $\log E_1 - \log E_2 = 1.5 M_1 - 1.5 M_2$. Per la proprietà del quoziente, $\log \frac{E_1}{E_2} = 1.5 (M_1 - M_2)$, e la @prop:logd-cancel dà il rapporto. Infine $10^{1.5} = 10\sqrt{10} \approx 31.6$.
:::

Quindi un passo equivale a circa 32 volte l'energia, e due passi a circa $32 \cdot 32 \approx 1000$ volte. La @fig:lsc-energy rappresenta questi fattori come blocchi.

::: figure fig:lsc-energy {fig=s18-lsc-energy width=0.7}
L'energia di un terremoto come blocchi. Un blocco per la magnitudo $M$, 32 blocchi per $M + 1$, e $32 \cdot 32 = 1024$ blocchi, circa 1000, per $M + 2$.
:::

::: example ex:lsc-japan-haiti (Giappone e Haiti)
Il terremoto di Haiti nel gennaio 2010 ha avuto magnitudo 7.0. Il terremoto al largo della costa del Giappone nel marzo 2011 fu segnalato all'inizio con magnitudo 9.0. Confrontali con questi valori. (Il catalogo dell'USGS ora indica 9.1 per il Giappone [@usgs2026].)

La differenza è 2. Per la @prop:lsc-amplitude il rapporto delle ampiezze è $10^2 = 100$, e per la @prop:lsc-energy il rapporto delle energie è $10^3 = 1000$. Alcuni libri affermano che il terremoto giapponese fu «100 volte più forte» [@abramson2021]. Questo è vero per l'ampiezza, ma l'energia era circa 1000 volte più grande. Quando confronti due terremoti, di' quale rapporto intendi.
:::

::: example ex:lsc-magnitude-6 (Un terremoto di magnitudo 6)
Trova l'energia di un terremoto di magnitudo 6.

La relazione dà $\log E = 1.5 \cdot 6 + 4.8 = 13.8$, quindi $E = 10^{13.8} \approx 6.3 \cdot 10^{13}$ joule. È circa l'energia della bomba atomica che distrusse Hiroshima nel 1945, che equivaleva a circa 15 chilotoni di esplosivo, cioè $6.3 \cdot 10^{13}$ joule [@malik1985]. Un terremoto di magnitudo 9 ha $10^{4.5} \approx 32\,000$ volte quell'energia.
:::

La regola dell'energia ci dice anche che raddoppiare l'energia aggiunge solo $\frac{\log 2}{1.5} \approx 0.2$ alla magnitudo. Quindi una notizia che corregge una magnitudo da 6.8 a 7.0 dice che l'energia è circa il doppio della stima iniziale.

## Quanto spesso la Terra trema

I terremoti deboli sono frequenti e quelli forti sono rari. La @fig:lsc-count mostra numeri arrotondati per l'intera Terra in un anno. È un [[semi-log-graph|grafico semilogaritmico]], come nel Capitolo 10: l'asse verticale è una scala logaritmica. I punti si dispongono vicino a una retta: a ogni passo di magnitudo i terremoti sono circa 10 volte di meno.

::: figure fig:lsc-count {fig=s18-lsc-count width=0.9}
Terremoti per anno su tutta la Terra, medie arrotondate dal 1990 al 2019 [@usgs2026]. Circa 1500 hanno magnitudo da 5 a 5.9 e circa 140 da 6 a 6.9. Circa 14 hanno magnitudo da 7 a 7.9, e circa 1 ha magnitudo 8 o più. L'asse verticale è logaritmico.
:::

La scala di Richter smette di funzionare per i terremoti più grandi. Sopra una magnitudo di circa 7, le sue letture crescono più lentamente dell'energia. Nel 1979 Thomas Hanks e Hiroo Kanamori definirono la magnitudo momento, calcolata dalla dimensione della faglia e dallo spostamento lungo la faglia [@hanks1979]. È di nuovo un logaritmo, e coincide con la scala di Richter per terremoti di media dimensione. È questa la magnitudo che oggi riportano i giornali.

::: check chk:lsc-earthquakes
1. Un sismografo standard a 100 km disegna un'ampiezza di 25 mm. Trova la magnitudo.
2. Confronta un terremoto di magnitudo 5.5 con uno di magnitudo 3.5 per ampiezza e per energia.
3. Quanti terremoti di magnitudo 6 servono per avere l'energia di un terremoto di magnitudo 7?
4. Di quanto cresce la magnitudo quando l'energia viene moltiplicata per 10?
:::
