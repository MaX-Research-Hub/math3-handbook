---
title: Serie di Laurent
source: content/N5-complex-analysis/05-laurent/01-laur-annulus.md
source_hash: "a97080ea"
translator: agent
reviewed_by: ""
---

Una serie di potenze converge su un disco. Una serie in potenze negative di $z - a$ è una serie di potenze in $w = 1/(z - a)$, quindi converge all'esterno di un disco. Una serie con entrambi i tipi di potenze converge dove convergono entrambe le parti, e questo insieme è una corona circolare.

## Corone circolari e serie di Laurent

::: definition def:laur-annulus (Corona circolare)
Sia $a \in \mathbb{C}$ e $0 \le r < R \le \infty$. La **corona circolare** di centro $a$ e raggi $r$ e $R$ è l'insieme aperto
$$ A(a; r, R) = \{ z \in \mathbb{C} : r < |z - a| < R \} . $$
:::

::: lean def:laur-annulus
:::

Per $r = 0$ la corona circolare è il disco privato del centro $D'(a, R) = D(a, R) \setminus \{a\}$. Per $R = \infty$ è l'esterno del disco chiuso $\bar D(a, r)$, e $A(a; 0, \infty)$ è il piano privo del punto $a$.

::: definition def:laur-laurent-series (Serie di Laurent)
Una **serie di Laurent** di centro $a$ è una serie
$$ \sum_{n = -\infty}^{\infty} c_n (z - a)^n $$ {#eq:laur-series}
con coefficienti complessi $c_n$, $n \in \mathbb{Z}$. Converge in $z$ quando le due serie $\sum_{n \ge 0} c_n (z - a)^n$ e $\sum_{n \ge 1} c_{-n} (z - a)^{-n}$ convergono entrambe, e allora la sua somma è la somma delle due somme.
:::

::: lean def:laur-laurent-series
:::

Le due parti sono la parte a esponenti non negativi e la parte a esponenti negativi della serie. Sia $1/R = \limsup |c_n|^{1/n}$ e $r = \limsup |c_{-n}|^{1/n}$, con i limiti calcolati per $n \to \infty$. Per la formula di Cauchy e Hadamard (@thm:cps-cauchy-hadamard), la parte a esponenti non negativi converge assolutamente per $|z - a| < R$ e diverge per $|z - a| > R$. La parte a esponenti negativi è la serie di potenze $\sum_{n \ge 1} c_{-n} w^n$ con $w = 1/(z - a)$, e il suo raggio è $1/r$. Quindi converge assolutamente per $|z - a| > r$ e diverge per $|z - a| < r$.

Se $r < R$, la serie di Laurent converge assolutamente sulla corona circolare $A(a; r, R)$, e uniformemente su ogni corona circolare chiusa $\rho_1 \le |z - a| \le \rho_2$ con $r < \rho_1 \le \rho_2 < R$. Ciascuna parte ha una somma olomorfa, per il @thm:cps-holomorphic e la regola della catena. Quindi la somma di una serie di Laurent è olomorfa sulla sua corona circolare di convergenza. All'esterno della corona circolare chiusa diverge. Se $r > R$ non converge in nessun punto, e se $r = R$ può convergere solo sulla circonferenza $|z - a| = r$.

::: example ex:laur-geometric (Una serie con entrambe le parti)
La serie $\sum_{n \ge 1} z^{-n} 2^{-n} + \sum_{n \ge 0} z^n 3^{-n}$ ha $r = 1/2$ e $R = 3$. Sulla corona circolare $1/2 < |z| < 3$ entrambe le serie geometriche convergono, e la somma è
$$ \frac{1/(2z)}{1 - 1/(2z)} + \frac{1}{1 - z/3} = \frac{1}{2z - 1} + \frac{3}{3 - z} . $$
La somma è una funzione razionale con poli in $1/2$ e $3$, sulle due circonferenze che delimitano la corona circolare.
:::

## Il teorema di Laurent

Il viceversa è il teorema principale della sezione. Ogni funzione olomorfa su una corona circolare è la somma di una serie di Laurent su di essa. La dimostrazione parte dalla formula di Cauchy per due circonferenze, @eq:cif-annulus, e sviluppa ogni integrale in una serie geometrica, come nel Capitolo 4 per una circonferenza. La @fig:laur-two-circles mostra le due circonferenze.

::: figure fig:laur-two-circles {fig=n5-laur-two-circles width=0.5}
La corona circolare $A(a; r, R)$ con $r = 1$ e $R = 3$, le circonferenze $C(a, \rho_1)$ e $C(a, \rho_2)$ con $\rho_1 = 1.5$ e $\rho_2 = 2.5$, e un punto $z$ con $|z - a| = 2$ tra loro. Sulla circonferenza esterna $|z - a| / |\zeta - a| = 0.8$, e su quella interna $|\zeta - a| / |z - a| = 0.75$. Entrambi i rapporti sono minori di $1$, quindi entrambe le serie geometriche convergono.
:::

::: theorem thm:laur-laurent (Teorema di Laurent) {lean="none: Mathlib has no Laurent expansion on an annulus"}
Sia $f$ olomorfa sulla corona circolare $A = A(a; r, R)$. Allora
$$ f(z) = \sum_{n = -\infty}^{\infty} c_n (z - a)^n \quad (z \in A), \qquad c_n = \frac{1}{2\pi i} \oint_{C(a, \rho)} \frac{f(\zeta)}{(\zeta - a)^{n + 1}} \, d\zeta , $$ {#eq:laur-coefficients}
dove $\rho$ è un raggio qualsiasi con $r < \rho < R$. I coefficienti non dipendono da $\rho$. La serie converge assolutamente su $A$, e uniformemente su ogni corona circolare chiusa $\rho_1 \le |z - a| \le \rho_2$ con $r < \rho_1 \le \rho_2 < R$.
:::

::: proof
Per ogni $n$ la funzione $\zeta \mapsto f(\zeta) (\zeta - a)^{-n - 1}$ è olomorfa su $A$. Per l'@eq:cint-annulus i suoi integrali lungo due circonferenze in $A$ di centro $a$ sono uguali, quindi $c_n$ non dipende da $\rho$.

Sia $z \in A$, e scegli $\rho_1$ e $\rho_2$ con $r < \rho_1 < |z - a| < \rho_2 < R$. Scrivi $C_1 = C(a, \rho_1)$ e $C_2 = C(a, \rho_2)$. Per l'@eq:cif-annulus, con $a$ al posto di $c$,
$$ f(z) = \frac{1}{2\pi i} \oint_{C_2} \frac{f(\zeta)}{\zeta - z} \, d\zeta - \frac{1}{2\pi i} \oint_{C_1} \frac{f(\zeta)}{\zeta - z} \, d\zeta . $$
Su $C_2$ sia $q_2 = |z - a| / \rho_2 < 1$. La serie geometrica
$$ \frac{1}{\zeta - z} = \frac{1}{\zeta - a} \cdot \frac{1}{1 - \frac{z - a}{\zeta - a}} = \sum_{n = 0}^{\infty} \frac{(z - a)^n}{(\zeta - a)^{n + 1}} $$
ha termini di modulo al più $q_2^n/\rho_2$. Moltiplica per $f(\zeta)$, che è limitata su $C_2$. Il criterio di Weierstrass dà la convergenza uniforme su $C_2$, quindi possiamo integrare termine a termine (@prop:cint-uniform-limit). Il primo integrale diventa $\sum_{n \ge 0} c_n (z - a)^n$.

Su $C_1$ sia $q_1 = \rho_1 / |z - a| < 1$. Ora sviluppiamo in potenze di $(\zeta - a)/(z - a)$:
$$ -\frac{1}{\zeta - z} = \frac{1}{z - a} \cdot \frac{1}{1 - \frac{\zeta - a}{z - a}} = \sum_{m = 1}^{\infty} \frac{(\zeta - a)^{m - 1}}{(z - a)^m} . $$
I termini hanno modulo al più $q_1^{m-1}/|z - a|$ e la serie converge uniformemente su $C_1$. Integra ancora termine a termine. Il secondo termine diventa
$$ \sum_{m = 1}^{\infty} (z - a)^{-m} \, \frac{1}{2\pi i} \oint_{C_1} f(\zeta) (\zeta - a)^{m - 1} \, d\zeta = \sum_{m = 1}^{\infty} c_{-m} (z - a)^{-m} . $$
Così la serie di Laurent converge a $f(z)$ in ogni punto di $A$. Allora le sue due parti convergono su tutto $A$, quindi i raggi nella discussione dopo la @def:laur-laurent-series soddisfano $1/\limsup |c_n|^{1/n} \ge R$ e $\limsup |c_{-n}|^{1/n} \le r$. La convergenza assoluta e uniforme segue da quella discussione.
:::

La formula @eq:laur-coefficients per $n \ge 0$ somiglia alla formula @eq:cif-coefficients per i coefficienti di Taylor. Ma $c_n$ non è $f^{(n)}(a)/n!$, poiché $f$ può non essere definita in $a$. Se $f$ è olomorfa sull'intero disco $D(a, R)$, allora per $n \le -1$ la funzione integranda $f(\zeta)(\zeta - a)^{-n-1}$ è olomorfa sul disco, e il teorema di Cauchy dà $c_n = 0$. Allora la serie di Laurent è la serie di Taylor.

## Unicità e grandezza dei coefficienti

::: proposition prop:laur-uniqueness (Unicità della serie di Laurent) {lean="none: needs the uniform convergence of a Laurent series on circles and an integration term by term; the proof is long"}
Sia $\sum_{n \in \mathbb{Z}} b_n (z - a)^n$ convergente a $f(z)$ in ogni punto della corona circolare $A(a; r, R)$. Allora $b_n = c_n$ per ogni $n$, con $c_n$ come nell'@eq:laur-coefficients.
:::

::: proof
La serie converge su $A$, quindi come sopra converge uniformemente su ogni circonferenza $C(a, \rho)$ con $r < \rho < R$. Moltiplica per $(z - a)^{-k-1}$, che è limitata sulla circonferenza, e integra termine a termine. Per la @prop:cint-circle-powers solo il termine con $n - k - 1 = -1$ dà un integrale non nullo, e
$$ \frac{1}{2\pi i} \oint_{C(a, \rho)} \frac{f(z)}{(z - a)^{k + 1}} \, dz = \sum_{n} b_n \, \frac{1}{2\pi i} \oint_{C(a, \rho)} (z - a)^{n - k - 1} \, dz = b_k . $$
:::

Quindi ogni metodo che produce una serie di Laurent di $f$ sulla corona circolare produce proprio quella serie. La sezione successiva usa questo fatto per calcolare la serie a partire da serie di potenze note, senza integrali.

I coefficienti soddisfano le stime di Cauchy, ora per $n$ positivi e negativi.

::: proposition prop:laur-coefficients (Stime per i coefficienti)
Sia $f$ olomorfa su $A(a; r, R)$, sia $r < \rho < R$, e sia $M(\rho)$ il valore massimo di $|f|$ su $C(a, \rho)$. Allora per ogni $n \in \mathbb{Z}$,
$$ |c_n| \le \frac{M(\rho)}{\rho^n} . $$ {#eq:laur-estimate}
:::

::: proof
La circonferenza ha lunghezza $2\pi\rho$, e su di essa $|f(\zeta) (\zeta - a)^{-n-1}| \le M(\rho) \rho^{-n-1}$. Applica la stima con la lunghezza (@thm:cint-estimate) all'@eq:laur-coefficients.
:::

::: lean prop:laur-coefficients
:::

Per $n < 0$ la maggiorazione è $M(\rho) \rho^{|n|}$, che è piccola quando $\rho$ è piccolo e $M(\rho)$ resta limitato. Questa è l'idea del teorema di Riemann nella @sec:laur-classification.

::: pitfall pit:laur-which-annulus (Una funzione ha molte serie di Laurent)
Una serie di Laurent appartiene a una corona circolare, non a una funzione. La funzione $1/(z(z - 1))$ ha una serie di Laurent su $0 < |z| < 1$ e un'altra su $|z| > 1$, come mostra la sezione successiva. L'unicità vale su ogni corona circolare, non tra corone diverse.
:::

::: check chk:laur-annulus
1. Dove converge $\sum_{n \in \mathbb{Z}} 2^{-|n|} z^n$? Trova la sua somma.
2. Sia $f$ olomorfa su $A(0; 1, 3)$ con $|f| \le 5$ su di essa. Dimostra che $|c_n| \le 5 \cdot 2^{-n}$ per ogni $n$.
3. Perché una serie di Laurent non può convergere su $|z| < 1$ e anche su $|z| > 2$ senza convergere su $1 < |z| < 2$?
:::
