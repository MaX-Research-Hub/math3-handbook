---
title: Soluzioni
source: content/F3-set-theory/04-transfinite-recursion/solutions.md
source_hash: "b3368e99"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:tfr-induction
1. $W_a = \emptyset$ solo per $a = 0$, l'elemento minimo. $W_a = \omega$ solo per $a = \omega$, l'elemento massimo.
2. Supponiamo che $F(\beta) = \beta$ per ogni $\beta < \alpha$. Allora $F(\alpha) = \bigcup \{\beta + 1 : \beta < \alpha\}$. Ogni $\beta + 1$ con $\beta < \alpha$ è un sottoinsieme di $\alpha$, poiché $\beta \in \alpha$ e $\beta \subseteq \alpha$. Ogni $\beta \in \alpha$ appartiene a $\beta + 1$. Quindi l'unione è $\alpha$, e il @thm:tfr-induction dà $F(\alpha) = \alpha$ per ogni $\alpha$.
3. Forma l'insieme $S = \{\beta \in \gamma + 1 : \neg \varphi(\beta)\}$. I controesempi potrebbero non formare un insieme, e la @prop:wo-sup, da cui la dimostrazione prende l'elemento minimo, riguarda gli insiemi.
:::

::: answer chk:tfr-well-founded
1. La prima no: ogni $x$ ha il predecessore $x + 1$, quindi $\omega$ non ha un elemento minimale. La seconda è ben fondata: il predecessore di $x$ è $x - 1$, e in un insieme non vuoto il numero minimo è un elemento minimale.
2. $\operatorname{rk}(0) = 0$, $\operatorname{rk}(1) = \operatorname{rk}(2) = 1$ e $\operatorname{rk}(3) = 2$.
3. I predecessori di $x$ rispetto a $\in$ sono gli $y \in A$ con $y \in x$. Poiché $A$ è transitivo, ogni $y \in x$ appartiene ad $A$. Quindi $\operatorname{pred}_\in(x) = x \cap A = x$.
:::

::: answer chk:tfr-recursion
1. $F(\alpha) = \bigcup \{F(\beta) : \beta < \alpha\}$. Per induzione $F(\alpha) = \emptyset$ per ogni $\alpha$: l'unione di un insieme di insiemi vuoti è vuota.
2. $F(0) = \{\operatorname{ran} \emptyset\} = \{\emptyset\}$. $F(1) = \{\{F(0)\}\} = \{\{\{\emptyset\}\}\}$. $F(2) = \{\{F(0), F(1)\}\} = \{\{\{\emptyset\}, \{\{\{\emptyset\}\}\}\}\}$.
3. Il rimpiazzamento, applicato alla funzione di classe $\beta \mapsto (\beta, G(g_\beta))$ sull'insieme $\alpha$. Le approssimazioni formano una classe con un elemento per ogni ordinale, quindi per il @thm:wo-burali-forti sono troppe per essere un insieme.
:::

::: answer chk:tfr-three-cases
1. Per la @prop:tfr-induction-three. $F(0) = 0$. Se $F(\alpha) = \alpha$, allora $F(\alpha + 1) = \alpha + 1$. Se $F(\beta) = \beta$ per ogni $\beta < \lambda$, allora $F(\lambda) = \sup_{\beta < \lambda} \beta = \lambda$, per il punto 2 della @prop:wo-three-kinds.
2. $2 + n = n + 2$ per ogni numero naturale $n$, quindi $2 + \omega = \sup_n (n + 2) = \omega$. Inoltre $\omega + 2 = (\omega + 1) + 1$, che sta sopra $\omega$. Non sono uguali.
3. Il dominio di $g$ è $1 = 0 + 1$, quindi $G(g) = G_1(g(0)) = G_1(5)$.
:::

