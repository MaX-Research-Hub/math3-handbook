---
title: Risolvere qualsiasi equazione di secondo grado
source: content/S15-polynomials-and-quadratic-equations/07-completing-square/04-cs-solving.md
source_hash: "68ea475a"
translator: agent
reviewed_by: ""
---

Nel Capitolo 6 abbiamo risolto le [[quadratic-equation|equazioni di secondo grado]] per scomposizione. Quel metodo richiede una scomposizione, e molti polinomi non ne hanno nessuna con i numeri interi, come $x^2 + 6x + 4$. Il completamento del quadrato non richiede alcuna scomposizione. Risolve ogni equazione di secondo grado.

## Il metodo

Per risolvere $ax^2 + bx + c = 0$ con $a \ne 0$:

1. Se $a \ne 1$, dividi entrambi i membri per $a$.
2. Porta il termine noto al membro di destra.
3. Aggiungi a entrambi i membri il quadrato della metà del coefficiente di $x$.
4. Scrivi il membro di sinistra come quadrato di un'espressione tra parentesi e semplifica il membro di destra.
5. Risolvi l'equazione $(x + h)^2 = k$ con la @prop:cs-shifted-square.
6. Verifica le soluzioni nell'equazione di partenza.

I passi da 1 a 4 cambiano l'equazione, ma non cambiano le sue soluzioni. Lo dimostriamo più avanti. Prima usiamo il metodo.

::: example ex:cs-solve-whole
Risolvi $x^2 - 4x - 12 = 0$.

Passo 2: $x^2 - 4x = 12$. Passo 3: la metà di $-4$ è $-2$, e $(-2)^2 = 4$. Quindi $x^2 - 4x + 4 = 16$. Passo 4: $(x - 2)^2 = 16$. Passo 5: $x - 2 = \pm 4$, quindi $x = 6$ oppure $x = -2$.

Passo 6: $36 - 24 - 12 = 0$ e $4 + 8 - 12 = 0$. La scomposizione $(x - 6)(x + 2)$ dà le stesse radici.
:::

::: example ex:cs-solve-surd
Risolvi $x^2 + 6x + 4 = 0$.

$x^2 + 6x = -4$, quindi $x^2 + 6x + 9 = 5$ e $(x + 3)^2 = 5$. Quindi $x + 3 = \pm\sqrt{5}$, e $x = -3 \pm \sqrt{5}$.

In decimali, $x \approx -0.76$ oppure $x \approx -5.24$. Verifica per $x = -3 + \sqrt{5}$: $x^2 = 9 - 6\sqrt{5} + 5 = 14 - 6\sqrt{5}$ e $6x = -18 + 6\sqrt{5}$. Quindi $x^2 + 6x + 4 = 14 - 18 + 4 = 0$.
:::

::: example ex:cs-solve-fraction
Risolvi $2x^2 - 3x - 1 = 0$.

Passo 1: $x^2 - \frac{3}{2}x - \frac{1}{2} = 0$. Passo 2: $x^2 - \frac{3}{2}x = \frac{1}{2}$. Passo 3: la metà di $-\frac{3}{2}$ è $-\frac{3}{4}$, e il suo quadrato è $\frac{9}{16}$. Passo 4: $\left(x - \frac{3}{4}\right)^2 = \frac{1}{2} + \frac{9}{16} = \frac{17}{16}$. Passo 5:
$$ x - \frac{3}{4} = \pm\frac{\sqrt{17}}{4}, \quad\text{quindi}\quad x = \frac{3 \pm \sqrt{17}}{4}. $$
In decimali, $x \approx 1.78$ oppure $x \approx -0.28$.
:::

::: example ex:cs-solve-none
Risolvi $x^2 - 2x + 5 = 0$.

$x^2 - 2x = -5$, quindi $x^2 - 2x + 1 = -4$ e $(x - 1)^2 = -4$. Un quadrato non è mai negativo, quindi l'equazione non ha soluzioni.
:::

::: example ex:cs-solve-double
Risolvi $4x^2 - 12x + 9 = 0$.

