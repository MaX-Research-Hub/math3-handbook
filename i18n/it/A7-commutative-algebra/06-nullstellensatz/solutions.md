---
title: Soluzioni
source: content/A7-commutative-algebra/06-nullstellensatz/solutions.md
source_hash: "9dd5e84f"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:nlst-opening
1. La differenza dei due polinomi è $3$. Quindi $1 = \tfrac13 (x^2 + y^2 - 1) - \tfrac13 (x^2 + y^2 - 4)$.
2. In uno zero comune si ha $x = 2$ e $y^2 = -3$, il che è impossibile per $y$ reale. Non esiste un certificato a coefficienti reali, poiché $(2, i\sqrt 3)$ è uno zero comune in $\mathbb{C}^2$ e lì l'@eq:nlst-certificate non varrebbe.
3. Per esempio $(x^2 - 2)$ in $\mathbb{Q}[x]$ e $(x^2 + x + 1)$ in $\mathbb{F}_2[x]$. Il secondo polinomio ha valore $1$ in $0$ e in $1$.
:::

::: answer chk:nlst-zariski
1. Ponendo $y = x$ si ottiene $\mathbb{Q}[x]/(x^2 + 1) \cong \mathbb{Q}(i)$, di grado $2$ su $\mathbb{Q}$.
2. Invertendo $x$ in $k[x]_{(x)}$ si ottiene il campo $k(x)$. Se $k[x]_{(x)}$ fosse un'algebra affine, allora anche $k(x) = k[x]_{(x)}[1/x]$ lo sarebbe. Per il lemma di Zariski sarebbe un'estensione finita di $k$, ma $x$ non è algebrico su $k$.
3. Si usa per dimostrare che $P[1/f]$ è un campo. Per un'estensione intera di domini, la @prop:intx-field porta dal campo $K$ in alto a un campo in basso.
:::

::: answer chk:nlst-weak
1. Le due equazioni hanno la soluzione $x = 2$, $y = 1$. Quindi è il punto $(2, 1)$.
2. I quattro punti $(\pm\sqrt 2, \pm\sqrt 3)$, con i segni scelti in modo indipendente.
3. $(y^2 + 1, x - y - 1)$. Entrambi i generatori si annullano in entrambi i punti. Il quoziente è $\mathbb{R}[y]/(y^2 + 1) \cong \mathbb{C}$, quindi l'ideale è massimale.
:::

::: answer chk:nlst-strong (Risposta)
1. $\operatorname{rad}(x^2y^3) = (xy)$, poiché $\mathbb{C}[x, y]$ è un dominio a fattorizzazione unica. Per il Nullstellensatz forte questo è $I(V(J))$.
2. Abbiamo $x^2 \in J$. Quindi l'identità mostra che $1 \in (J, 1 - tx)$, e il @lem:nlst-rabinowitsch dà $x \in \operatorname{rad}(J)$. Sostituendo $t = 1/x$ e moltiplicando per $x^2$ si ottiene $x^2 \in J$. L'esponente è il grado in $t$ del coefficiente $t^2$ di $x^2$.
3. Un $f$ irriducibile genera un ideale primo, che è radicale. Quindi $(f) = I(V(f)) = I(V(g)) = (g)$. I generatori dello stesso ideale principale di un dominio differiscono per un elemento invertibile, e gli elementi invertibili di $k[x, y]$ sono le costanti non nulle.
:::

::: answer chk:nlst-normalization
1. Sì. L'equazione $x^3 - y^2 = 0$ è monica in $x$, quindi $1, x, x^2$ è una base su $k[y]$.
2. La parte di grado $3$ è $x^2y + xy^2$, con valore $c^2 + c$ in $(c, 1)$. Quindi $c = 1$ funziona. La sostituzione $x \mapsto x + y$ dà $2y^3 + 3xy^2 + x^2y + 1$, e dividiamo per $2$.
3. L'anello è finito su $k[y]$ con base $1, x$, e $y$ è trascendente su $k$. Quindi $d = 1$. La varietà è formata dalle rette $x = 0$ e $x = 1$, e due punti $(0, b)$ e $(1, b)$ stanno sopra ogni $b$.
:::

