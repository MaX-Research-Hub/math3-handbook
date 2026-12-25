---
title: Dimostrazioni per induzione
source: content/F1-proofs/07-induction/02-induction-proofs.md
source_hash: "bee4c3cb"
translator: agent
reviewed_by: ""
---

Un maestro di scuola chiese un giorno a una classe di sommare i numeri da 1 a 100, per tenerli occupati. Un bambino di nove anni, Carl Friedrich Gauss, scrisse subito la risposta 5050. Un modo per ottenere la risposta è un disegno. Costruisci una scala con colonne di $1, 2, \dots, n$ quadratini. Una seconda copia, capovolta, si incastra sulla prima, e insieme formano un rettangolo di $n$ per $n + 1$ quadratini, come nella @fig:gauss-staircase. Quindi il doppio della somma è $n(n + 1)$, e per $n = 100$ la somma è $100 \cdot 101 / 2 = 5050$.

::: figure fig:gauss-staircase {fig=f1-gauss-staircase width=0.4}
Per $n = 5$: la scala colorata ha $1 + 2 + 3 + 4 + 5$ quadratini, e quella bianca è la stessa scala capovolta. Insieme riempiono un rettangolo di $5 \cdot 6 = 30$ quadratini, quindi $1 + 2 + 3 + 4 + 5 = 15$.
:::

Il disegno convince, ma mostra un solo valore di $n$. L'induzione lo trasforma in una dimostrazione valida per ogni $n$.

## Somme

::: proposition prop:gauss-sum (La somma dei primi n numeri)
Per ogni $n \geq 1$,
$$ 1 + 2 + \dots + n = \frac{n(n + 1)}{2} . $$
:::

::: proof
Usiamo l'induzione a partire da $n = 1$ (@cor:ind-start-at-m). Sia $P(n)$ l'equazione della proposizione.

Caso base. Per $n = 1$ il membro di sinistra è 1 e il membro di destra è $1 \cdot 2 / 2 = 1$.

Passo induttivo. Sia $k \geq 1$ e supponiamo che $1 + 2 + \dots + k = k(k + 1)/2$. Aggiungi $k + 1$ a entrambi i membri:
$$ 1 + 2 + \dots + k + (k + 1) = \frac{k(k + 1)}{2} + (k + 1) = \frac{k(k + 1) + 2(k + 1)}{2} = \frac{(k + 1)(k + 2)}{2} . $$
Questo è $P(k + 1)$. Per induzione, $P(n)$ vale per ogni $n \geq 1$.
:::

::: lean prop:gauss-sum
:::

Il passo induttivo presenta uno schema che ritorna nella maggior parte delle dimostrazioni sulle somme. La somma fino a $k + 1$ è la somma fino a $k$ più un termine in più. L'ipotesi induttiva sostituisce la somma fino a $k$ con la sua formula, e poi l'algebra porta il risultato nella forma della formula per $k + 1$. Scrivi l'obiettivo $P(k + 1)$ prima di cominciare con l'algebra, così sai dove l'algebra deve arrivare.

::: example ex:ind-odd-sum (La somma dei numeri dispari)
Dimostriamo la regolarità della @sec:natural-numbers: per ogni $n \geq 1$,
$$ 1 + 3 + 5 + \dots + (2n - 1) = n^2 . $$
Caso base: per $n = 1$ entrambi i membri valgono 1. Passo induttivo: sia $k \geq 1$  e supponiamo che $1 + 3 + \dots + (2k - 1) = k^2$. Il numero dispari successivo è $2(k + 1) - 1 = 2k + 1$, e
$$ 1 + 3 + \dots + (2k - 1) + (2k + 1) = k^2 + 2k + 1 = (k + 1)^2 . $$
Questo è l'enunciato per $k + 1$. La @fig:odd-squares mostra il passo: il numero dispari $2k + 1$ è una forma a L che trasforma un quadrato di lato $k$ in un quadrato di lato $k + 1$.
:::

::: figure fig:odd-squares {fig=f1-odd-squares width=0.38}
I numeri dispari come forme a L. La forma a L con $2k + 1$ quadratini completa un quadrato $k$ per $k$ in un quadrato $(k + 1)$ per $(k + 1)$, quindi $1 + 3 + 5 + 7 + 9 = 5^2$.
:::

::: proposition prop:finite-geometric-sum (La somma geometrica finita)
Sia $r$ un numero reale con $r \neq 1$. Per ogni $n \in \mathbb{N}$,
$$ 1 + r + r^2 + \dots + r^n = \frac{r^{n+1} - 1}{r - 1} . $$
:::

::: proof
Caso base. Per $n = 0$ il membro di sinistra è $1$, e il membro di destra è $(r - 1)/(r - 1) = 1$, poiché $r \neq 1$.

