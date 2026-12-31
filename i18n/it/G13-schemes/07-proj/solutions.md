---
title: Soluzioni
source: content/G13-schemes/07-proj/solutions.md
source_hash: "3166b081"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:prj-opening
1. $(6 : 4 : 3)$ e $(2 : -3)$.
2. Le riduzioni sono uguali esattamente quando $15 \cdot 1 = 0$ in $\mathbb{F}_p$, quindi per $p = 3$ e $p = 5$.
3. La prima è una funzione su $x_1 \ne 0$. La seconda ha gradi diversi e non è una funzione su alcun aperto non vuoto. La terza è una funzione su $x_0x_1 \ne 0$.
4. $4(1 + 1 + 2 + 2 + 4) = 40$.
:::

::: answer chk:prj-proj
1. $S_{(x)} = k[y/x^2]$ e $S_{(y)} = k[x^2/y]$. Il secondo non è $k[x/y]$, poiché $x/y$ ha grado $-1$.
2. In $S_x$ si ha $xy = 0$, quindi $y = 0$. Quindi $S_{(x)} = \mathbb{Z}$, e allo stesso modo $S_{(y)} = \mathbb{Z}$. L'intersezione è $D_+(xy) = \emptyset$. Quindi lo schema è formato da due copie disgiunte di $\operatorname{Spec}\mathbb{Z}$.
3. La frazione $a^d/f^n$ ha grado $0$ per ogni $a \in S_n$. Con $d = 0$ essa è $1/f^n$ e non dice nulla su $a$. Con $d \ge 1$ anche ogni $\mathfrak{p} \in D_+(f)$ è un punto di $\operatorname{Proj}$, perché $f \in S_+$.
4. Entrambi sono $\operatorname{Spec} A$. Si ha $\operatorname{Proj} S_\bullet = D_+(x)$ con anello $S_{(x)} = A$. L'ideale $T_+$ di $T_\bullet$ è $(x^2, x^3)$, e $D_+(x^2) = D_+(x^3)$. Quindi $\operatorname{Proj} T_\bullet = D_+(x^2)$ con anello $A$. L'inclusione $T_\bullet \to S_\bullet$ induce l'isomorfismo.
:::

::: answer chk:prj-examples
1. L'ideale è saturato. Se $z^Na \in (x^2, xy)$, allora $a \in (x^2, xy)$, perché $z$ non compare nei generatori. Quindi qui l'ideale e $(x)$ definiscono sottoschemi diversi di $\mathbb{P}^2$. Nel punto $(0 : 0 : 1)$ il primo ha una funzione nilpotente. Nell'@ex:prj-two-ideals non c'è la variabile $z$, e la differenza è nell'origine, fuori da $\operatorname{Proj}$.
2. Gli ideali $I$ con $S_+^N \subseteq I$ per qualche $N$: il sottoschema vuoto è definito dall'ideale $S_\bullet$, e $I^{\mathrm{sat}} = S_\bullet$ significa $1 \in I^{\mathrm{sat}}$.
3. L'ideale $(\ell_1\ell_2)$. È saturato, poiché $x^Na$ e $y^Na$ possono essere tutti e due divisibili per $\ell_1\ell_2$ solo se lo è $a$. Su ogni pezzo $D_+(\ell)$ esso dà l'ideale dei due punti, o di uno di essi.
4. È $\mathbb{P}^n_A$. I gradi che compaiono sono i multipli di $d$, e $S_\bullet^{(d)}$ è l'anello dei polinomi con tutte le variabili di grado $1$. Usa la @prop:prj-veronese.
:::

::: answer chk:prj-functorial
1. È $(s : t) \mapsto (s^2 : st : t^2)$ con $U = \mathbb{P}^1_k$, perché nessun primo omogeneo diverso da $(s, t)$ contiene $s^2$ e $t^2$. L'immagine è $V_+(x_0x_2 - x_1^2)$, poiché il nucleo è generato da questa forma.
2. Su $\mathbb{F}_2$ la forma è $(x + y)^2$, e su $\mathbb{F}_5$ è $x^2$. Entrambe le fibre sono un punto con funzioni nilpotenti, con anello $\mathbb{F}_p[u]/(u^2)$. Su $\mathbb{F}_3$ la forma è $x^2 + y^2$, che è irriducibile, e la fibra è un punto con campo residuo $\mathbb{F}_9$. Su $\mathbb{F}_{11}$ si ha $5 = 4^2$, e la fibra è formata dai due punti $(4 : 1)$ e $(-4 : 1)$.
3. $S_0 = \mathbb{Z}$. Su $\mathbb{F}_2$ l'anello graduato è $\mathbb{F}_2[x, y]$, e la fibra è $\mathbb{P}^1_{\mathbb{F}_2}$. Per tutti gli altri primi e su $(0)$ il numero $2$ è invertibile, quindi $x = y = 0$ e la fibra è vuota.
4. Su ogni retta per $(0 : 0 : 1)$ la proiezione è costante, e rette diverse hanno valori diversi. Su una retta $\mathbb{P}^1_k$ un'estensione ha lo stesso valore al centro che sul resto della retta, perché $\mathbb{P}^1_k$ è separato. Quindi il centro dovrebbe avere due valori diversi.
:::

