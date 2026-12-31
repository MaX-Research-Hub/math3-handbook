---
title: Soluzioni
source: content/G13-schemes/03-schemes-and-gluing/solutions.md
source_hash: "545fa842"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:schm-opening
1. La sezione è $(9 : 4)$. Sopra $2$ è $(1 : 0)$, il punto $0$. Sopra $3$ è $(0 : 1) = \infty$. Sopra $5$ è $(4 : 4)$, il punto $1$. Sopra $7$ è $(2 : 4)$, il punto $2$.
2. I vettori sono $(2, 1)$ e $(3, 5)$, con determinante $2 \cdot 5 - 1 \cdot 3 = 7$. Si incontrano solo sopra $7$.
3. Una funzione globale è una coppia con $f(t) = g(-t^{-1})$, quindi è di nuovo un intero. Sostituisci la coordinata $u$ della seconda retta con $-u$. Questo è un automorfismo di $\mathbb{Z}[u]$, e trasforma la regola in $u = 1/t$. Quindi il risultato è isomorfo a $\mathbb{P}^1_{\mathbb{Z}}$.
4. Non lungo $D(t)$ e $D(u)$. L'omomorfismo $u \mapsto 2/t$ da $\mathbb{Z}[u]$ a $\mathbb{Z}[t, t^{-1}]$ non manda $u$ in un'unità. Funziona su $\mathbb{Z}[1/2]$. Su $\mathbb{Z}$ possiamo usare gli insiemi più piccoli $D(2t)$ e $D(2u)$, e allora la fibra sopra $2$ è composta da due rette distinte.
:::

::: answer chk:schm-schemes
1. È $D(6)$, quindi è affine con anello $\mathbb{Z}[1/6]$.
2. Il punto ha un intorno aperto affine, ed è $X$. Gli anelli sono quelli con esattamente un ideale primo, come i campi e $\mathbb{Z}/p^e$.
3. Per il @thm:aff-adjunction sono gli elementi di $\Gamma(X, \mathcal{O}_X)$ e le unità di $\Gamma(X, \mathcal{O}_X)$.
4. È l'insieme dei punti di $U$ in cui $f|_U$ non è $0$. Quindi è l'aperto principale di $f|_U$ in $U$.
:::

::: answer chk:schm-points
1. Il campo residuo è $\mathbb{F}_3(t)$ e la chiusura è $V(3)$, la retta su $\mathbb{F}_3$. I punti $y$ sono gli ideali primi in $(3, t)$: il punto $(3, t)$, i punti $(3)$ e $(0)$, e i punti $(f)$ per $f \in \mathbb{Z}[t]$ irriducibile di grado positivo con $f(0)$ divisibile per $3$.
2. Ci sono due punti a valori in $\mathbb{F}_4$, poiché $t^2 + t + 1$ ha due zeri in $\mathbb{F}_4$. Lo schema ha un punto con campo residuo $\mathbb{F}_4$.
3. L'immagine è composta da $x = h(s)$ e $y = h(\eta)$. Poiché $s \in \overline{\{\eta\}}$ e $h$ è continua, $x \in \overline{\{y\}}$. I due punti possono essere uguali.
4. In questa topologia ogni punto ha tutto lo spazio come chiusura. Per la @prop:schm-generic due punti distinti di uno schema hanno chiusure diverse.
:::

::: answer chk:schm-gluing
1. L'unione disgiunta di due rette. È affine con anello $k[t] \times k[t]$ (@exr:aff-product).
2. L'anello $A_{12}$ è generato dai monomi $x^e$ di grado totale $0$ con $e_0 \ge 0$, e analogamente per gli altri indici tranne $1$ e $2$. Quindi $x_1/x_0$ non vi appartiene. Il quoziente $x_0/x_1$ vi appartiene e non è un'unità. Il quoziente $x_2/x_1$ è un'unità.
3. È $\mathbb{Z}/6 \cong \mathbb{F}_2 \times \mathbb{F}_3$. Ha un idempotente diverso da $0$ e $1$, quindi lo spazio non è connesso (@prop:lrs-idempotents).
4. $\varphi_{13} = \varphi_{23} \circ \varphi_{12}$ è dato da $t \mapsto (t^{-1})^{-1} = t$. Quindi è l'identità.
:::

