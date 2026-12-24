---
title: La legge di annullamento del prodotto
source: content/S15-polynomials-and-quadratic-equations/06-zero-product/01-zp-property.md
source_hash: "a1f4e398"
translator: agent
reviewed_by: ""
---

Un amico pensa a due numeri e ti dice solo il loro prodotto. Se il prodotto è 12, non puoi dire molto sui numeri: possono essere 3 e 4, oppure 2 e 6, oppure $-1$ e $-12$, oppure $\frac{1}{2}$ e 24, e così via senza fine. Ma se il prodotto è 0, sai qualcosa con certezza: almeno uno dei due numeri è 0. Nessun altro prodotto dà tante informazioni. In questa sezione lo dimostriamo, e il resto del capitolo lo usa per risolvere equazioni.

## Due fattori

::: theorem thm:zp-zero-product (Legge di annullamento del prodotto)
Siano $a$ e $b$ numeri reali. Allora $ab = 0$ esattamente quando $a = 0$ oppure $b = 0$.
:::

Il teorema ha due direzioni. Se un fattore è 0, allora il prodotto è 0. E se il prodotto è 0, allora un fattore è 0. La prima direzione è la regola $0 \cdot b = 0$ vista in S10. La seconda direzione è quella nuova, ed è quella che permette di risolvere le equazioni. Chiamiamo il teorema **legge di annullamento del prodotto**.

::: proof
Supponiamo prima che $a = 0$ oppure $b = 0$. Un numero per 0 fa 0, quindi $ab = 0$. (Questa regola deriva dalla proprietà distributiva: $0 \cdot b = (0 + 0)b = 0 \cdot b + 0 \cdot b$, e sottraendo $0 \cdot b$ da entrambi i membri si ottiene $0 = 0 \cdot b$.)

Ora supponiamo che $ab = 0$. Se $a = 0$, non c'è nulla da dimostrare. Quindi supponiamo che $a \ne 0$. Allora $a$ ha un inverso moltiplicativo $\frac{1}{a}$, con $\frac{1}{a} \cdot a = 1$, e mostriamo che $b = 0$:

| Passo | Motivo |
| --- | --- |
| $b = 1 \cdot b$ | 1 per un numero dà il numero |
| $= \left(\frac{1}{a} \cdot a\right) b$ | $\frac{1}{a} \cdot a = 1$, perché $a \ne 0$ |
| $= \frac{1}{a} (ab)$ | proprietà associativa della moltiplicazione |
| $= \frac{1}{a} \cdot 0$ | $ab = 0$ per ipotesi |
| $= 0$ | un numero per 0 fa 0 |

Quindi in ogni caso $a = 0$ oppure $b = 0$.
:::

La parola «oppure» nel teorema permette entrambe le possibilità: quando $ab = 0$, può accadere che $a$ e $b$ siano tutti e due 0. In matematica, «$P$ oppure $Q$» è vero quando $P$ è vero, quando $Q$ è vero e quando lo sono entrambi.

La dimostrazione mostra da dove nasce il teorema: possiamo dividere per ogni numero diverso da 0. In alcuni sistemi di numeri che incontrerai più avanti questo non è possibile, e allora non vale nemmeno il teorema. Le Note riportano un esempio dall'aritmetica di un orologio.

::: remark rem:zp-nonzero-product
Il teorema ha una seconda forma, che il Capitolo 3 ha usato per il grado di un prodotto: se $a \ne 0$ e $b \ne 0$, allora $ab \ne 0$. Infatti, se $ab$ fosse 0, per il teorema $a$ oppure $b$ sarebbe 0. Quindi un prodotto di numeri diversi da 0 non è mai 0.
:::

## Risolvere equazioni con la proprietà

In un'equazione, i numeri $a$ e $b$ del teorema possono essere espressioni in un'incognita. Allora il teorema trasforma un'equazione in due equazioni più semplici.

::: example ex:zp-first
Risolvi $(x - 5)(x + 2) = 0$.

Il membro di sinistra è un prodotto dei due numeri $x - 5$ e $x + 2$. Per il @thm:zp-zero-product, il prodotto è 0 esattamente quando
$$ x - 5 = 0 \qquad \text{oppure} \qquad x + 2 = 0, $$
cioè quando $x = 5$ oppure $x = -2$. Quindi l'insieme delle soluzioni è $\{5, -2\}$.

Verifica: per $x = 5$ il prodotto è $0 \cdot 7 = 0$, e per $x = -2$ è $(-7) \cdot 0 = 0$.
:::

Nota la parola «esattamente» nel teorema. Ci dà due informazioni insieme. Ogni numero che abbiamo trovato è una soluzione, e non ce ne sono altre: per ogni altro valore di $x$, entrambi i fattori sono diversi da 0, e quindi lo è anche il loro prodotto. Per esempio, con $x = 1$ il prodotto è $(-4) \cdot 3 = -12$.

