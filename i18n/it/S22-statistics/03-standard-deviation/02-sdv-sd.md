---
title: "La deviazione standard di una lista"
source: content/S22-statistics/03-standard-deviation/02-sdv-sd.md
source_hash: "4415737d"
translator: agent
reviewed_by: ""
---

La media quadratica degli scarti misura di quanto, tipicamente, i valori di una lista si allontanano dalla loro media. È la misura di dispersione più usata, e ha un nome proprio.

## La definizione

::: definition def:sdv-sd (Deviazione standard)
Sia $x_1, \ldots, x_n$ una lista con media $\bar{x}$. La **varianza di una lista** è la media dei quadrati dei suoi scarti, e la **deviazione standard di una lista** è la radice quadrata della sua varianza:
$$ \sigma = \sqrt{\frac{1}{n} \sum_{i=1}^{n} (x_i - \bar{x})^2} . $$
:::

Quindi la deviazione standard è la media quadratica degli scarti, e la varianza è $\sigma^2$. La deviazione standard ha le unità dei dati: minuti per le attese, parti per miliardo per l'ozono. La varianza ha unità quadrate, come i minuti quadrati, per questo nelle relazioni si dà la deviazione standard.

Quando la lista è un'intera popolazione, indichiamo la sua media con $\mu$ al posto di $\bar{x}$. Allora $\sigma = \sqrt{\frac{1}{n} \sum_{i=1}^{n} (x_i - \mu)^2}$. Il simbolo $\bar{x}$ resta per la media di un campione, che stima $\mu$. La Sezione 5 torna sui campioni.

::: example ex:sdv-small (Due liste piccole)
La lista 1, 2, 3 ha media 2 e scarti $-1$, 0 e 1. La varianza è $\frac{1 + 0 + 1}{3} = \frac23$ e la deviazione standard è $\sqrt{2/3} \approx 0.816$. La lista 1, 2, 4, 7, 11 ha deviazione standard $\sqrt{13.2} \approx 3.63$, per l'@ex:sdv-rms.
:::

Per le 299 attese di Old Faithful, un computer dà $\sigma \approx 13.9$ minuti. Un'attesa tipica differisce dalla media, 72.3 minuti, di circa 14 minuti. Alcune attese differiscono di più, molte di meno. Nella maggior parte delle liste, la maggior parte dei valori si trova entro 2 deviazioni standard dalla media, e la Sezione 4 dimostra una forma precisa di questo fatto.

::: proposition prop:sdv-zero (Quando la deviazione standard è 0)
La deviazione standard di una lista è 0 esattamente quando tutti i suoi valori sono uguali.
:::

::: proof
Se tutti i valori sono uguali a $c$, allora $\bar{x} = c$, ogni scarto è 0, e quindi $\sigma = 0$. Viceversa, se $\sigma = 0$, allora $\sum (x_i - \bar{x})^2 = 0$. Una somma di numeri non negativi è 0 solo quando ciascuno di essi è 0. Quindi $x_i = \bar{x}$ per ogni $i$.
:::

## Una scorciatoia

Per una lista lunga, calcolare gli scarti è noioso. La formula seguente richiede solo la somma dei valori e la somma dei loro quadrati.

::: proposition prop:sdv-shortcut (La scorciatoia per la varianza)
Per ogni lista,
$$ \sigma^2 = \frac{1}{n} \sum_{i=1}^{n} x_i^2 - \bar{x}^2 . $$
A parole: la varianza è la media dei quadrati meno il quadrato della media.
:::

::: proof
Sviluppiamo il quadrato e usiamo le regole per le somme di S20:
$$ \frac{1}{n} \sum_{i=1}^{n} (x_i - \bar{x})^2 = \frac{1}{n} \sum_{i=1}^{n} x_i^2 - 2\bar{x} \cdot \frac{1}{n} \sum_{i=1}^{n} x_i + \frac{1}{n} \cdot n \bar{x}^2 . $$
Il termine centrale è $-2\bar{x} \cdot \bar{x}$, e l'ultimo termine è $\bar{x}^2$. Insieme danno $-\bar{x}^2$.
:::

Poiché $\sigma^2 \geq 0$, la proposizione mostra anche che la media dei quadrati è maggiore o uguale al quadrato della media.

::: example ex:sdv-shortcut (I tempi d'attesa con la scorciatoia)
Per i 299 tempi d'attesa, la media dei quadrati è circa 5421.666 e la media è circa 72.3144. Quindi $\sigma^2 \approx 5421.666 - 72.3144^2 \approx 192.30$ e $\sigma \approx 13.87$ minuti.
:::

## Una tabella di frequenze

I dati si presentano spesso in una tabella: i valori distinti $v_1, \ldots, v_k$ con le frequenze $f_1, \ldots, f_k$, dove $f_1 + \cdots + f_k = n$. Allora la media è la media ponderata $\bar{x} = \frac{1}{n} \sum_{j=1}^{k} f_j v_j$ del Capitolo 2, e la deviazione standard ha una forma analoga.

::: proposition prop:sdv-table (La deviazione standard da una tabella)
Per una lista data dai valori $v_j$ con le frequenze $f_j$,
$$ \sigma^2 = \frac{1}{n} \sum_{j=1}^{k} f_j (v_j - \bar{x})^2 = \frac{1}{n} \sum_{j=1}^{k} f_j v_j^2 - \bar{x}^2 . $$
:::

::: proof
Nella somma $\sum_{i=1}^{n} (x_i - \bar{x})^2$, i $f_j$ valori uguali a $v_j$ danno ciascuno il termine $(v_j - \bar{x})^2$. Insieme danno $f_j (v_j - \bar{x})^2$. Si ottiene la prima forma. Allo stesso modo, $\sum_{i} x_i^2 = \sum_{j} f_j v_j^2$, e la @prop:sdv-shortcut dà la seconda forma.
:::

::: example ex:sdv-grouped (La deviazione standard dalle attese raggruppate)
Nell'@ex:dst-geyser-table le attese sono raggruppate in classi di 10 minuti con frequenze 16, 60, 32, 81, 90, 19 e 1. Poni ogni attesa al centro della sua classe: 45, 55, ..., 105. Allora $\frac{1}{299} \sum f_j v_j^2 = \frac{1637475}{299} \approx 5476.51$ e la media è circa 72.69. Quindi $\sigma^2 \approx 5476.51 - 72.69^2 \approx 192.33$ e $\sigma \approx 13.87$ minuti. Il valore coincide con la vera deviazione standard fino a due cifre decimali. Per altre tabelle la stima può essere meno precisa, perché i valori non si trovano esattamente al centro delle classi.
:::

::: pitfall pit:sdv-rounding (Gli arrotondamenti nella scorciatoia)
La scorciatoia sottrae due numeri grandi quasi uguali, quindi piccoli errori su questi numeri diventano grandi errori in $\sigma^2$. Con la media arrotondata a 72.3, le attese danno $5421.67 - 72.3^2 = 194.38$, e $\sigma \approx 13.94$. Tieni molte cifre della media, oppure usa gli scarti.
:::

::: check chk:sdv-sd
1. Trova la media e la deviazione standard di 2, 4, 4, 4, 5, 5, 7, 9.
2. Usa la scorciatoia per trovare la deviazione standard di 10, 11, 12, 13, 14.
3. La deviazione standard di una lista può essere maggiore del più grande scarto in valore assoluto? Spiega.
:::
