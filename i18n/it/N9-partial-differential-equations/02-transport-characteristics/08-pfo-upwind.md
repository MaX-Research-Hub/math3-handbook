---
title: Lo schema upwind
source: content/N9-partial-differential-equations/02-transport-characteristics/08-pfo-upwind.md
source_hash: "e3d2b1af"
translator: agent
reviewed_by: ""
---

L'@alg:pfo-characteristics segue delle curve. La maggior parte delle equazioni di questo libro non ha queste curve, e in quei casi si calcola su una griglia. L'equazione di trasporto è il posto migliore per imparare come funziona un metodo a griglia e come può fallire, perché conosciamo la soluzione esatta.

Sia $n = 1$ e sia la velocità $b > 0$ costante. Prendi un passo $h > 0$ nello spazio e un passo $\tau > 0$ nel tempo. Sia $U_j^k$ il valore calcolato nel punto $x = jh$ al tempo $t_k = k\tau$, con $U_j^0 = g(jh)$. Il vento soffia da sinistra. Quindi il nuovo valore in $jh$ deve usare i valori vecchi in $jh$ e nel vicino a sinistra $(j - 1)h$, cioè dal lato da cui proviene il vento. Sostituisci $u_t$ e $u_x$ con rapporti incrementali:
$$ \frac{U_j^{k+1} - U_j^k}{\tau} + b \, \frac{U_j^k - U_{j-1}^k}{h} = 0 . $$

