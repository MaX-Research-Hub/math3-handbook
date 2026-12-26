---
title: Il criterio jacobiano
label: sec:rlr-jacobian
source: content/A7-commutative-algebra/11-regular-local-rings/07-rlr-jacobian.md
source_hash: "17d8a2e4"
translator: agent
reviewed_by: ""
---

## Portare il punto nell'origine

Il @lem:rlr-linear legge la dimensione di immersione nell'origine dalle parti lineari. In un altro punto la parte lineare si ricava dalle derivate. Sia $P = k[x_1, \dots, x_n]$. La derivata parziale $\partial f/\partial x_j$ è la [[formal-derivative|derivata formale]] di $f$ come polinomio in $x_j$ sull'anello dei polinomi nelle altre variabili. Soddisfa le regole per somme e prodotti in ogni caratteristica, come nella @prop:sepn-derivative-rules.

Per $f_1, \dots, f_m \in P$ e $a \in k^n$ sia $J(a)$ la matrice $m \times n$ su $k$ con elemento $(\partial f_i/\partial x_j)(a)$ nella riga $i$ e nella colonna $j$. È la *matrice jacobiana* di $f_1, \dots, f_m$ in $a$.

::: lemma lem:rlr-rank (La dimensione di immersione dalle derivate)
Sia $k$ un campo qualsiasi, $I = (f_1, \dots, f_m)$ un ideale di $P$ e $a \in k^n$ uno zero comune degli $f_i$. Sia $\mathfrak{m}_a = (x_1 - a_1, \dots, x_n - a_n)$ e $A = (P/I)_{\mathfrak{m}_a}$. Allora
$$ \operatorname{edim} A = n - \operatorname{rank} J(a) . $$ {#eq:rlr-rank}
:::

::: proof
Poniamo $y_j = x_j - a_j$. Per ogni $f \in P$ dimostriamo che
$$ f = f(a) + \sum_{j=1}^n \frac{\partial f}{\partial x_j}(a)\, y_j + (\text{termini di grado almeno } 2 \text{ negli } y_j) . $$ {#eq:rlr-taylor}
Questo vale per le costanti e per le $x_j$. Se vale per $f$ e $g$, allora vale per $f + g$ e per $fg$ grazie alla regola del prodotto. Quindi vale per tutti i polinomi. Il cambio di variabili da $x_j$ a $y_j$ porta $a$ nell'origine e la parte lineare di $f_i$ è la riga $i$ di $J(a)$. Ora applichiamo il @lem:rlr-linear.
:::

::: lean lem:rlr-rank
:::

Il lemma vale per un ideale qualsiasi, ma richiede un punto con coordinate in $k$. Dà uno dei due numeri da confrontare. L'altro è la dimensione di $A$.

## Il criterio

Sia $k$ algebricamente chiuso e $X \subseteq k^n$ una varietà affine irriducibile con anello delle coordinate $k[X] = P/I(X)$ e $d = \dim k[X]$. L'anello locale di $X$ in $a \in X$ è la localizzazione di $k[X]$ nell'ideale massimale $\mathfrak{m}_a$ delle funzioni che si annullano in $a$. Diciamo che $X$ è *regolare* in $a$ se questo anello è regolare, e *singolare* in $a$ se non lo è.

::: theorem thm:rlr-jacobian (Criterio jacobiano)
Sia $k$ un campo algebricamente chiuso e $X \subseteq k^n$ una varietà affine irriducibile di dimensione $d$. Siano $f_1, \dots, f_m$ generatori dell'ideale $I(X)$. Allora per ogni $a \in X$
$$ \operatorname{rank} J(a) \le n - d , $$
e $X$ è regolare in $a$ se e solo se $\operatorname{rank} J(a) = n - d$.
:::

::: proof
Sia $A$ l'anello locale di $X$ in $a$. L'ideale $I(X)$ è primo (@prop:nlst-varieties), quindi $k[X]$ è un dominio affine. Per il @thm:nlst-dimension ogni catena massimale di primi in $k[X]$ ha lunghezza $d$. Una catena che termina in $\mathfrak{m}_a$ e non si può raffinare è massimale, poiché parte da $0$ e $\mathfrak{m}_a$ è un ideale massimale. Quindi $\dim A = d$. Per il @lem:rlr-rank, $\operatorname{edim} A = n - \operatorname{rank} J(a)$. Ora $d \le \operatorname{edim} A$ è la prima affermazione, e l'uguaglianza equivale alla regolarità.
:::

::: lean thm:rlr-jacobian
:::

Questo è il **criterio jacobiano**. L'ipotesi sugli $f_i$ non si può eliminare: devono generare tutto l'ideale $I(X)$, e non basta che abbiano $X$ come insieme degli zeri. L'equazione $x^2 = 0$ in $k^1$ ha insieme degli zeri $X = \{0\}$, di dimensione $0$. La sua derivata $2x$ si annulla in $0$, quindi il rango è $0$ e non $n - d = 1$. Ma $I(X) = (x)$, e la derivata di $x$ è $1$. L'equazione $x^2$ descrive l'anello $k[x]/(x^2)$, che non è regolare. Se dei polinomi $f_i$ con insieme degli zeri $X$ hanno rango $n - d$ in $a$, allora $X$ è comunque regolare in $a$. Infatti, se li aggiungiamo ai generatori di $I(X)$, il rango non si abbassa. È il viceversa che non vale.

Per una varietà ridotta $X$ la dimensione dipende dal punto. Siano $f_1, \dots, f_m$ generatori di $I(X)$ e sia $A$ l'anello locale di $X$ in $a$. I primi minimali di $A$ corrispondono alle componenti di $X$ che passano per $a$, quindi $\dim A$ è la massima dimensione di queste componenti. Per il @lem:rlr-rank, $A$ è regolare esattamente quando $\operatorname{rank} J(a) = n - \dim A$. Per esempio, sia $X$ l'unione del piano $z = 0$ e dell'asse $z$, con $I(X) = (z) \cap (x, y) = (xz, yz)$. Le righe di $J$ sono $(z, 0, x)$ e $(0, z, y)$. Il rango è $2 = 3 - 1$ in $(0, 0, 1)$ e $1 = 3 - 2$ in $(1, 0, 0)$, quindi $X$ è regolare in entrambi i punti. Nell'origine il rango è $0$, minore di $3 - 2$, e lì $X$ è singolare.

::: example ex:rlr-cone (Il vertice del cono)
Il polinomio $xz - y^2$ è irriducibile: ha grado $1$ in $x$, e i suoi coefficienti $z$ e $-y^2$ non hanno fattori comuni. Genera quindi l'ideale del cono $X \subset k^3$, con $n - d = 1$. La matrice è
$$ J = \begin{pmatrix} z & -2y & x \end{pmatrix} . $$
Il suo rango è $0$ esattamente quando $x = z = 0$ e $2y = 0$. Sul cono da $x = 0$ segue $y = 0$. Quindi l'origine è l'unico punto singolare, in ogni caratteristica. La @fig:rlr-cone lo mostra.
:::

::: figure fig:rlr-cone {fig=a7-rlr-cone width=0.5}
Il cono $xz = y^2$ e tre sue rette per il vertice, con $(x, y, z)$ nelle direzioni $(1, 0, 0)$, $(0, 0, 1)$ e $(1, 1, 1)$. Queste direzioni sono linearmente indipendenti, quindi nessun piano le contiene tutte e tre. Questo è coerente con la dimensione di immersione $3$ nel vertice.
:::

::: example ex:rlr-twisted-cubic (La cubica gobba)
Sia $X = \{(t, t^2, t^3)\} \subset k^3$. L'applicazione $k[x, y, z] \to k[t]$ con $x \mapsto t$, $y \mapsto t^2$ e $z \mapsto t^3$ ha nucleo $(y - x^2, z - x^3)$. Quindi questo nucleo è $I(X)$, e $d = 1$. La matrice è
$$ J(a) = \begin{pmatrix} -2t & 1 & 0 \\ -3t^2 & 0 & 1 \end{pmatrix} . $$
Le ultime due colonne danno rango $2 = n - d$ in ogni punto, quindi $X$ è regolare ovunque (@fig:rlr-jacobian).
:::

::: figure fig:rlr-jacobian {fig=a7-rlr-jacobian width=0.62}
La cubica gobba in $t = -1$, $0$ e $1$. In ogni punto le due frecce sono le righe della matrice jacobiana, i gradienti di $y - x^2$ (scuro) e $z - x^3$ (grigio), ridotti alla stessa lunghezza nello spazio. Sono linearmente indipendenti, e la curva procede nella direzione perpendicolare a entrambi.
:::

::: algorithm alg:rlr-jacobian (Rango della matrice jacobiana)
Ingressi: polinomi $f_1, \dots, f_m$ su $\mathbb{Q}$ in $n$ variabili, e uno zero comune $a \in \mathbb{Q}^n$. Uscita: $\operatorname{rank} J(a)$. La dimensione di immersione in $a$ è $n$ meno questo rango. Come nell'@alg:rlr-edim, il programma prende coefficienti interi.

```go file=examples/A7/regular/regular.go region=jacobian
m := make([][]*big.Rat, len(fs))
for i, f := range fs {
    m[i] = make([]*big.Rat, len(a))
    for j := range a {
        m[i][j] = Eval(Partial(f, j), a) // the entry df_i/dx_j at a
    }
}
return Rank(m) // by exact Gaussian elimination
```
:::

I test trovano rango $2$ sulla cubica gobba in ogni punto $(t, t^2, t^3)$ provato, e sul cono rango $0$ solo nel vertice.

## Il luogo singolare

::: corollary cor:rlr-singular-locus (I punti singolari formano un insieme chiuso)
Sia $X \subseteq k^n$ come nel @thm:rlr-jacobian. I punti in cui $X$ è singolare formano un sottoinsieme chiuso di $X$. È l'insieme degli zeri comuni di $f_1, \dots, f_m$ e di tutti i minori di ordine $n - d$ della matrice $(\partial f_i/\partial x_j)$. Questi sono i determinanti delle sue sottomatrici con $n - d$ righe e $n - d$ colonne.
:::

::: proof
Per il @thm:rlr-jacobian, $X$ è singolare in $a$ esattamente quando $\operatorname{rank} J(a) < n - d$. Una matrice su un campo ha rango almeno $r$ esattamente quando $r$ righe e $r$ colonne opportune formano una matrice invertibile, poiché il rango per righe e il rango per colonne coincidono (@thm:row-rank-column-rank). Quindi la condizione dice che tutti i minori di ordine $n - d$ si annullano in $a$. Per $X = k^n$ il numero $n - d$ è $0$. Il minore vuoto è $1$, quindi non ci sono punti singolari.
:::

::: lean cor:rlr-singular-locus
:::

::: example ex:rlr-umbrella (Una retta di punti singolari)
Il polinomio $x^2 - y^2z$ è irriducibile: ha grado $1$ in $z$, e $x^2$ e $y^2$ non hanno fattori comuni. Per la superficie $x^2 = y^2z$ si ottiene $J = (2x, -2yz, -y^2)$. Se questa riga si annulla, allora $y = 0$, e l'equazione dà $x = 0$. Viceversa, la riga si annulla in ogni punto $(0, 0, z)$. Quindi il luogo singolare è l'asse $z$, in ogni caratteristica (@fig:rlr-singular-locus).
:::

::: figure fig:rlr-singular-locus {fig=a7-rlr-singular-locus width=0.55}
La superficie reale $x^2 = y^2z$. Per $z > 0$ due falde $x = \pm y\sqrt z$ si intersecano lungo l'asse $z$, e per $z < 0$ resta solo l'asse. Tutti i punti dell'asse sono singolari. La parte tratteggiata dell'asse sta dietro una falda.
:::

Tutti i punti di una varietà possono essere singolari? Un'ipersuperficie irriducibile ha sempre un punto regolare (@exr:rlr-hypersurface). G7 dimostra che ogni varietà irriducibile ne ha uno.

Su un campo non algebricamente chiuso il @lem:rlr-rank vale ancora nei punti con coordinate in $k$. In un altro ideale massimale, con campo residuo $\kappa$ e anello locale $A$, prendiamo le classi delle derivate in $\kappa$. Il rango $n - \dim A$ è ancora una condizione sufficiente, ma può non essere necessaria quando $\kappa$ è inseparabile su $k$. L'@exr:rlr-zariski dimostra la prima affermazione, e dà un esempio di anello locale regolare in cui tutte le derivate si annullano.

::: check chk:rlr-jacobian
1. Trova i punti singolari di $xy = z^2$ su un campo algebricamente chiuso di caratteristica $2$.
2. Calcola $J$ per $x^2 + y^2 - 1$. In quale caratteristica il rango è $0$ in ogni punto dell'insieme degli zeri, e perché questo non contraddice il @thm:rlr-jacobian?
3. Una curva $X$ in $k^3$ ha dimensione $1$, e per $I(X)$ servono tre generatori. Quali ranghi permette il @thm:rlr-jacobian per $J(a)$?
:::