::: answer chk:schm-projective-points
1. Ce ne sono quattro, uno per ogni punto su $\mathbb{F}_3$: $(0 : 1)$, $(4 : 3)$, $(4 : 1)$ e $(4 : 5)$. Sono $(0 : 1)$ modulo $2$, e $(0 : 1)$, $(1 : 0)$, $(1 : 1)$ e $(1 : 2)$ modulo $3$.
2. $(6, 10, 15)$ e $(0, -1)$ sono unimodulari. $(2, 4)$ genera l'ideale $(2)$.
3. L'immagine sta in $U_0$ con $t = 3/5$. È il nucleo di $\mathbb{Z}[t] \to \mathbb{Q}$, $t \mapsto 3/5$, che è $(5t - 3)$. Il punto non è chiuso. La sua chiusura è la sezione di $3/5$, e ha un punto sopra ogni numero primo.
4. Per l'@eq:schm-count ci sono $4 \cdot 7 = 28$ punti, e $4$ di essi si riducono a ciascuno dei $7$ punti su $\mathbb{F}_2$. Per vederlo, scala un vettore in modo che una coordinata sia $1$. Le altre due coordinate hanno due sollevamenti ciascuna.
:::

::: answer chk:schm-local-properties
1. Entrambe. La localizzazione $A_0 = 0$ nell'elemento $0$ non è un dominio. Per $A = k \times k$ gli elementi $(1, 0)$ e $(0, 1)$ generano $A$ e danno due volte il dominio $k$, ma $A$ non è un dominio.
2. La discesa vale, poiché i primi di $A_f$ sono alcuni dei primi di $A$. La risalita non vale per $A = k^{11}$ e gli $11$ vettori unitari.
3. Sì. È ridotta, ed è irriducibile, poiché ogni aperto non vuoto contiene il punto generico. Il campo delle funzioni è $k(t)$.
4. $\operatorname{Spec}\mathbb{Z}/12$ non è ridotto, poiché $6^2 = 0$, e ha due punti che sono entrambi aperti, quindi non è irriducibile. $\operatorname{Spec}\mathbb{Z}/8$ ha un solo punto, quindi è irriducibile, ma non è ridotto. Nessuno dei due è integro.
:::

::: answer chk:schm-qcqs
1. Qui $f = a \in A$, e $X_a$ è la controimmagine di $D(a) \subseteq \operatorname{Spec} A$. È incollato dalle rette su $A_a$, quindi è $\mathbb{P}^1_{A_a}$.
2. Il primo membro è $k[t]_t = k[t, t^{-1}]$. L'insieme $X_t$ è $X$ privato di entrambe le origini, cioè $D(t)$ su ogni retta, e anche il suo anello è $k[t, t^{-1}]$.
3. Si applica la parte 1 allo schema $U_i \cap U_j$, e la parte 1 richiede uno schema quasicompatto.
4. L'unione è il piano privato del punto $(0, 1)$. La traslazione $y \mapsto y + 1$ lo trasforma nel piano privato dell'origine, quindi non è affine (@prop:aff-punctured).
:::

::: answer chk:schm-varieties
1. I punti che non sono chiusi: il punto generico $(0)$ e un punto $(f)$ per ogni polinomio irriducibile $f$ a meno di un fattore costante.
2. I punti chiusi sono $\infty$ e i punti $c \in k$. C'è un punto in più, il punto generico, con campo residuo $k(t)$.
3. Abbiamo usato il fatto che una funzione nilpotente è $0$. In $Y = \operatorname{Spec} k[x]/(x^2)$ la funzione $x$ ha valore $0$ nell'unico punto, ma $x \ne 0$.
4. L'unione dei due assi in $\mathbb{A}^2$. Il suo schema è ridotto e riducibile, quindi non è integro.
:::

::: answer chk:schm-computing
1. $(0, 1)$, $(1, 0)$, $(1, 1)$ e $(1, 2)$. Il vettore $(0, 2)$ è marcato da $(0, 1)$ e i vettori che iniziano con $2$ sono marcati dagli ultimi tre.
2. $v \ne 0$.
3. I vettori sono $(3, 1)$ e $(1, 3)$ con $\delta = 8$. Si incontrano sopra $2$ con ordine $3$.
4. $8$ e $9$ dividono $\delta$, quindi $72$ divide $\delta$. Il caso $\delta = 0$, in cui le sezioni sono uguali, è incluso.
:::

## Esercizi

