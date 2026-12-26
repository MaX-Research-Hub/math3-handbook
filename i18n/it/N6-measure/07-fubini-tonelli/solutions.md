---
title: Soluzioni
source: content/N6-measure/07-fubini-tonelli/solutions.md
source_hash: "d6911513"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:fub-rectangles
1. Per $0 \le x \le 1$, $E_x = [0, x]$, e $E_x = \emptyset$ per gli altri $x$. Per $0 \le y \le 1$, $E^y = [y, 1]$, e $E^y = \emptyset$ per gli altri $y$.
2. La diagonale è l'insieme degli zeri dell'applicazione continua $(x, y) \mapsto x - y$, quindi è chiusa. Per la @prop:fub-borel-plane appartiene a $\mathcal{B}(\mathbb{R}) \otimes \mathcal{B}(\mathbb{R})$.
3. Sì. L'applicazione $(x, y) \mapsto x - y$ è continua e $\mathbb{Q}$ è un insieme di Borel, quindi $\{f = 1\}$ è un insieme di Borel. La sezione $f_x$ è l'indicatrice di $x + \mathbb{Q}$, un insieme numerabile. Quindi $\int f_x \, dm = 0$ per ogni $x$.
:::

::: answer chk:fub-product-measure
1. Ogni punto ha massa $\frac12 \cdot \frac12 = \frac14$, quindi la risposta è $\frac34$.
2. Nel passaggio al complementare. La differenza $\nu(Y) - \nu(E_x)$ richiede $\nu(Y) < \infty$, e gli integrali si possono sottrarre solo quando sono finiti. Quindi anche $\mu$ deve essere finita.
3. $\int_0^1 m(E_x) \, dx = \int_0^1 x \, dx = \frac12$, e $\int_0^1 m(E^y) \, dy = \int_0^1 (1 - y) \, dy = \frac12$.
:::

::: answer chk:fub-tonelli
1. $\int_0^1 (x + y)^2 \, dx = \frac{(1 + y)^3 - y^3}{3} = \frac13 + y + y^2$, e il suo integrale rispetto a $y$ è $\frac13 + \frac12 + \frac13 = \frac76$. Per simmetria anche l'altro ordine dà $\frac76$.
2. La funzione integranda è positiva e continua, quindi si applica il teorema di Tonelli. L'integrale interno è $\int_0^1 (x + y)^{-3/2} \, dx = 2 y^{-1/2} - 2 (1 + y)^{-1/2}$, e il suo integrale rispetto a $y$ è $\big[ 4 \sqrt y - 4 \sqrt{1 + y} \big]_0^1 = 8 - 4 \sqrt 2 \approx 2.34$.
3. La dimostrazione usa funzioni semplici $\varphi_n \ge 0$ che crescono verso $f$, e il teorema della convergenza monotona. Entrambi richiedono $f \ge 0$. Per una funzione che assume entrambi i segni si può incontrare anche $\infty - \infty$.
:::

::: answer chk:fub-fubini
1. $|f| \le (x + y) e^{-x - y}$ e per il teorema di Tonelli $\int (x + y) e^{-x - y} = 2 \int_0^\infty x e^{-x} \, dx \int_0^\infty e^{-y} \, dy = 2$. Quindi $f$ è integrabile. Allora $\int f = \int\!\!\int x e^{-x - y} - \int\!\!\int y e^{-x - y} = 1 - 1 = 0$.
2. Per $x$ in un insieme di misura $\mu$ nulla, $f_x$ può non essere integrabile. Allora $\int f_x^+ \, d\nu$ e $\int f_x^- \, d\nu$ possono valere entrambi $\infty$, e la loro differenza non ha significato.
3. Con le proiezioni $\pi_1(x, y) = x$ e $\pi_2(x, y) = y$, la funzione $h$ è il prodotto di $f \circ \pi_1$ e $g \circ \pi_2$, quindi è misurabile. Il teorema di Tonelli dà $\int |h| = \int |f| \int |g| < \infty$. Allora l'@eq:fub-fubini dà $\int h = \int f(x) \big( \int g \big) dx = \int f \int g$.
:::

