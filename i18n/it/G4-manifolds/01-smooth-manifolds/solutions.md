---
title: Soluzioni
source: content/G4-manifolds/01-smooth-manifolds/solutions.md
source_hash: "4e9ed8bf"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:smf-four-examples
1. Con $(x, y, z) = (2, -4, 2)$ ottieni $(x/z, y/z) = (1, -2)$ e $(y/x, z/x) = (-2, 1)$. Un secondo punto della retta, come $(-1, 2, -1)$, dà gli stessi numeri.
2. Manca il valore $u = \pi$, quindi l'applicazione omette la circonferenza $u = \pi$, i punti $\big( -(a + b\cos v), 0, b\sin v \big)$. Manca il valore $v = 0$, quindi omette anche la circonferenza esterna $v = 0$, i punti $\big( (a + b)\cos u, (a + b)\sin u, 0 \big)$. Queste due circonferenze si incontrano nell'unico punto $(-(a + b), 0, 0)$.
3. Il toro è compatto, quindi l'immagine di un omeomorfismo sarebbe un insieme aperto e compatto di $\mathbb{R}^2$, non vuoto. Un insieme compatto di $\mathbb{R}^2$ è chiuso e limitato. Un insieme non vuoto che è aperto e chiuso nello spazio connesso $\mathbb{R}^2$ è tutto $\mathbb{R}^2$, che non è limitato.
:::

::: answer chk:smf-charts
1. Qui $1 - z = 0.2$ e $1 + z = 1.8$. Quindi $\varphi_N(0, 0.6, 0.8) = (0, 3)$ e $\varphi_S(0, 0.6, 0.8) = (0, 1/3)$. Il primo punto ha il quadrato della lunghezza $9$, e $(0, 3)/9 = (0, 1/3)$.
2. Per l'@eq:smf-stereo-inverse con $\lVert \mathbf{u} \rVert^2 = 1$, $\varphi_N^{-1}(1, 0) = (2, 0, 0)/2 = (1, 0, 0)$, un punto dell'equatore. Con $\mathbf{u} = \mathbf{0}$, $\varphi_N^{-1}(0, 0) = (0, 0, -1)$, il polo sud.
3. No. Supponi che un intorno dell'origine sia omeomorfo a un insieme aperto di $\mathbb{R}$. La controimmagine dell'intorno attorno all'immagine dell'origine è un intorno $U$ omeomorfo a un intervallo aperto. Quindi $U$ senza l'origine ha esattamente due componenti. Ma $U$ contiene un segmento breve di ognuno dei quattro semassi, quindi $U$ senza l'origine si spezza in almeno quattro pezzi aperti disgiunti.
:::

::: answer chk:smf-atlases
1. Per l'@eq:smf-inversion, $\varphi_S \circ \varphi_N^{-1}(3, 4) = (3, 4)/25 = (0.12, 0.16)$. Il determinante jacobiano è $-1/\lVert \mathbf{u} \rVert^4 = -1/625$.
2. Sì. L'applicazione $\psi$ è liscia e $\psi'(t) = 3t^2 + 1 > 0$. Quindi $\psi$ è una biiezione di $\mathbb{R}$ su $\mathbb{R}$ e la sua inversa è liscia per il teorema della funzione inversa in una variabile. Tutte e due le applicazioni di transizione $\psi \circ \mathrm{id}^{-1} = \psi$ e $\mathrm{id} \circ \psi^{-1} = \psi^{-1}$ sono lisce.
3. Sì. Le applicazioni di transizione con la carta identità sono $\log$ su $(0, \infty)$ ed $\exp$ su $\mathbb{R}$, e tutte e due sono lisce. Una carta compatibile con ogni carta di $\mathcal{A}$ appartiene all'atlante massimale.
:::

::: answer chk:smf-examples
1. No. La matrice $\mathrm{diag}(1, 0)$ ha rango $1$, e $\mathrm{diag}(1, \varepsilon)$ ha rango $2$ per ogni $\varepsilon \ne 0$. Quindi nessuna palla intorno a $\mathrm{diag}(1, 0)$ è contenuta nell'insieme.
2. I prodotti $\alpha \times \beta \times \gamma$ di carte angolari, due scelte per ognuno dei tre fattori, danno $2^3 = 8$ carte. La dimensione è $1 + 1 + 1 = 3$.
3. Per l'@eq:smf-stereographic con $z$ sostituito da $-z$, $\varphi_S^{-1}(\mathbf{u}) = \big( 2\mathbf{u}, 1 - \lVert \mathbf{u} \rVert^2 \big)/(1 + \lVert \mathbf{u} \rVert^2)$. La sua terza coordinata è positiva esattamente quando $\lVert \mathbf{u} \rVert < 1$. Su questo insieme $\gamma_3^+ \circ \varphi_S^{-1}(\mathbf{u}) = 2\mathbf{u}/(1 + \lVert \mathbf{u} \rVert^2)$.
:::

