---
title: Sottoinsiemi e uguaglianza
source: content/F1-proofs/04-sets/02-subsets-and-equality.md
source_hash: "64dfa15e"
translator: agent
reviewed_by: ""
---

Ogni divisore di 6 è un divisore di 12. Quindi l'insieme $\{1, 2, 3, 6\}$ è contenuto nell'insieme $\{1, 2, 3, 4, 6, 12\}$. Questa relazione tra due insiemi è la più comune in matematica e ha un nome suo.

::: definition def:subset (Sottoinsieme)
Siano $A$ e $B$ degli insiemi. L'insieme $A$ è un **sottoinsieme** di $B$, si scrive $A \subseteq B$, quando ogni elemento di $A$ è un elemento di $B$:
$$ \text{per ogni } x, \quad x \in A \implies x \in B . $$
L'insieme $A$ è un **sottoinsieme proprio** di $B$, si scrive $A \subsetneq B$, quando $A \subseteq B$ e $A \neq B$.
:::

Diciamo anche che $A$ è contenuto in $B$, oppure che $B$ contiene $A$. Quando $A$ non è un sottoinsieme di $B$ scriviamo $A \not\subseteq B$. Ecco alcuni sottoinsiemi. $\{1, 2\} \subseteq \{1, 2, 3\}$, e l'inclusione è propria. I numeri interi pari formano un sottoinsieme di $\mathbb{Z}$. L'intervallo $[1, 2]$ è un sottoinsieme di $[0, 3]$. Gli insiemi numerici della @sec:sets-and-elements formano una catena,
$$ \mathbb{N} \subseteq \mathbb{Z} \subseteq \mathbb{Q} \subseteq \mathbb{R} , $$
e ogni inclusione è propria: $-2 \in \mathbb{Z}$ ma $-2 \notin \mathbb{N}$, e così via. La @fig:subset-chain disegna la catena.

::: figure fig:subset-chain {fig=f1-subset-chain width=0.8}
Gli insiemi numerici $\mathbb{N} \subseteq \mathbb{Z} \subseteq \mathbb{Q} \subseteq \mathbb{R}$. Ogni numero si trova nel più piccolo dei quattro insiemi che lo contiene. Quindi $-2$ è un intero ma non un numero naturale, e $\tfrac12$ è razionale ma non è un intero. I numeri $\sqrt{2}$ e $\pi$ sono reali ma non razionali.
:::

## Come dimostrare un'inclusione

La definizione di $A \subseteq B$ è un enunciato «per ogni $x$, se $x \in A$ allora $x \in B$». Il Capitolo 3 dice come dimostrare un enunciato di questo tipo. Prendi un $x$ arbitrario, supponi $x \in A$ e deduci $x \in B$. Quindi una dimostrazione di $A \subseteq B$ inizia con le parole «Sia $x \in A$». Poi usa la definizione di $A$ per sapere qualcosa su $x$, e la definizione di $B$ per mostrare che $x \in B$. Si conclude con le parole «Poiché $x$ era un elemento arbitrario di $A$, $A \subseteq B$».

::: example ex:sets-six-even (I multipli di 6 sono pari)
Sia $S = \{n \in \mathbb{Z} \mid n = 6k \text{ per un certo } k \in \mathbb{Z}\}$, l'insieme dei multipli di 6, e sia $E = \{n \in \mathbb{Z} \mid n = 2m \text{ per un certo } m \in \mathbb{Z}\}$, l'insieme dei numeri interi pari. Dimostriamo che $S \subseteq E$.

Sia $n \in S$. Allora $n = 6k$ per qualche intero $k$. Quindi $n = 2(3k)$, e $3k$ è un intero. Poni $m = 3k$: allora $n = 2m$, quindi $n \in E$. Poiché $n$ era un elemento arbitrario di $S$, $S \subseteq E$.
:::

Per mostrare che $A \not\subseteq B$, neghi il «per ogni» come nel Capitolo 2: esiste un $x$ con $x \in A$ e $x \notin B$. Basta un solo elemento di questo tipo. È un controesempio. Per esempio $E \not\subseteq S$, perché $2 \in E$ e $2 \notin S$: nessun intero $k$ soddisfa $6k = 2$.

::: proposition prop:sets-subset-basics (Prime proprietà dei sottoinsiemi)
Siano $A$, $B$ e $C$ degli insiemi.

1. $\varnothing \subseteq A$.
2. $A \subseteq A$.
3. Se $A \subseteq B$ e $B \subseteq C$, allora $A \subseteq C$.
:::

::: proof
1. Dobbiamo mostrare: per ogni $x$, se $x \in \varnothing$ allora $x \in A$. L'ipotesi $x \in \varnothing$ è falsa per ogni $x$. Un'implicazione con un'ipotesi falsa è vera (Capitolo 1). Quindi l'enunciato vale. Diciamo che vale a vuoto.
2. Se $x \in A$, allora $x \in A$.
3. Sia $x \in A$. Poiché $A \subseteq B$, $x \in B$. Poiché $B \subseteq C$, $x \in C$. Quindi $A \subseteq C$.
:::

