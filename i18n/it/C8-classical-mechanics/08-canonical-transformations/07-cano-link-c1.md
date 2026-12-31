---
title: "Collegamento: integrazione a lungo termine"
source: content/C8-classical-mechanics/08-canonical-transformations/07-cano-link-c1.md
source_hash: "05d6302c"
translator: agent
reviewed_by: ""
---

C1 studia i metodi a un passo per ordine. Questa sezione mette l'ordine accanto alla proprietà canonica e spiega perché l'errore di energia di un metodo simplettico resta piccolo a lungo termine. I capitoli successivi non dipendono da questa sezione.

## Ordine e struttura {#sec:cano-link-c1-drift link=C1}

I metodi della @sec:cano-integrators sono metodi a un passo (@def:osm-one-step). Nel senso della @def:osm-order l'Eulero esplicito e l'Eulero simplettico hanno ordine $1$, Störmer-Verlet ha ordine $2$ e il metodo di Runge-Kutta classico ha ordine $4$ (@thm:osm-rk4-order).

Il @thm:osm-convergence limita l'errore a un tempo fisso $T$ con un multiplo di $h^r$ per un metodo di ordine $r$. Il limite contiene il fattore $e^{\Lambda T}$. Per $T = 10^4$ questo fattore è così grande che il limite non dice niente sul pendolo. Non dà alcun motivo per cui un metodo di ordine basso dovrebbe funzionare meglio di un altro.

Per un metodo di ordine $r$ l'energia cambia al più di $Ch^{r + 1}$ in un passo, purché gli stati restino in un insieme compatto. Quindi l'errore al tempo $t$ è al più dell'ordine di $th^r$. Una crescita proporzionale a $t$ è quella che osserviamo per RK4 nell'@ex:cano-pendulum-energy. Per i metodi simplettici le variazioni si cancellano.

## L'hamiltoniana modificata

L'idea dell'analisi dell'errore all'indietro è chiedersi quale equazione il metodo risolve meglio di quella data. Per un integratore simplettico questa equazione è di nuovo hamiltoniana, almeno vicino a ogni punto. Per i due metodi di questo capitolo le funzioni $H_j$ sono definite ovunque sia definita $H$. Esiste una serie formale di potenze
$$ \tilde{H} = H + hH_1 + h^2H_2 + \cdots $$ {#eq:cano-modified}
il cui flusso al tempo $h$ coincide con il passo in ogni potenza di $h$ [@hairer2006, Capitolo IX]. La serie in generale non converge. Ma se la si tronca, si ottiene una funzione che il metodo conserva molto meglio di $H$. Per l'Eulero simplettico con $T = \frac12p^2$ e $n = 1$,
$$ \tilde{H} = H - \frac{h}{2}\,p\,U'(q) + O(h^2) . $$ {#eq:cano-modified-euler}
Per l'oscillatore i primi due termini sono $\frac12(p^2 - hqp + q^2)$, e il @chk:cano-integrators mostra che il metodo conserva esattamente questa funzione. Per Störmer-Verlet i termini di ordine dispari sono $0$. Nell'@exr:cano-modified-hamiltonian trovi $H_2$ per il pendolo:
$$ \tilde{H}_h = H + h^2\Bigl( \frac1{12}p^2\cos q - \frac1{24}\sin^2q \Bigr) . $$ {#eq:cano-modified-verlet}
Un passo cambia $\tilde{H}_h$ solo di $O(h^5)$, uniformemente sugli insiemi compatti. Quindi su un intervallo di tempo limitato la variazione è $O(h^4)$. La @fig:cano-backward-error mostra il primo caso.

::: figure fig:cano-backward-error {fig=c8-cano-backward-error width=0.9}
Eulero simplettico per il pendolo con il passo grande $h = 0.5$: i primi $400$ punti da $q = 1$, $p = 0$. La curva tratteggiata è il livello di $H$ per il punto iniziale. La curva continua è il livello di $H - \frac{h}{2}p\sin q$. I punti calcolati si addensano in archi brevi (in colore), e questi sono vicini alla curva continua.
:::

Per l'errore di energia questo significa: i punti restano vicino a un livello di $\tilde{H}$, e lì $H$ differisce da una costante di $O(h^r)$. Per tempi lunghi serve un limite per il resto della serie. Un teorema vale sotto forti ipotesi. Sia $H$ e sia il passo di un metodo simplettico di ordine $r$ analitici. Siano le funzioni $H_1, H_2, \dots$ definite su tutto il dominio di $H$, come avviene per i due metodi di questo capitolo. Siano i punti calcolati in un insieme compatto. Allora esistono $h_0 > 0$ e $C$ tali che per ogni $h$ abbastanza piccolo
$$ \lvert H(z_k) - H(z_0) \rvert \le Ch^r \qquad \text{per } kh \le e^{h_0/(2h)} . $$ {#eq:cano-long-time}
Enunciamo questo risultato senza dimostrazione. La dimostrazione si trova in [@hairer2006, Capitolo IX]. Il tempo è esponenzialmente lungo, ma non è infinito. Il passo deve essere costante, e «abbastanza piccolo» va letto con attenzione: per un $h$ fisso come $0.2$ il teorema non dice se le ipotesi sono soddisfatte.

::: check chk:cano-link-c1
1. Come cambia l'errore di energia di RK4 nell'@ex:cano-pendulum-energy passando da $h = 0.2$ a $h = 0.1$ a $t = 10^4$? Quale potenza di $h$ suggerisce questo?
2. Sul livello per il punto $(1, 0)$, usa l'@eq:cano-modified-euler per esprimere l'errore di energia dell'Eulero simplettico al primo ordine in $h$ in termini delle coordinate del punto. Dove sull'orbita è $0$?
:::
