---
title: Decibel
source: content/S18-exponentials-and-logarithms/11-log-scales/02-lsc-decibels.md
source_hash: "3b8a471b"
translator: agent
reviewed_by: ""
---

L'intensità di un suono è la potenza che trasporta attraverso un metro quadrato, in watt per metro quadrato ($\mathrm{W/m^2}$). L'orecchio percepisce intensità comprese tra circa $10^{-12}$ e circa $10\ \mathrm{W/m^2}$, dove il suono inizia a fare male. È un intervallo di 13 ordini di grandezza. L'orecchio non giudica la differenza tra due intensità. Giudica il loro rapporto: un passo da $10^{-6}$ a $10^{-5}$ sembra grande più o meno come un passo da $10^{-5}$ a $10^{-4}$. Per questo gli ingegneri misurano il suono su una scala logaritmica.

## Il decibel

::: definition def:lsc-decibel (Decibel)
Siano $P_1 > 0$ e $P_2 > 0$ due potenze, o due intensità. La potenza $P_1$ è
$$ L = 10 \log \frac{P_1}{P_2} $$
**decibel** sopra $P_2$. Scriviamo $L\ \mathrm{dB}$. Il livello sonoro di un suono di intensità $I$ è il suo livello rispetto al riferimento $I_0 = 10^{-12}\ \mathrm{W/m^2}$:
$$ L = 10 \log \frac{I}{I_0}\ \mathrm{dB}. $$
:::

Il riferimento $I_0$ è vicino al suono più debole di 1000 hertz che un orecchio giovane può sentire, quindi questo suono ha livello $10 \log 1 = 0$ dB. Una conversazione a un metro ha circa $10^{-6}\ \mathrm{W/m^2}$, quindi il suo livello è $10 \log \frac{10^{-6}}{10^{-12}} = 10 \log 10^6 = 60$ dB. Un livello sotto 0 dB è possibile: significa un'intensità minore di $I_0$.

La prima unità fu il bel, $\log \frac{P_1}{P_2}$, dal nome di Alexander Graham Bell. Era troppo grande per l'uso quotidiano, così gli ingegneri ne presero un decimo, il decibel. Dieci volte il logaritmo corrisponde a dieci decibel per fattore 10. Per tornare dai decibel ai rapporti, annulliamo il logaritmo (@prop:logd-cancel):
$$ \frac{P_1}{P_2} = 10^{L/10}. $$

## Regole per i decibel

La @fig:lsc-db-ruler mostra i rapporti e i loro decibel su una scala. Un fattore 10 è 10 dB, un fattore 100 è 20 dB e un fattore 2 è circa 3 dB.

::: figure fig:lsc-db-ruler {fig=s18-lsc-db-ruler width=1}
Rapporti tra potenze (sopra) e i loro valori in decibel (sotto). Ogni fattore 10 aggiunge 10 dB e ogni fattore 2 aggiunge circa 3 dB. Un rapporto minore di 1 ha un valore in decibel negativo.
:::

::: proposition prop:lsc-db-rules (Regole per i decibel)
1. Un rapporto $10^m$ è $10m$ dB, per ogni numero reale $m$.
2. Se il rapporto $r$ è il prodotto $r_1 r_2$ di due rapporti, allora i decibel di $r$ sono la somma dei decibel di $r_1$ e $r_2$.
3. Un fattore 2 è $10 \log 2 \approx 3.01$ dB e un fattore $\frac12$ è circa $-3.01$ dB.
:::

::: proof
1. $10 \log 10^m = 10m$, per la @prop:logd-cancel.
2. $10 \log(r_1 r_2) = 10 \log r_1 + 10 \log r_2$, per la proprietà del prodotto (@thm:logl-product).
3. $\log 2 \approx 0.30103$, e $10 \log \frac12 = -10 \log 2$ per la @prop:logl-reciprocal.
:::

Quindi $20 = 2 \cdot 10$ è $3 + 10 = 13$ dB e $4 = 2 \cdot 2$ è circa $3 + 3 = 6$ dB. Con le regole, molti rapporti non richiedono la calcolatrice.

::: example ex:lsc-street (Da una conversazione a una strada trafficata)
Una conversazione ha 60 dB e una strada trafficata ne ha 80. Quante volte l'intensità di una conversazione è l'intensità della strada?

