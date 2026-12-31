---
title: Il teorema di Stokes
source: content/G4-manifolds/09-integration-stokes/05-stk-stokes.md
source_hash: "01cf15f9"
translator: agent
reviewed_by: ""
---

Il teorema fondamentale del calcolo integrale dice che $\int_a^b f'(t) \, dt = f(b) - f(a)$. Leggilo con le forme: $f' \, dt = df$ è una $1$-forma sull'intervallo orientato $M = [a, b]$, e il suo bordo è il punto $b$ con segno $+1$ e il punto $a$ con segno $-1$ (@sec:stk-volume-forms). Quindi il secondo membro è l'integrale della $0$-forma $f$ su $\partial M$, e
$$ \int_M df = \int_{\partial M} f . $$
Il teorema di Stokes dice lo stesso in ogni dimensione.

::: theorem thm:stk-stokes (Teorema di Stokes) {lean="none: Mathlib has no Stokes theorem on manifolds"}
Sia $M$ una varietà orientata di dimensione $n \ge 1$ con bordo, e dai a $\partial M$ l'orientamento del bordo. Per ogni $(n - 1)$-forma $\omega$ su $M$ a supporto compatto,
$$ \int_M d\omega = \int_{\partial M} \omega . $$ {#eq:stk-stokes}
Se $\partial M$ è vuoto, il secondo membro è $0$.
:::

Il secondo membro è l'integrale di $\iota^*\omega$ per l'inclusione $\iota \colon \partial M \to M$. Questo è il **teorema di Stokes per le varietà**. La dimostrazione tratta prima il semispazio, dove è il teorema fondamentale del calcolo integrale in ogni variabile (@fig:stk-half-space), e poi passa a $M$ con le carte e di una partizione dell'unità.

::: figure fig:stk-half-space {fig=g4-stk-half-space width=1.0}
La dimostrazione nel semispazio $\mathbb{H}^2 = \{y \ge 0\}$. (a) Una forma a supporto compatto in $(-R, R) \times [0, R)$, l'interno del rettangolo $[-R, R] \times [0, R]$ rispetto a $\mathbb{H}^2$. Gli integrali di $\partial_x \omega_1$ lungo le rette orizzontali sono $0$, poiché il coefficiente si annulla nei due estremi. (b) Lungo ogni retta verticale l'integrale di $\partial_y \omega_2$ è $-\omega_2(x, 0)$, il valore in basso. (c) Ciò che resta è l'integrale di $\omega$ lungo la retta di bordo, percorsa da sinistra a destra, che è l'orientamento del bordo dell'@eq:stk-half-space-boundary per $n = 2$.
:::

::: proof
1. Sia $M = \mathbb{H}^n$, e scrivi $\omega = \sum_{i=1}^n \omega_i \, dx^1 \wedge \dots \wedge \widehat{dx^i} \wedge \dots \wedge dx^n$, dove il cappello significa che $dx^i$ è omesso. Allora
$$ d\omega = \sum_{i=1}^n (-1)^{i-1} \frac{\partial \omega_i}{\partial x^i} \, dx^1 \wedge \dots \wedge dx^n . $$
Supponi che il supporto di $\omega$ sia contenuto nell'interno $(-R, R)^{n-1} \times [0, R)$ della scatola $Q = [-R, R]^{n-1} \times [0, R]$ rispetto a $\mathbb{H}^n$. Integra il termine $i$-esimo su $Q$ per il teorema di Fubini, prima rispetto a $x^i$. Per $i < n$ l'integrale interno è $\omega_i(\dots, R, \dots) - \omega_i(\dots, -R, \dots) = 0$. Per $i = n$ è $\omega_n(x', R) - \omega_n(x', 0) = -\omega_n(x', 0)$, con $x' = (x^1, \dots, x^{n-1})$. Quindi
$$ \int_{\mathbb{H}^n} d\omega = (-1)^{n-1} \cdot \Big( -\int_{\mathbb{R}^{n-1}} \omega_n(x', 0) \, dx' \Big) = (-1)^n \int_{\mathbb{R}^{n-1}} \omega_n(x', 0) \, dx' . $$
Su $\partial \mathbb{H}^n$ si ha $x^n = 0$, quindi $\iota^* dx^n = 0$, e $\iota^*\omega = \omega_n(x', 0) \, dx^1 \wedge \dots \wedge dx^{n-1}$. Per l'@eq:stk-half-space-boundary l'orientamento del bordo è $(-1)^n$ volte quello standard, quindi $\int_{\partial \mathbb{H}^n} \omega$ è lo stesso numero. Su $\mathbb{R}^n$ lo stesso calcolo non ha termine di bordo, e $\int_{\mathbb{R}^n} d\omega = 0$.
2. Supponi che il supporto di $\omega$ sia contenuto nel dominio $U$ di una carta $x$ con segno $\epsilon$, a valori in $\mathbb{R}^n$ o in $\mathbb{H}^n$. Prolunga $(x^{-1})^*\omega$ con $0$. Il pullback commuta con $d$ (@thm:dfm-pullback-d), quindi $\int_M d\omega = \epsilon \int d\big((x^{-1})^*\omega\big)$. La carta manda i vettori uscenti in vettori uscenti. Se $\epsilon = 1$ conserva l'orientamento, quindi la sua restrizione a $U \cap \partial M$ conserva gli orientamenti del bordo. Se $\epsilon = -1$ inverte tutti e due gli orientamenti. La parte 1 dà $\epsilon \int d\big((x^{-1})^*\omega\big) = \epsilon \int_{\partial \mathbb{H}^n} (x^{-1})^*\omega = \int_{\partial M} \omega$, e $0$ per una carta interna, il cui dominio non incontra $\partial M$.
3. In generale, prendi una partizione dell'unità $\{\rho_\alpha\}$ per un atlante di carte positive o negative. Solo un numero finito di $\rho_\alpha \omega$ non è $0$, e ognuna ha supporto in una carta. Poiché $\omega = \sum_\alpha \rho_\alpha \omega$ e $d$ è lineare, la parte 2 dà $\int_M d\omega = \sum_\alpha \int_M d(\rho_\alpha \omega) = \sum_\alpha \int_{\partial M} \rho_\alpha \omega = \int_{\partial M} \omega$.
:::

La dimostrazione richiede solo il teorema fondamentale del calcolo integrale e i conti con gli orientamenti. Il lavoro è nelle definizioni di $d$, dell'orientamento del bordo e dell'integrale.

## Angoli

Il cubo $[0, 1]^3$ e il cilindro pieno non sono sottovarietà lisce con bordo di $\mathbb{R}^3$: vicino a uno spigolo non sono l'immagine di un insieme aperto di $\mathbb{H}^3$ con un diffeomorfismo di $\mathbb{R}^3$. Sono varietà con angoli, con carte su insiemi aperti del quadrante $\{x^{n-1} \ge 0, \ x^n \ge 0\}$ o quadranti simili. Il teorema di Stokes vale per loro, con $\partial M$ l'unione delle facce lisce, ognuna con l'orientamento del bordo. Gli spigoli formano un insieme di misura nulla in $\partial M$ e non contano. Non diamo la dimostrazione, che è quella qui sopra con un quadrante nella parte 1 [@lee2013, Teorema 16.25]. L'@exr:stk-square-corners tratta il caso del quadrato. Il teorema per i cubi, il @thm:stokes-cube di N2, è un caso particolare.

## Prime conseguenze

::: proposition prop:stk-exact-zero (Le forme esatte hanno integrale nullo) {lean="none: the statement uses the integral of a form over a manifold, which this library has not defined yet"}
Sia $M$ una varietà compatta orientata senza bordo, di dimensione $n$. Se $\omega = d\eta$ è una $n$-forma esatta, allora $\int_M \omega = 0$. Se $M$ ha bordo e $\eta$ è una $(n - 1)$-forma chiusa su $M$, allora $\int_{\partial M} \eta = 0$.
:::

::: proof
I due enunciati seguono dall'@eq:stk-stokes: nel primo caso $\partial M$ è vuoto, e nel secondo caso $d\eta = 0$.
:::

La forma d'area $\omega$ di $S^2$ è chiusa (@prop:dfm-area-form-closed), e $\int_{S^2} \omega = 4\pi$ (@prop:stk-sphere-area). Quindi $\omega$ non è esatta, come promesso nel Capitolo 8. Allo stesso modo l'@eq:stk-angle-integral dà una seconda dimostrazione del fatto che $d\theta$ su $S^1$ non è esatta, e $d\theta \wedge d\varphi$ su $T^2$ non è esatta poiché il suo integrale è $4\pi^2$. L'integrale di una $n$-forma su una varietà compatta orientata senza bordo non cambia se alla forma si aggiunge una forma esatta. Il Capitolo 10 trasforma questo fatto in un enunciato sulla coomologia di de Rham.

::: proposition prop:stk-no-retraction (Nessuna retrazione sul bordo) {lean="none: the proof needs the Stokes theorem on manifolds, which Mathlib does not have"}
Sia $M$ una varietà compatta orientabile con bordo non vuoto. Non esiste un'applicazione liscia $r \colon M \to \partial M$ con $r(p) = p$ per ogni $p \in \partial M$.
:::

::: proof
Orienta $M$, e dai a $\partial M$ l'orientamento del bordo. Prendi una forma di volume positiva $\mu$ su $\partial M$ (@thm:stk-volume-form-orientable). Allora $\int_{\partial M} \mu > 0$ per il @thm:stk-integral-well-defined, poiché $\partial M$ non è vuoto. Per $n = 1$, $\partial M$ è un insieme finito di punti con segni. Lì prendi come $\mu$ la funzione uguale al segno in ogni punto, e $\int_{\partial M} \mu$ è il numero dei punti. Supponi che $r$ esista. La forma $r^*\mu$ su $M$ soddisfa $d(r^*\mu) = r^* d\mu = 0$, poiché $d\mu$ è una $n$-forma sulla varietà $\partial M$ di dimensione $n - 1$. Per il teorema di Stokes e $r \circ \iota = \mathrm{id}$,
$$ 0 = \int_M d(r^*\mu) = \int_{\partial M} \iota^* r^*\mu = \int_{\partial M} \mu > 0 , $$
una contraddizione.
:::

Il Capitolo 4 ha dimostrato questo per la palla chiusa con il grado modulo $2$ (@prop:pou-no-retraction), e ne ha dedotto il teorema del punto fisso di Brouwer. Qui un integrale sostituisce il conteggio.

::: check chk:stk-stokes
1. Verifica l'@eq:stk-stokes per $M = [0, 2\pi]$ e $\omega = \sin t$.
2. Sia $\omega = -y \, dx$ sul disco unitario chiuso. Calcola i due membri dell'@eq:stk-stokes.
3. La @prop:stk-exact-zero dimostra che $x \, dy - y \, dx$ ristretta a $S^1$ non è esatta?
:::
