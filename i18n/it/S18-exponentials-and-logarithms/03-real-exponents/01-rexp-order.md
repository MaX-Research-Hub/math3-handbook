---
title: "Un esponente più grande dà una potenza più grande"
source: content/S18-exponentials-and-logarithms/03-real-exponents/01-rexp-order.md
source_hash: "6d53bc04"
translator: agent
reviewed_by: ""
---

Nel Capitolo 2 abbiamo dato un significato a $b^r$ per ogni base $b > 0$ e ogni esponente razionale $r$. Per esempio, $2^{1/2} = \sqrt{2} \approx 1.414$, $2^{2/3} = \sqrt[3]{4} \approx 1.587$ e $2^{3/4} = \sqrt[4]{8} \approx 1.682$. Gli esponenti crescono, $\frac{1}{2} < \frac{2}{3} < \frac{3}{4}$, e crescono anche le potenze. In questa sezione dimostriamo che ciò accade sempre quando la base è maggiore di 1. Questa regola d'ordine è lo strumento di tutto il capitolo.

## Le potenze di 2 a passi di un quarto

La @fig:rexp-ladder mostra le potenze $2^{k/4}$ per $k = -4, -3, \ldots, 8$. Ogni passo di $\frac{1}{4}$ verso destra moltiplica l'altezza per lo stesso numero $2^{1/4} \approx 1.189$, perché $2^{(k+1)/4} = 2^{k/4} \cdot 2^{1/4}$ per le proprietà delle potenze a esponente razionale. Un fattore maggiore di 1 rende ogni barra più alta della barra che la precede.

::: figure fig:rexp-ladder {fig=s18-rexp-ladder width=0.85}
Le potenze $2^{k/4}$ da $k = -4$ a $8$, come barre. Ogni barra è $2^{1/4} \approx 1.189$ volte la barra a sinistra. Quattro passi raddoppiano l'altezza: le barre in 0, 1 e 2 hanno altezze 1, 2 e 4.
:::

La figura suggerisce la regola. La dimostrazione richiede due passi. Prima mostriamo che una potenza razionale positiva di una base maggiore di 1 è maggiore di 1. Poi confrontiamo due potenze con il loro rapporto.

::: proposition prop:rexp-above-one (Potenze positive di una base maggiore di 1)
Sia $b > 1$ e sia $q > 0$ un numero razionale. Allora $b^q > 1$.
:::

::: proof
Scriviamo $q = \frac{m}{n}$ con numeri interi $m \ge 1$ e $n \ge 1$, e poniamo $c = b^{1/n}$, la [[nth-root|radice $n$-esima]] positiva di $b$. Supponiamo che $c \le 1$. Un prodotto di $n$ fattori positivi, ciascuno al massimo 1, è al massimo 1, quindi $c^n \le 1$. Ma $c^n = b > 1$, una contraddizione. Quindi $c > 1$. Allora $c^m$ è un prodotto di $m$ fattori maggiori di 1, e così $b^q = c^m > 1$.
:::