::: answer chk:smf-projective
1. Per la retta passante per $(2, -4, 2)$: $\varphi_1 = (-4/2, 2/2) = (-2, 1)$, $\varphi_2 = (2/(-4), 2/(-4)) = (-1/2, -1/2)$ e $\varphi_3 = (2/2, -4/2) = (1, -2)$.
2. Un punto $[x : y : z]$ non appartiene a nessuna delle due carte quando $x = 0$ e $y = 0$. Quindi è il punto $[0 : 0 : 1]$.
3. La matrice $X$ ha righe $(1, 0)$, $(1, 1)$, $(0, 1)$ e $(1, 0)$. Qui $X_I$ ha righe $(1, 0)$ e $(1, 1)$, con inversa le cui righe sono $(1, 0)$ e $(-1, 1)$. Le righe $3$ e $4$ di $X X_I^{-1}$ sono $(-1, 1)$ e $(1, 0)$. Quindi il valore della carta è $\begin{pmatrix} -1 & 1 \\ 1 & 0 \end{pmatrix}$.
:::

::: answer chk:smf-rotations
1. La matrice manda $\mathbf{e}_1 \mapsto \mathbf{e}_2 \mapsto \mathbf{e}_3 \mapsto \mathbf{e}_1$, quindi fissa $(1, 1, 1)$. La sua traccia è $0 = 1 + 2\cos\theta$, quindi $\theta = 2\pi/3$. La parte antisimmetrica $(A - A^{\mathsf T})/2$ è $\sin\theta \, K$ con $K$ la matrice $\hat{\mathbf{n}}$ di $\mathbf{n} = (1, 1, 1)/\sqrt{3}$. Quindi $A$ è la rotazione di $2\pi/3$ attorno a $(1, 1, 1)/\sqrt{3}$.
2. È la rotazione di $\pi$ attorno a $\mathbf{e}_3$. Nella palla corrisponde alla coppia di punti antipodali $\pm \pi \mathbf{e}_3$ della sfera di bordo, che il quoziente incolla. L'@alg:smf-axis-angle restituisce $\pi \mathbf{e}_3$.
3. Per l'@eq:smf-cayley con $\theta = \pi/2$ e $\mathbf{n} = \mathbf{e}_1$, il vettore di Cayley è $-\tan(\pi/4) \, \mathbf{e}_1 = (-1, 0, 0)$.
:::

::: answer chk:smf-boundary
1. Sì. L'identità di $[0, 1)$ è una carta sull'insieme aperto $[0, 1)$ di $\mathbb{H}^1 = [0, \infty)$. Manda $0$ in $\partial \mathbb{H}^1$ e gli altri punti in $x > 0$. Quindi il bordo è $\{ 0 \}$.
2. Tutte e due le circonferenze $\lVert \mathbf{x} \rVert = 1$ e $\lVert \mathbf{x} \rVert = 2$. Vicino alla circonferenza esterna usa la carta dell'@ex:smf-closed-ball con $2 - \lVert \mathbf{x} \rVert$ come ultima coordinata, e vicino alla circonferenza interna usa $\lVert \mathbf{x} \rVert - 1$.
3. I punti della palla aperta $\lVert \mathbf{x} \rVert < 1$ sono punti interni, per la carta identità. I punti della sfera $S^2$ sono punti di bordo, per l'@ex:smf-closed-ball.
:::

::: answer chk:smf-link-g3
1. La parametrizzazione è l'inversa della carta grafico $\gamma_3^+(x, y, z) = (x, y)$ sull'emisfero superiore aperto $z > 0$.
2. Sì. Senza il suo vertice il cono è l'unione dei due insiemi disgiunti $z = \sqrt{x^2 + y^2}$ e $z = -\sqrt{x^2 + y^2}$ sopra $\mathbb{R}^2 \setminus \{ \mathbf{0} \}$. La funzione $\sqrt{x^2 + y^2}$ è liscia lì. Quindi le due carte grafico formano un atlante liscio, per la @prop:smf-graph-charts, e il cono privato del vertice è una varietà liscia $2$-dimensionale con due componenti.
:::

## Esercizi

::: solution exr:smf-circle-graph
L'inversa di $\gamma_2^+$ è $x \mapsto (x, \sqrt{1 - x^2})$ su $(-1, 1)$. L'intersezione dei domini è l'arco con $x > 0$ e $y > 0$, e $\gamma_2^+$ lo manda su $(0, 1)$. Quindi
$$ \gamma_1^+ \circ (\gamma_2^+)^{-1}(x) = \sqrt{1 - x^2} , \qquad 0 < x < 1 . $$
La sua derivata è $-x/\sqrt{1 - x^2}$, che è negativa su $(0, 1)$. L'applicazione è una biiezione di $(0, 1)$ in $(0, 1)$, e la sua inversa $y \mapsto \sqrt{1 - y^2}$ ha la stessa forma. Quindi è un diffeomorfismo. Le altre applicazioni di transizione hanno la stessa forma, con qualche segno cambiato.
:::

::: solution exr:smf-circle-one-chart
Supponi che $\varphi$ sia un omeomorfismo di $S^1$ su un insieme aperto $W$ di $\mathbb{R}$.