::: example ex:zp-second
Risolvi $(2x - 3)(x + 4) = 0$ e $x(x - 7) = 0$.

Per la prima equazione, $2x - 3 = 0$ oppure $x + 4 = 0$. Quindi $x = \frac{3}{2}$ oppure $x = -4$.

Per la seconda equazione, i due fattori sono $x$ e $x - 7$. Quindi $x = 0$ oppure $x = 7$. Il fattore $x$ dà la soluzione 0; non dimenticarla.
:::

::: example ex:zp-same-factor
Risolvi $(x - 1)^2 = 0$.

Il membro di sinistra è $(x - 1)(x - 1)$, quindi $x - 1 = 0$ oppure $x - 1 = 0$. Entrambi i casi danno $x = 1$. Questa equazione ha una sola soluzione.
:::

::: example ex:zp-non-example
La proprietà richiede 0 da una parte dell'equazione. L'equazione $(x - 5)(x + 2) = 18$ non dice che $x - 5 = 18$ oppure $x + 2 = 18$. Da queste otterremmo $x = 23$ oppure $x = 16$, e nessuna delle due funziona: $18 \cdot 25 = 450$ e $11 \cdot 18 = 198$. Un prodotto di due numeri può essere 18 in molti modi ($1 \cdot 18$, $2 \cdot 9$, $(-9) \cdot (-2)$ e così via), quindi i fattori possono essere molte coppie di numeri. La Sezione 3 mostra come risolvere un'equazione di questo tipo.
:::

Il teorema ha anche una rappresentazione grafica. Pensa a $x$ e $y$ come alle coordinate di un punto del piano. I punti dove $xy = 0$ sono i punti con $x = 0$ oppure $y = 0$, quindi sono i punti dei due assi (@fig:zp-axes). Lontano dagli assi, il prodotto $xy$ è positivo o negativo, e mai 0.

::: figure fig:zp-axes {fig=s15-zp-axes width=0.5}
I punti $(x, y)$ con $xy = 0$ sono i punti dei due assi, qui colorati. In ogni quadrante il prodotto $xy$ ha un segno, e non è mai 0.
:::

## Tre o più fattori

Un prodotto di tre numeri è $abc = (ab)c$. Se è 0, allora per il teorema $ab = 0$ oppure $c = 0$, e se $ab = 0$, allora $a = 0$ oppure $b = 0$. Otteniamo così una regola per tre fattori.

::: corollary cor:zp-three-factors (Annullamento del prodotto con tre fattori)
Siano $a$, $b$ e $c$ numeri reali. Allora $abc = 0$ esattamente quando $a = 0$ oppure $b = 0$ oppure $c = 0$.
:::

::: proof
Abbiamo $abc = (ab)c$. Per il @thm:zp-zero-product, applicato ai due numeri $ab$ e $c$, questo prodotto è 0 esattamente quando $ab = 0$ oppure $c = 0$. Sempre per il @thm:zp-zero-product, $ab = 0$ esattamente quando $a = 0$ oppure $b = 0$. Mettendo insieme i due fatti, $abc = 0$ esattamente quando $a = 0$ oppure $b = 0$ oppure $c = 0$.
:::

Lo stesso ragionamento funziona con quattro fattori, cinque e così via: un prodotto di un numero qualsiasi di fattori reali è 0 esattamente quando almeno uno dei fattori è 0. La Sezione 5 usa questa regola.

::: example ex:zp-three
Risolvi $x(x - 1)(3x + 2) = 0$. Per il @cor:zp-three-factors, $x = 0$ oppure $x - 1 = 0$ oppure $3x + 2 = 0$. Quindi le soluzioni sono $0$, $1$ e $-\frac{2}{3}$.
:::

::: pitfall pit:zp-only-zero (La proprietà vale solo per 0)
Da $ab = 0$ possiamo concludere che $a = 0$ oppure $b = 0$. Da $ab = 1$, oppure $ab = 6$, non possiamo concludere nulla di simile. Il numero 0 è speciale. Prima di usare la proprietà, verifica che un membro dell'equazione sia 0 e che l'altro sia un prodotto.
:::

::: pitfall pit:zp-sum (Una somma non è un prodotto)
L'equazione $x^2 + 5x = 0$ non è ancora nella forma «prodotto $= 0$»: il suo membro di sinistra è una somma di due termini. Scomponi prima: $x(x + 5) = 0$. Solo allora usa la proprietà: $x = 0$ oppure $x = -5$.
:::

::: check chk:zp-property
1. Risolvi $(x + 3)(x - 8) = 0$ e $(4x - 1)(2x + 5) = 0$.
2. Risolvi $5x(x + 9) = 0$. Perché il fattore 5 non dà alcuna soluzione?
3. Risolvi $(x - 2)(x + 1)(x - 6) = 0$.
4. Un amico dice: «Se $ab = 0$, allora $a$ e $b$ sono entrambi 0.» Fai un esempio che mostri l'errore.
:::