::: pitfall pit:sets-in-versus-subset
I simboli $\in$ e $\subseteq$ sono diversi, e confonderli è l'errore più comune con gli insiemi. A sinistra di $\in$ c'è un oggetto, a sinistra di $\subseteq$ c'è un insieme. Per $A = \{1, 2\}$: $1 \in A$ e $\{1\} \subseteq A$ sono veri, ma $\{1\} \in A$ è falso, poiché gli elementi di $A$ sono i numeri 1 e 2, non l'insieme $\{1\}$. Per $B = \{1, \{1\}\}$, sia $\{1\} \in B$ che $\{1\} \subseteq B$ sono veri, per due motivi diversi.
:::

## Uguaglianza tra insiemi

Un insieme è determinato dai suoi elementi e da nient'altro. Questa è la prima regola della teoria degli insiemi, e la prendiamo come significato dell'uguaglianza. Due insiemi $A$ e $B$ sono uguali quando hanno gli stessi elementi, cioè quando $x \in A \iff x \in B$ per ogni $x$. La regola è l'assioma di estensionalità. Dice che un insieme dipende solo dalla sua estensione, gli oggetti che contiene, e non dalle parole che lo descrivono. Quindi $\{x \in \mathbb{R} \mid x^2 - 5x + 6 = 0\}$ e $\{2, 3\}$ sono lo stesso insieme, benché li abbiamo descritti in modi diversi.

::: proposition prop:extensionality (Uguaglianza per due inclusioni)
Per gli insiemi $A$ e $B$, $A = B$ se e solo se $A \subseteq B$ e $B \subseteq A$.
:::

::: proof
Per la regola di uguaglianza, $A = B$ significa che $x \in A \iff x \in B$ per ogni $x$. Un bicondizionale $P \iff Q$ è vero esattamente quando sia $P \implies Q$ che $Q \implies P$ sono vere (Capitolo 1). Quindi $A = B$ significa: per ogni $x$, $x \in A \implies x \in B$, e per ogni $x$, $x \in B \implies x \in A$. Questi due enunciati sono $A \subseteq B$ e $B \subseteq A$.
:::

::: lean prop:extensionality
:::

Per dimostrare $A = B$, dimostra due inclusioni: prendi un elemento di $A$ e mostra che appartiene a $B$, poi prendi un elemento di $B$ e mostra che appartiene ad $A$. I matematici chiamano questo metodo doppia inclusione, o dimostrazione per elementi.

Ne seguono subito due conseguenze. Prima, l'ordine e le ripetizioni non cambiano un insieme: $\{1, 2, 3\} = \{3, 1, 1, 2\}$, poiché ogni insieme è un sottoinsieme dell'altro. Seconda, esiste un solo insieme vuoto. Se $E$ ed $E'$ sono entrambi insiemi privi di elementi, allora $E \subseteq E'$ e $E' \subseteq E$ per il punto 1 della @prop:sets-subset-basics, quindi $E = E'$. Inoltre, $A \subsetneq B$ vale esattamente quando $A \subseteq B$ e qualche elemento di $B$ non sta in $A$.

::: example ex:sets-interval-equality (Un insieme uguale a un intervallo)
Dimostriamo che $\{x \in \mathbb{R} \mid x^2 - 3x + 2 < 0\} = (1, 2)$. Chiama $L$ il membro di sinistra. Osserva che $x^2 - 3x + 2 = (x - 1)(x - 2)$.

Prima $L \subseteq (1, 2)$. Sia $x \in L$, quindi $(x - 1)(x - 2) < 0$. Un prodotto di due numeri reali è negativo solo quando un fattore è positivo e l'altro è negativo. Poiché $x - 1 > x - 2$, il fattore positivo è $x - 1$ e quello negativo è $x - 2$. Quindi $x > 1$ e $x < 2$, cioè $x \in (1, 2)$.

Poi $(1, 2) \subseteq L$. Sia $x \in (1, 2)$. Allora $x - 1 > 0$ e $x - 2 < 0$, quindi $(x - 1)(x - 2) < 0$, e $x \in L$. Per la @prop:extensionality, $L = (1, 2)$.
:::

Una dimostrazione di un'uguaglianza tra insiemi che verifica solo un'inclusione non è completa, e la metà mancante potrebbe essere falsa. L'insieme $\{x \in \mathbb{R} \mid x^2 < 4\}$ è un sottoinsieme di $(-3, 3)$, ma i due insiemi non sono uguali.

::: check chk:sets-subsets
1. Quali di queste sono vere? $\varnothing \subseteq \{1\}$; $\varnothing \in \{1\}$; $\{2\} \subseteq \{1, \{2\}\}$; $\{2\} \in \{1, \{2\}\}$; $[0, 1] \subseteq (0, 2)$.
2. Dimostra che $\{n \in \mathbb{Z} \mid n = 4k \text{ per un certo } k \in \mathbb{Z}\} \subseteq \{n \in \mathbb{Z} \mid n \text{ è pari}\}$, e mostra che l'inclusione è propria.
3. Elenca tutti i sottoinsiemi di $\{a, b\}$.
:::