::: answer chk:tfr-normal
1. No: in $\omega$, $\sup_n (n + 2) = \omega \ne \omega + 2$. Nemmeno la seconda funzione è normale: è strettamente crescente, ma $f(\omega) = \omega + 1$ mentre $\sup_n f(n) = \omega$.
2. $f^0(1) = 1$, $f(1) = \omega + 1$, $f^2(1) = \omega \cdot 2 + 1$ e $f^3(1) = \omega \cdot 3 + 1$. L'estremo superiore è $\omega^2$, lo stesso che per le iterate di $0$.
3. L'estremo superiore di un insieme di ordinali senza elemento massimo non appartiene all'insieme, e non è un successore $\delta + 1$. Altrimenti $\delta$ starebbe sotto qualche iterata, e quella iterata sarebbe $\ge \delta + 1$, cioè l'estremo superiore stesso. Non è $0$, poiché le iterate non sono tutte $0$.
:::

::: answer chk:tfr-mostowski
1. Sì: gli insiemi dei predecessori $\emptyset$, $\{a\}$ e $\{a, b\}$ sono distinti. Il collasso è $\pi(a) = 0$, $\pi(b) = 1$ e $\pi(c) = 2$.
2. $\pi(a) = \emptyset$, $\pi(b) = \{\emptyset\}$, $\pi(c) = \{\{\emptyset\}\}$ e $\pi(d) = \{\emptyset\}$. Non è iniettiva, poiché $b$ e $d$ hanno entrambi l'insieme dei predecessori $\{a\}$.
3. Un elemento di $\pi(x)$ è $\pi(y)$ per un certo $y \mathrel{R} x$, e $\pi(y)$ appartiene all'immagine. Questo non usa l'estensionalità.
:::

::: answer chk:tfr-lean
1. È `∀ y, r y x → β`: una funzione che prende `y` e una dimostrazione del fatto che `y` è un predecessore di `x`, e restituisce un valore. Rappresenta $F \restriction \operatorname{pred}_R(x)$.
2. Il terzo caso, per un limite `o`. L'estremo superiore è preso sull'insieme `Set.Iio o` degli ordinali minori di `o`.
3. È $f^n(a)$, il risultato che si ottiene applicando $n$ volte `f` ad `a`. Se `f a = a`, tutte le iterate sono `a`, quindi `Ordinal.nfp f a = a`.
:::

## Esercizi

::: solution exr:tfr-induction-facts
1. Usiamo la @prop:tfr-induction-three. $F(0) = \emptyset = 0$. Se $F(\alpha) = \alpha$, allora $F(\alpha + 1) = \alpha \cup \{\alpha\} = \alpha + 1$. Se $F(\beta) = \beta$ per ogni $\beta < \lambda$, allora $F(\lambda) = \bigcup_{\beta < \lambda} \beta = \sup \lambda = \lambda$, per il punto 2 della @prop:wo-three-kinds.
2. $g(3) = 4$, $g(\omega) = \omega$ e $g(\omega + 2) = g(\omega + 1) + 1 = (\omega + 1) + 1 = \omega + 2$. Per $\alpha < \omega$, l'induzione su $\omega$ dà $g(n) = n + 1$. Per $\alpha \ge \omega$, sia $\varphi(\alpha)$ l'enunciato: se $\alpha \ge \omega$, allora $g(\alpha) = \alpha$. Vale in $0$, poiché $0 < \omega$. In un limite $\lambda$, $g(\lambda) = \lambda$ per la regola. In $\alpha + 1 \ge \omega$, anche l'ordinale $\alpha$ è $\ge \omega$, poiché $\alpha + 1$ non è un numero naturale. Quindi $g(\alpha + 1) = g(\alpha) + 1 = \alpha + 1$.
:::

