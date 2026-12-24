---
title: "Restrizione del dominio"
source: content/S17-functions-and-graphs/06-inverse/04-finv-restrict.md
source_hash: "4802c7cf"
translator: agent
reviewed_by: ""
---

La funzione $x \mapsto x^2$ non è iniettiva, quindi non ha inversa. Ma la metà destra del suo grafico supera il criterio della retta orizzontale. Se teniamo solo gli ingressi $x \ge 0$, la nuova funzione ha un'inversa, e questa inversa è la radice quadrata. In questa sezione impariamo a ridurre i domini in questo modo.

## Restrizioni

::: definition def:finv-restriction (Restrizione)
Sia $f$ una funzione e sia $D$ un insieme di numeri nel suo dominio. La restrizione di $f$ a $D$ è la funzione con dominio $D$ e la stessa regola di $f$.
:::

Le **restrizioni** conservano la regola e riducono il dominio. Il grafico di una restrizione è la parte del grafico di $f$ sopra $D$. La restrizione di una funzione iniettiva è iniettiva. Una funzione che non è iniettiva può avere restrizioni iniettive, e queste restrizioni hanno inverse.

::: example ex:finv-square-root (La radice quadrata come inversa)
Sia $s$ la restrizione di $x \mapsto x^2$ a $[0, \infty)$. Per la @prop:finv-square-increasing, $s$ è crescente, quindi è iniettiva per la @prop:finv-monotone. La sua immagine è $[0, \infty)$, poiché ogni $y \ge 0$ è uguale a $s(\sqrt y)$. Per $y \ge 0$, il numero $s^{-1}(y)$ è l'$x \ge 0$ tale che $x^2 = y$. Questa è la definizione di $\sqrt y$. Quindi $s^{-1}(x) = \sqrt x$ con dominio $[0, \infty)$.

La restrizione di $x \mapsto x^2$ a $(-\infty, 0]$ è anch'essa iniettiva. La sua inversa porta $y \ge 0$ all'$x \le 0$ tale che $x^2 = y$, cioè a $-\sqrt y$. La @fig:finv-restrict mostra le due restrizioni e le due inverse.
:::

::: figure fig:finv-restrict {fig=s17-finv-restrict width=1}
(a) La metà destra della parabola $y = x^2$ (tratto pieno) e la sua simmetrica $y = \sqrt x$ (tratto tratteggiato). (b) La metà sinistra della parabola (tratto pieno) e la sua simmetrica $y = -\sqrt x$ (tratto tratteggiato). L'asse di simmetria $y = x$ è punteggiato.
:::

Le due regole di annullamento della @prop:finv-cancel per la restrizione $s$ diventano $\sqrt{x^2} = x$ per $x \ge 0$ e $(\sqrt x)^2 = x$ per $x \ge 0$. La prima regola richiede la restrizione. Per $x < 0$, la @prop:surd-sqrt-square dà $\sqrt{x^2} = |x| = -x$. È di nuovo l'insidia del Capitolo 5: la radice quadrata annulla il quadrato solo su $[0, \infty)$.

## Funzioni di secondo grado

Il grafico di una funzione di secondo grado è una parabola, e il suo asse di simmetria, che passa per il vertice, la divide in due metà. Ciascuna metà supera il criterio della retta orizzontale. In forma canonica l'inversa di ciascuna metà è facile da trovare.

