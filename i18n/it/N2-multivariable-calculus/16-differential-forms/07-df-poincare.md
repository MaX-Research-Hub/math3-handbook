---
title: Il lemma di Poincaré
source: content/N2-multivariable-calculus/16-differential-forms/07-df-poincare.md
source_hash: "43d33c31"
translator: agent
reviewed_by: ""
---

Ogni forma esatta è chiusa. Questa sezione si chiede se vale il viceversa. La risposta dipende dalla forma dell'insieme $U$, come già accadeva per i campi chiusi nel Capitolo 12.

## Una forma chiusa che non è esatta

Su $U = \mathbb{R}^2 \setminus \{\mathbf{0}\}$, sia $d\theta$ la 1-forma del campo angolare della @def:angle-field:
$$ d\theta = \frac{-y \, dx + x \, dy}{x^2 + y^2} . $$ {#eq:df-angle-form}
Il nome dice che vicino a ogni punto è il differenziale di un angolo polare $\theta$. È chiusa: $d(d\theta) = \big( \partial_x \frac{x}{x^2 + y^2} + \partial_y \frac{y}{x^2 + y^2} \big) \, dx \wedge dy = 0$. Non è esatta. Sia $c(t) = (\cos 2\pi t, \sin 2\pi t)$ la circonferenza unitaria come 1-cubo singolare. Allora $\int_c d\theta = \int_0^1 2\pi \, dt = 2\pi$. Se $d\theta = df$ per una funzione $f$ su $U$, allora il @thm:stokes-cube darebbe $\int_c df = f(c(1)) - f(c(0)) = 0$, poiché $c(1) = c(0)$. Questa è la @prop:angle-form-not-exact nel linguaggio delle forme. La @fig:df-closed-not-exact disegna $d\theta$ con le sue linee di livello, come nella @fig:df-one-form-levels. Le linee di livello sono raggi che partono dall'origine, e non si uniscono nelle curve di livello di un'unica funzione su $U$.

::: figure fig:df-closed-not-exact {fig=n2-closed-not-exact width=0.55}
La forma angolare $d\theta$ sul piano privato dell'origine, disegnata come i raggi $\theta = 2\pi j / 16$. Vicino a ogni punto i raggi sono le linee di livello di un angolo polare. La circonferenza unitaria attraversa tutti e 16 i raggi, e $\int d\theta = 2\pi$ lungo la circonferenza. Una funzione $\theta$ con $d\theta$ come differenziale crescerebbe di $2\pi$ lungo la circonferenza, quindi avrebbe un salto da qualche parte, come lungo il raggio tratteggiato.
:::

## Insiemi stellati

Ricordiamo dalla @def:star-shaped che $U$ è stellato rispetto a $\mathbf{c}$ se il segmento da $\mathbf{c}$ a ogni punto di $U$ appartiene a $U$. Portiamo $\mathbf{c}$ nell'origine. Per una $k$-forma $\omega$ su $U$ con $k \ge 1$, definiamo la $(k - 1)$-forma $K\omega$ mediante
$$ (K\omega)(\mathbf{x})(\mathbf{v}_1, \dots, \mathbf{v}_{k-1}) = \int_0^1 t^{k-1} \, \omega(t\mathbf{x})(\mathbf{x}, \mathbf{v}_1, \dots, \mathbf{v}_{k-1}) \, dt . $$ {#eq:df-cone}
Per $k = 1$, $K\omega(\mathbf{x}) = \int_0^1 \omega(t\mathbf{x})(\mathbf{x}) \, dt$ è l'integrale di $\omega$ lungo il segmento da $\mathbf{0}$ a $\mathbf{x}$, il potenziale dell'@eq:li-poincare. Per $k$ maggiore c'è un'immagine, la costruzione con il cono della @fig:df-star-shaped-homotopy. Sia $s$ un $(k - 1)$-cubo singolare in $U$, e sia $C(t, \mathbf{u}) = t \, s(\mathbf{u})$ il cono su $s$ con vertice nell'origine, un $k$-cubo singolare. La derivata di $C$ manda $\mathbf{e}_1$ in $s(\mathbf{u})$ e gli altri vettori della base in $t$ volte le derivate parziali di $s$. Per l'@eq:df-pullback-value questo dà $\int_s K\omega = \int_C \omega$. Quindi $K\omega$ misura un pezzo di dimensione $k - 1$ tramite l'integrale di $\omega$ sul cono costruito su quel pezzo.

::: figure fig:df-star-shaped-homotopy {fig=n2-star-shaped-homotopy width=0.6}
Un insieme stellato rispetto all'origine, una curva $s$ al suo interno, e il cono $C(t, u) = t \, s(u)$ su $s$, riempito dai segmenti dall'origine ai punti di $s$. L'operatore $K$ dell'@eq:df-cone trasforma una 2-forma $\omega$ nella 1-forma il cui integrale lungo $s$ è l'integrale di $\omega$ sul cono.
:::

::: theorem thm:poincare-lemma-forms (Lemma di Poincaré) {lean="none: the proof needs differentiation under the integral sign for the operator K, and it is long"}
Sia $U \subseteq \mathbb{R}^n$ aperto e stellato rispetto a $\mathbf{0}$, e sia $\omega$ una $k$-forma su $U$ con $k \ge 1$. Allora
$$ \omega = d(K\omega) + K(d\omega) . $$ {#eq:df-homotopy-formula}
In particolare, ogni $k$-forma chiusa su $U$ è esatta: $\omega = d(K\omega)$.
:::

Non dimostriamo qui la formula. Per $k = 1$ è il @thm:poincare-lemma del Capitolo 12, e l'@exr:df-poincare-one riscrive quella dimostrazione con le forme. Il caso di $k$ generale è l'@exr:df-poincare-k. La dimostrazione deriva sotto il segno di integrale nell'@eq:df-cone, come nel Capitolo 12, e l'unica novità è il conteggio dei segni.

In $\mathbb{R}^3$, con il dizionario della @fig:df-forms-table, il lemma dà tre enunciati su un aperto stellato. Un campo con rotore $\mathbf{0}$ è un gradiente. Un campo con divergenza 0 è il rotore di un campo, il suo potenziale vettoriale, che estende la @prop:sg-vector-potential dalle scatole agli insiemi stellati. Ogni funzione è la divergenza di un campo, perché ogni 3-forma su $\mathbb{R}^3$ è chiusa.

## Dove sono i buchi

Su un insieme che non è stellato, una forma chiusa non è sempre esatta. La forma angolare lo mostra per il piano privato di un punto. In $\mathbb{R}^3 \setminus \{\mathbf{0}\}$ la forma di flusso del campo inversamente proporzionale al quadrato della distanza $\mathbf{x} / \lVert \mathbf{x} \rVert^3$ è chiusa, poiché il campo ha divergenza 0. Ma il suo flusso attraverso la sfera unitaria è $4\pi$ (@ex:surf-inverse-square), e l'@exr:df-sphere-not-exact mostra che non è esatta. Le $k$-forme chiuse su un insieme, a meno di quelle esatte, ne misurano i buchi di dimensione $k$. Il volume G4, *Varietà*, si basa su questa idea: definisce forme sugli spazi curvi, dimostra il teorema di Stokes per le varietà con bordo, e calcola questi spazi di forme per le sfere e i tori.

::: check chk:df-poincare
1. Sia $\omega = dx \wedge dy$ su $\mathbb{R}^2$. Usa l'@eq:df-cone per calcolare $K\omega$, e verifica che $d(K\omega) = \omega$.
2. Sia $U$ il piano privato della semiretta chiusa $\{(x, 0) : x \le 0\}$. La forma $d\theta$ è esatta su $U$? Trova una funzione $f$ con $df = d\theta$ su $U$, oppure spiega perché non esiste.
:::
