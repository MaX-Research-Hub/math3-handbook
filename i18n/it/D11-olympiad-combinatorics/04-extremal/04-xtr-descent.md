---
title: Discesa infinita
source: content/D11-olympiad-combinatorics/04-extremal/04-xtr-descent.md
source_hash: "04cb4ee5"
translator: agent
reviewed_by: ""
---

Il principio dell'estremo ha una forma per gli enunciati su tutti i numeri naturali. Supponi che un enunciato sia falso per qualche $n$. L'insieme di questi controesempi è un insieme non vuoto di numeri naturali, quindi ha un elemento minimo, un controesempio minimo. Se riusciamo a mostrare che ogni controesempio ne produce uno più piccolo, il controesempio minimo non può esistere e l'enunciato vale per ogni $n$. Questa è una dimostrazione per induzione travestita. Il Capitolo 7 di F1 dimostra che i due metodi sono gli stessi, grazie al principio del buon ordinamento.

Quando il controesempio più piccolo si costruisce a partire da quello più grande con una regola fissa, la regola si può applicare più volte. Otterremmo così una successione decrescente di numeri naturali che non finisce mai, e questo è impossibile. Questa forma del ragionamento si chiama discesa infinita. P. de Fermat le diede questo nome nel Seicento e la usò per equazioni in numeri interi.

## La radice quadrata di 2 di nuovo

Il Capitolo 3 di F1 dimostra che $\sqrt{2}$ è irrazionale usando numeri pari e dispari, e il Capitolo 7 di F1 dà una seconda dimostrazione con un denominatore minimo. Riprendiamo la seconda dimostrazione, perché è il modello di questa sezione.

Supponi che $\sqrt2 = a/b$ con $a$ e $b$ interi positivi, e prendi il denominatore $b$ il più piccolo possibile. Poiché $1 < \sqrt2 < 2$, si ha $b < a < 2b$, quindi $0 < a - b < b$. Ora $a^2 = 2b^2$, e
$$ (2b - a)^2 - 2(a - b)^2 = 4b^2 - 4ab + a^2 - 2a^2 + 4ab - 2b^2 = 2b^2 - a^2 = 0 . $$
Quindi $\sqrt2 = (2b - a)/(a - b)$, una frazione con denominatore positivo più piccolo $a - b$. Questo contraddice la scelta di $b$.

La nuova frazione ha un significato geometrico. Un quadrato di lato $b$ ha diagonale $a$. Riporta il lato lungo la diagonale e appare un quadrato più piccolo, di lato $a - b$ e diagonale $2b - a$. Lo stesso passaggio si applica al quadrato piccolo, e a quello successivo, all'infinito. Letta come discesa, la dimostrazione dice: da una frazione per $\sqrt2$ la regola ne produce un'altra con denominatore positivo più piccolo, quindi i denominatori decrescerebbero all'infinito.

## Il problema del 1988

::: example ex:xtr-imo1988 (IMO 1988, Problema 6)
Siano $a$ e $b$ interi positivi tali che $ab + 1$ divida $a^2 + b^2$. Dimostra che
$$ \frac{a^2 + b^2}{ab + 1} $$
è il quadrato di un intero.
:::

Il problema proviene dalle Olimpiadi tenutesi a Canberra [@imo1988]. Una breve ricerca ci fa capire cosa aspettarci. Per $(a, b) = (2, 8)$ il quoziente è $68/17 = 4$, e per $(8, 30)$ è $964/241 = 4$. Per $(3, 27)$ è $738/82 = 9$. I quadrati compaiono ogni volta e le coppie sembrano formare delle catene.

Fissa il quoziente $k$, in modo che
$$ a^2 + b^2 = k(ab + 1) , $$
e ammetti che $a$ o $b$ possa essere 0. Considera l'equazione come un'equazione di secondo grado in $a$, con $b$ fisso: $a^2 - kb \cdot a + (b^2 - k) = 0$. Se $a$ è una radice, l'altra radice è
$$ a' = kb - a = \frac{b^2 - k}{a} , $$
per la somma e il prodotto delle radici. La prima forma mostra che $a'$ è un intero. Quindi $(a', b)$ è una nuova coppia con lo stesso $k$. Sostituire $a$ con $a'$ si chiama salto, e il metodo si chiama spesso salto di Viète, dal nome delle formule per la somma e il prodotto delle radici. La @fig:xtr-descent disegna i salti per $k = 4$.