Passo 1: $x^2 - 3x + \frac{9}{4} = 0$. Qui il membro di sinistra è già un quadrato: $\left(x - \frac{3}{2}\right)^2 = 0$. Quindi c'è una sola soluzione, $x = \frac{3}{2}$. Avremmo potuto anche osservare che $4x^2 - 12x + 9 = (2x - 3)^2$, un [[perfect-square-trinomial|trinomio quadrato perfetto]] del Capitolo 5.
:::

Questi cinque esempi mostrano tutti i casi possibili. Possono esserci due radici intere, due radici con radicali, una sola radice oppure nessuna radice. Le frazioni del Passo 1 non sono un problema, richiedono solo più lavoro.

## Perché i passi conservano le soluzioni

Due equazioni sono *equivalenti* quando hanno le stesse soluzioni. Ogni passo del metodo produce un'equazione equivalente, per uno di due motivi. Aggiungiamo lo stesso numero a entrambi i membri, oppure moltiplichiamo entrambi i membri per lo stesso numero diverso da 0. Entrambe le operazioni si possono annullare: si sottrae di nuovo il numero, oppure si divide di nuovo per esso. Quindi una soluzione della nuova equazione è una soluzione della precedente, e viceversa. Il Passo 4 scrive soltanto il membro di sinistra in un'altra forma, per il @thm:cs-complete.

Scriviamo il risultato per l'equazione generale.