::: proposition prop:rexp-order (La regola d'ordine per gli esponenti razionali)
Sia $b > 1$ e siano $r < s$ numeri razionali. Allora $b^r < b^s$.
:::

::: proof
Il numero $s - r$ è razionale e positivo, quindi $b^{s - r} > 1$ per la @prop:rexp-above-one. Per la proprietà del prodotto per gli esponenti razionali, $b^s = b^r \cdot b^{s - r}$. Qui $b^r > 0$ e questo numero viene moltiplicato per un numero maggiore di 1. Quindi $b^s > b^r$.
:::

La @fig:rexp-order-proof mostra la dimostrazione con un disegno. Per passare dall'esponente $r$ all'esponente maggiore $s$ moltiplichiamo l'altezza per il fattore $b^{s - r}$, che è maggiore di 1.

::: figure fig:rexp-order-proof {fig=s18-rexp-order-proof width=0.7}
La dimostrazione della @prop:rexp-order per $b = 2$, $r = \frac{1}{2}$ e $s = \frac{3}{2}$. Il punto a $s$ è $2^{s - r} = 2$ volte più alto del punto a $r$.
:::

Nel linguaggio di S17, la regola dice che la funzione $r \mapsto b^r$ sull'insieme dei numeri razionali è [[increasing-function|crescente]] quando $b > 1$.

::: example ex:rexp-order-use
Qual è maggiore, $5^{0.7}$ o $5^{3/4}$? Poiché $0.7 = \frac{7}{10} < \frac{3}{4}$ e $5 > 1$, la regola d'ordine dà $5^{0.7} < 5^{3/4}$. Non abbiamo calcolato nessuna delle due potenze.
:::

## Basi comprese tra 0 e 1

Per una base $b$ con $0 < b < 1$, l'ordine si inverte. Le potenze di $\frac{1}{2}$ a passi di $\frac{1}{4}$ sono le barre della @fig:rexp-ladder lette da destra a sinistra, perché $\left(\frac{1}{2}\right)^r = 2^{-r}$.

::: proposition prop:rexp-order-small (La regola d'ordine per una base minore di 1)
Sia $0 < b < 1$ e siano $r < s$ numeri razionali. Allora $b^r > b^s$.
:::

::: proof
Poniamo $c = \frac{1}{b}$. Allora $c > 1$, e $b^r = c^{-r}$ e $b^s = c^{-s}$ per le proprietà delle potenze. Da $r < s$ segue $-s < -r$. Per la @prop:rexp-order applicata alla base $c$, $c^{-s} < c^{-r}$, cioè $b^s < b^r$.
:::

Per la base $b = 1$, ogni potenza è 1, quindi non c'è nessun ordine da stabilire. La @fig:rexp-two-bases mostra i due casi fianco a fianco.

::: figure fig:rexp-two-bases {fig=s18-rexp-two-bases width=1}
I punti $(r, b^r)$ per $r = \frac{k}{4}$ tra $-2$ e $2$. (a) Per $b = 2$ i punti crescono da sinistra a destra. (b) Per $b = \frac{1}{2}$ decrescono. Ogni figura è la simmetrica dell'altra rispetto all'asse $y$.
:::

::: pitfall pit:rexp-larger-exponent (Un esponente più grande dà sempre una potenza più grande)
Lan dice: «$0.5^3$ è maggiore di $0.5^2$, perché 3 è maggiore di 2». Ma $0.5^3 = 0.125$ e $0.5^2 = 0.25$. La regola «esponente più grande, potenza più grande» richiede una base maggiore di 1. Per una base compresa tra 0 e 1, l'esponente più grande dà la potenza più piccola.
:::

## Potenze uguali hanno esponenti uguali

La regola d'ordine ha una conseguenza utile. Due esponenti razionali diversi danno due potenze diverse, purché la base non sia 1.

::: proposition prop:rexp-equal (Potenze uguali, esponenti uguali)
Sia $b > 0$ con $b \ne 1$ e siano $r$ e $s$ numeri razionali con $b^r = b^s$. Allora $r = s$.
:::

::: proof
Supponiamo che $r \ne s$, diciamo $r < s$. Se $b > 1$, allora $b^r < b^s$ per la @prop:rexp-order. Se $0 < b < 1$, allora $b^r > b^s$ per la @prop:rexp-order-small. In entrambi i casi $b^r \ne b^s$, contro l'ipotesi. Quindi $r = s$.
:::

::: example ex:rexp-equal-use
Risolvi $8^r = 2^{5/2}$ con $r$ razionale. Poiché $8 = 2^3$, il membro di sinistra è $2^{3r}$. Per la @prop:rexp-equal, $3r = \frac{5}{2}$, quindi $r = \frac{5}{6}$.
:::

::: check chk:rexp-order
1. Senza calcolatrice, ordina i numeri $3^{0.6}$, $3^{2/3}$ e $3^{0.65}$ dal più piccolo al più grande.
2. Qual è maggiore, $0.8^{1/3}$ o $0.8^{1/2}$? Indica un motivo.
3. Trova il numero razionale $r$ tale che $9^r = 3^{-1/2}$.
4. Spiega perché $b^{1/3} > 1$ per ogni $b > 1$, seguendo la dimostrazione della @prop:rexp-above-one.
:::
