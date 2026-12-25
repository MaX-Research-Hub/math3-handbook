---
title: Il coniugato e la divisione
source: content/S23-vectors-and-complex-numbers/06-square-minus-one/04-conjugate.md
source_hash: "2378045f"
translator: agent
reviewed_by: ""
---

La divisione per un numero reale è facile: $\frac{6 + 4i}{2} = 3 + 2i$. Per dividere per un numero come $1 - 2i$, prima rendiamo reale il denominatore. Conosci un trucco dello stesso tipo per le radici quadrate:
$$ \frac{1}{2 + \sqrt{3}} = \frac{2 - \sqrt{3}}{(2 + \sqrt{3})(2 - \sqrt{3})} = \frac{2 - \sqrt{3}}{4 - 3} = 2 - \sqrt{3}. $$
Il prodotto $(2 + \sqrt{3})(2 - \sqrt{3})$ non contiene più radici quadrate. Per i numeri complessi la stessa idea funziona con $a + bi$ e $a - bi$.

::: definition def:cx-conjugate (Coniugato)
Il **coniugato** del numero complesso $z = a + bi$ è il numero complesso
$$ \overline{z} = a - bi. $$
:::

::: lean def:cx-conjugate
:::

Si legge $\overline{z}$ come «z barra». Il coniugato mantiene la parte reale e cambia segno alla parte immaginaria. Per esempio $\overline{3 + 4i} = 3 - 4i$, $\overline{-2i} = 2i$ e $\overline{5} = 5$. I numeri $z$ e $\overline{z}$ sono una coppia: ciascuno è il coniugato dell'altro.

::: proposition prop:cx-conj-rules (Regole del coniugato)
Siano $z = a + bi$ e $w$ numeri complessi. Allora

(a) $z + \overline{z} = 2\operatorname{Re} z$ e $z - \overline{z} = 2i\operatorname{Im} z$;

(b) $z\overline{z} = a^2 + b^2$, un numero reale non negativo, e $z\overline{z} = 0$ solo per $z = 0$;

(c) $\overline{z + w} = \overline{z} + \overline{w}$ e $\overline{zw} = \overline{z}\,\overline{w}$;

(d) $\overline{\overline{z}} = z$, e $\overline{z} = z$ esattamente quando $z$ è reale.
:::

::: proof
(a) $(a + bi) + (a - bi) = 2a$ e $(a + bi) - (a - bi) = 2bi$.

(b) Per la regola $(x + y)(x - y) = x^2 - y^2$,
$$ z\overline{z} = (a + bi)(a - bi) = a^2 - b^2 i^2 = a^2 + b^2. $$ {#eq:cx-norm}
Una somma di due quadrati di numeri reali non è negativa, ed è 0 solo quando $a = 0$ e $b = 0$.

(c) La regola per le somme vale parte per parte. Per i prodotti sia $w = c + di$. Per l'@eq:cx-product, $zw = (ac - bd) + (ad + bc)i$, quindi $\overline{zw} = (ac - bd) - (ad + bc)i$. Inoltre, sempre per l'@eq:cx-product,
$$ \overline{z}\,\overline{w} = (a - bi)(c - di) = (ac - bd) + (-ad - bc)i. $$
I due risultati sono uguali.

(d) $\overline{z} = z$ significa $-b = b$, cioè $b = 0$.
:::

::: lean prop:cx-conj-rules
:::

La @fig:cx-conj-grid mostra la regola (b) sotto forma di tabella. Le due celle con $i$ si cancellano, e la cella con $i^2$ dà $+b^2$.

::: figure fig:cx-conj-grid {fig=s23-cx-conj-grid width=0.85}
Il prodotto di un numero complesso per il suo coniugato. (a) Le celle $-abi$ e $abi$ si cancellano, e $-b^2 i^2 = b^2$, quindi il prodotto è il numero reale $a^2 + b^2$. (b) $(3 + 4i)(3 - 4i) = 9 + 16 = 25$.
:::

## Divisione

Sia $w \ne 0$. Il quoziente $\frac{z}{w}$ è il numero $q$ tale che $qw = z$. Per trovarlo, moltiplichiamo numeratore e denominatore per $\overline{w}$:
$$ \frac{z}{w} = \frac{z\,\overline{w}}{w\,\overline{w}}. $$ {#eq:cx-divide}
Per la @prop:cx-conj-rules (b) il denominatore $w\overline{w}$ è un numero reale positivo, e per questo numero dividiamo entrambe le parti di $z\overline{w}$. Il risultato $q$ soddisfa $qw = z$, perché $\frac{z\overline{w}}{w\overline{w}}\,w = z\,\frac{\overline{w}w}{w\overline{w}} = z$. Per $z = 1$ e $w = a + bi$ si ottiene l'inverso:
$$ \frac{1}{a + bi} = \frac{a - bi}{a^2 + b^2} = \frac{a}{a^2 + b^2} - \frac{b}{a^2 + b^2}\,i. $$ {#eq:cx-inverse}

::: example ex:cx-divide
$$ \frac{3 + 4i}{1 - 2i} = \frac{(3 + 4i)(1 + 2i)}{(1 - 2i)(1 + 2i)} = \frac{3 + 6i + 4i + 8i^2}{1 + 4} = \frac{-5 + 10i}{5} = -1 + 2i. $$
Verifica: $(-1 + 2i)(1 - 2i) = -1 + 2i + 2i - 4i^2 = 3 + 4i$. Inoltre $\frac{1}{2 + i} = \frac{2 - i}{5} = \frac{2}{5} - \frac{1}{5}i$, e $\frac{1}{i} = \frac{-i}{1} = -i$, come nella Sezione 3.
:::

::: example ex:cx-linear
Risolvi $(1 + i)z = 3 - i$. Dividi per $1 + i$:
$$ z = \frac{3 - i}{1 + i} = \frac{(3 - i)(1 - i)}{(1 + i)(1 - i)} = \frac{3 - 3i - i + i^2}{2} = \frac{2 - 4i}{2} = 1 - 2i. $$
Verifica: $(1 + i)(1 - 2i) = 1 - 2i + i - 2i^2 = 3 - i$.
:::

Quindi ogni numero complesso diverso da 0 ha un inverso, e le quattro operazioni dell'aritmetica funzionano in $\mathbb{C}$ come in $\mathbb{R}$, senza divisione per 0. Nei volumi successivi un insieme di numeri con queste proprietà si chiama un [campo]{.idx}.

::: pitfall pit:cx-divide-parts (Non dividere parte per parte)
$\frac{6 + 8i}{2 + 4i}$ non è $3 + 2i$. Prova a moltiplicare: $(3 + 2i)(2 + 4i) = 6 + 12i + 4i + 8i^2 = -2 + 16i$, non $6 + 8i$. La divisione parte per parte è corretta solo quando il denominatore è reale. Il quoziente corretto è $\frac{(6 + 8i)(2 - 4i)}{20} = \frac{44 - 8i}{20} = \frac{11}{5} - \frac{2}{5}i$.
:::

::: check chk:cx-conjugate
1. Scrivi i coniugati di $4 - 7i$, $-3i$ e $6$.
2. Calcola $(5 + 2i)(5 - 2i)$.
3. Calcola $\frac{2 + 3i}{1 + i}$ e $\frac{1}{3 - 4i}$, e verifica il primo moltiplicando.
:::