::: definition def:pfo-upwind (Schema upwind)
Il numero $\lambda = \frac{b\tau}{h}$ è il **numero di Courant**. Lo **schema upwind**, per $u_t + bu_x = 0$ con $b > 0$ è
$$ U_j^{k+1} = (1 - \lambda) U_j^k + \lambda U_{j-1}^k , \qquad U_j^0 = g(jh) \qquad (j \in \mathbb{Z}, \; k \ge 0) . $$ {#eq:pfo-upwind}
:::

::: lean def:pfo-upwind
:::

Il numero di Courant è la distanza che il vento percorre in un passo di tempo, misurata in celle di lunghezza $h$. Per $0 \le \lambda \le 1$ il nuovo valore è una media di due valori vecchi, con pesi $1 - \lambda$ e $\lambda$. C'è una ragione geometrica. La soluzione esatta prende il valore in $jh$ dal punto $jh - b\tau = (j - \lambda)h$ al tempo vecchio. Per $0 \le \lambda \le 1$ questo punto cade tra i due punti della griglia, e lo schema legge il valore lì con interpolazione lineare.

::: theorem thm:pfo-upwind (Convergenza dello schema upwind)
Sia $b > 0$, $h > 0$ e $\tau > 0$ con $0 < \lambda \le 1$, dove $\lambda = \frac{b\tau}{h}$. Sia $g$ una funzione limitata su $\mathbb{R}$.

1. Tutti i valori calcolati soddisfano $\inf g \le U_j^k \le \sup g$.
2. Sia $g \in C^2(\mathbb{R})$ con $|g''| \le M$ su $\mathbb{R}$, e sia $u(x, t) = g(x - bt)$. Allora per ogni $j \in \mathbb{Z}$ e $k \ge 0$
$$ \big| U_j^k - u(jh, t_k) \big| \le \tfrac12 (1 - \lambda) \, b \, t_k M h . $$ {#eq:pfo-upwind-error}
Quindi ai tempi $t_k \le t_{\max}$ l'errore è al più $C(\tau + h)$ con $C = \frac12 b M t_{\max}$. Per $\lambda = 1$ lo schema è esatto.
:::

::: proof
Il piano: mostriamo le maggiorazioni per induzione, poi troviamo l'errore che un passo introduce sulla soluzione esatta, e infine sommiamo questi errori.

Passo 1, il principio del massimo. Se $m \le U_j^k \le m'$ per ogni $j$, allora la media $U_j^{k+1}$ di due di questi valori appartiene a $[m, m']$. L'induzione su $k$ con $m = \inf g$ e $m' = \sup g$ dà la parte 1. Allo stesso modo, se numeri $E_j^k$ soddisfano $E_j^{k+1} = (1 - \lambda)E_j^k + \lambda E_{j-1}^k + r_j^k$ con $|r_j^k| \le r$, allora
$$ \sup_j |E_j^{k+1}| \le \sup_j |E_j^k| + r . $$ {#eq:pfo-stability}

Passo 2, l'errore di un passo. Sia $u_j^k = u(jh, t_k)$ e $y = jh - bt_k$. Allora $u_j^k = g(y)$, $u_{j-1}^k = g(y - h)$ e $u_j^{k+1} = g(y - \lambda h)$. Per la formula di Taylor nel punto $z = y - \lambda h$, con $y - z = \lambda h$ e $(y - h) - z = -(1 - \lambda)h$,
$$ \begin{aligned} g(y) &= g(z) + \lambda h g'(z) + \tfrac12 \lambda^2 h^2 g''(z_1) , \\ g(y - h) &= g(z) - (1 - \lambda) h g'(z) + \tfrac12 (1 - \lambda)^2 h^2 g''(z_2) . \end{aligned} $$
Moltiplica per $1 - \lambda$ e $\lambda$ e somma. I termini con $g'(z)$ si cancellano, e
$$ \big| (1 - \lambda) u_j^k + \lambda u_{j-1}^k - u_j^{k+1} \big| \le \tfrac12 \lambda (1 - \lambda) \big( \lambda + (1 - \lambda) \big) h^2 M = \tfrac12 \lambda (1 - \lambda) h^2 M . $$

Passo 3, la somma. L'errore $E_j^k = U_j^k - u_j^k$ soddisfa la ricorrenza del Passo 1 con $r = \frac12 \lambda(1 - \lambda)h^2 M$, e $E_j^0 = 0$. Per l'@eq:pfo-stability, $\sup_j |E_j^k| \le kr$. Poiché $k\lambda h = kb\tau = bt_k$, questo dà l'@eq:pfo-upwind-error. Essendo $1 - \lambda \le 1$ e $h \le \tau + h$, segue la maggiorazione con $C$.
:::

::: lean thm:pfo-upwind
:::

La dimostrazione ha due parti che ritornano in ogni dimostrazione di convergenza di un metodo a griglia. Lo schema è quasi soddisfatto dalla soluzione esatta (Passo 2), e non amplifica gli errori (Passo 1). La seconda parte è la stabilità dello schema, ed è lì che si usa $\lambda \le 1$.

La stabilità non vale per $\lambda > 1$. Prendi $U_j^0 = (-1)^j \varepsilon$. Allora $U_{j-1}^0 = -U_j^0$, e ogni passo moltiplica per $1 - 2\lambda < -1$. Un errore di grandezza $\varepsilon$ cresce come $(2\lambda - 1)^k \varepsilon$. Con $\lambda = 1.5$ e $50$ passi il fattore è $2^{50} \approx 10^{15}$, quindi gli errori di arrotondamento distruggono il risultato.

## Lo schema centrato

Perché non usare entrambi i vicini? Il quoziente centrato $\frac{U_{j+1} - U_{j-1}}{2h}$ approssima $u_x$ meglio del quoziente unilaterale, e porta a
$$ U_j^{k+1} = U_j^k - \frac{\lambda}{2} \big( U_{j+1}^k - U_{j-1}^k \big) . $$ {#eq:pfo-centered}

::: proposition prop:pfo-centered (Lo schema centrato cresce)
Sia $\lambda > 0$ e $\theta \in \mathbb{R}$. Se $U_j^0 = e^{ij\theta}$, allora l'@eq:pfo-centered dà $U_j^k = (1 - i\lambda \sin \theta)^k e^{ij\theta}$, e
$$ |U_j^k| = \big( 1 + \lambda^2 \sin^2 \theta \big)^{k/2} . $$
Per i dati limitati $U_j^0 = \cos \frac{j\pi}{2}$ i valori soddisfano $\sup_j |U_j^k| \ge \frac{1}{\sqrt2} (1 + \lambda^2)^{k/2}$.
:::

::: proof
Per $U_j = e^{ij\theta}$ vale $U_{j+1} - U_{j-1} = (e^{i\theta} - e^{-i\theta}) U_j = 2i \sin \theta \, U_j$. Quindi un passo moltiplica per $1 - i\lambda \sin \theta$, il cui modulo è $(1 + \lambda^2 \sin^2 \theta)^{1/2}$. Lo schema è lineare a coefficienti reali, quindi per le parti reali con $\theta = \frac\pi2$ ottieni $U_j^k = \operatorname{Re} \big( (1 - i\lambda)^k i^j \big)$. Per $j = 0$ e $j = 1$ questo è, a meno di segno, la parte reale e la parte immaginaria di $(1 - i\lambda)^k$. Il maggiore dei due è almeno $\frac{1}{\sqrt2} |1 - i\lambda|^k$.
:::

::: lean prop:pfo-centered
:::

Quindi nessun numero di Courant fisso aiuta: ogni onda con $\sin \theta \ne 0$ cresce, e a tempo fisso il numero $k = \frac{t}{\tau}$ di passi tende all'infinito per $h \to 0$. Una migliore approssimazione della derivata ha dato uno schema inutile. La @fig:pfo-upwind mostra entrambi gli schemi su un gradino.

::: figure fig:pfo-upwind {fig=n9-pfo-upwind width=0.95}
Un gradino si sposta a destra, con numero di Courant $0.8$, dopo $10$ passi di tempo. La linea è la soluzione esatta. (a) Lo schema upwind resta tra $0$ e $1$ e spalma il gradino su alcune celle. (b) Lo schema centrato raggiunge i valori $3.16$ e $-1.18$.
:::

::: algorithm alg:pfo-upwind (Lo schema upwind su una griglia finita)
1. In ingresso: un elenco $U_0, \dots, U_m$ di valori iniziali, dove $U_0$ è il valore costante che entra da sinistra, il numero di Courant $\lambda \in [0, 1]$ e un numero $K$ di passi
2. Ripeti $K$ volte: per $j = m, m - 1, \dots, 1$ poni $U_j = (1 - \lambda) U_j + \lambda U_{j-1}$
3. Restituisci $U_0, \dots, U_m$
:::

Il ciclo scorre da destra a sinistra. Così $U_{j-1}$ è ancora il valore vecchio quando si calcola $U_j$, e basta un solo elenco.

```go file=examples/N9/transport/transport.go region=upwind
for k := 0; k < steps; k++ {
    for j := len(v) - 1; j > 0; j-- {
        v[j] = (1-lambda)*v[j] + lambda*v[j-1]
    }
}
return v
```

Per l'impulso $g(x) = e^{-4x^2}$ vale $M = 8$. Con $b = 1$, $\lambda = 0.8$ e $t = 1$ gli errori massimi per $h = \frac{1}{20}, \frac{1}{40}, \frac{1}{80}$ sono $0.0377$, $0.0194$ e $0.0099$. Le maggiorazioni dell'@eq:pfo-upwind-error sono $0.04$, $0.02$ e $0.01$. L'errore si dimezza con $h$: lo schema ha ordine $1$.

## Il numero di Courant e i dati che un valore vede

C'è una ragione per la condizione $\lambda \le 1$ che non dipende dalla formula dello schema. Il valore calcolato $U_j^k$ usa solo i dati $g(ih)$ con $j - k \le i \le j$. Il valore esatto è $g(jh - bt_k)$, e $jh - bt_k = (j - k\lambda)h$. Per $\lambda > 1$ questo punto si trova a sinistra di tutti i dati che lo schema ha usato. Possiamo modificare $g$ vicino a quel punto: la soluzione esatta cambia, e il valore calcolato no. Quindi nessuno schema con questi vicini può convergere per tutti i dati lisci quando $\lambda > 1$. Questa è la condizione di Courant, Friedrichs e Lewy [@courant1928]. È necessaria ma non sufficiente, poiché lo schema centrato la soddisfa per $\lambda \le 1$ e tuttavia non funziona (@exr:pfo-courant1928).

Per $b < 0$ il vento viene da destra, e lo schema upwind usa $U_{j+1}^k$ invece di $U_{j-1}^k$. Per una velocità $b(x)$ con entrambi i segni si sceglie il lato in ogni punto della griglia.

::: check chk:pfo-upwind
1. Sia $b = 2$ e $h = 0.1$. Quali passi di tempo consente il @thm:pfo-upwind?
2. Esegui due passi dello schema upwind con $\lambda = \frac12$ sui dati a gradino $U_j^0 = 1$ per $j \le 0$ e $U_j^0 = 0$ per $j > 0$.
3. Perché lo schema upwind con $\lambda = 1$ è esatto, e perché questo è di scarsa utilità per una velocità $b(x)$ variabile?
:::
