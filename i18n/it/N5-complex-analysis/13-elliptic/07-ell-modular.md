---
title: I reticoli a meno di scala e il gruppo modulare
source: content/N5-complex-analysis/13-elliptic/07-ell-modular.md
source_hash: "5c1c4f8c"
translator: agent
reviewed_by: ""
---

Due reticoli $\Lambda$ e $c\Lambda$ con $c \ne 0$ danno la stessa teoria: $z \mapsto cz$ manda un toro sull'altro e trasforma funzioni ellittiche in funzioni ellittiche. Questa sezione descrive i reticoli a meno di un cambio di scala. La risposta è un quoziente del semipiano superiore per un gruppo di trasformazioni di Möbius, insieme a una funzione $j$ su questo quoziente.

## Il cambio di scala

Ogni termine dell'@eq:ell-wp e dell'@eq:ell-eisenstein cambia in modo semplice con la scala. Per $c \ne 0$,
$$ \wp(cz; c\Lambda) = c^{-2} \wp(z; \Lambda) , \qquad G_k(c\Lambda) = c^{-k} G_k(\Lambda) , \qquad g_2(c\Lambda) = c^{-4} g_2(\Lambda) , \qquad g_3(c\Lambda) = c^{-6} g_3(\Lambda) . $$ {#eq:ell-scaling}
Chiamiamo $\Lambda$ e $c\Lambda$ *simili*. Ogni reticolo $\mathbb{Z}\omega_1 + \mathbb{Z}\omega_2$ è simile a $\omega_1^{-1} \Lambda = \mathbb{Z} + \mathbb{Z} \tau$ con $\tau = \omega_2/\omega_1$. Se $\operatorname{Im} \tau < 0$, scambiamo $\omega_1$ e $\omega_2$. Possiamo quindi prendere $\tau$ nel semipiano superiore $\mathbb{H} = \{ \tau : \operatorname{Im} \tau > 0 \}$, e scriviamo $\Lambda_\tau = \mathbb{Z} + \mathbb{Z}\tau$.

Valori diversi di $\tau$ possono dare reticoli simili, perché un reticolo ha molte basi. Per esempio $\Lambda_{\tau + 1} = \Lambda_\tau$ e $\Lambda_{-1/\tau} = \tau^{-1} \Lambda_\tau$.

::: definition def:ell-modular-group (Gruppo modulare)
Il **gruppo modulare** $\mathrm{SL}_2(\mathbb{Z})$ è il gruppo delle matrici $\begin{pmatrix} a & b \\ c & d \end{pmatrix}$ $2 \times 2$ a coefficienti interi con $ad - bc = 1$. Agisce su $\mathbb{H}$ tramite le trasformazioni di Möbius (@def:conf-mobius)
$$ g \tau = \frac{a \tau + b}{c \tau + d} , \qquad \operatorname{Im} (g\tau) = \frac{\operatorname{Im} \tau}{|c\tau + d|^2} . $$ {#eq:ell-modular-action}
:::

::: lean def:ell-modular-group
:::

La formula per la parte immaginaria segue da $\operatorname{Im} \frac{a\tau + b}{c\tau + d} = \frac{\operatorname{Im}((a\tau + b)(c\bar\tau + d))}{|c\tau + d|^2}$ e $ad - bc = 1$. Quindi $g$ manda $\mathbb{H}$ in se stesso, e per il @thm:conf-mobius-group l'azione rispetta i prodotti. Le matrici $\pm I$ agiscono come l'identità. Due elementi hanno un ruolo speciale:
$$ T = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} , \quad T\tau = \tau + 1 , \qquad S = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix} , \quad S\tau = -\frac{1}{\tau} . $$

::: proposition prop:ell-similar-lattices (Reticoli simili) {lean="none: needs a change between the bases of two lattices with the sign of the determinant; the proof is long"}
Per $\tau, \tau' \in \mathbb{H}$, i reticoli $\Lambda_\tau$ e $\Lambda_{\tau'}$ sono simili esattamente quando $\tau' = g\tau$ per qualche $g \in \mathrm{SL}_2(\mathbb{Z})$.
:::

