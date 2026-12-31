---
title: Il rivestimento universale e la classificazione
source: content/G5-algebraic-topology/04-covering-spaces/05-covr-classification.md
source_hash: "09e15417"
translator: agent
reviewed_by: ""
---

Questa sezione mostra che ogni sottogruppo di $\pi_1(X, x_0)$ viene da un rivestimento. Il passo principale è il sottogruppo $1$, cioè un rivestimento semplicemente connesso, costruito con le classi di cammini, con una condizione locale su $X$.

## Una condizione locale

::: definition def:covr-slsc (Spazio semilocalmente semplicemente connesso)
Uno spazio $X$ è **semilocalmente semplicemente connesso** quando ogni punto $x \in X$ ha un intorno $U$ tale che ogni laccio in $U$ in $x$ è nullomotopo in $X$. In altre parole, l'applicazione $\pi_1(U, x) \to \pi_1(X, x)$ indotta dall'inclusione è banale.
:::

I lacci non devono essere nullomotopi in $U$. Uno spazio semplicemente connesso, una varietà e un grafo sono semilocalmente semplicemente connessi.

::: lemma lem:covr-slsc-necessary (Un rivestimento semplicemente connesso richiede la condizione) {lean="none: this library has not stated it yet"}
Sia $X$ connesso. Se $X$ ammette un rivestimento semplicemente connesso, allora $X$ è semilocalmente semplicemente connesso.
:::

::: proof
Sia $p \colon \tilde{X} \to X$ un rivestimento con $\tilde{X}$ semplicemente connesso, e sia $x \in X$. Sia $U$ un intorno uniformemente rivestito di $x$ e sia $V$ un foglio sopra $U$. La fibra sopra $x$ non è vuota, per il @lem:covr-sheets-constant, quindi $V$ contiene un punto $\tilde{x}$ sopra $x$. Sia $f$ un laccio in $U$ in $x$. Allora $(p|_V)^{-1} \circ f$ è un laccio in $\tilde{X}$ in $\tilde{x}$. È nullomotopo, per un'omotopia $F$ rel $\partial I$ al laccio costante, poiché $\tilde{X}$ è semplicemente connesso. Allora $p \circ F$ è un'omotopia rel $\partial I$ da $f$ al laccio costante in $x$.
:::