::: answer chk:fub-counterexamples
1. La riga $m$ contiene $b_{mm} = 1$ e $b_{m, m+1} = -1$, con somma $0$. La colonna $1$ contiene solo $b_{11} = 1$, e la colonna $n \ge 2$ contiene $b_{n-1, n} = -1$ e $b_{nn} = 1$. Quindi la somma per righe è $0$, mentre la somma per colonne è $1$. La matrice è la trasposta di $a_{mn}$ e i risultati si scambiano.
2. Per la regola del quoziente, $\frac{\partial}{\partial y} \frac{y}{x^2 + y^2} = \frac{(x^2 + y^2) - 2 y^2}{(x^2 + y^2)^2} = \frac{x^2 - y^2}{(x^2 + y^2)^2}$.
3. Nessuna delle due. Ciascuna è una risposta corretta per un ordine, e le due sono diverse. La misura prodotto del @thm:fub-product-measure richiede che entrambe le misure siano σ-finite, e la misura di conteggio su $[0, 1]$ non lo è.
:::

::: answer chk:fub-uses
1. Per $0 \le t < 1$, $\{x \in [0, 1] : x^2 > t\} = (\sqrt t, 1]$, con misura $1 - \sqrt t$. Per $t \ge 1$ l'insieme è vuoto. Quindi $\int_0^1 x^2 \, dx = \int_0^1 (1 - \sqrt t) \, dt = 1 - \frac23 = \frac13$.
2. $(\mathbf{1}_{[0, 1]} * \mathbf{1}_{[0, 2]})(x) = m\big([x - 1, x] \cap [0, 2]\big)$. Vale $x$ su $[0, 1]$, $1$ su $[1, 2]$, $3 - x$ su $[2, 3]$ e $0$ altrove. Il suo integrale è $\frac12 + 1 + \frac12 = 2 = 1 \cdot 2$, come afferma l'@eq:fub-convolution.
3. Nello scambio dell'ordine di $x$ e $s$. Il teorema di Tonelli lo permette senza alcuna verifica di integrabilità, poiché la funzione integranda è positiva.
:::

::: answer chk:fub-link-p1
1. $U_3$ prende le cifre $d_r$ con $r = 8 (2j + 1)$, cioè $d_8, d_{24}, d_{40}, \dots$.
2. Le cifre sono $d_1 = 1$, $d_2 = 0$, $d_3 = 1$, $d_4 = 1$, $d_5 = 0$, $d_6 = 1$. $U_0$ inizia con $d_1, d_3 = 1, 1$, e $U_1$ inizia con $d_2, d_6 = 0, 1$.
3. $\mathbb{E}[X] = 2$. Inoltre $\mathbb{P}(X > t) = 1$ su $[0, 1)$, $\frac23$ su $[1, 2)$, $\frac13$ su $[2, 3)$ e $0$ dopo. L'integrale vale $1 + \frac23 + \frac13 = 2$.
:::

::: answer chk:fub-strong-law
1. Le $X_i$ hanno tutte la stessa legge, quindi $\mathbb{P}(X_i > i) = \mathbb{P}(X_1 > i)$.
2. $1.5^n$ vale $1.5$, $2.25$, $3.375$, $5.06$, $7.59$, quindi $k_1, \dots, k_5 = 1, 2, 3, 5, 7$. I $k_n$ crescono come $\alpha^n$, perciò solo circa $\log_\alpha N$ di essi sono $\le N$. Questo rende $\sum_n 1/k_n^2$ con $k_n \ge i$ piccolo quanto $c / i^2$.
3. Nel passo 1, la @prop:fub-tail-formula richiede $X_1 \ge 0$. Nel passo 2, $X_1 \mathbf{1}_{\{X_1 \le i\}}$ cresce con $i$ solo quando $X_1 \ge 0$. Nel passo 3, la disuguaglianza $X_1^2 \cdot \frac{2}{\max(X_1, 1)} \le 2 X_1$ usa $X_1 \ge 0$. Nel passo 4, $T_m$ cresce con $m$ poiché $Y_i \ge 0$.
:::

## Esercizi

::: solution exr:fub-disc
Per $|x| \le 1$, $E_x = \big[-\sqrt{1 - x^2}, \sqrt{1 - x^2}\big]$, e $E_x = \emptyset$ per $|x| > 1$. Allo stesso modo $E^y = \big[-\sqrt{1 - y^2}, \sqrt{1 - y^2}\big]$ per $|y| \le 1$. Quindi
$$ m_2(E) = \int_{-1}^{1} 2 \sqrt{1 - x^2} \, dx = \pi , $$
poiché $\int_{-1}^1 \sqrt{1 - x^2} \, dx$ è l'area $\frac{\pi}{2}$ di un semidisco. Con $x = \sin \theta$ si ottiene $\int_{-\pi/2}^{\pi/2} \cos^2 \theta \, d\theta = \frac{\pi}{2}$.
:::

