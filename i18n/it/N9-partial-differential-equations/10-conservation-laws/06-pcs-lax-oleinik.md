---
title: La formula di Lax-Oleinik
source: content/N9-partial-differential-equations/10-conservation-laws/06-pcs-lax-oleinik.md
source_hash: "fe95aaf5"
translator: agent
reviewed_by: ""
---

Nel Capitolo 9 abbiamo derivato l'equazione $U_t + f(U_x) = 0$ e abbiamo visto che la pendenza $u = U_x$ soddisfa la legge di conservazione con il flusso $f$, vedi l'@eq:phj-slope. Lì la soluzione era liscia. Ora facciamo lo stesso per la soluzione di Hopf-Lax $U$, che può avere punti angolosi. Un punto angoloso di $U$ è un salto di $u$.

Sia $f \in C^2(\mathbb{R})$ uniformemente convessa, $f'' \ge \theta > 0$. Allora $f$ è convessa e superlineare, quindi si applica la @sec:phj-duality. Dà la funzione $L(q) = \max_p (pq - f(p))$. La derivata $f'$ è una biiezione di $\mathbb{R}$, e il massimo è raggiunto in $p = (f')^{-1}(q)$. Quindi $L(q) = pq - f(p)$ con questo $p$, e la regola della catena dà
$$ L'(q) = (f')^{-1}(q) . $$ {#eq:pcs-l-prime}
La funzione $L'$ è strettamente crescente e lipschitziana con costante $\frac1\theta$. Per $f(u) = \frac12 u^2$ vale $L(q) = \frac12 q^2$ e $L'(q) = q$.

Sia $g$ misurabile con $|g| \le B$. Il suo integrale $G(x) = \int_0^x g(y) \, dy$ è lipschitziana con costante $B$. Sia
$$ U(x, t) = \min_{y \in \mathbb{R}} A(y; x, t) , \qquad A(y; x, t) = tL\Big( \frac{x - y}{t} \Big) + G(y) , $$ {#eq:pcs-action}
la soluzione di Hopf-Lax di $U_t + f(U_x) = 0$ con dato iniziale $G$ (@thm:phj-hopf-lax).

::: theorem thm:pcs-lax-oleinik (La formula di Lax-Oleinik) {lean="none: needs the Hopf-Lax formula and the Legendre transform, which Mathlib does not have"}
Sia $f \in C^2(\mathbb{R})$ con $f'' \ge \theta > 0$, e sia $g$ limitata e misurabile.

1. Per ogni $t > 0$ esiste un insieme numerabile $N_t \subset \mathbb{R}$ tale che per ogni $x \notin N_t$ la funzione $A(\cdot; x, t)$ ha uno e un solo punto di minimo $y(x, t)$. La funzione $y(\cdot, t)$ è non decrescente fuori da $N_t$.
2. Per $x \notin N_t$ esiste la derivata $U_x(x, t)$, e
$$ u(x, t) = U_x(x, t) = (f')^{-1}\Big( \frac{x - y(x, t)}{t} \Big) . $$ {#eq:pcs-lax-oleinik}
3. Se $z > 0$ e $x, x + z \notin N_t$, allora
$$ u(x + z, t) - u(x, t) \le \frac{z}{\theta t} . $$ {#eq:pcs-one-sided}
4. La funzione $u$ è la soluzione entropica dell'@eq:pcs-law con dato iniziale $g$.
:::

L'@eq:pcs-lax-oleinik è la **formula di Lax-Oleinik**. Dice che il valore in $(x, t)$ è arrivato lungo una retta dal punto $y(x, t)$ del dato iniziale, e che questo punto si trova con un minimo. In un urto ci sono almeno due punti di minimo, e tutti i dati tra il primo e l'ultimo sono scomparsi nell'urto. La @fig:pcs-lax-oleinik lo mostra per il dato $1$ su $[0, 1]$.

::: figure fig:pcs-lax-oleinik {fig=n9-pcs-lax-oleinik width=0.95}
La funzione $A(y; x, t) = \frac{(x - y)^2}{2t} + G(y)$ per $f(u) = \frac12 u^2$, con $g = 1$ su $[0, 1]$ e $g = 0$ altrove, al tempo $t = 4$. Da sinistra a destra $x = 2.4$, $x = 2\sqrt2$ e $x = 3.2$. Il punto di minimo salta da $y = 0$ a $y = x$, e $u = \frac{x - y}{t}$ salta da $\frac{x}{4}$ a $0$.
:::

::: proof
I passi da 1 a 3 dimostrano le parti da 1 a 3 dalla convessità stretta di $L$. Il passo 4 mostra che $u$ è una soluzione integrale. Nel passo 5 regolarizziamo $u$, e la parte 3 controlla l'errore. Il passo 6 tratta il dato iniziale.

Passo 1. Fissa $t > 0$. I punti di minimo esistono per il @thm:phj-hopf-lax. Sia $x < x'$, sia $y$ un punto di minimo per $x$ e $y'$ uno per $x'$. Affermiamo che $y \le y'$. Supponi che $y' < y$. I numeri $x - y'$ e $x' - y$ stanno strettamente tra $x - y$ e $x' - y'$ e hanno la stessa somma. Poiché $L$ è strettamente convessa,
$$ L\Big( \frac{x - y'}{t} \Big) + L\Big( \frac{x' - y}{t} \Big) < L\Big( \frac{x - y}{t} \Big) + L\Big( \frac{x' - y'}{t} \Big) . $$
Moltiplica per $t$ e aggiungi $G(y) + G(y')$. Quindi $A(y'; x, t) + A(y; x', t) < A(y; x, t) + A(y'; x', t)$, e questo contraddice la scelta di $y$ e $y'$.

Siano $y_-(x)$ e $y_+(x)$ il punto di minimo più piccolo e il più grande per $x$. Per l'affermazione gli intervalli aperti $(y_-(x), y_+(x))$ per $x$ diversi sono disgiunti. Quindi al più un'infinità numerabile di questi intervalli non è vuota. Questi $x$ formano $N_t$, e la parte 1 è dimostrata.

Passo 2. Sia $x \notin N_t$ e $y = y(x, t)$. Per $x' \ne x$ sia $y'$ un punto di minimo per $x'$. Usiamo $y$ per $x'$ e $y'$ per $x$:
$$ t \Big( L\Big( \frac{x' - y'}{t} \Big) - L\Big( \frac{x - y'}{t} \Big) \Big) \le U(x', t) - U(x, t) \le t \Big( L\Big( \frac{x' - y}{t} \Big) - L\Big( \frac{x - y}{t} \Big) \Big) . $$
Per $x' \to x$ i punti $y'$ restano limitati, e ogni loro limite è un punto di minimo per $x$, perché $A$ è continua. Quindi $y' \to y$. Dividi per $x' - x$. Per il teorema di Lagrange entrambi i membri tendono a $L'\big( \frac{x - y}{t} \big)$, e questa è la parte 2 per l'@eq:pcs-l-prime.

La funzione $U(\cdot, t)$ ha costante di Lipschitz $B$, quindi $|u| \le B$. Per i punti $x \in N_t$ definiamo $u(x, t)$ come il limite superiore di $n\big( U(x + \frac1n, t) - U(x, t) \big)$ per $n \to \infty$, che è $U_x$ dove questa derivata esiste. Allora $u$ è misurabile su $\mathbb{R} \times (0, \infty)$, poiché $U$ è continua.

Passo 3. Sia $x < x + z$ con punti di minimo $y \le y'$. Poiché $L'$ è crescente e ha costante di Lipschitz $\frac1\theta$,
$$ u(x + z, t) - u(x, t) = L'\Big( \frac{x + z - y'}{t} \Big) - L'\Big( \frac{x - y}{t} \Big) \le L'\Big( \frac{x + z - y}{t} \Big) - L'\Big( \frac{x - y}{t} \Big) \le \frac{z}{\theta t} . $$

Passo 4. La funzione $U$ è lipschitziana su $\mathbb{R} \times [0, \infty)$, e in quasi ogni punto è differenziabile con $U_t = -f(U_x) = -f(u)$ (@thm:phj-hopf-lax, @prop:phj-rademacher). Sia $\psi \in C^2$ una funzione test con supporto in $t > 0$. Su ogni retta la funzione lipschitziana $U$ è l'integrale della sua derivata (@thm:ldiff-ftc). Quindi possiamo integrare per parti $u\psi_t + f(u)\psi_x = U_x\psi_t - U_t\psi_x$ come nella dimostrazione della @prop:pcs-fan, e l'integrale è $0$.

Passo 5. Sia $\zeta_\varepsilon$ un mollificatore liscio sul piano, $0$ fuori dal disco di raggio $\varepsilon$. Per una funzione $w$ definita per $t > 0$ sia $w_\varepsilon = w * \zeta_\varepsilon$, che è definita e liscia per $t > \varepsilon$. Usiamo il passo 4 con $\psi(y, s) = \zeta_\varepsilon(x - y, t - s)$. Le sue derivate in $y$ e $s$ sono le opposte di quelle in $x$ e $t$, quindi $(u_\varepsilon)_t + (f(u)_\varepsilon)_x = 0$, cioè
$$ (u_\varepsilon)_t + f(u_\varepsilon)_x = -(r_\varepsilon)_x , \qquad r_\varepsilon = f(u)_\varepsilon - f(u_\varepsilon) . $$
Ora $r_\varepsilon \ge 0$ per la disuguaglianza di Jensen: $f(w) \ge f(m) + f'(m)(w - m)$ per ogni $w$ e $m$. Poni $m = u_\varepsilon(x, t)$ e prendi la media sui valori $w$ di $u$ vicino a $(x, t)$ con il peso $\zeta_\varepsilon$. Il termine lineare ha media $0$.

Sia $\eta \in C^2(\mathbb{R})$ convessa e $q' = \eta'f'$, e sia $\psi \ge 0$ una funzione test il cui supporto sta in $t \ge 2t_0 > 0$. Per $\varepsilon < t_0$ moltiplica l'equazione per $\eta'(u_\varepsilon)\psi$ e integra per parti:
$$ \iint \big( \eta(u_\varepsilon)\psi_t + q(u_\varepsilon)\psi_x \big) = \iint (r_\varepsilon)_x \eta'(u_\varepsilon)\psi = -\iint r_\varepsilon \big( \eta''(u_\varepsilon)(u_\varepsilon)_x\psi + \eta'(u_\varepsilon)\psi_x \big) . $$ {#eq:pcs-error}
La maggiorazione dell'@eq:pcs-one-sided vale anche per le medie, per i tempi $t - s \ge t_0$. Quindi $(u_\varepsilon)_x \le \frac{1}{\theta t_0}$ sul supporto di $\psi$. Poiché $r_\varepsilon$, $\eta''$ e $\psi$ sono $\ge 0$, il secondo membro è almeno $-C\iint_K r_\varepsilon$, dove $K$ è il supporto di $\psi$ e $C$ non dipende da $\varepsilon$.

Su $K$ vale $u_\varepsilon \to u$ e $f(u)_\varepsilon \to f(u)$ in $L^1$ (@prop:lsp-mollify, dopo aver posto $u = 0$ lontano da $K$), e $|f(u_\varepsilon) - f(u)| \le M|u_\varepsilon - u|$. Quindi $\iint_K r_\varepsilon \to 0$. Allo stesso modo $\eta(u_\varepsilon) \to \eta(u)$ e $q(u_\varepsilon) \to q(u)$ in $L^1$ su $K$. Quindi $\iint (\eta(u)\psi_t + q(u)\psi_x) \ge 0$. Usa questa disuguaglianza per $\eta_\delta$ e $q_\delta$ della @sec:pcs-entropy e fai tendere $\delta \to 0$. Ottieni l'@eq:pcs-entropy.

Passo 6. Sia $x$ un punto di Lebesgue di $g$, sia $c = g(x)$ e $q = f'(c)$. Per $t > 0$ con $x \notin N_t$ sia $p = \frac{x - y(x, t)}{t}$. Per il @thm:phj-hopf-lax esiste $R$ che non dipende da $t$ con $|p| \le R$. Possiamo prendere $R \ge |q|$. Il punto $y = x - tp$ è migliore del punto $x - tq$, quindi
$$ t\big( L(p) - L(q) \big) \le G(x - tq) - G(x - tp) = \int_{x - tp}^{x - tq} g(y) \, dy \le ct(p - q) + \int_{x - Rt}^{x + Rt} |g(y) - c| \, dy . $$
Poiché $x$ è un punto di Lebesgue, l'ultimo integrale è $o(t)$ per $t \to 0$. Quindi $L(p) - cp \le L(q) - cq + o(1)$. La funzione $L(p) - cp$ è continua e strettamente convessa, e la sua derivata è $0$ in $p = q$ per l'@eq:pcs-l-prime. Il suo unico punto di minimo è $q$, e quindi $p \to q$ per $t \to 0$. Quindi $u(x, t) = L'(p) \to L'(q) = g(x)$.

Ora sia $t_j \to 0$ una successione qualsiasi. Fuori da un insieme di misura $0$ il punto $x$ è un punto di Lebesgue e non appartiene a nessun $N_{t_j}$, quindi $u(x, t_j) \to g(x)$. Per la convergenza dominata $\int_{-R}^R |u(x, t_j) - g(x)| \, dx \to 0$. La successione era arbitraria, quindi il limite esiste per $t \to 0$. Con il passo 5 la funzione $u$ è una soluzione entropica, e per il @cor:pcs-unique è l'unica.
:::

La maggiorazione dell'@eq:pcs-one-sided è più forte della condizione di entropia. Dice che $u$ può scendere rapidamente quanto vuole, ma la sua pendenza verso l'alto è al più $\frac{1}{\theta t}$. Per il ventaglio di Burgers la pendenza è proprio $\frac1t$. Questa è la semiconcavità di $U$ (@prop:phj-semiconcave). La maggiorazione non dipende dal dato iniziale, e l'@exr:pcs-oleinik1957 mostra che può sostituire le disuguaglianze dell'@eq:pcs-entropy.

## La formula come programma

Per l'equazione di Burgers otteniamo $u(x, t) = \frac{x - y}{t}$, dove $y$ minimizza $\frac{(x - y)^2}{2t} + G(y)$. Cerchiamo $y$ su una griglia. La parte 1 del teorema riduce il lavoro. Se $y$ è noto per il punto centrale degli $x$, quelli a sinistra hanno bisogno solo della griglia fino a $y$. Quelli a destra hanno bisogno solo del resto.

::: algorithm alg:pcs-lax-oleinik (La soluzione con un minimo)
1. In ingresso: i valori $G_j$ di $G$ nei punti della griglia $y_j$, il tempo $t$, e i punti $x_0 < x_1 < \dots$
2. Per il punto centrale $x$ dell'elenco trova il $y_j$ nell'intervallo corrente con il più piccolo $\frac{(x - y_j)^2}{2t} + G_j$
3. Poni $u(x, t) = \frac{x - y_j}{t}$
4. Ripeti i passi 2 e 3 per la metà sinistra dell'elenco con l'intervallo fino a $y_j$, e per la metà destra con l'intervallo da $y_j$ in poi
:::

```go file=examples/N9/conservation/conservation.go region=search
var solve func(lo, hi, first, last int)
solve = func(lo, hi, first, last int) {
    if lo > hi {
        return
    }
    mid, best, at := (lo+hi)/2, math.Inf(1), first
    for j := first; j <= last; j++ {
        d := x[mid] - (y0 + float64(j)*h)
        if a := d*d/(2*t) + G[j]; a < best {
            best, at = a, j
        }
    }
    u[mid] = (x[mid] - (y0 + float64(at)*h)) / t
    solve(lo, mid-1, first, at)
    solve(mid+1, hi, at, last)
}
solve(0, len(x)-1, 0, len(G)-1)
```

Con $N$ punti della griglia e $N$ punti $x$, ogni livello della ricorsione richiede al più $3N$ passi, e ci sono circa $\log_2 N$ livelli. Per il dato $1$ su $[0, 1]$ al tempo $t = 4$ il programma trova l'urto in $x = 2\sqrt2$ a meno di due celle. Lontano dall'urto l'errore per $h = \frac{1}{100}$ è $0.00125 = \frac{h}{2t}$, perché il miglior $y$ può distare mezza cella dalla griglia.

::: check chk:pcs-lax-oleinik
1. Calcola $y(x, t)$ e $u$ per $f(u) = \frac12 u^2$ e $g(x) = x$. Quanto vale $u_x$?
2. Trova $U$ e i suoi punti di minimo per $g = 1$ per $x < 0$ e $g = 0$ per $x > 0$. Dove ci sono due punti di minimo?
3. Dove il passo 5 usa che $f$ è convessa, e dove usa che $u$ non cresce rapidamente?
:::
