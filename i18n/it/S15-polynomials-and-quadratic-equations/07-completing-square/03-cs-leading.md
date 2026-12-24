---
title: Quando il coefficiente direttore non è 1
source: content/S15-polynomials-and-quadratic-equations/07-completing-square/03-cs-leading.md
source_hash: "cbbab51d"
translator: agent
reviewed_by: ""
---

Il teorema della Sezione 2 inizia con $x^2$. Molti polinomi iniziano con $2x^2$ oppure $-x^2$ oppure $\frac{1}{2}x^2$. Possiamo completare il quadrato in $2x^2 + 12x + 5$?

## Raccogliere il coefficiente direttore

L'idea è raccogliere il coefficiente direttore dai primi due termini. Quindi la parentesi inizia con $x^2$ e si può applicare la Sezione 2:
$$ 2x^2 + 12x + 5 = 2\left(x^2 + 6x\right) + 5. $$
Completa il quadrato nella parentesi: $x^2 + 6x = (x + 3)^2 - 9$. Quindi
$$ 2x^2 + 12x + 5 = 2\left[(x + 3)^2 - 9\right] + 5 = 2(x + 3)^2 - 18 + 5 = 2(x + 3)^2 - 13. $$
Fai attenzione al numero che esce dalla parentesi. Il $-9$ dentro la parentesi viene moltiplicato per 2, quindi fuori diventa $-18$. La @fig:cs-two-squares mostra questo passaggio con le aree.

::: figure fig:cs-two-squares {fig=s15-cs-two-squares width=0.85}
L'area $2x^2 + 12x$ come due copie di $x^2 + 6x$. Ogni copia ha un quadrato di lato $x$ e due strisce di $3$ per $x$, con un angolo vuoto di $3$ per $3$. Due quadrati pieni di lato $x + 3$ richiedono $2 \cdot 9 = 18$ unità in più, quindi $2x^2 + 12x = 2(x + 3)^2 - 18$.
:::

Nella figura, l'area $2x^2 + 12x$ è formata da due copie di $x^2 + 6x$. A ogni copia manca un angolo di 9 per diventare un quadrato pieno di lato $x + 3$. Quindi mancano due angoli, di area 18 in tutto.

## La forma generale

Gli stessi passaggi funzionano per ogni polinomio di secondo grado. Sia $a \ne 0$. Raccogli $a$ dai primi due termini:
$$ ax^2 + bx + c = a\left(x^2 + \frac{b}{a}x\right) + c. $$
La metà di $\frac{b}{a}$ è $\frac{b}{2a}$. Completa il quadrato nella parentesi e moltiplica. Il risultato è la proposizione seguente.

