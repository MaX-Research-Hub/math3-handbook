---
title: Il corpo dei numeri complessi
source: content/N5-complex-analysis/01-holomorphic/01-hol-complex-field.md
source_hash: "2f9d545b"
translator: agent
reviewed_by: ""
---

L'equazione $x^2 + 1 = 0$ non ha soluzione reale, poiché il quadrato di un numero reale non è mai negativo. Costruiamo un corpo più grande in cui abbia una soluzione. La costruzione non usa altro che coppie di numeri reali, quindi si fonda sui numeri reali di N1 e non richiede nuovi assiomi.

## La definizione

::: definition def:hol-complex-field (Numeri complessi)
Il **corpo dei numeri complessi** $\mathbb{C}$ è l'insieme $\mathbb{R}^2$ delle coppie di numeri reali con la somma e il prodotto
$$ (a, b) + (c, d) = (a + c, \; b + d), \qquad (a, b)(c, d) = (ac - bd, \; ad + bc) . $$ {#eq:hol-product}
Un elemento di $\mathbb{C}$ è un numero complesso.
:::

::: lean def:hol-complex-field
:::

Le coppie $(a, 0)$ si sommano e si moltiplicano come i numeri reali $a$, per l'@eq:hol-product. Scriviamo quindi $a$ per $(a, 0)$, e $\mathbb{R}$ diventa un sottoinsieme di $\mathbb{C}$. Scriviamo $i$ per la coppia $(0, 1)$. Allora l'@eq:hol-product dà $i^2 = (0, 1)(0, 1) = (-1, 0) = -1$, e $(a, b) = a + bi$. Per moltiplicare, sviluppiamo il prodotto e sostituiamo $i^2$ con $-1$. Per $z = a + bi$ chiamiamo $a = \operatorname{Re} z$ la parte reale e $b = \operatorname{Im} z$ la parte immaginaria. Entrambe sono numeri reali. Un numero con parte reale $0$ è immaginario puro.

::: theorem thm:hol-field (I numeri complessi formano un corpo)
Con le operazioni @eq:hol-product, $\mathbb{C}$ è un [[field|campo]] (@def:field). Contiene $\mathbb{R}$ come sottocorpo, e $i^2 = -1$. Ogni $z = a + bi \neq 0$ ha l'inverso
$$ \frac{1}{z} = \frac{a - bi}{a^2 + b^2} . $$ {#eq:hol-inverse}
:::

::: proof
La somma è la somma dei vettori in $\mathbb{R}^2$, quindi è associativa e commutativa, con $0 = (0, 0)$ e $-(a, b) = (-a, -b)$. Il prodotto è commutativo, poiché $ac - bd$ e $ad + bc$ non cambiano quando si scambiano $(a, b)$ e $(c, d)$. Il numero $1 = (1, 0)$ è neutro. La proprietà associativa e quella distributiva sono identità tra polinomi in sei variabili reali; sviluppiamo entrambi i membri e confrontiamo. Per esempio, sia $((a + bi)(c + di))(e + fi)$ sia $(a + bi)((c + di)(e + fi))$ hanno parte reale $ace - bde - adf - bcf$. Per $z \neq 0$ si ha $a^2 + b^2 > 0$, e $(a + bi)(a - bi) = a^2 + b^2$, quindi l'@eq:hol-inverse è un inverso.
:::

::: lean thm:hol-field
:::

::: example ex:hol-quotient (Un quoziente)
Per dividere per $1 - i$, moltiplica numeratore e denominatore per $1 + i$:
$$ \frac{2 + 3i}{1 - i} = \frac{(2 + 3i)(1 + i)}{(1 - i)(1 + i)} = \frac{-1 + 5i}{2} = -\frac12 + \frac52 i . $$
:::

## Coniugato e modulo

::: definition def:hol-conjugate (Coniugazione complessa)
Per $z = a + bi$, il numero $\bar z = a - bi$ è il coniugato di $z$. L'applicazione $z \mapsto \bar z$ è la **coniugazione complessa**.
:::

::: lean def:hol-conjugate
:::

La coniugazione è la riflessione di $\mathbb{R}^2$ rispetto all'asse reale. Conserva somme e prodotti: $\overline{z + w} = \bar z + \bar w$ e $\overline{zw} = \bar z \, \bar w$, per l'@eq:hol-product. È la propria inversa, e fissa esattamente i numeri reali. La parte reale e quella immaginaria sono
$$ \operatorname{Re} z = \frac{z + \bar z}{2}, \qquad \operatorname{Im} z = \frac{z - \bar z}{2i} . $$ {#eq:hol-re-im}

::: definition def:hol-modulus (Modulo)
Il **modulo di un numero complesso** $z = a + bi$ è il numero reale $|z| = \sqrt{a^2 + b^2}$.
:::

::: lean def:hol-modulus
:::

Il modulo è la lunghezza euclidea del vettore $(a, b)$ e $|z - w|$ è la distanza dei punti $z$ e $w$ del piano. Per un numero reale il modulo è il [[absolute-value|valore assoluto]] di N1. La dimostrazione del @thm:hol-field ha mostrato la regola
$$ z \bar z = |z|^2 , $$ {#eq:hol-z-zbar}
che dà $1/z = \bar z / |z|^2$ ed è la fonte della maggior parte dei calcoli con i moduli.

::: theorem thm:hol-triangle (Regole del modulo)
Per tutti $z, w \in \mathbb{C}$:

1. $|z| \ge 0$, con uguaglianza solo per $z = 0$, e $|\bar z| = |z|$;
2. $|zw| = |z| \, |w|$;
3. $|\operatorname{Re} z| \le |z|$ e $|\operatorname{Im} z| \le |z|$;
4. $|z + w| \le |z| + |w|$ (disuguaglianza triangolare), e $\big| |z| - |w| \big| \le |z - w|$.
:::

::: proof
Il punto 1 segue dalla definizione. Per il punto 2, @eq:hol-z-zbar dà $|zw|^2 = zw \, \overline{zw} = z \bar z \, w \bar w = |z|^2 |w|^2$, ed entrambi i moduli sono almeno $0$. Il punto 3 vale poiché $a^2 \le a^2 + b^2$. Per il punto 4, sviluppa con l'@eq:hol-z-zbar e l'@eq:hol-re-im:
$$ |z + w|^2 = (z + w)(\bar z + \bar w) = |z|^2 + 2 \operatorname{Re}(z \bar w) + |w|^2 \le |z|^2 + 2|z||w| + |w|^2 , $$
per i punti 2 e 3. Il secondo membro è $(|z| + |w|)^2$. La seconda disuguaglianza segue dalla prima applicata a $z = (z - w) + w$ e a $w = (w - z) + z$.
:::

::: lean thm:hol-triangle
:::

L'identità nella dimostrazione del punto 4 è il teorema del coseno, poiché $\operatorname{Re}(z \bar w)$ è il prodotto scalare dei vettori $z$ e $w$ di $\mathbb{R}^2$.

## Nessun ordine

Il corpo $\mathbb{R}$ è un [[ordered-field|campo ordinato]] (@def:reals-ordered-field). Il corpo $\mathbb{C}$ è più grande, e paga la radice quadrata di $-1$ con il proprio ordine.

::: proposition prop:hol-no-order (I numeri complessi non hanno ordine)
Nessun ordine su $\mathbb{C}$ lo rende un corpo ordinato.
:::

::: proof
In un corpo ordinato ogni quadrato è almeno $0$, e $1 = 1^2 > 0$. Quindi $-1 = i^2 \ge 0$, e aggiungendo $1$ si ottiene $0 \ge 1$, che è falso.
:::

::: lean prop:hol-no-order
:::

Quindi ogni disuguaglianza in questo libro è tra numeri reali: moduli, parti reali, parti immaginarie o argomenti.

::: pitfall
Il numero $i$ non è «la» radice quadrata di $-1$ in nessun senso che una formula possa usare. Il numero $-i$ è una seconda radice, e la coniugazione complessa le scambia tra loro e conserva tutte le operazioni. Una regola come $\sqrt{zw} = \sqrt z \sqrt w$ fallisce per questa ragione: con $\sqrt{-1} = i$ darebbe $1 = \sqrt{(-1)(-1)} = i \cdot i = -1$. @sec:hol-polar rende precisa la scelta di una radice.
:::

::: check chk:hol-complex-field
1. Calcola $(1 + 2i)(3 - i)$, $(1 + i)^4$ e $1/(3 + 4i)$.
2. Dimostra che $|z| = 1$ esattamente quando $1/z = \bar z$.
3. Quando vale l'uguaglianza in $|z + w| \le |z| + |w|$?
:::
