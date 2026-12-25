---
title: Le funzioni come regole e come grafici
source: content/F1-proofs/05-functions/01-rules-and-graphs.md
source_hash: "b8ddc9cb"
translator: agent
reviewed_by: ""
---

Un distributore automatico prende un codice, come B4, e dà un prodotto. Ogni codice dà esattamente un prodotto, e lo stesso codice dà sempre lo stesso prodotto. Due codici possono dare lo stesso prodotto, e alcuni prodotti possono non avere nessun codice. Questa è l'idea di funzione. In questa sezione la rendiamo precisa in due modi: come regola e come insieme di coppie.

## La definizione

::: definition def:function (Funzione)
Siano $A$ e $B$ degli insiemi. Una **funzione** $f$ da $A$ a $B$ è una regola che assegna a ogni elemento $a$ di $A$ esattamente un elemento $f(a)$ di $B$. Scriviamo $f \colon A \to B$. L'insieme $A$ è il **dominio** di $f$, e l'insieme $B$ è il **codominio** di $f$. L'elemento $f(a)$ è il valore di $f$ in $a$, o l'immagine di $a$.
:::

Nelle parole «a ogni elemento... esattamente un elemento» si nascondono due condizioni. Ogni elemento di $A$ deve ricevere un valore: nessun ingresso resta escluso. E ogni elemento di $A$ riceve un solo valore: la regola non lascia mai una scelta. Diciamo anche che $f$ manda $a$ in $f(a)$, e scriviamo $a \mapsto f(a)$. Quindi la regola dell'elevamento al quadrato della @fig:arrow-diagram è la funzione
$$ f \colon \{-2, -1, 0, 1, 2\} \to \{0, 1, 2, 3, 4\}, \qquad x \mapsto x^2 . $$
In questo libro la parola **applicazione** significa lo stesso di «funzione».

::: example ex:fun-first-functions (Funzioni di vario tipo)
1. $f \colon \mathbb{R} \to \mathbb{R}$, $f(x) = 2x + 1$. Ogni numero reale $x$ dà un numero reale $2x + 1$.
2. $g \colon \mathbb{Z} \to \{0, 1\}$, dove $g(n) = 0$ per $n$ pari e $g(n) = 1$ per $n$ dispari. La regola è data in due casi, e i casi non si sovrappongono.
3. $L \colon W \to \mathbb{N}$, dove $W$ è l'insieme delle parole italiane e $L(w)$ è il numero di lettere di $w$. Quindi $L(\text{tre}) = 3$.
4. $s \colon \mathcal{P}(\{1, 2, 3\}) \to \{0, 1, 2, 3\}$, $s(S) = \lvert S \rvert$. Gli ingressi sono insiemi, e le uscite sono numeri.
5. $p \colon \mathbb{R}^2 \to \mathbb{R}$, $p(x, y) = x$. Gli ingressi sono punti del piano. Scriviamo $p(x, y)$ invece di $p((x, y))$.
:::

## Quando una regola non è una funzione

Una formula non diventa una funzione finché non fissiamo il dominio e il codominio. La stessa formula può fallire in uno dei due modi.

::: example ex:fun-not-functions (Regole che non sono funzioni)
1. La regola $x \mapsto 1/x$ da $\mathbb{R}$ a $\mathbb{R}$ non dà alcun valore in $x = 0$. È una funzione da $\mathbb{R} \setminus \{0\}$ a $\mathbb{R}$.
2. La regola $x \mapsto \sqrt{x}$ da $\mathbb{R}$ a $\mathbb{R}$ non dà alcun valore in $x = -1$. È una funzione da $[0, \infty)$ a $\mathbb{R}$.
3. La regola $x \mapsto x - 5$ da $\mathbb{N}$ a $\mathbb{N}$ dà $-3 \notin \mathbb{N}$ in $x = 2$. Il valore deve appartenere al codominio, quindi questa non è una funzione da $\mathbb{N}$ a $\mathbb{N}$. È una funzione da $\mathbb{N}$ a $\mathbb{Z}$.
4. «Manda $y$ in un numero $x$ con $x^2 = y$» da $[0, \infty)$ a $\mathbb{R}$ dà due scelte in $y = 4$, cioè $2$ e $-2$. Questa regola non dice quale prendere. Se diciamo «il numero $x \geq 0$ con $x^2 = y$», otteniamo la funzione $y \mapsto \sqrt{y}$.
:::

La @fig:not-a-function mostra i due difetti. In un diagramma di frecce, una funzione ha esattamente una freccia in uscita da ogni elemento del dominio. Due frecce in uscita da un elemento violano la regola, così come un elemento senza frecce.

::: figure fig:not-a-function {fig=f1-not-a-function width=0.95}
Tre figure che non rappresentano funzioni. (a) Due frecce escono dall'elemento 2. (b) Nessuna freccia esce dall'elemento 3. (c) La circonferenza $x^2 + y^2 = 1$ non è il grafico di una funzione di $x$: la retta verticale tratteggiata $x = \tfrac12$ la interseca due volte.
:::

## Il grafico di una funzione

A scuola disegnavi una funzione come una curva nel piano. La curva è l'insieme dei punti $(x, f(x))$. Prendiamo questo insieme come una seconda descrizione della funzione.

::: definition def:graph-of-function (Grafico)
Il **grafico** di una funzione $f \colon A \to B$ è l'insieme delle coppie
$$ \Gamma_f = \{(a, f(a)) \mid a \in A\} , $$
un sottoinsieme del prodotto cartesiano $A \times B$.
:::

