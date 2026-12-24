---
title: "Seno, coseno e tangente"
source: content/S19-trigonometry/01-right-triangles/02-rtt-ratios.md
source_hash: "1d44876c"
translator: agent
reviewed_by: ""
---

Il triangolo rettangolo con cateti 3 e 4 ha ipotenusa 5. Guarda il suo angolo acuto minore $A$, opposto al cateto 3. I tre rapporti del @thm:rtt-ratios sono $\frac{3}{5}$, $\frac{4}{5}$ e $\frac{3}{4}$, e ogni triangolo rettangolo con l'angolo $A$ ha gli stessi tre rapporti. I rapporti sono numeri che appartengono all'angolo, e quindi meritano un nome.

## I tre rapporti

::: definition def:rtt-trig (Seno, coseno e tangente di un angolo acuto)
Sia $A$ un angolo acuto di un triangolo rettangolo. Allora
$$ \sin A = \frac{\text{cateto opposto}}{\text{ipotenusa}}, \qquad \cos A = \frac{\text{cateto adiacente}}{\text{ipotenusa}}, \qquad \tan A = \frac{\text{cateto opposto}}{\text{cateto adiacente}} . $$
Si legge $\sin A$ come «seno di $A$», $\cos A$ come «coseno di $A$» e $\tan A$ come «tangente di $A$».
:::

Il **seno**, il **coseno** e la **tangente** di $A$ non dipendono dal triangolo che scegliamo, per il @thm:rtt-ratios. Qualsiasi triangolo rettangolo con l'angolo $A$ dà gli stessi tre numeri. È per questo che la definizione è lecita: assegna un solo valore a ogni angolo acuto.

