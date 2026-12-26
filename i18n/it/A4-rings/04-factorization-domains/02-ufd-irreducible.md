---
title: Elementi irriducibili ed elementi primi
source: content/A4-rings/04-factorization-domains/02-ufd-irreducible.md
source_hash: "fe6bdbf3"
translator: agent
reviewed_by: ""
---

F1 definisce un numero primo in due modi, che risultano equivalenti. Un primo $p$ non ha altri divisori oltre a $\pm 1$ e $\pm p$, e il lemma di Euclide afferma che $p \mid ab$ implica $p \mid a$ oppure $p \mid b$. In un dominio generale le due proprietà sono diverse, e ciascuna riceve un nome proprio.

## Le due definizioni

::: definition def:ufd-irreducible (Elemento irriducibile)
Un elemento $p$ di un dominio $R$ è un **elemento irriducibile** quando $p$ non è zero e non è un elemento invertibile, e $p = ab$ implica che $a$ o $b$ è un elemento invertibile.
:::

::: lean def:ufd-irreducible
:::

::: definition def:ufd-prime (Elemento primo)
Un elemento $p$ di un dominio $R$ è un **elemento primo** quando $p$ non è zero e non è un elemento invertibile, e $p \mid ab$ implica $p \mid a$ oppure $p \mid b$.
:::

::: lean def:ufd-prime
:::

Quindi un elemento irriducibile ammette solo le scomposizioni banali $p = u \cdot (u^{-1}p)$. In $\mathbb{Z}$ gli elementi irriducibili sono i numeri $\pm p$ al variare dei primi $p$, e per il @thm:euclid-lemma sono anche gli elementi primi. In $F[x]$ gli elementi irriducibili sono i [[irreducible-polynomial|polinomi irriducibili]] di A2, e il @lem:minp-euclid dimostra che sono anche primi. Entrambe le proprietà passano agli associati (@exr:ufd-associate-of-prime).

Gli elementi primi corrispondono agli ideali primi del Capitolo 2.

::: proposition prop:ufd-prime-ideal (Elementi primi e ideali primi)
Un elemento non nullo $p$ di un dominio $R$ è primo esattamente quando l'ideale principale $(p)$ è un ideale primo.
:::

::: proof
Per la @def:rquo-prime-ideal, $(p)$ è primo quando $(p) \neq R$ e $ab \in (p)$ implica $a \in (p)$ oppure $b \in (p)$. Ora $(p) \neq R$ significa che $p$ non è un elemento invertibile, e $x \in (p)$ significa $p \mid x$. Quindi le due condizioni dicono la stessa cosa.
:::

::: lean prop:ufd-prime-ideal
:::

::: proposition prop:ufd-prime-irreducible (Un elemento primo è irriducibile)
In un dominio ogni elemento primo è irriducibile.
:::

::: proof
Sia $p$ primo e $p = ab$. Allora $p \mid ab$, quindi $p \mid a$ oppure $p \mid b$. Supponiamo $p \mid a$, quindi $a = pc$. Allora $p = pcb$, e cancellando $p \neq 0$ si ottiene $cb = 1$. Quindi $b$ è un elemento invertibile. Il caso $p \mid b$ è analogo.
:::

::: lean prop:ufd-prime-irreducible
:::

Il viceversa non vale. La norma fornisce il controesempio.

## L'anello dei numeri a + b√−5

In $R = \mathbb{Z}[\sqrt{-5}]$ la norma è $N(a + b\sqrt{-5}) = a^2 + 5b^2$. È moltiplicativa, e gli elementi invertibili sono $1$ e $-1$, gli elementi di norma 1 (@prop:idom-units-norm). Se $x = yz$, allora $N(x) = N(y) N(z)$, quindi la norma trasforma una scomposizione in $R$ in una scomposizione di un intero positivo.

