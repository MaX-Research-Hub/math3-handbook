---
title: Esercizi
source: content/S18-exponentials-and-logarithms/11-log-scales/exercises.md
source_hash: "4d9a011f"
translator: agent
reviewed_by: ""
---

::: exercise exr:lsc-orders {level=1}
Trova l'ordine di grandezza di 450, 0.07, $3.2 \cdot 10^5$, $6 \cdot 10^{23}$ e del numero di secondi in un giorno. Per quali di questi l'ordine di grandezza è diverso dall'esponente nella notazione scientifica?
:::

::: exercise exr:lsc-place {level=1}
Una scala logaritmica ha $k = 10$ cm. Dove si trovano i segni di 2, 20, 500 e 0.3? A che distanza si trovano i segni di 2 e 500?
:::

::: exercise exr:lsc-db-ratios {level=1}
Converti i rapporti di potenze 1000, 5, 0.01 e $\frac14$ in decibel. Converti 13 dB, 27 dB e $-20$ dB in rapporti.
:::

::: exercise exr:lsc-levels {level=1}
Trova l'intensità di un suono di 75 dB. Trova il livello di un suono di $3 \cdot 10^{-5}\ \mathrm{W/m^2}$.
:::

::: exercise exr:lsc-ph-values {level=1}
Trova il pH per $[\mathrm{H}^+] = 10^{-3}$, $2 \cdot 10^{-4}$ e $6.3 \cdot 10^{-9}$ mol/L. Trova $[\mathrm{H}^+]$ per un pH di 4.5 e per un pH di 9.
:::

::: exercise exr:lsc-tomato {level=1}
Il succo di pomodoro ha un pH di circa 4.2 e il latte circa 6.6. Quale ha più ioni idrogeno per litro, e di quante volte?
:::

::: exercise exr:lsc-quakes {level=1}
Confronta un terremoto di magnitudo 6.3 con uno di magnitudo 4.8per ampiezza e per energia.
:::

::: exercise exr:lsc-star-ratios {level=1}
Vega ha magnitudine 0.0. Quante volte è più luminosa di una stella di magnitudine 5? Quante volte Venere, con $-4.6$, è più luminosa di Sirio, con $-1.5$?
:::

::: exercise exr:lsc-choir {level=2}
Un cantante produce 70 dB nel punto in cui si trova un ascoltatore. Quanti cantanti uguali producono insieme 80 dB? Quanti ne producono 90? Spiega perché un coro di 50 non suona 50 volte più forte di un cantante solo.
:::

::: exercise exr:lsc-distance {level=2}
Un altoparlante produce 100 dB a 2 m. Trova il livello a 20 m e a 8 m. A che distanza il livello è 80 dB?
:::

::: exercise exr:lsc-safe {level=2}
Il tempo giornaliero sicuro di ascolto è di 8 ore a 85 dB, e si dimezza per ogni 3 dB in più. Dimostra che il tempo sicuro al livello $L$ è $t = 8 \cdot 2^{-(L - 85)/3}$ ore. Trovalo a 100 dB e a 94 dB. A che livello il tempo sicuro è 2 minuti?
:::

::: exercise exr:lsc-dilute {level=2}
Un acido ha pH 2. Quanti litri di acqua devi aggiungere a 1 litro di acido per arrivare a pH 3? E a pH 4? Supponiamo che l'acido ceda tutti i suoi ioni idrogeno all'acqua.
:::

::: exercise exr:lsc-mix {level=2}
Mescoli 1 litro di una soluzione di pH 3 con 1 litro di una soluzione di pH 5, entrambe acide, senza reazione tra loro. Trova il pH della miscela.
:::

::: exercise exr:lsc-energy {level=2}
1. Di quanto cresce la magnitudo quando l'energia di un terremoto raddoppia? Quando viene moltiplicata per 1000?
2. Quanti terremoti di magnitudo 6 liberano insieme l'energia di un terremoto di magnitudo 8?
:::

::: exercise exr:lsc-cents {level=2}
Trova l'intervallo del rapporto $\frac54$ in cent, e confrontalo con 4 semitoni di un pianoforte. Quanti semitoni ci sono da 440 Hz a 1000 Hz?
:::

::: exercise exr:lsc-mean {level=3}
Siano $a, b > 0$. Dimostra che $\sqrt{ab} \le \frac{a + b}{2}$, con uguaglianza solo per $a = b$. Che cosa dice questo sul punto medio tra due segni su una scala logaritmica e su una retta ordinaria?
:::

::: exercise exr:lsc-quake-law {level=3}
Usa i conteggi arrotondati della @fig:lsc-count: circa $N = 1500$ terremoti di magnitudo da 5 a 5.9 ogni anno, e 10 volte meno per ogni passo in su.
1. Stima il numero di terremoti di magnitudo da 4 a 4.9 ogni anno.
2. Per la @prop:lsc-energy, ogni terremoto della classe successiva ha circa 32 volte l'energia. Dimostra che l'energia totale di una classe è circa 3.2 volte quella totale della classe inferiore. Quale classe libera più energia in un anno?
:::

::: exercise exr:lsc-weak-acid {level=3}
Uno studente dice: «L'acido cloridrico di $10^{-8}$ mol/L ha pH $-\log 10^{-8} = 8$, quindi è una base.» Spiega l'errore. Usa la formula $[\mathrm{H}^+] = \frac{c}{2} + \sqrt{\frac{c^2}{4} + 10^{-14}}$ della @sec:lsc-ph per trovare il pH.
:::

## Parliamone

1. Molti interpretano «un terremoto di magnitudo 8» come due volte peggio di uno di «magnitudo 4». Trova un'altra notizia che usa una scala logaritmica, e valuta se la spiegazione data è chiara.
2. Perché l'orecchio e l'occhio giudicano rapporti e non differenze? Che cosa andrebbe male, in un mondo di suoni da $10^{-12}$ a $10\ \mathrm{W/m^2}$ se giudicassero differenze?
3. Il decibel usa $10 \log$, il pH usa $-\log$ e la scala delle stelle usa $-2.5 \log$. Inventa una scala logaritmica per qualcosa che puoi misurare, come la popolazione delle città o il prezzo delle case. Scegli il suo riferimento e il suo passo, e spiega perché.