::: answer chk:nlst-dimension
1. Il polinomio $xz - y^2$ è irriducibile, quindi per il @cor:nlst-polynomial-dimension la dimensione è $2$. Le classi di $(xz - y^2) \subsetneq (x, y) \subsetneq (x, y, z)$ formano una catena di lunghezza $2$, che è massimale.
2. È un punto. Un dominio di dimensione $0$ è un campo, e un'algebra affine su $\mathbb{C}$ che è un campo è $\mathbb{C}$. Quindi $I(X)$ è un ideale massimale.
3. Per l'@eq:nlst-height-dim, $\dim A/\mathfrak{p} = 5 - 2 = 3$, e ogni catena massimale di $A/\mathfrak{p}$ ha lunghezza $3$.
:::

::: answer chk:nlst-jacobson
1. Sì, poiché $\mathbb{Z}[1/6]$ è generato su $\mathbb{Z}$ da un solo elemento. L'anello $\mathbb{Z}_{(2)}[x]/(2x - 1) \cong \mathbb{Z}_{(2)}[1/2] = \mathbb{Q}$ è un campo. La controimmagine del suo ideale massimale $(0)$ in $\mathbb{Z}_{(2)}$ è $(0)$, che non è massimale. Quindi $\mathbb{Z}_{(2)}$ non è un anello di Jacobson, per il punto 2 della @prop:nlst-jacobson.
2. Per esempio $(3, x^2 + 1)$ e $(2, x^3 + x + 1)$. I polinomi hanno grado $2$ e $3$ e non hanno radici modulo $3$ e $2$, quindi sono irriducibili su quei campi.
3. Sia $\mathfrak{p}$ un ideale primo. È l'intersezione di un numero finito di ideali massimali $\mathfrak{m}_1, \dots, \mathfrak{m}_r$, con $r \geq 1$. Allora $\mathfrak{m}_1 \cdots \mathfrak{m}_r \subseteq \mathfrak{p}$, quindi un $\mathfrak{m}_i$ è contenuto in $\mathfrak{p}$, e dunque $\mathfrak{p} = \mathfrak{m}_i$.
:::

::: answer chk:nlst-effective
1. Ci sono $\binom{8}{2} = 28$ monomi di grado al più $6$. Quindi ci sono $2 \cdot 28 = 56$ incognite.
2. $1 = y^2 \cdot x^2 + (1 + xy)(1 - xy)$. L'ultimo prodotto è $1 - x^2y^2$.
3. Prendiamo un certificato $1 = h_1f_1 + h_2f_2$ e dividiamo $h_1 = qf_2 + g_1$ con $\deg g_1 < \deg f_2$. Con $g_2 = h_2 + qf_1$ si ottiene $1 = g_1f_1 + g_2f_2$. Ora $g_2f_2 = 1 - g_1f_1$ ha grado minore di $\deg f_1 + \deg f_2$. Quindi $\deg g_2 < \deg f_1$.
:::

## Esercizi

::: solution exr:nlst-real-curve
Per $a$ e $b$ reali si ha $a^2 + b^2 + 1 \geq 1$, quindi non esiste uno zero reale. Per la @prop:pring-degree un multiplo non nullo di un polinomio di grado $2$ ha grado almeno $2$. Dunque $1$ non appartiene all'ideale.

Come polinomio in $y$ a coefficienti nel dominio a fattorizzazione unica $\mathbb{R}[x]$, $y^2 + (x^2 + 1)$ è monico. Se fosse riducibile, sarebbe prodotto di due fattori monici di grado $1$ in $y$. Allora $-(x^2 + 1) = p^2$ per un certo $p \in \mathbb{R}[x]$. Ma $p(0)^2 = -1$ è impossibile. Quindi il polinomio è irriducibile e in un dominio a fattorizzazione unica genera un ideale primo.
:::