::: solution exr:schm-closed-points-p1
I punti chiusi sono $\infty$ e i punti chiusi di $\operatorname{Spec}\mathbb{F}_2[t]$, che sono i polinomi irriducibili. Il grado è il grado del polinomio. Grado $1$: i punti $t$, $t + 1$ e $\infty$. Grado $2$: $t^2 + t + 1$. Grado $3$: $t^3 + t + 1$ e $t^3 + t^2 + 1$. Sono in tutto $6$ punti.

Per la @prop:schm-points un morfismo da $\operatorname{Spec}\mathbb{F}_8$ è un punto $x$ con un omomorfismo $\kappa(x) \to \mathbb{F}_8$. Esiste solo se il grado di $x$ divide $3$. Ognuno dei $3$ punti di grado $1$ ne ha uno, e ciascuno dei $2$ punti di grado $3$ ne ha tre. Quindi ci sono $3 + 6 = 9$ morfismi. Questo è il numero dei punti di $\mathbb{P}^1$ sul campo $\mathbb{F}_8$.
:::

::: solution exr:schm-z9
Se $a$ è un'unità in $(a : b)$, la portiamo a $1$ con un fattore. Questo dà $(1 : b)$ per i $9$ elementi $b$. Se $a$ non è un'unità, allora $b$ lo è, e otteniamo $(0 : 1)$, $(3 : 1)$ e $(6 : 1)$. Quindi ci sono $12$ punti, come nell'@eq:schm-count.

Tre punti si riducono a ciascuno dei $4$ punti su $\mathbb{F}_3$: $(1 : b)$, $(1 : b + 3)$ e $(1 : b + 6)$ si riducono a $(1 : b)$ per $b = 0, 1, 2$, e gli ultimi tre si riducono a $(0 : 1)$.
:::

::: solution exr:schm-disjoint
1. Questo è il @thm:schm-glue con intersezione vuota. Le famiglie non hanno alcuna condizione, quindi $\Gamma(X \sqcup Y, \mathcal{O}) = \Gamma(X, \mathcal{O}_X) \times \Gamma(Y, \mathcal{O}_Y)$.
2. Se $X = \operatorname{Spec} A$ e $Y = \operatorname{Spec} B$, allora $X \sqcup Y \cong \operatorname{Spec}(A \times B)$ (@exr:aff-product). Viceversa, supponi che $Z = X \sqcup Y$ sia affine. La funzione $e = (1, 0)$ vale $1$ su $X$ e $0$ su $Y$. Quindi $X = Z_e$ è un aperto principale di uno schema affine, ed è affine. Lo stesso vale per $Y = Z_{1 - e}$.
:::

::: solution exr:schm-axes
I primi minimali di $A = k[x, y]/(xy)$ sono $(x)$ e $(y)$, poiché un primo contiene $xy = 0$ e quindi contiene $x$ oppure $y$, e $A/(x) = k[y]$ e $A/(y) = k[x]$ sono domini. Sono i punti generici degli assi $x = 0$ e $y = 0$ (@cor:prsp-minimal-components). Nell'anello locale in $(x)$ l'elemento $y$ è un'unità, quindi lì $x = 0$, e l'anello è $k[y]_{(0)} = k(y)$. In $(y)$ è $k(x)$.

Per $B = \mathbb{Z}[x]/(6x)$ un primo contiene $2$, $3$ oppure $x$. I quozienti sono $\mathbb{F}_2[x]$, $\mathbb{F}_3[x]$ e $\mathbb{Z}$, che sono domini, e nessuno dei tre ideali ne contiene un altro. Quindi ci sono tre componenti: le rette sopra $2$ e sopra $3$, e la sezione $x = 0$. In $(2)$ gli elementi $3$ e $x$ sono invertibili, quindi $2 = 0$, e l'anello locale è $\mathbb{F}_2(x)$. Allo stesso modo ottieni $\mathbb{F}_3(x)$ in $(3)$. In $(x)$ il numero $6$ è invertibile, quindi $x = 0$, e l'anello locale è $\mathbb{Q}$.
:::

