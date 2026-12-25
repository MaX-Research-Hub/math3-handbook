---
title: Per ogni ed esiste
source: content/F1-proofs/02-quantifiers/02-for-all-there-exists.md
source_hash: "2e9e768b"
translator: agent
reviewed_by: ""
---

Un predicato diventa un enunciato quando si sostituisce alla sua lettera un valore. Ci sono altri due modi per ricavarne un enunciato, senza scegliere un valore. Considera il predicato «$x$ è primo» sui numeri interi da 1 a 24 della @fig:quant-truth-set. La frase «ciascuno di questi numeri è primo» è un enunciato, ed è falso: 1 non è primo. La frase «almeno uno di questi numeri è primo» è anch'essa un enunciato, ed è vero: 2 è primo. Le due frasi parlano dell'intero dominio in una volta sola.

::: definition def:universal-quantifier (Quantificatore universale)
Sia $P(x)$ un predicato su un dominio $D$. L'enunciato $\forall x \, P(x)$, che si legge «per ogni $x$, $P(x)$», è vero quando $P(a)$ è vero per ogni oggetto $a$ di $D$, ed è falso altrimenti. Il simbolo $\forall$ è il **quantificatore universale**.
:::

::: lean def:universal-quantifier
:::

::: definition def:existential-quantifier (Quantificatore esistenziale)
Sia $P(x)$ un predicato su un dominio $D$. L'enunciato $\exists x \, P(x)$, che si legge «esiste un $x$ tale che $P(x)$», è vero quando $P(a)$ è vero per almeno un oggetto $a$ di $D$, ed è falso altrimenti. Il simbolo $\exists$ è il **quantificatore esistenziale**.
:::

Il simbolo $\forall$ è una A capovolta, dall'inglese *all*, «tutti». Il simbolo $\exists$ è una E rovesciata, l'iniziale di «esiste». Con l'insieme di verità si dice così: $\forall x \, P(x)$ dice che l'insieme di verità è tutto il dominio, e $\exists x \, P(x)$ dice che l'insieme di verità non è vuoto.

Quando il dominio non è chiaro dal contesto, lo scriviamo dopo la lettera: $\forall x \in \mathbb{R}, \; x^2 \ge 0$ e $\exists n \in \mathbb{N}, \; n^2 = 49$. Leggi $x \in \mathbb{R}$ come «$x$ in $\mathbb{R}$». L'italiano ha molte parole per ogni quantificatore, e la tabella qui sotto ne elenca alcune.

| Simbolo | In parole |
| --- | --- |
| $\forall x \, P(x)$ | per ogni $x$, $P(x)$; per tutti gli $x$; per ciascun $x$; per qualunque $x$; $P(x)$ per ogni $x$; ogni $x$ ha la proprietà $P$ |
| $\exists x \, P(x)$ | esiste un $x$ tale che $P(x)$; c'è un $x$ tale che $P(x)$; per un certo $x$; almeno un $x$ ha la proprietà $P$ |

::: example ex:quant-number-statements (Enunciati quantificati sui numeri)
1. $\forall x \in \mathbb{R}, \; x^2 \ge 0$. Vero: il quadrato di un numero reale non è mai negativo.
2. $\exists x \in \mathbb{R}, \; 2x = 1$. Vero: prendi $x = \tfrac12$.
3. $\exists x \in \mathbb{Z}, \; 2x = 1$. Falso: $2x$ è pari per ogni intero $x$.
4. $\forall n \in \mathbb{N}, \; n^2 \ge n$. Vero: per $n = 0$ entrambi i membri sono 0, e per $n \ge 1$ si ha $n^2 = n \cdot n \ge n \cdot 1 = n$.
5. $\forall x \in \mathbb{R}, \; x^2 \ge x$. Falso: per $x = \tfrac12$ si ha $x^2 = \tfrac14$, e $\tfrac14 < \tfrac12$.
:::

I punti 4 e 5 hanno la stessa frase su due domini diversi, e hanno valori di verità diversi. Il dominio fa parte dell'enunciato.

## Una lunga «e» e una lunga «o»

Su un dominio finito i quantificatori sono connettivi del Capitolo 1. Sia il dominio formato dai numeri 1, 2, 3. Allora
$$ \forall x \, P(x) \equiv P(1) \wedge P(2) \wedge P(3), \qquad \exists x \, P(x) \equiv P(1) \vee P(2) \vee P(3) . $$
«Per ogni $x$» significa: per 1 e per 2 e per 3. «Esiste un $x$» significa: va bene 1, oppure va bene 2, oppure va bene 3. Su un dominio infinito come $\mathbb{N}$ non si può scrivere la «e» per intero, perché non finisce mai. I quantificatori sono il modo per dirlo comunque.

## Lettere legate

