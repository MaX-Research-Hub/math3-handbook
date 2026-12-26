---
title: Soluzioni
source: content/A9-lie-algebras/06-root-space-decomposition/solutions.md
source_hash: "ea06ba85"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rtsp-opening
1. $h_1 - h_2 = 3$ e $h_1 - h_3 = 3$. Gli altri hanno valori $0, 0, -3, -3$. Quindi le due funzioni sono $\varepsilon_1 - \varepsilon_2$ e $\varepsilon_1 - \varepsilon_3$.
2. $[E_{13}, E_{32}] = E_{12}$, e $(\varepsilon_1 - \varepsilon_3) + (\varepsilon_3 - \varepsilon_2) = \varepsilon_1 - \varepsilon_2$. $[E_{13}, E_{21}] = -E_{23}$, e $(\varepsilon_1 - \varepsilon_3) + (\varepsilon_2 - \varepsilon_1) = \varepsilon_2 - \varepsilon_3$.
3. Ce ne sono $n(n - 1)$. Con $\dim H = n - 1$ la somma è $(n - 1)(n + 1) = n^2 - 1$.
:::

::: answer chk:rtsp-toral
1. Sì. La matrice ha i tre autovalori distinti $1, -1, 0$, quindi è diagonalizzabile. Se $g$ la diagonalizza, allora $\operatorname{ad}$ di essa è diagonale nelle unità matriciali coniugate. Quindi tutti i suoi multipli sono elementi semisemplici.
2. Sì. La matrice è triangolare superiore con diagonale $-1, 0, 1$. Ha tre autovalori distinti e vale il ragionamento del punto 1.
3. Sì. Per $x_i \in T_i$ l'operatore $\operatorname{ad}(x_1 + x_2)$ è $\operatorname{ad} x_1$ su $L_1$ e $\operatorname{ad} x_2$ su $L_2$. Entrambi sono diagonalizzabili, quindi $x_1 + x_2$ è semisemplice.
:::

::: answer chk:rtsp-weights (Risposta)
1. I prodotti $e_ie_j$ con $i \leq j$ sono autovettori di peso $\varepsilon_i + \varepsilon_j$. Quindi i pesi sono $2\varepsilon_i$ e $\varepsilon_i + \varepsilon_j$ per $i < j$, tutti con molteplicità $1$.
2. $H^* = 0$, quindi l'unico peso è $0$, con $V_0 = V$ e $L_0 = L$.
3. Gli autovalori $z_i - z_j$ sono $0$ per le posizioni nel blocco $2 \times 2$, $3$ per $E_{13}, E_{23}$ e $-3$ per $E_{31}, E_{32}$. Il peso $0$ ha molteplicità $2 + 2 = 4$, da $E_{12}, E_{21}$ e dalle due dimensioni delle matrici diagonali. I pesi con valori $\pm3$ in $z$ hanno ciascuno molteplicità $2$, e $4 + 2 + 2 = 8$.
:::

::: answer chk:rtsp-cartan
1. Il Passo 2 non vale: $C$ ha dimensione $4$ e contiene $\operatorname{diag}(1, -1, 0)$, che è semisemplice e non appartiene a $H$. I Passi 1 e 3 valgono per ogni $H$ torale. Il Passo 4 si fonda sul Passo 2 e qui $C$ contiene una copia di $\mathfrak{sl}_2$ e non è nilpotente. I Passi 5 e 6 si fondano sul Passo 4.
2. $\mathbb{C}x$ è abeliano. Per $u = ax + by$, $[u, x] = -by$ sta in $\mathbb{C}x$ solo se $b = 0$. Quindi $N_L(\mathbb{C}x) = \mathbb{C}x$ ed è una sottoalgebra di Cartan. $\mathbb{C}y$ è un ideale, quindi il suo normalizzatore è $L$, e non è una sottoalgebra di Cartan.
3. $t_\alpha = \tfrac16\operatorname{diag}(0, 1, -1)$, poiché $6\operatorname{tr}(t_\alpha h) = h_2 - h_3$. Quindi $\alpha(t_\alpha) = \tfrac16 + \tfrac16 = \tfrac13$.
:::

::: answer chk:rtsp-decomposition
1. $\kappa(x, x) = 0$, poiché $\alpha + \alpha = 2\alpha \neq 0$. $\kappa$ non è $0$ sulla somma, poiché per $x \neq 0$ in $L_\alpha$ esiste $y \in L_{-\alpha}$ con $\kappa(x, y) \neq 0$.
2. Le parti sono $\operatorname{diag}(1, 1, -2) \in H$, $E_{12} \in L_{\varepsilon_1 - \varepsilon_2}$ e $2E_{21} \in L_{\varepsilon_2 - \varepsilon_1}$. Solo parti opposte si accoppiano: $\kappa(x, x) = 6(1 + 1 + 4) + 2 \cdot 6 \cdot 2\operatorname{tr}(E_{12}E_{21}) = 36 + 24 = 60$.
3. La somma è $12$. Con $\alpha$ anche $-\alpha$ è un peso del modulo aggiunto, poiché $\dim L_{-\alpha} = \dim L_\alpha$, e $-\alpha \neq \alpha$. Quindi le radici vengono a coppie.
:::