::: solution exr:tfr-ranks-small
1. Rango $0$: $1$. Rango $1$: $2, 3, 5, 7, 11$. Rango $2$: $4, 6, 9, 10$. Rango $3$: $8, 12$.
2. $12, 6, 3, 1$, oppure $12, 4, 2, 1$, oppure $12, 6, 2, 1$. Ciascuna ha lunghezza $3$.
3. Scrivi $\Omega(n)$ per il numero di fattori primi di $n$ contati con la molteplicità. Un divisore proprio $d$ di $n$ soddisfa $\Omega(d) < \Omega(n)$, e $n / p$ è un divisore proprio con $\Omega(n / p) = \Omega(n) - 1$ per ogni primo $p$ che divide $n$. Per induzione su $R$, $\operatorname{rk}(n) = \max\{\Omega(d) + 1\} = \Omega(n)$ per $n > 1$, e $\operatorname{rk}(1) = 0 = \Omega(1)$.
:::

::: solution exr:tfr-which-well-founded
1. Non ben fondata: $\omega$ non ha un elemento minimale, poiché $m + 1 \mathrel{R} m$.
2. Ben fondata: in un insieme non vuoto di insiemi finiti, un insieme con il minor numero di elementi è un elemento minimale.
3. Non ben fondata: $\omega$ non ha un elemento minimale, poiché $x + 1 \mathrel{R} x$.
4. Ben fondata: in un insieme non vuoto di interi, un elemento di valore assoluto minimo è un elemento minimale.
5. Ben fondata, per la @prop:tfr-epsilon-well-founded.
6. Ben fondata. Supponiamo che un $X \subseteq A$ non vuoto non abbia un elemento minimale. Prendi $x_0 \in X$, poi $x_1 \in X$ con $x_1 \mathrel{R} x_0$, e così via. A ogni stadio le scelte sono in numero finito, da un insieme finito, quindi non serve alcun principio di scelta: prendi il primo elemento adatto in una lista fissata di $A$. Dopo $|A| + 1$ passi due punti si ripetono, $x_i = x_j$ con $i < j$, e $x_j \mathrel{R} \dots \mathrel{R} x_i$ è un ciclo.
:::

::: solution exr:tfr-which-extensional
1. Sì, come buon ordinamento (@ex:tfr-extensional-examples).
2. Sì. Gli insiemi dei predecessori sono $\emptyset$, $\{\emptyset\}$ e $\{\{\emptyset\}\}$. L'insieme è transitivo, quindi questo coincide con il punto 1 dell'@ex:tfr-extensional-examples.
3. Sì. L'insieme dei predecessori di $\{\emptyset\}$ è vuoto, poiché $\emptyset$ non appartiene all'insieme, e quello di $\{\{\emptyset\}\}$ è $\{\{\emptyset\}\}$. L'insieme non è transitivo, quindi le relazioni estensionali non stanno per forza su insiemi transitivi. Il suo collasso manda $\{\emptyset\}$ in $\emptyset$ e $\{\{\emptyset\}\}$ in $\{\emptyset\}$.
4. No: $2$ e $3$ hanno entrambi l'insieme dei predecessori $\{1\}$.
5. Sì: gli insiemi dei predecessori $\emptyset$, $\{1\}$, $\{1, 2\}$ e $\{1, 2, 4\}$ sono distinti.
:::

::: solution exr:tfr-wf-induction-proof
Supponiamo che $X \ne A$. Allora $A \setminus X$ è un sottoinsieme non vuoto di $A$ e ha un elemento $R$-minimale $m$. Ogni $y \mathrel{R} m$ non appartiene ad $A \setminus X$, per minimalità, quindi appartiene a $X$. Quindi $\operatorname{pred}_R(m) \subseteq X$, e l'ipotesi dà $m \in X$, una contraddizione.