Con la compattezza: $W$ è compatto, quindi è chiuso e limitato. Non è vuoto, ed è aperto e chiuso nello spazio connesso $\mathbb{R}$. Quindi $W = \mathbb{R}$, che non è limitato.

Con la connessità: $W$ è connesso, quindi è un intervallo aperto $(a, b)$. Prendi un punto $p \in S^1$. Allora $S^1 \setminus \{ p \}$ è connesso, poiché è l'immagine di un intervallo aperto di angoli. Ma la sua immagine $(a, b) \setminus \{ \varphi(p) \}$ ha due componenti.
:::

::: solution exr:smf-gr-small
La dimensione di $\mathrm{Gr}(k, \mathbb{R}^n)$ è $k(n - k)$ e c'è una carta coordinata per ogni insieme $I$ di $k$ indici, quindi $\binom{n}{k}$ carte. Per $\mathrm{Gr}(2, \mathbb{R}^4)$: dimensione $4$ e $6$ carte. Per $\mathrm{Gr}(3, \mathbb{R}^5)$: dimensione $6$ e $10$ carte. Per $k = n - 1$: dimensione $n - 1$ e $n$ carte. Ogni iperpiano è determinato dalla sua retta normale, quindi $\mathrm{Gr}(n - 1, \mathbb{R}^n)$ è di nuovo $\mathbb{R}P^{n-1}$, come mostra l'@exr:smf-gr-dual per $n = 3$.
:::

::: solution exr:smf-odd-powers
L'inversa di $\psi_k$ è la radice $k$-esima reale, $t \mapsto t^{1/k}$, con il segno di $t$. Quindi $\psi_m \circ \psi_k^{-1}(t) = t^{m/k}$, letta con il segno di $t$. Se $m/k$ non è un intero, questa applicazione non è liscia in $0$: una derivata di ordine al più $\lceil m/k \rceil$ non è limitata intorno a $0$. Se $m/k$ è un intero maggiore di $1$, l'applicazione è liscia, ma la sua inversa $t^{k/m}$ non lo è. Quindi $\psi_k$ e $\psi_m$ sono compatibili esattamente quando $k = m$.

Quindi le carte forniscono infinite strutture lisce, un atlante massimale per ogni $k$ dispari, e tutte sono diverse tra loro. Il Capitolo 2 mostra che ognuna di esse è diffeomorfa alla struttura standard di $\mathbb{R}$, con l'applicazione $\psi_k$.
:::

::: solution exr:smf-stereo-sn
Scrivi $s = \lVert \mathbf{u} \rVert^2$. Come nell'@eq:smf-stereo-inverse, $\varphi_N^{-1}(\mathbf{u}) = (2\mathbf{u}, s - 1)/(s + 1)$. Allora $1 + x^{n+1} = 2s/(s + 1)$ e
$$ \varphi_S \circ \varphi_N^{-1}(\mathbf{u}) = \frac{2\mathbf{u}}{s + 1} \cdot \frac{s + 1}{2s} = \frac{\mathbf{u}}{s} . $$
Le derivate parziali di $u^i/s$ sono $\delta^i_j/s - 2u^i u^j/s^2$. Quindi la matrice jacobiana è $s^{-1}(I - 2\mathbf{v}\mathbf{v}^{\mathsf T})$ con il versore $\mathbf{v} = \mathbf{u}/\lVert \mathbf{u} \rVert$. La matrice $I - 2\mathbf{v}\mathbf{v}^{\mathsf T}$ è la riflessione rispetto all'iperpiano ortogonale a $\mathbf{v}$, con determinante $-1$. Quindi il determinante jacobiano è $-s^{-n} = -\lVert \mathbf{u} \rVert^{-2n}$.
:::

::: solution exr:smf-circle-charts
Dimostriamo prima l'identità. Con $h = \theta/2$,
$$ \tan\Big( \frac{\pi}{4} + h \Big) = \frac{\cos h + \sin h}{\cos h - \sin h} = \frac{(\cos h + \sin h)^2}{\cos^2 h - \sin^2 h} = \frac{1 + \sin\theta}{\cos\theta} = \frac{\cos\theta}{1 - \sin\theta} , $$
dove l'ultimo passaggio usa $(1 + \sin\theta)(1 - \sin\theta) = \cos^2\theta$.

Il dominio di $\alpha_\pi$ è $S^1 \setminus \{ (-1, 0) \}$ e quello di $\varphi_N$ è $S^1 \setminus \{ (0, 1) \}$. Quindi l'intersezione ha gli angoli $\theta \in (-\pi, \pi/2) \cup (\pi/2, \pi)$ e lì l'applicazione di transizione è $\theta \mapsto \tan(\pi/4 + \theta/2)$. Su $(-\pi, \pi/2)$ l'angolo $\pi/4 + \theta/2$ percorre $(-\pi/4, \pi/2)$ e su $(\pi/2, \pi)$ percorre $(\pi/2, 3\pi/4)$. Su ogni pezzo $\tan$ è liscia con derivata positiva $\frac12 \sec^2$ e la sua inversa è $s \mapsto 2\arctan s - \pi/2$ più $0$ o $2\pi$, che è liscia. Le immagini sono $(-1, \infty)$ e $(-\infty, -1)$, quindi l'applicazione di transizione è un diffeomorfismo su $\mathbb{R} \setminus \{ -1 \} = \varphi_N(\text{intersezione})$.
:::