::: solution exr:schm-sections-meet
1. I vettori sono $(1, 1)$ e $(1, 7)$ con determinante $6$. Si incontrano sopra $2$ e sopra $3$, nel punto $1$ in entrambe le fibre.
2. Per l'@ex:schm-integer-points una sezione è $(a : b)$ con interi coprimi. Sopra $2$ passa per uno dei tre punti di $\mathbb{P}^1$ sopra $\mathbb{F}_2$. Questi sono $0$, $1$ e $\infty$. Quindi incontra una delle tre sezioni sopra $2$, oppure vi è uguale.
3. Sia $t = b/a$ con interi coprimi. I determinanti di $(a, b)$ con $(1, 0)$, $(1, 1)$ e $(0, 1)$ sono $-b$, $a - b$ e $a$. Se uno di essi è $0$, allora $t$ è una delle tre sezioni, e essa si incontra con se stessa sopra ogni primo. Quindi $a$, $b$ e $a - b$ devono essere potenze di $2$ a meno di segno. Se $a$ e $b$ sono entrambi dispari, sono $\pm 1$ con $a \ne b$, quindi $t = -1$. Se $a$ è dispari e $b$ è pari, allora $a$ e $a - b$ sono dispari, quindi entrambi sono $\pm 1$, e $b \ne 0$ dà $a - b = -a$ e $t = 2$. Se $b$ è dispari e $a$ è pari, allora nello stesso modo $t = 1/2$. I tre numeri $-1$, $2$ e $1/2$ hanno questa proprietà.
:::

::: solution exr:schm-open-noetherian
Sia $X = U_1 \cup \dots \cup U_r$ con aperti affini e anelli noetheriani, e sia $U \subseteq X$ aperto. Ciascun $U_i$ è uno spazio noetheriano (@prop:prsp-noetherian-space). Quindi l'aperto $U \cap U_i$ è quasicompatto ed è unione di un numero finito di aperti principali di $U_i$. I loro anelli sono localizzazioni di un anello noetheriano, quindi sono noetheriani. Perciò $U$ è unione finita di aperti affini con anelli noetheriani.

Sia $S = k[x_1, x_2, \dots]$ e sia $U = \operatorname{Spec} S \setminus \{o\}$ per il punto $o$ dell'ideale $(x_1, x_2, \dots)$. Gli insiemi $D(x_i)$ ricoprono $U$. Un numero finito di essi, $D(x_1), \dots, D(x_N)$, non contiene il punto dell'ideale primo $(x_1, \dots, x_N)$, che sta in $U$. Quindi $U$ non è quasicompatto, mentre $\operatorname{Spec} S$ lo è.
:::

::: solution exr:schm-quasi-compact
Sia $X$ quasicompatto. Gli aperti affini ricoprono $X$, quindi un numero finito di essi basta. Viceversa, supponi che sia $X = U_1 \cup \dots \cup U_r$ con aperti affini e sia dato un ricoprimento aperto di $X$. Ciascun $U_i$ è quasicompatto (@prop:prsp-quasi-compact), quindi un numero finito di insiemi del ricoprimento contiene $U_i$ nella loro unione. Nel complesso si tratta di un numero finito di insiemi che ricoprono $X$.

Per $f \in \Gamma(X, \mathcal{O}_X)$ l'insieme $X_f \cap U_i$ è l'aperto principale di $f|_{U_i}$, quindi è affine. Quindi $X_f$ è un'unione di $r$ aperti affini.
:::

::: solution exr:schm-local-maps
1. Per una coppia $(x, \varphi)$ prendi la composizione $\operatorname{Spec} R \to \operatorname{Spec}\mathcal{O}_{X,x} \to X$ del morfismo $\varphi$ e del morfismo $j_x$ della @prop:schm-points. Poiché $\varphi$ è locale, il punto chiuso va nel punto chiuso di $\operatorname{Spec}\mathcal{O}_{X,x}$, e questo va in $x$.

Viceversa, sia $h : \operatorname{Spec} R \to X$ un morfismo con $h(s) = x$ per il punto chiuso $s$. L'omomorfismo di $h$ sulle spighe in $s$ è un omomorfismo locale $\varphi : \mathcal{O}_{X,x} \to R$. Prendi un aperto affine $U = \operatorname{Spec} A$ con $x \in U$. Per l'@eq:schm-local-in-affine $h$ è un morfismo verso $U$, ed è dato da un omomorfismo $\alpha : A \to R$. Sugli spighe in $s$ questo dà che $\alpha$ è la composizione di $A \to A_{\mathfrak{p}} = \mathcal{O}_{X,x}$ e $\varphi$. Quindi $h$ è il morfismo della coppia $(x, \varphi)$. Se si parte da una coppia, l'omomorfismo sulle spighe del suo morfismo è $\varphi$, poiché $j_x$ è un isomorfismo sulle spighe. Quindi le due applicazioni sono inverse l'una dell'altra.
2. $\operatorname{Spec}(k \times k)$ è unione disgiunta di due punti con campo residuo $k$. Mandiamo un punto in ciascuna origine. Supponi che entrambe le origini appartengano a un aperto affine $U$. Una funzione su $U$ è una coppia di funzioni razionali $a(t)$ e $b(t)$ che sono uguali in $k(t)$. Quindi ha lo stesso valore nelle due origini. Ma due punti chiusi di uno schema affine sono due ideali massimali $\mathfrak{m} \ne \mathfrak{m}'$, e un elemento di $\mathfrak{m}$ fuori da $\mathfrak{m}'$ ha valore $0$ in uno solo dei due.
:::