In un triangolo $ABC$ con l'angolo retto in $C$ e con le solite lettere $a$, $b$ e $c$,
$$ \sin A = \frac{a}{c}, \quad \cos A = \frac{b}{c}, \quad \tan A = \frac{a}{b}, \qquad \sin B = \frac{b}{c}, \quad \cos B = \frac{a}{c}, \quad \tan B = \frac{b}{a} . $$ {#eq:rtt-abc}

::: example ex:rtt-345 (Il triangolo 3, 4, 5)
Nel triangolo rettangolo con cateti $a = 3$ e $b = 4$, l'ipotenusa è $c = 5$. Per la @eq:rtt-abc, $\sin A = \frac35$, $\cos A = \frac45$ e $\tan A = \frac34$. Per l'altro angolo acuto, $\sin B = \frac45$, $\cos B = \frac35$ e $\tan B = \frac43$. Il seno di un angolo è il coseno dell'altro. La Sezione 3 spiega il perché.
:::

## Valori con la calcolatrice

Una calcolatrice dà i tre rapporti per qualsiasi angolo. Mettila prima in modalità gradi. La maggior parte delle calcolatrici mostra DEG sullo schermo in modalità gradi. La tabella dà i valori per alcuni angoli, arrotondati a quattro cifre.

| $A$ | $10^\circ$ | $20^\circ$ | $30^\circ$ | $40^\circ$ | $50^\circ$ | $60^\circ$ | $70^\circ$ | $80^\circ$ |
|---|---|---|---|---|---|---|---|---|
| $\sin A$ | 0.1736 | 0.3420 | 0.5000 | 0.6428 | 0.7660 | 0.8660 | 0.9397 | 0.9848 |
| $\cos A$ | 0.9848 | 0.9397 | 0.8660 | 0.7660 | 0.6428 | 0.5000 | 0.3420 | 0.1736 |
| $\tan A$ | 0.1763 | 0.3640 | 0.5774 | 0.8391 | 1.1918 | 1.7321 | 2.7475 | 5.6713 |

La calcolatrice non misura i disegni. Calcola i valori con formule che incontrerai nei libri successivi. Per ora, un valore della calcolatrice è un fatto che puoi verificare con un disegno accurato, come nell'@ex:rtt-measure: la tabella dà $\tan 35^\circ \approx 0.7002$, e il disegno ha dato 0.70.

::: pitfall pit:rtt-sin-times (Il seno non è un prodotto)
$\sin A$ è un solo numero, il seno dell'angolo $A$. Non è «sin» moltiplicato per $A$, e «sin» senza angolo non significa nulla. Quindi non puoi cancellare: $\frac{\sin A}{A}$ non è «sin», e $\sin 2A$ non è $2 \sin A$. Per esempio, $\sin 60^\circ \approx 0.866$, ma $2 \sin 30^\circ = 1$.
:::

## Un triangolo con ipotenusa 1

Quando l'ipotenusa è 1, la definizione diventa breve: il cateto opposto è $\sin A$ e il cateto adiacente è $\cos A$. Per un'ipotenusa $c$, il triangolo è $c$ volte più grande, quindi i cateti sono $c \sin A$ e $c \cos A$. La @fig:rtt-unit mostra entrambi i triangoli. Useremo queste lunghezze per tutto il libro.

::: figure fig:rtt-unit {fig=s19-rtt-unit width=1}
(a) Un triangolo rettangolo con ipotenusa 1 e angolo acuto $A$ ha cateti $\sin A$ e $\cos A$. (b) Un triangolo rettangolo con ipotenusa $c$ e angolo $A$ ha cateti $c \sin A$ e $c \cos A$.
:::

Le regole $\text{cateto opposto} = c \sin A$, $\text{cateto adiacente} = c \cos A$ e $\text{cateto opposto} = \text{cateto adiacente} \cdot \tan A$ sono le tre definizioni scritte in forma esplicita.

## Tre fatti sui rapporti

Scriviamo $\sin^2 A$ per $(\sin A)^2$, e $\cos^2 A$ per $(\cos A)^2$. Questa è una convenzione di tutti i libri di trigonometria.

::: proposition prop:rtt-basic (Tre fatti)
Per ogni angolo acuto $A$:

(a) $0 < \sin A < 1$ e $0 < \cos A < 1$, e $\tan A > 0$;

(b) $\tan A = \dfrac{\sin A}{\cos A}$;

(c) $\sin^2 A + \cos^2 A = 1$.
:::

::: proof
Prendi un triangolo rettangolo con l'angolo $A$, con cateti $a$ e $b$ e ipotenusa $c$. Tutte e tre le lunghezze sono positive, quindi tutti e tre i rapporti sono positivi. Per il teorema di Pitagora (@thm:pyt-similar), $c^2 = a^2 + b^2 > a^2$, quindi $c > a$ e $\sin A = \frac{a}{c} < 1$. Allo stesso modo $c > b$ e $\cos A < 1$. Questo dimostra (a).

Per (b), $\dfrac{\sin A}{\cos A} = \dfrac{a/c}{b/c} = \dfrac{a}{b} = \tan A$.

Per (c), $\sin^2 A + \cos^2 A = \dfrac{a^2}{c^2} + \dfrac{b^2}{c^2} = \dfrac{a^2 + b^2}{c^2} = 1$, sempre per il teorema di Pitagora.
:::

La tangente non ha un limite superiore: $\tan 80^\circ \approx 5.67$, e la tangente di un angolo vicino a $90^\circ$ è ancora più grande. L'equazione (c) è il teorema di Pitagora per il triangolo con ipotenusa 1 nella @fig:rtt-unit. Il Capitolo 8 la dimostra per tutti gli angoli.

## Un rapporto dà gli altri due

Per la @prop:rtt-basic, uno dei tre rapporti determina gli altri due.

::: example ex:rtt-from-sine (Dal seno al coseno e alla tangente)
Un angolo acuto $A$ ha $\sin A = \frac{5}{13}$. Trova $\cos A$ e $\tan A$.

Per (c), $\cos^2 A = 1 - \frac{25}{169} = \frac{144}{169}$. Il coseno è positivo, quindi $\cos A = \frac{12}{13}$. Per (b), $\tan A = \frac{5/13}{12/13} = \frac{5}{12}$.

Un secondo modo: disegna un triangolo rettangolo con cateto opposto 5 e ipotenusa 13. Il teorema di Pitagora dà il cateto adiacente $\sqrt{169 - 25} = 12$, e le definizioni danno le stesse risposte.
:::

::: check chk:rtt-ratios
1. Un triangolo rettangolo ha cateti 8 e 15. Trova il seno, il coseno e la tangente dell'angolo opposto al cateto 8.
2. Un angolo acuto ha $\cos A = 0.6$. Trova $\sin A$ e $\tan A$.
3. Un angolo acuto può avere $\tan A = 3$? Può avere $\sin A = 1.2$? Spiega perché.
:::
