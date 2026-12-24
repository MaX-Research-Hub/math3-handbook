---
title: "Due, uno o nessun punto"
source: content/S15-polynomials-and-quadratic-equations/12-line-meets-parabola/02-sys-how-many.md
source_hash: "1c3a957f"
translator: agent
reviewed_by: ""
---

Due rette diverse si incontrano al massimo in un punto. Una retta e una parabola possono incontrarsi in due punti, come nella Sezione 1. Possono anche incontrarsi in un punto, o in nessun punto? Il discriminante risponde a questa domanda senza bisogno di un disegno.

## Il numero di punti comuni

::: theorem thm:sys-line-parabola (Una retta e una parabola)
Sia $a \ne 0$. La retta $y = mx + n$ e la parabola $y = ax^2 + bx + c$ hanno tanti punti comuni quante sono le radici dell'equazione
$$ ax^2 + (b - m)x + (c - n) = 0 $$
Sia $D = (b - m)^2 - 4a(c - n)$ il suo discriminante. Se $D > 0$, hanno due punti comuni. Se $D = 0$, hanno un punto comune. Se $D < 0$, non hanno punti comuni.
:::

::: proof
Un punto $(x, y)$ è un punto comune esattamente quando risolve il sistema $y = mx + n$, $y = ax^2 + bx + c$. Con il metodo della Sezione 1, le soluzioni sono le coppie $(x, mx + n)$, dove $x$ è una radice di $ax^2 + bx + c = mx + n$. Questa equazione è $ax^2 + (b - m)x + (c - n) = 0$. Radici diverse danno punti diversi, perché i punti hanno ascisse diverse. Quindi il numero di punti comuni è il numero delle radici. Poiché $a \ne 0$, l'equazione è di secondo grado, e il @thm:qf-discriminant dà il numero delle radici dal segno di $D$.
:::

Il coefficiente direttore dell'equazione risolvente è $a$, il coefficiente direttore della parabola. La retta non ha termine in $x^2$. Quindi l'equazione risolvente è sempre di secondo grado e ha al massimo due radici. Una retta e una parabola non hanno mai tre punti comuni.

::: example ex:sys-three-lines
Prendi la parabola $y = x^2 - 4x + 5$ e le tre rette parallele $y = 2x - 3$, $y = 2x - 4$ e $y = 2x - 5$ (@fig:sys-three-lines).

Per $y = 2x - 3$ l'equazione risolvente è $x^2 - 6x + 8 = 0$. Qui $D = 36 - 32 = 4 > 0$ e le radici sono 2 e 4. I punti comuni sono $(2, 1)$ e $(4, 5)$.

Per $y = 2x - 4$ l'equazione risolvente è $x^2 - 6x + 9 = 0$, cioè $(x - 3)^2 = 0$. Qui $D = 0$ e l'unico punto comune è $(3, 2)$.

Per $y = 2x - 5$ l'equazione risolvente è $x^2 - 6x + 10 = 0$. Qui $D = 36 - 40 < 0$, quindi la retta e la parabola non hanno punti comuni.
:::

::: figure fig:sys-three-lines {fig=s15-sys-three-lines width=0.8}
La parabola $y = x^2 - 4x + 5$ e tre rette parallele di pendenza 2. La retta $y = 2x - 3$ interseca la parabola in $(2, 1)$ e $(4, 5)$. La retta $y = 2x - 4$ la tocca in $(3, 2)$. La retta $y = 2x - 5$ passa sotto la parabola.
:::

Possiamo trattare tutte le rette di pendenza 2 in una volta sola. Per la retta $y = 2x + n$ l'equazione risolvente è $x^2 - 6x + (5 - n) = 0$. Il suo discriminante ridotto è $D' = 9 - (5 - n) = n + 4$. Quindi la retta incontra la parabola in due punti quando $n > -4$, in un punto quando $n = -4$, e in nessun punto quando $n < -4$. Se fai scorrere la retta verso l'alto, il numero di punti comuni passa da 0 a 1 e poi a 2.

::: example ex:sys-lines-origin
Quali rette per l'origine incontrano la parabola $y = x^2 + 1$?

Una retta per l'origine non verticale ha equazione $y = kx$. L'equazione risolvente è $x^2 - kx + 1 = 0$, con $D = k^2 - 4$. Quindi la retta $y = kx$ incontra la parabola in due punti quando $k^2 > 4$, cioè quando $k > 2$ oppure $k < -2$. La incontra in un punto quando $k = 2$ oppure $k = -2$. Per $-2 < k < 2$ non c'è alcun punto comune. La retta verticale $x = 0$ incontra la parabola in $(0, 1)$ (@fig:sys-lines-origin).
:::

::: figure fig:sys-lines-origin {fig=s15-sys-lines-origin width=0.8}
La parabola $y = x^2 + 1$ e tre rette per l'origine. La retta $y = x$ non incontra la parabola. La retta $y = 2x$ la tocca in $(1, 2)$. La retta $y = 3x$ la interseca in due punti.
:::

Per $k = 2$ l'equazione risolvente è $x^2 - 2x + 1 = (x - 1)^2 = 0$. L'unico punto comune è $(1, 2)$. Per $k = -2$ è $(-1, 2)$.

## Rette verticali

Il teorema tratta le rette $y = mx + n$. Una retta verticale $x = p$ non ha un'equazione di questa forma, e la trattiamo a parte. La parabola $y = ax^2 + bx + c$ ha esattamente un punto con $x = p$, il punto $(p, ap^2 + bp + c)$. Quindi ogni retta verticale incontra la parabola in un punto solo.

::: proposition prop:sys-vertical (Rette verticali)
Ogni retta verticale $x = p$ incontra la parabola $y = ax^2 + bx + c$ esattamente in un punto, il punto $(p, ap^2 + bp + c)$.
:::

In un disegno, una retta verticale che attraversa la parabola $y = x^2$ passa da sotto a sopra la parabola: la attraversa. Anche la retta $y = 0$ incontra $y = x^2$ in un solo punto, il vertice, ma non la attraversa: la parabola resta tutta da una parte della retta. La Sezione 3 distingue questi due modi di avere un solo punto comune.

::: pitfall pit:sys-which-discriminant (Il discriminante dell'equazione sbagliata)
Per decidere se la retta $y = 2x - 5$ incontra la parabola $y = x^2 - 4x + 5$, uno studente calcola il discriminante di $x^2 - 4x + 5$: $16 - 20 < 0$. Lo studente conclude che non c'è alcun punto comune. La conclusione è vera per caso, ma il motivo è sbagliato. Quel discriminante dice solo che la parabola non incontra l'asse $x$. Con lo stesso ragionamento, lo studente direbbe che la retta $y = 2x - 3$ non incontra la parabola. Invece la incontra in due punti. Usa il discriminante dell'equazione risolvente $ax^2 + (b - m)x + (c - n) = 0$.
:::

::: check chk:sys-how-many
1. Quanti punti comuni hanno la parabola $y = x^2 - 3x + 4$ e la retta: (a) $y = x$ (b) $y = 2x - 2$ (c) $y = -x + 2$?
2. Per quali valori di $n$ la retta $y = n$ incontra la parabola $y = x^2 - 6x + 11$ in due punti?
3. Dimostra che la retta $y = -2x$ e la parabola $y = x^2 + 1$ hanno un punto comune, e trova questo punto.
4. Una retta e una parabola possono avere esattamente tre punti comuni? Spiega.
:::
