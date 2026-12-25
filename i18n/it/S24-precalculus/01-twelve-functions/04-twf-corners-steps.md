---
title: "Angoli e gradini"
source: content/S24-precalculus/01-twelve-functions/04-twf-corners-steps.md
source_hash: "c56cf6d3"
translator: agent
reviewed_by: ""
---

Due delle dodici funzioni sono definite da regole diverse su parti diverse della retta dei numeri: il valore assoluto e la parte intera. I loro grafici hanno un angolo e dei salti, ed entrambe sono utili nei modelli.

## Il valore assoluto

Il valore assoluto di S17 è definito a tratti, con due casi:
$$ |x| = \begin{cases} x & \text{se } x \ge 0, \\ -x & \text{se } x < 0. \end{cases} $$
È la distanza da $x$ a 0 sulla retta dei numeri. Il suo grafico, a sinistra della @fig:twf-abs-floor, è formato da due semirette: la retta $y = -x$ a sinistra dell'asse $y$ e la retta $y = x$ a destra. Si incontrano nell'origine formando un angolo. La funzione è definita per ogni numero reale, la sua immagine è l'insieme dei $y \ge 0$ e il suo unico zero è $x = 0$. Decresce per $x \le 0$ e cresce per $x \ge 0$.

::: figure fig:twf-abs-floor {fig=s24-twf-abs-floor width=0.95}
A sinistra, il grafico di $y = |x|$, con il suo angolo nell'origine. A destra, il grafico di $y = \lfloor x \rfloor$. Ogni gradino contiene il suo estremo sinistro (punto pieno) e non quello destro (punto vuoto).
:::

::: proposition prop:twf-abs-root (Il valore assoluto come radice)
Per ogni numero reale $x$, $|x| = \sqrt{x^2}$, e $|-x| = |x|$. Quindi il valore assoluto è pari.
:::

::: proof
Il numero $\sqrt{x^2}$ è il numero $y \ge 0$ con $y^2 = x^2$. Il numero $|x|$ è $\ge 0$, e $|x|^2 = x^2$, poiché $|x|$ è $x$ oppure $-x$. Quindi $|x| = \sqrt{x^2}$. Allora $|-x| = \sqrt{(-x)^2} = \sqrt{x^2} = |x|$.
:::

La parabola $y = x^2$ è arrotondata nel suo vertice, ma il grafico di $|x|$ ha una punta. Il Capitolo 9 misura quanto è ripido un grafico con la pendenza. Nella punta di $|x|$ la pendenza salta da $-1$ a 1, e in quel punto il grafico non ha una pendenza.

## La funzione parte intera

La parte intera di un numero reale $x$ è il più grande numero intero minore o uguale a $x$. Si scrive $\lfloor x \rfloor$. Per esempio, $\lfloor 2.7 \rfloor = 2$, $\lfloor 2 \rfloor = 2$ e $\lfloor -2.3 \rfloor = -3$. Sulla retta dei numeri, $\lfloor x \rfloor$ è il primo intero a sinistra di $x$, oppure $x$ stesso quando $x$ è un numero intero.

Il grafico di $\lfloor x \rfloor$, a destra della @fig:twf-abs-floor, è una scala. Sull'intervallo $n \le x < n + 1$ la funzione ha il valore costante $n$. A ogni intero il valore salta di 1. Il punto pieno all'estremo sinistro di ogni gradino mostra che $\lfloor n \rfloor = n$, e il punto vuoto all'estremo destro mostra che il gradino non contiene il punto $(n + 1, n)$.

::: proposition prop:twf-floor (Tra $x - 1$ e $x$)
Per ogni numero reale $x$,
$$ x - 1 < \lfloor x \rfloor \le x. $$
:::

::: proof
Sia $n = \lfloor x \rfloor$. Per definizione, $n \le x$. Il numero $n + 1$ è un intero maggiore di $n$, quindi non è $\le x$, poiché $n$ è il più grande intero con questa proprietà. Quindi $n + 1 > x$, cioè $n > x - 1$.
:::

