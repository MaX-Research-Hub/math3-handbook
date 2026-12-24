---
title: Soluzioni in un intervallo
source: content/S19-trigonometry/12-trig-equations/02-teq-interval.md
source_hash: "4426958f"
translator: agent
reviewed_by: ""
---

La maggior parte dei problemi chiede le soluzioni in un intervallo, come $[0, 2\pi)$ oppure le ore di una giornata. Il metodo prevede tre passi:

1. disegna il grafico e la retta, e conta i punti di intersezione;
2. trova la soluzione generale;
3. prova i valori $k = 0, \pm1, \pm2, \ldots$ e conserva le soluzioni nell'intervallo.

Il numero di soluzioni trovato al passo 3 deve coincidere con il conteggio del passo 1.

## Equazioni con $kx$ oppure $x + c$

Se l'incognita compare come $2x$ oppure $x - \frac{\pi}{4}$, prima risolviamo rispetto a quell'espressione e poi rispetto a $x$.

::: example ex:teq-double (L'equazione $\sin 2x = \frac{\sqrt3}{2}$)
Trova le soluzioni in $[0, 2\pi)$.

La funzione $\sin 2x$ ha periodo $\pi$, quindi compie due onde su $[0, 2\pi)$. Ciascuna onda incontra la retta $y = \frac{\sqrt3}{2}$ due volte, come nella @fig:teq-interval. Ci aspettiamo quattro soluzioni.

Per il @thm:teq-sine applicato a $2x$, si ha $2x = \frac{\pi}{3} + 2k\pi$ oppure $2x = \frac{2\pi}{3} + 2k\pi$. Quindi
$$ x = \frac{\pi}{6} + k\pi \qquad \text{oppure} \qquad x = \frac{\pi}{3} + k\pi . $$
I valori $k = 0$ e $k = 1$ danno $\frac{\pi}{6}$, $\frac{\pi}{3}$, $\frac{7\pi}{6}$ e $\frac{4\pi}{3}$. Gli altri valori di $k$ danno numeri fuori da $[0, 2\pi)$.
:::

::: figure fig:teq-interval {fig=s19-teq-interval width=0.85}
Il grafico di $y = \sin 2x$ su $[0, 2\pi]$ e la retta $y = \frac{\sqrt3}{2}$. Si incontrano in quattro punti.
:::

::: pitfall pit:teq-divide-late (Dividi anche il periodo)
Nell'@ex:teq-double, il termine $2k\pi$ diventa $k\pi$ dopo la divisione per 2. Se scrivi $x = \frac{\pi}{6} + 2k\pi$, trovi solo due delle quattro soluzioni in $[0, 2\pi)$.
:::

## La marea

Ora rispondiamo alla domanda iniziale.

::: example ex:teq-tide (Quando può entrare la barca?)
Sia $u = \frac{2\pi(t - 3)}{12.4}$. L'equazione è $\cos u = -\frac{0.7}{1.9}$ e una calcolatrice dà $\beta = \arccos\left(-\frac{0.7}{1.9}\right) \approx 1.9481$. Per il @thm:teq-cosine, $u = \pm\beta + 2k\pi$. Moltiplica per $\frac{12.4}{2\pi}$ e aggiungi 3:
$$ t \approx 3 \pm 3.8446 + 12.4k . $$
In $[0, 24]$ questo dà $t \approx 6.84$, $11.56$, $19.24$ e $23.96$, in accordo con i quattro punti della @fig:teq-tide. La profondità è inferiore a 2 m circa dalle 6:51 alle 11:33 e dalle 19:15 alle 23:57. La barca può entrare in tutti gli altri momenti della giornata.
:::

## Valori uguali

Spesso entrambi i membri di un'equazione sono valori del seno, come in $\sin 3x = \sin x$. In tal caso non serve l'arcoseno.

::: proposition prop:teq-equal (Seni uguali e coseni uguali)
Per tutti i numeri reali $u$ e $v$:

(a) $\sin u = \sin v$ esattamente quando $u = v + 2k\pi$ oppure $u = \pi - v + 2k\pi$ per un numero intero $k$;

(b) $\cos u = \cos v$ esattamente quando $u = \pm v + 2k\pi$ per un numero intero $k$.
:::

::: proof
(a) Sia $a = \sin v$ e $\alpha = \arcsin a$. Per il @thm:teq-sine, $v$ rientra in una delle due liste dell'@eq:teq-sine. Se $v = \alpha + 2m\pi$, le liste per $v$ coincidono con quelle per $\alpha$. Se $v = \pi - \alpha + 2m\pi$, allora $\alpha = \pi - v + 2m\pi$ e le due liste si scambiano. In entrambi i casi il @thm:teq-sine dà (a). La dimostrazione di (b) è identica, usando il @thm:teq-cosine.
:::

::: example ex:teq-equal (L'equazione $\sin 3x = \sin x$)
Per la @prop:teq-equal, $3x = x + 2k\pi$ oppure $3x = \pi - x + 2k\pi$. La prima dà $x = k\pi$ e la seconda dà $4x = \pi + 2k\pi$, quindi $x = \frac{\pi}{4} + \frac{k\pi}{2}$. In $[0, 2\pi)$ ci sono sei soluzioni: $0$, $\pi$, $\frac{\pi}{4}$, $\frac{3\pi}{4}$, $\frac{5\pi}{4}$ e $\frac{7\pi}{4}$.
:::

Un'equazione come $\sin x = \cos 2x$ rientra nello stesso caso, poiché $\cos 2x = \sin\left(\frac{\pi}{2} - 2x\right)$. La Sezione 3 la risolve in un altro modo.

## Angoli di un triangolo

In un triangolo, ogni angolo appartiene a $(0, \pi)$. In questo intervallo, $\sin A = a$ con $0 < a < 1$ ha due soluzioni, $\alpha$ e $\pi - \alpha$. Per esempio, $\sin A = 0.6$ dà $A \approx 36.87^\circ$ oppure $A \approx 143.13^\circ$. È per questo che due lati e l'angolo opposto a uno dei due possono dare due triangoli (@prop:law-ssa). L'equazione $\cos A = a$ ha una sola soluzione in $(0, \pi)$, cioè $\arccos a$.

::: check chk:teq-interval
1. Trova le soluzioni di $\cos 2x = \frac12$ in $[0, 2\pi)$. Quante te ne aspetti da un disegno?
2. Trova le soluzioni di $\tan\left(x - \frac{\pi}{4}\right) = 1$ in $[0, 2\pi)$.
3. Risolvi $\cos 3x = \cos x$.
:::
