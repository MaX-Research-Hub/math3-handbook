---
title: I numeri razionali
source: content/S10-integers-and-rational-numbers/09-rational-numbers/02-the-rational-numbers.md
source_hash: "8c0311c1"
translator: agent
reviewed_by: ""
---

Torniamo ai quattro guardiani. Ben e Chen scrivono il livello come quoziente di due numeri interi, e per la @prop:rq-three-ways la forma di Ana è uguale alla loro. Dina scrive $-0.75$, ma $-0.75 = -\tfrac{75}{100} = -\tfrac{3}{4}$, quindi anche il suo numero è un quoziente di interi. Anche il numero intero $-5$ è un quoziente: $-5 = \tfrac{-5}{1}$. Numeri di tipi molto diversi hanno dunque qualcosa in comune: sono quozienti di due numeri interi. A questa grande famiglia di numeri diamo un nome.

::: definition def:rq-rational (Numero razionale) {lean="none: the school definition as a quotient of integers; Mathlib has the type Rat of fractions in lowest terms, and Rat.num_div_den shows that each one is such a quotient"}
Un **numero razionale** è un numero che è il quoziente $\tfrac{a}{b}$ di due numeri interi $a$ e $b$, con $b$ diverso da 0. Scriviamo $\mathbb{Q}$ per l'insieme di tutti i numeri razionali.
:::

La parola «razionale» viene dal latino *ratio*, che vuol dire «rapporto»: un numero razionale è un rapporto di due numeri interi. La lettera $\mathbb{Q}$ viene da «quoziente». Per la @prop:rq-three-ways, possiamo sempre fare in modo che il denominatore sia positivo. Quindi ogni numero razionale è una frazione o l'opposto di una frazione, e lo possiamo ridurre ai minimi termini.

::: example ex:rq-rational (Numeri razionali)
1. Ogni numero intero è razionale: $4 = \tfrac{4}{1}$, $0 = \tfrac{0}{1}$ e $-12 = \tfrac{-12}{1}$.
2. Ogni frazione e ogni frazione negativa è razionale: $\tfrac{2}{3}$, $-\tfrac{7}{3}$.
3. Il numero decimale $-2.5$ è razionale: $-2.5 = -\tfrac{25}{10} = -\tfrac{5}{2}$.
4. Il numero misto $-1\tfrac{1}{4}$ è razionale: $-1\tfrac{1}{4} = -\tfrac{5}{4}$.
5. Un numero razionale si può scrivere in molte forme: $-\tfrac{1}{2} = \tfrac{-2}{4} = \tfrac{3}{-6} = -0.5$.
:::

La @fig:rq-sets mostra le famiglie di numeri che conosciamo. I numeri naturali sono dentro i numeri interi, e i numeri interi sono dentro i numeri razionali.

::: figure fig:rq-sets {fig=s10-rq-sets width=0.75}
Ogni numero naturale è un numero intero, e ogni numero intero è un numero razionale. I numeri razionali contengono anche le frazioni e i numeri decimali tra gli interi, su entrambi i lati di 0.
:::

## Decimali finiti

::: proposition prop:rq-decimal-ends (Un decimale finito è razionale)
Ogni numero decimale con un numero finito di cifre, positivo o negativo, è un numero razionale.
:::

::: proof
Prendiamo un numero decimale con $k$ cifre dopo la virgola. Moltiplichiamolo per 10 una volta per ciascuna di queste cifre, $k$ volte in tutto. Così la virgola si sposta di $k$ posti verso destra, quindi il risultato è un numero intero $n$. Quindi il decimale è $n$ diviso per il prodotto di $k$ fattori 10, cioè per 10, 100, 1000 e così via. È un quoziente di due numeri interi. Per esempio, $-0.125 = \tfrac{-125}{1000} = -\tfrac{1}{8}$.
:::

## Decimali periodici

Ora procediamo al contrario, da una frazione a un decimale. Dividi 1 per 3 con la divisione in colonna: le cifre sono $0.333\ldots$, e il 3 torna sempre. I puntini dicono che le cifre vanno avanti per sempre. Allo stesso modo, $-\tfrac{2}{11} = -0.181818\ldots$, dove si ripete il blocco 18.

::: proposition prop:rq-repeat (Il decimale di una frazione è finito o periodico)
Per numeri naturali $a$ e $b$ con $b$ diverso da 0, la divisione in colonna di $a$ per $b$ termina, oppure le sue cifre si ripetono con un periodo di al massimo $b - 1$ cifre.
:::

::: proof
A ogni passo della divisione in colonna dividiamo per $b$ e otteniamo un resto. Il resto è sempre uno tra $0, 1, \ldots, b - 1$. Se un resto è 0, la divisione termina. Altrimenti ogni resto è uno dei $b - 1$ numeri $1, \ldots, b - 1$. Quindi, al massimo dopo $b - 1$ passi, un resto si ripresenta per la seconda volta. Da lì, la divisione fa gli stessi passi di prima, perché ogni passo dipende solo dal resto. Quindi le cifre si ripetono.
:::

Anche i decimali periodici sono razionali, ma la dimostrazione richiede idee di libri successivi. Quindi i numeri razionali sono esattamente i numeri con un decimale finito o periodico.

::: example ex:rq-rational-non (Un controesempio)
Guarda il numero decimale $0.101001000100001\ldots$, dove gli 1 sono separati da uno 0, poi due 0, poi tre 0, e così via. I blocchi di 0 crescono, quindi il decimale non termina mai e non è periodico. Per la @prop:rq-repeat, non è il decimale di un numero razionale. Anche $\tfrac{3}{0}$ non è un numero razionale: non è nemmeno un numero, come abbiamo visto nel Capitolo 6.
:::

## Un metodo per i decimali finiti

::: example ex:rq-method-decimal (Da un decimale a una frazione)
Venerdì il livello del lago è di $-1.35$ metri. Scrivi questo numero come frazione ridotta ai minimi termini.

Passo 1. Conta le cifre dopo la virgola. Sono 2, quindi il denominatore è 100: $-1.35 = \tfrac{-135}{100}$.

Passo 2. Trova il massimo comune divisore di 135 e 100. $135 = 3^3 \times 5$ e $100 = 2^2 \times 5^2$, quindi $\gcd(135, 100) = 5$.

Passo 3. Dividi entrambi per 5: $\tfrac{-135}{100} = \tfrac{-27}{20}$.

Passo 4. Quindi $-1.35 = -\tfrac{27}{20} = -1\tfrac{7}{20}$. Verifica: $-27 \div 20 = -1.35$.
:::

::: pitfall pit:rq-dots (I puntini contano)
Il numero decimale $0.333$ termina dopo tre cifre. È $\tfrac{333}{1000}$, che è vicino a $\tfrac{1}{3}$ ma non è uguale. Solo $0.333\ldots$, con i 3 che vanno avanti per sempre, è $\tfrac{1}{3}$. Una calcolatrice mostra $\tfrac{1}{3}$ come $0.3333333$, perché ha spazio per poche cifre. Lo schermo mostra un numero vicino alla risposta, non la risposta.
:::

::: check chk:rq-the-rational-numbers
1. Scrivi $-7$, $0.6$ e $-2\tfrac{2}{3}$ come quozienti di due numeri interi.
2. Scrivi $-0.45$ come frazione ridotta ai minimi termini.
3. Trova il decimale di $-\tfrac{5}{6}$. È finito o periodico?
4. Vero o falso: ogni numero intero è un numero razionale, e ogni numero razionale è un numero intero.
:::
