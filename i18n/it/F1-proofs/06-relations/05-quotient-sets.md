---
title: Insiemi quoziente e funzioni ben definite
source: content/F1-proofs/06-relations/05-quotient-sets.md
source_hash: "c07f1dd4"
translator: agent
reviewed_by: ""
---

Una relazione di equivalenza taglia un insieme in classi. Il passo successivo è trattare ogni classe come un unico oggetto. Le dodici ore di un orologio sono le classi degli interi modulo 12, e puoi sommare le ore: le 10 più 4 ore fanno le 2. Questa sezione rende precisi questi insiemi di classi e spiega l'unico rischio nel lavorare con esse.

## L'insieme quoziente

::: definition def:quotient-set (Insieme quoziente)
Sia $\sim$ una relazione di equivalenza su un insieme $A$. L'**insieme quoziente** di $A$ rispetto a $\sim$ è l'insieme delle classi di equivalenza,
$$ A/{\sim} = \{[a] : a \in A\} . $$
L'applicazione quoziente è la funzione $q \colon A \to A/{\sim}$ con $q(a) = [a]$.
:::

Gli elementi di $A/{\sim}$ sono insiemi, le classi, ma noi pensiamo a ogni classe come a un unico oggetto. L'applicazione quoziente è suriettiva, poiché ogni classe $[a]$ è il valore $q(a)$. Due elementi hanno lo stesso valore esattamente quando sono equivalenti, per la @prop:class-equal-or-disjoint.

::: example ex:rel-integers-mod-n (Gli interi modulo n)
Per la congruenza modulo $n$ su $\mathbb{Z}$, l'insieme quoziente si scrive $\mathbb{Z}_n$, oppure $\mathbb{Z}/n\mathbb{Z}$. Ha esattamente $n$ elementi,
$$ \mathbb{Z}_n = \{[0], [1], \dots, [n - 1]\} . $$
Ogni intero è congruo al proprio resto nella divisione per $n$, quindi ogni classe è una tra $[0], \dots, [n - 1]$. Queste $n$ classi sono distinte, poiché due resti $r \neq s$ in $\{0, \dots, n - 1\}$ differiscono per meno di $n$, quindi $n$ non divide $r - s$. Le dodici ore dell'orologio sono $\mathbb{Z}_{12}$.
:::

## Funzioni ben definite

Vogliamo definire funzioni su un insieme quoziente. L'idea naturale è prendere una classe, scegliere un rappresentante e calcolare con esso. Perché ciò abbia senso, la risposta non deve dipendere dal rappresentante che scegliamo.

::: example ex:rel-not-well-defined (Una regola che non è una funzione)
Prova a definire $f \colon \mathbb{Z}_4 \to \mathbb{Z}$ ponendo $f([a]) = a$. Allora $[0] = [4]$, ma la regola dà $f([0]) = 0$ e $f([4]) = 4$. La regola assegna due valori diversi a un elemento di $\mathbb{Z}_4$, quindi non definisce una funzione. Prova invece con la regola $g([a]) = [a^2]$ da $\mathbb{Z}_4$ a $\mathbb{Z}_4$. Ora $[0] = [4]$ e $[0^2] = [0] = [16] = [4^2]$, e la proposizione successiva mostra che questa regola definisce una funzione.
:::

Una regola su un insieme quoziente è ben definita se rappresentanti equivalenti danno sempre lo stesso valore. La proposizione seguente dice che questa condizione basta.

::: proposition prop:well-defined-quotient-map (Funzioni su un insieme quoziente)
Sia $\sim$ una relazione di equivalenza su $A$, e sia $g \colon A \to B$ una funzione tale che
$$ a \sim a' \implies g(a) = g(a') \qquad \text{per ogni } a, a' \in A . $$
Allora esiste esattamente una funzione $\bar g \colon A/{\sim} \to B$ con $\bar g([a]) = g(a)$ per ogni $a \in A$. In altre parole, $\bar g \circ q = g$.
:::