::: solution exr:smf-rp1
1. Moltiplicando $(x, y)$ per $\lambda \ne 0$ si moltiplicano numeratore e denominatore di $Q$ per $\lambda^2$. Quindi $Q$ è ben definita. Con $x + iy = re^{i\theta}$, il numeratore è la coppia delle parti reale e immaginaria di $(x + iy)^2 = r^2 e^{2i\theta}$. Quindi $Q[x : y]$ è il punto $e^{2i\theta}$ di $S^1$. Una retta di $\mathbb{R}^2$ determina $\theta$ a meno di un multiplo di $\pi$, quindi $2\theta$ è determinato a meno di un multiplo di $2\pi$. Ogni punto $e^{i\beta}$ di $S^1$ viene da una sola retta, con $\theta = \beta/2$. Quindi $Q$ è una biiezione.
2. Qui $\varphi_1^{-1}(s) = [1 : s]$, e $Q[1 : s] = (1 - s^2, 2s)/(1 + s^2)$. La sua prima coordinata è maggiore di $-1$, quindi appartiene al dominio di $\sigma_-$. Inoltre $1 + x = 2/(1 + s^2)$, e $\sigma_-(Q[1 : s]) = 2s/2 = s$. Allo stesso modo $Q[s : 1] = (s^2 - 1, 2s)/(s^2 + 1)$ e $1 - x = 2/(s^2 + 1)$, quindi $\sigma_+(Q[s : 1]) = s$.
3. La parte 2 dice che $\sigma_- \circ Q = \varphi_1$ su $U_1$ e $\sigma_+ \circ Q = \varphi_2$ su $U_2$. Inoltre $Q[0 : 1] = (-1, 0)$ e $Q[1 : 0] = (1, 0)$, quindi $Q(U_1)$ e $Q(U_2)$ sono i domini di $\sigma_-$ e $\sigma_+$. Quindi $Q$ è un omeomorfismo e trasporta l'atlante $\{ \varphi_1, \varphi_2 \}$ nell'atlante $\{ \sigma_-, \sigma_+ \}$ di $S^1$. Le carte $\sigma_\pm$ sono le carte stereografiche da $(\pm 1, 0)$ e sono compatibili con $\varphi_N$ e $\varphi_S$. Per esempio, $\sigma_+ \circ \varphi_N^{-1}(t) = (t + 1)/(t - 1)$ per $t \ne 1$, un'applicazione liscia con inversa liscia della stessa forma. Il Capitolo 2 chiama un'applicazione come $Q$ un diffeomorfismo.
:::

::: solution exr:smf-torus-quotient
1. Due punti di un quadrato aperto di lato $1$ differiscono per un vettore con tutte e due le coordinate in $(-1, 1)$. Quindi non differiscono mai per un vettore non nullo di $\mathbb{Z}^2$, e $q$ è iniettiva su $W_{\mathbf{a}}$. L'applicazione $q$ è aperta, poiché $q^{-1}(q(O))$ è l'unione delle traslazioni $O + \mathbf{n}$, $\mathbf{n} \in \mathbb{Z}^2$. Quindi $q|_{W_{\mathbf{a}}}$ è un omeomorfismo sull'insieme aperto $q(W_{\mathbf{a}})$, e $\chi_{\mathbf{a}}$ è un omeomorfismo su $W_{\mathbf{a}}$. I quattro quadrati con centri $(0, 0)$, $(\frac12, 0)$, $(0, \frac12)$ e $(\frac12, \frac12)$ coprono già $T$. Per due carte, $\chi_{\mathbf{b}} \circ \chi_{\mathbf{a}}^{-1}(\mathbf{x})$ è il punto di $W_{\mathbf{b}}$ che differisce da $\mathbf{x}$ per un vettore di $\mathbb{Z}^2$. Quindi su ognuno degli insiemi aperti disgiunti $W_{\mathbf{a}} \cap (W_{\mathbf{b}} - \mathbf{n})$ è $\mathbf{x} \mapsto \mathbf{x} + \mathbf{n}$, che è liscia.
2. $E$ è ben definita, poiché $e^{2\pi i(s + n)} = e^{2\pi i s}$, ed è una biiezione, poiché $e^{2\pi i s}$ determina $s$ a meno di un intero. È continua, così come lo è $E \circ q$. Ogni punto di $S^1 \times S^1$ ha vicino un prodotto di carte angolari $\alpha \times \beta$. In una carta di questo tipo, $(\alpha \times \beta) \circ E \circ \chi_{\mathbf{a}}^{-1}(s, t) = (2\pi s + c_1, 2\pi t + c_2)$ vicino a ogni punto, con costanti $c_1, c_2$ che sono multipli di $2\pi$. Questa applicazione è liscia con inversa liscia. Quindi $E$ è un omeomorfismo, poiché lo è nelle carte, e $T$ è di Hausdorff perché lo è $S^1 \times S^1$. Le carte $\chi_{\mathbf{a}} \circ E^{-1}$ sono compatibili con i prodotti di carte angolari.
:::

