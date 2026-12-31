---
title: Differenziali con singolarità assegnate
source: content/G6-riemann-surfaces/04-hodge-decomposition/06-hodg-singularities.md
source_hash: "90037765"
translator: agent
reviewed_by: ""
---

La proiezione di una forma a gobba dà più dei differenziali armonici. Si comincia con una forma che ha il polo desiderato in un punto ed è troncata lontano da esso. Non è armonica dove viene troncata. Una proiezione trova la correzione (@fig:hodg-bump).

::: figure fig:hodg-bump {fig=g6-hodg-bump width=0.95}
La costruzione per $n = 1$ sul toro quadrato, lungo una retta orizzontale all'altezza $0.12$ sopra $p$. (a) La funzione $\operatorname{Re}(\chi / z)$, che è $\operatorname{Re}(1/z)$ vicino a $p$ e $0$ lontano da $p$. (b) La correzione $\operatorname{Re} u$, una funzione liscia. (c) La differenza è armonica sul toro privato di $p$.
:::

## Poli senza residui

::: theorem thm:hodg-singularities (Differenziali con singolarità assegnate) {lean="none: the proof needs the Hodge decomposition on a surface and the lemma on the logarithmic potential, which Mathlib does not have"}
Sia $X$ una superficie di Riemann, compatta oppure no.

1. Sia $p \in X$, sia $z$ una carta in $p$ con $z(p) = 0$ e sia $n \ge 1$. Esiste una funzione liscia $v$ su $X \setminus \{ p \}$ tale che $\tau = dv$ è un differenziale armonico, che $\tau - d(z^{-n})$ si estende a un differenziale armonico vicino a $p$ e che $\tau$ ha norma finita all'esterno di ogni intorno di $p$.
2. Per $\tau$ come nella parte 1, $\sigma = \frac{1}{2}(\tau + i \star \tau)$ è un differenziale meromorfo su $X$. Il suo unico polo è $p$ e, vicino a $p$, è $d(z^{-n}) = - n \, dz / z^{n + 1}$ più un differenziale olomorfo.
3. Per punti distinti $p \ne q$ di $X$ esiste un differenziale meromorfo su $X$ con poli semplici in $p$ e $q$, con residui $1$ e $-1$, e senza altri poli.
:::