::: answer chk:prj-proper
1. Su $\mathbb{Z}_{(2)}$ si divide per $6$, che ha il valore minimo $1$: $(2/3 : 1 : 5/3)$. Su $\mathbb{Z}_{(3)}$ il valore minimo è $0$ e $(4 : 6 : 10)$ è già un sollevamento. Il vettore $(2 : 3 : 5)$ è unimodulare su entrambi.
2. La matrice è diagonale con elementi $t$ e $1$, quindi $J_1 = (t)$. Abbiamo $x \cdot t$ e $y \cdot t$ in $I$. Modulo $y$ l'ideale $I$ diventa $(tx)$ in $k[t][x]$, quindi nessun $c \in k[t]$ fuori da $(t)$ soddisfa $cx^m \in I$. Quindi l'intersezione è $(t)$ e l'immagine è il punto $t = 0$.
3. È un quoziente di $S_m$, e $S_m$ è generato da un numero finito di monomi.
4. Per i punti dove $b^2 - 4ac = 0$. In caratteristica diversa da $2$ uno zero comune è uno zero doppio della forma, oppure la forma è $0$. In caratteristica $2$ le ultime due forme sono $by$ e $bx$. Se $b \ne 0$, non hanno uno zero comune. Se $b = 0$, allora $ax^2 + cy^2$ ha uno zero in un'estensione, quindi la fibra non è vuota. Qui $b^2 - 4ac = b^2$, quindi la risposta è la stessa.
:::

::: answer chk:prj-projective
1. I morfismi proiettivi sono propri per il @thm:prj-projective-proper, e $\mathbb{A}^1_S \to S$ non è proprio per $S \ne \emptyset$ (@prop:vlc-finite-proper).
2. Tre, i minori $2 \times 2$ di una matrice $2 \times 3$.
3. Sì. La composizione $Z \to X \to \mathbb{P}^n_S$ è un'immersione chiusa.
4. No. È $\operatorname{Spec} k[x] = \mathbb{A}^1_k$, che è proiettivo su $S_0 = k[x]$ ma non proprio su $k$. Nel @cor:prj-projective-affine l'omomorfismo $A \to S_0$ deve essere suriettivo.
:::

::: answer chk:prj-blow-up
1. Per $f = x^2$ il pezzo è $k[x, y, y^2/x^2] = k[x, y, w]/(wx^2 - y^2)$. L'ideale di $E$ è $(x^2)$, e resta $k[x, y, w]/(x^2, y^2)$. L'altro pezzo è lo stesso con $x$ e $y$ scambiati. Le derivate parziali $2wx$, $-2y$, $x^2$ di $wx^2 - y^2$ sono tutte $0$ sulla retta $x = y = 0$. Quindi ogni pezzo è singolare lungo una retta.
2. Il primo è vuoto, perché l'ideale è $0$ e $A[It] = A$. Il secondo è $X$, perché l'ideale è $A$ e $\operatorname{Proj} A[t] = \operatorname{Spec} A$.
3. Con $y = xt$ l'equazione è $x^2(t^2 - x) = 0$, e la trasformata stretta è la parabola $x = t^2$. Con $x = sy$ si ha $y^2(1 - s^3y) = 0$, e la trasformata stretta è $s^3y = 1$. Non incontra $E$ in questo pezzo.
4. Prima dello scoppiamento $x = 5$, $x = 10$ e $x = 30$ passano per il punto, e $x = 6$ no. Dopo, i valori di $c/5$ modulo $5$ sono $1$, $2$ e $1$. Quindi $x = 5$ e $x = 30$ si incontrano ancora, poiché $30 \equiv 5$ modulo $25$, e $x = 10$ è separato da essi.
:::

