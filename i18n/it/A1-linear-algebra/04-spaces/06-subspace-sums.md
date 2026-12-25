---
title: Somme e intersezioni
source: content/A1-linear-algebra/04-spaces/06-subspace-sums.md
source_hash: "c4dbbf92"
translator: agent
reviewed_by: ""
---

Da due sottospazi di uno spazio vettoriale possiamo costruirne di nuovi. La loro intersezione è un sottospazio, e anche l'insieme delle somme dei loro vettori lo è. L'unione in generale non è un sottospazio. Questa sezione studia la somma e l'intersezione, e il caso in cui ogni vettore della somma si spezza nelle sue due parti in un solo modo.

::: definition def:subspace-sum (Somma di due sottospazi)
Siano $U$ e $W$ sottospazi di uno spazio vettoriale $V$. La **somma di sottospazi** $U + W$ è l'insieme
$$ U + W = \{\, \mathbf{u} + \mathbf{w} : \mathbf{u} \in U, \ \mathbf{w} \in W \,\}. $$
:::

L'intersezione $U \cap W$ è l'insieme dei vettori che stanno sia in $U$ sia in $W$.

::: proposition prop:sum-intersection (Somma e intersezione)
Siano $U$ e $W$ sottospazi di uno spazio vettoriale $V$. Allora $U + W$ e $U \cap W$ sono sottospazi di $V$. La somma $U + W$ è il più piccolo sottospazio che contiene $U$ e $W$, e l'intersezione $U \cap W$ è il più grande sottospazio che sta dentro entrambi.
:::

::: proof
Usiamo il @thm:subspace-test. La somma contiene $\mathbf{0} = \mathbf{0} + \mathbf{0}$. Per due suoi vettori,
$$ (\mathbf{u}_1 + \mathbf{w}_1) + (\mathbf{u}_2 + \mathbf{w}_2) = (\mathbf{u}_1 + \mathbf{u}_2) + (\mathbf{w}_1 + \mathbf{w}_2), \qquad c(\mathbf{u}_1 + \mathbf{w}_1) = c\mathbf{u}_1 + c\mathbf{w}_1 , $$
per le regole 1, 2 e 7, e $\mathbf{u}_1 + \mathbf{u}_2$ e $c\mathbf{u}_1$ stanno in $U$, mentre $\mathbf{w}_1 + \mathbf{w}_2$ e $c\mathbf{w}_1$ stanno in $W$. Quindi $U + W$ è un sottospazio. Contiene ogni $\mathbf{u} = \mathbf{u} + \mathbf{0}$ di $U$ e ogni $\mathbf{w} = \mathbf{0} + \mathbf{w}$ di $W$. Un sottospazio $X$ che contiene $U$ e $W$ contiene ogni somma $\mathbf{u} + \mathbf{w}$, per la condizione 2 del criterio, quindi $U + W \subseteq X$.

L'intersezione contiene $\mathbf{0}$, che sta in entrambi. Se $\mathbf{v}_1$ e $\mathbf{v}_2$ stanno in $U$ e in $W$, allora $\mathbf{v}_1 + \mathbf{v}_2$ e $c\mathbf{v}_1$ stanno in $U$, poiché $U$ è un sottospazio, e in $W$ per lo stesso motivo. Quindi $U \cap W$ è un sottospazio. Un sottospazio contenuto sia in $U$ sia in $W$ sta dentro $U \cap W$ per la definizione di intersezione.
:::

