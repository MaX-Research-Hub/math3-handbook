---
title: Esistenza degli ideali massimali
source: content/A4-rings/02-quotient-rings/05-rquo-zorn.md
source_hash: "d92f61a9"
translator: agent
reviewed_by: ""
---

Gli ideali massimali danno luogo a campi, quindi vogliamo che ce ne siano molti. In $\mathbb{Z}$ l'ideale $n\mathbb{Z}$ con $n \geq 2$ è contenuto in $p\mathbb{Z}$ per ogni primo $p$ che divide $n$. In un anello generale non c'è una scomposizione simile, e serve un argomento diverso.

## Salire negli interi

Si parte da un ideale proprio $I_1$ di $\mathbb{Z}$. Se non è massimale, si sceglie un ideale proprio $I_2$ con $I_1 \subsetneq I_2$, e si continua. Con $I_k = n_k\mathbb{Z}$ questo dà
$$ n_1\mathbb{Z} \subsetneq n_2\mathbb{Z} \subsetneq n_3\mathbb{Z} \subsetneq \cdots , $$
e ogni $n_{k+1}$ è un divisore di $n_k$ più piccolo di $n_k$. Gli interi positivi non possono decrescere all'infinito, quindi la salita si ferma a un ideale massimale. L'argomento funziona in ogni anello in cui ogni catena strettamente crescente di ideali è finita. Il Capitolo 11 studia questi anelli.

Altri anelli, come quello delle funzioni continue su $[0, 1]$ nell'@ex:rquo-continuous, hanno catene infinite di ideali. Per essi serve il [[zorns-lemma|lemma di Zorn]] (@thm:fld-zorn).

## Il teorema di Krull

::: proposition prop:rquo-maximal-exists (Esistono ideali massimali)
Sia $R$ un anello commutativo e $I \neq R$ un ideale. Allora $I$ è contenuto in un ideale massimale di $R$.
:::

::: proof
Sia $\mathcal{S}$ l'insieme degli ideali $J$ di $R$ con $I \subseteq J$ e $J \neq R$, ordinato per inclusione. Non è vuoto, poiché $I \in \mathcal{S}$. Verifichiamo che ogni [[chain-in-order|catena]] in $\mathcal{S}$ abbia un limitazione superiore in $\mathcal{S}$ (@def:fld-chain). L'ideale $I$ è un limitazione superiore della catena vuota.

Sia $\mathcal{C}$ una catena non vuota in $\mathcal{S}$, e sia $U$ l'unione degli ideali in $\mathcal{C}$. Allora $U$ è un ideale:

- Siano $a, b \in U$, diciamo $a \in J_1$ e $b \in J_2$ con $J_1$, $J_2$ in $\mathcal{C}$. Poiché $\mathcal{C}$ è una catena, uno contiene l'altro, diciamo $J_1 \subseteq J_2$. Allora $a - b \in J_2 \subseteq U$.
- Sia $a \in U$ e $r \in R$, diciamo $a \in J_1$. Allora $ra \in J_1 \subseteq U$.

Inoltre $I \subseteq U$ e $1 \notin U$, poiché $1$ non appartiene a nessun ideale proprio. Quindi $U \in \mathcal{S}$, e $U$ contiene ogni elemento di $\mathcal{C}$.

Per il lemma di Zorn, $\mathcal{S}$ ha un [[maximal-element|elemento massimale]] $M$. Allora $M$ è un ideale massimale. Infatti, sia $J$ un ideale con $M \subseteq J \neq R$. Allora $J \in \mathcal{S}$, quindi $J = M$ per la scelta di $M$.
:::

::: lean prop:rquo-maximal-exists
:::

Il passo che richiede attenzione è che $1 \notin U$. Un ideale proprio è un ideale che non contiene $1$, e un'unione di ideali privi di $1$ non contiene $1$. È qui che l'anello ha bisogno della sua identità.

::: corollary cor:rquo-nonunit-maximal (Ogni elemento non invertibile appartiene a un ideale massimale)
Sia $R$ un anello commutativo con $1 \neq 0$.