::: solution exr:fub-xy-triangle
Sul quadrato, entrambi gli ordini danno $\int_0^1 x \, dx \int_0^1 y \, dy = \frac14$. Sul triangolo,
$$ \int_0^1 x \Big( \int_0^x y \, dy \Big) dx = \int_0^1 \frac{x^3}{2} \, dx = \frac18, \qquad \int_0^1 y \Big( \int_y^1 x \, dx \Big) dy = \int_0^1 \frac{y - y^3}{2} \, dy = \frac12 \Big( \frac12 - \frac14 \Big) = \frac18 . $$
:::

::: solution exr:fub-dirac-product
Per un rettangolo, $(\delta_a \otimes \delta_b)(A \times B) = \delta_a(A) \delta_b(B)$, che vale $1$ quando $a \in A$ e $b \in B$, e $0$ altrimenti. Questo è $\delta_{(a, b)}(A \times B)$. Le due misure finite coincidono sul π-sistema dei rettangoli, che contiene $X \times Y$ e genera $\mathcal{A} \otimes \mathcal{B}$. Quindi sono uguali per il @thm:salg-uniqueness.

Per la seconda parte, il teorema di Tonelli con $\mu = \delta_a$ dà $\int f \, d(\delta_a \otimes \nu) = \int_X g \, d\delta_a$ con $g(x) = \int f(x, y) \, d\nu(y)$. Per una funzione misurabile $g \ge 0$, $\int g \, d\delta_a = g(a)$. È chiaro per le $g$ semplici, e vale per ogni $g \ge 0$ per il @thm:mct-monotone. Quindi l'integrale è $g(a) = \int f(a, y) \, d\nu(y)$.
:::

::: solution exr:fub-rectangle-algebra
Sia $\mathcal{E}$ la famiglia delle unioni finite e disgiunte di rettangoli misurabili. Contiene $X \times Y$.

- Due rettangoli si intersecano in un rettangolo: $(A \times B) \cap (A' \times B') = (A \cap A') \times (B \cap B')$. Quindi se $E = \bigcup_i R_i$ e $F = \bigcup_j S_j$ appartengono a $\mathcal{E}$, allora $E \cap F = \bigcup_{i, j} (R_i \cap S_j)$ è un'unione finita e disgiunta di rettangoli, e appartiene a $\mathcal{E}$.
- Il complementare di un rettangolo è $(A \times B)^c = (A^c \times Y) \cup (A \times B^c)$, un'unione disgiunta di due rettangoli. Quindi se $E = \bigcup_i R_i$ appartiene a $\mathcal{E}$, $E^c = \bigcap_i R_i^c$ è un'intersezione finita di insiemi di $\mathcal{E}$. Per il primo punto, appartiene a $\mathcal{E}$.

Una famiglia che contiene $X \times Y$ ed è chiusa per complementari e intersezioni finite è chiusa anche per unioni finite, poiché $E \cup F = (E^c \cap F^c)^c$. Quindi $\mathcal{E}$ è un'algebra.
:::

::: solution exr:fub-bad-cube
Per $x > 0$ fissato,
$$ \frac{\partial}{\partial y} \frac{y}{(x + y)^2} = \frac{(x + y) - 2y}{(x + y)^3} = \frac{x - y}{(x + y)^3} = f(x, y) . $$
Quindi $\int_0^1 f(x, y) \, dy = \frac{1}{(1 + x)^2}$ e $\int_0^1 \frac{dx}{(1 + x)^2} = 1 - \frac12 = \frac12$. Poiché $f(y, x) = -f(x, y)$, l'altro ordine dà $-\frac12$. La funzione è continua e la misura di Lebesgue è σ-finita. Quindi la condizione che non è soddisfatta è l'integrabilità: $\int |f| \, dm_2 = \infty$. Se $f$ fosse integrabile, il @thm:fub-fubini darebbe risposte uguali.
:::