::: figure fig:xtr-descent {fig=d11-xtr-descent}
Le coppie con $a^2 + b^2 = 4(ab + 1)$ stanno su due rami di una curva, che sono simmetrici rispetto alla retta $a = b$. Da $(30, 8)$ un salto mantiene $b = 8$ e porta a $(2, 8)$. I due numeri vengono scambiati in $(8, 2)$ e un secondo salto porta a $(0, 2)$. Allora $k = 4 = 2^2$.
:::

::: proposition prop:xtr-imo1988 (Il quoziente è un quadrato)
Se $a$ e $b$ sono interi positivi e $k = (a^2 + b^2)/(ab + 1)$ è un intero, allora $k$ è il quadrato di un intero.
:::

::: proof
Fissa $k$ e supponi che non sia un quadrato. Considera tutte le coppie $(a, b)$ di numeri naturali con $a^2 + b^2 = k(ab + 1)$. Se $b = 0$ allora $a^2 = k$, e se $a = 0$ allora $b^2 = k$. Quindi in ogni coppia entrambi i numeri sono positivi. Le coppie formano un insieme non vuoto, perché la coppia del problema ne è una. Tra loro scegli una coppia con la somma $a + b$ minima e, per simmetria, sia $a \ge b$.

Sia $a' = kb - a = (b^2 - k)/a$, l'altra radice, un intero. Ne esaminiamo il segno.

- Se $a' < 0$, allora $a' b + 1 \le -b + 1 \le 0$, quindi $k(a'b + 1) \le 0$. Ma $(a', b)$ soddisfa l'equazione, quindi $k(a'b + 1) = a'^2 + b^2 > 0$. Questo è impossibile.
- Se $a' = 0$, allora $b^2 = k$ e $k$ è un quadrato, contro l'ipotesi.
- Quindi $a' > 0$ e $(a', b)$ è una coppia di interi positivi con lo stesso $k$. Poiché $a \ge b$, si ha $a' = (b^2 - k)/a < b^2/a \le a$. Quindi $a' + b < a + b$, e questo contraddice la scelta della coppia.

Ogni caso porta a una contraddizione, quindi $k$ è un quadrato.
:::

::: lean prop:xtr-imo1988
:::

La dimostrazione usa il minimo controesempio: scegli la coppia con la somma minima tra quelle che renderebbero $k$ un non-quadrato. Lo stesso salto dà anche la forma della discesa. Parti da una coppia qualsiasi, fai saltare verso il basso il numero maggiore e ripeti. La somma diminuisce a ogni salto, quindi i salti finiscono e, per i casi della dimostrazione, finiscono solo quando un numero è 0 e l'altro è $\sqrt k$. Per $(30, 8)$ la discesa termina in $(0, 2)$, come mostra la @fig:xtr-descent. Fatti al contrario, i salti risalgono da $(\sqrt k, 0)$ oppure $(0, \sqrt k)$ e producono ogni coppia con quoziente $k$.

## Quando la discesa non funziona

Una discesa deve decrescere in un insieme che non ha successioni infinitamente decrescenti. La dimostrazione sopra misurava la coppia con $a + b$, un intero positivo, e questo basta. Una discesa che decresce nei razionali positivi non dimostra niente, perché $1, \frac12, \frac14, \dots$ non finisce mai. La dimostrazione doveva anche escludere il caso $a' < 0$, in cui la nuova coppia uscirebbe dall'insieme. Un passo di discesa deve restare dentro l'insieme dei controesempi.

::: check chk:xtr-descent
1. Verifica che $(3, 27)$ e $(27, 240)$ soddisfano $a^2 + b^2 = 9(ab + 1)$ e fai la discesa a partire da $(27, 240)$.
2. Per $k = 1$, trova tutte le coppie di numeri naturali con $a^2 + b^2 = ab + 1$.
3. Nella dimostrazione della @prop:xtr-imo1988, dove abbiamo usato che $a \ge b$?
:::