Per i sottospazi generati la somma è facile da descrivere. Un vettore di $\operatorname{span}(\mathbf{u}_1, \dots, \mathbf{u}_k) + \operatorname{span}(\mathbf{w}_1, \dots, \mathbf{w}_l)$ è una combinazione dei $\mathbf{u}_i$ più una combinazione dei $\mathbf{w}_j$, cioè una combinazione della lista unita. Quindi
$$ \operatorname{span}(\mathbf{u}_1, \dots, \mathbf{u}_k) + \operatorname{span}(\mathbf{w}_1, \dots, \mathbf{w}_l) = \operatorname{span}(\mathbf{u}_1, \dots, \mathbf{u}_k, \mathbf{w}_1, \dots, \mathbf{w}_l). $$ {#eq:sum-of-spans}
In particolare, la somma delle due rette $U = \operatorname{span}(\mathbf{u})$ e $W = \operatorname{span}(\mathbf{w})$ in $\mathbb{R}^3$ è $\operatorname{span}(\mathbf{u}, \mathbf{w})$. Quando nessuno dei due vettori è multiplo dell'altro, si tratta del piano per l'origine che contiene entrambe le rette, come nella @fig:sum-of-lines.

::: figure fig:sum-of-lines {fig=a1-sum-of-lines width=0.7}
La somma di due rette $U$ e $W$ per l'origine in $\mathbb{R}^3$ è il piano che le contiene entrambe. Ogni vettore $\mathbf{u} + \mathbf{w}$ del piano è un vettore di $U$ più un vettore di $W$.
:::

Le intersezioni nascono da equazioni. Se $U$ e $W$ sono dati da equazioni lineari omogenee, allora $U \cap W$ è dato da tutte le equazioni insieme. In termini di matrici, $N(A) \cap N(B) = N\left(\begin{bmatrix} A \\ B \end{bmatrix}\right)$, dove la matrice a destra ha le righe di $A$ seguite dalle righe di $B$.

::: example ex:two-planes (Due piani si incontrano in una retta)
Sia $U$ il piano $x + y + z = 0$ e $W$ il piano $x - y = 0$ in $\mathbb{R}^3$. Un vettore sta in $U \cap W$ quando soddisfa entrambe le equazioni. La seconda dà $y = x$, e allora la prima dà $z = -2x$. Quindi
$$ U \cap W = \{\, (x, x, -2x) : x \in \mathbb{R} \,\} = \operatorname{span}((1, 1, -2)), $$
la retta della @fig:intersection-planes. La somma $U + W$ è tutto $\mathbb{R}^3$. Il vettore $(1, -1, 0)$ di $U$ non sta in $W$, quindi $U + W$ è un sottospazio più grande del piano $W$. Per l'@rem:subspaces-of-r3 l'unico sottospazio di questo tipo è $\mathbb{R}^3$.
:::

::: figure fig:intersection-planes {fig=a1-intersection-planes width=0.7}
I piani $x + y + z = 0$ e $x - y = 0$ si incontrano nella retta generata da $(1, 1, -2)$. Il punto segnato è $\tfrac12 (1, 1, -2)$.
:::

L'unione $U \cup W$ in generale non è un sottospazio. L'unione dei due assi nel pannello (c) della @fig:subspace-or-not non soddisfa la condizione 2 del criterio. Infatti l'unione di due sottospazi è un sottospazio solo quando uno contiene l'altro (@exr:union-of-two). La somma $U + W$ è il sottospazio che prende il posto dell'unione: è il più piccolo sottospazio che la contiene.

## Somme dirette

Ogni vettore di $U + W$ è una somma $\mathbf{u} + \mathbf{w}$, ma le due parti possono non essere uniche. Prendi due piani per l'origine in $\mathbb{R}^3$ che si incontrano in una retta. Un vettore $\mathbf{v}$ sulla retta è $\mathbf{v} + \mathbf{0}$ e anche $\mathbf{0} + \mathbf{v}$, con il primo termine nel primo piano e il secondo nel secondo piano in entrambi i casi. Le somme in cui le parti sono uniche meritano un nome.

::: definition def:direct-sum-two (Somma diretta di due sottospazi)
Siano $U$ e $W$ sottospazi di uno spazio vettoriale $V$. La somma $U + W$ è diretta quando ogni vettore di $U + W$ si scrive come $\mathbf{u} + \mathbf{w}$ con $\mathbf{u}$ in $U$ e $\mathbf{w}$ in $W$ in un solo modo. Scriviamo allora $U \oplus W$ per la somma. Se la somma è diretta e $U + W = V$, diciamo che $V$ è la **somma diretta** di $U$ e $W$, e scriviamo $V = U \oplus W$.
:::

Il teorema seguente trasforma l'unicità di tutte le scomposizioni in una verifica su un solo sottospazio.

::: theorem thm:direct-sum-criterion (Criterio per la somma diretta)
Siano $U$ e $W$ sottospazi di uno spazio vettoriale $V$. La somma $U + W$ è diretta se e solo se $U \cap W = \{\mathbf{0}\}$. Quindi $V = U \oplus W$ se e solo se $U \cap W = \{\mathbf{0}\}$ e $U + W = V$.
:::

::: proof
Supponiamo che la somma sia diretta e sia $\mathbf{v}$ un elemento di $U \cap W$. Allora $\mathbf{v} = \mathbf{v} + \mathbf{0}$ con $\mathbf{v}$ in $U$ e $\mathbf{0}$ in $W$, e $\mathbf{v} = \mathbf{0} + \mathbf{v}$ con $\mathbf{0}$ in $U$ e $\mathbf{v}$ in $W$. Le due decomposizioni devono coincidere, quindi $\mathbf{v} = \mathbf{0}$.

Supponiamo ora che $U \cap W = \{\mathbf{0}\}$ e sia $\mathbf{u}_1 + \mathbf{w}_1 = \mathbf{u}_2 + \mathbf{w}_2$ con $\mathbf{u}_1$, $\mathbf{u}_2$ in $U$ e $\mathbf{w}_1$, $\mathbf{w}_2$ in $W$. Allora
$$ \mathbf{u}_1 - \mathbf{u}_2 = \mathbf{w}_2 - \mathbf{w}_1 . $$
Il membro di sinistra sta in $U$ e quello di destra in $W$, quindi entrambi stanno in $U \cap W$ e sono $\mathbf{0}$. Quindi $\mathbf{u}_1 = \mathbf{u}_2$ e $\mathbf{w}_1 = \mathbf{w}_2$. La seconda frase del teorema segue dalla prima e dalla definizione.
:::

::: example ex:direct-sums (Somme dirette)
1. Due rette distinte per l'origine in $\mathbb{R}^2$. Per $U = \operatorname{span}((1, 0))$ e $W = \operatorname{span}((1, 1))$, un vettore $t(1, 0) = s(1, 1)$ che sta in entrambe ha $s = 0$ dalla seconda componente, e allora $t = 0$. Quindi $U \cap W = \{\mathbf{0}\}$. Ogni $(x, y)$ è $(x - y)(1, 0) + y(1, 1)$, quindi $U + W = \mathbb{R}^2$ e $\mathbb{R}^2 = U \oplus W$.
2. In $\mathbb{R}^3$, il piano $xy$ e l'asse $z$: $(x, y, z) = (x, y, 0) + (0, 0, z)$, e solo $\mathbf{0}$ sta in entrambi. Quindi $\mathbb{R}^3$ è la somma diretta di un piano e una retta.
3. Matrici simmetriche e antisimmetriche. Per l'@exr:symmetric-split, ogni matrice quadrata è $A = \tfrac12(A + A^{\mathsf T}) + \tfrac12(A - A^{\mathsf T})$, una matrice simmetrica più una antisimmetrica. Una matrice che è entrambe ha $A = A^{\mathsf T} = -A$, quindi $A = 0$. Quindi $\mathbb{R}^{n \times n}$ è la somma diretta delle matrici simmetriche e delle antisimmetriche.
4. Funzioni pari e dispari. Una funzione $f$ in $\mathcal{F}(\mathbb{R})$ è pari quando $f(-x) = f(x)$ per ogni $x$, e dispari quando $f(-x) = -f(x)$. Entrambi i tipi formano sottospazi, e
$$ f(x) = \frac{f(x) + f(-x)}{2} + \frac{f(x) - f(-x)}{2} $$
decompone $f$ in una parte pari e una parte dispari. Una funzione che è sia pari sia dispari ha $f(x) = f(-x) = -f(x)$, quindi è 0. Quindi $\mathcal{F}(\mathbb{R})$ è la somma diretta delle funzioni pari e delle funzioni dispari. Per $f(x) = e^x$ le due parti sono $\tfrac12(e^x + e^{-x})$ e $\tfrac12(e^x - e^{-x})$.
:::

Gli esempi 3 e 4 hanno lo stesso schema. Un'operazione che, applicata due volte, riporta al punto di partenza, qui la trasposizione e la sostituzione $x \mapsto -x$, scompone lo spazio nei vettori che essa fissa e nei vettori che essa cambia di segno. L'@exr:even-odd porta avanti questo schema.

::: pitfall pit:three-lines
Per tre o più sottospazi, non basta che a due a due si incontrino solo in $\mathbf{0}$. Le rette per $(1, 0)$, $(0, 1)$ e $(1, 1)$ in $\mathbb{R}^2$ si incontrano a due a due solo in $\mathbf{0}$. Eppure
$$ (1, 0) + (0, 1) + (-1, -1) = \mathbf{0} = \mathbf{0} + \mathbf{0} + \mathbf{0} $$
scrive $\mathbf{0}$ in due modi come somma di vettori delle tre rette. La condizione corretta per molti sottospazi usa l'indipendenza lineare del Capitolo 5.
:::

La libreria Lean di questo libro definisce $U + W$ come l'insieme delle somme, come nel testo, e dimostra che coincide con l'estremo superiore `U ⊔ W` di Mathlib. Mathlib scrive `U ⊓ W` per $U \cap W$, `⊥` per $\{\mathbf{0}\}$ e `IsCompl U W` per $V = U \oplus W$. Il teorema collegato dimostra entrambe le parti del @thm:direct-sum-criterion in questi termini.

::: lean thm:direct-sum-criterion
:::

::: check chk:sums
1. In $\mathbb{R}^3$, sia $U$ l'asse $x$ e $W$ il piano $z = 0$. Quanto valgono $U + W$ e $U \cap W$? La somma è diretta?
2. In $\mathcal{P}_2$, sia $U$ lo spazio dei polinomi costanti e $W$ lo spazio dei polinomi con $p(0) = 0$. Dimostra che $\mathcal{P}_2 = U \oplus W$.
3. Scomponi $(3, 1)$ in un vettore di $\operatorname{span}((1, 0))$ e un vettore di $\operatorname{span}((1, 1))$.
:::