::: answer chk:prj-chow
1. È quasi-proiettivo, come parte aperta di $\mathbb{P}^1_k$. È $\mathbb{A}^1_k$, che non è proprio, quindi non è proiettivo.
2. $U = X$. Il morfismo $U \to X$ è proprio, perché $U$ è proprio e $X$ è separato su $k$. Quindi $U$ è chiuso, aperto e non vuoto.
3. $X' = X$ e $\pi = \mathrm{id}$, con $U = X$.
4. La seconda. In $p_2$ anche $L_1$ si spezza in $M_2$ e una retta della famiglia $L_2$, quindi $\deg L_1 = \deg M_2 + \deg L_2$. Non c'è contraddizione. Si può dimostrare con fibrati in rette ampi (Capitolo 9) che questo schema è proiettivo.
:::

::: answer chk:prj-computing
1. $d = 5$ dà $z = (0, -6, 20)$. Il massimo comun divisore è $2$ e la prima componente non nulla è negativa, quindi $g = -2$. Il risultato è $(0 : 3 : -10)$.
2. Poiché $x^2 \in I$, si ha $(I : x^\infty) = k[x, y]$. Poiché $yx \in I$ e $I \subseteq (x)$, si ha $(I : y^\infty) = (x)$. L'intersezione è $(x)$.
3. Dà la base $\{1\}$. Ogni primo omogeneo che contiene $x^3$ e $y^5$ contiene $S_+$, quindi il sottoschema è vuoto.
4. Per nessuno. Gli ideali $I$ e $S_+I$ hanno la stessa saturazione per ogni $I$, perché $S_+^Na \subseteq I$ implica $S_+^{N + 1}a \subseteq S_+I$.
:::

## Esercizi

::: solution exr:prj-clear
Moltiplica per $12$ e ottieni $(9 : 10 : 12)$, con massimo comun divisore $1$. Una coordinata diventa $0$ modulo $2$, $3$ e $5$. Le riduzioni sono $(1 : 0 : 0)$ modulo $2$, $(0 : 1 : 0)$ modulo $3$ e $(4 : 0 : 2) = (2 : 0 : 1)$ modulo $5$.
:::

::: solution exr:prj-point
L'ideale $S_+ = (x)$ è generato da $x$, quindi $\operatorname{Proj} S_\bullet = D_+(x)$. Per $k[x]$ gli elementi di grado $0$ in $k[x, x^{-1}]$ sono le costanti. Quindi $\operatorname{Proj} k[x] = \operatorname{Spec} k$, un punto. In $k[x]/(x^2)$ l'elemento $x$ è nilpotente, quindi $D_+(x) = \emptyset$ e $\operatorname{Proj} k[x]/(x^2) = \emptyset$.
:::

::: solution exr:prj-conic-pieces
Su $D_+(x)$ poni $a = y/x$. Allora $z/x = a^2$ e l'anello è $A[a]$. Su $D_+(z)$ poni $b = y/z$. L'anello è $A[b]$, con $x/z = b^2$. Su $D_+(y)$ si ha $(x/y)(z/y) = 1$, quindi con $c = x/y$ l'anello è $A[c, c^{-1}]$.

Un primo omogeneo che contiene $x$ e $z$ contiene $y^2$, quindi $D_+(x)$ e $D_+(z)$ ricoprono $C$. Abbiamo $c = 1/a = b$. Quindi $D_+(y)$ è la parte $a \ne 0$ della prima retta e $b \ne 0$ della seconda, ed è incollata mediante $b = 1/a$. Questa è $\mathbb{P}^1_A$.
:::

::: solution exr:prj-irrelevant
Qui $S_+ = (x, y)$, e i punti di $\operatorname{Proj}$ sono i primi omogenei che non contengono $S_+$. Un primo omogeneo $\mathfrak{p}$ che contiene $(x, y)$ coincide con esso, perché $(x, y)$ è un ideale massimale. È omogeneo e primo, poiché il quoziente è $k$.

Per $A[x, y]$ un ideale omogeneo $\mathfrak{p}$ che contiene $S_+$ è $\mathfrak{a} \oplus S_+$ con l'ideale $\mathfrak{a} = \mathfrak{p} \cap A$. Il quoziente è $A/\mathfrak{a}$. Quindi gli ideali esclusi sono quelli della forma $\mathfrak{a} \oplus S_+$ con $\mathfrak{a}$ primo di $A$. Formano il chiuso $V(S_+) \cong \operatorname{Spec} A$ in $\mathbb{A}^2_A$, l'origine sopra ogni punto di $\operatorname{Spec} A$.
:::

::: solution exr:prj-intersection
1. Per un primo $\mathfrak{p}$ si ha $fg \notin \mathfrak{p}$ esattamente quando $f \notin \mathfrak{p}$ e $g \notin \mathfrak{p}$.
2. Se $\mathfrak{p}$ contiene $f$ e $g$, allora contiene $f + g$. Questa è l'affermazione per i complementari. In $k[x, y]$ con $f = x$ e $g = y$ l'unione è tutto $\mathbb{P}^1_k$, e $D_+(x + y)$ esclude il punto $(1 : -1)$.
:::