::: proposition prop:covr-hawaiian (L'orecchino delle Hawaii) {lean="none: Mathlib has no Hawaiian earring"}
Per $n \ge 1$ sia $C_n \subseteq \mathbb{R}^2$ la circonferenza di raggio $1/n$ con centro $(1/n, 0)$, e sia $W = \bigcup_{n \ge 1} C_n$, con la topologia di sottospazio di $\mathbb{R}^2$. Allora $W$ è connesso per archi e localmente connesso per archi, ma non è semilocalmente semplicemente connesso. Quindi $W$ non ha alcun rivestimento semplicemente connesso.
:::

::: proof
Ogni circonferenza $C_n$ passa per $0$, quindi $W$ è connesso per archi. Un punto di $C_n$ diverso da $0$ ha un piccolo arco di $C_n$ come intorno in $W$. Un piccolo disco aperto intorno a $0$ incontra $W$ in un'unione di archi per $0$ e di circonferenze intere per $0$, che è connessa per archi. Quindi $W$ è localmente connesso per archi.

Fissa $n$ e sia $r_n \colon W \to C_n$ l'identità su $C_n$ e l'applicazione costante $0$ sull'unione $E_n$ delle circonferenze $C_m$ con $m \ne n$. L'insieme $E_n$ è chiuso in $\mathbb{R}^2$, poiché le circonferenze $C_m$ tendono al punto $0$, che appartiene a $E_n$. Gli insiemi $C_n$ ed $E_n$ sono chiusi, coprono $W$ e si incontrano solo in $0$, quindi $r_n$ è continua per il @thm:tmap-pasting. Quindi $r_n$ è una retrazione di $W$ su $C_n$. Sia $f_n$ il laccio in $0$ che percorre una volta $C_n$. Se $f_n$ fosse nullomotopo in $W$, allora $r_n \circ f_n = f_n$ sarebbe nullomotopo in $C_n$. Questo è falso, poiché $C_n$ è una circonferenza e $f_n$ ha grado $\pm 1$ (@thm:fgrp-circle).

Ogni intorno $U$ di $0$ contiene un disco intorno a $0$ di un certo raggio $\varepsilon > 0$. La circonferenza $C_n$ è contenuta nel disco di raggio $2/n$ intorno a $0$, quindi $U$ contiene $C_n$ per $n > 2 / \varepsilon$. Allora $f_n$ è un laccio in $U$ in $0$ che non è nullomotopo in $W$. Quindi $W$ non è semilocalmente semplicemente connesso in $0$, e il @lem:covr-slsc-necessary mostra che non ha alcun rivestimento semplicemente connesso.
:::

## Il rivestimento universale

::: theorem thm:covr-universal (Il rivestimento universale) {lean="none: Mathlib has no universal cover"}
Sia $X$ connesso per archi, localmente connesso per archi e semilocalmente semplicemente connesso, e sia $x_0 \in X$. Allora $X$ ammette un rivestimento semplicemente connesso $p \colon \tilde{X} \to X$. Un rivestimento semplicemente connesso di $X$ è unico a meno di isomorfismo, e riveste ogni rivestimento connesso per archi di $X$.
:::

::: proof
*L'insieme.* Sia $\tilde{X}$ l'insieme delle classi $[\gamma]$, rel $\partial I$, dei cammini $\gamma$ in $X$ che partono da $x_0$, e sia $p[\gamma] = \gamma(1)$. Un'omotopia rel $\partial I$ non sposta l'estremo di un cammino, quindi $p$ è ben definita. È suriettiva, poiché $X$ è connesso per archi.

*Una base di $X$.* Sia $\mathcal{U}$ l'insieme degli insiemi aperti connessi per archi $U \subseteq X$ tali che ogni laccio in $U$ sia nullomotopo in $X$. Un sottoinsieme aperto connesso per archi di un insieme di $\mathcal{U}$ appartiene a $\mathcal{U}$. Sia $A$ aperto e $x \in A$. Sia $U$ un intorno di $x$ come nella @def:covr-slsc. Poiché $X$ è localmente connesso per archi, esiste un aperto connesso per archi $V$ con $x \in V \subseteq U \cap A$. Ogni laccio in $V$ in $x$ è nullomotopo in $X$, e così pure ogni laccio in $V$ in ogni altro punto di $V$, per il @thm:fgrp-basepoint con un cammino in $V$. Quindi $V \in \mathcal{U}$, e $\mathcal{U}$ è una base della topologia di $X$.

*Una base di $\tilde{X}$.* Per $U \in \mathcal{U}$ e un cammino $\gamma$ da $x_0$ con $\gamma(1) \in U$, sia
$$ U_{[\gamma]} = \{ [\gamma \cdot \eta] : \eta \text{ è un cammino in } U \text{ con } \eta(0) = \gamma(1) \} . $$ {#eq:covr-basic-set}
Servono tre fatti.

1. L'applicazione $p$ è una biiezione da $U_{[\gamma]}$ su $U$. È suriettiva, poiché $U$ è connesso per archi. Siano $\eta$ e $\eta'$ cammini in $U$ da $\gamma(1)$ con lo stesso estremo. Il laccio $\eta \cdot \bar{\eta}'$ è contenuto in $U$, quindi è nullomotopo in $X$, e $\eta \simeq \eta'$ rel $\partial I$. Quindi $[\gamma \cdot \eta] = [\gamma \cdot \eta']$.
2. Se $[\gamma'] \in U_{[\gamma]}$, allora $U_{[\gamma']} = U_{[\gamma]}$. Infatti sia $\gamma' \simeq \gamma \cdot \eta$ con $\eta$ in $U$. Allora $[\gamma' \cdot \mu] = [\gamma \cdot (\eta \cdot \mu)]$ e $[\gamma \cdot \nu] = [\gamma' \cdot (\bar{\eta} \cdot \nu)]$ per cammini $\mu$ e $\nu$ in $U$.
3. Sia $[\gamma''] \in U_{[\gamma]} \cap V_{[\gamma']}$. Prendi $O \in \mathcal{U}$ con $\gamma''(1) \in O \subseteq U \cap V$. Per il fatto 2, $O_{[\gamma'']} \subseteq U_{[\gamma'']} = U_{[\gamma]}$, e nello stesso modo $O_{[\gamma'']} \subseteq V_{[\gamma']}$.

Per il fatto 3, gli insiemi $U_{[\gamma]}$ formano una base di una topologia su $\tilde{X}$, e dotiamo $\tilde{X}$ di questa topologia.

*L'applicazione $p$ è un rivestimento.* Sia $U \in \mathcal{U}$. Gli insiemi $V \in \mathcal{U}$ con $V \subseteq U$ formano una base di $U$. Gli insiemi $V_{[\gamma']}$ con tali $V$ e $[\gamma'] \in U_{[\gamma]}$ sono contenuti in $U_{[\gamma]}$, per il fatto 2, e per il fatto 3 formano una base di $U_{[\gamma]}$. La biiezione $U_{[\gamma]} \to U$ del fatto 1 manda $V_{[\gamma']}$ su $V$, e la controimmagine di $V$ è l'unione degli insiemi $V_{[\gamma']}$ con $[\gamma'] \in U_{[\gamma]}$ e $\gamma'(1) \in V$. Quindi la biiezione e la sua inversa mandano insiemi aperti in insiemi aperti, e la biiezione è un omeomorfismo. La controimmagine $p^{-1}(U)$ è l'unione degli insiemi $U_{[\gamma]}$ con $\gamma(1) \in U$. Due di essi sono uguali o disgiunti: un punto comune $[\gamma'']$ dà $U_{[\gamma]} = U_{[\gamma'']} = U_{[\gamma']}$, per il fatto 2. Quindi $U$ è uniformemente rivestito, e $p$ è un rivestimento, poiché $\mathcal{U}$ copre $X$.