::: answer chk:rtsp-sl2
1. No. Poiché $\dim L_{-\alpha} = 1$, $f_\alpha$ è un multiplo di un vettore, e $[e_\alpha, f_\alpha] = h_\alpha$ fissa il fattore.
2. $\kappa(h_\alpha, h_\alpha) = 4\kappa(t_\alpha, t_\alpha)/\kappa(t_\alpha, t_\alpha)^2 = 4/\kappa(t_\alpha, t_\alpha)$. In $\mathfrak{sl}_3$ questo dà $4/\tfrac13 = 12$, e $6\operatorname{tr}\operatorname{diag}(1, 1, 0) = 12$.
3. $H^*$ ha dimensione $1$, quindi tutte le radici sono multipli di un'unica radice $\alpha$. Per il @thm:rtsp-dim-one, $\Phi = \{\alpha, -\alpha\}$ ed entrambi gli spazi delle radici hanno dimensione $1$. C'è una radice, poiché $\Phi$ genera $H^*$. Dunque $\dim L = 1 + 2 = 3$.
:::

::: answer chk:rtsp-strings
1. $m = r + q = 3$, quindi è $V(3)$. I valori sono $-3, -1, 1, 3$ e $\beta(h_\alpha) = r - q = 1$.
2. $r - q < 0$, quindi $q > r \geq 0$ e $q \geq 1$. Quindi $\beta + \alpha$ è nella stringa.
3. $\alpha_1 - \alpha_2$ non è nell'elenco, $\alpha_1 + \alpha_2$ sì e $\alpha_1 + 2\alpha_2$ no. Quindi la stringa è $\alpha_1, \alpha_1 + \alpha_2$, con $r = 0$ e $q = 1$, e $\alpha_1(h_{\alpha_2}) = -1$.
:::

::: answer chk:rtsp-euclidean
1. $h_\beta = \operatorname{diag}(1, 0, -1)$, quindi $\langle\alpha, \beta\rangle = \alpha(h_\beta) = 1$. $h_\alpha = \operatorname{diag}(1, -1, 0)$, quindi $\langle\beta, \alpha\rangle = 1$. Con $(\alpha, \alpha) = (\beta, \beta) = \tfrac13$ si ottiene $(\alpha, \beta) = \tfrac16$ e $\cos\theta = \tfrac12$, quindi l'angolo è di $60$ gradi.
2. $\Phi = \{\alpha, -\alpha\}$ e la somma dei quadrati è $4 + 4 = 8$. Quindi $1/(\alpha, \alpha) = 2$ e $(\alpha, \alpha) = \tfrac12$.
3. Entrambi i numeri sono $(\alpha, \beta)$ moltiplicato per un numero diverso da $0$, quindi ciascuno è $0$ esattamente quando $(\alpha, \beta) = 0$.
:::

::: answer chk:rtsp-classical
1. Per $\mathfrak{so}_6$, $n = 3$ e $2n(n - 1) = 12$. Per $\mathfrak{sl}_4$ ci sono $4 \cdot 3 = 12$. In entrambi i casi $\dim H = 3$. Entrambe le algebre hanno dimensione $15$.
2. Sia $\beta = \varepsilon_1 - \varepsilon_2$ e $\alpha = 2\varepsilon_2$. Allora $\beta + \alpha = \varepsilon_1 + \varepsilon_2$ è una radice, mentre $\beta + 2\alpha$ e $\beta - \alpha = \varepsilon_1 - 3\varepsilon_2$ non lo sono. Quindi $r = 0$, $q = 1$ e $r - q = -1$. La coradice è $a_2$, e $\beta(a_2) = -1$.
3. Con $1' = 3$ e $2' = 4$ si hanno $x = E_{14} - E_{23}$ e $y = E_{12} - E_{43}$. In $xy$ i prodotti sono $E_{14}E_{43} = E_{13}$ con segno $-1$, e gli altri sono $0$, quindi $xy = -E_{13}$. In $yx$ l'unico prodotto non nullo è $E_{12}E_{23}$ con segno $-1$, quindi $yx = -E_{13}$. Dunque $[x, y] = 0$.
:::

## Esercizi

::: solution exr:rtsp-sl3-roots
Abbiamo $\varepsilon_1 - \varepsilon_3 = \alpha_1 + \alpha_2$. I valori seguono da $h_1 - h_2 = 4$ e $h_2 - h_3 = 1$.

| Radice | Combinazione | Vettore radice | Valore |
| --- | --- | --- | --- |
| $\varepsilon_1 - \varepsilon_2$ | $\alpha_1$ | $E_{12}$ | $4$ |
| $\varepsilon_2 - \varepsilon_3$ | $\alpha_2$ | $E_{23}$ | $1$ |
| $\varepsilon_1 - \varepsilon_3$ | $\alpha_1 + \alpha_2$ | $E_{13}$ | $5$ |
| $\varepsilon_2 - \varepsilon_1$ | $-\alpha_1$ | $E_{21}$ | $-4$ |
| $\varepsilon_3 - \varepsilon_2$ | $-\alpha_2$ | $E_{32}$ | $-1$ |
| $\varepsilon_3 - \varepsilon_1$ | $-\alpha_1 - \alpha_2$ | $E_{31}$ | $-5$ |
:::

