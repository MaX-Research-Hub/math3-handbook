---
title: Metodi a più passi in pratica
source: content/C1-numerical-analysis/11-multistep-methods/07-lmm-practice.md
source_hash: "7beabd83"
translator: agent
reviewed_by: ""
---

La teoria fin qui usa un passo fisso. Un programma deve anche avviare il metodo, cambiare il passo e scegliere l'ordine. Questa sezione descrive come lo fanno i codici, e poi confronta i metodi di Adams a passo fisso sul problema di Keplero con la coppia di Dormand-Prince della @sec:osm-step-control.

## Avvio, cambio del passo e dell'ordine

*Valori iniziali.* I valori $y_1, \dots, y_{k - 1}$ devono avere errori $O(h^{p})$ (@thm:lmm-order-convergence). I nostri programmi li calcolano con il metodo classico di Runge-Kutta. Nelle prove su Keplero qui sotto si usano 8 sottopassi Runge-Kutta per ogni passo iniziale, così che gli errori iniziali restino molto al di sotto degli errori del metodo. Molti codici evitano un secondo metodo: iniziano con il metodo di Adams a un passo, di ordine 1 o 2 e un passo piccolo, poi alzano l'ordine e il passo man mano che si accumulano i valori passati.

*Cambio del passo.* I valori passati stanno su una griglia con il vecchio passo. Per cambiare $h$, un codice interpola i valori passati sulla nuova griglia, oppure usa coefficienti che dipendono dai passi precedenti. Un terzo modo conserva il polinomio interpolatore stesso con le sue derivate scalate $h^{j} y^{(j)}/j!$, il [vettore di Nordsieck]{.idx}. Un cambio di $h$ allora si limita a riscalare le componenti. Ognuno di questi approcci richiede attenzione: cambi frequenti del passo possono compromettere lzero-stabile [@hairer1993, Capitolo III].

*Cambio dell'ordine.* I metodi di Adams di tutti gli ordini usano gli stessi valori passati, quindi un codice può stimare l'errore locale per gli ordini $p - 1$, $p$ e $p + 1$ con il criterio di Milne. Poi prende l'ordine che consente il passo successivo più grande. I codici di Gear [@gear1971] e i loro successori cambiano il passo e l'ordine in questo modo. Partono dall'ordine 1 e alzano l'ordine finché la soluzione è liscia.

## Il problema di Keplero

Un corpo si muove attorno a un centro di attrazione fisso:
$$ q'' = -\frac{q}{\lvert q \rvert^{3}} , \qquad q(0) = (1 - e, 0) , \quad q'(0) = \Big( 0, \sqrt{\tfrac{1 + e}{1 - e}} \Big) , $$ {#eq:lmm-kepler}
con $q \in \mathbb{R}^{2}$ e la lunghezza euclidea $\lvert q \rvert$. L'orbita è un'ellisse con eccentricità $e$ e periodo $2 \pi$. Come sistema del primo ordine ha $d = 4$. La soluzione esatta si ricava dall'equazione di Keplero, quindi l'errore si può misurare a ogni passo. Vicino al punto più vicino, in $q(0)$, il corpo si muove più velocemente, e un passo fisso è troppo grande lì prima di esserlo in qualsiasi altro punto.

La @fig:lmm-kepler mostra AB4 e la coppia PECE di ordine 4 su 10 periodi con $e = 0.5$. Con 400 passi per periodo, l'errore massimo di AB4 cresce da $2.8 \cdot 10^{-3}$ nel primo periodo a $1.8 \cdot 10^{-2}$ nel decimo. In gran parte si tratta di un errore di fase: il corpo è in ritardo o in anticipo sull'ellisse esatta. La coppia PECE resta tra $1.2 \cdot 10^{-4}$ e $1.2 \cdot 10^{-3}$, più di dieci volte meglio con il doppio delle valutazioni. Con 200 passi per periodo entrambi sono poco precisi, e gli errori PECE crescono rapidamente dopo il quarto periodo. Il riquadro (a) mostra come l'orbita AB4 con 100 passi per periodo ruoti lentamente attorno al centro.

