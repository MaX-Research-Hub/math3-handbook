---
title: Il principio del modulo massimo
source: content/N5-complex-analysis/04-integral-formula/06-cif-maximum.md
source_hash: "491a714f"
translator: agent
reviewed_by: ""
---

La proprietà del valor medio @eq:cif-mean-value dice che $f(a)$ è la media di $f$ su ogni piccola circonferenza centrata in $a$. Una media di numeri complessi non ha modulo maggiore del più grande di essi, e coincide con il più grande solo quando sono tutti uguali. Questo porta alla disuguaglianza più usata dell'analisi complessa.

## Il principio

::: theorem thm:cif-maximum-modulus (Principio del modulo massimo)
Sia $U$ una regione e $f$ olomorfa su $U$. Se $|f|$ ha un massimo locale in un punto $a \in U$, allora $f$ è costante su $U$.
:::

::: proof
Sia $|f(z)| \le |f(a)|$ per $z \in D(a, R) \subseteq U$. Per $0 < r < R$, l'@eq:cif-mean-value dà
$$ |f(a)| \le \frac{1}{2\pi} \int_0^{2\pi} |f(a + re^{it})| \, dt \le |f(a)| . $$
Quindi l'integrale centrale è uguale a $|f(a)|$, e la funzione continua $|f(a)| - |f(a + re^{it})| \ge 0$ ha integrale $0$. Si annulla quindi per ogni $t$, e $|f| = |f(a)|$ su ogni circonferenza $C(a, r)$. Dunque $|f|$ è costante sul disco $D(a, R)$, e $f$ è costante su di esso per la @prop:hol-modulus-constant. Per il @thm:cif-identity, $f$ è costante su $U$.
:::

::: lean thm:cif-maximum-modulus
:::

Questo è il **principio del modulo massimo**. Una funzione olomorfa non costante non raggiunge il suo modulo massimo all'interno della sua regione. Per una regione limitata questo indica dove si trova il valore massimo: sul bordo.

::: corollary cor:cif-maximum-boundary (Il massimo sta sul bordo)
Sia $U$ una regione limitata e sia $f$ continua sulla chiusura $\bar U$ e olomorfa su $U$. Allora $|f|$ raggiunge il suo valore massimo su $\bar U$ in un punto del bordo $\partial U$. Se lo raggiunge anche in un punto di $U$, allora $f$ è costante.
:::

::: proof
La chiusura $\bar U$ è chiusa e limitata, quindi compatta (@thm:cpt-heine-borel), e $|f|$ raggiunge il suo valore massimo in un punto $b$ di $\bar U$ (@thm:mcont-extreme-value). Se $b \in U$, allora $|f|$ ha un massimo locale in $b$, e $f$ è costante su $U$ per il @thm:cif-maximum-modulus. Per continuità è costante su $\bar U$, e il valore massimo è raggiunto anche su $\partial U$, che non è vuoto perché $U$ è limitata e $\mathbb{C}$ è connessa.
:::

::: lean cor:cif-maximum-boundary
:::

Quindi una maggiorazione sul bordo è una maggiorazione all'interno: se $|f| \le M$ su $\partial U$, allora $|f| \le M$ su $U$. Così si dimostra la maggior parte delle disuguaglianze per le funzioni olomorfe, dal lemma di Schwarz nel Capitolo 9 ai teoremi di crescita del Capitolo 11.

::: example ex:cif-maximum-square (Il massimo su un quadrato)
Sia $f(z) = z^2 - 1$ sul quadrato chiuso $Q = [-1.5, 1.5]^2$. La @fig:cif-maximum mostra le curve di livello di $|f|$, che sono gli ovali di Cassini $|z - 1||z + 1| = c$. Sul lato $x = 1.5$, $|f|^2 = |2.25 - y^2 - 1 + 3yi|^2 = (1.25 - y^2)^2 + 9y^2$, che cresce con $|y|$. Sul lato $y = 1.5$, $|f|^2 = (x^2 - 3.25)^2 + 9x^2$ cresce con $|x|$, e gli altri due lati sono analoghi per simmetria. Quindi il valore massimo di $|f|$ su $Q$ è nei quattro vertici, $|(1.5 + 1.5i)^2 - 1| = |{-1} + 4.5i| = \sqrt{21.25} \approx 4.61$.
:::

::: figure fig:cif-maximum {fig=n5-cif-maximum width=0.45}
Le curve di livello $|z^2 - 1| = c$ sul quadrato $[-1.5, 1.5]^2$ per $c = 0.5$ (due piccoli ovali attorno a $\pm 1$), $c = 1$ (la lemniscata che passa per $0$), e $c = 1.5$, $2$, $3$. Il valore massimo $4.61$ di $|z^2 - 1|$ sul quadrato è nei quattro vertici, segnati con dei punti. Il valore minimo $0$ è negli zeri $\pm 1$, all'interno.
:::

## Il principio del modulo minimo

Il valore minimo di $|f|$ può stare all'interno della regione, come mostrano gli zeri $\pm 1$ nella @fig:cif-maximum. Se $f$ non ha zeri, il principio applicato a $1/f$ esclude questa possibilità.

::: corollary cor:cif-minimum-modulus (Principio del modulo minimo)
Sia $U$ una regione e $f$ olomorfa su $U$ senza zeri in $U$. Se $|f|$ ha un minimo locale in un punto di $U$, allora $f$ è costante.
:::

::: proof
La funzione $1/f$ è olomorfa su $U$, e $|1/f|$ ha un massimo locale dove $|f|$ ha un minimo locale. Applica il @thm:cif-maximum-modulus.
:::

::: lean cor:cif-minimum-modulus
:::

Il principio del minimo fornisce una seconda dimostrazione del @thm:cif-fta. Sia $p$ un polinomio non costante. Poiché $|p(z)| \to \infty$ per $|z| \to \infty$, il valore minimo di $|p|$ su un disco chiuso grande viene raggiunto al suo interno. Per il @cor:cif-minimum-modulus, $p$ deve avere uno zero in quel punto.

La parte reale di $f$ obbedisce allo stesso principio. Se $u = \operatorname{Re} f$ avesse un massimo locale in $a$, allora anche $|e^f| = e^u$ ne avrebbe uno, e $e^f$ sarebbe costante, quindi $f$ sarebbe costante nella regione. Il Capitolo 8 dimostra il principio del massimo per tutte le funzioni armoniche.

::: check chk:cif-maximum
1. Trova il valore massimo di $|e^z|$ sul quadrato chiuso $[0, 1] \times [0, 1]$, e dove viene raggiunto.
2. Sia $f$ olomorfa in un intorno di $\bar{\mathbb{D}}$, con $|f| \le 1$ sulla circonferenza e $f(0) = 1$. Dimostra che $f = 1$.
3. Trova una funzione olomorfa su $\mathbb{D}$ e continua su $\bar{\mathbb{D}}$ il cui modulo ha un minimo locale in $0$, e spiega perché ciò non contraddice il @cor:cif-minimum-modulus.
:::