::: solution exr:rtsp-toral-sl2
1. La sottoalgebra $0$ ètorale. Se $x \neq 0$ è semisemplice, tutti i suoi multipli sono semisemplici e commutano, quindi $\mathbb{C}x$ ètorale. Ora sia $T$torale. È abeliana, quindi per $x \neq 0$ in $T$ tutto $T$ sta nello spazio degli elementi che commutano con $x$. Per l'@ex:rtsp-toral-sl2 questo spazio è $\mathbb{C}x$. Dunque $T = \mathbb{C}x$ e $x$ è semisemplice.
2. Per l'@ex:ssla-sl2-types un elemento diverso da $0$ è semisemplice esattamente quando il suo determinante non è $0$. Per $e + h = \begin{bmatrix} 1 & 1 \\ 0 & -1 \end{bmatrix}$ è $-1$, e per $e - f = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$ è $1$. Quindi queste due rette sonotorali. Per $h + e - f = \begin{bmatrix} 1 & 1 \\ -1 & -1 \end{bmatrix}$ è $-1 + 1 = 0$, quindi questa retta non ètorale.
:::

::: solution exr:rtsp-a2-strings
Le quattro radici sono $\pm\alpha_1$ e $\pm(\alpha_1 + \alpha_2)$.

- $\alpha = \alpha_1$: $\alpha_2 + \alpha_1$ è una radice, $\alpha_2 + 2\alpha_1$ e $\alpha_2 - \alpha_1$ non lo sono. La stringa è $\alpha_2, \alpha_2 + \alpha_1$, con $r = 0$, $q = 1$. Con $h_\alpha = \operatorname{diag}(1, -1, 0)$, $\alpha_2(h_\alpha) = -1$.
- $\alpha = -\alpha_1$: le stesse due radici, con $r = 1$, $q = 0$ e $\alpha_2(h_\alpha) = 1$.
- $\alpha = \alpha_1 + \alpha_2$: $\alpha_2 - \alpha = -\alpha_1$ è una radice, $\alpha_2 - 2\alpha$ e $\alpha_2 + \alpha$ non lo sono. La stringa è $-\alpha_1, \alpha_2$, con $r = 1$, $q = 0$. Con $h_\alpha = \operatorname{diag}(1, 0, -1)$, $\alpha_2(h_\alpha) = 0 + 1 = 1$.
- $\alpha = -\alpha_1 - \alpha_2$: le stesse due radici, con $r = 0$, $q = 1$ e $\alpha_2(h_\alpha) = -1$.

In tutti e quattro i casi $r - q = \alpha_2(h_\alpha)$.
:::

::: solution exr:rtsp-tensor-dual
Sia $e_1^*, e_2^*, e_3^*$ la base duale. Sul modulo duale $(he_j^*)(v) = -e_j^*(hv)$, quindi $e_j^*$ ha peso $-\varepsilon_j$. Dunque $e_i \otimes e_j^*$ ha peso $\varepsilon_i - \varepsilon_j$. I pesi sono le sei funzioni $\varepsilon_i - \varepsilon_j$ con $i \neq j$, con molteplicità $1$, e $0$ con molteplicità $3$, da $e_1 \otimes e_1^*$, $e_2 \otimes e_2^*$, $e_3 \otimes e_3^*$. La somma è $6 + 3 = 9$.

Il modulo aggiunto ha gli stessi sei pesi con molteplicità $1$, e $0$ con molteplicità $\dim H = 2$. La differenza è un peso $0$. Deriva dalle matrici scalari: $\mathbb{C}^3 \otimes (\mathbb{C}^3)^* \cong \mathfrak{gl}_3 = \mathfrak{sl}_3 \oplus \mathbb{C}I$.
:::

::: solution exr:rtsp-toral-abelian
Sia $T$torale. Come nella prima dimostrazione, $\operatorname{ad} x$ è diagonalizzabile su $T$ per $x \in T$. Se non è $0$ su $T$, allora esistono $y \neq 0$ in $T$ e $a \neq 0$ tali che $[x, y] = ay$.

Lo spazio $K = \mathbb{C}\operatorname{ad} x + \mathbb{C}\operatorname{ad} y$ è una sottoalgebra di $\mathfrak{gl}(L)$, poiché $[\operatorname{ad} x, \operatorname{ad} y] = a\operatorname{ad} y$. La sua algebra derivata è $\mathbb{C}\operatorname{ad} y$, che è abeliana. Quindi $K$ è risolubile. Per il @cor:nsol-triangular esiste una base di $L$ in cui $\operatorname{ad} x$ e $\operatorname{ad} y$ sono triangolari superiori. Allora $a\operatorname{ad} y$, come commutatore di matrici triangolari superiori, ha diagonale $0$. Quindi $\operatorname{ad} y$ è nilpotente. È anche diagonalizzabile, poiché $y \in T$. Quindi $\operatorname{ad} y = 0$ e $ay = [x, y] = -(\operatorname{ad} y)(x) = 0$. Questo contraddice $a \neq 0$ e $y \neq 0$.
:::

::: solution exr:rtsp-additive
Sia $\varphi : L \otimes V \to V$ l'applicazione lineare definita da $\varphi(x \otimes v) = xv$. Per $y \in L$,
$$ \varphi(y(x \otimes v)) = \varphi([y, x] \otimes v + x \otimes yv) = [y, x]v + x(yv) = y(xv) = y\varphi(x \otimes v) . $$
Quindi $\varphi$ è un omomorfismo di moduli. Sia $x \in L_\alpha$, $v \in V_\mu$ e $h \in H$. Allora $h(x \otimes v) = \alpha(h)x \otimes v + x \otimes \mu(h)v = (\alpha + \mu)(h)\,x \otimes v$. Un omomorfismo di moduli manda lo spazio di peso di $\alpha + \mu$ nello spazio di peso di $\alpha + \mu$, poiché $h\varphi(u) = \varphi(hu)$. Quindi $xv = \varphi(x \otimes v) \in V_{\mu + \alpha}$.
:::