::: solution exr:fub-power-log
Per $0 < x < 1$, $\frac{\partial}{\partial y} x^y = x^y \ln x$, quindi
$$ \frac{x^b - x^a}{\ln x} = \int_a^b x^y \, dy . $$
La funzione $x^y$ è continua e positiva su $(0, 1) \times [a, b]$. Per il teorema di Tonelli,
$$ \int_0^1 \frac{x^b - x^a}{\ln x} \, dx = \int_a^b \Big( \int_0^1 x^y \, dx \Big) dy = \int_a^b \frac{dy}{1 + y} = \ln \frac{1 + b}{1 + a} . $$
:::

::: solution exr:fub-sinc
Per $x > 0$, $\int_0^\infty e^{-xy} \, dy = \frac1x$. La funzione $e^{-xy} \sin x$ è continua e per il teorema di Tonelli
$$ \int_0^R \int_0^\infty e^{-xy} |\sin x| \, dy \, dx = \int_0^R \frac{|\sin x|}{x} \, dx \le R . $$
Quindi è integrabile su $(0, R) \times (0, \infty)$ e per il teorema di Fubini si può scambiare l'ordine di integrazione. Derivando $-e^{-yx} \frac{y \sin x + \cos x}{1 + y^2}$ rispetto a $x$ si ottiene $e^{-yx} \sin x$, quindi
$$ \int_0^R e^{-xy} \sin x \, dx = \frac{1 - e^{-Ry} (y \sin R + \cos R)}{1 + y^2} . $$
Integrando rispetto a $y$, con $\int_0^\infty \frac{dy}{1 + y^2} = \frac{\pi}{2}$, si ottiene la formula. Per il limite, $|y \sin R + \cos R| \le 1 + y$ e $\frac{1 + y}{1 + y^2} \le 1 + y$, quindi l'ultimo integrale è al più $\int_0^\infty e^{-Ry} (1 + y) \, dy = \frac1R + \frac{1}{R^2}$, che tende a $0$.
:::

::: solution exr:fub-layer-exp
Il primo membro è $\int_0^\infty e^{-x} \, dx = 1$. Per $0 < t < 1$, $\{e^{-x} > t\} = [0, -\ln t)$, con misura $-\ln t$. Per $t \ge 1$ l'insieme è vuoto. Il secondo membro è $\int_0^1 (-\ln t) \, dt = \big[ t - t \ln t \big]_0^1 = 1$.
:::

::: solution exr:fub-layer-powers
Per ogni $x$,
$$ |f(x)|^p = \int_0^{|f(x)|} p t^{p - 1} \, dt = \int_0^\infty p t^{p - 1} \mathbf{1}_{\{|f(x)| > t\}} \, dt . $$
L'insieme $\{(x, t) : |f(x)| - t > 0\}$ appartiene ad $\mathcal{A} \otimes \mathcal{B}(\mathbb{R})$, poiché $|f(x)| - t$ è una differenza di due funzioni misurabili di $(x, t)$. Quindi la funzione integranda è misurabile e $\ge 0$, e per il teorema di Tonelli si ha
$$ \int |f|^p \, d\mu = \int_0^\infty p t^{p - 1} \mu\{|f| > t\} \, dt = \int_0^\infty p t^{p - 1} \lambda_f(t) \, dt . $$
Per $p = 1$ questa è l'@eq:fub-layer-cake per $|f|$.
:::

::: solution exr:fub-uniform-pair
Poiché $X$ e $Y$ sono indipendenti, la legge congiunta di $(X, Y)$ è $m \otimes m$ su $[0, 1]^2$. La funzione $|x - y|$ è simmetrica, quindi
$$ \mathbb{E}[|X - Y|] = 2 \int_0^1 \int_0^x (x - y) \, dy \, dx = 2 \int_0^1 \frac{x^2}{2} \, dx = \frac13 . $$
La densità di $X + Y$ è $(\mathbf{1}_{[0, 1]} * \mathbf{1}_{[0, 1]})(s) = m\big([0, 1] \cap [s - 1, s]\big)$. Vale $s$ su $[0, 1]$, $2 - s$ su $[1, 2]$ e $0$ altrove: è la tenda della @sec:fub-uses.
:::

