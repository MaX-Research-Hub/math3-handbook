---
title: Soluzioni
source: content/G13-schemes/01-locally-ringed-spaces/solutions.md
source_hash: "6ca6352e"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:lrs-opening
1. L'anello è $k[x]/(x^3)$, con base $1, x, x^2$, quindi la dimensione è $3$. Ricorda i coefficienti di $1$, $x$ e $x^2$ in $p$. I primi due sono $p(0)$ e $p'(0)$, e il terzo è $p''(0)/2$ se $1 + 1 \ne 0$.
2. La classe di $(1 + x)/2$.
3. L'anello è $\mathbb{Q}[x]/(x^2 - 2) \cong \mathbb{Q}(\sqrt{2})$. Un omomorfismo in $\mathbb{Q}$ manderebbe $x$ in un numero razionale il cui quadrato sia $2$. Quindi non ne esiste nessuno.
:::

::: answer chk:lrs-basis
1. Nella dimostrazione della condizione di fascio, $t_V$ e $t_{V'}$ vengono confrontati su $V \cap V'$, che deve appartenere a $\mathcal{B}$. Nella costruzione di $\varphi_W$, le sezioni $\alpha_U(s_U)$ vengono confrontate sulle intersezioni di elementi di $\mathcal{B}$. Anche la definizione di fascio su una base la utilizza, quando si parla di $s_i|_{U_i \cap U_j}$.
2. $W$ è l'unione degli intervalli disgiunti $(n, n + 1)$ per $n \in \mathbb{Z}$. Quindi $\mathcal{F}(W)$ è il gruppo $\prod_{n \in \mathbb{Z}} \mathbb{Z}$ di tutte le famiglie di interi, comprese quelle con infinite componenti diverse da $0$.
3. Per gli isomorfismi. Gli insiemi $X$ e $\{\eta\}$ sono connessi, quindi $\underline{A}$ ha valore $A$ su entrambi, con l'identità come restrizione. Se $R \to K$ è un isomorfismo, allora il fascio è isomorfo a $\underline{R}$.
4. Sì. Se $1 = 0$ in $\mathcal{F}(X)$, allora $1 = 0$ in $\mathcal{F}(U)$ per ogni $U$, poiché la restrizione manda $1$ in $1$ e $0$ in $0$. Quindi $\mathcal{F}$ è il fascio nullo, e tutte le spighe sono $0$.
:::

::: answer chk:lrs-gluing
1. Nessuna, poiché l'intersezione tripla è vuota. Siano $\varepsilon_{12}$, $\varepsilon_{23}$ e $\varepsilon_{31}$ i segni. Una sezione globale è una terna di interi con $m_2 = \varepsilon_{12} m_1$, $m_3 = \varepsilon_{23} m_2$ e $m_1 = \varepsilon_{31} m_3$. Se il prodotto dei segni è $-1$, allora $m_1 = -m_1$ e l'unica sezione globale è $0$. Se il prodotto è $1$, esiste una sezione globale a componenti $\pm 1$ e la moltiplicazione per essa è un isomorfismo da $\underline{\mathbb{Z}}$. Quindi il fascio è isomorfo a $\underline{\mathbb{Z}}$ esattamente quando il prodotto dei segni è $1$.
2. Coppie $(m, n) \in k^2$ con $n = m$ e $n = -m$, quindi $2m = 0$. Poiché $1 + 1 \ne 0$, resta solo $0$.
3. $\{0\}$. Il germe di $s$ in $0$ è $1$, e le spighe negli altri punti sono $0$.
:::

::: answer chk:lrs-images
1. La spiga di $j^{-1}\mathcal{F}$ in $x \in U$ è $\mathcal{F}_x$. Per intervalli piccoli $V$ intorno a $0$ l'insieme $V \setminus \{0\}$ ha due componenti, quindi la spiga di $j_\ast\underline{\mathbb{Z}}$ in $0$ è $\mathbb{Z}^2$.
2. $f_\ast\mathcal{F}(V)$ è $\Gamma(X, \mathcal{F})$ se $y \in V$, ed è $\mathcal{F}(\varnothing) = 0$ altrimenti. Quindi $f_\ast\mathcal{F}$ è il fascio a grattacielo in $y$ con gruppo $\Gamma(X, \mathcal{F})$.
3. Per l'inclusione $j$ di $\{\eta\}$ la spiga di $j_\ast A$ in $s$ è $A$, benché $s$ non appartenga all'immagine. La dimostrazione ha usato che il complementare dell'immagine è aperto. Per l'inclusione di $\mathbb{C} \setminus \{0\}$ in $\mathbb{C}$ anche qui l'esattezza viene meno: la funzione $z$ non ha logaritmo su $V \setminus \{0\}$ per nessun aperto $V$ intorno a $0$.
:::

::: answer chk:lrs-ringed
1. I morfismi $(\{\ast\}, \mathbb{Z}) \to (\{\ast\}, \mathbb{Q})$ sono gli omomorfismi di anelli $\mathbb{Q} \to \mathbb{Z}$. Non ce ne sono, poiché $2$ è invertibile in $\mathbb{Q}$ e non in $\mathbb{Z}$. Nella direzione opposta ce n'è esattamente uno, l'inclusione $\mathbb{Z} \to \mathbb{Q}$.
2. L'insieme $\{x\}$ è il più piccolo intorno aperto di $x$, quindi la spiga è $\mathcal{O}_X(\{x\}) = k$.
3. L'identità e la coniugazione complessa su $(\{\ast\}, \mathbb{C})$, come nell'@rem:lrs-linear.
:::

::: answer chk:lrs-local
1. Quelli con $\mathbb{Z}/8$ e $k[\varepsilon]$, con gli ideali massimali $(2)$ e $(\varepsilon)$. L'anello $\mathbb{Z}$ ha infiniti ideali massimali, $\mathbb{Z}/6$ ne ha due e l'anello nullo non ne ha nessuno.
2. Entrambi sono locali. L'unica non unità di $k$ è $0$, e va in $0$. Le non unità $b\varepsilon$ di $k[\varepsilon]$ vanno in $0$ in $k$.
3. Sì. L'omomorfismo $R \to R/\mathfrak{m}_R$ manda $\mathfrak{m}_R$ in $0$, che è l'ideale massimale del campo.
:::

::: answer chk:lrs-open
1. Nel passo sulla topologia. L'insieme $\varphi_{ij}(V \cap U_{ij})$ è aperto in $U_{ji}$, e abbiamo bisogno che sia aperto in $X_j$. Senza quest'ipotesi, $\psi_i(X_i)$ potrebbe non essere aperto in $X$.
2. È il nucleo di $\Gamma(X_1, \mathcal{O}_{X_1}) \times \Gamma(X_2, \mathcal{O}_{X_2}) \to \Gamma(U_{12}, \mathcal{O}_{X_1})$, $(a, b) \mapsto a|_{U_{12}} - \varphi_{12}^\flat(b|_{U_{21}})$.
3. Da $\varphi_{13} = \varphi_{23} \circ \varphi_{12}$ ottieni $\varphi_{13}^\flat = \varphi_{12}^\flat \circ \varphi_{23}^\flat$. Si tratta della coniugazione applicata due volte, quindi è l'identità.
:::

::: answer chk:lrs-values
1. In $\eta$ i valori sono $7/4$ e $10$ in $\mathbb{Q}$. In $s$ si calcola in $\mathbb{F}_5$, dove $4 \cdot 4 = 16 = 1$. Quindi $f(s) = 7 \cdot 4 = 28 = 3$ e $g(s) = 0$. Perciò $X_f = X$ e $X_g = \{\eta\}$.
2. Lo spazio ha un anello locale $A$. Se $f$ è un'unità di $A$, allora $X_f = X$. Se $f \in \mathfrak{m}_A$, allora $X_f = \varnothing$.
3. Lo spazio ha tre componenti, e ogni aperto e chiuso è unione di alcune di esse. Quindi ci sono $2^3 = 8$ idempotenti.
4. Ogni germe $e_x$ è $0$ o $1$, e $0 \ne 1$ nella spiga. Quindi $e_x \ne 0$ esattamente quando $e_x = 1$, cioè quando $x \in X_e$.
:::

::: answer chk:lrs-computing
1. Per $U_a$ ci sono $3$ colonne, per $a$, $c$ e $d$, e $2$ righe. Per $\{c, d\}$ ci sono $2$ colonne e nessuna riga, quindi il nucleo è tutto e ha dimensione $2$.
2. Siano i punti $x$, $y$ e $z$ con $U_x = \{x, y, z\}$, $U_y = \{y, z\}$ e $U_z = \{z\}$. Siano tutti gli spazi $V$ uguali a $\mathbb{F}_p$, con $r_{xy} = r_{yz} = 1$ e $r_{xz} = 0$. Le equazioni per $U_x$ sono $s_y = s_x$, $s_z = s_y$ e $s_z = 0$, quindi il nucleo è $0$ e non $V_x$. Nessun fascio ha questi valori $V_x$ e queste applicazioni di restrizione.
3. Sia $V_s = \mathbb{F}_3$ e $V_\eta = 0$. La sezione $1$ ha il germe $1$ in $s$ e $0$ in $\eta$. Un supporto è chiuso (@prop:lrs-support) e $\{\eta\}$ non è chiuso. Quindi la risposta all'ultima domanda è no.
:::

## Esercizi

::: solution exr:lrs-skyscraper
Per l'@ex:lrs-two-point un tale fascio è un omomorfismo dalle sezioni su $X$ alle sezioni su $\{\eta\}$, e questi due gruppi sono le spighe in $s$ e in $\eta$. Tutte le sezioni su $\varnothing$ sono $0$.

L'insieme $X$ contiene $s$, mentre $\{\eta\}$ non lo contiene. Quindi $s_\ast A$ è l'omomorfismo $A \to 0$. Entrambi gli insiemi contengono $\eta$, quindi $\eta_\ast A$ è l'identità $A \to A$.

Il fascio costante $\underline{A}$ ha come sezioni le funzioni localmente costanti. Sia $X$ sia $\{\eta\}$ sono connessi, quindi i suoi valori sono $A$ e $A$ con l'identità. Questo è $\eta_\ast A$. Il fascio $s_\ast A$ non è costante, poiché le sue spighe $A$ e $0$ non sono isomorfe.
:::

::: solution exr:lrs-double-point
Sia $B = k[x]/(x^n)$ e scrivi $x$ per la classe di $x$. Un ideale primo di $B$ contiene $0 = x^n$, quindi contiene $x$. L'ideale $(x)$ è massimale, poiché $B/(x) \cong k$. Quindi un ideale primo contiene $(x)$ ed è uguale a $(x)$. Viceversa $(x)$ è massimale e quindi primo.

*Unità.* Sia $g = c + xh$ con $c \in k$. Se $c = 0$, allora $g \in (x)$ non è un'unità. Se $c \ne 0$, allora $g = c(1 - u)$ con $u = -c^{-1}xh$ e $u^n = 0$. Quindi $1 - u$ ha inverso $1 + u + \dots + u^{n - 1}$, e $g$ è un'unità. Le unità sono gli elementi con termine costante diverso da $0$.

*Ideali.* Ciascun $g \ne 0$ è della forma $x^m u$ con $0 \le m < n$ e $u$ unità: raccogli la potenza più bassa di $x$. Quindi un ideale non nullo contiene $x^m$ per il più piccolo $m$ che compare nei suoi elementi, ed è $(x^m)$. Con $0 = (x^n)$ si hanno gli ideali $(x^m)$ per $0 \le m \le n$. Sono distinti, poiché $B/(x^m) = k[x]/(x^m)$ ha dimensione $m$ su $k$.
:::

::: solution exr:lrs-support
1. Una sezione globale è una famiglia $(a_1, a_2, 0)$ con $a_1, a_2 \in k$, e la condizione sulle restrizioni a $\{\eta\}$ dice $0 = 0$. Quindi $\Gamma(X, \mathcal{F}) = k^2$. La sezione $(1, 0)$ ha i germi $1$ in $s_1$, $0$ in $s_2$ e $0$ in $\eta$. Il suo supporto è $\{s_1\}$, che è un chiuso.
2. Lo spazio $X$ è connesso, poiché ogni aperto non vuoto contiene $\eta$, e quindi due aperti non vuoti non sono mai disgiunti. Quindi una sezione globale è una costante $a \in k$. Per $a = 0$ il supporto è $\varnothing$, e per $a \ne 0$ è $X$. Nessun altro insieme compare, benché $\{s_1\}$ sia chiuso.
:::

::: solution exr:lrs-one-point
Per l'@ex:lrs-ringed e l'@ex:lrs-map-from-point gli spazi anellati con un solo punto sono le coppie $(\{\ast\}, A)$ con un anello $A$, e i morfismi $(\{\ast\}, A) \to (\{\ast\}, B)$ sono gli omomorfismi di anelli $B \to A$.

La spiga è $A$. Quindi lo spazio è localmente anellato esattamente quando $A$ è un anello locale, e un morfismo tra due spazi di questo tipo è un morfismo di spazi localmente anellati esattamente quando $B \to A$ è un omomorfismo locale.

Per un numero primo $p$ sia $A = \mathbb{Q}$ e $B = \mathbb{Z}_{(p)}$. Entrambi gli anelli sono locali. L'inclusione $\mathbb{Z}_{(p)} \to \mathbb{Q}$ manda la non unità $p$ in un'unità. Quindi induce un morfismo di spazi anellati $(\{\ast\}, \mathbb{Q}) \to (\{\ast\}, \mathbb{Z}_{(p)})$ che non è un morfismo di spazi localmente anellati.
:::

::: solution exr:lrs-basis-morphisms
1. Sia $W$ aperto e $s \in \mathcal{F}(W)$. Per $U \in \mathcal{B}$ con $U \subseteq W$ poni $t_U = \varphi_U(s|_U) \in \mathcal{G}(U)$. Se $U' \subseteq U$ è un altro elemento di $\mathcal{B}$, allora $t_U|_{U'} = t_{U'}$. Per due elementi qualsiasi $U_1, U_2 \subseteq W$ l'insieme $U_1 \cap U_2$ è ricoperto dagli elementi $U'$ di $\mathcal{B}$, e lì $t_{U_1}|_{U'} = t_{U'} = t_{U_2}|_{U'}$. Poiché $\mathcal{G}$ è un fascio, $t_{U_1}$ e $t_{U_2}$ coincidono su $U_1 \cap U_2$. Quindi le $t_U$ si incollano in un'unica sezione $\varphi_W(s) \in \mathcal{G}(W)$. Per $W \in \mathcal{B}$ questa sezione coincide con la precedente $\varphi_W(s)$, poiché quest'ultima si restringe a tutte le $t_U$. Un morfismo con le applicazioni date su $\mathcal{B}$ deve mandare $s$ in una sezione con restrizioni $t_U$, quindi $\varphi$ è unico. Le applicazioni $\varphi_W$ sono omomorfismi e commutano con le restrizioni, poiché queste uguaglianze si possono verificare sugli elementi di $\mathcal{B}$.
2. Le applicazioni inverse $\varphi_U^{-1}$ commutano con le restrizioni. Per la parte 1 definiscono un morfismo $\psi : \mathcal{G} \to \mathcal{F}$. Le composizioni $\psi \circ \varphi$ e $\varphi \circ \psi$ sono l'identità su ogni elemento di $\mathcal{B}$, quindi per l'unicità nella parte 1 sono le identità.
3. Sia $\varphi$ l'identità di $\mathbb{Z}$ su $U_{s_1}$ e su $U_{s_2}$, e sia $(m, n) \mapsto m + n$ su $\{\eta\}$. Commuta con le restrizioni, poiché $(m, 0)$ e $(0, m)$ vanno entrambi in $m$, e le applicazioni di restrizione di $\underline{\mathbb{Z}}$ sono identità. Tutte e tre le applicazioni sono suriettive. Una sezione globale di $\mathcal{F}$ è una coppia $(m_1, m_2)$ con $(m_1, 0) = (0, m_2)$, quindi $\Gamma(X, \mathcal{F}) = 0$. Ma $\Gamma(X, \mathcal{G}) = \mathbb{Z}$, quindi $\varphi_X$ non è suriettiva.
:::