1. $R$ ha un ideale massimale.
2. Un elemento $a$ di $R$ che non è un [[ring-unit|elemento invertibile]] appartiene a un ideale massimale.
:::

::: proof
1. Si applica la @prop:rquo-maximal-exists a $I = \{0\}$, che è proprio poiché $1 \neq 0$.
2. L'ideale $(a) = \{ra : r \in R\}$ contiene $1$ esattamente quando $ra = 1$ per un certo $r$, cioè quando $a$ è un elemento invertibile. Quindi $(a)$ è proprio, e la @prop:rquo-maximal-exists si applica ad esso.
:::

::: lean cor:rquo-nonunit-maximal
:::

::: pitfall pit:rquo-no-one (Un anello senza identità)
In questo libro un anello ha un $1$. Senza di esso, il teorema può non valere. Diamo al gruppo $(\mathbb{Q}, +)$ il prodotto $ab = 0$ per ogni $a$ e $b$. Allora ogni sottogruppo è un ideale. Supponiamo che $H$ sia un ideale massimale. Allora $\mathbb{Q}/H$ sarebbe un gruppo privo di sottogruppi diversi da sé stesso e da $\{0\}$, quindi sarebbe ciclico di ordine primo $p$. Allora $pa \in H$ per ogni razionale $a$. Ma ogni razionale è $p \cdot (a/p)$, quindi $H = \mathbb{Q}$, il che è una contraddizione. Quindi questo anello non ha ideali massimali.
:::

Il lemma di Zorn dimostra che $M$ esiste, ma non dice come trovarlo (@pit:fld-zorn-not-algorithm). Per gli anelli di questo libro un ideale massimale spesso si può trovare direttamente. In $F[x]$, un ideale proprio $(f)$ è contenuto in $(g)$ per ogni fattore irriducibile $g$ di $f$, come mostra la @sec:rquo-adjoin. Nell'esempio seguente è la compattezza a fare il lavoro del lemma di Zorn.

## Funzioni continue

::: example ex:rquo-continuous (Gli ideali massimali di $C[0, 1]$)
Sia $R = C[0, 1]$ l'anello delle funzioni continue reali su $[0, 1]$, con la somma e il prodotto dei valori. Per ogni $c \in [0, 1]$, la valutazione in $c$ manda $R$ su $\mathbb{R}$, quindi il suo nucleo
$$ M_c = \{f \in R : f(c) = 0\} $$
è un ideale massimale per il @thm:rquo-first-isomorphism e il @thm:rquo-prime-maximal.

Mostriamo che ogni ideale massimale $M$ è uno degli $M_c$. Supponiamo dapprima che $M$ non sia contenuto in alcun $M_c$. Allora per ogni $c$ esiste $f_c \in M$ con $f_c(c) \neq 0$, e per continuità $f_c$ non ha zeri su un intervallo aperto $U_c$ intorno a $c$. L'intervallo $[0, 1]$ è compatto, quindi un numero finito di questi intervalli, diciamo $U_{c_1}, \dots, U_{c_k}$, lo copre. Sia
$$ g = f_{c_1}^2 + \cdots + f_{c_k}^2 . $$
Allora $g \in M$, e $g(t) > 0$ per ogni $t$, poiché qualche $f_{c_i}$ non ha zeri vicino a $t$. Quindi $1/g$ è continua, $g$ è un elemento invertibile, e $M = R$, il che è una contraddizione. Quindi $M \subseteq M_c$ per un certo $c$, e poiché $M$ è massimale, $M = M_c$.

Quindi gli ideali massimali di $C[0, 1]$ corrispondono ai punti di $[0, 1]$. Il Capitolo 11 torna su questo legame tra punti e ideali massimali.
:::

::: check chk:rquo-zorn
1. Trova un ideale massimale di $\mathbb{Z}$ che contenga $(60)$. Quanti ce ne sono?
2. Nella dimostrazione della @prop:rquo-maximal-exists, dove si usa che $\mathcal{C}$ è una catena?
3. L'ideale $\{f \in C[0,1] : f(0) = f(1) = 0\}$ è massimale? Indica un ideale massimale che lo contenga.
:::