::: solution exr:fub-graph-null
L'applicazione $(x, y) \mapsto y - f(x)$ è la differenza tra $\pi_2$ e $f \circ \pi_1$. Entrambe sono misurabili rispetto a $\mathcal{B}(\mathbb{R}) \otimes \mathcal{B}(\mathbb{R})$, che è $\mathcal{B}(\mathbb{R}^2)$ per la @prop:fub-borel-plane. Il grafico $G$ è l'insieme dei punti in cui questa applicazione si annulla, quindi è un insieme di Borel. Ogni sezione $G_x = \{f(x)\}$ è composta da un solo punto, con $m(G_x) = 0$. Poiché $m_2 = m \otimes m$ sugli insiemi di Borel, l'@eq:fub-cavalieri dà $m_2(G) = \int m(G_x) \, dx = 0$.
:::

::: solution exr:fub-complete-proof
1. Un insieme di misura $\lambda$ nulla $E$ è contenuto in qualche $N \in \mathcal{A} \otimes \mathcal{B}$ con $(\mu \otimes \nu)(N) = 0$. Per l'@eq:fub-cavalieri, $\int \nu(N_x) \, d\mu = 0$, quindi $\nu(N_x) = 0$ per quasi ogni $x$. Per questi $x$, $E_x \subseteq N_x$. Poiché $\nu$ è completa, $E_x$ è $\nu$-misurabile con $\nu(E_x) = 0$.
2. Prima troviamo $g$. Per $f = \mathbf{1}_F$ con $F = G \cup M$, $G \in \mathcal{A} \otimes \mathcal{B}$ e $M$ contenuto in un insieme di misura nulla, prendiamo $g = \mathbf{1}_G$. Per linearità questo funziona per le $f$ semplici. Una $f$ generica è limite di funzioni semplici $\varphi_n$ (@thm:mfn-simple-approx). Prendiamo $g_n$ per $\varphi_n$, con $\varphi_n = g_n$ fuori dall'insieme di misura nulla $N_n$, e poniamo $g = \limsup_n g_n$. Allora $f = g$ fuori da $\bigcup_n N_n$, un insieme di misura nulla.

Sia $E$ l'insieme di misura nulla dove $f \ne g$. Per la parte 1, per quasi ogni $x$ l'insieme $E_x$ ha misura $\nu$ nulla. Per questi $x$, $f_x = g_x$ fuori da $E_x$. La sezione $g_x$ è misurabile per la @prop:fub-sections. Poiché $\nu$ è completa, la @prop:mfn-ae-change mostra che $f_x$ è $\nu$-misurabile, e $\int f_x \, d\nu = \int g_x \, d\nu$.

Ora usa il @thm:fub-tonelli o il @thm:fub-fubini per $g$. La funzione $x \mapsto \int g_x \, d\nu$ è $\mathcal{A}$-misurabile, e coincide con $\int f_x \, d\nu$ per quasi ogni $x$. Poiché $\mu$ è completa, $x \mapsto \int f_x \, d\nu$ è misurabile dove è definita. Infine, $\int f \, d\lambda = \int g \, d(\mu \otimes \nu)$, poiché $f = g$ tranne che su un insieme di misura $\lambda$ nulla. Questo dà l'@eq:fub-tonelli o l'@eq:fub-fubini per $f$. L'altro ordine è analogo.
:::

::: solution exr:fub-lebesgue-completion
Indichiamo con $\mathcal{L}_2$ gli insiemi misurabili secondo Lebesgue di $\mathbb{R}^2$.