::: solution exr:lrs-basis-stalks
1. Per la costruzione nel @thm:lrs-basis un elemento di $\mathcal{F}'(W)$ è una famiglia $(s_U)$ con $s_U \in P(U)$ per le $U \in \mathcal{B}$ contenute in $W$ che si incollano coerentemente. Poni $\theta_W(s) = (s|_U)_U$ per $s \in P(W)$. Quest'applicazione commuta con le restrizioni. Per $W \in \mathcal{B}$ è la biiezione $\iota_W$. La spiga di $P$ in $x$ è il colimite dei $P(W)$ su tutti gli aperti $W$ intorno a $x$. Ogni $W$ contiene un elemento di $\mathcal{B}$ intorno a $x$, quindi questi elementi hanno lo stesso colimite. Lo stesso vale per $\mathcal{F}'$. Poiché $\theta$ è biiettiva sugli elementi di $\mathcal{B}$, è biiettiva sulle spighe.
2. Sia $\varphi : P \to \mathcal{G}$ un morfismo verso un fascio. Le sue applicazioni sugli elementi di $\mathcal{B}$ commutano con le restrizioni. Per la parte 3 del @thm:lrs-basis esiste un unico $\psi : \mathcal{F}' \to \mathcal{G}$ tale che $\psi_U \circ \theta_U = \varphi_U$ per ogni $U \in \mathcal{B}$. Per un aperto arbitrario $W$ e $s \in P(W)$, le sezioni $\psi_W(\theta_W(s))$ e $\varphi_W(s)$ di $\mathcal{G}$ hanno le stesse restrizioni a tutti gli $U \in \mathcal{B}$ contenuti in $W$. Quindi sono uguali, e $\psi \circ \theta = \varphi$. Questo $\psi$ è l'unico, poiché l'equazione sugli elementi di $\mathcal{B}$ lo determina. Questa è la proprietà nella @def:shv-sheafification.
3. Sulla base degli intervalli aperti limitati e di $\varnothing$, il prefascio $P$ è il fascio dell'@ex:lrs-interval-basis. Il fascio costante $\underline{A}$ ha gli stessi valori su questa base, poiché gli intervalli sono connessi. Quindi per l'unicità nel @thm:lrs-basis la fascificazione di $P$ è $\underline{A}$.
:::