::: solution exr:nlst-real-line (Soluzione)
L'anello $\mathbb{R}[x]$ è un dominio a ideali principali che non è un campo, quindi i suoi ideali massimali sono gli ideali $(f)$ con $f$ monico e irriducibile. Un polinomio reale di grado almeno $1$ ha una radice complessa $\alpha$. Se $\alpha$ è reale, allora $f = x - \alpha$. In caso contrario, $f$ è divisibile per $(x - \alpha)(x - \bar\alpha)$, che ha coefficienti reali, quindi $f$ è uguale a questo prodotto. Perciò gli altri ideali massimali sono $(x^2 + bx + c)$ con $b^2 < 4c$. Un tale ideale corrisponde alla coppia delle sue radici $\bigl(-b \pm i\sqrt{4c - b^2}\bigr)/2$.
:::

::: solution exr:nlst-parabola
Sia $f \in I(X)$. La divisione per $y - x^2$, che è monica in $y$, dà $f = q \cdot (y - x^2) + r(x)$. Per ogni $a \in k$ si ottiene $0 = f(a, a^2) = r(a)$. Un polinomio non nullo ha un numero finito di radici e $k$ è infinito, quindi $r = 0$. Dunque $I(X) = (y - x^2)$. L'omomorfismo $k[x, y] \to k[x]$ con $x \mapsto x$ e $y \mapsto x^2$ è suriettivo con lo stesso nucleo, per la stessa divisione. Quindi $k[X] \cong k[x]$.

Per $k = \mathbb{F}_2$ il passo da $r(a) = 0$ per ogni $a$ a $r = 0$ non vale. Il polinomio $x^2 + x$ si annulla in $0$ e in $1$. Appartiene a $I(X)$ ma non a $(y - x^2)$.
:::

::: solution exr:nlst-residue-fields
1. Se $B = k[b_1, \dots, b_m]$, allora le classi dei $b_i$ generano $B/\mathfrak{n}$ su $k$. Quindi è un'algebra affine e un campo, e per il lemma di Zariski è un'estensione finita di $k$. Se $k$ è algebricamente chiuso, l'estensione ha grado $1$.
2. L'applicazione $A/\varphi^{-1}(\mathfrak{n}) \to B/\mathfrak{n}$ è iniettiva e lineare su $k$. Quindi $D = A/\varphi^{-1}(\mathfrak{n})$ è un dominio di dimensione finita su $k$. Sia $c \in D$ non nullo. La moltiplicazione per $c$ è un'applicazione lineare $D \to D$, ed è iniettiva poiché $D$ è un dominio. Quindi è suriettiva, e $cb = 1$ per un certo $b \in D$. Dunque $D$ è un campo, e $\varphi^{-1}(\mathfrak{n})$ è massimale.
3. La controimmagine contiene $x^2 + 1$, che genera un ideale massimale di $\mathbb{R}[x]$. Quindi la controimmagine è $(x^2 + 1)$. Entrambi i campi residui sono isomorfi a $\mathbb{C}$.
:::