1. $\mathcal{L} \otimes \mathcal{L} \subseteq \mathcal{L}_2$. Sia $A \in \mathcal{L}$. Per le parti 3 e 5 del @thm:omeas-regularity, $A = B \cup M$ con $B$ insieme di Borel e $M \subseteq Z$, dove $Z$ è un insieme di Borel con $m(Z) = 0$. Allora $A \times \mathbb{R} = (B \times \mathbb{R}) \cup (M \times \mathbb{R})$. Il primo insieme è di Borel. Il secondo è contenuto in $Z \times \mathbb{R}$, unione degli insiemi di Borel $Z \times [-n, n]$, ciascuno con misura $(m \otimes m)(Z \times [-n, n]) = 0$. Quindi $m_2(Z \times \mathbb{R}) = 0$. Poiché $m_2$ è completa, $A \times \mathbb{R} \in \mathcal{L}_2$. Allo stesso modo $\mathbb{R} \times A' \in \mathcal{L}_2$, quindi ogni rettangolo $A \times A' \in \mathcal{L}_2$.
2. $m_2 = m \otimes m$ su $\mathcal{L} \otimes \mathcal{L}$. Entrambe assegnano all'insieme $A \times A'$ la misura $m(A) m(A')$: per $m_2$, l'insieme differisce dal rettangolo di Borel $B \times B'$ solo su un insieme di misura nulla. I rettangoli formano un π-sistema e i quadrati $(-n, n]^2$ hanno misura finita. Quindi si applica la @prop:salg-sigma-finite-uniqueness.
3. Il completamento. Ogni insieme misurabile secondo Lebesgue del piano è un insieme di Borel meno una parte di un insieme di Borel di misura nulla, ancora per il @thm:omeas-regularity, la cui dimostrazione vale anche in $\mathbb{R}^2$, come osservato nella @sec:omeas-rn. Gli insiemi di Borel stanno in $\mathcal{L} \otimes \mathcal{L}$. Quindi ogni insieme di $\mathcal{L}_2$ appartiene al completamento di $\mathcal{L} \otimes \mathcal{L}$. Viceversa, un insieme del completamento è l'unione di un insieme di $\mathcal{L} \otimes \mathcal{L} \subseteq \mathcal{L}_2$ con una parte di un insieme di misura nulla, e appartiene a $\mathcal{L}_2$ poiché $m_2$ è completa. Le misure coincidono per la parte 2.
:::

::: solution exr:fub-parts
Poni $\mu = \mu_F$, $\nu = \mu_G$ e $S = (a, b]^2$. Dividi $S$ in $S_1 = \{(x, y) \in S : y \le x\}$ e $S_2 = \{(x, y) \in S : x < y\}$, entrambi insiemi di Borel. Poiché $G(x) = G(a) + \nu((a, x])$ per $x > a$, il teorema di Tonelli dà
$$ \int_{(a, b]} G \, d\mu = G(a) \big( F(b) - F(a) \big) + \int_{(a, b]} \nu\big((S_1)_x\big) \, d\mu(x) = G(a) \big( F(b) - F(a) \big) + (\mu \otimes \nu)(S_1) . $$
Gli insiemi $(a, y - \frac1n]$ crescono verso $(a, y)$, quindi $\mu((a, y)) = F(y-) - F(a)$, e nello stesso modo
$$ \int_{(a, b]} F(y-) \, d\nu(y) = F(a) \big( G(b) - G(a) \big) + (\mu \otimes \nu)(S_2) . $$
Somma le due uguaglianze. Poiché $(\mu \otimes \nu)(S_1) + (\mu \otimes \nu)(S_2) = (\mu \otimes \nu)(S) = \big(F(b) - F(a)\big) \big(G(b) - G(a)\big)$, la somma è $F(b) G(b) - F(a) G(a)$.

Per $F = G = \mathbf{1}_{[0, \infty)}$, $\mu = \nu = \delta_0$. Il primo membro è $G(0) + F(0-) = 1 + 0 = 1$, mentre il secondo è $1 \cdot 1 - 0 \cdot 0 = 1$. Con $F(y)$ al posto di $F(y-)$ il primo membro sarebbe $2$: il punto $(0, 0)$ della diagonale verrebbe contato due volte.
:::

::: solution exr:fub-normal
Sia $d_k(x) = \lfloor b^k x \rfloor - b \lfloor b^{k-1} x \rfloor$. Come nel @thm:fub-binary-digits, l'insieme $\{d_1 = a_1, \dots, d_n = a_n\}$ è un intervallo di lunghezza $b^{-n}$. Dunque le cifre sono indipendenti e ciascuna è uniforme su $\{0, \dots, b - 1\}$.

Fissa un blocco $w$ di $j$ cifre e un resto $r \in \{0, \dots, j - 1\}$. Poniamo $Z_q = 1$ quando le $j$ cifre a partire dalla posizione $qj + r + 1$ formano $w$, e $Z_q = 0$ altrimenti, per $q = 0, 1, \dots$. Le $Z_q$ usano insiemi di cifre disgiunti, quindi sono indipendenti, con $\mathbb{P}(Z_q = 1) = b^{-j}$. Per il @thm:fub-strong-law, $\frac1Q \sum_{q < Q} Z_q \to b^{-j}$ per quasi ogni $x$. Le posizioni $p \le n$ con resto $r$ sono $\frac{n}{j} + O(1)$. Somma sui $j$ resti: il numero di posizioni $p \le n$ in cui inizia $w$ è $j \cdot \frac{n}{j} b^{-j} + o(n) = n b^{-j} + o(n)$, per quasi ogni $x$. Le basi e i blocchi sono numerabili, e un'unione numerabile di insiemi di misura nulla ha misura nulla.
:::

::: solution exr:fub-fubini-1907
1. La misura di Lebesgue su $[0, 1]$ è completa e finita. Per l'@exr:fub-lebesgue-completion, il completamento di $m \otimes m$ è $m_2$. Quindi il @thm:fub-complete si applica a $f$ e dà la formula. L'integrale interno esiste per quasi ogni $x$.
2. L'insieme $\{\frac12\} \times V$ è contenuto in $\{\frac12\} \times [0, 1]$, che ha misura $m_2$ pari a $0 \cdot 1 = 0$. Poiché $m_2$ è completa, $f$ è misurabile secondo Lebesgue con $\int f \, dm_2 = 0$. Ma $f_{1/2} = \mathbf{1}_V$, che non è misurabile secondo Lebesgue. Per ogni altro $x$, $f_x = 0$. Quindi la formula vale, ma solo per quasi ogni $x$.
:::

::: solution exr:fub-tonelli-1909
Il teorema di Tonelli per $|f| \ge 0$ dà $\int |f| \, d(\mu \otimes \nu) = \int_X \big( \int_Y |f| \, d\nu \big) d\mu < \infty$. Quindi $f$ è integrabile e il @thm:fub-fubini dà l'@eq:fub-fubini. La verifica richiede solo un integrale iterato di $|f|$, in qualunque ordine.

Per l'esempio, $|f| \le \frac{e^{-y}}{1 + x^2}$, e $\int_0^\infty \int_0^\infty \frac{e^{-y}}{1 + x^2} \, dy \, dx = \frac{\pi}{2}$. Quindi $f$ è integrabile. Integra prima in $y$: $\int_0^\infty e^{-y} \sin(xy) \, dy = \frac{x}{1 + x^2}$. Poi
$$ \int f = \int_0^\infty \frac{x}{(1 + x^2)^2} \, dx = \Big[ -\frac{1}{2 (1 + x^2)} \Big]_0^\infty = \frac12 . $$
:::

::: solution exr:fub-compute
Ogni $X_i$ ha la legge esponenziale con media $1$, per la @prop:omeas-quantile. Poiché $X_0$ e $X_1$ sono indipendenti, $\mathbb{E}[X_0 X_1] = 1$ per il @thm:expectation-product-independent. Le loro deviazioni standard sono $1$ e $\sqrt 3$, quindi con $10\,000$ campioni le medie dovrebbero distare da $1$ meno di circa $0.03$ e $0.05$. Un'esecuzione ha usato le cifre di `Digits(n, s)` con i semi $s = 1, \dots, 10\,000$, un seme per ogni campione, e `Split` con $k = 4$ e $b = 30$.

Ha dato le medie $1.004$, $1.018$, $1.020$ e $0.985$, e $1.020$ per $X_0 X_1$. Le medie parziali di $X_0$ dopo $10$, $100$, $1000$ e $10\,000$ campioni erano $2.12$, $1.14$, $1.000$ e $1.004$. Con $b = 30$ cifre, $U_i \le 1 - 2^{-30}$, quindi $X_i \le 30 \ln 2 \approx 20.8$ è sempre finito.
:::

::: solution exr:fub-lean
Mathlib enuncia il teorema di Tonelli per misure s-finite, una classe che contiene quelle σ-finite. Il teorema `lintegral_lintegral_swap` richiede soltanto che la funzione della coppia sia misurabile quasi ovunque.

```lean
import Mathlib

open MeasureTheory

theorem swap_order {α β : Type*} [MeasurableSpace α] [MeasurableSpace β]
    {μ : Measure α} {ν : Measure β} [SFinite μ] [SFinite ν]
    (f : α → β → ENNReal) (hf : Measurable (Function.uncurry f)) :
    ∫⁻ x, ∫⁻ y, f x y ∂ν ∂μ = ∫⁻ y, ∫⁻ x, f x y ∂μ ∂ν :=
  lintegral_lintegral_swap hf.aemeasurable
```

Il codice è stato verificato con Lean 4.36.0 e Mathlib.
:::
