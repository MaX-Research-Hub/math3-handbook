---
title: La divisione annulla la moltiplicazione
source: content/S10-integers-and-rational-numbers/06-dividing-integers/01-division-undoes-multiplication.md
source_hash: "fc4ac31d"
translator: agent
reviewed_by: ""
---

Ana ha 12 gettoni negativi. Li mette in 3 gruppi uguali. Ogni gruppo riceve 4 gettoni negativi, quindi ogni gruppo ha valore $-4$, come nella @fig:idv-share. Tre gruppi di $-4$ formano $-12$. Quindi, dividendo $-12$ in 3 parti uguali, si ottiene $-4$.

::: figure fig:idv-share {fig=s10-idv-share width=0.7}
Dodici gettoni negativi distribuiti in 3 gruppi uguali. Ogni gruppo ha valore $-4$, quindi $(-12) \div 3 = -4$.
:::

Distribuire funziona quando dividiamo per un numero naturale. Ma come si distribuisce in $-3$ gruppi? Non ha senso. Un'altra idea funziona invece per tutti i numeri: la divisione annulla la moltiplicazione. Nei libri precedenti, $12 \div 3 = 4$ perché $4 \times 3 = 12$. Manteniamo questo significato per tutti i numeri.

::: definition def:idv-quotient (Quoziente) {lean="none: the school meaning of a / b as the missing factor; Mathlib defines division on Rat as multiplication by the inverse"}
Per due numeri $a$ e $b$, con $b$ diverso da 0, il quoziente $a \div b$ è il numero $c$ tale che $c \times b = a$.
:::

Quindi per trovare $a \div b$, chiediti: «quale numero, moltiplicato per $b$, dà $a$?». Per trovare $(-12) \div 3$, chiediti: «quale numero, moltiplicato per 3, dà $-12$?». Per il Capitolo 5, $(-4) \times 3 = -12$, quindi $(-12) \div 3 = -4$.

La definizione dice «il numero $c$». Potrebbero esserci due numeri diversi che vanno bene? La proposizione seguente mostra che non può succedere, quando $b$ è diverso da 0.

::: proposition prop:idv-one-quotient (Il quoziente è unico)
Sia $b$ un numero diverso da 0. Se $c \times b = a$ e $d \times b = a$, allora $c = d$.
:::

::: proof
Supponiamo che $c$ e $d$ siano diversi. Allora $c - d$ è diverso da 0. Per la proprietà distributiva, $(c - d) \times b = c \times b - d \times b = a - a = 0$. Ma $c - d$ e $b$ sono entrambi diversi da 0. Per il Capitolo 5, la grandezza del loro prodotto è il prodotto di due numeri positivi, $\lvert c - d \rvert \times \lvert b \rvert$, e questo è diverso da 0. È una contraddizione. Quindi $c = d$.
:::

Da una moltiplicazione si ricavano due divisioni. Da $(-4) \times 3 = -12$ si ottiene $(-12) \div 3 = -4$. Per la proprietà commutativa anche $3 \times (-4) = -12$, quindi $(-12) \div (-4) = 3$. La @fig:idv-family mostra questa famiglia di tre uguaglianze.

::: figure fig:idv-family {fig=s10-idv-family width=0.65}
Una famiglia di uguaglianze. Il prodotto in alto, $-12$, diviso per un numero in basso dà l'altro numero in basso.
:::

::: example ex:idv-quotient (Quozienti da prodotti)
1. $(-15) \div 5 = -3$, perché $(-3) \times 5 = -15$.
2. $15 \div (-5) = -3$, perché $(-3) \times (-5) = 15$.
3. $(-15) \div (-5) = 3$, perché $3 \times (-5) = -15$.
4. $0 \div (-5) = 0$, perché $0 \times (-5) = 0$.
5. $(-7) \div 2 = -3.5$, perché $(-3.5) \times 2 = -7$. Il quoziente di due numeri interi non è sempre un numero intero.
:::

::: example ex:idv-quotient-non (Un controesempio)
Ben scrive $(-12) \div 3 = 4$, perché $12 \div 3 = 4$. Controlla con la moltiplicazione: $4 \times 3 = 12$. Ma gli serve $-12$, non 12. Quindi 4 non è il quoziente. Il quoziente corretto è $-4$, e $(-4) \times 3 = -12$.
:::

## Un metodo: poni la domanda di moltiplicazione

::: example ex:idv-method-check (Trovare un quoziente con la moltiplicazione)
Trova $(-35) \div 7$.

Passo 1. Scrivi la domanda di moltiplicazione: «quale numero, moltiplicato per 7, dà $-35$?».

Passo 2. Trova il valore assoluto. Senza i segni, $5 \times 7 = 35$. Quindi la risposta è 5 o $-5$.

Passo 3. Trova il segno. $5 \times 7 = 35$, ma $(-5) \times 7 = -35$. Quindi la risposta è $-5$.

Passo 4. Scrivi il quoziente e controlla: $(-35) \div 7 = -5$, e $(-5) \times 7 = -35$.
:::

::: pitfall pit:idv-order (L'ordine dei numeri è importante)
Nella moltiplicazione, l'ordine non cambia il prodotto. Nella divisione, l'ordine è importante. $(-12) \div 3 = -4$, ma $3 \div (-12) = -0.25$, perché $(-0.25) \times (-12) = 3$. Chiediti sempre: «quale numero, moltiplicato per il secondo, dà il primo?».
:::

::: check chk:idv-division-undoes-multiplication
1. Trova $(-24) \div 6$ e controlla con la moltiplicazione.
2. Da $(-9) \times 5 = -45$ ricava due divisioni.
3. Mia dice che $(-20) \div 4 = 5$. Usa la moltiplicazione per mostrare che sbaglia.
4. Trova $(-9) \div 2$ e $2 \div (-8)$.
:::