*Lo spazio $\tilde{X}$ è semplicemente connesso.* Sia $\tilde{x}_0 = [c]$, la classe del cammino costante in $x_0$. Per un cammino $\gamma$ da $x_0$ e $t \in I$, sia $\gamma_t(s) = \gamma(t s)$. Il cammino $\tilde{\gamma}(t) = [\gamma_t]$ in $\tilde{X}$ è continuo: se $\gamma$ manda un intervallo $J$ intorno a $t_0$ in un insieme $U \in \mathcal{U}$, allora per $t \in J$, $[\gamma_t]$ appartiene a $U_{[\gamma_{t_0}]}$, e lì $\tilde{\gamma} = (p|_{U_{[\gamma_{t_0}]}})^{-1} \circ \gamma$. Quindi $\tilde{\gamma}$ è il sollevamento di $\gamma$ da $\tilde{x}_0$, e termina in $[\gamma]$. Questo mostra che $\tilde{X}$ è connesso per archi. Se $\gamma$ è un laccio e il suo sollevamento $\tilde{\gamma}$ è un laccio, allora $[\gamma] = \tilde{\gamma}(1) = [c]$. Per la @prop:covr-injective, $p_* \pi_1(\tilde{X}, \tilde{x}_0)$ è banale, e poiché $p_*$ è iniettiva, $\tilde{X}$ è semplicemente connesso.

*Unicità.* Due rivestimenti semplicemente connessi hanno lo stesso sottogruppo $1$, quindi sono isomorfi per la @prop:covr-isomorphic. Sia $p' \colon (\tilde{X}', \tilde{x}_0') \to (X, x_0)$ un rivestimento connesso per archi. Lo spazio $\tilde{X}$ è semplicemente connesso e localmente connesso per archi, quindi $p$ ha un sollevamento $r \colon (\tilde{X}, \tilde{x}_0) \to (\tilde{X}', \tilde{x}_0')$ attraverso $p'$, per il @cor:covr-simply-connected-lift. L'applicazione $r$ è suriettiva: per $x' \in \tilde{X}'$, prendi un cammino $\gamma$ da $\tilde{x}_0'$ a $x'$, e sia $\tilde{\gamma}$ il sollevamento di $p' \circ \gamma$ in $\tilde{X}$ da $\tilde{x}_0$. Allora $r \circ \tilde{\gamma}$ e $\gamma$ sono sollevamenti di $p' \circ \gamma$ attraverso $p'$ da $\tilde{x}_0'$, quindi sono uguali (@prop:covr-unique-lift), e $x' = r(\tilde{\gamma}(1))$.

L'applicazione $r$ è un rivestimento. Sia $x' \in \tilde{X}'$. Poiché $X$ è localmente connesso per archi, $p'(x')$ ha un intorno aperto connesso per archi $U$ che è uniformemente rivestito sia da $p$ che da $p'$. Sia $V'$ il foglio di $p'$ sopra $U$ che contiene $x'$. Ogni foglio $V$ di $p$ sopra $U$ è connesso per archi, quindi $r(V)$ è contenuto in un foglio di $p'$ sopra $U$. Se questo foglio è $V'$, allora $p' \circ r = p$ dà $r|_V = (p'|_{V'})^{-1} \circ p|_V$, un omeomorfismo di $V$ su $V'$. Quindi $r^{-1}(V')$ è l'unione di questi fogli $V$, e $V'$ è uniformemente rivestito da $r$.
:::