::: solution exr:nlst-varieties
1. Da $J \subseteq \operatorname{rad}(J)$ si ottiene $V(\operatorname{rad}(J)) \subseteq V(J)$. Sia $a \in V(J)$ e $f \in \operatorname{rad}(J)$, con $f^N \in J$. Allora $f(a)^N = 0$, quindi $f(a) = 0$. Questo dimostra l'uguaglianza. Lo stesso passaggio mostra che $f^N \in I(X)$ implica $f \in I(X)$, quindi $I(X)$ è radicale.
2. Sia $X = V(J)$. Ogni elemento di $J$ si annulla su $X$, quindi $J \subseteq I(X)$ e $V(I(X)) \subseteq V(J) = X$. L'inclusione $X \subseteq V(I(X))$ vale per definizione. Dunque $V(I(X)) = X$. Per un ideale radicale $J$, il @thm:nlst-strong dà $I(V(J)) = J$.
3. Un polinomio si annulla su $X \cup Y$ esattamente quando si annulla su $X$ e su $Y$. Un punto è uno zero di $I(X) + I(Y)$ esattamente quando è uno zero di entrambi gli ideali. Quindi $V(I(X) + I(Y)) = X \cap Y$, e il @thm:nlst-strong dà $I(X \cap Y) = \operatorname{rad}(I(X) + I(Y))$. Per la parabola e la retta, $I(X) + I(Y) = (y - x^2, y) = (x^2, y)$. Non contiene $x$. L'intersezione è l'origine, con l'ideale $(x, y)$.
4. Sia $X \subseteq Y$. Un polinomio che si annulla su $Y$ si annulla su $X$, quindi $I(Y) \subseteq I(X)$. Sia $J \subseteq J'$. Uno zero di $J'$ è uno zero di $J$, quindi $V(J') \subseteq V(J)$. Ora sia $X$ irriducibile. Non è vuoto, quindi $1 \notin I(X)$. Se $fg \in I(X)$, allora $X$ è l'unione di $X \cap V(f)$ e $X \cap V(g)$. Uno di essi è $X$, quindi $f \in I(X)$ oppure $g \in I(X)$. Viceversa, sia $I(X)$ primo. Allora $X \neq \emptyset$. Supponiamo che $X = W_1 \cup W_2$ con varietà $W_1$ e $W_2$. Per il punto 3, $I(W_1)\,I(W_2) \subseteq I(W_1) \cap I(W_2) = I(X)$. Quindi $I(W_i) \subseteq I(X)$ per un certo $i$. Poiché $W_i \subseteq X$, i due ideali sono uguali, e $W_i = X$ per il punto 2. Infine, il @thm:nlst-weak dice che gli ideali massimali sono gli $\mathfrak{m}_a$, e $\mathfrak{m}_a = I(\{a\})$.
:::

::: solution exr:nlst-radical
Poiché $x^2 \in J$ e $y \in J$, si ha $(x, y) \subseteq \operatorname{rad}(J)$. L'ideale $(x, y)$ è massimale e $\operatorname{rad}(J)$ è proprio, quindi coincidono. Uno zero $(a, b)$ di $J$ soddisfa $a^2 = 0$ e $b = 0$, dunque è l'origine. Infine $k[x, y]/J \cong k[x]/(x^2)$ ha base $1, x$.
:::

::: solution exr:nlst-hyperbola
1. In $A$ si ha $y = u - x$, quindi $x(u - x) = 1$ e $x^2 - ux + 1 = 0$. Dunque $A = k[u][x]$ è generato da $1$ e $x$ come modulo su $k[u]$. Identifichiamo $A$ con $k[x, 1/x]$, dove $x$ è trascendente su $k$. Se $u$ fosse algebrico su $k$, allora $x$ sarebbe algebrico su $k(u)$ e quindi su $k$, una contraddizione.
2. Se $A$ fosse finito su $k[x]$, allora $y = 1/x$ sarebbe intero su $k[x]$. L'anello $k[x]$ è integralmente chiuso per la @prop:intx-ufd-normal, e $1/x \notin k[x]$.
3. L'equazione $x^2 - ux + 1 = 0$ ha discriminante $u^2 - 4$. Non esiste un punto reale sopra $u$ esattamente quando $-2 < u < 2$. Nella @prop:nlst-projection il campo è algebricamente chiuso. Su $\mathbb{C}$ l'equazione ha una radice per ogni $u$.
:::

::: solution exr:nlst-rationals
Supponiamo che $\mathbb{Q} = \mathbb{Z}[a_1, \dots, a_n]$ e sia $c$ un denominatore comune degli $a_i$. Ogni elemento di $\mathbb{Z}[a_1, \dots, a_n]$ ha la forma $m/c^N$. Sia $p$ un primo che non divide $c$. Se $1/p = m/c^N$, allora $pm = c^N$, quindi $p$ divide $c$, una contraddizione.

La seconda dimostrazione è più breve. Per la @prop:nlst-z-residue un campo finitamente generato come anello è finito, mentre $\mathbb{Q}$ è infinito.
:::

::: solution exr:nlst-plane-line
1. Un primo $\mathfrak{p}$ di $k[x, y, z]$ con $xy, xz \in \mathfrak{p}$ contiene $x$, oppure contiene $y$ e $z$. Quindi ogni primo di $A$ contiene la classe di $(x)$ oppure di $(y, z)$. Questi due sono primi di $A$, e nessuno contiene l'altro. Una catena massimale non si può prolungare in basso, quindi inizia con uno di essi.
2. Le catene massimali che iniziano con $(x)$ sono le catene massimali di $A/(x) \cong k[y, z]$. Per il @thm:nlst-dimension hanno lunghezza $2$. Quelle che iniziano con $(y, z)$ sono le catene massimali di $k[x]$, di lunghezza $1$.
3. L'ideale $(x, y - 1, z)$ contiene $(x)$ ma non $(y, z)$, poiché non contiene $y$. Tutte le catene che terminano in esso iniziano con $(x)$ o si possono prolungare fino a $(x)$. La sua altezza è la sua altezza in $k[y, z]$, che è $2$. L'ideale $(x - 1, y, z)$ contiene solo $(y, z)$, e ha altezza $1$. L'ideale $(x, y, z)$ contiene entrambi. Le catene più lunghe verso di esso hanno lunghezza $2$, quindi la sua altezza è $2$.
:::

::: solution exr:nlst-zariski
1. Sia $K = k[a_1]$ un campo. Se $a_1$ fosse trascendente su $k$, allora $k[a_1]$ sarebbe un anello di polinomi, che non è un campo. Quindi $a_1$ è algebrico e $K$ è un'estensione finita di $k$.
2. Il campo $K$ contiene $k(a_1)$, e $K = k(a_1)[a_2, \dots, a_n]$ ha $n - 1$ generatori su $k(a_1)$. Per induzione è un'estensione finita di $k(a_1)$. Se $a_1$ è algebrico su $k$, allora $k(a_1)$ è finito su $k$, e lo è anche $K$, per la legge della torre.
3. Per il punto 2, ogni $a_j$ con $j \geq 2$ è algebrico su $k(a_1)$, il campo delle frazioni di $k[a_1]$. Per il @lem:intx-denominators esiste un $f_j \in k[a_1]$ non nullo tale che $f_j a_j$ sia intero su $k[a_1]$. Sia $f = f_2 \cdots f_n$. Un elemento $z \in K$ è un polinomio in $a_2, \dots, a_n$ con coefficienti in $k[a_1]$. Sia $N$ il suo grado totale in $a_2, \dots, a_n$. Allora $f^N z$ è un polinomio in $fa_2, \dots, fa_n$ con coefficienti in $k[a_1]$. Quindi è intero su $k[a_1]$.
4. Un fattore irriducibile $g$ di $1 + a_1f$ non divide $f$. Per il punto 3, un certo $f^N/g$ è intero su $k[a_1]$. Appartiene a $k(a_1)$, e $k[a_1]$ è integralmente chiuso, quindi $f^N/g \in k[a_1]$. Quindi $g$ divide $f^N$, e poiché $g$ è primo, divide $f$, una contraddizione. Quindi $a_1$ è algebrico su $k$, e il punto 2 completa la dimostrazione.
:::

::: solution exr:nlst-strong
1. Uno zero comune $(a, c)$ avrebbe $a \in V(J)$, quindi $f(a) = 0$. Allora $1 - tf$ vale $1 - cf(a) = 1$ in $(a, c)$, una contraddizione.
2. Per la forma debole, $1 = \sum_i g_if_i + h\,(1 - tf)$ con $g_i, h \in P[t]$. Per ogni elemento $u$ del campo $k(x_1, \dots, x_n)$ esiste un omomorfismo $P[t] \to k(x_1, \dots, x_n)$ che fissa $P$ e manda $t$ in $u$. Poniamo $u = 1/f$, che esiste poiché $f \neq 0$. Si ottiene $1 = \sum_i g_i(x_1, \dots, x_n, 1/f)f_i$. Moltiplichiamo per $f^N$, dove $N$ è almeno il grado in $t$ di ogni $g_i$. Il risultato è un'identità in $P$, da cui $f^N \in J$.
3. In uno zero di $J$, una coordinata è $0$ per $xy = 0$, e allora l'altra è $0$ per $x^2 + y^2 = 0$. Quindi $V(J)$ è l'origine, dove $x + y$ si annulla. Poiché $f^2 = (x^2 + y^2) + 2xy$, un certificato è
$$ 1 = t^2 \cdot (x^2 + y^2) + 2t^2 \cdot xy + (1 + tf)(1 - tf) . $$
La sostituzione $t = 1/f$ e la moltiplicazione per $f^2$ danno $f^2 = (x^2 + y^2) + 2xy \in J$. L'esponente $1$ non basta, poiché un elemento non nullo di $J$ ha grado almeno $2$.
:::

::: solution exr:nlst-normalization
1. Per $n = 1$ un polinomio non nullo ha un numero finito di radici, e $k$ è infinito. Per $n \geq 2$ scriviamo $g = \sum_i g_i x_n^i$ con $g_i \in k[x_1, \dots, x_{n-1}]$. Almeno uno dei $g_i$ non è nullo, quindi per induzione $g_i(c') \neq 0$ per un certo $c' \in k^{n-1}$. Allora $g(c', x_n)$ è un polinomio non nullo in una variabile, e assume un valore non nullo in qualche $c_n$. Su $\mathbb{F}_q$ il polinomio $x^q - x$ si annulla in ogni punto.
2. Sia $e$ il grado totale di $f$, e sia $f_e$ la sua parte di grado $e$. Allora $e \geq 1$, poiché $A \neq 0$. Per il punto 1 esiste $c \in k$ tale che $f_e(c, 1) \neq 0$. Poniamo $b = a_1 - ca_2$. Allora $0 = f(b + ca_2, a_2)$ è un polinomio in $a_2$ su $k[b]$ di grado $e$, e il suo coefficiente direttore è la costante $f_e(c, 1)$. Quindi $A = k[b][a_2]$ è finito su $k[b]$. Se $b$ è trascendente su $k$, allora $d = 1$ e $y_1 = b$. Se $b$ è algebrico su $k$, allora $k[b]$ è finito su $k$, e lo è anche $A$. Allora $d = 0$.
3. Poniamo $u = x - z$ e $v = y - z$. La relazione diventa $(u + z)(v + z)z = 1$, cioè
$$ z^3 + (u + v)z^2 + uvz - 1 = 0 . $$
Quindi $A \cong \mathbb{Q}[u, v][z]/(z^3 + (u + v)z^2 + uvz - 1)$. Il polinomio è monico in $z$, quindi $A$ ha base $1, z, z^2$ su $\mathbb{Q}[u, v]$. In particolare $u$ e $v$ sono algebricamente indipendenti, e $\mathbb{Q}[u, v]$ è una normalizzazione.
:::

::: solution exr:nlst-z-residue
1. In caratteristica $p$ il campo $L$ contiene $\mathbb{F}_p$, e $L = \mathbb{F}_p[a_1, \dots, a_n]$. Per il lemma di Zariski è un'estensione finita di $\mathbb{F}_p$, quindi ha un numero finito di elementi.
2. In caratteristica $0$ il campo $L$ contiene $\mathbb{Q}$, e $L = \mathbb{Q}[a_1, \dots, a_n]$ è un'estensione finita di $\mathbb{Q}$ per il lemma di Zariski. Per il @lem:intx-denominators esistono interi non nulli $c_i$ tali che $c_ia_i$ sia intero su $\mathbb{Z}$. Sia $c = c_1 \cdots c_n$. Allora ogni $a_i$ è intero su $\mathbb{Z}[1/c]$, e lo è anche $L$, per la @prop:intx-tower.
3. Per la @prop:intx-field l'anello $\mathbb{Z}[1/c]$ è un campo. Ma un primo $p$ che non divide $c$ non vi ha un inverso, come nella prima dimostrazione dell'@exr:nlst-rationals. Quindi $L$ ha caratteristica positiva $p$, ed è finito. Per un ideale massimale $\mathfrak{n}$ di $\mathbb{Z}[x_1, \dots, x_n]$ questo si applica a $L = \mathbb{Z}[x_1, \dots, x_n]/\mathfrak{n}$. Il nucleo di $\mathbb{Z} \to L$ è $\mathfrak{n} \cap \mathbb{Z} = (p)$.
:::

::: solution exr:nlst-degree-three
1. In uno zero comune, $x^d = 0$ dà $x = 0$. Poi $f_2 = 0$ dà $y^d = 0$, quindi $y = 0$. Ma allora $f_3 = 1$.
2. Poniamo $z = 1/t$. Da $f_3 = 0$ ricaviamo $y = t^{d-1}$. Da $f_2 = 0$ ricaviamo $x = y^d t^{d-1} = t^{d(d-1) + (d-1)} = t^{d^2-1}$. Quindi $a = d^2 - 1$ e $b = d - 1$.
3. La sostituzione trasforma il certificato in
$$ 1 = g_1(t^{d^2-1}, t^{d-1}, 1/t) \cdot t^{d(d^2-1)} . $$
Quindi $t^{-(d^3-d)}$ compare nel primo fattore. Un monomio $x^\alpha y^\beta z^\gamma$ diventa $t^{(d^2-1)\alpha + (d-1)\beta - \gamma}$. Perciò un monomio di $g_1$ ha $\gamma \geq d^3 - d$, e $\deg g_1 \geq d^3 - d$. Quindi $\deg(g_1f_1) \geq d^3$. Per $d \geq 3$ questo è il valore $\max(3, d)^3$ dell'@eq:nlst-kollar, quindi quella limitazione non si può migliorare per $n = 3$. Per $d = 2$ l'esempio richiede grado $8$ e la limitazione è $27$.
:::

::: solution exr:nlst-hilbert
1. Un $f \in J$ non nullo non è costante, poiché $J$ è proprio. Il campo $k$ è infinito, quindi il punto 1 del @lem:nlst-monic dà un cambio lineare di variabili dopo il quale $f$ ha la forma $c\,x_n^e + \dots$ con $c \neq 0$ ed $e \geq 1$, il grado totale di $f$. Il cambio è un automorfismo di $P$. Trasforma gli zeri degli ideali mediante un'applicazione lineare invertibile di $k^n$, quindi possiamo dimostrare l'enunciato per l'ideale trasformato. Poniamo $g = f/c$. L'ideale $J'$ non contiene $1$, quindi è proprio. Per ipotesi ha uno zero $a'$. Per $n = 1$ si ha $P' = k$ e $J' = (0)$, e $k^0$ è un punto.
2. Le prime $e$ righe della matrice di Sylvester contengono i coefficienti di $x_n^{e-1}f, \dots, x_nf, f$, e le ultime $s$ righe quelli di $x_n^{s-1}g, \dots, g$. Le colonne corrispondono alle potenze $x_n^{s+e-1}, \dots, x_n, 1$. Moltiplichiamo ogni colonna per la sua potenza di $x_n$ e sommiamo tutte le colonne all'ultima. Ciò non modifica il determinante, e gli elementi dell'ultima colonna diventano $x_n^{e-1}f, \dots, f, x_n^{s-1}g, \dots, g$. Sviluppiamo lungo questa colonna. Quindi $R$ è una combinazione di $f$ e $g$ con coefficienti in $P$, e $R \in J$. I suoi elementi erano in $P'$ all'inizio, quindi $R \in J \cap P' = J'$.
3. Allora $f_0(a') = 1$ e $f_i(a') = 0$ per $i \geq 1$. Sia $I_e$ la matrice identità di dimensione $e$. In $a'$ la matrice è
$$ \begin{pmatrix} 0 & I_e \\ T & U \end{pmatrix} , $$
dove $T$ ha dimensione $s$. La matrice $T$ è triangolare superiore con degli $1$ sulla diagonale, poiché $g$ è monico. Quindi $R(a') = \pm 1$. Ma $R \in J'$ e $a'$ è uno zero di $J'$, quindi $R(a') = 0$, una contraddizione.
4. La sostituzione $x_i \mapsto a'_i$ per $i < n$ è un omomorfismo suriettivo da $P$ a $k[x_n]$. Quindi i polinomi $f(a', x_n)$ con $f \in J$ formano un ideale di $k[x_n]$. Ogni $f \in J$ si può scrivere con un certo $s \geq 1$, quindi per il punto 3 l'ideale non contiene $1$. È un ideale principale $(h)$, e $h \neq 0$ poiché $g(a', x_n)$ è monico. Quindi $h$ non è costante, e ha una radice $b \in k$. Allora $f(a', b) = 0$ per ogni $f \in J$, e $(a', b)$ è uno zero di $J$. Per $J = (0)$ ogni punto è uno zero, il che completa l'induzione.
:::

::: solution exr:nlst-uncountable
1. Le classi dei monomi $x_1^{\alpha_1} \cdots x_n^{\alpha_n}$ generano $K$, e i monomi sono un insieme numerabile.
2. Poiché $t \notin k$, ogni $t - c$ è non nullo nel campo $K$. Supponiamo che $\sum_{j=1}^r \lambda_j/(t - c_j) = 0$ con i $c_j$ distinti e $\lambda_1 \neq 0$. Moltiplichiamo per $\prod_j (t - c_j)$. Allora $p(t) = 0$ per il polinomio
$$ p(z) = \sum_{j=1}^r \lambda_j \prod_{i \neq j} (z - c_i) \in k[z] . $$
Si ha $p(c_1) = \lambda_1 \prod_{i \neq 1}(c_1 - c_i) \neq 0$, quindi $p \neq 0$. Dunque $t$ è algebrico su $k$. Poiché $k$ è algebricamente chiuso, $t \in k$, una contraddizione.
3. Siano $v_1, v_2, \dots$ dei generatori di $K$. Ogni elemento $1/(t - c)$ appartiene al sottospazio generato da $v_1, \dots, v_N$ per un opportuno $N$. Per un $N$ fissato, questo sottospazio contiene al più $N$ di questi elementi, poiché sono linearmente indipendenti. Quindi sono una quantità numerabile, mentre $k$ non è numerabile. Dunque un $t$ di questo tipo non esiste, e $K = k$. Perciò per ogni ideale massimale $\mathfrak{m}$ di $P$ esistono $a_i \in k$ tali che $x_i - a_i \in \mathfrak{m}$, e $\mathfrak{m} = \mathfrak{m}_a$ come nel testo.
4. La chiusura algebrica di $\mathbb{Q}$ è numerabile. Quindi la famiglia nel punto 2 è numerabile, e il punto 3 non dà nessuna contraddizione.
:::

::: solution exr:nlst-compute
Per $h = y^2$ non c'è nulla con $N = 0$. Con $N = 1$ il programma stampa $u = 1$ e $v = -x - 1$. Infatti
$$ (x^2 + y^2 - 1) - (x + 1)(x - 1) = y^2 . $$
Per $h = y$ non trova nulla con $N \leq 4$. Questo non dimostra nulla per $N$ più grandi. Per una dimostrazione, poniamo $x = 1$. Questo manda $f$ in $y^2$ e $g$ in $0$, quindi ogni elemento di $(f, g)$ diventa un multiplo di $y^2$. Il polinomio $y$ resta $y$, che non è un multiplo di $y^2$.

Quindi $(f, g) = (x - 1, y^2)$. L'unico zero comune è $(1, 0)$. Il radicale contiene $x - 1$ e $y$, che generano un ideale massimale, quindi $\operatorname{rad}(f, g) = (x - 1, y)$.
:::

::: solution exr:nlst-lean
L'ipotesi dice che $f$ appartiene all'ideale dei polinomi che si annullano sull'insieme degli zeri di $J$. Il teorema della libreria riscrive questo ideale come il radicale di $J$, e l'appartenenza al radicale significa che una potenza di $f$ appartiene a $J$.

```lean
import Mathlib

open MvPolynomial

example {k : Type*} [Field k] [IsAlgClosed k] {n : ℕ}
    (J : Ideal (MvPolynomial (Fin n) k)) (f : MvPolynomial (Fin n) k)
    (hf : ∀ a ∈ zeroLocus k J, aeval a f = 0) : ∃ m : ℕ, f ^ m ∈ J := by
  have h : f ∈ vanishingIdeal k (zeroLocus k J) := fun a ha => hf a ha
  rw [vanishingIdeal_zeroLocus_eq_radical (K := k) J] at h
  exact h
```
:::