::: solution exr:lrs-direct-products
1. Sia $U = \bigcup_a U_a$ e siano $s^a = (s^a_i)_i$ sezioni su $U_a$ che coincidono sulle intersezioni. Allora per ogni $i$ le componenti $s^a_i$ coincidono sulle intersezioni e si incollano in un unico $s_i \in \mathcal{F}_i(U)$. Così le $s^a$ si incollano in un'unica sezione $(s_i)_i$. Per l'immagine diretta entrambi i lati hanno le sezioni $\prod_i \mathcal{F}_i(f^{-1}(V))$ su $V$, con le stesse applicazioni di restrizione.
2. L'omomorfismo $\bigl( \prod_{i = 1}^{n} \mathcal{F}_i \bigr)_x \to \prod_{i = 1}^{n} (\mathcal{F}_i)_x$ manda il germe di $(s_i)$ nella famiglia dei germi delle $s_i$. È suriettivo: dati i germi delle sezioni $s_i$ su insiemi $W_i$, si restringono tutte a $W = W_1 \cap \dots \cap W_n$. È iniettivo: se il germe di $s_i$ è $0$ per ogni $i$, allora $s_i = 0$ su un aperto $W_i$ intorno a $x$, e tutte le $s_i$ sono $0$ sull'aperto $W_1 \cap \dots \cap W_n$.
3. Sia $s_i(x) = \max(0, \lvert x \rvert - 1/i)$. Allora $s_i = 0$ su $(-1/i, 1/i)$, quindi il suo germe in $0$ è $0$. Se il germe di $(s_i)_i$ fosse $0$, allora tutte le $s_i$ sarebbero $0$ su un intervallo $(-r, r)$. Ma $s_i(r/2) \ne 0$ quando $1/i < r/2$.
:::