Un sottoinsieme $G$ di $A \times B$ è il grafico di una funzione da $A$ a $B$ esattamente quando ogni $a \in A$ è il primo elemento di esattamente una coppia di $G$. Per $A = B = \mathbb{R}$ questo è il criterio della retta verticale che si impara a scuola: ogni retta verticale $x = a$ interseca la curva esattamente una volta. La @fig:function-graph mostra il criterio per $f(x) = x^2 - 1$, e la parte (c) della @fig:not-a-function mostra una curva che non lo supera.

::: figure fig:function-graph {fig=f1-function-graph width=0.48}
Il grafico di $f(x) = x^2 - 1$ su $[-2, 2]$. La retta verticale tratteggiata $x = 1.5$ interseca il grafico in esattamente un punto, $(1.5, 1.25)$. Ogni retta verticale sopra il dominio fa lo stesso.
:::

Il grafico contiene tutte le informazioni della funzione. Se conosci $\Gamma_f$ e un elemento $a$, allora $f(a)$ è il secondo elemento dell'unica coppia di $\Gamma_f$ che inizia con $a$. Per questo molti libri definiscono una funzione da $A$ a $B$ come un sottoinsieme di $A \times B$ con esattamente una coppia per ogni elemento di $A$. Questa definizione usa solo insiemi e coppie, e risponde alla domanda «che cos'è una regola?» senza parole nuove. In questo libro puoi usare l'uno o l'altro punto di vista: la regola quando calcoli, e l'insieme di coppie quando dimostri.

## Funzioni uguali

Quando due funzioni sono la stessa? Una funzione è composta dal suo dominio, dal suo codominio e dai suoi valori. Quindi adottiamo la regola seguente.

::: proposition prop:fun-equal-functions (Funzioni uguali)
Due funzioni $f \colon A \to B$ e $g \colon A \to B$ con lo stesso dominio e lo stesso codominio sono uguali se e solo se $f(a) = g(a)$ per ogni $a \in A$.
:::

::: proof
Se $f = g$, allora $f$ e $g$ danno lo stesso valore in ogni $a$. Viceversa, supponiamo che $f(a) = g(a)$ per ogni $a \in A$. Allora le coppie $(a, f(a))$ e $(a, g(a))$ sono uguali per ogni $a$, quindi $\Gamma_f = \Gamma_g$, e le due funzioni hanno lo stesso grafico. Hanno anche lo stesso dominio e lo stesso codominio, quindi sono la stessa funzione.
:::

::: lean prop:fun-equal-functions
:::

Quindi il modo in cui scriviamo una regola non conta. Le funzioni $f(x) = (x + 1)^2$ e $g(x) = x^2 + 2x + 1$ da $\mathbb{R}$ a $\mathbb{R}$ sono uguali, poiché le due formule coincidono per ogni $x$. Per dimostrare che due funzioni non sono uguali, basta trovare un $a$ con $f(a) \neq g(a)$. Questo è un controesempio, come nel Capitolo 3.

## L'immagine

Non tutti gli elementi del codominio devono essere valori. La funzione quadrato della @fig:arrow-diagram non assume mai i valori 2 e 3.

::: definition def:fun-range (Immagine)
L'**immagine** di una funzione $f \colon A \to B$ è l'insieme dei suoi valori,
$$ f(A) = \{f(a) \mid a \in A\} = \{b \in B \mid b = f(a) \text{ per un certo } a \in A\} . $$
È un sottoinsieme del codominio $B$.
:::

Per dimostrare che un certo $b$ appartiene all'immagine, trovi un $a$ con $f(a) = b$. Per dimostrare che $b$ non appartiene all'immagine, dimostri che nessun $a$ funziona.

::: example ex:fun-range-examples (Immagini)
1. Per $f \colon \mathbb{R} \to \mathbb{R}$, $f(x) = x^2 - 1$, l'immagine è $[-1, \infty)$. Ogni valore soddisfa $x^2 - 1 \geq -1$, poiché $x^2 \geq 0$. Viceversa, per $y \geq -1$ il numero $x = \sqrt{y + 1}$ dà $f(x) = y$.
2. Per $g \colon \mathbb{Z} \to \mathbb{Z}$, $g(n) = 2n$, l'immagine è l'insieme dei numeri interi pari. Il numero 3 non appartiene all'immagine: $2n = 3$ darebbe $n = \tfrac32 \notin \mathbb{Z}$.
3. Per $s(S) = \lvert S \rvert$ su $\mathcal{P}(\{1, 2, 3\})$, l'immagine è tutto $\{0, 1, 2, 3\}$.
:::

Il codominio fa parte della funzione, mentre l'immagine si calcola a partire da esso. Due funzioni con la stessa regola e lo stesso dominio ma con codomini diversi sono funzioni diverse secondo la nostra convenzione. La differenza conta nella @sec:injective-surjective, dove ci chiediamo se l'immagine riempie il codominio.

::: check chk:fun-rules
1. $x \mapsto x^2$ è una funzione da $\{-1, 0, 1\}$ a $\{0, 1\}$? E $x \mapsto x + 1$ è una funzione da $\{0, 1, 2\}$ a $\{0, 1, 2\}$?
2. Quale di questi sottoinsiemi di $\{1, 2\} \times \{a, b\}$ è il grafico di una funzione da $\{1, 2\}$ a $\{a, b\}$: $\{(1, a), (2, a)\}$, $\{(1, a), (1, b)\}$, $\{(1, b)\}$?
3. Trova l'immagine di $h \colon \mathbb{R} \to \mathbb{R}$, $h(x) = 3 - x^2$.
:::