La differenza è di 20 dB, quindi il rapporto è $10^{20/10} = 100$. Su ogni metro quadrato vicino all'orecchio la strada porta 100 volte la potenza di una conversazione.
:::

## Due sorgenti insieme

Due sorgenti sonore inviano le loro potenze all'orecchio e le potenze si sommano. I livelli in decibel non si sommano.

::: example ex:lsc-two-equal (Due sorgenti uguali)
Una macchina produce 60 dB nel punto in cui si trova un operaio. Si accende una seconda macchina dello stesso tipo. Qual è ora il livello?

Una macchina produce $I = 10^{-12} \cdot 10^{6} = 10^{-6}\ \mathrm{W/m^2}$. Due macchine producono $2 \cdot 10^{-6}\ \mathrm{W/m^2}$. Il livello è
$$ 10 \log \frac{2 \cdot 10^{-6}}{10^{-12}} = 10 \log 2 + 10 \log 10^6 \approx 3 + 60 = 63\ \mathrm{dB}. $$
:::

 Allo stesso modo, $n$ sorgenti uguali producono $10 \log n$ dB in più di una sorgente. Dieci macchine uguali producono $60 + 10 = 70$ dB.

::: pitfall pit:lsc-db-sum
Uno studente dice: «Due macchine da 60 dB producono 120 dB.» Ma 120 dB corrispondono a un fattore $10^{6}$ sopra i 60 dB, cioè un milione di macchine, non due. I decibel si sommano quando i rapporti si moltiplicano. Quando si sommano due potenze, converti i livelli in intensità, somma le intensità e converti di nuovo.
:::

::: example ex:lsc-unequal (Una sorgente forte e una sorgente debole)
Una sorgente di 70 dB e una sorgente di 60 dB suonano insieme. Trova il livello.

Le intensità sono $10^{-5}$ e $10^{-6}\ \mathrm{W/m^2}$. La somma è $1.1 \cdot 10^{-5}$ e il suo livello è $10 \log(1.1 \cdot 10^{7}) = 70 + 10 \log 1.1 \approx 70.4$ dB.
:::

La sorgente più forte decide quasi tutto. La @fig:lsc-two-sources mostra il livello totale di una sorgente di 60 dB e di una seconda sorgente di livello $L$. Il totale supera la sorgente più forte al massimo di circa 3 dB, e le è molto vicino quando i due livelli differiscono di 10 dB o più.

::: figure fig:lsc-two-sources {fig=s18-lsc-two-sources width=0.85}
Il livello totale $T = 10 \log(10^6 + 10^{L/10})$ di una sorgente di 60 dB e di una sorgente di $L$ dB. La linea tratteggiata è il livello della più forte delle due. Il divario è massimo, di circa 3 dB, quando i due livelli sono uguali.
:::

## Distanza e sicurezza

Lontano da una piccola sorgente, la potenza si distribuisce su una sfera. L'area di una sfera cresce come il quadrato del suo raggio $r$, quindi l'intensità è proporzionale a $\frac{1}{r^2}$. Se raddoppiamo la distanza, l'intensità diminuisce del fattore 4 e il livello diminuisce di $10 \log 4 \approx 6$ dB. Se ci allontaniamo di 10 volte, il livello diminuisce di $10 \log 100 = 20$ dB.

Un suono di 85 dB ascoltato per 8 ore al giorno per molti anni può danneggiare l'orecchio. Il National Institute for Occupational Safety and Health degli Stati Uniti raccomanda questo limite per i lavoratori [@niosh1998]. Ogni 3 dB in più l'intensità raddoppia, quindi il tempo sicuro si dimezza. La @fig:lsc-safe-time mostra i tempi. A 100 dB, un livello tipico di cuffie ad alto volume o di una discoteca, il tempo sicuro è di circa 15 minuti al giorno.

::: figure fig:lsc-safe-time {fig=s18-lsc-safe-time width=0.75}
Tempi di ascolto sicuri al giorno: 8 ore a 85 dB e metà del tempo per ogni 3 dB in più. Passi uguali in decibel corrispondono a fattori uguali nel tempo.
:::

::: check chk:lsc-decibels
1. Converti i rapporti 1000, 50 e 0.001 in decibel.
2. Un suono ha 45 dB. Qual è la sua intensità?
3. Tre ventole uguali producono insieme 55 dB. Quanto ne produce una sola?
4. Un altoparlante produce 90 dB a 1 m. Qual è il livello a 4 m?
:::