::: solution exr:lrs-smooth
1. $C^\infty$ è un fascio di anelli, perché avere derivate di ogni ordine è una proprietà locale. Se $h$ ha derivate di ogni ordine e non si annulla vicino ad $a$, lo stesso vale per $1/h$. Quindi il ragionamento dell'@ex:lrs-continuous funziona senza modifiche: le non unità della spiga in $a$ sono il nucleo di $h_a \mapsto h(a)$, la spiga è un anello locale e il campo residuo è $\mathbb{R}$.
2. Le inclusioni sono morfismi di anelli e commutano con le restrizioni. Il valore del pullback di $h$ in $x$ è $h(x)$. Quindi il pullback di una funzione con valore $0$ è una funzione con valore $0$ e per la @prop:lrs-vanish il morfismo è un morfismo di spazi localmente anellati.
3. Un isomorfismo, in qualsiasi direzione, darebbe un isomorfismo di anelli tra una spiga $\mathcal{C}_{\mathbb{R}, x}$ e una spiga $C^\infty_a$. In $\mathcal{C}_{\mathbb{R}, x}$ ogni germe è un cubo, poiché la radice cubica reale di una funzione continua è continua. In $C^\infty_a$ il germe di $t - a$ non è un cubo. Infatti sia $t - a = g(t)^3$ vicino ad $a$, dove $g$ ha una derivata. Allora $g(a) = 0$ e la derivata di $g^3$ in $a$ è $3 g(a)^2 g'(a) = 0$. Ma la derivata di $t - a$ è $1$. Quindi i due anelli non sono isomorfi.
:::

::: solution exr:lrs-local-compose
1. $\psi(\varphi(\mathfrak{m}_A)) \subseteq \psi(\mathfrak{m}_B) \subseteq \mathfrak{m}_C$.
2. Sia $a \in A$ tale che $\varphi(a)$ sia un elemento invertibile. Allora $\psi(\varphi(a))$ è invertibile e poiché $\psi \circ \varphi$ è locale, $a$ è invertibile (@lem:lrs-local-hom). Quindi $\varphi$ è locale. Come esempio prendi le inclusioni $k \to k[t]_{(t)} \to k(t)$. La composizione è un omomorfismo tra campi, quindi è locale. La seconda non è locale, poiché $t$ non è invertibile in $k[t]_{(t)}$, ma lo è in $k(t)$.
3. Sia $\varphi$ suriettiva e sia $\varphi(a)$ un elemento invertibile. Esiste $c \in A$ con $\varphi(a)\varphi(c) = 1$, quindi $1 - ac \in \ker \varphi$. Il nucleo non è $A$, poiché $B \ne 0$, quindi è contenuto in $\mathfrak{m}_A$. Se $a \in \mathfrak{m}_A$, allora anche $ac \in \mathfrak{m}_A$ e $1 \in \mathfrak{m}_A$, una contraddizione. Quindi $a$ è invertibile.
:::

::: solution exr:lrs-functions
*Parte 1.* Le applicazioni di restrizione sono restrizioni di funzioni. Sia $U = \bigcup_i U_i$ e siano $h_i \in \mathcal{O}_X(U_i)$ che coincidono sulle intersezioni. Esiste esattamente una funzione $h : U \to k$ con $h|_{U_i} = h_i$, ed è regolare per la seconda condizione della @def:vspc-space. Su $\varnothing$ esiste una funzione. Quindi $\mathcal{O}_X$ è un fascio di anelli.

*La regola è definita.* Sia $\varphi : X \to Y$ un morfismo di spazi con funzioni. Per $h \in \mathcal{O}_Y(V)$ la funzione $h \circ \varphi$ è regolare su $\varphi^{-1}(V)$. L'applicazione $h \mapsto h \circ \varphi$ è un omomorfismo di anelli e lineare su $k$, e commuta con le restrizioni. Quindi $(\varphi, \varphi^*)$ è un morfismo di spazi anellati del tipo richiesto. La regola è iniettiva, poiché la coppia contiene $\varphi$.

*La regola è suriettiva.* Sia $(f, f^\flat)$ un morfismo di spazi anellati con omomorfismi $k$-lineari. Sia $h \in \mathcal{O}_Y(V)$ e $x \in f^{-1}(V)$ e poni $c = f^\flat(h)(x) \in k$. La funzione $g = h - c$ appartiene a $\mathcal{O}_Y(V)$. Per linearità $f^\flat(c) = c \, f^\flat(1) = c$, quindi $f^\flat(g) = f^\flat(h) - c$ ha valore $0$ in $x$.

Supponi che $g(f(x)) \ne 0$. Per la terza condizione della @def:vspc-space, l'insieme $V' = D(g)$ è aperto, contiene $f(x)$ e $1/g \in \mathcal{O}_Y(V')$. Su $f^{-1}(V')$ si ha $f^\flat(g) \cdot f^\flat(1/g) = f^\flat(1) = 1$. Nel punto $x$ questo dà $0 = 1$ in $k$, una contraddizione. Quindi $g(f(x)) = 0$ e $h(f(x)) = c = f^\flat(h)(x)$.