::: proposition prop:cs-equivalent (Il quadrato completato di un'equazione)
Sia $a \ne 0$. L'equazione $ax^2 + bx + c = 0$ ha le stesse soluzioni di
$$ \left(x + \frac{b}{2a}\right)^2 = \frac{b^2 - 4ac}{4a^2}. $$ {#eq:cs-equivalent}
:::

::: proof
| Passo | Motivo |
|---|---|
| $ax^2 + bx + c = 0$ | l'equazione data |
| $x^2 + \frac{b}{a}x + \frac{c}{a} = 0$ | dividi entrambi i membri per $a \ne 0$ |
| $x^2 + \frac{b}{a}x = -\frac{c}{a}$ | sottrai $\frac{c}{a}$ da entrambi i membri |
| $x^2 + \frac{b}{a}x + \frac{b^2}{4a^2} = \frac{b^2}{4a^2} - \frac{c}{a}$ | aggiungi $\left(\frac{b}{2a}\right)^2$ a entrambi i membri |
| $\left(x + \frac{b}{2a}\right)^2 = \frac{b^2 - 4ac}{4a^2}$ | @thm:cs-complete a sinistra; $\frac{c}{a} = \frac{4ac}{4a^2}$ a destra |
:::

Il denominatore $4a^2$ è positivo, poiché $a \ne 0$. Quindi il segno del membro di destra è il segno di $b^2 - 4ac$. Con la @prop:cs-shifted-square, questo numero stabilisce se l'equazione ha due radici, una radice o nessuna. Nel Capitolo 8 traiamo questa conclusione in modo completo e trasformiamo l'@eq:cs-equivalent in una formula per le radici.

::: pitfall pit:cs-skip-check
Il metodo ha molti passaggi, e un errore in uno di essi cambia il risultato. Una verifica finale individua la maggior parte degli errori. Per le radici con radicali la verifica richiede tempo, ma una verifica con i decimali è veloce: per l'@ex:cs-solve-fraction, $2 \cdot 1.78^2 - 3 \cdot 1.78 - 1 \approx 0.0$.
:::

## Un rettangolo e una cornice

Molti problemi del Capitolo 6 portano a equazioni che non si scompongono. Il completamento del quadrato le risolve.

::: example ex:cs-rectangle
Un campo rettangolare è lungo 4 m più di quanto è largo e la sua area è $60\ \text{m}^2$. Trova le sue dimensioni.

Sia $x$ m la larghezza. Allora $x(x + 4) = 60$, quindi $x^2 + 4x = 60$. Aggiungi 4: $(x + 2)^2 = 64$. Quindi $x + 2 = 8$ oppure $x + 2 = -8$, e $x = 6$ oppure $x = -10$. La larghezza è positiva, quindi il campo è largo 6 m e lungo 10 m. Verifica: $6 \cdot 10 = 60$.
:::

::: example ex:cs-garden
Un giardino quadrato di lato 10 m viene ampliato con un sentiero di larghezza costante $x$ m lungo due lati, a forma di L. Il giardino con il sentiero è un quadrato di area $150\ \text{m}^2$. Quanto è largo il sentiero?

Il nuovo quadrato ha lato $10 + x$, quindi $(10 + x)^2 = 150$. Quindi $10 + x = \pm\sqrt{150} = \pm 5\sqrt{6}$. Solo la radice positiva dà una larghezza positiva: $x = 5\sqrt{6} - 10 \approx 2.25$. Il sentiero è largo circa 2.25 m.
:::

L'equazione di questo giardino era già un quadrato. Il problema successivo richiede il metodo completo.

## Il rettangolo aureo

Un rettangolo ha lati $x$ e 1, con $x > 1$. Ritaglia un quadrato di lato 1 (@fig:cs-golden). Il pezzo che resta è un rettangolo con lati 1 e $x - 1$. Per quale valore di $x$ il rettangolo piccolo ha la stessa forma di quello grande? Stessa forma significa stesso rapporto tra il lato lungo e il lato corto.

::: figure fig:cs-golden {fig=s15-cs-golden width=0.65}
Un rettangolo di $x$ per 1. Un quadrato di lato 1 viene ritagliato a sinistra, e resta un rettangolo di $x - 1$ per 1. I due rettangoli hanno la stessa forma quando $\frac{x}{1} = \frac{1}{x - 1}$, quindi $x^2 - x - 1 = 0$ e $x = \frac{1 + \sqrt{5}}{2} \approx 1.618$.
:::

Nel rettangolo grande il rapporto è $\frac{x}{1} = x$. In quello piccolo è $\frac{1}{x - 1}$, perché $x - 1 < 1$ per il valore di $x$ che cerchiamo. Quindi dobbiamo avere
$$ x = \frac{1}{x - 1}. $$
Moltiplica entrambi i membri per $x - 1$, che non è 0: $x^2 - x = 1$. Completa il quadrato: la metà di $-1$ è $-\frac{1}{2}$, quindi
$$ \left(x - \frac{1}{2}\right)^2 = 1 + \frac{1}{4} = \frac{5}{4}, \quad\text{e}\quad x = \frac{1}{2} \pm \frac{\sqrt{5}}{2}. $$
La radice negativa $\frac{1 - \sqrt{5}}{2} \approx -0.618$ non è una lunghezza. La radice positiva è
$$ x = \frac{1 + \sqrt{5}}{2} \approx 1.618. $$
Questo numero è la *sezione aurea*. Un rettangolo i cui lati stanno in questo rapporto è un rettangolo aureo. Se gli si ritaglia un quadrato, ciò che resta è di nuovo un rettangolo aureo, e si può ritagliare un quadrato anche da quello, senza fine. L'@exr:cs-continued trova lo stesso numero in un altro modo.

Verifica: $x - 1 = \frac{\sqrt{5} - 1}{2}$, e $x(x - 1) = \frac{(\sqrt{5} + 1)(\sqrt{5} - 1)}{4} = \frac{5 - 1}{4} = 1$. Quindi $x = \frac{1}{x - 1}$, come richiesto.

::: check chk:cs-solving
1. Risolvi completando il quadrato: (a) $x^2 + 2x - 8 = 0$ (b) $x^2 - 8x + 13 = 0$ (c) $3x^2 + 6x - 1 = 0$.
2. Dimostra che $x^2 + 4x + 9 = 0$ non ha soluzioni.
3. Il prodotto di due numeri dispari consecutivi è 143. Trova i numeri.
4. Quali passi del metodo potrebbero aggiungere una soluzione falsa? Spiega perché nessuno di essi lo fa.
:::