::: solution exr:smf-hemisphere
Intorno a un punto dell'equatore con $x > 0$, sia $\varphi(x, y, z) = (y, z)$ su $H \cap \{ x > 0 \}$. Manda questo insieme sul semidisco $\{ y^2 + z^2 < 1, z \ge 0 \}$, un insieme aperto di $\mathbb{H}^2$, con inversa $(y, z) \mapsto (\sqrt{1 - y^2 - z^2}, y, z)$. L'inversa si estende a un'applicazione liscia sul disco aperto, quindi l'applicazione è liscia nel senso della @sec:smf-boundary. Allo stesso modo, $(x, y, z) \mapsto (y, z)$ su $x < 0$ e $(x, y, z) \mapsto (x, z)$ su $y > 0$ e su $y < 0$ sono carte. Insieme a $\gamma_3^+$ su $z > 0$ coprono $H$.

Le applicazioni di transizione sono lisce. Dalla carta su $x > 0$ a $\gamma_3^+$ l'applicazione è $(y, z) \mapsto (\sqrt{1 - y^2 - z^2}, y)$ su $z > 0$. Dalla carta su $x > 0$ alla carta su $y > 0$ è $(y, z) \mapsto (\sqrt{1 - y^2 - z^2}, z)$ su $y > 0$. Le altre hanno la stessa forma. Le carte mandano i punti con $z = 0$ su $\partial \mathbb{H}^2$, e i punti con $z > 0$ nel semipiano aperto. Quindi $\partial H$ è l'equatore.
:::

::: solution exr:smf-two-subspaces
Sia $\mathbf{a} \notin A$. Se $\mathbf{a} \notin B$, allora $\mathbf{a} \notin A \cup B$. Altrimenti $\mathbf{a} \in B$. Sia $\mathbf{b} \notin B$. Se $\mathbf{b} \notin A$, siamo di nuovo conclusi. Altrimenti $\mathbf{b} \in A$. Ora considera $\mathbf{a} + \mathbf{b}$. Se fosse in $A$, allora $\mathbf{a} = (\mathbf{a} + \mathbf{b}) - \mathbf{b} \in A$. Se fosse in $B$, allora $\mathbf{b} = (\mathbf{a} + \mathbf{b}) - \mathbf{a} \in B$. Tutte e due le conclusioni sono false, quindi $\mathbf{a} + \mathbf{b} \notin A \cup B$.
:::

::: solution exr:smf-gr-dual
Il complemento ortogonale di un piano passante per $0$ in $\mathbb{R}^3$ è una retta passante per $0$, e il complemento di una retta è un piano. Poiché $(S^\perp)^\perp = S$, l'applicazione $D$ è una biiezione con inversa $L \mapsto L^\perp$.

Il piano $z = ax + by$ è l'insieme dei punti ortogonali a $(a, b, -1)$. Quindi $D$ lo manda in $[a : b : -1]$ e $\varphi_3[a : b : -1] = (-a, -b)$. Il dominio della carta è l'insieme dei piani che non contengono l'asse $z$, e $D$ lo manda sull'insieme $U_3$ delle rette con terza coordinata non nulla. Nelle due carte $D$ è $(a, b) \mapsto (-a, -b)$, un'applicazione lineare con inversa lineare. Le altre carte danno lo stesso risultato dopo una permutazione delle coordinate, quindi $D$ è liscia con inversa liscia.
:::