Questo vale per ogni $x \in f^{-1}(V)$, quindi $f^\flat(h) = h \circ f$. In particolare $h \circ f$ è regolare per ogni $h$ regolare, quindi $f$ è un morfismo di spazi con funzioni e $f^\flat = f^*$. La linearità è stata usata per la costante $c$ e la terza condizione per l'unità $g$.
:::

::: solution exr:lrs-monodromy
*Osservazione sui fasci costanti.* Sia $I$ uno spazio connesso e siano $V$, $V'$ spazi vettoriali. Un morfismo $\underline{V} \to \underline{V'}$ su $I$ è determinato da un'unica applicazione lineare $V \to V'$. È infatti determinato dalla sua azione su $\Gamma(I, \underline{V}) = V$, poiché ogni sezione è localmente la restrizione di una costante.

1. *Due pezzi.* Sia $I$ l'unione di due intervalli $I_1$ e $I_2$ aperti in $I$ la cui intersezione è un intervallo non vuoto. Sia $\mathcal{G}$ costante su entrambi, con isomorfismi $\psi_i : \underline{V_i} \to \mathcal{G}|_{I_i}$. Su $I_1 \cap I_2$ l'isomorfismo $\psi_2^{-1} \circ \psi_1$ è dato da una biiezione lineare $A : V_1 \to V_2$. Sostituisci $\psi_2$ con $\psi_2 \circ A$. Allora $\psi_1$ e $\psi_2$ coincidono su $I_1 \cap I_2$ e per il @lem:lrs-glue-maps si incollano in un isomorfismo $\underline{V_1} \to \mathcal{G}$. Quindi $\mathcal{G}$ è costante su $I$.