::: solution exr:prj-empty
Se tutti gli elementi di $S_+$ sono nilpotenti, allora ogni primo contiene $S_+$ e $\operatorname{Proj} S_\bullet$ è vuoto. Viceversa, supponilo vuoto e sia $g \in S_+$ omogeneo. Allora $V_+(0) = \emptyset \subseteq V_+(g)$, e il @lem:prj-radical con $I = 0$ dà $g^N = 0$. Un elemento generale di $S_+$ è una somma finita di elementi omogenei di $S_+$. Questi sono nilpotenti, e lo è anche la somma.

Come esempio prendi $S_\bullet = k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$ con tutti gli $x_i$ di grado $1$. Ciascun $x_i$ è nilpotente, quindi ogni elemento di $S_+$ lo è. Ma $x_1x_2 \cdots x_N \ne 0$ per ogni $N$, quindi $S_+^N \ne 0$.
:::

::: solution exr:prj-p112
Siano $u, v, w$ di grado $1, 1, 2$. I pezzi $D_+(u) = \operatorname{Spec} k[v/u, w/u^2]$ e $D_+(v)$ sono piani. In ogni punto chiuso di un piano $\mathfrak{m}/\mathfrak{m}^2$ ha dimensione $2$. L'unico punto fuori da questi pezzi è $q = (0 : 0 : 1)$.

Questo punto appartiene a $D_+(w)$, il cui anello è $B = k[a, b, c]/(ac - b^2)$ con $a = u^2/w$, $b = uv/w$ e $c = v^2/w$ (la dimostrazione della @prop:prj-weighted). In $q$ si ha $a = b = c = 0$, quindi $\mathfrak{m}_q = (a, b, c)$. La relazione $ac - b^2$ non ha termini di grado $0$ e $1$, quindi $\mathfrak{m}_q/\mathfrak{m}_q^2$ ha base $a, b, c$ e dimensione $3$. La caratteristica non è stata usata.
:::

::: solution exr:prj-saturate
Abbiamo $I = xy \cdot (x, y) = S_+ \cdot (xy)$. Quindi $(xy) \subseteq I^{\mathrm{sat}}$. Se $x^Na$ e $y^Na$ stanno in $I \subseteq (xy)$, allora $y$ divide $x^Na$ e $x$ divide $y^Na$. Perciò $x$ e $y$ dividono $a$, e $a \in (xy)$. Quindi $I^{\mathrm{sat}} = (xy)$. L'unica forma che manca in $I$ a meno di un fattore è $xy$, di grado $2$, e gli ideali coincidono in tutti i gradi $m \ge 3$. Il sottoschema è formato dai due punti ridotti $(0 : 1)$ e $(1 : 0)$.
:::

::: solution exr:prj-product
Siano $X \to \mathbb{P}^m_S$ e $Y \to \mathbb{P}^n_S$ immersioni chiuse. La composizione
$$ X \times_S Y \to \mathbb{P}^m_S \times_S Y \to \mathbb{P}^m_S \times_S \mathbb{P}^n_S \xrightarrow{\ \sigma\ } \mathbb{P}^N_S $$
è formata da due cambi di base di immersioni chiuse e dall'embedding di Segre della @prop:prj-segre. Quindi è un'immersione chiusa.

Nell'esempio l'equazione è $x_0x_1 = 0$. Sul prodotto la moltiplichiamo per $y_0^2$, $y_0y_1$ e $y_1^2$. Si ottengono $z_{00}z_{10} = 0$, $z_{00}z_{11} = 0$ e $z_{01}z_{11} = 0$, insieme a $z_{00}z_{11} = z_{01}z_{10}$. Queste sono le equazioni giuste: sul pezzo dove $x_i \ne 0$, $y_j \ne 0$ una delle tre è $x_0x_1y_j^2$, e dà $x_0x_1/x_i^2 = 0$. L'immagine è l'unione delle due rette disgiunte $z_{00} = z_{01} = 0$ e $z_{10} = z_{11} = 0$.
:::

