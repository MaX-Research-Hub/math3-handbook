---
title: Il teorema di Riemann-Roch
source: content/G7-algebraic-varieties/08-divisors-riemann-roch/07-cdiv-riemann-roch.md
source_hash: "b32e6c33"
translator: agent
reviewed_by: ""
---

## Il teorema

::: theorem thm:cdiv-riemann-roch (Teorema di Riemann-Roch) {lean="none: Mathlib has no Riemann-Roch theorem for curves, which needs the duality of repartitions that is not there either"}
Sia $C$ una curva proiettiva liscia di genere $g$ e sia $K$ un divisore canonico. Per ogni divisore $D$ su $C$
$$ l(D) - l(K - D) = \deg D + 1 - g . $$ {#eq:cdiv-riemann-roch}
:::

::: proof
Per la definizione di indice, l'enunciato è $i(D) = l(K - D)$. Sia $K = \operatorname{div}\omega$. Per la @prop:cdiv-dual ogni elemento di $\Omega$ è della forma $f\omega$ con un unico $f \in k(C)$. Per $f \ne 0$ si ha
$$ f\omega \in \Omega(D) \iff D \le \operatorname{div}(f\omega) = \operatorname{div} f + K \iff f \in L(K - D) . $$ {#eq:cdiv-serre-duality}
Quindi l'applicazione $f \mapsto f\omega$ è un isomorfismo $L(K - D) \to \Omega(D)$, e per l'@eq:cdiv-omega-dimension si ha $l(K - D) = \dim_k\Omega(D) = i(D)$.
:::

Questo è il **teorema di Riemann-Roch per le curve**. Il numero $i(D)$ era una dimensione di condizioni sulle parti polari. Ora è la dimensione di uno spazio di funzioni sulla stessa curva. L'equazione è simmetrica: se si sostituisce $D$ con $K - D$, tutti e due i membri cambiano segno.

::: corollary cor:cdiv-canonical-degree (Grado di $K$ e limite esatto) {lean="none: Mathlib has no Riemann-Roch theorem for curves, so the degree of the canonical divisor has no statement there"}
1. $l(K) = g$ e $\deg K = 2g - 2$.
2. Se $\deg D \ge 2g - 1$, allora $l(D) = \deg D + 1 - g$.
:::

::: proof
1. Per $D = 0$ il teorema dà $1 - l(K) = 1 - g$. Per $D = K$ dà $l(K) - 1 = \deg K + 1 - g$, quindi $\deg K = 2g - 2$.
2. Qui $\deg(K - D) < 0$, quindi $l(K - D) = 0$.
:::

Il limite $2g - 1$ non si può migliorare, poiché $l(K) = g$ è maggiore di $\deg K + 1 - g = g - 1$. Ci sono tre intervalli del grado (@fig:cdiv-duality). In quello centrale, $0 \le \deg D \le 2g - 2$, il numero $l(D)$ può dipendere da $D$ e non solo dal suo grado.

::: figure fig:cdiv-duality {fig=g7-cdiv-duality width=0.95}
L'asse dei gradi per il genere $g = 4$. L'applicazione $D \mapsto K - D$ è la riflessione rispetto a $g - 1$. Scambia l'intervallo $\deg D < 0$, dove $l(D) = 0$, con l'intervallo $\deg D > 2g - 2$, dove $l(K - D) = 0$.
:::

::: lemma lem:cdiv-canonical-test (Un criterio per i divisori canonici) {lean="none: Mathlib has no Riemann-Roch theorem for curves, so this test for canonical divisors has no statement there"}
Un divisore $D$ con $\deg D = 2g - 2$ e $l(D) \ge g$ è un divisore canonico.
:::

::: proof
Per il teorema $l(K - D) = l(D) - (2g - 2) - 1 + g \ge 1$. Quindi esiste un $f$ non nullo con $\operatorname{div} f + K - D \ge 0$. Questo divisore effettivo ha grado $0$, quindi è $0$, e $D = K + \operatorname{div} f$. Se $K = \operatorname{div}\omega$, allora $D = \operatorname{div}(f\omega)$.
:::

::: example ex:cdiv-hyperelliptic-canonical (La classe canonica di $y^2 = h(x)$)
Sia $\operatorname{char} k \ne 2$, $\deg h = 2m + 1$ con sole radici semplici, e $m \ge 1$. Il genere è $m$. Lo spazio $L((2m - 2)O)$ ha base $1, x, \dots, x^{m - 1}$, poiché la funzione $y$ ha ordine di polo maggiore, $2m + 1$. Quindi la sua dimensione è $m$, e $K = (2m - 2)O$ è un divisore canonico. Per $m = 1$ si ha $K = 0$. Per $m \ge 2$ l'applicazione $\varphi_K = [1 : x : \dots : x^{m - 1}]$ manda $(x, y)$ e $(x, -y)$ nello stesso punto. Non è un embedding.
:::

## Applicazioni da divisori di grado grande

::: proposition prop:cdiv-large-degree (Punti base ed embedding) {lean="none: Mathlib has no Riemann-Roch theorem and no maps phi_D of curves to projective space, so this statement is not there"}
Sia $D$ un divisore su una curva di genere $g$.

1. Se $\deg D \ge 2g$, allora $|D|$ non ha punti base.
2. Se $\deg D \ge 2g + 1$, allora $\varphi_D$ è un isomorfismo da $C$ a una curva proiettiva liscia in $\mathbb{P}^r$ con $r = \deg D - g$, e le sue sezioni iperpiane hanno grado $\deg D$.
:::

::: proof
1. I gradi di $D$ e $D - p$ sono almeno $2g - 1$. Quindi per il @cor:cdiv-canonical-degree si ha $l(D - p) = l(D) - 1$.
2. Il grado di $D - p - q$ è almeno $2g - 1$. Quindi $l(D - p - q) = l(D) - 2$ per ogni $p$ e $q$, e si applica la @prop:cdiv-embedding. Qui $r = l(D) - 1 = \deg D - g$.
:::

Quindi ogni curva proiettiva liscia di genere $g$ è isomorfa a una curva di grado $2g + 1$ in $\mathbb{P}^{g + 1}$. Per genere $0$ è una retta in $\mathbb{P}^1$. Per genere $1$ è una cubica piana.

::: corollary cor:cdiv-affine (Senza un punto una curva è affine) {lean="none: Mathlib has no Riemann-Roch theorem and no affine varieties among quasi-projective ones, so this corollary has no statement there"}
Sia $p \in C$. Allora $C \setminus \{ p \}$ è una varietà affine.
:::

::: proof
Sia $n = 2g + 1$. Il divisore $np$ è una sezione iperpiana di $C \subseteq \mathbb{P}^r$ nell'embedding $\varphi_{np}$, poiché $np \in |np|$. Quindi $C \setminus \{ p \}$ è un sottoinsieme chiuso del complementare di un iperpiano, che è $\mathbb{A}^r$.
:::

## Genere zero e genere uno

::: proposition prop:cdiv-low-genus (Curve di genere basso) {lean="none: Mathlib has no Riemann-Roch theorem for curves, so the curves of genus 0 and 1 have no statement there"}
Sia $C$ una curva proiettiva liscia di genere $g$.

1. $g = 0$ se e solo se $C \cong \mathbb{P}^1$.
2. Se $g = 1$, allora $C$ è isomorfa a una cubica piana liscia, e $K = 0$ è un divisore canonico.
:::

::: proof
1. La retta ha genere $0$ (@ex:cdiv-genus). Sia $g = 0$ e $p \in C$. Allora per il @cor:cdiv-canonical-degree $l(p) = 2$, quindi esiste una funzione $f \in L(p)$ non costante. Ha un polo semplice, e per il @cor:cdiv-one-pole $C \cong \mathbb{P}^1$.
2. Il divisore $0$ ha grado $2g - 2 = 0$ e $l(0) = 1 = g$. Quindi è canonico (@lem:cdiv-canonical-test). Sia $D = 3p$ per un punto $p$. Poiché $3 = 2g + 1$, $\varphi_D$ immerge $C$ come curva liscia $C' \subseteq \mathbb{P}^2$ le cui sezioni con rette hanno grado $3$. L'ideale primo $I(C')$ non è $0$, quindi contiene una forma irriducibile $F$. L'insieme $V(F)$ è irriducibile di dimensione $1$ (@thm:vdim-hypersurface) e contiene $C'$. Quindi $C' = V(F)$. Per la @prop:tspc-smooth-form, $F$ è una forma liscia. Le sue sezioni con rette hanno grado $\deg F$ (@thm:bzt-bezout), quindi $\deg F = 3$.
:::

Per genere $1$ esistono infinite classi di cubiche lisce. Viceversa, ogni cubica piana liscia ha genere $1$ (@thm:cdiv-plane-genus). Su una curva di genere $1$ con un punto $O$ scelto, i punti corrispondono alle classi di grado $0$ con $p \mapsto p - O$ (@exr:cdiv-cubic-classes). Quindi i punti formano un gruppo.

| Genere | $\deg K$ | Un modello |
| --- | --- | --- |
| $0$ | $-2$ | la retta |
| $1$ | $0$ | una cubica piana liscia, immersa con $3p$ |
| $2$ | $2$ | una curva di grado $5$ in $\mathbb{P}^3$, immersa con $5p$ |
| $3$ | $4$ | una curva di grado $7$ in $\mathbb{P}^4$, immersa con $7p$ |

I modelli nella tabella non sono sempre i più semplici. La sezione successiva mostra che una quartica piana liscia ha genere $3$. Una curva di genere $2$ non ha un modello piano liscio, ma ammette un'applicazione di grado $2$ sulla retta (@exr:cdiv-genus-two).

::: check chk:cdiv-riemann-roch
1. Sia $C$ di genere $3$ e sia $\deg D = 4$. Quali valori può assumere $l(D)$, e per quali $D$ è massimo?
2. Sia $C$ di genere $2$ e sia $p \in C$. Dimostra che $l(2p) = 2$ se e solo se $2p$ è un divisore canonico.
3. Sia $C$ di genere $1$. Calcola $l(D)$ per ogni divisore $D$ su $C$.
:::