::: figure fig:lmm-kepler {fig=c1-lmm-kepler width=0.95}
Il problema di Keplero con $e = 0.5$ su 10 periodi. (a) L'orbita di AB4 con 100 passi per periodo (in nero) rispetto all'ellisse esatta (in grigio); l'orbita calcolata ruota lentamente. (b) L'errore massimo in ogni periodo, in scala logaritmica, per AB4 e la coppia PECE di ordine 4 con 200 e 400 passi per periodo. Con 400 passi gli errori PECE restano sotto $1.2 \cdot 10^{-3}$, mentre gli errori AB4 crescono fino a $1.8 \cdot 10^{-2}$.
:::

## A più passi contro Runge-Kutta

La coppia PECE di ordine $p$ costa due valutazioni per passo, la coppia di Dormand-Prince sei per passo accettato. La @fig:lmm-work confronta l'errore su 10 periodi con il numero di valutazioni per coppie PECE di ordine 2, 4 e 6 con passi fissi. Mostra anche Dormand-Prince con controllo del passo e tolleranze da $10^{-5}$ a $10^{-12}$.

Con $e = 0.2$ l'orbita è quasi una circonferenza e un passo fisso va bene. La coppia di ordine 6 raggiunge l'errore $10^{-8}$ con circa 8000 valutazioni; Dormand-Prince ne richiede più di 15 000. La coppia di ordine 4 sta dietro a Dormand-Prince, il cui ordine è 5. Con $e = 0.5$ la velocità nel punto più vicino è tre volte quella nel punto più lontano, e un passo fisso deve essere abbastanza piccolo per la parte veloce dell'orbita. Ora Dormand-Prince è il migliore dei quattro, poiché compie passi grandi nella parte lenta. Un vero codice di Adams varierebbe il passo e l'ordine e recupererebbe gran parte di questa perdita.

::: figure fig:lmm-work {fig=c1-lmm-work width=0.95}
L'errore massimo su 10 periodi del problema di Keplero rispetto al numero di valutazioni di $f$. Entrambe le scale sono logaritmiche. Le linee mostrano le coppie PECE di ordine 2, 4 e 6 con 100-3200 passi fissi per periodo. DoPri è Dormand-Prince con controllo del passo. (a) Eccentricità 0.2: la coppia di ordine 6 ha la linea più bassa. (b) Eccentricità 0.5: Dormand-Prince ha la linea più bassa.
:::

Le figure confermano il consiglio comune. I codici di Adams di ordine elevato sono efficienti per problemi lisci con una $f$ costosa e un intervallo temporale lungo, come le orbite dei pianeti, dove ogni valutazione somma le forze di molti corpi. I codici di Runge-Kutta sono più semplici, si avviano senza aiuto e cambiano il passo senza costi, quindi si adattano a problemi con cambiamenti improvvisi o con una $f$ poco costosa. Per problemi rigidi entrambi sono lenti, e convengono i metodi BDF. Questo è l'argomento del Capitolo 12.

::: pitfall pit:lmm-fixed-step
Un metodo a più passi a passo fisso non ha modo di reagire a una fase veloce della soluzione. Sul problema di Keplero con $e = 0.9$ la velocità nel punto più vicino è 19 volte quella nel punto più lontano. Quindi un passo adatto alla maggior parte dell'orbita è troppo grande vicino al punto più vicino. Usa un codice con controllo del passo, o almeno confronta due esecuzioni con passi diversi.
:::

::: check chk:lmm-practice
1. AB4 viene eseguito con 400 passi per periodo sul problema di Keplero. Quante valutazioni di $f$ effettua in 10 periodi? E la coppia PECE di ordine 4?
2. Perché è facile per un metodo di Runge-Kutta cambiare il passo, e difficile per un metodo a più passi?
3. Perché i valori iniziali di un metodo di ordine 6 devono essere calcolati con cura?
:::