::: proof
1. Sia $r > 0$ abbastanza piccolo perché il disco chiuso $|z| \le r$ stia nella carta. Prendi $\chi \in C^\infty_c(X)$ con supporto in $|z| < r$ e $\chi = 1$ per $|z| \le r/2$. Su $X \setminus \{ p \}$ poni
$$ \theta = d(\chi z^{-n}) , \qquad \eta = \theta - i \star \theta , $$ {#eq:hodg-bump-form}
con $\chi z^{-n} = 0$ fuori dal disco. Per $0 < |z| < r/2$ la forma $\theta = - n z^{-n-1} \, dz$ ha tipo $(1, 0)$, quindi $\star \theta = - i \theta$ e $\eta = 0$. Allora $\eta$, con valore $0$ in $p$, appartiene ad $A^1_c(X)$. Per il @thm:hodg-decomposition
$$ \eta = h + du + e^\star , \qquad u \text{ liscia su } X, \quad e^\star \in E^\star \text{ liscia} . $$
Poni $v = \chi z^{-n} - u$ e $\tau = dv = \theta - du$. Allora $d\tau = 0$. Poiché $\theta = i \star \theta + h + du + e^\star$, si ha anche $\tau = i \star \theta + h + e^\star$, e
$$ d \star \tau = - i \, d\theta + d \star h + d \star e^\star = 0 $$
per la @prop:hodg-smooth-parts. Quindi $\tau$ è armonica. Vicino a $p$, $\tau - d(z^{-n}) = - du$, e lì $d \star du = d \star \eta = 0$ per la stessa proposizione, poiché $\eta = 0$. Quindi $-du$ è armonica vicino a $p$. Infine, $\tau$ differisce da $-du$, una forma di norma finita, solo sul disco $|z| < r$. Sull'insieme compatto $\varepsilon \le |z| \le r$ è liscia, quindi la sua norma fuori da $|z| < \varepsilon$ è finita.
2. Per la @prop:hodg-harmonic-split, $\sigma = \tau^{1, 0}$ è un differenziale olomorfo su $X \setminus \{ p \}$. Vicino a $p$ è la parte di tipo $(1, 0)$ di $d(z^{-n}) - du$, cioè $d(z^{-n})$ meno il differenziale olomorfo $(du)^{1, 0}$.
3. Supponi dapprima che $p$ e $q$ appartengano a una stessa carta, in un disco $|z| < r'$ con $r' < r$ e $|z| \le r$ nella carta, con valori $z(p) = a$ e $z(q) = b$. Per $r' < |z| \le r$ la funzione
$$ \ell(z) = \operatorname{Log} \Big( 1 - \frac{a}{z} \Big) - \operatorname{Log} \Big( 1 - \frac{b}{z} \Big) $$
è olomorfa, poiché $|a/z| < 1$ e $|b/z| < 1$, e $d\ell = \frac{dz}{z - a} - \frac{dz}{z - b}$. Sia $\chi$ una funzione liscia su $X$ che vale $0$ fuori da $|z| < r$ e $1$ per $|z| \le r''$, con $r' < r'' < r$. Poni $\theta = \frac{dz}{z - a} - \frac{dz}{z - b}$ per $|z| \le r''$, $\theta = d(\chi \ell)$ per $r' < |z| \le r$, e $\theta = 0$ altrove. Questa è una forma liscia e chiusa fuori da $p$ e $q$, e $\eta = \theta - i \star \theta$ vale $0$ per $|z| \le r''$. Come nella parte 1, $\tau = \theta - du$ è un differenziale armonico su $X \setminus \{ p, q \}$, e vicino a $p$ e $q$ è $\theta$ più un differenziale armonico. Quindi $\tau^{1, 0}$ è come richiesto.

Per due punti $p$ e $q$ qualsiasi, scegli punti $p = p_0, p_1, \dots, p_k = q$, tutti distinti, con $p_{i-1}$ e $p_i$ in uno stesso disco di carta. Esistono poiché $X$ è connessa. Sia $\sigma_i$ un differenziale come sopra per $p_{i-1}$ e $p_i$. In $p_i$ con $0 < i < k$, i poli semplici di $\sigma_i$ e $\sigma_{i+1}$ hanno residui $-1$ e $1$, quindi si cancellano in $\sigma_1 + \dots + \sigma_k$.
:::

La parte reale $\operatorname{Re} v$ nella parte 1 con $n = 1$ è una funzione armonica su $X \setminus \{ p \}$ che si comporta come $\operatorname{Re}(1/z)$ in $p$. Si chiama *dipolo*, dal potenziale di due cariche opposte vicine. La funzione esiste su ogni superficie di Riemann. Il Capitolo 9 la usa sulle superfici semplicemente connesse, dove $\operatorname{Re} v$ è la parte reale di una funzione olomorfa al di fuori di $p$. La @fig:hodg-opening la mostra su una superficie di genere $2$.

::: definition def:hodg-second-kind (Differenziale del secondo tipo)
Un **differenziale del secondo tipo** su una superficie di Riemann è un differenziale meromorfo che ha almeno un polo e i cui residui sono tutti $0$.
:::

::: lean def:hodg-second-kind
:::

::: definition def:hodg-third-kind (Differenziale del terzo tipo)
Un **differenziale del terzo tipo** su una superficie di Riemann è un differenziale meromorfo con almeno un residuo diverso da $0$.
:::

::: lean def:hodg-third-kind
:::

I differenziali olomorfi sono del primo tipo (@exr:sdf-three-kinds). Il teorema dà, per ogni $p$ e $n \ge 1$, un differenziale del secondo tipo con parte principale $dz/z^{n+1}$ in $p$, cioè $- \sigma / n$. Su una superficie compatta due differenziali con gli stessi poli e le stesse parti principali differiscono per un elemento di $\Omega(X)$. Quindi ognuno di questi differenziali è unico a meno di $g$ parametri.

Per il @thm:sdf-residue-theorem la somma dei residui di un differenziale meromorfo su una superficie compatta vale $0$. Questa è l'unica condizione: dati punti distinti $p_1, \dots, p_k$ e numeri $c_1, \dots, c_k$ con $c_1 + \dots + c_k = 0$, prendi un punto $q$ diverso da questi. La somma di $c_i$ volte il differenziale con residui $1$ in $p_i$ e $-1$ in $q$ ha residui $c_i$, e il suo residuo in $q$ è $0$.

## Due esempi

::: example ex:hodg-second-kind-torus (Il dipolo sul toro quadrato)
Sia $\Lambda = \mathbb{Z} + i \mathbb{Z}$, $n = 1$ e $p = 0$. La serie

$$ \zeta(z) = \frac{1}{z} + \sum_{\lambda \in \Lambda, \; \lambda \ne 0} \Big( \frac{1}{z - \lambda} + \frac{1}{\lambda} + \frac{z}{\lambda^2} \Big) $$

converge uniformemente sugli insiemi compatti al di fuori di $\Lambda$ e soddisfa $\zeta' = - \wp$. Poiché $\wp$ è periodica, $\zeta(z + 1) - \zeta(z) = c_1$ e $\zeta(z + i) - \zeta(z) = c_2$ sono costanti. Integra $\zeta$ lungo il quadrato unitario con centro $0$. L'unico polo interno è $0$, con residuo $1$, e i lati opposti danno $c_1 i - c_2 = 2 \pi i$. Il reticolo è simmetrico rispetto alla moltiplicazione per $i$, e $\zeta(iz) = - i \zeta(z)$ dà $c_2 = - i c_1$. Quindi $c_1 = \pi$ e $c_2 = - i \pi$. Perciò

$$ v(z) = \zeta(z) - \pi \bar z $$

è invariante per $z \mapsto z + 1$ e $z \mapsto z + i$. È una funzione sul toro privato di $0$, e $\tau = dv = - \wp(z) \, dz - \pi \, d\bar z$ è armonico. Vicino a $0$, $\tau - d(1/z)$ è armonico. La parte olomorfa è $\sigma = - \wp \, dz$, un differenziale del secondo tipo. Ha periodi $c_1$ e $c_2$ e non è $df$ per una funzione $f$ sul toro. La @fig:hodg-second-kind mostra le curve di livello di $\operatorname{Re} v$.
:::

::: figure fig:hodg-second-kind {fig=g6-hodg-second-kind width=0.55}
Curve di livello della funzione dipolo $\operatorname{Re} v = \operatorname{Re} \zeta(z) - \pi x$ sul toro quadrato, sul quadrato unitario con centro $p$. Vicino a $p$ sono vicine alle circonferenze per $p$ su cui $\operatorname{Re}(1/z)$ è costante. Sulle linee tratteggiate la funzione vale $0$.
:::

::: example ex:hodg-third-kind-sphere (Terzo tipo sulla sfera)
Su $\mathbb{P}^1$ sia $\sigma = \frac{dz}{z - p} - \frac{dz}{z - q}$ con $p, q \in \mathbb{C}$. Nella carta $w = 1/z$ in $\infty$, $dz = - dw/w^2$ dà $\sigma = - \frac{(p - q) \, dw}{(1 - pw)(1 - qw)}$, quindi $\infty$ non è un polo. Localmente $\sigma = d \log \frac{z - p}{z - q}$. Le curve su cui $\operatorname{Im} \log \frac{z-p}{z-q}$ è costante sono gli archi di circonferenza da $q$ a $p$ nella @fig:hodg-third-kind. Lungo di esse la parte reale $\log |\frac{z-p}{z-q}|$ decresce da $\infty$ in $q$ a $- \infty$ in $p$. Questa è la descrizione di un flusso stazionario di un fluido da una sorgente in $q$ a un pozzo in $p$, con meno il gradiente della parte reale come velocità.
:::

::: figure fig:hodg-third-kind {fig=g6-hodg-third-kind width=0.72}
Le linee di flusso del differenziale del terzo tipo $\frac{dz}{z - p} - \frac{dz}{z - q}$, da $q$ a $p$. Sono archi di circonferenze per $p$ e $q$. Le curve tratteggiate sono le circonferenze su cui $|z - p| / |z - q|$ è costante. Incontrano le linee di flusso ad angolo retto.
:::

::: check chk:hodg-singularities
1. Nella parte 1 della dimostrazione, perché $\eta$ è liscia in $p$ anche se $\theta$ non lo è?
2. Trova la parte principale in $0$ del differenziale del @thm:hodg-singularities per $n = 2$, e un multiplo costante con parte principale $dz/z^3$.
3. Trova un differenziale del terzo tipo su $\mathbb{P}^1$ con residui $1$, $1$ e $-2$ in $0$, $1$ e $\infty$.
:::