::: solution exr:prj-segre-product
Sia $f \in S_1$ e $g \in T_1$. Ogni elemento di $S_{(f)}$ è della forma $a/f^n$ con $a \in S_n$. Quindi $S_{(f)}$ è il limite diretto di $S_0 \to S_1 \to S_2 \to \cdots$, dove ogni applicazione è la moltiplicazione per $f$. Allo stesso modo $T_{(g)}$ è il limite diretto dei $T_n$ con moltiplicazione per $g$, e $R_{(f \otimes g)}$ è il limite diretto degli $S_n \otimes_A T_n$ con moltiplicazione per $f \otimes g$. Il prodotto tensoriale commuta con i limiti diretti, e le coppie $(n, n)$ sono sufficienti per un limite su coppie $(m, n)$. Quindi
$$ S_{(f)} \otimes_A T_{(g)} \cong R_{(f \otimes g)} , \qquad \frac{a}{f^n} \otimes \frac{b}{g^n} \mapsto \frac{a \otimes b}{(f \otimes g)^n} . $$
Questo è un isomorfismo di anelli, e rispetta le applicazioni di localizzazione.

L'anello $R_\bullet$ è generato su $A$ dai prodotti $f \otimes g$ con $f \in S_1$ e $g \in T_1$, perché $S_n$ e $T_n$ sono generati da prodotti di $n$ elementi di grado $1$. Quindi gli insiemi $D_+(f \otimes g)$ ricoprono $\operatorname{Proj} R_\bullet$. I prodotti $D_+(f) \times D_+(g)$ ricoprono il prodotto fibrato. Gli isomorfismi si incollano: su una seconda coppia $f', g'$ le intersezioni sono date dall'invertire $f'/f \otimes 1$ e $1 \otimes g'/g$ da una parte e il loro prodotto $(f' \otimes g')/(f \otimes g)$ dall'altra. Il prodotto di due elementi è invertibile esattamente quando entrambi lo sono.
:::

::: solution exr:prj-graph
Sia $X \to \mathbb{P}^n_k$ un'immersione chiusa. Lo schema $Y$ è separato su $k$, quindi il grafico $\Gamma_u : X \to X \times_k Y$ è un'immersione chiusa (@prop:vlc-graph). Il cambio di base $X \times_k Y \to \mathbb{P}^n_k \times_k Y = \mathbb{P}^n_Y$ è anch'esso un'immersione chiusa. Quindi la composizione $X \to \mathbb{P}^n_Y$ è un'immersione chiusa, e con la proiezione su $Y$ essa dà $u$. Abbiamo usato solo che $Y$ è separato su $k$. La stessa dimostrazione funziona su ogni schema di base $S$ al posto di $k$.
:::

::: solution exr:prj-p23
Sia $S_\bullet = A[x, y]$ con i gradi $2$ e $3$, e prendi $d = 6$. Un monomio $x^ay^b$ ha un grado divisibile per $6$ esattamente quando $6 \mid 2a + 3b$. Allora $3 \mid a$ e $2 \mid b$, e il viceversa è anch'esso vero. Quindi $S_\bullet^{(6)} = A[x^3, y^2]$, un anello di polinomi in due variabili di grado $1$. Per la @prop:prj-veronese otteniamo $\mathbb{P}_A(2, 3) \cong \operatorname{Proj} A[x^3, y^2] = \mathbb{P}^1_A$.
:::

::: solution exr:prj-finite
Siano $b_1, \dots, b_r$ generatori di $B$ come $A$-algebra. L'omomorfismo suriettivo $A[t_1, \dots, t_r] \to B$ induce un'immersione chiusa $\operatorname{Spec} B \to \mathbb{A}^r_A = D_+(x_0) \subset \mathbb{P}^r_A$. Quindi $\operatorname{Spec} B$ è quasi-proiettivo su $A$. È proprio, perché $B$ è finito (@prop:vlc-finite-proper). Per la @prop:prj-quasi-proper è proiettivo.

*Con equazioni.* Sia $I$ l'ideale di $A[x_0, \dots, x_r]$ generato dalle forme $F$ con $F(1, b_1, \dots, b_r) = 0$. Allora $I_{(0)}$ è il nucleo di $A[t_1, \dots, t_r] \to B$, poiché ogni polinomio nei $t_j = x_j/x_0$ è $F/x_0^m$ con una forma $F$. Quindi la parte $D_+(x_0)$ di $Z = \operatorname{Proj} A[x_0, \dots, x_r]/I$ è $\operatorname{Spec} B$. Ciascun $b_j$ è intero su $A$, con un'equazione $b_j^m + c_1b_j^{m - 1} + \dots + c_m = 0$. Perciò
$$ x_j^m + c_1x_0x_j^{m - 1} + \dots + c_mx_0^m \in I . $$
Un primo omogeneo che contiene $I$ e $x_0$ contiene $x_j^m$ per ogni $j$, quindi contiene $S_+$. Quindi $Z$ non ha punti con $x_0 = 0$, e $Z = \operatorname{Spec} B$.
:::