Nell'enunciato $\forall x \in \mathbb{R}, \; x^2 \ge 0$ la lettera $x$ non rappresenta un numero particolare. Non si può chiedere «qual è $x$?», così come non si può chiedere quale numero sia la lettera $i$ in $\sum_{i=1}^{3} i = 6$. Diciamo che il quantificatore lega la lettera, e chiamiamo $x$ una **variabile legata**. Puoi cambiarne il nome: $\forall t \in \mathbb{R}, \; t^2 \ge 0$ è lo stesso enunciato.

Una lettera che nessun quantificatore lega lascia la frase aperta. In «$\exists y \in \mathbb{Z}, \; x = 2y$» la lettera $y$ è legata e la lettera $x$ non lo è. Perciò la frase è un predicato in $x$, e dice «$x$ è pari». Il suo insieme di verità su $\mathbb{Z}$ è l'insieme dei pari.

## Quantificatori con una condizione

Spesso un enunciato riguarda solo una parte del dominio. «Ogni numero primo maggiore di 2 è dispari» riguarda gli interi, ma solo i primi maggiori di 2. In simboli si inserisce la condizione in un'implicazione:
$$ \forall n \in \mathbb{Z}, \; \bigl( n \text{ è primo} \wedge n > 2 \bigr) \Rightarrow n \text{ è dispari} . $$
Per i numeri $n$ che non soddisfano la condizione, l'ipotesi è falsa, quindi l'implicazione è vera, e questi $n$ non creano problemi. «Esiste» vuole una «e» al posto dell'implicazione. «Un numero primo è pari» è
$$ \exists n \in \mathbb{Z}, \; n \text{ è primo} \wedge n \text{ è pari} . $$
Spesso abbreviamo questi enunciati. Scriviamo $\forall x > 0, \; P(x)$ per $\forall x, \; x > 0 \Rightarrow P(x)$, e $\exists x > 0, \; P(x)$ per $\exists x, \; x > 0 \wedge P(x)$.

::: pitfall pit:quant-wrong-connective (Il connettivo sbagliato con una condizione)
«Alcuni numeri primi sono pari» non è $\exists n, \; n \text{ è primo} \Rightarrow n \text{ è pari}$. Questo enunciato è vero per un motivo sciocco: prendi $n = 9$. Allora «9 è primo» è falso, quindi l'implicazione è vera. Allo stesso modo, «ogni numero primo è dispari» non è $\forall n, \; n \text{ è primo} \wedge n \text{ è dispari}$, che afferma che ogni intero è primo e dispari. Usa l'implicazione con $\forall$ e la «e» con $\exists$.
:::

## Come dimostrare un enunciato quantificato

Le definizioni ti dicono cosa deve fare una dimostrazione di ciascun tipo di enunciato.

1. Per dimostrare $\exists x \, P(x)$, trova un oggetto $a$ del dominio e dimostra che $P(a)$ è vero. Chiamiamo $a$ un testimone. Per $\exists n \in \mathbb{N}, \; n^2 = 49$ il testimone è 7.
2. Per dimostrare $\forall x \, P(x)$ su un dominio infinito, non puoi controllare gli oggetti uno per uno. Prendi un oggetto arbitrario $a$ del dominio, cioè un oggetto di cui non supponi nulla se non che appartiene al dominio. Poi dimostri $P(a)$ con ragionamenti che valgono per ogni tale $a$. Il punto 4 dell'@ex:quant-number-statements è una dimostrazione di questo tipo.
3. Per mostrare che $\forall x \, P(x)$ è falso, dai un oggetto $a$ con $P(a)$ falso. Un tale $a$ è un controesempio, come nell'algebra della scuola. Il punto 5 dell'@ex:quant-number-statements ha usato il controesempio $\tfrac12$.
4. Per mostrare che $\exists x \, P(x)$ è falso, devi dimostrare che $P(a)$ è falso per ogni $a$. Questo è un enunciato con «per ogni», e la @sec:negating-quantifiers spiega perché.

Per quanti siano, gli esempi non dimostrano mai un enunciato con «per ogni» su un dominio infinito. Il polinomio $n^2 + n + 41$ dà un primo per $n = 0, 1, 2, \dots, 39$, ma non per $n = 40$, e il Capitolo 3 racconta questa storia.

::: check chk:quant-for-all-exists
1. Dai il valore di verità di ciascun enunciato. (a) $\forall n \in \mathbb{N}, \; n + 1 > n$. (b) $\exists x \in \mathbb{Z}, \; x^2 = 2$. (c) $\forall x \in \mathbb{R}, \; x^3 \ge x$. (d) $\exists x \in \mathbb{Q}, \; 3x = 2$.
2. Sul dominio 1, 2, 3, 4, scrivi $\exists x, \; x^2 = x + 2$ come un «o» di quattro enunciati, e stabilisci se è vero.
3. Scrivi in simboli «il quadrato di ogni intero dispari è dispari», con una condizione e il connettivo giusto.
4. Quali lettere sono legate e quali no in $\forall y \in \mathbb{R}, \; x + y > y$? Per quali $x$ la frase è vera?
:::