::: solution exr:schm-noetherian-qs
Siano $U$ e $V$ sottoinsiemi aperti quasicompatti di uno schema localmente noetheriano. Allora $U$ è un'unione finita di aperti affini e i loro anelli sono noetheriani. Perciò $U$ è uno schema noetheriano. Il suo sottoinsieme aperto $U \cap V$ è uno schema noetheriano per l'@exr:schm-open-noetherian, quindi è quasicompatto.

No. Il piano con due origini (@ex:schm-two-origins) è unione di due piani affini, quindi è noetheriano. I due piani si intersecano nel piano privato dell'origine, che non è affine.
:::

::: solution exr:schm-two-origins-plane
Sia $P = \operatorname{Spec} S$ e $W = P \setminus \{o\}$. Le due copie $P_1$ e $P_2$ di $P$ sono aperti affini di $X$, e $P_1 \cap P_2 = W$.

1. L'anello $S$ è noetheriano, quindi $X$ è noetheriano. Usa l'@exr:schm-noetherian-qs.
2. $P_1$ e $P_2$ sono quasicompatti, mentre $W$ non lo è, per la soluzione dell'@exr:schm-open-noetherian.
3. Mostriamo prima che $\mathcal{O}(W_f) = S_f$ per ogni $f \in S$. Sia $W' = D(x_1) \cup D(x_2) \subseteq W$. Per l'@exr:aff-punctured-ring, considerando l'anello dei coefficienti che contiene le altre variabili, la restrizione $S \to \mathcal{O}(W')$ è un isomorfismo. L'insieme $W'$ è unione di due aperti affini che si intersecano in un aperto affine. Quindi il @lem:schm-qcqs dà $\mathcal{O}(W'_f) = S_f$. L'anello $S$ è un dominio, quindi la restrizione da $W_f$ a $W'_f$ è iniettiva. La composizione $S_f \to \mathcal{O}(W_f) \to \mathcal{O}(W'_f) = S_f$ è l'identità, quindi $\mathcal{O}(W_f) = S_f$.

Una funzione su $X$ è una coppia di funzioni $a, b \in S$ su $P_1$ e $P_2$ che coincidono su $W$, quindi $a = b$ e $\Gamma(X, \mathcal{O}_X) = S$. L'insieme $X_f$ è l'unione di $D(f)$ in $P_1$ e in $P_2$, e questi insiemi si intersecano in $W_f$. Quindi una funzione su $X_f$ è una coppia di elementi di $S_f$ che coincidono in $\mathcal{O}(W_f) = S_f$. Perciò $\mathcal{O}_X(X_f) = S_f = \Gamma(X, \mathcal{O}_X)_f$. Non abbiamo usato che il numero delle variabili sia finito.
:::

::: solution exr:schm-stalks
1. Una localizzazione di un anello ridotto è ridotta. La dimostrazione è la stessa del @lem:schm-examples. Quindi le spighe di uno schema ridotto sono ridotte. Viceversa, supponi che tutte le spighe siano ridotte e sia $a \in \mathcal{O}_X(U)$ nilpotente. Il suo germe in ogni punto è $0$, quindi $a = 0$.
2. $\operatorname{Spec}(k \times k)$ ha due punti con spighe $k$, e $k \times k$ non è un dominio.
3. Per la parte 1, $X$ è ridotto. Il suo spazio è noetheriano e non vuoto, quindi ha un numero finito di componenti irriducibili $Z_1, \dots, Z_r$ con $r \ge 1$. Sia $\eta_i$ il punto generico di $Z_i$. Supponi che $x \in Z_1 \cap Z_2$. Allora $\eta_1$ e $\eta_2$ sono punti di $\operatorname{Spec}\mathcal{O}_{X,x}$ (@prop:schm-points), e ciascuno lì è un primo minimale, poiché una componente è massimale tra gli insiemi irriducibili. Un dominio ha un solo primo minimale, quindi $\eta_1 = \eta_2$ e $Z_1 = Z_2$. Quindi le componenti sono a due a due disgiunte. Ciascuna è chiusa, e il suo complementare è un'unione finita di chiusi, quindi ciascuna è anche aperta. Poiché $X$ è connesso, $r = 1$. Quindi $X$ è irriducibile e ridotto, ed è integro per la @prop:schm-integral.
:::