::: solution exr:prj-principal
L'ideale è generato da un elemento, quindi $\operatorname{Bl} = D_+(ft)$ è lo spettro di $A[I/f]$ (@prop:prj-blow-up-pieces). Le frazioni $a/f$ con $a \in (f)$ sono le immagini di elementi di $A$. Quindi $A[I/f]$ è l'immagine di $A \to A_f$. Se $f$ non è un divisore dello zero, questa coincide con $A$.

In $A = k[x, y]/(xy)$ il nucleo di $A \to A_x$ è formato dagli elementi annullati da una potenza di $x$. Questo è l'ideale $(y)$. Quindi lo scoppiamento è $\operatorname{Spec} k[x]$, una delle due rette. L'altra retta, su cui $x = 0$, scompare.
:::

::: solution exr:prj-hilbert
1. Due ideali che definiscono $Z$ coincidono in tutti i gradi sufficientemente grandi, per la parte 3 del @thm:prj-saturation, poiché $S_0 = k$ è noetheriano. Quindi le dimensioni dei quozienti coincidono lì, e queste determinano il polinomio.
2. *Il polinomio di una forma.* Per una forma $F \ne 0$ di grado $d$, la moltiplicazione per $F$ è iniettiva. Quindi $\dim (S_\bullet/(F))_n = (n + 1) - (n - d + 1) = d$ per $n \ge d$.

*Iniettiva.* L'ideale $(F)$ è saturato: se $F$ divide $x^Na$ e $y^Na$, allora $F$ divide $a$, perché $x^N$ e $y^N$ non hanno fattore comune. Quindi il sottoschema determina $(F)$, e $(F)$ determina $F$ a meno di un fattore in $k^\times$.

*Suriettiva.* Sia $P_Z = d$ e sia $I$ l'ideale saturato di $Z$. Per $I = 0$ il polinomio è $n + 1$, quindi $I \ne 0$. Sia $F$ il massimo comun divisore delle forme in $I$. È una forma, perché i fattori di forme sono forme. Allora $I = F \cdot I'$ con un ideale omogeneo $I'$ le cui forme non hanno un fattore comune. Mostriamo che $V_+(I')$ è vuoto. Su $D_+(y)$ l'anello è $k[u]$ con $u = x/y$, e $I'_{(y)}$ è generato dai polinomi $G(u, 1)$ per le forme $G \in I'$. Un fattore comune di grado positivo darebbe un fattore comune delle forme $G$. Quindi non ce n'è e l'ideale è $k[u]$. Su $D_+(x)$ il ragionamento è lo stesso.

Per il @lem:prj-radical una potenza di $x$ e una potenza di $y$ stanno in $I'$. Quindi $x^NF$ e $y^NF$ stanno in $I$ per un $N$ sufficientemente grande, e $F \in I^{\mathrm{sat}} = I$. Quindi $I = (F)$. Per il primo passo $\deg F = d$.
:::

::: solution exr:prj-chow
*Piano.* Ricopri $X$ con un numero finito di aperti affini $U_i$ e prendi la chiusura di ciascuno in uno spazio proiettivo. Sull'intersezione $U$ tutte queste immersioni sono definite insieme. Lo schema $X'$ è la chiusura del grafico di $U \to P$, dove $P$ è il prodotto delle chiusure. Il punto principale è che $X' \to P$ è un'immersione.

*I pezzi.* Tutti gli schemi qui sono di tipo finito su $S$. Quindi sono noetheriani, e i morfismi tra loro sono quasicompatti, come richiede la @prop:fpr-image. Lo schema $X$ ha un ricoprimento finito con aperti affini non vuoti $U_1, \dots, U_r$ tali che $U_i$ vada in un aperto affine $V_i \subseteq S$. Per il tipo finito $U_i$ è un sottoschema chiuso di qualche $\mathbb{A}^{n_i}_{V_i}$, che è aperto in $\mathbb{P}^{n_i}_S$. Quindi $U_i \to \mathbb{P}^{n_i}_S$ è un'immersione. Sia $P_i$ la sua immagine schematica (@prop:fpr-image). Sopra l'aperto $\mathbb{A}^{n_i}_{V_i}$ l'immagine è $U_i$ stesso, quindi $U_i$ è un sottoschema aperto di $P_i$. Lo schema $P_i$ è ridotto ed è proiettivo su $S$.