::: solution exr:smf-chart-lemma-conditions
1. Sia $M$ la retta con due origini, con le carte $\varphi_1, \varphi_2$ dalle due copie su $\mathbb{R}$. Ogni carta è una biiezione su $\mathbb{R}$ e $\varphi_1(U_1 \cap U_2) = \mathbb{R} \setminus \{ 0 \}$ è aperto. Le applicazioni di transizione sono l'identità di $\mathbb{R} \setminus \{ 0 \}$ e due carte coprono lo spazio. Quindi valgono le condizioni da 1 a 4. Nessuna carta contiene tutte e due le origini $0_1$ e $0_2$, e gli unici domini che le contengono sono $U_1$ e $U_2$, che si incontrano. Quindi la condizione 5 non vale. La topologia non è di Hausdorff, per la @prop:smf-two-origins.
2. Ora il punto $t \ne 0$ della prima copia è il punto $1/t$ della seconda. Valgono le condizioni da 1 a 4 come prima, e l'applicazione di transizione $t \mapsto 1/t$ su $\mathbb{R} \setminus \{ 0 \}$ è liscia. I punti $0_1$ e $0_2$ anche questa volta non appartengono a nessuna carta comune e $U_1, U_2$ si incontrano. Quindi la condizione 5 non vale per le due carte. Aggiungi le restrizioni di $\varphi_1$ e $\varphi_2$ agli insiemi $U'_1 = \varphi_1^{-1}(-1, 1)$ e $U'_2 = \varphi_2^{-1}(-1, 1)$. Un punto di $U'_1$ diverso da $0_1$ è il punto $1/t$ della seconda copia, con $\lvert 1/t \rvert > 1$. Quindi $U'_1$ e $U'_2$ sono disgiunti e separano $0_1$ da $0_2$. Due punti diversi da $0_2$ stanno insieme in $U_1$ e due punti diversi da $0_1$ stanno insieme in $U_2$. Valgono le condizioni 2 e 3 per le nuove carte, poiché $\varphi_1(U_1 \cap U'_2) = \{ \lvert t \rvert > 1 \}$ e così via. L'applicazione dalla prima copia con $\varphi_N^{-1}$ di $S^1$, e dalla seconda copia con $\varphi_S^{-1}$, è una biiezione su $S^1$, poiché $\varphi_S \circ \varphi_N^{-1}(t) = 1/t$. Porta le carte nelle carte stereografiche.
3. Prendi $M = \mathbb{R} \times \mathbb{R}$ come insieme e per ogni $a \in \mathbb{R}$ la carta $U_a = \mathbb{R} \times \{ a \}$, $\varphi_a(t, a) = t$. Le carte sono biiezioni su $\mathbb{R}$, carte distinte hanno domini disgiunti e l'applicazione di transizione di una carta con se stessa è l'identità. Quindi valgono le condizioni 1, 2, 3 e 5. Nessuna famiglia numerabile degli $U_a$ copre $M$, quindi la condizione 4 non vale. Con la topologia del lemma, $M$ è un'unione non numerabile di rette aperte disgiunte. Non è a base numerabile.
:::

::: solution exr:smf-gr-atlas
Le righe di $X$ con gli indici in $J = \{ 1, 3 \}$ formano $X_J = \begin{pmatrix} 1 & 0 \\ a & b \end{pmatrix}$, con $\det X_J = b$. Quindi il dominio è l'insieme $b \ne 0$. Lì $X_J^{-1} = \begin{pmatrix} 1 & 0 \\ -a/b & 1/b \end{pmatrix}$. Le righe $2$ e $4$ di $X X_J^{-1}$ sono $(0, 1) X_J^{-1} = (-a/b, 1/b)$ e $(c, d) X_J^{-1} = (c - ad/b, d/b)$. Quindi l'applicazione di transizione è
$$ \begin{pmatrix} a & b \\ c & d \end{pmatrix} \mapsto \begin{pmatrix} -a/b & 1/b \\ c - ad/b & d/b \end{pmatrix} , \qquad b \ne 0 . $$
È un'applicazione razionale con denominatore $b$, quindi è liscia sul suo dominio, come afferma la @prop:smf-grassmannian-dimension.
:::

::: solution exr:smf-gr-compact
L'insieme $\mathcal{V}$ è chiuso in $\mathbb{R}^{nk}$, come insieme dove la funzione continua $X \mapsto X^{\mathsf T} X$ vale $I$. È limitato, poiché ogni colonna di $X$ è un versore. Quindi $\mathcal{V}$ è compatto. Ogni sottospazio di dimensione $k$ ha una base ortonormale, per il processo di Gram-Schmidt, e la matrice delle sue colonne appartiene a $\mathcal{V}$. Quindi $\pi$ è suriettiva.

Per una carta coordinata con insieme degli indici $I$, l'insieme $\mathcal{V}_I = \{ X \in \mathcal{V} : \det X_I \ne 0 \}$ è aperto in $\mathcal{V}$, e $\pi(X) \in U_I$ esattamente quando $X \in \mathcal{V}_I$. Su $\mathcal{V}_I$, il valore della carta $\varphi_I(\pi(X))$ è la matrice delle righe di $X X_I^{-1}$ fuori da $I$. I suoi elementi sono funzioni razionali degli elementi di $X$, quindi questa applicazione è continua. Poiché $\varphi_I$ è un omeomorfismo dell'insieme aperto $U_I$, l'applicazione $\pi$ è continua su ogni $\mathcal{V}_I$, e questi insiemi coprono $\mathcal{V}$. Quindi $\pi$ è continua, e $\mathrm{Gr}(k, \mathbb{R}^n) = \pi(\mathcal{V})$ è compatto.
:::

::: solution exr:smf-log-chart
Per la @prop:smf-so3-ball, $F$ è continua e iniettiva su $B$. Una rotazione di angolo $\theta < \pi$ attorno a $\mathbf{n}$ è $F(\theta\mathbf{n})$, quindi $F(B) = V$. Per l'@eq:smf-cayley, con $\theta = \lVert \mathbf{v} \rVert$ e $\mathbf{n} = \mathbf{v}/\lVert \mathbf{v} \rVert$,
$$ h(\mathbf{v}) = c \circ F(\mathbf{v}) = -\tan(\lVert \mathbf{v} \rVert/2) \, \frac{\mathbf{v}}{\lVert \mathbf{v} \rVert} , \qquad h(\mathbf{0}) = \mathbf{0} . $$
La funzione $r \mapsto \tan(r/2)$ cresce da $0$ a $\infty$ su $[0, \pi)$. Quindi $h$ è una biiezione di $B$ su $\mathbb{R}^3$, con inversa $\mathbf{w} \mapsto -2\arctan(\lVert \mathbf{w} \rVert) \, \mathbf{w}/\lVert \mathbf{w} \rVert$. Lontano da $\mathbf{0}$ tutte e due le applicazioni sono lisce. In $\mathbf{0}$, scrivi $h(\mathbf{v}) = -g(\lVert \mathbf{v} \rVert^2) \, \mathbf{v}$, dove $g(r^2) = \tan(r/2)/r$. La serie di potenze di $\tan(r/2)/r$ contiene solo potenze pari di $r$, quindi $g$ è liscia vicino a $0$ e $h$ è liscia. L'inversa è liscia in $\mathbf{0}$ con lo stesso ragionamento, poiché $\arctan(r)/r$ contiene anch'essa solo potenze pari.

Quindi $h$ è un diffeomorfismo di $B$ su $\mathbb{R}^3$. Poiché $c$ è un omeomorfismo di $V$ su $\mathbb{R}^3$ per la @prop:smf-cayley, $F = c^{-1} \circ h$ è un omeomorfismo di $B$ su $V$. Le applicazioni di transizione di $(V, F^{-1})$ con la carta di Cayley $(V, c)$ sono $h$ e $h^{-1}$, che sono lisce. Per una seconda carta di Cayley $c_B$ l'applicazione di transizione è $(c_B \circ c^{-1}) \circ h$, che è liscia per il @thm:smf-so3, e lo è anche la sua inversa. Quindi $(V, F^{-1})$ è compatibile con l'atlante del @thm:smf-so3, e appartiene all'atlante massimale.
:::

::: solution exr:smf-product-boundary
Per una carta $(U, \varphi)$ di $M$, sia
$$ \Phi_0(p, t) = (\varphi(p), t) \text{ su } U \times [0, 1) , \qquad \Phi_1(p, t) = (\varphi(p), 1 - t) \text{ su } U \times (0, 1] . $$
Tutte e due le applicazioni vanno su insiemi aperti di $\mathbb{R}^n \times [0, \infty) = \mathbb{H}^{n+1}$ e sono omeomorfismi. Coprono $M \times [0, 1]$, che è di Hausdorff e a base numerabile come prodotto. Un'applicazione di transizione è $(\mathbf{x}, t) \mapsto (\psi \circ \varphi^{-1}(\mathbf{x}), t)$ oppure $(\psi \circ \varphi^{-1}(\mathbf{x}), 1 - t)$, che è liscia, con un prolungamento liscio a un aperto di $\mathbb{R}^{n+1}$. Quindi queste carte formano un atlante liscio. Mandano i punti con $t = 0$ oppure $t = 1$ su $\partial \mathbb{H}^{n+1}$, e gli altri sul semispazio aperto. Quindi $\partial(M \times [0, 1]) = M \times \{ 0, 1 \}$.

Per il quadrato, anche il primo fattore $[0, 1]$ ha un bordo. La carta prodotto nell'angolo $(0, 0)$ manda un intorno su un pezzo $\{ x \ge 0, y \ge 0 \}$ di un quarto di piano, che non è un insieme aperto di $\mathbb{H}^2$. Quindi le carte prodotto non sono carte nel senso della @def:smf-manifold-with-boundary. Esistono omeomorfismi di un intorno dell'angolo su un insieme aperto di $\mathbb{H}^2$, ma per l'Attenzione della @sec:smf-boundary nessuno di essi è liscio con inversa liscia nelle coordinate prodotto.
:::

::: solution exr:smf-riemann
Nella Parte I, §1, Riemann distingue le varietà discrete da quelle continue e chiama punti i casi particolari di una varietà continua. Nel §2 costruisce le varietà estese passo per passo. Un punto che si muove in modo determinato attraverso una varietà continua dà una varietà estesa a una dimensione. Una varietà estesa a una dimensione che passa in un'altra in modo determinato dà una varietà estesa a due dimensioni. In generale una varietà estesa a $n$ dimensioni nasce da una varietà estesa a $(n - 1)$ dimensioni in questo modo.

Nel §3 procede nella direzione opposta. Una funzione continua della posizione i cui insiemi di livello sono varietà di una dimensione inferiore seziona la varietà in questi insiemi di livello. Ripetendo questo passo si riduce la determinazione di una posizione a $n$ determinazioni di una quantità, le $n$ coordinate.

Mancano la topologia, con la proprietà di Hausdorff e la base numerabile, le carte come omeomorfismi su insiemi aperti e qualsiasi condizione sui cambi di coordinate, come la loro regolarità. Riemann lavora con un sistema di coordinate alla volta e il passaggio tra sistemi non è il suo argomento nella Parte I.

Alla fine del §3 nomina le varietà in cui una posizione non richiede un numero finito di determinazioni di una grandezza, ma una serie infinita di esse o una varietà continua di esse. I suoi esempi sono le possibili determinazioni di una funzione su una regione data e le possibili forme di una figura spaziale. In tedesco: «Solche Mannigfaltigkeiten bilden z. B. die möglichen Bestimmungen einer Function für ein gegebenes Gebiet, die möglichen Gestalten einer räumlichen Figur u. s. w.»
:::

::: solution exr:smf-whitney
Le applicazioni $\phi_i \colon Q \to M$ di Whitney sono iniezioni, con immagini $U_i$. Le loro inverse $\phi_i^{-1} \colon U_i \to Q$ sono carte sulla palla aperta $Q$, come nella condizione 1. L'ipotesi $(\alpha)$, che gli insiemi $U_i$ coprano $M$ con un numero finito o numerabile di applicazioni, è la condizione 4. L'ipotesi $(\beta)$, che ogni $Q_{ij} = \phi_i^{-1}(U_j)$ sia aperto, è la condizione 2. L'ipotesi $(\delta)$, che $h_{ij} = \phi_j^{-1}\phi_i$ sia di classe $C^r$ con un determinante jacobiano mai nullo, è la condizione 3, con $C^r$ al posto di liscia. Per una $h_{ij}$ liscia con inversa liscia $h_{ji}$, la condizione sul determinante segue dalla regola della catena.

L'ipotesi $(\gamma)$ esclude una successione $x_k$ in $Q_{ij}$ con $x_k \to x \in Q - Q_{ij}$ e $h_{ij}(x_k) \to x' \in Q - Q_{ji}$. In tal caso i punti $\phi_i(x)$ e $\phi_j(x')$ sarebbero due punti distinti che sono limiti della stessa successione $\phi_i(x_k)$. Quindi $(\gamma)$ rende $M$ Hausdorff, come fa la condizione 5. Nella retta con due origini, con $x_k = 1/k$, la successione $h_{12}(x_k) = 1/k$ tende a $0 \notin Q_{21}$, cosa che $(\gamma)$ esclude. Whitney definisce quindi i punti limite in $M$ a partire dalle applicazioni, così come il lemma definisce la topologia.

Nell'introduzione il «primo teorema fondamentale» è che la prima definizione, per intorni con cambi di coordinate lisci, non è più generale della seconda, per sottoinsiemi di uno spazio euclideo. Ogni varietà differenziabile ha un embedding in uno spazio euclideo, e può anzi diventare una varietà analitica in qualche $E_n$. Il Capitolo 4 dimostra la parte dell'embedding. In una nota a piè di pagina Whitney chiama «la varietà dei $k$-piani per un punto in uno spazio $n$-dimensionale» la grassmanniana della @def:smf-grassmannian.
:::

::: solution exr:smf-compute
1. Per l'@eq:smf-stereo-inverse, $\varphi_N^{-1}(\mathbf{u}) = (2\mathbf{u}, s - 1)/(s + 1)$ con $s = \lVert \mathbf{u} \rVert^2$. La sua terza coordinata è positiva esattamente quando $s > 1$, e lì $\gamma_3^+ \circ \varphi_N^{-1}(\mathbf{u}) = 2\mathbf{u}/(s + 1)$. La matrice jacobiana è $\frac{2}{s + 1} \big( I - \frac{2\mathbf{u}\mathbf{u}^{\mathsf T}}{s + 1} \big)$. In dimensione $2$ il suo determinante è $\frac{4}{(s + 1)^2} \big( 1 - \frac{2s}{s + 1} \big) = \frac{4(1 - s)}{(1 + s)^3}$.
2. Il test `TestNorthToUpperGraph` confronta le forme chiuse con `Transition` e `Jacobian` in $1000$ punti casuali di $[-3, 3]^2$, e verifica che `Transition` segnali l'intersezione esattamente quando $s > 1$. In $\mathbf{u} = (2, 0)$ il determinante è $4(1 - 4)/125 = -12/125 = -0.096$.
3. `TestGraphAtlas` esegue `Check` sulle $56$ coppie ordinate di carte distinte. Tutte le coppie si sovrappongono tranne le $6$ coppie ordinate di carte grafico opposte, $\gamma_i^+$ e $\gamma_i^-$ per $i = 1, 2, 3$, i cui domini sono emisferi aperti opposti. Quindi $50$ coppie si sovrappongono e ognuna di esse supera il test.
:::

::: solution exr:smf-lean
Mathlib possiede l'istanza `EuclideanSpace.instIsManifoldSphere`, che rende ogni sfera in uno spazio euclideo una varietà liscia, con le carte stereografiche. Così `inferInstance` la trova. La seconda dimostrazione è il lemma `mem_chart_source`, che vale in ogni spazio munito di carte:

```lean
open Manifold in
example : IsManifold (𝓡 2) ⊤ (Metric.sphere (0 : EuclideanSpace ℝ (Fin 3)) 1) := by
  exact inferInstance

example (p : Metric.sphere (0 : EuclideanSpace ℝ (Fin 3)) 1) :
    p ∈ (chartAt (EuclideanSpace ℝ (Fin 2)) p).source := by
  exact mem_chart_source _ p
```
:::