::: solution exr:rtsp-orthogonality
Sia $x \in L_\alpha$ e $y \in L_\beta$ con $\alpha + \beta \neq 0$. Per la @prop:rtsp-additive, $\operatorname{ad} y$ manda $L_\gamma$ in $L_{\gamma + \beta}$, e $\operatorname{ad} x \operatorname{ad} y$ manda $L_\gamma$ in $L_{\gamma + \alpha + \beta}$, per ogni peso $\gamma$. Prendiamo una base di $L$ formata da basi dei suoi spazi di peso. L'immagine di un vettore di base di $L_\gamma$ sta in uno spazio di peso diverso, oppure è $0$, quindi il suo coefficiente nell'immagine è $0$. Così tutti gli elementi diagonali della matrice di $\operatorname{ad} x \operatorname{ad} y$ sono $0$, e $\kappa(x, y) = 0$.
:::

::: solution exr:rtsp-sp4
Per l'@ex:lalg-block-shapes gli elementi di $\mathfrak{sp}_4$ sono $\begin{bmatrix} A & B \\ C & -A^T \end{bmatrix}$ con $B$ e $C$ simmetriche. Quindi
$$ x = \begin{bmatrix} a & c & p & q \\ d & b & q & r \\ u & v & -a & -d \\ v & w & -c & -b \end{bmatrix} . $$
Ci sono dieci parametri. $H$ è determinato da $a$ e $b$, cioè $h = \operatorname{diag}(a, b, -a, -b)$ con $\varepsilon_1(h) = a$ e $\varepsilon_2(h) = b$. Il posto $(i, j)$ viene moltiplicato per la differenza delle componenti $i$ e $j$ di $h$.

| Parametro | Matrice | Radice |
| --- | --- | --- |
| $c$ | $E_{12} - E_{43}$ | $\varepsilon_1 - \varepsilon_2$ |
| $d$ | $E_{21} - E_{34}$ | $\varepsilon_2 - \varepsilon_1$ |
| $p$ | $E_{13}$ | $2\varepsilon_1$ |
| $q$ | $E_{14} + E_{23}$ | $\varepsilon_1 + \varepsilon_2$ |
| $r$ | $E_{24}$ | $2\varepsilon_2$ |
| $u$ | $E_{31}$ | $-2\varepsilon_1$ |
| $v$ | $E_{32} + E_{41}$ | $-\varepsilon_1 - \varepsilon_2$ |
| $w$ | $E_{42}$ | $-2\varepsilon_2$ |

In ogni riga con due posizioni entrambe le differenze coincidono. Per $q$ esse sono $a - (-b)$ in $(1, 4)$ e $b - (-a)$ in $(2, 3)$. Ogni $\operatorname{ad} h$ è diagonale nella base della tabella e in una base di $H$, quindi $H$ è torale. Le otto funzioni sono diverse tra loro e diverse da $0$, quindi gli elementi che commutano con $H$ sono quelli con solo $a$ e $b$. Dunque $H$ è torale massimale e ogni spazio della radice è la retta generata dalla matrice della sua riga.
:::

::: solution exr:rtsp-sln-length
Sia $\alpha = \varepsilon_i - \varepsilon_j$, con $h_\alpha = E_{ii} - E_{jj}$. Per $\gamma = \varepsilon_k - \varepsilon_l$ il numero $\gamma(h_\alpha)$ è l'elemento di $h_\alpha$ in posizione $k$ meno l'elemento in posizione $l$.

- Vale $2$ solo per $\gamma = \alpha$, e $-2$ solo per $\gamma = -\alpha$.
- Vale $1$ per $k = i$ e $l \neq i, j$, e per $l = j$ e $k \neq i, j$. Sono $2(n - 2)$ radici. Allo stesso modo vale $-1$ per $2(n - 2)$ radici.
- Vale $0$ quando $k$ e $l$ sono entrambi diversi da $i$ e $j$. Sono $(n - 2)(n - 3)$ radici.

Il totale è $2 + 4(n - 2) + (n - 2)(n - 3) = n^2 - n$, come deve essere. La somma dei quadrati è $2 \cdot 4 + 4(n - 2) = 4n$. Quindi $1/(\alpha, \alpha) = \tfrac14 \cdot 4n = n$.
:::

::: solution exr:rtsp-direct-sum
Per $x_i \in L_i$ l'operatore $\operatorname{ad}(x_1 + x_2)$ agisce su $L_1$ come $\operatorname{ad} x_1$ e su $L_2$ come $\operatorname{ad} x_2$. Quindi per $h_i \in H_i$ l'elemento $h_1 + h_2$ è semisemplice e $H$ è torale. Se $x_1 + x_2$ commuta con $H$, allora $x_i$ commuta con $H_i$, quindi $x_i \in C_{L_i}(H_i) = H_i$ per il @thm:rtsp-centralizer. Così $C_L(H) = H$. Una sottoalgebra torale più grande sarebbe abeliana e starebbe in $C_L(H)$, quindi $H$ è massimale.