::: proof
Sia $\tau' = g\tau$. Allora $(c\tau + d) \Lambda_{\tau'} = \mathbb{Z}(a\tau + b) + \mathbb{Z}(c\tau + d)$. La matrice $g$ è invertibile su $\mathbb{Z}$, quindi questo reticolo è $\Lambda_\tau$.

Viceversa, sia $\Lambda_{\tau'} = \lambda \Lambda_\tau$. Allora $\lambda \tau$ e $\lambda$ sono combinazioni intere di $\tau'$ e $1$, e vale anche il viceversa. Quindi $\lambda\tau = a \tau' + b$ e $\lambda = c\tau' + d$ con una matrice intera invertibile su $\mathbb{Z}$, il cui determinante è $\pm 1$. Allora $\tau = h\tau'$ con $h = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$, e il calcolo dell'@eq:ell-modular-action dà $\operatorname{Im} \tau = (ad - bc) \operatorname{Im} \tau' / |c\tau' + d|^2$. Entrambe le parti immaginarie sono positive, quindi $ad - bc = 1$, e $\tau' = h^{-1} \tau$.
:::

## Il dominio fondamentale

Il risultato successivo sceglie un rappresentante per ogni classe di reticoli simili, tranne che per i punti del bordo.

::: proposition prop:ell-fundamental-domain (Dominio fondamentale)
Sia $F = \{ \tau \in \mathbb{H} : |\operatorname{Re} \tau| \le \frac12, \ |\tau| \ge 1 \}$. Ogni $\tau \in \mathbb{H}$ è equivalente per $\mathrm{SL}_2(\mathbb{Z})$ a un punto di $F$. Due punti distinti di $F$ sono equivalenti solo se appartengono al bordo di $F$, e allora sono legati da $T^{\pm 1}$ o da $S$.
:::

::: proof
Dimostriamo la prima affermazione, con $g$ nel sottogruppo $G$ generato da $S$ e $T$. Fissiamo $\tau$. Per ogni $y > 0$ solo un numero finito di coppie di interi $(c, d)$ soddisfa $|c\tau + d| \le y$, poiché $\Lambda_\tau$ ha un numero finito di punti in ogni disco. Per l'@eq:ell-modular-action, i valori $\operatorname{Im}(g\tau) \ge \operatorname{Im}\tau$ per $g \in G$ vengono da un numero finito di coppie $(c, d)$, quindi formano un insieme finito. Esiste quindi $g \in G$ per cui $\operatorname{Im}(g\tau)$ è massimo. Una potenza di $T$ non cambia la parte immaginaria, quindi possiamo prendere $\tau' = g\tau$ con $|\operatorname{Re}\tau'| \le \frac12$. Se $|\tau'| < 1$, allora $\operatorname{Im}(S\tau') = \operatorname{Im}\tau' / |\tau'|^2 > \operatorname{Im}\tau'$, e questo contraddice la scelta di $g$. Quindi $\tau' \in F$.

La dimostrazione della seconda affermazione confronta $\operatorname{Im}(g\tau)$ e $\operatorname{Im}\tau$ per $\tau$ e $g\tau$ in $F$, ed esamina i pochi valori possibili di $c$ [@serre1973, Capitolo VII].
:::

::: lean prop:ell-fundamental-domain
:::

La @fig:ell-fundamental-domain mostra $F$ e tre sue immagini. Le immagini di $F$ mediante tutto il gruppo ricoprono $\mathbb{H}$ senza sovrapposizioni, a meno dei bordi. Una conseguenza della dimostrazione della seconda affermazione è che $S$ e $T$ generano $\mathrm{SL}_2(\mathbb{Z})$ a meno del segno $\pm I$.

::: figure fig:ell-fundamental-domain {fig=n5-ell-fundamental-domain width=0.75}
Il dominio fondamentale $F$ del gruppo modulare, con le sue immagini $T(F) = F + 1$ e $T^{-1}(F) = F - 1$ e l'immagine $S(F)$ all'interno della circonferenza unitaria. I punti segnati sono $i$, che $S$ fissa, e $\rho = e^{2\pi i/3}$, che $ST$ fissa.
:::

## L'invariante j

Una funzione dei reticoli che non cambia con la scala è una funzione su $\mathbb{H}$ invariante per il gruppo modulare. Per l'@eq:ell-scaling il quoziente $g_2^3 / (g_2^3 - 27 g_3^2)$ è una funzione di questo tipo, poiché numeratore e denominatore vengono moltiplicati per $c^{-12}$.

::: definition def:ell-j-invariant (L'invariante j)
L'**invariante j** di un reticolo $\Lambda$ è
$$ j(\Lambda) = 1728 \, \frac{g_2^3}{g_2^3 - 27 g_3^2} , $$ {#eq:ell-j}
e scriviamo $j(\tau) = j(\Lambda_\tau)$ per $\tau \in \mathbb{H}$.
:::

::: lean def:ell-j-invariant
:::

Il denominatore non è $0$ per la @prop:ell-distinct-roots. Quindi $j(c\Lambda) = j(\Lambda)$, e $j(g\tau) = j(\tau)$ per $g \in \mathrm{SL}_2(\mathbb{Z})$ per la @prop:ell-similar-lattices. La funzione $j$ è olomorfa su $\mathbb{H}$. Le serie $G_k(\tau) = \sum (m + n\tau)^{-k}$ convergono uniformemente su ogni compatto in $\mathbb{H}$, perché qui l'altezza di $\Lambda_\tau$ (@eq:ell-height) resta maggiore di una costante positiva. Per il @thm:cif-weierstrass le somme sono olomorfe.

Due valori seguono dalla simmetria. Il reticolo quadrato soddisfa $i \Lambda_i = \Lambda_i$, quindi $G_6(i) = i^{-6} G_6(i) = -G_6(i)$, e $g_3 = 0$. Quindi $j(i) = 1728$. Per $\rho = e^{2\pi i/3}$, $\rho \Lambda_\rho = \Lambda_\rho$, quindi $G_4(\rho) = \rho^{-4} G_4(\rho)$ con $\rho^{-4} = \rho^2 \ne 1$, e $g_2 = 0$. Quindi $j(\rho) = 0$.

::: theorem thm:ell-uniformization (Ogni curva ellittica viene da un reticolo) {lean="none: the surjectivity of the modular function j is not in Mathlib; the proof is long"}
La funzione $j$ manda $\mathbb{H}$ su $\mathbb{C}$, e $j(\tau) = j(\tau')$ esattamente quando $\tau' = g\tau$ per qualche $g \in \mathrm{SL}_2(\mathbb{Z})$. Per ogni $g_2, g_3 \in \mathbb{C}$ con $g_2^3 - 27 g_3^2 \ne 0$ esiste un reticolo con invarianti $g_2$ e $g_3$.
:::

Non dimostriamo che $j$ è suriettiva e ha le fibre indicate. La dimostrazione conta gli zeri di $j - w$ in $F$ con il principio dell'argomento, lungo il bordo di $F$ tagliato a un'altezza grande [@serre1973, Capitolo VII]. L'ultima affermazione segue dalla prima. Prendi $\tau$ con $j(\tau) = 1728 g_2^3 / (g_2^3 - 27 g_3^2)$. Se $g_2 \ne 0$ e $g_3 \ne 0$, scegli $c$ tale che $g_2(c\Lambda_\tau) = g_2$ per l'@eq:ell-scaling. L'uguaglianza dei $j$ dà allora $g_3(c\Lambda_\tau)^2 = g_3^2$, e sostituire $c$ con $ic$ cambia il segno di $g_3$ ma non di $g_2$. I casi $g_2 = 0$ o $g_3 = 0$ sono analoghi.

Perciò le curve ellittiche su $\mathbb{C}$ della @def:ell-elliptic-curve sono esattamente i tori $\mathbb{C}/\Lambda$, e due di esse sono isomorfe esattamente quando i loro invarianti $j$ coincidono.

::: check chk:ell-modular
(a) Trova un punto di $F$ equivalente a $\tau = \frac{1 + i}{2}$, e calcola $j(\frac{1 + i}{2})$. (b) Dimostra che $\Lambda_{\tau + 1} = \Lambda_\tau$ senza usare la @prop:ell-similar-lattices. (c) Quale punto di $F$ è equivalente a $\tau = 5 + 3i$?
:::
