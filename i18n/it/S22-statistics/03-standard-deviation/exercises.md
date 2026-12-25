---
title: Esercizi
source: content/S22-statistics/03-standard-deviation/exercises.md
source_hash: "0e347944"
translator: agent
reviewed_by: ""
---

::: exercise exr:sdv-rms-list {level=1}
Trova la media quadratica dei numeri $-2$, 2, $-2$, 2 e dei numeri 0, 0, 0, 4. Quale lista ha la media quadratica maggiore, e quale ha la media dei valori assoluti maggiore?
:::

::: exercise exr:sdv-small {level=1}
Trova la media e la deviazione standard di ogni lista.

(a) 5, 5, 5, 5. (b) 4, 6, 8, 10, 12. (c) 0, 10.
:::

::: exercise exr:sdv-guess {level=1}
I bambini di una scuola primaria hanno età comprese tra 6 e 11 anni. Quale numero è la deviazione standard più probabile delle loro età: 0.2 anni, 2 anni o 20 anni? Spiega senza fare calcoli.
:::

::: exercise exr:sdv-bonus {level=1}
Un compito ha media dei voti 58 e deviazione standard 11. Indica la nuova media e la nuova deviazione standard in ogni caso.

(a) A ogni voto si aggiungono 7 punti. (b) Ogni voto viene moltiplicato per 1.5. (c) Ogni voto $x$ diventa $100 - x$.
:::

::: exercise exr:sdv-cheb-read {level=1}
Per la disuguaglianza di Čebyšëv, quale percentuale di una lista qualsiasi si trova, al massimo, a 3 o più deviazioni standard dalla media? E quale percentuale si trova, almeno, entro 1.5 deviazioni standard?
:::

::: exercise exr:sdv-buttons {level=1}
Trova $\sigma$ e $s$ per la lista 2, 4, 6. Quale tasto della calcolatrice dà il numero maggiore?
:::

::: exercise exr:sdv-table {level=2}
Un'indagine su 20 famiglie dà il numero di figli: 5 famiglie non ne hanno, 8 ne hanno uno, 5 ne hanno due e 2 ne hanno tre. Trova la media e la deviazione standard del numero di figli per famiglia con la scorciatoia.
:::

::: exercise exr:sdv-add-mean {level=2}
Una lista di 9 valori ha media 30 e deviazione standard 4. Si aggiunge un decimo valore, 30. Trova la nuova media e la nuova deviazione standard.
:::

::: exercise exr:sdv-cheb-count {level=2}
Una lista di 200 valori ha media 50 e deviazione standard 10.

(a) Quanti valori, al massimo, si trovano fuori dall'intervallo da 30 a 70, contando gli estremi come esterni?

(b) Quanti valori, al massimo, si trovano a distanza 15 o più dalla media?
:::

::: exercise exr:sdv-q-min {level=2}
Per la lista 3, 5, 10, calcola $\frac13 \sum (x_i - c)^2$ per $c = 0$, 5 e 6 direttamente. Poi verifica le tre risposte con la @prop:sdv-min.
:::

::: exercise exr:sdv-sample-est {level=2}
Un campione di 5 mele ha masse 152, 160, 147, 171 e 155 g. Trova la media del campione e $s$. Poi trova $\sigma$, e indica quale numero stima la deviazione standard della massa di tutte le mele del raccolto.
:::

::: exercise exr:sdv-ozone-k {level=2}
Le letture dell'ozono hanno media 42.1 ppb e deviazione standard 32.8 ppb. La lettura più alta è 168 ppb. Di quante deviazioni standard supera la media? Che cosa dice la disuguaglianza di Čebyšëv sul numero di letture altrettanto o più distanti dalla media, tra le 116?
:::

::: exercise exr:sdv-two-groups {level=3}
Due classi di 10 studenti ciascuna hanno media dei voti 60 e 70, e tutte e due hanno deviazione standard 5. Trova la media e la deviazione standard di tutti i 20 voti.
:::

::: exercise exr:sdv-range {level=3}
Una lista ha valore minimo $a$ e valore massimo $b$. Dimostra che $\sigma \leq \frac{b - a}{2}$. Dai un esempio di lista per cui vale l'uguaglianza.
:::

::: exercise exr:sdv-sharp {level=3}
Sia $k \geq 1$ un numero per cui $2k^2$ è un numero intero. Trova una lista la cui frazione di valori a distanza almeno $k$ deviazioni standard dalla media sia esattamente $\frac{1}{k^2}$.
:::

::: exercise exr:sdv-largest {level=3}
Dimostra che in ogni lista qualche valore si trova ad almeno una deviazione standard dalla media, cioè $|x_i - \bar{x}| \geq \sigma$ per un certo $i$.
:::

::: exercise exr:sdv-bienayme {level=4 source=bienayme1853}
Bienaymé enunciò la disuguaglianza con una distanza $t$ al posto di $k\sigma$.

(a) Dimostra che al massimo la frazione $\frac{\sigma^2}{t^2}$ di una lista si trova a distanza $t > 0$ o maggiore dalla media.

(b) Le 299 attese del geyser hanno varianza 192.3. Che cosa dà (a) per le attese che differiscono dalla media 72.3 di 30 minuti o più? Le attese variano da 43 a 108 minuti; quante attese di questo tipo ci sono in realtà?

(c) Spiega perché il limite in (a) è debole per questi dati.
:::

## Parliamone

1. Spiega a un amico perché la deviazione standard eleva al quadrato gli scarti, e poi perché ne prende la radice quadrata. Usa la lista 1, 2, 4, 7, 11 e la @fig:sdv-squares.
2. Trova i due tasti della deviazione standard sulla tua calcolatrice o in un foglio di calcolo. Provali sulla lista 1, 2, 3, e spiega alla classe quale dei due dà 0.816 e perché.
3. Un piccolo progetto con dati reali. Prendi le temperature massime giornaliere di un mese, in gradi Celsius, per due città da un servizio meteorologico nazionale. Calcola la media e la deviazione standard per ogni città. Indica quale città ha il clima più stabile, e calcola quale percentuale dei giorni rientra entro una e entro due deviazioni standard dalla media.
