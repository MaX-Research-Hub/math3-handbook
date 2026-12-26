---
title: Estremi di una corda
source: content/N9-partial-differential-equations/06-wave-equation/03-pwv-reflection.md
source_hash: "8528f42f"
translator: agent
reviewed_by: ""
---

## Il metodo di riflessione

Una corda sulla semiretta $x \ge 0$ ha un estremo fisso in $x = 0$. Per $x \ge ct$ la formula di d'Alembert usa i dati su $[x - ct, x + ct] \subseteq [0, \infty)$ e dà la soluzione. Per $x < ct$ la formula richiede $g$ e $h$ in punti negativi, dove la corda non c'è. Prolunghiamo i dati in modo che l'estremo resti fermo per simmetria. Una funzione $\varphi$ su $\mathbb{R}$ con $\varphi(-x) = -\varphi(x)$ è dispari, e la soluzione per dati dispari è dispari in $x$. Quindi vale $0$ in $x = 0$.

::: proposition prop:pwv-reflection (Estremi fissi) {lean="none: needs the uniqueness of the solution of the wave equation with fixed ends, which Mathlib does not have"}
Sia $c > 0$.

1. Sia $g$ di classe $C^2$ e $h$ di classe $C^1$ su $[0, \infty)$. Il problema
$$ u_{tt} = c^2 u_{xx} \ (x > 0, \, t > 0), \quad u(x, 0) = g(x), \quad u_t(x, 0) = h(x), \quad u(0, t) = 0 $$ {#eq:pwv-half-line}
ha una soluzione di classe $C^2$ su $[0, \infty) \times [0, \infty)$ se e solo se
$$ g(0) = 0 , \qquad h(0) = 0 , \qquad g''(0) = 0 . $$ {#eq:pwv-corner}
Allora è unica ed è data dall'@eq:pwv-dalembert per $x \ge ct$, e per $0 \le x \le ct$ da
$$ u(x, t) = \frac{g(ct + x) - g(ct - x)}{2} + \frac{1}{2c} \int_{ct - x}^{ct + x} h(y) \, dy . $$ {#eq:pwv-reflected}
2. Sia $L > 0$, e siano $g \in C^2([0, L])$ e $h \in C^1([0, L])$. Lo stesso problema su $[0, L]$ con $u(0, t) = u(L, t) = 0$ ha una soluzione di classe $C^2$ su $[0, L] \times [0, \infty)$ se e solo se $g$, $h$ e $g''$ valgono $0$ a entrambi gli estremi. Allora la soluzione è unica ed è l'@eq:pwv-dalembert per i prolungamenti dispari di $g$ e $h$ di periodo $2L$. Soddisfa $u\big( x, t + \frac{2L}{c} \big) = u(x, t)$.
:::

::: proof
*Le condizioni sono necessarie.* Sia $u$ una soluzione di classe $C^2$ fino al bordo. Poiché $u(0, t) = 0$ per ogni $t \ge 0$, vale anche $u_t(0, t) = 0$ e $u_{tt}(0, t) = 0$. Per $t = 0$ questo dà $g(0) = 0$, $h(0) = 0$ e $c^2 g''(0) = c^2 u_{xx}(0, 0) = u_{tt}(0, 0) = 0$. Lo stesso vale in $L$.

*Sono sufficienti.* Supponi che valga l'@eq:pwv-corner, e siano $\tilde g$ e $\tilde h$ i prolungamenti dispari. Poiché $g(0) = 0$, $\tilde g$ è continua. La sua derivata è il prolungamento pari di $g'$, che è continuo. In $0$ è derivabile da entrambi i lati, con le derivate $\pm g''(0) = 0$. La derivata seconda è il prolungamento dispari di $g''$, che è continuo poiché $g''(0) = 0$. Quindi $\tilde g \in C^2(\mathbb{R})$, e nello stesso modo $\tilde h \in C^1(\mathbb{R})$. Sia $u$ la soluzione del @thm:pwv-dalembert per questi dati. Allora $-u(-x, t)$ è una soluzione per gli stessi dati e, per l'unicità, coincide con $u(x, t)$. Perciò $u(0, t) = 0$. Per $0 \le x \le ct$ vale $\tilde g(x - ct) = -g(ct - x)$, e l'integrale di $\tilde h$ su $[x - ct, ct - x]$ vale $0$. Questa è l'@eq:pwv-reflected.

*Unicità.* Sia $u$ una soluzione di classe $C^2$ su $[0, \infty) \times [0, \infty)$ e prolungala con $u(-x, t) = -u(x, t)$. Poiché $u$, $u_t$, $u_{tt}$ e $u_{xx} = c^{-2}u_{tt}$ valgono $0$ in $x = 0$, i loro prolungamenti dispari sono continui. Le derivate $u_x$ e $u_{xt}$ hanno prolungamenti pari, che sono continui. Quindi la funzione prolungata è di classe $C^2$ su $\mathbb{R} \times [0, \infty)$ e risolve l'equazione con i dati $\tilde g$ e $\tilde h$. Per il @thm:pwv-dalembert esiste una sola funzione di questo tipo.

*L'intervallo.* Il prolungamento è dispari rispetto a $0$ e, poiché ha periodo $2L$, è dispari anche rispetto a $L$. I tre passaggi sono gli stessi, con entrambi gli estremi. Al crescere di $t$ di $\frac{2L}{c}$, i valori di $\tilde g$ non cambiano. L'intervallo di integrazione cresce di un periodo a ciascun estremo, e l'integrale della funzione dispari $\tilde h$ su un periodo vale $0$. Quindi $u$ non cambia.
:::

Se le condizioni non valgono, la formula dà comunque la soluzione generalizzata per dati con $g(0) = 0$. Il difetto nasce nell'angolo $x = t = 0$ e si propaga lungo la corda. Per $c = 1$, $g(x) = x^2$ e $h = 0$ la formula dà $u = x^2 + t^2$ per $x \ge t$ e $u = 2xt$ per $x \le t$. Queste due funzioni hanno gli stessi valori e le stesse derivate prime sulla retta $x = t$. Ma lì $u_{xx}$ salta da $2$ a $0$.

Nella @fig:pwv-reflection un impulso corre verso l'estremo fisso e ritorna capovolto. Sull'intera retta si tratta dell'incontro di due onde. L'impulso lascia la semiretta ed entra la sua immagine speculare con segno opposto. Quando si incontrano, si cancellano in $x = 0$ a ogni istante.

::: figure fig:pwv-reflection {fig=n9-pwv-reflection width=0.9}
Un impulso $u = \big( 1 - (x + t - 4)^2 \big)_+^3$ si propaga verso sinistra con velocità $1$ e viene riflesso dall'estremo fisso $x = 0$. Le curve tratteggiate sottili per $x < 0$ mostrano l'immagine speculare.
:::

Se l'estremo può scorrere liberamente in direzione trasversale, su di esso non agisce nessuna forza trasversale e $u_x(0, t) = 0$. Allora il prolungamento giusto è quello pari, e l'impulso ritorna con lo stesso segno (@exr:pwv-free-end).

## Una corda pizzicata a otto istanti

::: example ex:pwv-plucked (Una corda con estremi fissi)
Sia $L = 1$ e $c = 1$. La corda viene tirata all'altezza $1$ in $x = \frac14$ e parte da ferma, quindi $h = 0$ e
$$ g(x) = 4x \ \text{ per } 0 \le x \le \tfrac14 , \qquad g(x) = \tfrac43 (1 - x) \ \text{ per } \tfrac14 \le x \le 1 . $$
Allora $u(x, t) = \frac12 \big( \tilde g(x + t) + \tilde g(x - t) \big)$, dove $\tilde g$ è il prolungamento dispari di periodo $2$. Per $x = \frac12$ e $t = 1$, per esempio, $\tilde g(\frac32) = -g(\frac12) = -\frac23$ e $\tilde g(-\frac12) = -\frac23$. Quindi $u = -\frac23$. Ecco le altezze a otto istanti.

| $t$ | $0$ | $\frac14$ | $\frac12$ | $\frac34$ | $1$ | $\frac54$ | $\frac32$ | $\frac74$ |
|---|---|---|---|---|---|---|---|---|
| $x = \frac14$ | $1$ | $\frac13$ | $-\frac13$ | $-\frac13$ | $-\frac13$ | $-\frac13$ | $-\frac13$ | $\frac13$ |
| $x = \frac12$ | $\frac23$ | $\frac23$ | $0$ | $-\frac23$ | $-\frac23$ | $-\frac23$ | $0$ | $\frac23$ |
| $x = \frac34$ | $\frac13$ | $\frac13$ | $\frac13$ | $-\frac13$ | $-1$ | $-\frac13$ | $\frac13$ | $\frac13$ |

Per $t = 2$ la corda ha di nuovo la sua forma iniziale. Per $t = 1$ ha questa forma ruotata di mezzo giro attorno al suo punto medio, $u(x, 1) = -g(1 - x)$. Il punto angoloso si trova ora in $x = \frac34$, sotto l'asse.
:::

Il punto angoloso di $g$ si spezza in due punti angolosi di intensità dimezzata, che si allontanano con velocità $1$. Tra loro la pendenza è la media di $4$ e $-\frac43$, cioè $\frac43$. Questo è il tratto centrale rettilineo nella @fig:pwv-opening. Quando un punto angoloso raggiunge un estremo, torna indietro rovesciato.

Il periodo $\frac{2L}{c}$ è lo stesso per ogni forma e per ogni forza con cui si pizzica la corda. Quindi la corda ha un'unica nota, e la forma $g$ determina solo il timbro del suono. Il Capitolo 7 scrive $u$ come somma delle onde stazionarie $\sin \frac{m\pi x}{L} \cos \frac{m\pi ct}{L}$ con $m = 1, 2, \dots$ e ricava le loro intensità da $g$.

::: check chk:pwv-reflection
1. Quale delle condizioni nell'@eq:pwv-corner violano $g(x) = \sin x$, $h(x) = \cos x$ su $[0, \infty)$? Perché non può esistere nessuna soluzione di classe $C^2$?
2. Nell'@ex:pwv-plucked calcola $u(\frac14, \frac18)$.
3. Una corda di lunghezza $L$ ha $g = 0$. Trova un istante $t > 0$ tale che $u(\cdot, t) = 0$ per ogni velocità iniziale $h$.
:::