Il rivestimento del teorema è il **rivestimento universale** di $X$. Per la circonferenza è la retta, per il toro è il piano, per $\mathbb{R}P^n$ con $n \ge 2$ è la sfera $S^n$, e per la figura a otto è l'albero $\Gamma$. Per il @thm:covr-deck-group, $\pi_1(X, x_0)$ è il gruppo di rivestimento del rivestimento universale, quindi agisce su $\tilde{X}$, e nella costruzione della dimostrazione agisce con $\varphi_g [\gamma] = [g \cdot \gamma]$.

## La classificazione

::: theorem thm:covr-classification (Classificazione dei rivestimenti) {lean="none: Mathlib has no classification of covering spaces"}
Sia $X$ connesso per archi, localmente connesso per archi e semilocalmente semplicemente connesso, e sia $x_0 \in X$.

1. Per ogni sottogruppo $H$ di $\pi_1(X, x_0)$ esiste un rivestimento $p_H \colon (X_H, \tilde{x}_H) \to (X, x_0)$ con $X_H$ connesso per archi e $p_{H*} \pi_1(X_H, \tilde{x}_H) = H$.
2. L'assegnazione $p \mapsto p_* \pi_1(\tilde{X}, \tilde{x}_0)$ è una biiezione dalle classi dei rivestimenti connessi per archi $p \colon (\tilde{X}, \tilde{x}_0) \to (X, x_0)$, a meno di isomorfismi che conservano il punto base, ai sottogruppi di $\pi_1(X, x_0)$.
3. Senza punti base, è una biiezione dalle classi dei rivestimenti connessi per archi a meno di isomorfismo alle classi di coniugazione dei sottogruppi di $\pi_1(X, x_0)$.

Il numero di fogli di $X_H$ è l'indice di $H$, e $X_H$ è normale esattamente quando $H$ è normale.
:::

::: proof
Le parti 2 e 3 seguono dalla parte 1 e dalla @prop:covr-isomorphic, e le affermazioni finali seguono dalla @prop:covr-sheets e dal @thm:covr-deck-group. Dimostriamo la parte 1.

Sia $p \colon (\tilde{X}, \tilde{x}_0) \to (X, x_0)$ il rivestimento universale, e per $[g] \in \pi_1(X, x_0)$ sia $\varphi_g$ la trasformazione di rivestimento con $\varphi_g(\tilde{x}_0) = \tilde{x}_0 \cdot [g]$, come nel @thm:covr-deck-group. L'insieme $D_H = \{ \varphi_h : [h] \in H \}$ è un gruppo di trasformazioni di rivestimento. La sua azione su $\tilde{X}$ è un'azione di tipo rivestimento. Per vederlo, sia $U$ un aperto uniformemente rivestito connesso per archi, e sia $V$ un foglio sopra $U$. I fogli sopra $U$ sono le componenti per archi di $p^{-1}(U)$, e una trasformazione di rivestimento $\varphi$ manda l'insieme connesso per archi $V$ in uno di essi, diciamo $V'$. Poiché $p \circ \varphi = p$, $p$ manda l'insieme $\varphi(V)$ su $U$, e $p$ è iniettiva su $V'$, quindi $\varphi(V) = V'$. Se $\varphi(V) = V$, allora per $v \in V$ i punti $\varphi(v)$ e $v$ appartengono a $V$ e hanno la stessa immagine, quindi $\varphi(v) = v$ e $\varphi = \mathrm{id}$. Quindi i fogli $\varphi(V)$, $\varphi \in D_H$, sono a due a due disgiunti.

Sia $X_H = \tilde{X} / D_H$ con l'applicazione quoziente $q$, un rivestimento per il @thm:covr-orbit, e sia $\tilde{x}_H = q(\tilde{x}_0)$. Poiché $p \circ \varphi = p$, l'applicazione $p$ si fattorizza come $p = p_H \circ q$ per un'applicazione $p_H \colon X_H \to X$, che è continua per il @thm:spq-quotient-universal. È un rivestimento: per $U$ e $V$ come sopra, $p_H^{-1}(U)$ è l'unione degli insiemi $q(V')$ per i fogli $V'$ sopra $U$. Due di questi insiemi sono uguali o disgiunti, poiché $q(V') = q(V'')$ esattamente quando $V'' = \varphi(V')$ per qualche $\varphi \in D_H$. L'applicazione $q$ è iniettiva, continua e aperta su $V'$, e $p_H \circ q = p$ manda $V'$ omeomorficamente su $U$, quindi $p_H$ manda $q(V')$ omeomorficamente su $U$.