Per $\alpha \in \Phi_1$ sia $\tilde\alpha \in H^*$ la funzione $h_1 + h_2 \mapsto \alpha(h_1)$, e definiamo $\tilde\beta$ per $\beta \in \Phi_2$ nello stesso modo. Per $x \in (L_1)_\alpha$, $[h_1 + h_2, x] = \alpha(h_1)x$. Quindi questi spazi delle radici appartengono ai pesi $\tilde\alpha$, e $L$ è la somma di $H$ e degli spazi per tutti i $\tilde\alpha$ e $\tilde\beta$. Quindi le radici di $L$ sono le funzioni $\tilde\alpha$ e $\tilde\beta$.

La forma di Killing di $L$ è $0$ tra $L_1$ e $L_2$, poiché $\operatorname{ad} x_1 \operatorname{ad} x_2 = 0$ su $L$. Su $L_1$ è la forma di Killing di $L_1$ (@prop:kill-ideal-restriction). Quindi per $\alpha \in \Phi_1$ l'elemento $t_{\tilde\alpha}$ è $t_\alpha \in H_1$: ha i valori giusti su $H_1$ e dà $0$ su $H_2$. Perciò $(\tilde\beta, \tilde\alpha) = \tilde\beta(t_{\tilde\alpha}) = 0$.
:::

::: solution exr:rtsp-compute
Il test `TestPrint` del pacchetto chiama `Roots` su `SP(2)` e `SO(5)` e stampa ogni radice tramite i suoi valori su $a_1$ e $a_2$, con la diagonale della coradice corrispondente. Esegui il comando `go test ./A9/roots -run TestPrint -v` nella cartella `examples`. L'uscita per una radice di ciascuna coppia è la seguente. Le radici opposte hanno le coradici opposte.

| Algebra | Valori su $a_1, a_2$ | Radice | Diagonale della coradice | In $a_1, a_2$ |
| --- | --- | --- | --- | --- |
| $\mathfrak{sp}_4$ | $2, 0$ | $2\varepsilon_1$ | $1, 0, -1, 0$ | $a_1$ |
| $\mathfrak{sp}_4$ | $0, 2$ | $2\varepsilon_2$ | $0, 1, 0, -1$ | $a_2$ |
| $\mathfrak{sp}_4$ | $1, 1$ | $\varepsilon_1 + \varepsilon_2$ | $1, 1, -1, -1$ | $a_1 + a_2$ |
| $\mathfrak{sp}_4$ | $1, -1$ | $\varepsilon_1 - \varepsilon_2$ | $1, -1, -1, 1$ | $a_1 - a_2$ |
| $\mathfrak{so}_5$ | $1, 0$ | $\varepsilon_1$ | $2, 0, -2, 0, 0$ | $2a_1$ |
| $\mathfrak{so}_5$ | $0, 1$ | $\varepsilon_2$ | $0, 2, 0, -2, 0$ | $2a_2$ |
| $\mathfrak{so}_5$ | $1, 1$ | $\varepsilon_1 + \varepsilon_2$ | $1, 1, -1, -1, 0$ | $a_1 + a_2$ |
| $\mathfrak{so}_5$ | $1, -1$ | $\varepsilon_1 - \varepsilon_2$ | $1, -1, -1, 1, 0$ | $a_1 - a_2$ |

L'ultima colonna è coerente con l'@eq:rtsp-classical-coroots. Per ogni radice $\alpha$ il valore $\alpha(h_\alpha)$ è $2$: per esempio, $2\varepsilon_1$ ha valore $2 \cdot 1$ in $a_1$, ed $\varepsilon_1$ ha valore $2$ in $2a_1$.
:::

::: solution exr:rtsp-lean
```lean
import Mathlib

open LieAlgebra LieModule

example (K L : Type*) [Field K] [CharZero K] [LieRing L] [LieAlgebra K L]
    [FiniteDimensional K L] [LieAlgebra.IsKilling K L]
    (H : LieSubalgebra K L) [H.IsCartanSubalgebra] [IsTriangularizable K H L]
    (α : Weight K H L) (hα : α.IsNonZero) :
    Module.finrank K (rootSpace H α) = 1 :=
  LieAlgebra.IsKilling.finrank_rootSpace_eq_one α hα
```

`IsKilling` afferma che la forma di Killing è non degenere. `IsTriangularizable` afferma che gli elementi di $H$ agiscono su $L$ con tutti gli autovalori in $K$, il che è automatico su $\mathbb{C}$. In Mathlib un `Weight` è una funzione con uno spazio di peso non nullo, quindi `hα` lo rende una radice.
:::

::: solution exr:rtsp-dim-one
Siano $e, h, f$ la terna di $\alpha$, con $h = h_\alpha$, e sia
$$ P = \mathbb{C}f \oplus H \oplus \bigoplus_{k \geq 1} L_{k\alpha} . $$
*$P$ è stabile rispetto a $\operatorname{ad} e$, $\operatorname{ad} f$ e $\operatorname{ad} h$.* Per $\operatorname{ad} h$ ciò vale per ogni addendo. $\operatorname{ad} e$ manda $f$ in $h \in H$, $H$ in $L_\alpha$ e $L_{k\alpha}$ in $L_{(k + 1)\alpha}$. $\operatorname{ad} f$ manda $f$ in $0$, $H$ in $\mathbb{C}f$, $L_\alpha$ in $H$ e $L_{k\alpha}$ in $L_{(k - 1)\alpha}$ per $k \geq 2$.