Sia $U = U_1 \cap \dots \cap U_r$. È aperto e non vuoto, poiché $X$ è irriducibile. Sia $P = P_1 \times_S \dots \times_S P_r$. Per l'@exr:prj-product è proiettivo su $S$. L'inclusione $U \to X$ e le inclusioni $U \to U_i \to P_i$ definiscono un morfismo $h : U \to X \times_S P$. Sia $X'$ la sua immagine schematica, con le proiezioni $\pi : X' \to X$ e $q : X' \to P$. Poiché $U$ è integro, $X'$ è ridotto, ed è irriducibile in quanto chiusura dell'immagine di $U$. Quindi $X'$ è integro.

*Il morfismo $\pi$.* La proiezione $X \times_S P \to X$ è proiettiva come cambio di base di $P \to S$, e $X'$ è chiuso in $X \times_S P$. Quindi $\pi$ è proiettivo. Su $U$ lo schema $X'$ è l'immagine schematica di $U \to U \times_S P$. Questo è il grafico del morfismo $U \to P$, un'immersione chiusa, perché $P$ è separato su $S$ (@prop:vlc-graph). Quindi $\pi^{-1}(U) \cong U$. L'immagine di $\pi$ è chiusa, poiché $\pi$ è proprio, e contiene l'insieme denso $U$. Quindi $\pi$ è suriettivo.

*Il morfismo $q$.* Sia $P_i^\circ \subseteq P$ la controimmagine di $U_i$ con la proiezione $\mathrm{pr}_i : P \to P_i$. È aperto. Sia $X'_i = \pi^{-1}(U_i)$. Su $X'_i$ ci sono due morfismi verso $P_i$, cioè $\mathrm{pr}_i \circ q$ e $\pi$ composto con l'inclusione $U_i \subseteq P_i$. Coincidono sull'aperto denso $U$, poiché lo schema $X'_i$ è ridotto e $P_i$ è separato su $S$. Quindi sono uguali (@prop:vlc-agree), e $q(X'_i) \subseteq P_i^\circ$. Gli $X'_i$ ricoprono $X'$, quindi gli insiemi $W_i = q^{-1}(P_i^\circ) \supseteq X'_i$ ricoprono anch'essi $X'$.

Sia $g_i : P_i^\circ \to U_i \to X$ la proiezione seguita dall'inclusione. Su $W_i$ i morfismi $g_i \circ q$ e $\pi$ verso $X$ coincidono su $U$. Poiché $X$ è separato su $S$, sono uguali. Quindi il sottoschema chiuso $W_i$ di $X \times_S P_i^\circ$ è contenuto nel sottoschema su cui la proiezione verso $X$ coincide con $g_i$. Questo è il grafico di $g_i$ con i fattori scambiati. È chiuso in $X \times_S P_i^\circ$ e la proiezione verso $P_i^\circ$ lo manda isomorficamente su $P_i^\circ$. Perciò $W_i \to P_i^\circ$ è un'immersione chiusa.

Quindi $q$ è un'immersione chiusa nell'aperto $P_1^\circ \cup \dots \cup P_r^\circ$ di $P$, ed è un'immersione. Con un'immersione chiusa $P \to \mathbb{P}^N_S$ si ottiene un'immersione $X' \to \mathbb{P}^N_S$ su $S$ (@prop:fpr-immersions, parte 3, per l'immersione aperta e l'immersione chiusa $P \to \mathbb{P}^N_S$). È quasicompatta, poiché $X'$ è noetheriano. Quindi $X'$ è quasi-proiettivo su $S$.

*Il caso proprio.* Se $X$ è proprio su $S$, allora anche $X'$ lo è, perché $\pi$ è proprio. Per la @prop:prj-quasi-proper è proiettivo su $S$.
:::

::: solution exr:prj-compute
Siano $\ell_0, \ell_1, \ell_2$ le tre forme lineari. Il pullback di una forma $G$ di grado $d$ in $y_0, y_1, y_2$ è $G(\ell_0, \ell_1, \ell_2)$ in $(s^3 : s^2t : st^2 : t^3)$. È $0$ come polinomio in $s$ e $t$ esattamente quando $G(\ell_0, \ell_1, \ell_2) \in I$. Infatti modulo $I$ ogni monomio è uno tra $x_0^ax_3^b$, $x_0^ax_1x_3^b$ e $x_0^ax_2x_3^b$, e questi hanno immagini distinte $s^it^j$. Le forme di grado $d$ in $I$ sono generate dai prodotti dei tre generatori con i monomi di grado $d - 2$. Quindi le $G$ di grado $d$ sono il nucleo di un'applicazione lineare su $\mathbb{F}_p$. Il programma lavora con una singola matrice. Le sue righe sono i prodotti, ciascuno seguito da zeri, e poi le forme $m(\ell)$ per i monomi $m$ di grado $d$ nei $y_i$, ciascuna seguita da un versore che ricorda $m$. Nella forma a scalini, le righe che sono $0$ nella prima parte danno il nucleo.

