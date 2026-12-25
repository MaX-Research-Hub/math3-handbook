---
title: Il quadrato raddoppiato
source: content/S12-geometry-and-transformations/08-root-two/01-irr-doubled-square.md
source_hash: "c6c9c265"
translator: agent
reviewed_by: ""
---

Circa 2400 anni fa, lo scrittore greco Platone scrisse un dialogo intitolato *Menone*. Nel dialogo Socrate disegna sulla sabbia un quadrato di lato 2 piedi. La sua area è di 4 piedi quadrati. Socrate chiede a un giovane servo: quanto è lungo il lato di un quadrato con area doppia, cioè 8 piedi quadrati? La @fig:irr-meno mostra i tre tentativi del dialogo.

::: figure fig:irr-meno {fig=s12-irr-meno width=0.95}
(a) Un quadrato di lato 2 ha area 4. (b) Se raddoppi il lato, l'area è 16, quattro volte tanto. (c) Il quadrato sulle diagonali di quattro quadrati così è la metà del quadrato grande, quindi la sua area è 8.
:::

Il servo prima raddoppia il lato. Ma un quadrato di lato 4 ha area 16, quattro volte tanto, non doppia. Poi prova con un lato di 3, ma $3^2 = 9$, che è di nuovo troppo grande. La risposta di Socrate è il quadrato in (c). I suoi lati sono le diagonali dei quattro quadratini piccoli. Ogni diagonale taglia un quadratino piccolo in due triangoli uguali, e il quadrato inclinato contiene metà di ogni quadratino piccolo. Quindi la sua area è $4 \cdot 2 = 8$.

## La diagonale di un quadrato unitario

Fai ora la stessa cosa con un quadrato di lato 1. La @fig:irr-diagonal mostra quattro quadrati così e il quadrato sulle loro diagonali.

::: figure fig:irr-diagonal {fig=s12-irr-diagonal width=0.45}
Quattro quadrati di lato 1 formano un quadrato di area 4. Il quadrato inclinato sulle quattro diagonali contiene quattro mezzi quadrati, quindi la sua area è 2, e il suo lato $d$ è la diagonale di un quadratino piccolo.
:::

::: proposition prop:irr-diagonal (La diagonale di un quadrato unitario)
La diagonale di un quadrato di lato 1 ha lunghezza $\sqrt{2}$.
:::

::: proof
Sia $d$ la lunghezza della diagonale. Il quadrato inclinato nella @fig:irr-diagonal ha lato $d$, quindi la sua area è $d^2$. Contiene quattro triangoli, e ogni triangolo è metà di un quadrato di area 1. Quindi $d^2 = 4 \cdot \frac{1}{2} = 2$. Inoltre $d > 0$, perché è una lunghezza. Per il @thm:sqr-one-root, l'unico numero $d \ge 0$ con $d^2 = 2$ è $\sqrt{2}$. Quindi $d = \sqrt{2}$.
:::

 Allo stesso modo, un quadrato di lato $s$ ha una diagonale di lunghezza $\sqrt{2} \cdot s$. La dimostrazione è la stessa, con quattro triangoli di area $\frac{1}{2} s^2$, quindi $d^2 = 2s^2$ e $d = \sqrt{2s^2} = \sqrt{2} \cdot s$ per il @thm:sqr-product.

## Quanto vale la radice di 2?

Stringi $\sqrt{2}$ come nella @sec:sqr-between. Poiché $1^2 = 1 < 2 < 4 = 2^2$, la radice sta tra 1 e 2. Poi
$$
1.4^2 = 1.96 < 2 < 2.25 = 1.5^2, \qquad 1.41^2 = 1.9881 < 2 < 2.0164 = 1.42^2 .
$$
Quindi $1.41 < \sqrt{2} < 1.42$, come mostrava il righello sulla piastrella. Una calcolatrice dà $\sqrt{2} \approx 1.41421356$.

::: example ex:irr-paper (Un foglio di carta)
Un foglio A4 è largo 210 mm e lungo 297 mm, e $297 \div 210 \approx 1.414$. Quindi il lato lungo è circa $\sqrt{2}$ volte il lato corto. Piega il foglio a metà lungo il suo lato lungo, come nella @fig:irr-paper. La metà è un foglio A5, di 148 mm per 210 mm, e $210 \div 148 \approx 1.419$. Ha quasi la stessa forma. I formati A usano il rapporto $\sqrt{2}$ proprio per questo motivo. Se il lato lungo è $\sqrt{2}$ volte il lato corto, la metà ha lati $\frac{\sqrt{2}}{2}$ e $1$ se il lato corto è 1. Il rapporto tra i suoi lati è di nuovo $1 \div \frac{\sqrt{2}}{2} = \frac{2}{\sqrt{2}} = \sqrt{2}$.
:::

::: figure fig:irr-paper {fig=s12-irr-paper width=0.45}
Un foglio A4 piegato a metà dà due fogli A5, e un foglio A5 piegato a metà dà due fogli A6. Ogni foglio ha la stessa forma: il suo lato lungo è circa $\sqrt{2}$ volte il lato corto.
:::

::: check chk:irr-diagonal
1. Quanto è lunga la diagonale di un quadrato di lato 5 cm? Dai il valore esatto e un valore con una cifra decimale.
2. Un quadrato ha area 8. Quanto misura il suo lato? Confronta il risultato con la @fig:irr-meno.
3. Stringi $\sqrt{2}$ tra due numeri con tre cifre decimali.
:::
