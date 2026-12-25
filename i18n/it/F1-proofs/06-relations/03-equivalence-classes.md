---
title: Relazioni di equivalenza e classi di equivalenza
source: content/F1-proofs/06-relations/03-equivalence-classes.md
source_hash: "a21c5495"
translator: agent
reviewed_by: ""
---

Un negozio divide i calzini per colore. Due calzini sono «uguali» per chi compra quando hanno lo stesso colore, anche se sono oggetti diversi. La relazione «ha lo stesso colore di» ha tre proprietà: ogni calzino ha lo stesso colore di sé stesso, la relazione vale in entrambe le direzioni, e se il calzino $a$ si abbina a $b$ e $b$ si abbina a $c$, allora $a$ si abbina a $c$. Queste tre proprietà definiscono una relazione di equivalenza.

## Relazioni di equivalenza

::: definition def:equivalence-relation (Relazione di equivalenza)
Una **relazione di equivalenza** su un insieme $A$ è una relazione su $A$ che è riflessiva, simmetrica e transitiva.
:::

Spesso scriviamo $a \sim b$ per una relazione di equivalenza, e lo leggiamo «$a$ è equivalente a $b$». La relazione dice quali elementi sono «uguali per il nostro scopo» e dimentica le altre differenze.

::: example ex:rel-equivalence-examples (Relazioni di equivalenza)
1. L'uguaglianza su un qualsiasi insieme. È la più fine delle relazioni di equivalenza: nessuna coppia di elementi distinti è equivalente.
2. Su un insieme di persone, «è nato nello stesso mese di». Ogni persona ha un mese di nascita e due persone sono equivalenti quando i mesi coincidono.
3. Su $\mathbb{R}$, «$\lvert x \rvert = \lvert y \rvert$». Qui $x \sim y$ significa $y = x$ oppure $y = -x$.
4. Sull'insieme delle rette del piano, «è parallela a oppure coincide con».
5. Sull'insieme delle frazioni $\frac{a}{b}$ con $a$ e $b \neq 0$ interi, «$\frac{a}{b} \sim \frac{c}{d}$ quando $ad = bc$». Le frazioni $\frac12$ e $\frac24$ sono equivalenti. L'@exr:rel-rationals-quotient dimostra che questa è una relazione di equivalenza.
:::

Gli esempi 2 e 3 hanno la stessa forma: a ogni elemento si associa un'«etichetta», il mese o il valore assoluto, e due elementi sono equivalenti quando le loro etichette coincidono. Ognuna di queste relazioni è una relazione di equivalenza, perché l'uguaglianza delle etichette è riflessiva, simmetrica e transitiva. L'@exr:rel-kernel-equivalence trasforma questo in un enunciato sulle funzioni.

## Congruenza modulo n

L'orologio della @fig:clock-mod-12 dà l'esempio più importante.

::: example ex:rel-congruence (Congruenza modulo n)
Fissa un intero positivo $n$. Per gli interi $a$ e $b$ scriviamo
$$ a \equiv b \pmod{n} $$
e diciamo che $a$ è congruo a $b$ modulo $n$ quando $n$ divide $a - b$. Per esempio $14 \equiv 2 \pmod{12}$, poiché $14 - 2 = 12$, e $-10 \equiv 2 \pmod{12}$, poiché $-10 - 2 = -12$. La congruenza modulo $n$ è una relazione di equivalenza su $\mathbb{Z}$.

- Riflessiva: $a - a = 0 = n \cdot 0$.
- Simmetrica: se $a - b = nk$, allora $b - a = n(-k)$.
- Transitiva: se $a - b = nk$ e $b - c = nl$, allora $a - c = (a - b) + (b - c) = n(k + l)$.
:::

Il Capitolo 9 studia le congruenze in dettaglio. Qui ci servono solo la definizione e un fatto di scuola: ogni intero $a$ ha un resto $r \in \{0, 1, \dots, n - 1\}$ nella divisione per $n$, con $a = qn + r$ per un intero $q$. Allora $a \equiv r \pmod{n}$, poiché $a - r = qn$.