::: proposition prop:finv-quadratic (L'inversa di una metà di parabola)
Sia $a > 0$ e sia $f(x) = a(x - p)^2 + q$ sul dominio $[p, \infty)$. Allora $f$ è crescente, la sua immagine è $[q, \infty)$ e
$$ f^{-1}(x) = p + \sqrt{\frac{x - q}{a}}, \qquad x \ge q. $$
:::

::: proof
Sia $p \le x_1 < x_2$. Allora $0 \le x_1 - p < x_2 - p$. Per la @prop:finv-square-increasing, $(x_1 - p)^2 < (x_2 - p)^2$. Moltiplica per $a > 0$ e aggiungi $q$: $f(x_1) < f(x_2)$. Quindi $f$ è crescente.

Sia $y \ge q$. Risolviamo $y = a(x - p)^2 + q$ con $x \ge p$. L'equazione dà $(x - p)^2 = \frac{y - q}{a}$, e il membro di destra è maggiore o uguale a 0. Poiché $x - p \ge 0$, si ha $x - p = \sqrt{\frac{y - q}{a}}$, l'unica soluzione con $x \ge p$. Quindi ogni $y \ge q$ è un valore di $f$, esattamente una volta. Per $y < q$ non esiste soluzione, poiché $a(x - p)^2 \ge 0$. Quindi l'immagine è $[q, \infty)$ e $f^{-1}(y) = p + \sqrt{\frac{y - q}{a}}$.
:::

::: example ex:finv-quadratic (Due metà di una parabola)
Sia $f(x) = x^2 - 4x + 1$. Trova le inverse delle sue restrizioni a $[2, \infty)$ e a $(-\infty, 2]$.

Completa il quadrato: $f(x) = (x - 2)^2 - 3$, con vertice $(2, -3)$. Per la @prop:finv-quadratic con $a = 1$, $p = 2$ e $q = -3$, la restrizione a $[2, \infty)$ ha inversa $2 + \sqrt{x + 3}$ per $x \ge -3$.

Su $(-\infty, 2]$ risolviamo $(x - 2)^2 = y + 3$ con $x - 2 \le 0$. Questo dà $x - 2 = -\sqrt{y + 3}$. Quindi la restrizione a $(-\infty, 2]$ ha inversa $2 - \sqrt{x + 3}$ per $x \ge -3$. La @fig:finv-quad mostra entrambe le metà con le loro inverse. Verifica: $f(5) = 6$ e $2 + \sqrt{6 + 3} = 5$; $f(-1) = 6$ e $2 - \sqrt{9} = -1$.
:::

::: figure fig:finv-quad {fig=s17-finv-quad width=1}
(a) La metà destra di $y = (x - 2)^2 - 3$ (tratto pieno) e la sua inversa $y = 2 + \sqrt{x + 3}$ (tratto tratteggiato). (b) La metà sinistra (tratto pieno) e la sua inversa $y = 2 - \sqrt{x + 3}$ (tratto tratteggiato). Il vertice $(2, -3)$ va nel punto $(-3, 2)$.
:::

La scelta della restrizione è nostra, ma alcune scelte sono naturali. Per il quadrato teniamo $x \ge 0$, così che l'inversa sia la radice quadrata abituale. Per una funzione di secondo grado teniamo un lato del vertice. Un intervallo più piccolo su un lato del vertice funziona comunque, ma dà un dominio più piccolo senza alcun vantaggio.

## Restrizioni nella vita quotidiana

Spesso il dominio di un modello è ristretto dal suo significato. Una palla cade da un'altezza di 45 m. Dopo $t$ secondi la sua altezza è circa $h(t) = 45 - 5t^2$ metri. La formula ha senso per ogni $t$ reale, ma il modello vale solo finché la palla cade, cioè per $0 \le t \le 3$. Su $[0, 3]$ la funzione $h$ è decrescente, quindi è iniettiva. La sua inversa dà l'istante in cui la palla ha altezza $h$: da $5t^2 = 45 - h$ e $t \ge 0$ si ottiene $t = \sqrt{\frac{45 - h}{5}}$, per $0 \le h \le 45$. Per esempio, la palla passa per l'altezza 25 m dopo $\sqrt 4 = 2$ secondi.

::: pitfall pit:finv-forget-restriction (Non dimenticare la restrizione)
La formula $2 + \sqrt{x + 3}$ riguarda la metà destra della parabola dell'@ex:finv-quadratic. È sbagliato dire che è l'inversa di $x^2 - 4x + 1$ su tutto $\mathbb{R}$: quella funzione non ha inversa. Indica sempre il dominio della restrizione e verifica la risposta su di esso. Per esempio, $2 + \sqrt{f(0) + 3} = 2 + 2 = 4$, non 0, poiché 0 non appartiene a $[2, \infty)$.
:::

::: check chk:finv-restrict
1. Trova l'inversa della restrizione di $f(x) = (x + 1)^2$ a $[-1, \infty)$, con il suo dominio.
2. Trova l'inversa della restrizione di $f(x) = x^2 + 6x + 5$ a $(-\infty, -3]$.
3. La restrizione di $|x|$ a quale intervallo ha inversa $x \mapsto -x$ su $[0, \infty)$?
:::