Per la seconda affermazione, sia $X = \{x \in A : F(x) = F'(x)\}$. Se $\operatorname{pred}_R(x) \subseteq X$, allora $F \restriction \operatorname{pred}_R(x) = F' \restriction \operatorname{pred}_R(x)$, quindi $F(x) = F'(x)$ e $x \in X$. Per la proposizione $X = A$.
:::

::: solution exr:tfr-descending
1. L'insieme $\{x_n : n \in \omega\}$ è non vuoto. Ciascuno dei suoi elementi $x_n$ ha l'elemento $x_{n+1}$ sotto di sé, quindi l'insieme non ha un elemento minimale.
2. Scegli $x_0 \in X$. Dato $x_n \in X$, non è minimale, quindi l'insieme $\{y \in X : y \mathrel{R} x_n\}$ è non vuoto, e vi scegliamo $x_{n+1}$. La costruzione fa una scelta per ogni $n$, e ogni scelta dipende dalla precedente. Il teorema di ricorsione su $\omega$ richiede una funzione che dia $x_{n+1}$ da $x_n$, e nulla in ZF la dà. Una funzione di scelta sui sottoinsiemi non vuoti di $A$ ne dà una, e così pure l'assioma della scelta dipendente del Capitolo 7.
3. Vedi il punto 6 dell'@exr:tfr-which-well-founded: in un insieme finito, prendi il primo elemento adatto in una lista fissata. Se $R$ ha un ciclo, l'insieme dei suoi punti non ha un elemento minimale.
:::

::: solution exr:tfr-iterates
1. Se $\alpha < \beta$, allora $g(\alpha) < g(\beta)$ e $f(g(\alpha)) < f(g(\beta))$. Sia $\lambda$ un limite. I valori $g(\beta)$ per $\beta < \lambda$ non hanno un elemento massimo, poiché $g$ è strettamente crescente, quindi $g(\lambda) = \sup_{\beta < \lambda} g(\beta)$ è un limite. Allora $f(g(\lambda)) = \sup_{\gamma < g(\lambda)} f(\gamma)$. Ogni $\gamma < g(\lambda)$ sta sotto qualche $g(\beta)$, quindi $f(\gamma) < f(g(\beta))$. Quindi $f(g(\lambda)) = \sup_{\beta < \lambda} f(g(\beta))$.
2. Poiché $f(\alpha) > \alpha$ e $f$ è crescente, $f^{n+1}(\alpha) > f^n(\alpha)$ per induzione su $n$. Una successione strettamente crescente non ha un termine massimo, quindi il suo estremo superiore non è un termine. Come nel punto 3 del @chk:tfr-normal, è un limite.
3. $1$, $\omega + 1$, $\omega \cdot 2 + 1$, $\omega \cdot 3 + 1$. Ogni $\omega \cdot k + 1$ sta tra $\omega \cdot k$ e $\omega \cdot (k + 1)$, quindi l'estremo superiore è $\omega^2 = \sup_n f^n(0)$.
4. $h^n(0) = n$, quindi l'estremo superiore è $\omega$. Ma $h(\omega) = \omega + 1 \ne \omega$. La funzione $h$ non è continua, come nell'@ex:tfr-normal-examples.
:::

::: solution exr:tfr-hf-ranks
1. In un insieme transitivo $T$, i predecessori di $x$ sono gli elementi di $x$ (@chk:tfr-well-founded). Quindi la ricorsione $\operatorname{rk}(x) = \max\{\operatorname{rk}(y) + 1 : y \in x\}$ usa solo $x$ e gli elementi dei suoi elementi, e così via. Per induzione su $\in$ il valore è lo stesso in ogni $T$.
2. $0$, $1$, $2$, $2$ e $3$.
3. Per induzione: $\operatorname{rk}(0) = 0$, e $\operatorname{rk}(n + 1) = \max\{\operatorname{rk}(k) + 1 : k \le n\} = n + 1$.
4. Per induzione su $n$ mostriamo: $x \in H_{n+1}$ esattamente quando $\operatorname{rk}(x) \le n$. Per $n = 0$, $H_1 = \{\emptyset\}$, e $\emptyset$ è l'unico insieme di rango $0$. Per il passo, $x \in H_{n+2}$ significa $x \subseteq H_{n+1}$, cioè ogni elemento di $x$ ha rango al più $n$, cioè $\operatorname{rk}(x) \le n + 1$. Quindi $x$ ha rango $n$ esattamente quando $x \in H_{n+1}$ e $x \notin H_n$.
:::

::: solution exr:tfr-which-normal
1. Non normale: è strettamente crescente, ma $f(\omega) = \omega + 2$ e $\sup_n f(n) = \omega$.
2. Normale: è $\alpha \mapsto 5 + \alpha$ dell'@ex:tfr-ordinal-sum, per la @prop:tfr-recursion-unique.
3. Non normale: è strettamente crescente, ma in ogni limite $f(\lambda)$ è uno in più dell'estremo superiore dei valori precedenti.
4. Normale: $f(\alpha) = \sup\{\beta + 1 : \beta < \alpha\} = \alpha$ per ogni $\alpha$, come nel @chk:tfr-induction, quindi $f$ è l'identità.
:::

::: solution exr:tfr-recursion-proof
1. Siano $g$ e $h$ approssimazioni con domini $D$ ed $E$. L'insieme $D \cap E$ è chiuso verso il basso. Applica la @prop:tfr-well-founded-induction alla relazione $R$ su $D \cap E$, che è ben fondata, e all'insieme degli $x$ con $g(x) = h(x)$. Se $g$ e $h$ coincidono su $\operatorname{pred}_R(x) \subseteq D \cap E$, allora $g(x) = G(x, g \restriction \operatorname{pred}_R(x)) = G(x, h \restriction \operatorname{pred}_R(x)) = h(x)$.
2. L'intersezione di tutti i sottoinsiemi di $A$ chiusi verso il basso e contengono $x$ è chiusa verso il basso e contiene $x$. Chiamala $\downarrow x$; è $\{x\}$ insieme agli insiemi $\downarrow y$ per $y \mathrel{R} x$. Sia $X$ l'insieme degli $x \in A$ che hanno un'approssimazione con dominio $\downarrow x$. Supponi $\operatorname{pred}_R(x) \subseteq X$. Per ogni $y \mathrel{R} x$ sia $g_y$ l'approssimazione su $\downarrow y$, unica per il punto 1. Per rimpiazzamento l'insieme $\{g_y : y \mathrel{R} x\}$ esiste. La sua unione $h$ è una funzione per il punto 1, con dominio $\bigcup_{y \mathrel{R} x} \downarrow y$, che è chiuso verso il basso. Allora $g = h \cup \{(x, G(x, h \restriction \operatorname{pred}_R(x)))\}$ è un'approssimazione su $\downarrow x$. Quindi $x \in X$, e $X = A$.
3. Per rimpiazzamento le approssimazioni $g_x$ su $\downarrow x$ per $x \in A$ formano un insieme. La loro unione $F$ è una funzione per il punto 1, con dominio $A$. Per ogni $x$, $F$ coincide con $g_x$ su $\downarrow x$, che contiene $\operatorname{pred}_R(x)$, quindi $F(x) = G(x, F \restriction \operatorname{pred}_R(x))$. L'unicità è l'@exr:tfr-wf-induction-proof.
4. Nel punto 2, per formare l'insieme delle approssimazioni $g_y$, e nel punto 3, per formare l'insieme delle $g_x$. Ogni passo applica una funzione di classe, $y \mapsto g_y$, a un insieme.
:::

::: solution exr:tfr-fixed-point-proof
1. Se $f^{n+1}(\alpha) = f^n(\alpha)$ per un certo $n$, allora tutte le iterate successive sono uguali a $f^n(\alpha)$, quindi $\beta = f^n(\alpha)$, ed è un punto fisso. Se non è così, le iterate crescono strettamente, e $\beta$ è un limite (@exr:tfr-iterates). Ogni $\gamma < \beta$ soddisfa $\gamma < f^n(\alpha)$ per un certo $n$, quindi $f(\gamma) < f^{n+1}(\alpha) \le \beta$. Ogni $f^{n+1}(\alpha) = f(f^n(\alpha))$ è un valore in un punto sotto $\beta$. Quindi $\sup_{\gamma < \beta} f(\gamma) = \sup_n f^{n+1}(\alpha) = \beta$, e la continuità dà $f(\beta) = \beta$.
2. $\alpha = f^0(\alpha) \le \beta$. Sia $\delta \ge \alpha$ un punto fisso. Per induzione su $n$, $f^n(\alpha) \le \delta$: se $f^n(\alpha) \le \delta$, allora $f^{n+1}(\alpha) \le f(\delta) = \delta$, poiché $f$ è crescente. Quindi $\beta \le \delta$.
3. Se $S$ ha un elemento massimo, $\sup S$ è quell'elemento, un punto fisso. Se non è così, $\mu = \sup S$ è un limite, e $f(\mu) = \sup_{\gamma < \mu} f(\gamma)$. Ogni $\gamma < \mu$ sta sotto qualche $\delta \in S$, quindi $f(\gamma) < f(\delta) = \delta \le \mu$. Quindi $f(\mu) \le \mu$, e $f(\mu) \ge \mu$ per l'@ex:tfr-increasing.
4. Definisci $g$ con tre casi: $g(0)$ è il punto fisso minimo, $\sup_n f^n(0)$; $g(\alpha + 1)$ è il punto fisso minimo sopra $g(\alpha)$, cioè $\sup_n f^n(g(\alpha) + 1)$; e $g(\lambda) = \sup_{\beta < \lambda} g(\beta)$, un punto fisso per il punto 3. Allora $g$ è normale. Per induzione, $g(\alpha)$ è il punto fisso $\alpha$-esimo: ogni punto fisso è $g(\alpha)$ per un certo $\alpha$, precisamente il più piccolo $\alpha$ con $g(\alpha) \ge$ quel punto fisso.
:::

::: solution exr:tfr-mostowski-proof
1. Sia $X$ l'insieme degli $x \in A$ tali che $\pi(x) = \pi(y)$ implica $x = y$ per ogni $y \in A$. Supponi $\operatorname{pred}_R(x) \subseteq X$, e sia $\pi(x) = \pi(y)$. Se $z \mathrel{R} x$, allora $\pi(z) \in \pi(x) = \pi(y)$, quindi $\pi(z) = \pi(w)$ per un certo $w \mathrel{R} y$. Poiché $z \in X$, $z = w$, quindi $z \mathrel{R} y$. Nella direzione opposta, se $w \mathrel{R} y$, allora $\pi(w) \in \pi(x)$, quindi $\pi(w) = \pi(z)$ per un certo $z \mathrel{R} x$, e $z = w$ poiché $z \in X$. Quindi $x$ e $y$ hanno gli stessi predecessori, e $x = y$ poiché $R$ è estensionale. Quindi $x \in X$, e $X = A$.
2. Se $\pi(y) \in \pi(x)$, allora $\pi(y) = \pi(z)$ per un certo $z \mathrel{R} x$. Per il punto 1, $y = z$, quindi $y \mathrel{R} x$.
3. Sia $x \in A$. Ciascun elemento di $\sigma(x)$ appartiene a $T'$, poiché $T'$ è transitivo, quindi è $\sigma(y)$ per un certo $y$, e allora $y \mathrel{R} x$. Viceversa, $y \mathrel{R} x$ dà $\sigma(y) \in \sigma(x)$. Quindi $\sigma(x) = \{\sigma(y) : y \mathrel{R} x\}$. Questa è la ricorsione che definisce $\pi$, quindi $\sigma = \pi$ per l'unicità del @thm:tfr-recursion-wf, e $T' = \sigma[A] = \pi[A] = T$.
:::

::: solution exr:tfr-collapse-omega
1. $\pi(n) = n$ per ogni $n$, e l'immagine è $\omega$. Per induzione: $\pi(n) = \{\pi(m) : m < n\} = \{m : m < n\} = n$.
2. $\pi(n) = n - 1$ per $n \ge 1$, per induzione come nel punto 1. Allora $\pi(0) = \{\pi(n) : n \ge 1\} = \omega$. L'immagine è $\omega \cup \{\omega\} = \omega + 1$.
3. $\pi(0, k) = k$ per il punto 1. Allora $\pi(1, 0) = \{\pi(0, k) : k \in \omega\} = \omega$, e $\pi(1, n) = \omega + n$ per induzione su $n$, quindi $\pi(1, 3) = \omega + 3$. Infine $\pi(2, 0) = \omega \cup \{\omega + n : n \in \omega\} = \omega \cdot 2$, il limite minimo sopra $\omega$.
:::

::: solution exr:tfr-hartogs
1. Un buon ordinamento $<$ su $Y \subseteq X$ è un sottoinsieme di $Y \times Y \subseteq X \times X$. Quindi $(Y, <) \in \mathcal{P}(X) \times \mathcal{P}(X \times X)$, e la separazione con la formula «$<$ è un buon ordinamento su $Y$» dà $W(X)$.
2. Il tipo d'ordine di $(Y, <)$ è l'immagine del suo collasso, che il @thm:tfr-mostowski definisce a partire da $(Y, <)$ mediante una formula. Dunque è una funzione di classe su $W(X)$, e il rimpiazzamento dà l'insieme $h(X)$ dei suoi valori.
3. Se $(Y, <) \in W(X)$ ha tipo d'ordine $\alpha$, l'inversa del collasso è una biiezione da $\alpha$ su $Y$, un'iniezione $\alpha \to X$. Viceversa, un'iniezione $f : \alpha \to X$ trasporta l'ordine di $\alpha$ in un buon ordinamento della sua immagine, di tipo d'ordine $\alpha$. Se $\beta < \alpha$ e $\alpha \in h(X)$, allora $f \restriction \beta$ mostra che $\beta \in h(X)$. Quindi $h(X)$ è un insieme transitivo di ordinali, e un ordinale per la @prop:wo-sup. Se esistesse un'iniezione $h(X) \to X$, allora $h(X) \in h(X)$, cosa che nessun ordinale soddisfa.
4. Sia $X$ un insieme. Non esiste un'iniezione $h(X) \to X$, quindi per l'ipotesi esiste un'iniezione $f : X \to h(X)$. Allora $x \prec y \iff f(x) < f(y)$ è un buon ordinamento su $X$, poiché $f[X]$ è un insieme di ordinali.
5. Hartogs lavorava nel sistema di assiomi di Zermelo senza l'assioma della scelta. Per ogni insieme diede un insieme ben ordinato che non vi può essere applicato iniettivamente. Quindi la confrontabilità di due insiemi qualsiasi implica il teorema del buon ordinamento, e con esso l'assioma della scelta. Kanamori [@kanamori2012] riferisce che Hessenberg gli disse come descrivere i buoni ordinamenti mediante sistemi di segmenti finali, il che evita gli ordinali di von Neumann, non ancora definiti nel 1915. Il Capitolo 6 usa $h(X)$ per costruire gli ordinali iniziali.
:::

::: solution exr:tfr-cantor-derived
1. $P' = \{0\}$, poiché ogni intorno di $0$ contiene punti $1/n$, e ogni $1/n$ ha un intorno che non contiene altri punti di $P$. $P'' = \emptyset$, poiché un singolo punto non ha punti di accumulazione. Per il secondo insieme, una successione di punti $1/m + 1/n$ con $m$ e $n$ limitati prende solo un numero finito di valori. Altrimenti uno tra $m$ e $n$ cresce lungo una sottosuccessione, e il limite è un qualche $1/k$ oppure $0$. Ogni $1/k = 1/(2k) + 1/(2k)$ appartiene a $P$, quindi $P$ è chiuso, e $P' = \{0\} \cup \{1/k : k \ge 1\}$. Allora $P'' = \{0\}$ e $P''' = \emptyset$.
2. Un insieme derivato è sempre chiuso, e l'intersezione di insiemi chiusi è chiusa. Quindi ogni $P^{(\alpha)}$ è chiuso, per induzione. L'insieme derivato di un insieme chiuso $Q$ è un sottoinsieme di $Q$, quindi $P^{(\alpha + 1)} \subseteq P^{(\alpha)}$. Per induzione su $\beta$, $P^{(\beta)} \subseteq P^{(\alpha)}$ per $\alpha \le \beta$: il passo successore usa l'osservazione precedente, e in un limite $\beta$ l'insieme $P^{(\beta)}$ è un'intersezione che include $P^{(\alpha)}$ tra i suoi termini.
3. Per induzione su $\beta \ge \alpha$. Se $P^{(\beta)} = P^{(\alpha)}$, allora $P^{(\beta + 1)} = (P^{(\alpha)})' = P^{(\alpha)}$. In un limite $\lambda > \alpha$, gli insiemi $P^{(\beta)}$ con $\alpha \le \beta < \lambda$ sono tutti uguali a $P^{(\alpha)}$, e quelli precedenti lo contengono per il punto 2. Quindi l'intersezione è $P^{(\alpha)}$.
4. Fissa una lista $I_0, I_1, \dots$ degli intervalli aperti a estremi razionali. Sia $P^{(\alpha + 1)} \ne P^{(\alpha)}$. Poiché $P^{(\alpha + 1)} \subseteq P^{(\alpha)}$, l'insieme $P^{(\alpha)}$ ha un punto $x$ che non è un suo punto di accumulazione, e qualche $I_k$ interseca $P^{(\alpha)}$ esattamente in $\{x\}$. Manda $\alpha$ nel più piccolo $k$ di questo tipo. Se $\alpha < \beta$ vanno entrambi nello stesso $k$, allora $I_k \cap P^{(\beta)} \subseteq I_k \cap P^{(\alpha)} = \{x\}$, quindi $x \in P^{(\beta)} \subseteq P^{(\alpha + 1)}$, una contraddizione. Quindi gli $\alpha$ con $P^{(\alpha + 1)} \ne P^{(\alpha)}$ formano un insieme numerabile. Per il punto 3 formano un segmento iniziale degli ordinali, un ordinale numerabile $\alpha^*$, e $P^{(\alpha^* + 1)} = P^{(\alpha^*)}$.
5. Cantor definì gli insiemi derivati $P^{(n)}$ nel 1872, nel suo articolo sulle serie trigonometriche [@cantor1872]. Per superarli tutti, gli servivano indici oltre i numeri naturali, e la quinta parte della sua serie [@cantor1883] introdusse i numeri transfiniti. Lo stesso articolo dà il nome agli insiemi perfetti, quelli con $P' = P$, ed enuncia una prima forma del teorema secondo cui un insieme chiuso è l'unione di un insieme perfetto e di un insieme numerabile. Il punto 4 è il cuore di quel teorema: $P^{(\alpha^*)}$ è perfetto, e i punti rimossi lungo il percorso formano un insieme numerabile.
:::

::: solution exr:tfr-collapse-compute
1. I ranghi sono $a: 0$, $b: 1$, $c: 2$, $d: 2$, $e: 3$ e $f: 4$. Gli insiemi dei predecessori $\emptyset$, $\{a\}$, $\{b\}$, $\{a, b\}$, $\{a, c\}$ e $\{d, e\}$ sono distinti, quindi $R$ è estensionale.
2. $\pi(a) = \emptyset$ con codice $0$; $\pi(b) = \{\emptyset\}$ con codice $1$; $\pi(c) = \{\{\emptyset\}\}$ con codice $2$; $\pi(d) = \{\emptyset, \{\emptyset\}\}$ con codice $3$; $\pi(e) = \{\emptyset, \{\{\emptyset\}\}\}$ con codice $2^0 + 2^2 = 5$; $\pi(f) = \{\pi(d), \pi(e)\}$ con codice $2^3 + 2^5 = 40$.
3. No: $g$ ha l'insieme dei predecessori $\{a\}$, lo stesso di $b$. Il punto $g$ riceve il codice $1$, il codice di $b$, quindi il collasso non è iniettivo.
:::