::: proposition prop:ufd-sqrt-minus-five (La fattorizzazione unica non vale in Z[√−5])
In $\mathbb{Z}[\sqrt{-5}]$ gli elementi $2$, $3$, $1 + \sqrt{-5}$ e $1 - \sqrt{-5}$ sono irriducibili, e nessuno di essi è primo. L'elemento $6$ ha le due scomposizioni
$$ 6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5}) , $$
e nessun fattore a sinistra è associato a un fattore a destra.
:::

::: proof
I quattro elementi hanno norme 4, 9, 6 e 6. Nessun elemento ha norma 2 o 3, poiché $a^2 + 5b^2 \leq 3$ impone $b = 0$, e allora $a^2 \in \{2, 3\}$ non ha soluzione intera (@fig:ufd-sqrt-minus-five).

Supponiamo che uno dei quattro elementi sia $yz$ con nessuno dei due fattori invertibile. Allora $N(y) > 1$ e $N(z) > 1$, e $N(y) N(z)$ è 4, 9 o 6. Quindi una tra $N(y)$ e $N(z)$ è 2 o 3, il che è impossibile. Quindi tutti e quattro sono irriducibili.

Ora $2$ divide $6 = (1 + \sqrt{-5})(1 - \sqrt{-5})$. Ma $2$ non divide nessuno dei due fattori, poiché $\tfrac12 (1 \pm \sqrt{-5})$ non appartiene a $R$. Quindi $2$ non è primo. Allo stesso modo $3$ divide il prodotto e nessuno dei fattori, e $1 \pm \sqrt{-5}$ divide $2 \cdot 3$ ma non divide né $2$ né $3$, per via delle norme: $6 \nmid 4$ e $6 \nmid 9$. Infine, gli associati hanno la stessa norma, e le norme 4 e 9 sono diverse da 6.
:::

::: lean prop:ufd-sqrt-minus-five
:::

::: figure fig:ufd-sqrt-minus-five {fig=a4-ufd-sqrt-minus-five width=0.85}
Il reticolo $\mathbb{Z}[\sqrt{-5}]$ nel piano, con il punto $a + b\sqrt{-5}$ in $(a, b\sqrt 5)$. Le circonferenze hanno raggio $\sqrt n$ per le norme $n = 1, \dots, 9$. Le circonferenze piene contengono punti del reticolo, quelle tratteggiate non ne contengono. Le circonferenze di norma 2 e 3 sono tratteggiate, quindi gli elementi di norma 4, 6 e 9 non possono scomporsi.
:::

Quindi in $\mathbb{Z}[\sqrt{-5}]$ un elemento irriducibile non è necessariamente primo, e la scomposizione in elementi irriducibili non è unica. Il resto del capitolo trova condizioni su un dominio sotto cui entrambi i problemi spariscono.

::: pitfall pit:ufd-norm-not-prime (Una norma prima e un elemento primo)
Se $N(x)$ è un numero primo, allora $x$ è irriducibile, poiché la norma di un fattore proprio sarebbe un fattore proprio di $N(x)$. Il viceversa è falsa: $3$ è irriducibile in $\mathbb{Z}[\sqrt{-5}]$ con norma 9, e in $\mathbb{Z}[i]$ l'elemento primo $3$ ha anch'esso norma 9.
:::

::: check chk:ufd-irreducible
1. $5$ è irriducibile in $\mathbb{Z}[i]$? E $1 + 2i$?
2. Dimostra che $\sqrt{-5}$ è irriducibile e primo in $\mathbb{Z}[\sqrt{-5}]$. (Suggerimento: calcola $\mathbb{Z}[\sqrt{-5}]/(\sqrt{-5})$.)
3. $x$ è irriducibile in $\mathbb{Z}[x]$? E $2x$?
4. Trova tutti gli elementi di norma 9 in $\mathbb{Z}[\sqrt{-5}]$. Quali di essi sono associati a $3$? Trova una scomposizione di $9$ diversa da $3 \cdot 3$.
:::
