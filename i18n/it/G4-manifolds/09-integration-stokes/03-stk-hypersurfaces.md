---
title: Ipersuperfici orientabili
source: content/G4-manifolds/09-integration-stokes/03-stk-hypersurfaces.md
source_hash: "cbe748e0"
translator: agent
reviewed_by: ""
---

La sfera e il toro in $\mathbb{R}^3$ hanno una normale unitaria esterna, e ogni superficie chiusa che sappiamo costruire nello spazio sembra averne una. Il nastro di Möbius di N2 non ha una normale continua, ma ha un bordo. Questa sezione dimostra che ogni ipersuperficie compatta di $\mathbb{R}^n$ senza bordo è orientabile, e che divide $\mathbb{R}^n$ in un interno e un esterno. Lo strumento è il conteggio modulo $2$ del Capitolo 4.

## Campi normali

Un'ipersuperficie di $\mathbb{R}^n$ è una sottovarietà regolare $M$ di dimensione $n - 1$ (@def:sie-embedded-submanifold). In ogni $p \in M$ la retta normale $(T_pM)^\perp$ ha due versori. Un versore $\nu$ normale a $T_pM$ orienta $T_pM$: una base $(v_1, \dots, v_{n-1})$ è positiva se $(\nu, v_1, \dots, v_{n-1})$ è una base positiva di $\mathbb{R}^n$. Le due normali unitarie danno i due orientamenti di $T_pM$.

::: proposition prop:stk-level-set-orientable (Campi normali e insiemi di livello) {lean="none: this library has orientations and volume forms, but not this result"}
1. Un'ipersuperficie $M \subseteq \mathbb{R}^n$ con un campo di normali unitarie continuo $N$ è orientabile, e $\mu = (i_N \, dx^1 \wedge \dots \wedge dx^n)|_M$ è una forma di volume positiva se $N$ è liscio.
2. Se $c$ è un valore regolare di una funzione liscia $f \colon U \to \mathbb{R}$ su un insieme aperto $U \subseteq \mathbb{R}^n$, allora l'insieme di livello $f^{-1}(c)$ è orientabile, con la normale $N = \nabla f / |\nabla f|$.
:::

::: proof
1. Vicino a ogni punto, una carta adattata (@thm:sie-slice-chart) fornisce una carta di $M$ con dominio connesso. Su di essa $\det(N, \partial_1, \dots, \partial_{n-1})$ è continua e non è mai $0$, quindi ha un solo segno, e la carta è positiva o negativa. Così l'orientamento puntuale data da $N$ è continua. La forma $\mu$ ha il valore $\det(N, v_1, \dots, v_{n-1})$ su una base di $T_pM$, che è positiva sulle basi positive.
2. L'insieme di livello è un'ipersuperficie (@thm:sie-regular-level-set) con spazi tangenti $\ker df_p = (\nabla f(p))^\perp$. Quindi $N$ è un campo di normali unitarie liscio, e si applica la parte 1.
:::

La sfera $S^{n-1} = f^{-1}(1)$ per $f(x) = |x|^2$ ha $N(p) = p$, l'orientamento esterno. Il toro di rotazione è l'insieme di livello $(\sqrt{x^2 + y^2} - R)^2 + z^2 = r^2$, che per $0 < r < R$ è regolare sull'aperto ottenuto togliendo l'asse $z$, quindi è orientabile.

## Il conteggio modulo 2