::: proposition prop:cs-general-form (Il quadrato completo di $ax^2 + bx + c$)
Siano $a$, $b$ e $c$ numeri con $a \ne 0$. Poniamo
$$ h = -\frac{b}{2a} \quad\text{e}\quad k = c - \frac{b^2}{4a}. $$
Allora per ogni numero $x$ si ha
$$ ax^2 + bx + c = a(x - h)^2 + k. $$ {#eq:cs-general}
:::

::: proof
| Passaggio | Motivo |
|---|---|
| $ax^2 + bx + c = a\left(x^2 + \frac{b}{a}x\right) + c$ | proprietà distributiva, $a \cdot \frac{b}{a} = b$ poiché $a \ne 0$ |
| $= a\left[\left(x + \frac{b}{2a}\right)^2 - \frac{b^2}{4a^2}\right] + c$ | @thm:cs-complete con $\frac{b}{a}$ al posto di $b$ |
| $= a\left(x + \frac{b}{2a}\right)^2 - \frac{b^2}{4a} + c$ | proprietà distributiva, $a \cdot \frac{b^2}{4a^2} = \frac{b^2}{4a}$ |
| $= a(x - h)^2 + k$ | $x + \frac{b}{2a} = x - h$ e $c - \frac{b^2}{4a} = k$ |
:::

Chiamiamo $a(x - h)^2 + k$ la *forma del quadrato completo* di $ax^2 + bx + c$. Scriviamo la parentesi come $x - h$ e non $x + h$, così $h$ è il numero per cui la parentesi vale 0. Nel Capitolo 9 si usa questa forma per disegnare grafici. Lì prende il nome di forma del vertice.

Il numero $k$ ha una seconda forma che sarà importante nel Capitolo 8:
$$ k = c - \frac{b^2}{4a} = \frac{4ac - b^2}{4a} = -\frac{b^2 - 4ac}{4a}. $$
Il numero $b^2 - 4ac$ ricorre spesso nel resto di questo volume.

::: example ex:cs-general
(a) $3x^2 - 12x + 7 = 3\left(x^2 - 4x\right) + 7 = 3\left[(x - 2)^2 - 4\right] + 7 = 3(x - 2)^2 - 5$.

(b) $-x^2 + 4x + 1 = -\left(x^2 - 4x\right) + 1 = -\left[(x - 2)^2 - 4\right] + 1 = -(x - 2)^2 + 5$.

(c) $2x^2 + 3x - 2 = 2\left(x^2 + \frac{3}{2}x\right) - 2 = 2\left[\left(x + \frac{3}{4}\right)^2 - \frac{9}{16}\right] - 2 = 2\left(x + \frac{3}{4}\right)^2 - \frac{25}{8}$.

Verifica (c) con le formule della @prop:cs-general-form: $h = -\frac{3}{4}$ e $k = -2 - \frac{9}{8} = -\frac{25}{8}$.
:::

In (b) il coefficiente direttore è $-1$. Il segno meno davanti alla parentesi cambia il segno di ogni termine dentro, quindi $-\left[(x - 2)^2 - 4\right] = -(x - 2)^2 + 4$.

::: pitfall pit:cs-forget-a
Dopo aver raccolto $a$, il numero $\left(\frac{b}{2a}\right)^2$ che sottraiamo dentro la parentesi viene moltiplicato per $a$ fuori. In (a), $3\left[(x - 2)^2 - 4\right] + 7$ è $3(x - 2)^2 - 12 + 7$, non $3(x - 2)^2 - 4 + 7$. La prova con $x = 0$ rivela l'errore: il polinomio dà 7, mentre la forma sbagliata dà $3 \cdot 4 + 3 = 15$.
:::

## La forma è unica

Due studenti diversi possono trovare due forme diverse del quadrato completo per lo stesso polinomio, entrambe corrette? No. I numeri $h$ e $k$ sono determinati dal polinomio.

::: proposition prop:cs-unique (La forma del quadrato completo è unica)
Sia $a \ne 0$. Se $a(x - h)^2 + k = a(x - h')^2 + k'$ per ogni numero $x$, allora $h = h'$ e $k = k'$.
:::

::: proof
Poni $x = h$ nell'uguaglianza. Il membro di sinistra è $a \cdot 0 + k = k$, quindi
$$ k = a(h - h')^2 + k'. $$
Poni $x = h'$. Il membro di destra è $k'$, quindi
$$ a(h' - h)^2 + k = k'. $$
Somma le due uguaglianze. Poiché $(h' - h)^2 = (h - h')^2$, si ottiene $k + k' = 2a(h - h')^2 + k + k'$, quindi $2a(h - h')^2 = 0$. Poiché $a \ne 0$, la legge di annullamento del prodotto dà $(h - h')^2 = 0$, quindi $h = h'$. Allora la prima uguaglianza dà $k = k'$.
:::

Quindi la forma del quadrato completo è una proprietà del polinomio, non del modo in cui la calcoliamo. Qualsiasi metodo che conduca alla forma $a(x - h)^2 + k$ arriva agli stessi $h$ e $k$ della @prop:cs-general-form.

## Dividere per $a$ in un'equazione

In un'equazione abbiamo una scelta in più. Poiché $a \ne 0$, possiamo dividere entrambi i membri per $a$ e ottenere un'equazione che comincia con $x^2$. Per esempio,
$$ 2x^2 + 12x + 5 = 0 \quad\text{e}\quad x^2 + 6x + \frac{5}{2} = 0 $$
hanno le stesse soluzioni, perché ciascuna si ottiene dall'altra moltiplicando o dividendo entrambi i membri per 2.

::: pitfall pit:cs-divide-expression
Dividi per $a$ solo in un'equazione, mai in un'espressione. I polinomi $2x^2 + 12x + 5$ e $x^2 + 6x + \frac{5}{2}$ non sono uguali: con $x = 0$ il primo vale 5 e il secondo vale $\frac{5}{2}$. Le equazioni con 0 nel membro di destra hanno le stesse soluzioni, ma le espressioni hanno valori diversi.
:::

::: check chk:cs-leading
1. Scrivi nella forma $a(x - h)^2 + k$: (a) $2x^2 + 8x + 1$ (b) $-x^2 + 6x$ (c) $3x^2 - 3x + 1$.
2. Usa la @prop:cs-general-form per trovare $h$ e $k$ per $5x^2 - 20x + 23$.
3. Uno studente trova $2x^2 - 4x + 5 = 2(x - 1)^2 + 4$. Verifica con $x = 0$ e correggi l'errore.
4. Per quale numero $c$ il polinomio $4x^2 + 12x + c$ è uguale a $4\left(x + \frac{3}{2}\right)^2$?
:::