Passo induttivo. Sia $k \in \mathbb{N}$ e supponiamo la formula per $k$. Allora
$$ 1 + r + \dots + r^k + r^{k+1} = \frac{r^{k+1} - 1}{r - 1} + r^{k+1} = \frac{r^{k+1} - 1 + r^{k+2} - r^{k+1}}{r - 1} = \frac{r^{k+2} - 1}{r - 1} , $$
che è la formula per $k + 1$. Per induzione, la formula vale per ogni $n \in \mathbb{N}$.
:::

Per $r = 2$ la proposizione dà $1 + 2 + 4 + \dots + 2^n = 2^{n+1} - 1$. Per $r = \tfrac12$ dà $1 + \tfrac12 + \dots + \tfrac{1}{2^n} = 2 - \tfrac{1}{2^n}$, che è minore di 2 per ogni $n$, per grande che sia.

## Disuguaglianze

Per una disuguaglianza, il passo induttivo ha una catena di disuguaglianze al posto di una catena di uguaglianze, e ogni anello della catena ha bisogno di un motivo.

::: proposition prop:bernoulli-inequality (Disuguaglianza di Bernoulli)
Sia $x$ un numero reale con $x \geq -1$. Per ogni $n \in \mathbb{N}$,
$$ (1 + x)^n \geq 1 + nx . $$
:::

::: proof
Caso base. Per $n = 0$ entrambi i membri valgono 1.

Passo induttivo. Sia $k \in \mathbb{N}$ e supponiamo che $(1 + x)^k \geq 1 + kx$. Poiché $x \geq -1$, il numero $1 + x$ è maggiore o uguale a 0, quindi possiamo moltiplicare entrambi i membri dell'ipotesi induttiva per esso senza cambiare il verso della disuguaglianza:
$$ (1 + x)^{k+1} = (1 + x)^k (1 + x) \geq (1 + kx)(1 + x) = 1 + (k + 1)x + kx^2 \geq 1 + (k + 1)x . $$
L'ultimo passo usa $kx^2 \geq 0$. Questo è l'enunciato per $k + 1$.
:::

La dimostrazione usa l'ipotesi $x \geq -1$ in un punto, per moltiplicare una disuguaglianza per $1 + x$. Senza questa ipotesi l'enunciato può essere falso: per $x = -3$ e $n = 5$ il membro di sinistra è $(-2)^5 = -32$ e il membro di destra è $1 - 15 = -14$.

## Divisibilità

::: example ex:ind-divisibility (Un fatto di divisibilità)
Dimostriamo che 3 divide $4^n - 1$ per ogni $n \in \mathbb{N}$. I primi valori sono $0, 3, 15, 63, 255$, e ciascuno è un multiplo di 3.

Caso base: $4^0 - 1 = 0 = 3 \cdot 0$.

Passo induttivo: sia $k \in \mathbb{N}$  e supponiamo che $4^k - 1 = 3m$ per un intero $m$. Scriviamo $4^{k+1} - 1$ in modo che vi compaia $4^k - 1$:
$$ 4^{k+1} - 1 = 4 \cdot 4^k - 1 = 4(4^k - 1) + 3 = 4 \cdot 3m + 3 = 3(4m + 1) . $$
Quindi 3 divide $4^{k+1} - 1$.
:::

## Un ricoprimento

L'induzione non serve solo per le formule. Prendi una scacchiera di $2^n$ per $2^n$ quadratini e togline uno, in una posizione qualsiasi. Riesci a coprire il resto con pezzi a forma di L di tre quadratini, i tromini a L, senza sovrapposizioni e senza spazi vuoti?

::: proposition prop:ind-tromino (Ricoprimenti con tromini)
Per ogni $n \geq 1$ e per ogni quadratino di una scacchiera di $2^n$ per $2^n$ quadratini, la scacchiera con quel quadratino rimosso può essere ricoperta con tromini a L.
:::

::: proof
Usiamo l'induzione su $n$. Sia $P(n)$ l'enunciato «per ogni quadratino della scacchiera $2^n$ per $2^n$, la scacchiera senza quel quadratino può essere ricoperta».

Caso base. Una scacchiera 2 per 2 senza un quadratino è un tromino a L.

Passo induttivo. Sia $k \geq 1$ e supponiamo $P(k)$. Prendiamo una scacchiera di $2^{k+1}$ per $2^{k+1}$ quadratini con un quadratino rimosso. Dividiamo la scacchiera in quattro quarti di $2^k$ per $2^k$ quadratini. Il quadratino rimosso si trova in un quarto. Mettiamo un tromino al centro della scacchiera in modo che copra un quadratino di ciascuno degli altri tre quarti, quello nell'angolo che tocca il centro. Ora ognuno dei quattro quarti è una scacchiera $2^k$ per $2^k$ con un quadratino mancante o coperto. Per l'ipotesi induttiva, ogni quarto può essere ricoperto. I quattro ricoprimenti e il tromino centrale ricoprono la scacchiera. Questo dimostra $P(k + 1)$.
:::