Quindi la scala è compresa tra le rette $y = x - 1$ e $y = x$. La funzione parte intera è definita per ogni numero reale. La sua immagine è l'insieme di tutti gli interi. I suoi zeri sono i numeri $x$ con $0 \le x < 1$: gli zeri riempiono un intervallo. Non decresce mai: se $a < b$, allora $\lfloor a \rfloor \le \lfloor b \rfloor$. Ma non cresce in senso stretto, poiché è costante su ogni gradino.

::: pitfall pit:twf-floor-negative (La parte intera di un numero negativo)
La parte intera non è «il numero con i decimali tagliati». Per $2.7$ le due cose coincidono: entrambe danno 2. Per $-2.3$, tagliare i decimali dà $-2$, ma $-2 > -2.3$, quindi $-2$ non si trova a sinistra di $-2.3$. La parte intera è $\lfloor -2.3 \rfloor = -3$. Allo stesso modo, $\lfloor -0.5 \rfloor = -1$ mentre $\lfloor 0.5 \rfloor = 0$. Quindi la funzione parte intera non è né pari né dispari.
:::

## Arrotondamento

Per arrotondare un numero all'intero più vicino, si prende quello che dista meno, e si arrotonda per eccesso quando il numero si trova esattamente a metà. Con la funzione parte intera questo è un'unica formula:
$$ r(x) = \left\lfloor x + \tfrac{1}{2} \right\rfloor. $$

::: example ex:twf-round (Arrotondamento con la parte intera)
$r(1.3) = \lfloor 1.8 \rfloor = 1$, $r(1.7) = \lfloor 2.2 \rfloor = 2$, e $r(2.5) = \lfloor 3 \rfloor = 3$. Per la @prop:twf-floor, $x + \frac{1}{2} - 1 < r(x) \le x + \frac{1}{2}$, quindi $|r(x) - x| \le \frac{1}{2}$: l'arrotondamento sposta un numero al massimo di un mezzo. La @fig:twf-round mostra il grafico di $r$. È la scala della parte intera spostata a sinistra di $\frac{1}{2}$.
:::

::: figure fig:twf-round {fig=s24-twf-round width=0.55}
Il grafico di $r(x) = \lfloor x + \frac{1}{2} \rfloor$, l'arrotondamento all'intero più vicino. Ogni gradino va da $n - \frac{1}{2}$ a $n + \frac{1}{2}$, e resta entro $\frac{1}{2}$ dalla retta tratteggiata $y = x$.
:::

## Prezzi in base al peso

Molti prezzi aumentano a gradini. Un servizio postale può applicare una tariffa per ogni 20 g di peso di una lettera, e un blocco di 20 g appena iniziato conta per intero. Un parcheggio può applicare una tariffa per ogni ora iniziata.

::: example ex:twf-postage (Il prezzo di una lettera)
Una lettera costa 1.20 euro per ogni blocco iniziato di 20 g. Una lettera di 45 g inizia tre blocchi: da 0 a 20, da 20 a 40 e da 40 a 60. Quindi costa $3 \times 1.20 = 3.60$ euro. Per un peso $w$ in grammi che non è multiplo di 20, il numero di blocchi iniziati è $\left\lfloor \frac{w}{20} \right\rfloor + 1$, e il prezzo è
$$ P(w) = 1.20 \left( \left\lfloor \tfrac{w}{20} \right\rfloor + 1 \right). $$
Per $w = 45$ questo dà $1.20 \times (2 + 1) = 3.60$. Una lettera di esattamente 40 g inizia due blocchi, ma la formula ne dà tre: un multiplo di 20 richiede una regola a parte. L'@exr:twf-ceiling fornisce un'unica formula per tutti i pesi.
:::

::: check chk:twf-corners-steps
1. Calcola $\lfloor 3.99 \rfloor$, $\lfloor -3.99 \rfloor$, $\lfloor \pi \rfloor$ e $\lfloor -\pi \rfloor$.
2. Risolvi $\lfloor x \rfloor = -2$, e rappresenta la soluzione su una retta dei numeri.
3. Risolvi $|x - 1| = 3$.
4. Nell'@ex:twf-postage, quanto costa una lettera di 59 g? E una di 61 g?
:::