```go file=examples/G13/proj/image.go region=image
// Image returns a basis of the forms G of degree d over F_p such that G(ls[0], ..., ls[r]) is in the ideal of the forms
// fs. The fs and the linear forms ls have n variables.
func Image(p, n int, fs, ls []Form, d int) []Form {
    basis, names := Monomials(n, d), Monomials(len(ls), d)
    // A row is the vector of a form of degree d in the x_i, followed by a vector in the monomials G.
    row := func(f Form) []int {
        v := make([]int, len(basis)+len(names))
        for i, m := range basis {
            v[i] = f[m]
        }
        return v
    }
    var rows [][]int
    for _, f := range fs {
        if d < degree(f) {
            continue
        }
        for _, m := range Monomials(n, d-degree(f)) {
            rows = append(rows, row(product(p, f, Form{m: 1})))
        }
    }
    for j, m := range names {
        g := Form{string(make([]byte, n)): 1}
        for i, e := range []byte(m) {
            for range e {
                g = product(p, g, ls[i])
            }
        }
        v := row(g)
        v[len(basis)+j] = 1
        rows = append(rows, v)
    }
    var out []Form
    for _, v := range echelon(p, rows) {
        if slices.ContainsFunc(v[:len(basis)], func(c int) bool { return c != 0 }) {
            continue
        }
        g := Form{}
        for j, c := range v[len(basis):] {
            if c != 0 {
                g[names[j]] = c
            }
        }
        out = append(out, g)
    }
    return out
}
```

Il risultato è lo stesso per $p = 7$, $p = 11$ e $p = 101$:

| centro | forme di grado $1$, $2$, $3$ | equazione dell'immagine | zeri in $\mathbb{P}^2(\mathbb{F}_p)$ | punti di $C(\mathbb{F}_p)$ |
|---|---|---|---|---|
| $(1 : 0 : 0 : 0)$ | $0$, $1$, $3$ | $y_0y_2 = y_1^2$ | $p + 1$ | $p$ |
| $(0 : 1 : 0 : 0)$ | $0$, $0$, $1$ | $y_0y_2^2 = y_1^3$ | $p + 1$ | $p + 1$ |
| $(1 : 0 : 0 : 1)$ | $0$, $0$, $1$ | $y_0y_1y_2 = y_0^3 - y_1^3$ | $p$ | $p$ |

A mano: i punti di $C$ sono $(s^3 : s^2t : st^2 : t^3)$. Il primo centro sta su $C$, e l'immagine degli altri è $(s^2 : st : t^2)$ con $t \ne 0$. La chiusura è una conica, e ha in più il punto $(1 : 0 : 0)$. Il secondo centro sta sulla retta tangente in $(1 : 0 : 0 : 0)$. L'immagine $(s^3 : st^2 : t^3)$ ha una cuspide in $(1 : 0 : 0)$, e l'applicazione è iniettiva. Il terzo centro sta sulla retta per $(1 : 0 : 0 : 0)$ e $(0 : 0 : 0 : 1)$. Questi due punti hanno la stessa immagine $(0 : 0 : 1)$, un nodo, quindi ci sono $p$ punti e non $p + 1$.
:::

::: solution exr:prj-lean
La proprietà si conserva per composizione e Mathlib lo sa come fatto sulla classe `IsProper` dei morfismi. Il secondo enunciato usa che `Proj` è proprio sullo spettro della parte di grado $0$. In Mathlib questo è un'istanza per algebre graduate di tipo finito.

```lean
import Mathlib.AlgebraicGeometry.ProjectiveSpectrum.Proper

open AlgebraicGeometry CategoryTheory

theorem isProper_of_closed_comp {X P S : Scheme} (i : X ⟶ P) (π : P ⟶ S)
    [IsClosedImmersion i] [IsProper π] : IsProper (i ≫ π) :=
  MorphismProperty.comp_mem _ i π inferInstance inferInstance

theorem isProper_closed_in_proj {σ A : Type*} [CommRing A] [SetLike σ A]
    [AddSubgroupClass σ A] (𝒜 : ℕ → σ) [GradedRing 𝒜] [Algebra.FiniteType (𝒜 0) A]
    {X : Scheme} (i : X ⟶ Proj 𝒜) [IsClosedImmersion i] :
    IsProper (i ≫ Proj.toSpecZero 𝒜) :=
  isProper_of_closed_comp i (Proj.toSpecZero 𝒜)
```
:::