Ora sia $S$ l'insieme dei $t \in (0, 1]$ per cui $\mathcal{G}$ è costante su $[0, t)$. Non è vuoto, poiché $\mathcal{G}$ è costante in un intorno di $0$. Sia $t_0 = \sup S$. Esiste un intervallo $J$ intorno a $t_0$, aperto in $[0, 1]$, su cui $\mathcal{G}$ è costante. Esiste un $t \in S$ maggiore dell'estremo sinistro di $J$ e contenuto in $J$. Per il primo passo $\mathcal{G}$ è costante su $[0, t) \cup J$. Se $t_0 < 1$, questo insieme contiene $[0, t')$ per qualche $t' > t_0$, contro la scelta di $t_0$. Quindi $t_0 = 1$ e $[0, t) \cup J = [0, 1]$. Per un fascio costante su uno spazio connesso, una sezione globale è un vettore, e il suo germe in $t$ è lo stesso vettore.
2. Per la parte 1 l'applicazione da $\Gamma([0, 1], \mathcal{G})$ a ogni spiga è biiettiva, quindi $T$ è definita e biiettiva. Sia $\theta : \underline{V} \to \mathcal{G}$ l'isomorfismo che manda $v \in V$ nella sezione globale con germe $v$ in $0$. Sulle spighe in $0$ e $1$ è $\theta_0 = \mathrm{id}$ e $\theta_1 = T$.

Una sezione $s \in \mathcal{F}(W)$ determina una sezione di $\mathcal{G}$ su $p^{-1}(W)$ con germe $s_{p(t)}$ in $t$. Sia $v : p^{-1}(W) \to V$ l'applicazione localmente costante che le corrisponde con $\theta$. Se $o \in W$, allora $s_o = \theta_0(v(0)) = v(0)$ e $s_o = \theta_1(v(1)) = T v(1)$. Quindi $v \in \mathcal{F}_T(W)$, e abbiamo un morfismo $\mathcal{F} \to \mathcal{F}_T$. La regola $\mathcal{F}_T$ è un fascio, poiché entrambe le condizioni su $v$ possono essere verificate su un ricoprimento aperto di $W$.

Confrontiamo le spighe. Per $x = p(t) \ne o$ l'applicazione $p$ è un omeomorfismo intorno a $t$, quindi la spiga di $\mathcal{F}_T$ è $V$ e l'applicazione sulle spighe è $\theta_t^{-1}$, che è biiettiva. In $o$ un germe di $\mathcal{F}_T$ è una coppia $(v(0), v(1))$ con $v(0) = T v(1)$. Quindi $v \mapsto v(0)$ è una biiezione dalla spiga a $V$, e la composizione $\mathcal{F}_o \to V$ è $s_o \mapsto v(0) = s_o$, l'identità. Per il @thm:shv-stalks-iso il morfismo è un isomorfismo.
3. Sia $\varphi : \mathcal{F}_T \to \mathcal{F}_{T'}$ un isomorfismo. Su $S^1 \setminus \{o\}$, che $p$ identifica con $(0, 1)$, entrambi i fasci sono costanti, quindi $\varphi$ lì è data da una matrice invertibile $A$. Sia $w \in V$. La coppia $(Tw, w)$ è il germe in $o$ di una sezione $v$ su un intorno piccolo $W$ di $o$. La sua immagine $v'$ è $A v$ su $W \setminus \{o\}$. Entrambe le applicazioni sono localmente costanti su $p^{-1}(W)$, quindi $v' = Av$ anche in $0$ e in $1$. La condizione $v'(0) = T' v'(1)$ dà $A T w = T' A w$. Questo vale per ogni $w$, quindi $T' = A T A^{-1}$. Viceversa, per una $A$ di questo tipo la regola $v \mapsto A v$ manda $\mathcal{F}_T(W)$ in $\mathcal{F}_{T'}(W)$, e la sua inversa è $v' \mapsto A^{-1}v'$.
4. Un'applicazione localmente costante su $[0, 1]$ è costante. Quindi $\Gamma(S^1, \mathcal{F}_T)$ è lo spazio dei $v \in V$ con $v = T v$, il nucleo di $T - 1$. Per $V = k$ e $T = 1$ si ottiene il fascio costante e le sezioni globali $k$. Per $T = -1$ si ottiene il fascio attorto a coefficienti in $k$. Se $1 + 1 \ne 0$, la sua unica sezione globale è $0$, come nell'@ex:lrs-twisted.
:::

::: solution exr:lrs-germs-square
1. Sia $f$ continua in un intorno di $0$ con $f(0) = 0$. La funzione $g = \sqrt[3]{f}$ è continua e $g(0) = 0$. Quindi $g$ e $g^2$ hanno germi in $\mathfrak{m}$, e $f = g \cdot g^2 \in \mathfrak{m}^2$. L'altra inclusione vale poiché $\mathfrak{m}$ è un ideale.
2. Supponi che $\mathfrak{m}$ sia generato da un numero finito di elementi. Il radicale di Jacobson dell'anello locale $\mathcal{C}_{\mathbb{R}, 0}$ è $\mathfrak{m}$, e $\mathfrak{m} \cdot \mathfrak{m} = \mathfrak{m}$ per la parte 1. Per il lemma di Nakayama (@thm:jrad-nakayama) si ha $\mathfrak{m} = 0$. Ma il germe della funzione $x$ sta in $\mathfrak{m}$ e non è $0$.
3. Sia $f(0) = 0$. Per $x$ vicino a $0$ si ha
$$ f(x) = \int_0^1 \frac{d}{dt} f(tx) \, dt = x \int_0^1 f'(tx) \, dt . $$
L'ultimo integrale ha derivate di ogni ordine in $x$, poiché si può derivare sotto il segno di integrale. Quindi $f \in (x)$, e $\mathfrak{n} = (x)$. Allora $\mathfrak{n}^2 = (x^2)$. Se $x = x^2 h$ vicino a $0$, allora $1 = xh(x)$ per ogni $x \ne 0$ sufficientemente piccolo, e per $x \to 0$ il secondo membro tende a $0$. Quindi $x \notin \mathfrak{n}^2$. Lo spazio $\mathfrak{n}/\mathfrak{n}^2$ è generato dalla classe di $x$ su $\mathbb{R}$, poiché $xh - x h(0) = x (h - h(0)) \in \mathfrak{n}^2$. La classe non è $0$, quindi la dimensione è $1$.
:::

::: solution exr:lrs-flasque
1. Per $V' \subseteq V \subseteq Y$ l'applicazione $f_\ast\mathcal{F}(V) \to f_\ast\mathcal{F}(V')$ è l'applicazione di restrizione $\mathcal{F}(f^{-1}(V)) \to \mathcal{F}(f^{-1}(V'))$, quindi è suriettiva.
2. Per la @prop:lrs-exact dobbiamo solo mostrare che $\mathcal{F}(X) \to \mathcal{F}''(X)$ è suriettiva. Sia $t \in \mathcal{F}''(X)$. Considera le coppie $(U, s)$ con $U$ aperto e $s \in \mathcal{F}(U)$ con immagine $t|_U$. Poni $(U, s) \le (U', s')$ se $U \subseteq U'$ e $s'|_U = s$. La coppia $(\varnothing, 0)$ esiste. Per una catena di coppie $(U_a, s_a)$, le sezioni coincidono sulle intersezioni, quindi si incollano in una sezione su $\bigcup_a U_a$ con immagine $t|_{\bigcup U_a}$. Quindi la catena ha un limite superiore e per il lemma di Zorn (@thm:cho-zorn) esiste una coppia massimale $(U, s)$.

Supponi che $x \in X \setminus U$. Poiché $\mathcal{F} \to \mathcal{F}''$ è suriettiva sulle spighe in $x$, esistono un aperto $W$ intorno a $x$ e $r \in \mathcal{F}(W)$ con immagine $t|_W$. Su $U \cap W$ la sezione $s - r$ va in $0$ in $\mathcal{F}''$, quindi è una sezione di $\mathcal{F}'$ su $U \cap W$. Poiché $\mathcal{F}'$ è fiacco, è la restrizione di qualche $q \in \mathcal{F}'(W)$. La sezione $r + q$ su $W$ ha immagine $t|_W$, e su $U \cap W$ vale $r + (s - r) = s$. Così $s$ e $r + q$ si incollano in una sezione su $U \cup W$ con immagine $t|_{U \cup W}$, e $(U, s)$ non è massimale. Questa contraddizione mostra che $U = X$.
3. Sia $V \subseteq U$ aperto e $t \in \mathcal{F}''(V)$. La restrizione della successione a $V$ è esatta, e $\mathcal{F}'|_V$ è fiacco. Per la parte 2 relativa allo spazio $V$ esiste $s \in \mathcal{F}(V)$ con immagine $t$. Poiché $\mathcal{F}$ è fiacco, $s$ è la restrizione di qualche $s' \in \mathcal{F}(U)$. L'immagine di $s'$ in $\mathcal{F}''(U)$ si restringe a $t$.
4. L'applicazione $C(X, \mathbb{C}) \to C(X, \mathbb{C}^\times)$ non è suriettiva per $X = \mathbb{C} \setminus \{0\}$. Quindi per la parte 2 il fascio $\underline{2 \pi i \mathbb{Z}}$ su $X$ non è fiacco. Direttamente: sia $V$ l'unione di due dischi disgiunti in $X$. La sezione su $V$ che vale $0$ su un disco e $2 \pi i$ sull'altro non si estende a $X$, perché $X$ è connesso e una funzione localmente costante su di esso è costante.
:::

::: solution exr:lrs-inverse-presheaf
1. Per ogni $U \subseteq X$ non vuoto l'immagine $f(U)$ è $Y$, quindi $P(U) = \mathcal{G}(Y) = \mathbb{Z}$. I due punti di $X$ sono aperti disgiunti che ricoprono $X$. Per un fascio, $P(X)$ sarebbe il prodotto $\mathbb{Z} \times \mathbb{Z}$ dei valori nei punti, con le due restrizioni come proiezioni. Ma $P(X) = \mathbb{Z}$, e la restrizione a entrambi i punti è l'identità. Quindi la coppia $(0, 1)$ non proviene da $P(X)$.
2. L'insieme $X = Y \setminus \{\eta\}$ è chiuso. I suoi aperti sono $\varnothing$, $\{a\}$, $\{b\}$ e $X$, poiché $\{a\} = \{a, \eta\} \cap X$. I più piccoli aperti di $Y$ che contengono $\{a\}$, $\{b\}$ e $X$ sono $\{a, \eta\}$, $\{b, \eta\}$ e $Y$. Tutti e tre sono connessi, poiché due aperti non vuoti di $Y$ si intersecano in $\eta$. Quindi $P(\{a\}) = P(\{b\}) = P(X) = \mathbb{Z}$, e come nella parte 1 questo non è un fascio. I punti $a$ e $b$ non hanno intorni aperti disgiunti in $Y$, e $P$ lo rileva, ma il fascio $f^{-1}\mathcal{G} = \underline{\mathbb{Z}}$ su $X$ no.
3. Ora $f(U)$ è il più piccolo aperto che contiene $f(U)$, quindi $P(U) = \mathcal{G}(f(U))$. Sia $U = \bigcup_i U_i$. Allora $f(U) = \bigcup_i f(U_i)$, e $f(U_i \cap U_j) = f(U_i) \cap f(U_j)$, perché $f$ è iniettiva. Quindi la condizione di fascio per $P$ rispetto a questo ricoprimento è quella di $\mathcal{G}$ rispetto al ricoprimento di $f(U)$ formato dalle $f(U_i)$.
4. Le spighe di $P$ e di $f^{-1}\mathcal{G}$ sono gli stessi, e la spiga in $x$ è $\mathcal{G}_{f(x)}$. Prendi un elemento di $P(U)$ che va in $0$ in $f^{-1}\mathcal{G}(U)$. Proviene da qualche $t \in \mathcal{G}(V)$ con $V \supseteq f(U)$, e i suoi germi sono $t_{f(x)} = 0$ per ogni $x \in U$. Quindi l'aperto $V' = V \setminus \operatorname{supp} t$ contiene $f(U)$, e $t|_{V'} = 0$ per la @prop:lrs-support. Quindi $t$ dà $0$ nel colimite $P(U)$.
:::

::: solution exr:lrs-tensor
1. Un prefascio e la sua fascificazione hanno le stesse spighe (@thm:shv-sheafification). Quindi il primo membro è il colimite degli anelli $\mathcal{B}(V) \otimes_{\mathcal{A}(V)} \mathcal{C}(V)$ sugli aperti $V$ intorno a $y$. Sia $D$ un anello. Per il @thm:tnsm-algebra un omomorfismo $\mathcal{B}(V) \otimes_{\mathcal{A}(V)} \mathcal{C}(V) \to D$ è la stessa cosa di una coppia di omomorfismi $\mathcal{B}(V) \to D$ e $\mathcal{C}(V) \to D$ che coincidono su $\mathcal{A}(V)$. Un omomorfismo dal colimite a $D$ è una famiglia di queste coppie per ogni $V$ compatibile con le restrizioni. Questa è una coppia di omomorfismi $\mathcal{B}_y \to D$ e $\mathcal{C}_y \to D$ che coincidono su $\mathcal{A}_y$, e quindi un omomorfismo $\mathcal{B}_y \otimes_{\mathcal{A}_y} \mathcal{C}_y \to D$. Così entrambi gli anelli hanno gli stessi omomorfismi verso ogni anello $D$, in modo naturale, e sono isomorfi. L'isomorfismo manda il germe di $b \otimes c$ in $b_y \otimes c_y$.
2. Scrivi $\mathcal{E} = \mathcal{B} \otimes_{\mathcal{A}} \mathcal{C}$. Le regole $b \mapsto b \otimes 1$ e $c \mapsto 1 \otimes c$ danno morfismi di fasci di anelli $\mathcal{B} \to \mathcal{E}$ e $\mathcal{C} \to \mathcal{E}$ che coincidono su $\mathcal{A}$. Applica $f^{-1}$. Otteniamo i morfismi $f^{-1}\mathcal{B} \to f^{-1}\mathcal{E}$ e $f^{-1}\mathcal{C} \to f^{-1}\mathcal{E}$ che coincidono su $f^{-1}\mathcal{A}$. Per il @thm:tnsm-algebra essi danno per ogni aperto $U \subseteq X$ un omomorfismo di anelli
$$ f^{-1}\mathcal{B}(U) \otimes_{f^{-1}\mathcal{A}(U)} f^{-1}\mathcal{C}(U) \to f^{-1}\mathcal{E}(U) , $$
e questi commutano con le restrizioni. Questo è un morfismo da un prefascio a un fascio, quindi dà un morfismo dalla fascificazione $f^{-1}\mathcal{B} \otimes_{f^{-1}\mathcal{A}} f^{-1}\mathcal{C}$ a $f^{-1}\mathcal{E}$. Per la parte 1 su $X$ e per l'@eq:lrs-pullback-stalk, la sua applicazione sulle spighe in $x$ è
$$ \mathcal{B}_{f(x)} \otimes_{\mathcal{A}_{f(x)}} \mathcal{C}_{f(x)} \to \mathcal{E}_{f(x)} , \qquad b_{f(x)} \otimes c_{f(x)} \mapsto (b \otimes c)_{f(x)} . $$
Questo è l'inverso dell'isomorfismo della parte 1 su $Y$ nel punto $f(x)$. Quindi il morfismo è un isomorfismo per il @thm:shv-stalks-iso.
:::

::: solution exr:lrs-gelfand
1. L'applicazione $h \mapsto h(x)$ è un omomorfismo da $C(X)$ al campo $\mathbb{R}$ con nucleo $\mathfrak{n}_x$. Quindi $\mathfrak{n}_x$ è un ideale massimale (@thm:rquo-prime-maximal). Uno spazio topologico compatto di Hausdorff è normale (@thm:sax-compact-normal). Quindi per $x \ne y$ esiste una funzione continua $h$ con $h(x) = 0$ e $h(y) = 1$ (@thm:ury-urysohn), e $\mathfrak{n}_x \ne \mathfrak{n}_y$.

Sia $I$ un ideale contenuto in nessun $\mathfrak{n}_x$. Per ogni $x \in X$ esiste $h_x \in I$ con $h_x(x) \ne 0$, e $h_x$ non ha zeri su un aperto $W_x$ intorno a $x$. Un numero finito di insiemi $W_{x_1}, \dots, W_{x_n}$ ricopre $X$. La funzione $h = h_{x_1}^2 + \dots + h_{x_n}^2$ appartiene a $I$ ed è positiva in ogni punto. Quindi $1/h$ è continua, $h$ è invertibile e $I = C(X)$. Quindi ogni ideale massimale $M$ è contenuto in qualche $\mathfrak{n}_x$ e allora $M = \mathfrak{n}_x$.
2. Gli insiemi $X_h$ sono aperti. Sia $W$ aperto e $x \in W$. Per il lemma di Urysohn sui chiusi $X \setminus W$ e $\{x\}$ esiste una funzione continua $h$ con $h = 0$ su $X \setminus W$ e $h(x) = 1$. Quindi $x \in X_h \subseteq W$. Quindi gli $X_h$ formano una base. In termini dell'anello, i punti sono gli ideali massimali $M$, e $X_h$ è l'insieme degli $M$ con $h \notin M$. Quindi l'anello determina l'insieme e la sua topologia.
3. *Il campo dei numeri reali.* L'unico omomorfismo di anelli $\sigma : \mathbb{R} \to \mathbb{R}$ è l'identità. È l'identità su $\mathbb{Q}$. Un numero $a > 0$ è un quadrato, e $\sigma(a) = \sigma(\sqrt{a})^2 > 0$, poiché $\sigma$ è iniettivo. Quindi $\sigma$ conserva l'ordine. Se $\sigma(a) \ne a$, un numero razionale compreso tra i due dà una contraddizione.

Sia $\varphi : C(Y) \to C(X)$ un omomorfismo di anelli e $x \in X$. Allora $\chi(h) = \varphi(h)(x)$ è un omomorfismo di anelli $C(Y) \to \mathbb{R}$. Sulle costanti è un omomorfismo di anelli $\mathbb{R} \to \mathbb{R}$, quindi è l'identità, e $\chi$ è suriettivo. Il suo nucleo è un ideale massimale, quindi per la parte 1 è $\mathfrak{n}_y$ per un unico $y \in Y$. Poni $f(x) = y$. Per $h \in C(Y)$ la funzione $h - h(y)$ appartiene a $\mathfrak{n}_y$, quindi $0 = \chi(h - h(y)) = \chi(h) - h(y)$. Questo significa $\varphi(h)(x) = h(f(x))$, quindi $\varphi(h) = h \circ f$.

L'applicazione $f$ è continua: per $h \in C(Y)$ l'insieme $f^{-1}(Y_h)$ è l'insieme dei $x$ tali che $\varphi(h)(x) \ne 0$, che è aperto, e per la parte 2 gli $Y_h$ formano una base. L'applicazione è unica, poiché le funzioni in $C(Y)$ separano i punti di $Y$. Se $\varphi$ è un isomorfismo, allora $\varphi^{-1}$ deriva da un'applicazione continua $g : Y \to X$. Le composizioni $g \circ f$ e $f \circ g$ danno le identità su $C(X)$ e $C(Y)$, quindi per unicità coincidono con le identità e $f$ è un omeomorfismo.
4. Sia $I \subseteq C(\mathbb{R})$ l'insieme delle funzioni che sono $0$ fuori da un intervallo limitato. Questo è un ideale e $1 \notin I$. Per il lemma di Zorn è contenuto in un ideale massimale $M$. Per ogni $x$ esiste una funzione in $I$ con $h(x) = 1$, per esempio $h(t) = \max(0, 1 - \lvert t - x \rvert)$. Quindi $M \ne \mathfrak{n}_x$ per ogni $x$.
:::

::: solution exr:lrs-five-points
Ci sono $11$ aperti. Il programma trova queste dimensioni:

| $W$ | dimensione di $\mathcal{F}(W)$ |
| --- | --- |
| $\varnothing$ | $0$ |
| $\{d\}$, $\{e\}$ | $1$ |
| $\{d, e\}$ | $2$ |
| $U_{a_1}$, $U_{a_2}$, $U_{a_3}$ | $1$ |
| $U_{a_1} \cup U_{a_2}$, $U_{a_1} \cup U_{a_3}$ | $0$ |
| $U_{a_2} \cup U_{a_3}$ | $1$ |
| $X$ | $0$ |

*A mano.* Un insieme $W$ che non contiene i punti $a_i$ non dà alcuna equazione, quindi la sua dimensione è il numero dei suoi punti. Sia $W$ un insieme che contiene alcuni degli $a_i$. Allora $d, e \in W$. Per $a_i \in W$ le equazioni sono $s_d = s_{a_i}$ e $s_e = q_i s_{a_i}$. Quindi tutti gli $s_{a_i}$ sono uguali a $z = s_d$, e $s_e = q_i z$ per ogni $i$ con $a_i \in W$. Se tutti questi $q_i$ sono uguali, $z$ è libero e la dimensione è $1$. Se due di essi sono diversi, allora $(q_i - q_j) z = 0$ dà $z = 0$ e la dimensione è $0$. Per i fattori $1, 2, 2$ si ottiene la tabella.

Se $q_1 = q_2 = q_3 = q$, allora la moltiplicazione per $q^{-1}$ in $e$ e per $1$ negli altri punti è un isomorfismo da $\mathcal{F}$ a $\underline{\mathbb{F}_5}$. Se i fattori non sono tutti uguali, allora $\Gamma(X, \mathcal{F}) = 0$. Un fascio costante con spighe di dimensione $1$ sullo spazio connesso $X$ ha sezioni globali di dimensione $1$. Quindi $\mathcal{F}$ è isomorfo a un fascio costante esattamente quando i tre fattori sono uguali.
:::

::: solution exr:lrs-lean-field
Sia $f : K \to R$ un omomorfismo di anelli da un campo a un anello locale e sia $f(a)$ un elemento invertibile. Poiché $R \ne 0$, l'elemento $0$ non è invertibile, quindi $f(a) \ne 0$ e $a \ne 0$. Quindi $a$ è un elemento invertibile del campo $K$. Per il @lem:lrs-local-hom $f$ è locale.

Sia $X$ uno spazio localmente anellato e sia $X \to (\{\ast\}, K)$ un morfismo di spazi anellati. Sulla spiga in ogni $x \in X$ esso determina un omomorfismo $K \to \mathcal{O}_{X,x}$ da un campo a un anello locale. Quindi si tratta sempre di un morfismo di spazi localmente anellati.

```lean
import Mathlib.RingTheory.LocalRing.RingHom.Basic

theorem field_to_local {K R : Type*} [Field K] [CommRing R] [IsLocalRing R] (f : K →+* R) : IsLocalHom f where
  map_nonunit a ha := by
    rcases eq_or_ne a 0 with rfl | h
    · rw [map_zero] at ha
      exact absurd ha not_isUnit_zero
    · exact h.isUnit
```
```
:::