*La traccia.* Su $P$ abbiamo $\operatorname{ad} h = [\operatorname{ad} e, \operatorname{ad} f]$, quindi la sua traccia è $0$. Sugli addendi $h$ agisce con i numeri $-2$, $0$ e $2k$. Dunque
$$ 0 = -2 + 2\dim L_\alpha + 4\dim L_{2\alpha} + 6\dim L_{3\alpha} + \dots . $$
Poiché $\dim L_\alpha \geq 1$, si ottiene $\dim L_\alpha = 1$ e $L_{k\alpha} = 0$ per $k \geq 2$. Ciò vale per ogni radice. Quindi $k\alpha \notin \Phi$ per interi $k \geq 2$, e per il @lem:rtsp-root-facts anche per $k \leq -2$.

*Tutti i multipli complessi.* Sia $c\alpha \in \Phi$ con $c \in \mathbb{C}$. Allora $c \neq 0$. Gli autovalori di $h_\alpha$ sul modulo $L$ sono numeri interi (@cor:ssla-integer-eigenvalues), quindi $2c = (c\alpha)(h_\alpha) \in \mathbb{Z}$. Per la radice $\gamma = c\alpha$ si ha $\alpha = \tfrac1c\gamma$, dunque anche $\tfrac2c \in \mathbb{Z}$. I numeri interi $2c$ e $2/c$ hanno prodotto $4$, quindi $2c \in \{\pm1, \pm2, \pm4\}$. Il caso $c = \pm2$ è stato escluso. Se $c = \pm\tfrac12$, allora $\alpha = \pm2\gamma$, il che è stato escluso per la radice $\gamma$. Perciò $c = \pm1$.
:::

::: solution exr:rtsp-string
Siano $e, h, f$ la terna di $\alpha$. Sia $a \leq i \leq b$ un intervallo come nell'esercizio e sia $R$ la somma dei suoi spazi delle radici. Poiché $L_{\beta + (a - 1)\alpha} = 0$ e $L_{\beta + (b + 1)\alpha} = 0$, $R$ è stabile rispetto a $\operatorname{ad} e$ e $\operatorname{ad} f$. Dunque la traccia di $\operatorname{ad} h = [\operatorname{ad} e, \operatorname{ad} f]$ su $R$ è $0$. Gli spazi delle radici hanno dimensione $1$, quindi
$$ 0 = \sum_{i=a}^b (\beta(h) + 2i) = (b - a + 1)(\beta(h) + a + b), \qquad \beta(h) = -(a + b) . $$

*Punti 1 e 2.* Supponiamo che ci siano due intervalli diversi, $a \leq i \leq b$ e $a' \leq i \leq b'$, con $b < a'$. Allora $a < a'$ e $b < b'$, ma $a + b = -\beta(h) = a' + b'$. Questa è una contraddizione. Quindi c'è un solo intervallo. Contiene $0$, quindi $a = -r$ e $b = q$ con $r, q \geq 0$, e $\beta(h) = r - q$.

*Punto 3.* Sia $\alpha + \beta \in \Phi$, quindi $q \geq 1$. Supponiamo $[e, L_\beta] = 0$. Allora la somma degli $L_{\beta + i\alpha}$ con $-r \leq i \leq 0$ è stabile rispetto a $\operatorname{ad} e$ e $\operatorname{ad} f$. Lo stesso ragionamento con la traccia dà $\beta(h) = r$. Ma $\beta(h) = r - q$, quindi $q = 0$, una contraddizione. Dunque $[e, L_\beta]$ è un sottospazio non nullo della retta $L_{\alpha + \beta}$, e coincide con essa.
:::

::: solution exr:rtsp-so-odd
Sia $L = \mathfrak{so}_{2n+1}$, gli operatori $x$ di $V$ tali che $B(xu, u') + B(u, xu') = 0$.

*L'immagine sta in $L$.* Sia $y = \varphi(v \wedge w)$. L'applicazione $(v, w) \mapsto y$ è bilineare e alternante, quindi $\varphi$ è definita su $\Lambda^2V$. Ora $B(yu, u') = B(w, u)B(v, u') - B(v, u)B(w, u')$. Scambiando $u$ e $u'$ si cambia segno, quindi $B(yu, u') + B(u, yu') = 0$.

*$\varphi$ è un omomorfismo.* Per $x \in L$ usiamo $B(w, xu) = -B(xw, u)$:
$$ \begin{aligned} [x, y]u &= x(yu) - y(xu) \\ &= B(w, u)xv - B(v, u)xw + B(xw, u)v - B(xv, u)w \\ &= \varphi(xv \wedge w)u + \varphi(v \wedge xw)u . \end{aligned} $$
Quindi $[x, \varphi(v \wedge w)] = \varphi(x(v \wedge w))$.

*$\varphi$ è biiettiva.* Per un vettore di base $e_a$ sia $e_{\bar a}$ quello tale che $B(e_a, e_{\bar a}) = 1$, quindi $\bar i = i'$, $\overline{i'} = i$, $\bar o = o$. Allora $\varphi(e_a \wedge e_b) = E_{a\bar b} - E_{b\bar a}$. Per coppie distinte $a \neq b$ queste matrici sono linearmente indipendenti, poiché occupano posizioni diverse. Dunque $\varphi$ è iniettiva. Entrambi gli spazi hanno dimensione $n(2n + 1)$, quindi $\varphi$ è un isomorfismo.