La @fig:tromino-tiling mostra la dimostrazione all'opera. L'ipotesi induttiva viene usata quattro volte, per buchi in quattro posizioni diverse. Ecco perché $P(n)$ dice «per ogni quadratino». Un enunciato più debole su un buco in un angolo fisso non darebbe ai quarti quello che serve, poiché tre dei loro buchi sono al centro della scacchiera. Qui un enunciato più forte è più facile da dimostrare di uno più debole, perché fornisce un'ipotesi induttiva più forte.

::: figure fig:tromino-tiling {fig=f1-tromino-tiling width=1.0}
Ricoprimenti di scacchiere con un quadratino rimosso (nero). (b) La scacchiera 4 per 4 è divisa in quattro quarti; il tromino colorato al centro copre un quadratino in ogni quarto senza il buco, e ogni quarto è allora il caso (a). (c) La scacchiera 8 per 8 usa (b) quattro volte. La scacchiera di $2^n$ per $2^n$ quadratini richiede $(4^n - 1)/3$ tromini, e l'@ex:ind-divisibility mostra che questo è un numero intero.
:::

## Come scrivere una dimostrazione per induzione

In questo capitolo scriviamo ogni dimostrazione in quest'ordine.

1. Di' che la dimostrazione è per induzione, e su quale variabile. Scrivi l'enunciato $P(n)$ se non è evidente dall'enunciato stesso.
2. Caso base: dimostra $P(0)$, oppure $P(m)$ per il primo numero $m$ dell'enunciato.
3. Passo induttivo: «Sia $k \geq m$  e supponiamo $P(k)$.» Scrivi esplicitamente cosa afferma $P(k)$. Poi dimostra $P(k + 1)$, e di' dove usi l'ipotesi induttiva.
4. Concludi: «Per induzione, $P(n)$ vale per ogni $n \geq m$.»

Nel passo induttivo, $k$ è un numero fisso ma arbitrario. Non supporre l'enunciato per tutti i $k$, poiché quello è proprio l'enunciato che vuoi dimostrare.

::: pitfall pit:ind-horses
Ecco una falsa dimostrazione che tutti i cavalli hanno lo stesso colore. Sia $P(n)$ l'enunciato: «in ogni insieme di $n$ cavalli, tutti i cavalli hanno lo stesso colore». $P(1)$ è vero. Supponi $P(k)$ e prendi un insieme di $k + 1$ cavalli $h_1, \dots, h_{k+1}$. Senza $h_{k+1}$ ci sono $k$ cavalli, che hanno un solo colore per $P(k)$. Senza $h_1$ ci sono $k$ cavalli, che hanno anch'essi un solo colore. Un cavallo che appartiene a entrambi i gruppi mette in relazione i due colori, quindi tutti i $k + 1$ cavalli hanno lo stesso colore.

Il passo non vale per $k = 1$. I due gruppi sono $\{h_1\}$ e $\{h_2\}$, e non hanno nessun cavallo in comune, come mostra la @fig:horses-flaw. Il ragionamento «un cavallo in entrambi i gruppi» richiede $k \geq 2$. Quindi il passo induttivo dimostra $P(k) \Rightarrow P(k + 1)$ per ogni $k \geq 2$, ma non $P(1) \Rightarrow P(2)$, e la catena si spezza al primo anello. Verifica il tuo passo induttivo sul valore più piccolo di $k$ in cui lo usi.
:::

::: figure fig:horses-flaw {fig=f1-horses-flaw width=0.8}
I due gruppi della falsa dimostrazione. (a) Con quattro cavalli, il gruppo senza $h_4$ (linea continua) e il gruppo senza $h_1$ (linea tratteggiata) hanno in comune $h_2$ e $h_3$. (b) Con due cavalli i gruppi non hanno nessun cavallo in comune, quindi il passo da un cavallo a due non funziona.
:::

::: check chk:ind-proofs
1. Usa la @prop:finite-geometric-sum per calcolare $1 + 3 + 9 + \dots + 3^6$.
2. Dimostra per induzione che $2 + 4 + \dots + 2n = n(n + 1)$ per ogni $n \geq 1$. Poi deducilo dalla @prop:gauss-sum senza induzione.
3. Nella dimostrazione della @prop:bernoulli-inequality, dove si usa $x \geq -1$?
4. Quanti tromini a L servono per ricoprire una scacchiera 16 per 16 con un quadratino rimosso?
:::
