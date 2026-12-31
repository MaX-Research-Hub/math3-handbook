---
title: Quattro varietà
source: content/G9-differential-topology/06-morse-theory/07-mrse-examples.md
source_hash: "bda5c6b9"
translator: agent
reviewed_by: ""
---

Una funzione con una formula breve può dare l'omologia di una varietà di dimensione elevata. Calcoliamo con funzioni quadratiche sugli spazi proiettivi, con una traccia su $SO(3)$ e con un'altezza su fibrati in sfere.

## Spazi proiettivi

::: example ex:mrse-cpn (Spazio proiettivo complesso)
Su $\mathbb{C}P^n$ usa i rappresentanti $z = (z_0, \dots, z_n)$ con $\sum |z_j|^2 = 1$. La funzione
$$ f([z]) = \sum_{j=0}^{n} j \, |z_j|^2 $$ {#eq:mrse-cpn}
non dipende dal rappresentante. Dove $z_k \neq 0$ possiamo scegliere il rappresentante con $z_k > 0$. Allora le $z_j$ con $j \neq k$ costituiscono $n$ coordinate complesse sull'insieme aperto $z_k \neq 0$, con valori nella palla unitaria aperta. Da $|z_k|^2 = 1 - \sum_{j \neq k} |z_j|^2$ si ottiene
$$ f = k + \sum_{j \neq k} (j - k) \, |z_j|^2 . $$ {#eq:mrse-cpn-chart}
In questa carta l'unico punto critico è l'origine, cioè il punto $p_k$ con $z_k = 1$. È non degeneri e le $k$ coordinate con $j < k$ danno $2k$ direzioni negative. Le carte coprono $\mathbb{C}P^n$. Quindi $f$ è una funzione di Morse con $n + 1$ punti critici di indici $0, 2, \dots, 2n$. Per il @cor:mrse-lacunary
$$ H_{2k}(\mathbb{C}P^n; \mathbb{Z}) \cong \mathbb{Z} \quad \text{per } 0 \leq k \leq n , $$
e tutta l'altra omologia è $0$. Questo è coerente con la @prop:cell-cpn, ma qui non abbiamo esaminato alcuna applicazione di attaccamento. La @fig:mrse-cp2 mostra il caso $n = 2$.
:::

::: figure fig:mrse-cp2 {fig=g9-mrse-cp2 width=0.62}
L'immagine di $\mathbb{C}P^2$ con $(|z_0|^2, |z_1|^2, |z_2|^2)$ è un triangolo, e $f = |z_1|^2 + 2|z_2|^2$ è una funzione affine su di esso. Le linee tratteggiate sono i suoi livelli. L'indice in un vertice è il doppio del numero di lati che scendono da esso.
:::

::: example ex:mrse-rpn (Spazio proiettivo reale)
Le stesse formule con $x_j$ reali al posto di $z_j$ danno una funzione di Morse su $\mathbb{R}P^n$. Ora le coordinate con $j < k$ danno $k$ direzioni negative. Quindi c'è un punto critico per ogni indice $0, 1, \dots, n$, e il principio delle lacune non dice niente. Tutti i $c_k$ valgono $1$.

Prendi $n = 2$. Su $\mathbb{Z}/2$ i numeri di Betti di $\mathbb{R}P^2$ sono $1, 1, 1$ (@prop:coh-rp2), quindi $f$ è perfetta. Su $\mathbb{Q}$ sono $1, 0, 0$ per la @prop:cell-rpn, e
$$ (1 + t + t^2) - 1 = (1 + t) \, t . $$
Quindi il bordo della $2$-cella è $0$ modulo $2$ ma non $0$ su $\mathbb{Q}$: percorre due volte la $1$-cella. Nessuna funzione di Morse su $\mathbb{R}P^2$ è perfetta su $\mathbb{Q}$, poiché ognuna ha almeno tre punti critici.
:::

In tutti e due gli esempi possiamo sostituire i coefficienti $0, 1, \dots, n$ con qualsiasi numeri reali distinti $a_0, \dots, a_n$. Allora l'indice di $p_k$ è il numero di $j$ con $a_j < a_k$, moltiplicato per due nel caso complesso.

## Il gruppo delle rotazioni

::: example ex:mrse-so3 (Una traccia su SO(3))
Sia $D = \operatorname{diag}(1, 2, 3)$ con gli elementi $d_1, d_2, d_3$, e sia $f(X) = \operatorname{tr}(DX)$ su $SO(3)$. Per una matrice antisimmetrica $A$ la curva $X\exp(tA)$ scorre in $SO(3)$, e ogni vettore tangente in $X$ è la velocità $XA$ di una tale curva.

*Punti critici.* La derivata $\operatorname{tr}(DXA)$ è $0$ per ogni $A$ antisimmetrica esattamente quando $S = DX$ è simmetrica. Allora $S^2 = SS^T = DXX^TD = D^2$. Quindi $S$ commuta con $D^2 = \operatorname{diag}(1, 4, 9)$, e perciò $S$ è diagonale. Quindi $X = D^{-1}S = \operatorname{diag}(e_1, e_2, e_3)$ con $e_i = \pm 1$ e $e_1e_2e_3 = 1$. Ci sono quattro matrici di questo tipo.

*Indici.* In una $X$ di questo tipo abbiamo, per l'@eq:mrse-second-derivative applicato alla curva $X\exp(tA)$ con $A = (a_{ij})$,
$$ \operatorname{Hess}_X f(XA, XA) = \operatorname{tr}(DXA^2) = -\sum_{i < j} (d_ie_i + d_je_j) \, a_{ij}^2 . $$ {#eq:mrse-so3}
Per $i < j$ il segno di $d_ie_i + d_je_j$ è $e_j$, poiché $d_j > d_i$. Quindi l'indice è il numero di coppie $i < j$ con $e_j = 1$.

| $(e_1, e_2, e_3)$ | $(1, -1, -1)$ | $(-1, 1, -1)$ | $(-1, -1, 1)$ | $(1, 1, 1)$ |
| --- | --- | --- | --- | --- |
| Valore | $-4$ | $-2$ | $0$ | $6$ |
| Indice | $0$ | $1$ | $2$ | $3$ |

Quindi $SO(3)$ è omotopicamente equivalente a un complesso con una cella in ognuna delle dimensioni $0, 1, 2, 3$.

*La stessa funzione ancora.* Per il @thm:lgp-su2-so3 i quaternioni unitari $q = q_0 + q_1i + q_2j + q_3k$ hanno $SO(3)$ come immagine, e $q$ e $-q$ hanno la stessa immagine. Gli elementi diagonali della matrice di rotazione sono $q_0^2 + q_1^2 - q_2^2 - q_3^2$ e i due termini analoghi. Quindi
$$ f = 6q_0^2 - 4q_1^2 - 2q_2^2 + 0 \cdot q_3^2 . $$
Questa è la funzione dell'@ex:mrse-rpn su $\mathbb{R}P^3 = SO(3)$ con quattro coefficienti diversi. L'omologia nei gradi da $0$ a $3$ è $\mathbb{Z}$, $\mathbb{Z}/2$, $0$, $\mathbb{Z}$ per la @prop:cell-rpn.
:::

## Fibrati in sfere sulla 4-sfera

Siano $\mathbb{H}$ i quaternioni e $S^3 \subset \mathbb{H}$ i quaternioni unitari. Per interi $h$ e $j$ prendi due copie di $\mathbb{H} \times S^3$ e incollale per $u \neq 0$ con
$$ (u, v) \sim (u', v') = \left( \frac{u}{|u|^2} , \ \frac{u^h v u^j}{|u|^{h+j}} \right) . $$ {#eq:mrse-milnor-bundle}
Le prime coordinate danno $S^4$, due copie di $\mathbb{R}^4$ con il cambio di coordinate $u \mapsto u/|u|^2$. Quindi il risultato $M_{h,j}$ è un fibrato su $S^4$ con fibra $S^3$, una varietà chiusa di dimensione $7$. Il Capitolo 10 studia il caso $h + j = 1$.

::: example ex:mrse-s3-bundles (Il caso $h + j = 0$)
Ora $v' = u^hvu^{-h}$ ha la stessa parte reale di $v$. Quindi
$$ f = 2\operatorname{Re}(v) + \frac{1 - |u|^2}{1 + |u|^2} = 2\operatorname{Re}(v') - \frac{1 - |u'|^2}{1 + |u'|^2} $$ {#eq:mrse-bundle-function}
è una funzione liscia su $M_{h,-h}$. In ogni copia è una somma di una funzione di $u$ e una funzione di $v$. L'altezza $\operatorname{Re}(v)$ su $S^3$ ha i punti critici $-1$ di indice $0$ e $1$ di indice $3$. Il secondo termine ha in ogni copia l'origine come unico punto critico, un massimo non degenere nella prima copia e un minimo nella seconda. Quindi ci sono quattro punti critici.

| Punto | $u' = 0$, $v' = -1$ | $u = 0$, $v = -1$ | $u' = 0$, $v' = 1$ | $u = 0$, $v = 1$ |
| --- | --- | --- | --- | --- |
| Valore | $-3$ | $-1$ | $1$ | $3$ |
| Indice | $0$ | $4$ | $3$ | $7$ |

Gli indici $3$ e $4$ differiscono di $1$, quindi dobbiamo determinare l'applicazione di bordo $\partial_4 \colon \mathbb{Z} \to \mathbb{Z}$. Il punto di indice $4$ ha il valore inferiore. Quindi la sua cella viene attaccata quando è presente solo la $0$-cella, e $\partial_4 = 0$. Il fibrato dà una seconda dimostrazione. I punti con $v = 1$ e $v' = 1$ formano una copia di $S^4$, una sezione del fibrato. Quindi la proiezione $M_{h,-h} \to S^4$ ha un inverso destro, e $H_4(M_{h,-h}) \to H_4(S^4) = \mathbb{Z}$ è suriettiva. Quindi $\partial_4$ non è iniettiva, quindi è $0$. Ne segue che $H_k(M_{h,-h}; \mathbb{Z})$ è $\mathbb{Z}$ per $k = 0, 3, 4, 7$ e $0$ per tutti gli altri $k$, gli stessi gruppi che per $S^3 \times S^4$. La funzione è perfetta su ogni campo.
:::

Per $h + j \neq 0$ le parti reali di $v$ e $v'$ sono diverse, e l'@eq:mrse-bundle-function non ha significato. La Sezione 10.3 presenta un'altra funzione per $h + j = 1$, con soli due punti critici. Per il @thm:mrse-reeb quelle varietà sono omeomorfe a $S^7$, e la Sezione 10.4 mostra che alcune di esse non sono diffeomorfe ad essa.

## Una varietà di dimensione infinita

L'oggetto di Morse non era l'altezza su una superficie. Studiò i cammini tra due punti $p$ e $q$ di una varietà riemanniana completa $M$, con l'integrale di $|\gamma'(t)|^2$ come funzione. I suoi punti critici sono le geodetiche da $p$ a $q$. L'indice di una geodetica è finito. È il numero dei punti interni coniugati a $p$ lungo di essa, contati con la loro moltiplicità. Sia $q$ un punto che non è coniugato a $p$ lungo alcuna geodetica. Allora lo spazio dei cammini ha il tipo di omotopia di un complesso CW con una cella di dimensione $\lambda$ per ogni geodetica di indice $\lambda$ [@milnor1963, Parte III]. Enunciamo questo fatto senza dimostrazione, e non lo usiamo.

Bott applicò la teoria ai cammini nel gruppo $SU(2m)$ da $I$ a $-I$. Le geodetiche più brevi formano uno spazio di Grassmann, e tutte le altre geodetiche hanno un indice grande. Il risultato è un teorema di periodicità per i gruppi unitari: per $n$ abbastanza grande rispetto a $i$ il gruppo $\pi_i(U(n))$ dipende solo dalla parità di $i$. È $0$ per $i$ pari e $\mathbb{Z}$ per $i$ dispari [@bott1959]. Non diamo la dimostrazione.

::: check chk:mrse-examples
1. Quali sono gli indici dei tre punti critici di $5|z_0|^2 - |z_1|^2 + 2|z_2|^2$ su $\mathbb{C}P^2$?
2. Trova i punti critici di $\operatorname{tr} X$ su $SO(3)$. È una funzione di Morse?
3. Calcola $\chi(M_{h,-h})$ dalla tabella degli indici. Quale teorema del Capitolo 4 dà lo stesso numero per ogni varietà chiusa di dimensione $7$?
:::