*Le radici.* $V$ ha i pesi $\varepsilon_i, -\varepsilon_i, 0$, ciascuno con molteplicità $1$. Se $v$ e $w$ hanno rispettivamente pesi $\mu$ e $\nu$, allora $v \wedge w$ ha peso $\mu + \nu$. Quindi i pesi di $\Lambda^2V$ sono le somme delle coppie di due vettori della base diversi tra loro. Le coppie $\varepsilon_i, -\varepsilon_i$ danno il peso $0$ con molteplicità $n = \dim H$. Gli altri sono $\pm\varepsilon_i \pm \varepsilon_j$ con $i < j$, e $\pm\varepsilon_i + 0$, ciascuno una volta sola. Quindi $\Phi$ ha $4 \cdot \tfrac12n(n - 1) + 2n = 2n^2$ elementi, come nella tabella.
:::

::: solution exr:rtsp-nilpotent-cartan
1. $K$ agisce sullo spazio quoziente $L/K$ tramite $y(x + K) = [y, x] + K$, ed è ben definito poiché $[K, K] \subseteq K$. Per $y \in K$ l'operatore $\operatorname{ad} y$ è nilpotente su $L$, poiché $L$ è nilpotente. Quindi $y$ agisce su $L/K$ come operatore nilpotente. Poiché $L/K \neq 0$, il @thm:nsol-engel-common fornisce un vettore $x + K \neq 0$ che tutti gli $y \in K$ mandano a $0$. Ciò significa che $x \notin K$ e $[y, x] \in K$ per ogni $y \in K$. Quindi $x \in N_L(K)$ e $x \notin K$.
2. $L$ è nilpotente, e $N_L(L) = L$. Quindi $L$ è una sottoalgebra di Cartan. Una sottoalgebra $K \neq L$ non è uguale al suo normalizzatore per il punto 1, quindi non lo è. Nell'algebra di Heisenberg sia $x = ap + bq + cz$. Allora $[x, p] = -bz$, che appartiene a $\mathbb{C}p$ solo se $b = 0$. Quindi $N_L(\mathbb{C}p) = \mathbb{C}p \oplus \mathbb{C}z$, che è più grande di $\mathbb{C}p$.
:::

::: solution exr:rtsp-sln-conjugate
1. Ciascun $x \in T$ è un elemento semisemplice di $\mathfrak{sl}_n$, quindi agisce su $\mathbb{C}^n$ tramite una matrice diagonalizzabile (@thm:ssla-preserve-jordan). Per la @prop:rtsp-weight-decomposition, $\mathbb{C}^n$ ammette una base di autovettori comuni $v_1, \dots, v_n$ di $T$. Moltiplichiamo $v_1$ per un numero in modo che la matrice $P$ con queste colonne abbia determinante $1$. Allora $P^{-1}xP$ è diagonale di traccia $0$ per ogni $x \in T$. Poniamo $g = P^{-1}$.

2. L'applicazione $x \mapsto gxg^{-1}$ è un automorfismo di $\mathfrak{sl}_n$. Quindi trasforma una sottoalgebra torale massimale $T$ in una sottoalgebra torale massimale, e per il punto 1 questa appartiene a $D$. $D$ è torale, dunque $gTg^{-1} = D$ e $T = g^{-1}Dg$.

3. Sia $x \in K$. Per il @thm:ssla-abstract-jordan, $\operatorname{ad} x_s$ è la parte diagonalizzabile di $\operatorname{ad} x$. Dunque è un polinomio in $\operatorname{ad} x$ (@thm:minp-jordan-chevalley). Non ha termine noto: per $x \neq 0$ l'equazione $[x, x] = 0$ mostra che $0$ è un autovalore di $\operatorname{ad} x$, e $\operatorname{ad} x_s$ vale $0$ sul suo autovettore $x$. Quindi il polinomio assume il valore $0$ in $0$. Poiché $[x, K] \subseteq K$, si ottiene $[x_s, K] \subseteq K$. Dunque $x_s \in N(K) = K$, e $x_n = x - x_s \in K$.

$K$ è nilpotente, quindi $\operatorname{ad} x$ è nilpotente su $K$. Dunque $\operatorname{ad} x_s$, un polinomio in $\operatorname{ad} x$ senza termine noto, è nilpotente su $K$. È anche diagonalizzabile. Quindi $[x_s, K] = 0$. Per la @prop:rtsp-commuting-toral, il sottospazio $T$ generato dagli $x_s$ è una sottoalgebra torale. Sta in $K$, e $[T, K] = 0$. Ogni elemento di $T$ è semisemplice e sta in $K$, quindi è la propria parte $x_s$. Dunque $T$ è l'insieme degli $x_s$.

4. Sia $\mathbb{C}^n = V_1 \oplus \dots \oplus V_r$ la decomposizione negli spazi di peso di $T$. Poiché $K$ commuta con $T$, ogni $V_i$ è stabile per $K$. Su $V_i$ ogni $x \in K$ ha un solo autovalore, quello di $x_s$, poiché $x_n$ è nilpotente e commuta con $x_s$. Per il @cor:nsol-triangular scegliamo in ogni $V_i$ una base in cui $K$ è triangolare superiore. Insieme formano una base di $\mathbb{C}^n$. Sia $\mathfrak{n}$ l'insieme delle matrici che mandano ogni $V_i$ in sé stesso e che vi sono strettamente triangolari superiori. Quindi $x_n \in \mathfrak{n}$ per ogni $x \in K$, e $K = T \oplus \mathfrak{m}$ con $\mathfrak{m} = K \cap \mathfrak{n}$.