Sia $f$ un laccio in $x_0$ e sia $\tilde{f}$ il suo sollevamento in $\tilde{X}$ da $\tilde{x}_0$. Allora $q \circ \tilde{f}$ è il suo sollevamento in $X_H$ da $\tilde{x}_H$. È un laccio esattamente quando $\tilde{x}_0 \cdot [f] = \tilde{f}(1)$ appartiene all'orbita di $\tilde{x}_0$ rispetto a $D_H$, cioè quando $\tilde{x}_0 \cdot [f] = \tilde{x}_0 \cdot [h]$ per qualche $[h] \in H$. Lo stabilizzatore di $\tilde{x}_0$ è banale, poiché $\tilde{X}$ è semplicemente connesso, quindi questo significa $[f] \in H$. Per la @prop:covr-injective, $p_{H*} \pi_1(X_H, \tilde{x}_H) = H$.
:::

La corrispondenza inverte l'ordine. Se $H_1 \subseteq H_2$, allora il criterio di sollevamento dà un'applicazione $X_{H_1} \to X_{H_2}$ sopra $X$, e al sottogruppo più grande corrisponde il rivestimento più piccolo. Al sottogruppo $1$ corrisponde il rivestimento universale, e all'intero gruppo corrisponde $X$ stesso. Questo è lo schema della corrispondenza di Galois per i campi, e in tutte e due le teorie i sottogruppi normali danno gli oggetti con più simmetria. La @fig:covr-galois mostra lo schema per la circonferenza.

::: figure fig:covr-galois {fig=g5-covr-galois width=0.9}
La classificazione per la circonferenza. (a) Alcuni sottogruppi di $\pi_1(S^1) = \mathbb{Z}$, con $0$ in alto e $\mathbb{Z}$ in basso, e un segmento per ogni inclusione senza altri sottogruppi dell'elenco in mezzo. (b) I rivestimenti corrispondenti: la retta $\mathbb{R}$ per $0$, la circonferenza con $z \mapsto z^n$ per $n \mathbb{Z}$, e $S^1$ stessa per $\mathbb{Z}$. Il segmento da $n \mathbb{Z}$ a $d \mathbb{Z}$ per $d$ divisore di $n$ è l'applicazione $z \mapsto z^{n/d}$.
:::

::: example ex:covr-classification-examples (Rivestimenti di spazi noti)
I sottogruppi di $\pi_1(S^1) = \mathbb{Z}$ sono $0$ e $n \mathbb{Z}$ per $n \ge 1$. Quindi ogni rivestimento connesso per archi della circonferenza è isomorfo a $\mathbb{R} \to S^1$ o a $z \mapsto z^n$. Per $n \ge 2$, il gruppo $\pi_1(\mathbb{R}P^n) = \mathbb{Z}/2$ ha due sottogruppi, quindi $\mathbb{R}P^n$ ha due rivestimenti connessi per archi: se stesso e $S^n$. I sottogruppi di indice $k$ in $\pi_1(T^2) = \mathbb{Z}^2$ sono i sottoreticoli di indice $k$, e ognuno dà un toro con un rivestimento a $k$ fogli su $T^2$. Per esempio il reticolo generato da $(2, 0)$ e $(0, 3)$ dà l'applicazione $(x, y) \mapsto (2 x, 3 y)$ del piano, letta su $\mathbb{R}^2 / \mathbb{Z}^2$, con $6$ fogli (@exr:covr-torus-six).
:::

::: check chk:covr-classification
1. Il sottospazio $\{ (x, \sin(1/x)) : 0 < x \le 1 \} \cup (\{ 0 \} \times [-1, 1])$ del piano è semilocalmente semplicemente connesso? È localmente connesso per archi?
2. Quanti rivestimenti connessi per archi ha lo spazio lenticolare $L(6, 1)$, a meno di isomorfismo, e quanti fogli ha ognuno?
3. Nella @fig:covr-galois, quale rivestimento sta tra la retta e l'applicazione $z \mapsto z^2$, e qual è la sua applicazione sulla circonferenza per $z \mapsto z^2$?
:::