Per un'ipersuperficie compatta $M \subseteq \mathbb{R}^n$, $n \ge 2$, e un punto $x \notin M$, sia
$$ u_x \colon M \to S^{n-1}, \qquad u_x(q) = \frac{q - x}{|q - x|} , \qquad W(x) = \deg_2 u_x \in \{0, 1\} . $$ {#eq:stk-winding}
Il valore $W(x)$ è il grado modulo $2$ della @def:pou-mod2-degree, definito poiché $M$ è compatta e $S^{n-1}$ è connessa, della stessa dimensione. Un punto $q$ appartiene a $u_x^{-1}(y)$ quando sta sulla semiretta da $x$ nella direzione $y$. L'applicazione $du_x$ è suriettiva in $q$ esattamente quando $y \notin T_qM$, cioè quando la semiretta attraversa $M$ in modo trasversale in $q$. Quindi per un valore regolare $y$, $W(x)$ è la parità del numero di punti in cui la semiretta da $x$ nella direzione $y$ incontra $M$. La @fig:stk-hypersurface mostra una semiretta che attraversa una superficie tre volte.

::: figure fig:stk-hypersurface {fig=g4-stk-hypersurface width=1.0}
Il conteggio modulo $2$. (a) Una superficie compatta in $\mathbb{R}^3$, a forma di fagiolo, con un punto $x$ al suo interno e una semiretta da $x$ che la attraversa tre volte, quindi $W(x) = 1$. (b) Una sezione piana: una semiretta da un punto esterno attraversa la curva due volte, e una semiretta da un punto interno la attraversa una o tre volte.
:::

::: lemma lem:stk-crossing (Il conteggio cambia attraversando $M$) {lean="none: the proof is long and is left to a later pass"}
Sia $M \subseteq \mathbb{R}^n$ un'ipersuperficie compatta, $n \ge 2$.

1. $W$ è costante su ogni componente di $\mathbb{R}^n \setminus M$, e $W(x) = 0$ quando $|x|$ è grande.
2. Esiste $s_0 > 0$ tale che, per ogni $p \in M$, ogni normale unitaria $\nu$ in $p$ e $0 < |t| \le s_0$, il punto $p + t\nu$ non sta su $M$.
3. Per ogni $p \in M$ e ogni normale unitaria $\nu$ in $p$, $W(p + s\nu) \ne W(p - s\nu)$ per $0 < s \le s_0$.
:::

::: proof
1. Se $x$ e $x'$ stanno in una palla che non incontra $M$, allora $H(q, t) = u_{(1 - t)x + tx'}(q)$ è un'omotopia liscia da $u_x$ a $u_{x'}$, quindi $W(x) = W(x')$ per il @thm:pou-mod2-degree. Quindi $W$ è localmente costante, e costante sulle componenti. Se $M$ sta nella palla di raggio $R$ e $|x| > R$, allora $u_x$ evita $x/|x|$, poiché la semiretta da $x$ in questa direzione resta fuori dalla palla. Questo valore è regolare senza controimmagini, quindi $W(x) = 0$.

Vicino a un punto $p \in M$, ruota e trasla in modo che $p = 0$ e $T_pM = \mathbb{R}^{n-1} \times \{0\}$. Per il @thm:sie-slice-chart e il [[implicit-function|teorema della funzione implicita]] (@thm:implicit-function), esiste $\delta > 0$ tale che, nel cilindro $C = \{|x'| < \delta, |x_n| < \delta\}$, $M$ è il grafico di una funzione liscia $h$ con $h(0) = 0$, $|h| < \delta/4$ e $|\nabla h| < 1/4$.

2. Supponi il contrario. Allora esistono punti $q_k \ne q_k'$ di $M$ con $q_k' - q_k = t_k \nu_k$, $\nu_k$ normale unitaria in $q_k$ e $t_k \to 0$. Per compattezza possiamo supporre $q_k \to p$ e $\nu_k \to \nu$, una normale unitaria in $p$. Nel cilindro in $p$, una corda tra due punti del grafico ha $|\Delta x_n| \le |\Delta x'|/4$, quindi la sua direzione resta lontana da $\pm\nu = \pm e_n$. Ciò contraddice $(q_k' - q_k)/|t_k| = \pm\nu_k \to \pm\nu$.

3. Prendi il cilindro in $p$ con $\nu = e_n$, e $x_\pm = \pm(\delta/2) e_n$. Per il @thm:pou-sard esiste un valore regolare $y$ di $u_{x_+}$ con $|y - e_n| < 1/8$. Sia $x_-' = x_+ - \delta y$ e $\sigma(t) = x_-' + ty$ per $0 \le t \le \delta$. Scrivi $\sigma_{x'}(t)$ e $y'$ per le prime $n - 1$ coordinate di $\sigma(t)$ e $y$. La funzione $g(t) = \sigma_n(t) - h(\sigma_{x'}(t))$ soddisfa $g(0) < 0 < g(\delta)$ e $g' = y_n - \nabla h \cdot y' > 0$. Quindi $\sigma$ incontra $M$ in esattamente un punto $q$, in modo trasversale. La semiretta da $x_-'$ nella direzione $y$ è questo segmento seguito dalla semiretta da $x_+$. Quindi $u_{x_-'}^{-1}(y) = u_{x_+}^{-1}(y) \cup \{q\}$, $y$ è un valore regolare di $u_{x_-'}$, e $W(x_-') \ne W(x_+)$. I segmenti da $x_+$ a $s e_n$ e da $x_-'$ attraverso $x_-$ fino a $-s e_n$ stanno sopra e sotto il grafico in $C$, per $s \le \min(s_0, \delta/2)$. Quindi $W(se_n) \ne W(-se_n)$ per la parte 1, e per $s \le s_0$ più grandi i punti $p \pm s\nu$ sono collegati a questi da segmenti che evitano $M$, per la parte 2.
:::

## Le ipersuperfici compatte sono orientabili

::: theorem thm:stk-compact-hypersurface (Le ipersuperfici compatte sono orientabili) {lean="none: the proof is long and is left to a later pass"}
Ogni ipersuperficie compatta $M$ di $\mathbb{R}^n$ senza bordo è orientabile.
:::

::: proof
Basta orientare ogni componente, quindi sia $M$ connessa e supponi che non sia orientabile. Fissa $p \in M$ e una normale unitaria $\nu_0$ in $p$. Lungo un cammino $c \colon [0, 1] \to M$ a partire da $p$, una normale unitaria si può proseguire in un solo modo. Dividi $[0, 1]$ in tratti brevi le cui immagini stanno in insiemi connessi con un campo di normali unitarie continuo. Su ogni tratto scegli il campo che coincide con quello del tratto precedente all'estremo comune. Se la normale così ottenuta in $c(1)$ non dipendesse dal cammino, sarebbe un campo di normali unitarie continuo su $M$, che quindi sarebbe orientabile per la @prop:stk-level-set-orientable. Quindi qualche laccio $c$ in $p$ trasforma $\nu_0$ in $\nu(1) = -\nu_0$.

Sia $\sigma(t) = c(t) + s_0 \nu(t)$, con $s_0$ del @lem:stk-crossing. Questo è un cammino da $p + s_0 \nu_0$ a $p - s_0 \nu_0$, che evita $M$ per la parte 2 del lemma. Quindi $W(p + s_0 \nu_0) = W(p - s_0 \nu_0)$ per la parte 1, e questo contraddice la parte 3.
:::

L'idea della dimostrazione, un cammino che lascia l'ipersuperficie da un lato e vi rientra dall'altro, è di Samelson [@samelson1969]. Samelson la dimostrò per ogni ipersuperficie che è un insieme chiuso di $\mathbb{R}^n$; il capitolo dimostra il caso compatto con la sua idea. Non usa integrali, né topologia oltre al grado modulo $2$. Poiché $\mathbb{R}P^2$ è compatta e non orientabile (@prop:stk-projective), non è un'ipersuperficie di $\mathbb{R}^3$, come il Capitolo 4 aveva annunciato dopo il teorema di embedding di Whitney. La bottiglia di Klein, il quoziente del piano rispetto alle applicazioni $(t, v) \mapsto (t + 2\pi, -v)$ e $(t, v) \mapsto (t, v + 2\pi)$, contiene l'immagine della striscia $|v| < \pi/2$, un nastro di Möbius aperto. Quindi non è orientabile, e non è nemmeno un'ipersuperficie di $\mathbb{R}^3$. Il nastro di Möbius aperto di N2 è un'ipersuperficie di $\mathbb{R}^3$, ma non è compatta.

## Il teorema di separazione di Jordan-Brouwer

Il conteggio $W$ distingue anche l'interno di $M$ dall'esterno. Questo è il **teorema di separazione di Jordan-Brouwer**.

::: theorem thm:stk-jordan-brouwer (Il teorema di separazione di Jordan-Brouwer) {lean="none: Mathlib has no Jordan-Brouwer separation theorem"}
Sia $M$ un'ipersuperficie compatta e connessa di $\mathbb{R}^n$ senza bordo, $n \ge 2$. Allora $\mathbb{R}^n \setminus M$ ha esattamente due componenti: una limitata, l'interno, dove $W = 1$, e una illimitata, l'esterno, dove $W = 0$. L'insieme $M$ è il bordo di ognuna delle due.
:::

::: proof
Per il @thm:stk-compact-hypersurface, $M$ ha un campo di normali unitarie continuo $N$. I due insiemi $M_\pm = \{p \pm tN(p) : p \in M, \ 0 < t \le s_0\}$ sono connessi, come immagini di $M \times (0, s_0]$, ed evitano $M$. Quindi ognuno sta in una componente, e le due componenti sono distinte, poiché $W$ le distingue per il @lem:stk-crossing.

Sia $U$ una qualsiasi componente. Il suo bordo sta in $M$ ed è non vuoto, poiché $U \ne \mathbb{R}^n$. Sia $p$ un punto di bordo di $U$. Nel cilindro $C$ in $p$ della dimostrazione del @lem:stk-crossing, i punti sopra e sotto il grafico formano due insiemi connessi, che contengono punti di $M_+$ e di $M_-$. Uno dei due incontra $U$, quindi $U$ contiene $M_+$ o $M_-$. Quindi ci sono esattamente due componenti. Ogni punto di $M$ è limite di punti di $M_+$ e di $M_-$, quindi $M$ è il bordo di ognuna. Fuori da una palla grande, $\mathbb{R}^n$ meno la palla è connesso e $W = 0$, quindi sta nella componente con $W = 0$, che è illimitata. L'altra componente sta nella palla.
:::

Jordan enunciò e dimostrò il caso $n = 2$ nel 1887 [@jordan1887], e Brouwer lo dimostrò per le sfere topologiche in $\mathbb{R}^n$ nel 1911 [@brouwer1911c]. Per le ipersuperfici lisce la dimostrazione qui sopra basta. Il valore $W(x)$ è la parità di un conteggio di attraversamenti, come nel test di un programma al calcolatore che decide se un punto sta dentro un poligono chiuso.

::: check chk:stk-hypersurfaces
1. Trova un campo di normali unitarie dell'iperboloide $x^2 + y^2 - z^2 = 1$.
2. Sia $M$ la circonferenza unitaria in $\mathbb{R}^2$ e $x = (0.5, 0)$. Conta i punti in cui la semiretta da $x$ nella direzione $(0, 1)$ incontra $M$ e trova $W(x)$.
3. Perché la dimostrazione del @thm:stk-compact-hypersurface non funziona per il nastro di Möbius chiuso in $\mathbb{R}^3$?
:::
