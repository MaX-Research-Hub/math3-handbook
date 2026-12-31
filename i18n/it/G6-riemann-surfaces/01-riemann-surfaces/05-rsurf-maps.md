---
title: Applicazioni olomorfe
source: content/G6-riemann-surfaces/01-riemann-surfaces/05-rsurf-maps.md
source_hash: "dd8fb6a0"
translator: agent
reviewed_by: ""
---

Un'applicazione tra due superfici di Riemann è olomorfa quando è olomorfa nelle carte. Questa sezione dimostra che un'applicazione di questo tipo ha l'aspetto di $z \mapsto z^k$ vicino a ogni punto, trae le conseguenze per le superfici compatte e determina gli automorfismi di $\mathbb{P}^1$ e di $\mathbb{C}$.

## Applicazioni olomorfe e forma normale locale

::: definition def:rsurf-holomorphic-map (Applicazione olomorfa)
Siano $X$ e $Y$ superfici di Riemann. Un'applicazione continua $F \colon X \to Y$ è un'**applicazione olomorfa** se $\psi \circ F \circ \varphi^{-1}$ è olomorfa su $\varphi(U \cap F^{-1}(U'))$ per ogni carta $\varphi \colon U \to V$ di $X$ e ogni carta $\psi \colon U' \to V'$ di $Y$. Un'**applicazione biolomorfa** è un'applicazione olomorfa biettiva la cui inversa è olomorfa. Un automorfismo di $X$ è un'applicazione biolomorfa di $X$ in sé, e gli automorfismi formano un gruppo $\operatorname{Aut}(X)$ rispetto alla composizione.
:::

::: lean def:rsurf-holomorphic-map
:::

Come per le funzioni, basta verificare un atlante di $X$ e uno di $Y$. Una funzione olomorfa su $X$ è un'applicazione olomorfa in $\mathbb{C}$, e una composizione di applicazioni olomorfe è olomorfa. Le carte di $X$ sono applicazioni biolomorfe su insiemi aperti di $\mathbb{C}$. L'applicazione quoziente $\pi \colon \mathbb{C} \to \mathbb{C}/\Lambda$ è olomorfa, e lo è anche l'applicazione $E$ dell'@ex:rsurf-cylinder, che è biolomorfa.

Un'applicazione olomorfa $F$ costante su un insieme aperto non vuoto di $X$ è costante. Infatti sia $q$ il valore assunto e sia $A$ l'interno di $F^{-1}(q)$. Se $x$ appartiene alla chiusura di $A$, allora $F(x) = q$ per continuità. Nelle carte in $x$ e in $q$, la funzione $\psi \circ F \circ \varphi^{-1}$ è costante su una parte aperta di un disco, quindi su tutto il disco per il @thm:cif-identity. Quindi $A$ è aperto e chiuso, e coincide con $X$ poiché $X$ è connesso.

::: theorem thm:rsurf-local-normal-form (Forma normale locale)
Sia $F \colon X \to Y$ un'applicazione olomorfa non costante e sia $p \in X$. Esiste un unico intero $k \ge 1$, una carta $z$ centrata in $p$ e una carta $w$ centrata in $F(p)$ in cui $F$ si scrive
$$ w = z^k $$ {#eq:rsurf-normal-form}
in queste carte. Ogni punto vicino a $F(p)$, diverso da $F(p)$, ha esattamente $k$ controimmagini vicino a $p$.
:::

::: proof
Siano $\varphi$ una carta centrata in $p$ e $w$ una carta centrata in $F(p)$, e sia $g = w \circ F \circ \varphi^{-1}$ vicino a $0$. Allora $g(0) = 0$ e $g$ non è costante vicino a $0$ per il capoverso precedente. Quindi $g$ ha uno zero di un ordine $k \ge 1$ in $0$. Per il @thm:argp-local-form, $g = h^k$ su un disco vicino a $0$, con $h(0) = 0$ e $h'(0) \ne 0$. Quindi $h$ è iniettiva su un disco più piccolo, con inversa olomorfa per il @thm:argp-inverse, e $z = h \circ \varphi$ è una carta centrata in $p$. Se $u = \varphi(x)$ e $z = h(u)$, allora $w(F(x)) = g(u) = h(u)^k = z^k$, cioè l'@eq:rsurf-normal-form. Un punto $w_0 \neq 0$ vicino a $0$ ha esattamente le $k$ controimmagini $z$ con $z^k = w_0$, tutte vicino a $0$. Questo conteggio è lo stesso per tutte le carte, quindi $k$ è unico.
:::

::: lean thm:rsurf-local-normal-form
:::

La @fig:rsurf-local-form mostra il caso $k = 3$.

::: figure fig:rsurf-local-form {fig=g6-rsurf-local-form width=0.9}
La forma normale locale $w = z^3$. (a) Tre settori di angolo $2 \pi / 3$ nel disco $z$, ognuno mandato su tutto il disco $w$ privato di un raggio, e le tre controimmagini del punto $w_0 = 0.5 i$. (b) Il disco $w$ con $w_0$. Una piccola circonferenza vicino a $0$ nel disco $z$ viene mandata su una circonferenza che avvolge tre volte vicino a $0$.
:::

L'@eq:rsurf-normal-form è la **forma normale locale** di $F$ in $p$, e l'intero $k$ è la *molteplicità* di $F$ in $p$. Nelle carte è l'ordine dello zero di $g$ in $0$, quindi vale $1$ esattamente quando $g'(0) \neq 0$. Il Capitolo 2 conta i punti dove $k > 1$. Un'applicazione olomorfa iniettiva ha $k = 1$ in ogni punto, quindi è localmente biolomorfa, e la sua inversa è olomorfa nelle carte per il @thm:argp-inverse. Quindi un'applicazione olomorfa biettiva è biolomorfa.

## Conseguenze

::: theorem thm:rsurf-open-mapping (Teorema dell'applicazione aperta)
Un'applicazione olomorfa $F \colon X \to Y$ non costante è aperta.
:::

::: proof
Sia $W \subseteq X$ aperto e $p \in W$. Nelle carte del @thm:rsurf-local-normal-form, con il disco $|z| < r$ contenuto in $W$, l'immagine di questo disco è il disco $|w| < r^k$. Quindi $F(W)$ contiene un intorno di $F(p)$.
:::

::: lean thm:rsurf-open-mapping
:::

::: proposition prop:rsurf-onto (Applicazioni da una superficie compatta)
Sia $X$ compatta e sia $F \colon X \to Y$ olomorfa e non costante. Allora $F$ è suriettiva e $Y$ è compatta.
:::

::: proof
L'immagine $F(X)$ è aperta per il @thm:rsurf-open-mapping. È compatta, quindi è chiusa nello spazio di Hausdorff $Y$. Non è vuota, e $Y$ è connesso, quindi $F(X) = Y$, e $Y$ è compatta come immagine continua di $X$.
:::

::: lean prop:rsurf-onto
:::

La proposizione dà di nuovo il @thm:rsurf-compact-constant, poiché $\mathbb{C}$ non è compatta. Mostra anche che un'applicazione olomorfa non costante da $\mathbb{P}^1$ o da un toro può avere come immagine solo una superficie compatta.

::: proposition prop:rsurf-meromorphic-maps (Le funzioni meromorfe sono applicazioni nella sfera) {lean="none: the statement is about maps to the Riemann sphere, which Mathlib does not make a complex manifold"}
Sia $X$ una superficie di Riemann. Ponendo $F(p) = \infty$ nei poli di $f$ si ottiene una biiezione dalle funzioni meromorfe $f$ su $X$ alle applicazioni olomorfe $F \colon X \to \mathbb{P}^1$ diverse dalla costante $\infty$.
:::

::: proof
Sia $f$ meromorfa con insieme dei poli $P$. L'applicazione $F$ è continua, poiché $|f(x)| \to \infty$ in ogni polo. Fuori da $P$, nella carta $\varphi_0$ dell'@eq:rsurf-sphere-charts, $F$ coincide con $f$. Vicino a un polo $p$, nella carta $\varphi_1$, è $1/f$, che è olomorfa vicino a $p$ e vale $0$ in $p$. Quindi $F$ è olomorfa. Viceversa, sia $F$ olomorfa e diversa dalla costante $\infty$. Per il capoverso che precede il @thm:rsurf-local-normal-form, $F$ non vale $\infty$ su nessun insieme aperto, e per la forma normale locale l'insieme $P = F^{-1}(\infty)$ non ha punti di accumulazione. La funzione $f = F$ su $X \setminus P$ è olomorfa, e vicino a $p \in P$ la funzione $1/f = \varphi_1 \circ F$ è olomorfa con uno zero in $p$. Quindi $f$ ha un polo in $p$.
:::

Quindi una funzione meromorfa su una superficie compatta $X$ assume ogni valore in $\mathbb{P}^1$, a meno che non sia costante, per la @prop:rsurf-onto. Una funzione razionale $p/q$ è un'applicazione olomorfa $\mathbb{P}^1 \to \mathbb{P}^1$, per la @prop:rsurf-sphere-functions.

## Automorfismi

::: theorem thm:rsurf-automorphisms (Automorfismi delle superfici più semplici) {lean="none: part 1 needs the Riemann sphere as a complex manifold, which Mathlib does not have, and Mathlib does not describe all the automorphisms of the plane and of the disc"}
1. Gli automorfismi di $\mathbb{P}^1$ sono le [[mobius-transformation|applicazioni di Möbius]] $z \mapsto (az + b)/(cz + d)$ con $ad - bc \neq 0$.
2. Gli automorfismi di $\mathbb{C}$ sono le applicazioni $z \mapsto az + b$ con $a \neq 0$.
3. Gli automorfismi di $\mathbb{D}$ sono le applicazioni $e^{i \theta} (z - a)/(1 - \bar{a} z)$ con $a \in \mathbb{D}$ e $\theta \in \mathbb{R}$, e quelli di $H$ sono le applicazioni $(az + b)/(cz + d)$ con $a, b, c, d$ reali e $ad - bc = 1$.
:::

::: proof
Parte 2. Sia $F$ un automorfismo di $\mathbb{C}$, cioè una funzione intera iniettiva. Supponi che $\infty$ sia una singolarità essenziale di $F$. L'insieme $F(\{ |z| < 1 \})$ è aperto per il @thm:rsurf-open-mapping e non è vuoto. Per il @thm:laur-casorati-weierstrass, applicato a $F(1/w)$, l'insieme $F(\{ |z| > 1 \})$ è denso, quindi incontra $F(\{ |z| < 1 \})$. Questo contraddice l'iniettività. Quindi $\infty$ è un polo, poiché $F$ non è costante, e $F$ è un polinomio di un grado $m \ge 1$ per il @thm:laur-entire-polynomial. Se $m \ge 2$, allora $F'$ ha uno zero $z_0$ e $F$ ha molteplicità almeno $2$ in $z_0$. Per il @thm:rsurf-local-normal-form, allora $F$ non è iniettiva vicino a $z_0$. Quindi $m = 1$. Viceversa, ogni applicazione $az + b$ con $a \ne 0$ ha inversa $(w - b)/a$.

Parte 1. Un'applicazione di Möbius $T$ è una funzione razionale, quindi è un'applicazione olomorfa $\mathbb{P}^1 \to \mathbb{P}^1$. La sua inversa è un'applicazione di Möbius per il @thm:conf-mobius-group, quindi $T$ è un automorfismo. Sia $F$ un automorfismo di $\mathbb{P}^1$ e scegli un'applicazione di Möbius $T$ con $T(F(\infty)) = \infty$, per esempio $T(z) = 1/(z - F(\infty))$ se $F(\infty) \neq \infty$. Allora $T \circ F$ fissa $\infty$, quindi manda $\mathbb{C}$ biolomorficamente su $\mathbb{C}$. Per la parte 2, $T \circ F(z) = az + b$, e $F = T^{-1} \circ (az + b)$ è un'applicazione di Möbius.

Parte 3. Le superfici $\mathbb{D}$ e $H$ hanno una sola carta ognuna, quindi i loro automorfismi sono le applicazioni biolomorfe di N5. Sono state determinate nel @thm:conf-disc-automorphisms e nella @prop:conf-half-plane-automorphisms.
:::

Quindi $\operatorname{Aut}(\mathbb{P}^1)$ è il gruppo delle matrici complesse invertibili $2 \times 2$ a meno degli scalari, per il @thm:conf-mobius-group. Agisce transitivamente sulle terne di punti distinti. I gruppi $\operatorname{Aut}(\mathbb{D})$ e $\operatorname{Aut}(H)$ sono coniugati mediante l'applicazione di Cayley $z \mapsto (z - i)/(z + i)$, che manda $H$ biolomorficamente su $\mathbb{D}$. I lettori di G2 li hanno incontrati come i gruppi di isometrie del piano iperbolico che conservano l'orientazione. Il Capitolo 9 mostra che ogni superficie di Riemann semplicemente connessa è $\mathbb{P}^1$, $\mathbb{C}$ o $\mathbb{D}$, e il Capitolo 10 studia i quozienti di $\mathbb{D}$ per gruppi di questi automorfismi.

::: check chk:rsurf-maps
1. Trova delle carte in cui $F(z) = z^2 + z$ scrivi $w = z^2$ vicino a $p = -\frac{1}{2}$, e trova $k$ in ogni punto di $\mathbb{C}$.
2. Trova l'applicazione di Möbius che manda $0, 1, \infty$ in $1, \infty, 0$, e verifica che ha ordine $3$ in $\operatorname{Aut}(\mathbb{P}^1)$.
3. Dimostra che $z \mapsto e^z$ è un'applicazione olomorfa $\mathbb{C} \to \mathbb{C} \setminus \{ 0 \}$ con $k = 1$ in ogni punto e che non è iniettiva.
:::