## Classi di equivalenza

::: definition def:equivalence-class (Classe di equivalenza)
Sia $\sim$ una relazione di equivalenza su un insieme $A$ e sia $a \in A$. La **classe di equivalenza** di $a$ è l'insieme
$$ [a] = \{x \in A : x \sim a\} $$
di tutti gli elementi equivalenti a $a$. Ogni elemento di $[a]$ è un rappresentante della classe.
:::

::: example ex:rel-classes-mod-3 (Le classi modulo 3)
Per la congruenza modulo 3 su $\mathbb{Z}$ ci sono tre classi:
$$ \begin{aligned} [0] &= \{\dots, -6, -3, 0, 3, 6, \dots\}, \\ [1] &= \{\dots, -5, -2, 1, 4, 7, \dots\}, \\ [2] &= \{\dots, -4, -1, 2, 5, 8, \dots\}. \end{aligned} $$
Ogni intero sta esattamente in una di queste classi, a seconda del resto della divisione per 3. Una classe ha molti nomi: $[1] = [4] = [-2]$, poiché 1, 4 e $-2$ sono rappresentanti della stessa classe.
:::

Per le persone dell'esempio 2 ci sono al massimo dodici classi, una per ogni mese, e una classe è vuota solo se nessuno è nato in quel mese. Anzi, una classe di equivalenza non è mai vuota, perché $a \in [a]$: quel mese non dà nessuna classe. La @fig:equivalence-classes mostra le classi di una relazione su un insieme finito.

::: figure fig:equivalence-classes {fig=f1-equivalence-classes width=0.55}
L'insieme $\{1, \dots, 12\}$ con la relazione «$a - b$ è un multiplo di 4». Le quattro classi sono i quattro spicchi. La classe di 5 è in colore: è $\{1, 5, 9\}$, e 1 e 9 sono altri suoi rappresentanti.
:::

La figura suggerisce che due classi sono uguali oppure disgiunte. È il fatto principale sulle classi.

::: proposition prop:class-equal-or-disjoint (Le classi sono uguali o disgiunte)
Sia $\sim$ una relazione di equivalenza su $A$ e siano $a, b \in A$.

1. $a \in [a]$.
2. $[a] = [b]$ se e solo se $a \sim b$.
3. Se $[a] \cap [b] \neq \varnothing$, allora $[a] = [b]$.
:::

::: proof
1. La relazione è riflessiva, quindi $a \sim a$, e $a \in [a]$.

2. Supponiamo $[a] = [b]$. Per il punto 1, $a \in [a] = [b]$, quindi $a \sim b$.

Viceversa, supponiamo $a \sim b$. Dimostriamo $[a] \subseteq [b]$. Sia $x \in [a]$. Allora $x \sim a$ e $a \sim b$, quindi $x \sim b$ per transitività, e $x \in [b]$. Per simmetria $b \sim a$, quindi lo stesso ragionamento con $a$ e $b$ scambiati dà $[b] \subseteq [a]$. Quindi $[a] = [b]$.

3. Sia $x \in [a] \cap [b]$. Allora $x \sim a$ e $x \sim b$. Per simmetria $a \sim x$, e per transitività $a \sim b$. Il punto 2 dà $[a] = [b]$.
:::

::: lean prop:class-equal-or-disjoint
:::

La dimostrazione usa ciascuna delle tre proprietà una volta: la riflessività nel punto 1, la transitività e la simmetria nel punto 2. Il punto 2 è la regola che usi più spesso: per dimostrare che due classi sono uguali, dimostra che due loro rappresentanti sono equivalenti.

::: check chk:rel-equivalence
1. Elenca le classi della relazione «$\lvert x \rvert = \lvert y \rvert$» su $\{-2, -1, 0, 1, 2\}$.
2. Quali tra gli interi $17$, $-3$, $29$ e $100$ stanno nella classe $[5]$ modulo 12?
3. Su $\mathbb{Z}$, poni $a \sim b$ quando $a - b$ è pari. Quante classi ci sono, e quali sono?
:::