::: proof
Definiamo $\bar g$ mediante il suo grafico, come nella @def:function: sia $\Gamma$ l'insieme delle coppie $([a], g(a))$ per $a \in A$. Verifichiamo che ogni classe $C \in A/{\sim}$ sia la prima componente di esattamente una coppia di $\Gamma$. C'è almeno una coppia, poiché $C = [a]$ per un certo $a$. Supponiamo che $([a], g(a))$ e $([a'], g(a'))$ siano due coppie di $\Gamma$ con $[a] = [a']$. Allora $a \sim a'$ per la @prop:class-equal-or-disjoint, quindi $g(a) = g(a')$ per ipotesi, e le due coppie sono uguali. Quindi $\Gamma$ è il grafico di una funzione $\bar g$, e $\bar g([a]) = g(a)$.

Se $h$ è un'altra funzione con $h([a]) = g(a)$ per ogni $a$, allora $h$ e $\bar g$ coincidono su ogni classe, poiché ogni classe ha la forma $[a]$. Quindi $h = \bar g$ per la @prop:fun-equal-functions.
:::

::: lean prop:well-defined-quotient-map
:::

Quando definiamo una funzione su un insieme quoziente mediante una formula scritta con un rappresentante, la dimostrazione che la formula è ben definita consiste nel verificare l'ipotesi della @prop:well-defined-quotient-map.

::: example ex:rel-addition-mod-n (Addizione e moltiplicazione modulo n)
Definiamo la somma e il prodotto di due classi in $\mathbb{Z}_n$ ponendo
$$ [a] + [b] = [a + b], \qquad [a] \cdot [b] = [ab] . $$
Verifichiamo che entrambe le regole sono ben definite. Siano $a \equiv a'$ e $b \equiv b' \pmod{n}$, quindi $a - a' = nk$ e $b - b' = nl$. Allora
$$ (a + b) - (a' + b') = n(k + l), \qquad ab - a'b' = a(b - b') + (a - a')b' = n(al + kb') . $$
Dunque $a + b \equiv a' + b'$ e $ab \equiv a'b' \pmod{n}$, e le classi a destra non dipendono dai rappresentanti. Sull'orologio, $[10] + [4] = [14] = [2]$ in $\mathbb{Z}_{12}$.
:::

Queste regole prendono due classi in ingresso, quindi sono funzioni su $\mathbb{Z}_n \times \mathbb{Z}_n$. La verifica è la stessa della @prop:well-defined-quotient-map, con una coppia di rappresentanti al posto di uno solo.

## Gli interi da coppie di numeri naturali

Supponi di conoscere i numeri naturali $\mathbb{N} = \{0, 1, 2, \dots\}$ con la loro addizione, ma non ancora i numeri negativi. Un insieme quoziente costruisce gli interi. L'idea è che una coppia $(a, b)$ di numeri naturali rappresenti la differenza $a - b$, che può essere negativa. Molte coppie rappresentano la stessa differenza: $(3, 1)$, $(4, 2)$ e $(7, 5)$ rappresentano tutte 2. La condizione $a - b = c - d$ usa la sottrazione, che non abbiamo ancora, quindi la scriviamo come $a + d = b + c$.

::: definition def:int-pair (Interi come classi di coppie)
Su $\mathbb{N} \times \mathbb{N}$, poniamo $(a, b) \sim (c, d)$ se $a + d = b + c$. Gli interi sono gli elementi dell'insieme quoziente $(\mathbb{N} \times \mathbb{N})/{\sim}$.
:::

Dobbiamo verificare che $\sim$ sia una relazione di equivalenza. È riflessiva, poiché $a + b = b + a$, e simmetrica, poiché $a + d = b + c$ dà $c + b = d + a$. Per la transitività, siano $a + d = b + c$ e $c + f = d + e$. Sommando le due equazioni si ottiene
$$ a + d + c + f = b + c + d + e . $$
Ora cancelliamo $c + d$ da entrambi i membri, il che è lecito in $\mathbb{N}$, e si ottiene $a + f = b + e$, cioè $(a, b) \sim (e, f)$. La @fig:int-from-pairs mostra le classi: ogni classe è una diagonale della griglia $\mathbb{N} \times \mathbb{N}$.

::: figure fig:int-from-pairs {fig=f1-int-from-pairs width=0.45}
Le coppie $(a, b)$ con $0 \leq a, b \leq 5$. Ogni linea tratteggiata unisce le coppie di una classe, e la sua etichetta è l'intero $a - b$ che la classe rappresenta. La classe di $(3, 1)$ è l'intero 2.
:::

::: proposition prop:int-from-pairs (Gli interi da coppie)
Sia $\sim$ la relazione della @def:int-pair.

1. Ogni classe contiene esattamente una coppia della forma $(m, 0)$ oppure $(0, m)$ con $m \in \mathbb{N}$, dove $(0, 0)$ conta una volta sola.
2. La regola $[(a, b)] + [(c, d)] = [(a + c, b + d)]$ è ben definita.
3. L'applicazione $\mathbb{N} \to (\mathbb{N} \times \mathbb{N})/{\sim}$, $m \mapsto [(m, 0)]$, è iniettiva e conserva l'addizione: $[(m, 0)] + [(k, 0)] = [(m + k, 0)]$.
:::

::: proof
1. Sia $(a, b)$ una coppia. Se $a \geq b$, poniamo $m = a - b \in \mathbb{N}$. Allora $a + 0 = b + m$, quindi $(a, b) \sim (m, 0)$. Se $a < b$, poniamo $m = b - a$. Allora $a + m = b + 0$, quindi $(a, b) \sim (0, m)$. Due coppie distinte di questa forma non sono equivalenti: $(m, 0) \sim (k, 0)$ significa $m = k$, $(0, m) \sim (0, k)$ significa $k = m$, e $(m, 0) \sim (0, k)$ significa $m + k = 0$, quindi $m = k = 0$.

2. Siano $(a, b) \sim (a', b')$ e $(c, d) \sim (c', d')$, quindi $a + b' = b + a'$ e $c + d' = d + c'$. Sommando si ottiene $(a + c) + (b' + d') = (b + d) + (a' + c')$, il che dice $(a + c, b + d) \sim (a' + c', b' + d')$.

3. Se $[(m, 0)] = [(k, 0)]$, allora $m + 0 = 0 + k$, quindi $m = k$. La somma è $[(m + k, 0 + 0)] = [(m + k, 0)]$ per la regola del punto 2.
:::

Dunque la classe $[(m, 0)]$ può fare da numero naturale $m$, e scriviamo $-m$ per la classe $[(0, m)]$. Il punto 1 afferma che ogni intero è $m$ oppure $-m$ per un numero naturale $m$, come ti aspetti. Il Capitolo 11 completa questa costruzione: definisce la moltiplicazione e l'ordine, dimostra le regole dell'aritmetica e costruisce i numeri razionali a partire dagli interi nello stesso modo.

::: check chk:rel-quotients
1. Calcola $[5] + [9]$ e $[5] \cdot [9]$ in $\mathbb{Z}_{12}$, come classi $[r]$ con $0 \leq r < 12$.
2. La regola $f([a]) = [2a]$ da $\mathbb{Z}_6$ a $\mathbb{Z}_6$ è ben definita? E la regola $h([a]) = [a]$ da $\mathbb{Z}_6$ a $\mathbb{Z}_4$?
3. Quale coppia della forma $(m, 0)$ oppure $(0, m)$ appartiene alla classe di $(2, 7)$? Quale intero è questa classe?
:::