::: solution exr:schm-no-qc
1. In $k[t]/(t^n)$ l'elemento $t$ è nilpotente. Quindi $X_f = \varnothing$ e $a = 1$ ha restrizione $0$ a $X_f$. Ma $f^m \cdot 1 = f^m$ non è $0$, poiché $t^m \ne 0$ nella componente con $n = m + 1$.
2. L'insieme $X_f$ è unione disgiunta degli insiemi $D(t)$. Prendi $b = (1/t^n)_n$. Se $f^mb$ si estende a $c \in \Gamma(X, \mathcal{O}_X)$, allora $t^m/t^n \in k[t]$ per ogni $n$. Questo è falso per $n = m + 1$. Per la parte 1, sia $a = (a_n)$ con $a|_{X_f} = 0$. Allora $a_n = 0$ in $k[t, t^{-1}]$, quindi $a_n = 0$ per ogni $n$, e $a = 0$.
:::

::: solution exr:schm-class-group
1. Gli insiemi $D(2)$ e $D(3)$ ricoprono $\operatorname{Spec} B$, poiché $3 - 2 = 1$. Sopra $B_2$ il vettore $(2, w)$ è unimodulare, poiché $2$ è un'unità. Sopra $B_3$ il vettore $(\bar{w}, 3)$ è unimodulare. In $B_6$ l'elemento $\bar{w}$ è un'unità, poiché $w\bar{w} = 6$. Quindi $v = \bar{w}/2$ è un'unità di $B_6$, e $v \cdot (2, w) = (\bar{w}, w\bar{w}/2) = (\bar{w}, 3)$. Per il @lem:schm-vector-map i due morfismi coincidono su $D(6)$, e si incollano in $h$.
2. Supponi che $h = [(a, b)]$ con un vettore unimodulare $(a, b) \in B^2$. Sopra $B_2$ i vettori $(a, b)$ e $(2, w)$ differiscono per un'unità. Quindi $aw = 2b$ in $B_2$, e questo vale anche nel dominio $B$. Per l'ideale $I = (2, w)$ si ottiene
$$ aI = (2a, aw) = (2a, 2b) = 2 \, (a, b) = 2B . $$
   Quindi $a \ne 0$, e $2 = ac$ per qualche $c \in I$. Allora $aI = acB$, e $I = cB$ è un ideale principale. Questo contraddice la @prop:dede-class-z-sqrt-5, per la quale la classe di $I$ non è banale.
:::

::: solution exr:schm-finite-not-affine
Siano $s_1$ e $s_2$ i punti chiusi, $\eta$ il punto aperto e $v_1$, $v_2$ le valutazioni di $R_1$, $R_2$ su $K$. Per il @thm:schm-glue si ha $\Gamma(X, \mathcal{O}_X) = R_1 \cap R_2$, come sottoanello di $K$.

Se $R_1 = R_2$, allora una funzione è un elemento $a \in R_1$ e ha valore $0$ in $s_1$ esattamente quando ha valore $0$ in $s_2$. Quindi $u_X$ manda $s_1$ e $s_2$ nello stesso punto, e $X$ non è affine.

Sia $R_1 \ne R_2$. Prima mostriamo che $R_1 \not\subseteq R_2$. Supponi che $R_1 \subseteq R_2$ e prendi $c \in R_2 \setminus R_1$. Allora $v_1(c) < 0$. Ogni elemento di $K$ è della forma $dc^m$ con $d \in R_1$ e $m$ sufficientemente grande. Quindi $K \subseteq R_2$, una contraddizione. Allo stesso modo si ha $R_2 \not\subseteq R_1$.

