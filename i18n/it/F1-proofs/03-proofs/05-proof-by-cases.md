---
title: Dimostrazione per casi e per esaustione
source: content/F1-proofs/03-proofs/05-proof-by-cases.md
source_hash: "7ec06277"
translator: agent
reviewed_by: ""
---

A volte un singolo ragionamento non si adatta a tutti gli oggetti, ma due sì: uno per gli interi pari e uno per quelli dispari. Ogni intero appartiene a uno dei due gruppi per la @prop:even-or-odd. Quindi se l'enunciato vale in ciascun gruppo, vale per tutti gli interi.

Una **dimostrazione per casi** suddivide l'ipotesi in casi che coprono tutte le possibilità e dimostra la tesi in ogni caso. La logica alla base è una tautologia nel senso del Capitolo 1:
$$ \bigl( (P_1 \Rightarrow Q) \wedge (P_2 \Rightarrow Q) \bigr) \Rightarrow \bigl( (P_1 \vee P_2) \Rightarrow Q \bigr) . $$
Puoi verificarlo con una tavola di verità di otto righe. Lo stesso vale per tre casi o più.

::: proposition prop:pf-consecutive-product (Due interi consecutivi)
Per ogni intero $n$, il prodotto $n(n + 1)$ è pari.
:::

::: proof
Sia $n$ un intero. Per la @prop:even-or-odd, $n$ è pari oppure $n$ è dispari.

Caso 1: $n$ è pari, diciamo $n = 2k$. Allora $n(n + 1) = 2 \cdot k(2k + 1)$, e $k(2k + 1)$ è un intero, quindi $n(n + 1)$ è pari.

Caso 2: $n$ è dispari, diciamo $n = 2k + 1$. Allora $n + 1 = 2k + 2 = 2(k + 1)$, e $n(n + 1) = 2 \cdot (2k + 1)(k + 1)$ è pari.

I due casi coprono tutti gli interi, quindi $n(n + 1)$ è pari per ogni intero $n$.
:::

::: lean prop:pf-consecutive-product
:::

La @fig:pf-cases-tree rappresenta la dimostrazione come un albero. La radice è l'ipotesi, ogni ramo è un caso e ogni ramo deve giungere alla tesi.

::: figure fig:pf-cases-tree {fig=f1-cases-tree width=0.75}
Una dimostrazione per casi che $n(n + 1)$ è pari. Gli interi si dividono in pari e dispari, e ogni ramo raggiunge la tesi.
:::

::: example ex:pf-squares-mod-four (Quadrati e il numero 4)
Enunciato: per ogni intero $n$, il quadrato $n^2$ ha la forma $4j$ oppure $4j + 1$ per un intero $j$.

Caso 1: $n = 2k$. Allora $n^2 = 4k^2$, che è $4j$ con $j = k^2$.

Caso 2: $n = 2k + 1$. Allora $n^2 = 4k^2 + 4k + 1 = 4(k^2 + k) + 1$, che è $4j + 1$ con $j = k^2 + k$.

Quindi nessun quadrato ha la forma $4j + 2$ o $4j + 3$. Per esempio, $4 \cdot 500 + 3 = 2003$ non è un quadrato, e lo sai senza calcolatrice.
:::

## Dimostrazione per esaustione

Quando i casi sono in numero finito, puoi verificarli tutti. Una **dimostrazione per esaustione** è una dimostrazione per casi in cui ogni caso è un singolo oggetto, o un piccolo gruppo di oggetti, che verifichiamo per calcolo.

::: example ex:pf-last-digit (La cifra delle unità di un quadrato)
Enunciato: il quadrato di un intero non termina mai con la cifra 2, 3, 7 o 8.

Scrivi $n = 10a + b$, dove $b$ è la cifra delle unità di $n$ (per $n \ge 0$). Allora
$$ n^2 = 100a^2 + 20ab + b^2 = 10(10a^2 + 2ab) + b^2 , $$
quindi $n^2$ ha la stessa cifra delle unità di $b^2$. I casi per $b$ sono dieci:

| $b$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $b^2$ | 0 | 1 | 4 | 9 | 16 | 25 | 36 | 49 | 64 | 81 |
| cifra delle unità | 0 | 1 | 4 | 9 | 6 | 5 | 6 | 9 | 4 | 1 |

Le cifre delle unità sono 0, 1, 4, 5, 6 e 9. Nessuna di queste è 2, 3, 7 o 8. Per un $n$ negativo si ha $n^2 = (-n)^2$ con $-n > 0$, quindi l'enunciato vale per tutti gli interi.
:::

La dimostrazione ha dieci casi, tutti verificati. Questa è una dimostrazione, a differenza delle verifiche della pagina iniziale: qui i casi coprono tutti gli interi, perché ogni intero ha una delle dieci cifre delle unità. Un computer può fare una dimostrazione per esaustione con milioni di casi. Allora la parte difficile è il ragionamento che i casi coprono tutte le possibilità.

::: pitfall pit:pf-missing-case (Un caso che manca)
«Sia $x$ un numero reale. Se $x > 0$, allora ... . Se $x < 0$, allora ... .» La dimostrazione dimentica $x = 0$. Prima di iniziare con i casi, scrivi perché coprono tutte le possibilità, come abbiamo fatto sopra con la @prop:even-or-odd. Un caso che dimentichi è spesso quello in cui l'enunciato non vale.
:::

::: check chk:pf-cases
1. Dimostra che $n^2 + n + 1$ è dispari per ogni intero $n$, con due casi.
2. Dimostra che $|x| \ge x$ per ogni numero reale $x$. Quali casi usi?
3. 4444447 è un quadrato? Rispondi usando l'@ex:pf-squares-mod-four o l'@ex:pf-last-digit.
:::