*$\mathfrak{m} = \mathfrak{n}$.* L'algebra $\mathfrak{n}$ è nilpotente. Se $\mathfrak{m} \neq \mathfrak{n}$, allora per l'@exr:rtsp-nilpotent-cartan esiste $y \in \mathfrak{n}$, $y \notin \mathfrak{m}$, con $[y, \mathfrak{m}] \subseteq \mathfrak{m}$. Inoltre $[y, T] = 0$, poiché $T$ agisce su ogni $V_i$ come moltiplicazione scalare. Quindi $y \in N(K) = K$ e $y \in K \cap \mathfrak{n} = \mathfrak{m}$, una contraddizione.

*Ogni $V_i$ ha dimensione $1$.* Supponiamo che $\dim V_i \geq 2$. Sia $u$ la matrice diagonale con elementi $1, -1$ sui primi due vettori della base di $V_i$ e $0$ altrove. Ha traccia $0$, commuta con $T$ e $[u, \mathfrak{n}] \subseteq \mathfrak{n}$. Quindi $u \in N(K) = K = T \oplus \mathfrak{n}$. Ma gli elementi di $T \oplus \mathfrak{n}$ hanno elementi diagonali uguali su $V_i$, una contraddizione.

Quindi $\mathfrak{n} = 0$ e $K = T$ è una sottoalgebra torale. È massimale: una sottoalgebra torale più grande sarebbe abeliana, quindi contenuta in $N(K) = K$. Per il punto 2, $K$ è coniugata a $D$.
:::

::: solution exr:rtsp-g2
1. Poiché $\beta(h_\alpha) = -3 \neq \pm2$, si ha $\beta \neq \pm\alpha$. Sia $r - q = \beta(h_\alpha) = -3$ per la stringa di $\beta$ lungo $\alpha$. Quindi $q \geq 3$ e $\beta + \alpha$, $\beta + 2\alpha$, $\beta + 3\alpha$ sono radici. Il valore di $\gamma = 3\alpha + \beta$ in $h_\beta$ è $3 \cdot (-1) + 2 = -1$. Per il @cor:rtsp-reflection-closed, $\gamma + \beta = 3\alpha + 2\beta$ è una radice. Per ogni radice anche il suo opposto è una radice. Questo dà le $12$ funzioni. Sono diverse, poiché $\alpha$ e $\beta$ sono indipendenti.

2. Da $2(\beta, \alpha)/(\alpha, \alpha) = -3$ e $2(\beta, \alpha)/(\beta, \beta) = -1$ si ricava $(\beta, \beta) = 3(\alpha, \alpha)$. Scegliamo l'unità di misura in modo che $(\alpha, \alpha) = 1$. Allora $(\beta, \beta) = 3$ e $(\alpha, \beta) = -\tfrac32$. Quindi $\cos\theta = -\tfrac{3}{2\sqrt3} = -\tfrac{\sqrt3}{2}$ e l'angolo da $\alpha$ a $\beta$ è di $150$ gradi. In coordinate $\alpha = (1, 0)$ e $\beta = (-\tfrac32, \tfrac{\sqrt3}{2})$. Questo dà:

| Radice | Vettore | Lunghezza al quadrato | Angolo |
| --- | --- | --- | --- |
| $\alpha$ | $(1, 0)$ | $1$ | $0$ |
| $3\alpha + \beta$ | $(\tfrac32, \tfrac{\sqrt3}{2})$ | $3$ | $30$ |
| $2\alpha + \beta$ | $(\tfrac12, \tfrac{\sqrt3}{2})$ | $1$ | $60$ |
| $3\alpha + 2\beta$ | $(0, \sqrt3)$ | $3$ | $90$ |
| $\alpha + \beta$ | $(-\tfrac12, \tfrac{\sqrt3}{2})$ | $1$ | $120$ |
| $\beta$ | $(-\tfrac32, \tfrac{\sqrt3}{2})$ | $3$ | $150$ |

Con i negativi c'è uno dei $12$ vettori a ogni multiplo di $30$ gradi. Supponiamo che esista un'altra radice $\gamma$. Per il @thm:rtsp-dim-one essa non è un multiplo di nessuna di queste. Quindi forma un angolo $\theta$ con $0 < \theta \leq 15$ gradi con qualche $\delta$ tra le $12$ radici. Allora
$$ \langle\gamma, \delta\rangle\langle\delta, \gamma\rangle = \frac{4(\gamma, \delta)^2}{(\gamma, \gamma)(\delta, \delta)} = 4\cos^2\theta . $$
Il primo membro è un intero. Il secondo membro è minore di $4$ ed è almeno $4\cos^2 15^\circ = 2 + \sqrt3 > 3{,}7$. Questa è una contraddizione. Quindi $\Phi$ ha esattamente $12$ elementi.

3. Su $H$ l'operatore $\operatorname{ad} h$ è $0$, e su ogni $L_\gamma$, di dimensione $1$, è $\gamma(h)$. Quindi $\dim L = 2 + 12 = 14$, e il polinomio caratteristico è
$$ \begin{gathered} t^2(t^2 - a^2)(t^2 - b^2)(t^2 - (a + b)^2)(t^2 - (2a + b)^2) \\ {} \cdot (t^2 - (3a + b)^2)(t^2 - (3a + 2b)^2) . \end{gathered} $$
L'esercizio mostra come deve apparire $L$. Che un'algebra così esista è un'altra questione, che il Capitolo 9 dimostra.
:::