Sia $a \in R_1 \setminus R_2$ e $b \in R_2 \setminus R_1$, e poni $c = b/a$. Allora $v_1(c) < 0$ e $v_2(c) > 0$. Sia
$$ e = \frac{1}{1 + c} , \qquad 1 - e = \frac{c}{1 + c} . $$
Si ha $v_1(1 + c) = v_1(c)$ e $v_2(1 + c) = 0$. Quindi $v_1(e) > 0$, $v_2(e) = 0$, $v_1(1 - e) = 0$ e $v_2(1 - e) > 0$. Perciò $e \in R_1 \cap R_2$. La funzione $e$ è $0$ in $s_1$ e non lo è in $s_2$, e $1 - e$ è $0$ in $s_2$ e non lo è in $s_1$. Entrambe sono non nulle in $K$. Quindi $X_e = \{s_2, \eta\} = \operatorname{Spec} R_2$ e $X_{1 - e} = \operatorname{Spec} R_1$. Questi sono affini, ed $e + (1 - e) = 1$. Per il @thm:schm-affine-criterion $X$ è affine.
:::

::: solution exr:schm-origins-automorphisms
Siano $X_1$ e $X_2$ le due rette in $X$, e $u = u_X : X \to \operatorname{Spec} k[t]$. Per $a \in k^\times$ l'automorfismo $t \mapsto at$ di entrambe le rette rispetta la regola di incollamento $u = t$. Quindi definisce un automorfismo $\sigma_a$ di $X$ che fissa entrambe le origini. Lo scambio delle due rette è un automorfismo $\tau$ di ordine $2$. Abbiamo $\sigma_a\tau = \tau\sigma_a$, e $\tau$ non è un $\sigma_a$. Quindi questi automorfismi formano un gruppo isomorfo a $k^\times \times \mathbb{Z}/2$.

Sia $\sigma$ un automorfismo $k$-lineare. Induce un automorfismo $k$-lineare di $\Gamma(X, \mathcal{O}_X) = k[t]$, quindi $t \mapsto at + b$ con $a \in k^\times$ e $b \in k$. Questo automorfismo della retta rispetta l'insieme dei punti nei quali $u$ non è iniettiva. L'unico punto di questo tipo è $t = 0$, quindi $b = 0$. Sostituisci $\sigma$ con la sua composizione con $\sigma_a^{-1}$ e ottieni $u \circ \sigma = u$. Allora $\sigma$ permuta le due origini. Dopo composizione con $\tau$, se necessario, fissa entrambe. Fuori dalle origini $u$ è iniettiva, quindi $\sigma$ fissa tutti i punti e manda $X_1$ e $X_2$ in sé. La restrizione di $u$ a $X_i$ è un isomorfismo, quindi $u \circ \sigma = u$ dà $\sigma|_{X_i} = \mathrm{id}$. Quindi $\sigma = \mathrm{id}$.
:::

