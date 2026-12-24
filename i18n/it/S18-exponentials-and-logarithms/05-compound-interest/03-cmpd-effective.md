---
title: "Confrontare offerte: il tasso effettivo"
source: content/S18-exponentials-and-logarithms/05-compound-interest/03-cmpd-effective.md
source_hash: "5ad1abf7"
translator: agent
reviewed_by: ""
---

Tre banche propongono un conto di risparmio. La banca A paga il 6% l'anno, accreditato mensilmente. La banca B paga il 6.1% l'anno, accreditato una volta l'anno. La banca C paga il 6.05% l'anno, accreditato trimestralmente. I tassi nominali sono diversi e anche i periodi, quindi non possiamo confrontare le offerte dai loro tassi. Ci serve, per ogni offerta, un numero che dica quanto rende in un anno intero.

## Il tasso annuo effettivo

::: definition def:cmpd-effective (Tasso annuo effettivo)
Il **tasso annuo effettivo** di un'offerta è il tasso $i$ che, con interesse accreditato una volta l'anno, dà dopo un anno lo stesso importo dell'offerta. Per il tasso annuo $r$ accreditato $n$ volte l'anno,
$$ i = \left(1 + \frac{r}{n}\right)^n - 1. $$
:::

La formula segue dalla @prop:cmpd-periods con $t = 1$: l'offerta trasforma $P$ in $P\left(1 + \frac{r}{n}\right)^n$, e il tasso $i$ accreditato una volta l'anno trasforma $P$ in $P(1 + i)$. I due importi sono uguali per il valore di $i$ nella definizione. Per $n = 1$ il tasso effettivo coincide con il tasso nominale. Per $n \ge 2$ è maggiore, per la @prop:cmpd-split.

Il tasso effettivo non descrive solo un anno. Descrive ogni numero intero di anni.

::: proposition prop:cmpd-effective-years (Un tasso per tutti gli anni)
Sia $i$ il tasso annuo effettivo del tasso annuo $r$ accreditato $n$ volte l'anno. Dopo $t$ anni interi l'offerta trasforma $P$ in $P(1 + i)^t$.
:::

::: proof
Per la @prop:cmpd-periods e la proprietà della potenza di potenza di potenza, l'importo dopo $t$ anni è
$$ P\left(1 + \frac{r}{n}\right)^{nt} = P\left(\left(1 + \frac{r}{n}\right)^{n}\right)^{t} = P(1 + i)^t. $$
:::

Quindi due offerte con lo stesso tasso effettivo danno lo stesso importo dopo ogni anno intero. Per confrontare le offerte, confrontiamo i loro tassi effettivi.

::: example ex:cmpd-three-banks (Le tre banche)
Trova i tassi effettivi delle tre offerte all'inizio della sezione e scegli la migliore.

Banca A: $i = 1.005^{12} - 1 \approx 0.06168$, cioè il 6.168%. Banca B: $i = 0.061$, cioè il 6.1%. Banca C: $i = \left(1 + \frac{0.0605}{4}\right)^4 - 1 \approx 0.06189$, cioè il 6.189%. La banca C è la migliore, poi la banca A, poi la banca B. Il tasso nominale più alto, quello della banca B, corrisponde all'offerta peggiore. La @fig:cmpd-offers mostra i tre tassi.
:::

::: figure fig:cmpd-offers {fig=s18-cmpd-offers width=0.9}
Le tre offerte dell'@ex:cmpd-three-banks. Ogni coppia di barre mostra il tasso nominale (chiaro) e il tasso annuo effettivo (scuro), in percentuale. L'asse verticale parte da 5.9% per mostrare le piccole differenze.
:::

Le differenze sembrano piccole: su 1000 per un anno, la banca C paga circa 0.89 in più della banca B. Su somme maggiori e per molti anni crescono. Su 50 000 per 20 anni gli importi sono $50\,000 \cdot 1.06189^{20} \approx 166\,162$ alla banca C e $50\,000 \cdot 1.061^{20} \approx 163\,410$ alla banca B.

## Prestiti e carte

Lo stesso tasso lavora contro di te quando prendi in prestito. Una carta di credito applica il 2% al mese sul denaro che devi. Il suo tasso nominale è $12 \cdot 2 = 24$ % l'anno. Il suo tasso effettivo è
$$ i = 1.02^{12} - 1 \approx 0.2682, $$
cioè circa il 26.8%. Un debito di 1000 che non paghi cresce a circa 1268 in un anno. La @fig:cmpd-card mostra il debito mese per mese.

::: figure fig:cmpd-card {fig=s18-cmpd-card width=0.85}
Un debito di 1000 su una carta al 2% al mese, per 24 mesi. I punti sono $1000 \cdot 1.02^m$ dopo $m$ mesi. La linea tratteggiata è il debito con interesse semplice del 24% l'anno. Dopo 24 mesi il debito è circa 1608, contro 1480 con interesse semplice.
:::

::: pitfall pit:cmpd-months-add (I tassi mensili non si sommano)
«L'1% al mese fa il 12% l'anno.» I mesi si moltiplicano, quindi l'1% al mese è $1.01^{12} - 1 \approx 12.68$ % l'anno. Nella direzione opposta, un tasso effettivo del 12% l'anno non corrisponde all'1% al mese. Corrisponde a $1.12^{1/12} - 1 \approx 0.949$ % al mese, un po' meno.
:::

## Da un tasso annuo a un tasso mensile

Una banca deve talvolta calcolare gli interessi per una frazione di anno, partendo da un tasso effettivo $i$ già fissato. Per ogni mese usa il tasso $j$ con $(1 + j)^{12} = 1 + i$, così che dodici mesi diano un anno. Con l'[[rational-exponent|esponente razionale]] $\frac{1}{12}$,
$$ j = (1 + i)^{1/12} - 1. $$
Per $i = 5$ %, $j = 1.05^{1/12} - 1 \approx 0.4074$ %. Allora il fattore per $t$ anni è $(1 + i)^t$ anche quando $t$ è una frazione come $\frac{7}{12}$: sette mesi danno $(1 + j)^7 = (1 + i)^{7/12}$. Allo stesso modo un [[real-exponent|esponente reale]] $t$ dà il modello $P(1 + i)^t$ per ogni istante $t \ge 0$.

::: check chk:cmpd-effective
1. Trova il tasso annuo effettivo dell'8% l'anno, accreditato trimestralmente.
2. Quale offerta è migliore, il 4.9% accreditato mensilmente o il 5% accreditato una volta l'anno?
3. Un prestito costa l'1.5% al mese. Trova il suo tasso annuo effettivo.
4. Un conto ha il tasso effettivo del 6% l'anno. Trova il montante di 2000 dopo 9 mesi.
:::