::: solution exr:schm-no-closed-point
1. Sia $X \ne \varnothing$ quasicompatto. Scrivi $X = U_1 \cup \dots \cup U_r$ con aperti affini e scegli $r$ il più piccolo possibile. Allora $r \ge 1$ e il chiuso $Z = X \setminus (U_2 \cup \dots \cup U_r)$ è non vuoto. Sta in $U_1$ ed è un chiuso non vuoto dello schema affine $U_1$. Quindi è $V(J)$ per un ideale $J \ne \mathcal{O}_X(U_1)$ e contiene un ideale massimale, un punto $x$ che è chiuso in $U_1$. Allora $x$ è chiuso in $Z$ e $Z$ è chiuso in $X$. Quindi $x$ è chiuso in $X$.
2. L'ordine su $G$ è un ordine totale compatibile con l'addizione. Ogni monomio $x^\alpha$ negli $x_i$ ha un esponente $\alpha \in G$. Per un polinomio $f \ne 0$ sia $v(f)$ l'esponente più piccolo di un monomio che compare in $f$. Siano $x^\alpha$ e $x^\beta$ i monomi più piccoli in $f$ e $g$. Per tutte le altre coppie di monomi $x^{\alpha'}$, $x^{\beta'}$ in $f$ e $g$ si ha $\alpha' + \beta' > \alpha + \beta$. Quindi $x^{\alpha + \beta}$ compare in $fg$ ed è quello più piccolo. Questo dà $v(fg) = v(f) + v(g)$. Un monomio di $f + g$ compare in $f$ oppure in $g$, quindi $v(f + g) \ge \min(v(f), v(g))$. Ora poni $v(f/g) = v(f) - v(g)$. Questa è ben definita per la prima regola. La seconda regola per le frazioni segue prendendo un denominatore comune. Quindi $v$ è una valutazione e $v(x_i)$ è l'$i$-esimo vettore unitario.
3. $V$ è formato da $0$ e dagli elementi con $v \ge 0$. È un anello di valutazione e $\mathfrak{m}$ è formato da $0$ e dagli elementi con $v > 0$. Per $n \ge 0$ sia $\tau_n : G \to \mathbb{Z}^n$ l'applicazione che prende le prime $n$ componenti e ordina $\mathbb{Z}^n$ lessicograficamente. Se $\alpha \ge 0$, allora $\tau_n(\alpha) \ge 0$. Poni
$$ \mathfrak{p}_n = \{0\} \cup \{ c \in V : c \ne 0, \ \tau_n(v(c)) > 0 \} . $$
   Questo è un ideale: per $c, d \in \mathfrak{p}_n$ e $e \in V$ le prime $n$ componenti di $v(ce)$ e di $v(c + d)$ sono positive in $\mathbb{Z}^n$ oppure l'elemento è $0$. È un ideale primo: se $c$ e $d$ non vi appartengono, allora $\tau_n(v(c)) = \tau_n(v(d)) = 0$, quindi $\tau_n(v(cd)) = 0$, e $1$ non vi appartiene. L'elemento $x_{n+1}$ sta in $\mathfrak{p}_{n+1}$ ma non in $\mathfrak{p}_n$. Quindi
$$ 0 = \mathfrak{p}_0 \subsetneq \mathfrak{p}_1 \subsetneq \mathfrak{p}_2 \subsetneq \cdots , \qquad \bigcup_n \mathfrak{p}_n = \mathfrak{m} . $$
   L'ultima uguaglianza vale perché un $\alpha \in G$ positivo ha la sua prima componente non nulla in una qualche posizione $n$, e allora $\tau_n(\alpha) > 0$. Nessun $\mathfrak{p}_n$ è $\mathfrak{m}$, poiché la catena non si interrompe.

Sia $U = \operatorname{Spec} V \setminus \{\mathfrak{m}\}$. È aperto, poiché $\mathfrak{m}$ è un punto chiuso, quindi è uno schema e contiene il punto $(0)$. Sia $\mathfrak{q}$ un punto di $U$. Allora $\mathfrak{q} \subsetneq \mathfrak{m}$, quindi esiste un elemento $c \in \mathfrak{m} \setminus \mathfrak{q}$ e $c \in \mathfrak{p}_n$ per qualche $n$. Quindi $\mathfrak{p}_n \not\subseteq \mathfrak{q}$. Gli ideali di un anello di valutazione formano una catena (@prop:dede-valuation-local), quindi $\mathfrak{q} \subsetneq \mathfrak{p}_n$. Il punto $\mathfrak{p}_n$ appartiene a $U$ e alla chiusura di $\mathfrak{q}$, e non è $\mathfrak{q}$. Quindi $\mathfrak{q}$ non è chiuso in $U$. Per la parte 1, $U$ non è quasicompatto.
:::

::: solution exr:schm-count
1. La funzione `Points` in `examples/G13/gluing/gluing.go` è l'@alg:schm-points. Il suo test confronta il numero di vettori con la formula del prodotto per tutti i $m \le 100$ e $n = 1, 2$, e tutti sono uguali. La somma su tutti i $m \le 100$ è $7664$ per $\mathbb{P}^1$ e $592151$ per $\mathbb{P}^2$.
2. Per $m = 90 = 2 \cdot 9 \cdot 5$ ci sono $3 \cdot 12 \cdot 6 = 216$ punti, ed è questo il numero massimo. Il numero è $m \prod_{p \mid m}(1 + 1/p)$, quindi è grande quando $m$ è grande e ha molti piccoli fattori primi.
3. Per $m \ge 2$ i vettori $(1, b)$ e $(0, 1)$ danno $m + 1$ punti distinti. Quindi per avere $12$ punti serve $m \le 11$. Il programma trova $m = 6, 8, 9, 11$. La formula dà $3 \cdot 4$, $4 \cdot 3$, $3 \cdot 4$ e $12$.
:::

::: solution exr:schm-lean
In Mathlib un aperto affine ha tipo `IsAffineOpen U`, che afferma che lo schema `U` è affine. Se $U$ è tutto lo spazio, allora questo schema è isomorfo a $X$ per `Scheme.topIso`, e uno schema isomorfo a uno schema affine è affine.

```lean
import Mathlib.AlgebraicGeometry.AffineScheme

open AlgebraicGeometry in
example (X : Scheme) (U : X.Opens) (hU : IsAffineOpen U) (h : U = ⊤) :
    IsAffine X := by
  subst h
  have : IsAffine (⊤ : X.Opens) := hU
  exact .of_isIso X.topIso.inv
```
```
:::
