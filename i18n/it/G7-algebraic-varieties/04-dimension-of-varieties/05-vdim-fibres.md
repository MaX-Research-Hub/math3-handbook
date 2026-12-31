---
title: La dimensione delle fibre
source: content/G7-algebraic-varieties/04-dimension-of-varieties/05-vdim-fibres.md
source_hash: "ed66942a"
translator: agent
reviewed_by: ""
---

## Un'applicazione che schiaccia una retta

::: example ex:vdim-crush (L'applicazione da (x, y) a (x, xy))
Sia $\varphi : \mathbb{A}^2 \to \mathbb{A}^2$, $\varphi(x, y) = (x, xy)$ (@fig:vdim-fibres). Quali sono le fibre?

- Se $a \ne 0$, la fibra sopra $(a, b)$ è il singolo punto $(a, b/a)$.
- Sopra $(0, 0)$ la fibra è tutta la retta $x = 0$.
- Sopra $(0, b)$ con $b \ne 0$ è vuota.

Quindi l'immagine è $\{ a \ne 0 \} \cup \{ (0, 0) \}$. È densa. Non è aperta. Un insieme aperto che contiene l'origine contiene tutti tranne un numero finito di punti della retta $a = 0$, e quindi anche punti $(0, b)$ con $b \ne 0$. Quindi l'immagine non è né aperta né chiusa.
:::

::: figure fig:vdim-fibres {fig=g7-vdim-fibres width=0.95}
L'applicazione $(x, y) \mapsto (u, v) = (x, xy)$. Le rette orizzontali $y = c$ vanno nelle rette per l'origine con pendenza $c$. La retta verticale $x = 0$ va nell'origine. Il resto dell'asse verticale a destra non è nell'immagine.
:::

La maggior parte delle fibre ha dimensione $0 = 2 - 2$. Alcune fibre speciali sono più grandi. Nessuna fibra non vuota è più piccola, poiché questo richiederebbe una dimensione negativa. Questi enunciati valgono in generale.

::: theorem thm:vdim-fibres (Teorema sulla dimensione delle fibre) {lean="none: Mathlib has no morphisms of quasi-projective varieties as maps with the Zariski topology, so the dimension of fibres has no statement there"}
Sia $\varphi : X \to Y$ un morfismo dominante tra varietà quasi-proiettive irriducibili, con $r = \dim X$ e $s = \dim Y$. Allora $s \le r$.

1. Per ogni $q \in \varphi(X)$, ogni componente di $\varphi^{-1}(q)$ ha dimensione almeno $r - s$.
2. Esiste un insieme aperto non vuoto $V \subseteq Y$ con $V \subseteq \varphi(X)$ tale che $\varphi^{-1}(q)$ ha dimensione pura $r - s$ per ogni $q \in V$.
:::

Lo chiamiamo il **teorema sulla dimensione delle fibre**. La parte 1 conta le equazioni. Un punto di una varietà di dimensione $s$ è dato da $s$ equazioni in un intorno di questo punto, e i loro pullback sono $s$ equazioni per la fibra. Nella parte 2, $X$ diventa un prodotto con uno spazio affine su un insieme aperto, a meno di un morfismo finito.

::: proof
L'omomorfismo $\varphi^* : k(Y) \to k(X)$ è iniettivo (@thm:mrat-function-fields), quindi $s \le r$ per il @thm:vdim-trdeg.

*Parte 1.* Sostituisci $Y$ con un intorno aperto affine di $q$ e $X$ con la sua controimmagine. Le dimensioni non cambiano. Per la normalizzazione di Noether esiste un morfismo finito suriettivo $(g_1, \dots, g_s) : Y \to \mathbb{A}^s$. Gli zeri comuni in $Y$ delle funzioni $g_i - g_i(q)$ sono un numero finito di punti $q = q_1, q_2, \dots, q_t$. Quindi gli zeri comuni in $X$ delle $s$ funzioni $\varphi^*(g_i - g_i(q))$ formano l'unione disgiunta degli insiemi chiusi $\varphi^{-1}(q_1), \dots, \varphi^{-1}(q_t)$. Quindi una componente di $\varphi^{-1}(q)$ è una componente dell'insieme degli zeri di $s$ funzioni su $X$. Per il @cor:vdim-many-equations la sua dimensione è almeno $r - s$.

*Parte 2 per $X$ e $Y$ affini.* Poni $e = r - s$. Poiché $\varphi$ è dominante, $\varphi^*$ è iniettivo, e consideriamo $A = k[Y]$ come sottoanello di $B = k[X]$. Sia $K = k(Y)$, e sia $B_K \subseteq k(X)$ l'anello delle frazioni $b/a$ con $b \in B$ e $a \in A \setminus \{ 0 \}$. È una $K$-algebra finitamente generata con campo delle frazioni $k(X)$, e $\operatorname{trdeg}_K k(X) = r - s = e$, poiché i gradi di trascendenza si sommano in torri (A5, @exr:aclo-tower-additive). Per la normalizzazione di Noether sul campo $K$ (A7, @prop:nlst-finite-field-normalization) esistono $t_1, \dots, t_e \in B_K$, algebricamente indipendenti su $K$, tali che $B_K$ è finito su $K[t_1, \dots, t_e]$. Moltiplica i $t_i$ per un denominatore comune in $A$, e allora $t_i \in B$.

Siano $b_1, \dots, b_l$ generatori della $k$-algebra $B$. Ogni $b_j$ soddisfa un'equazione monica con coefficienti in $K[t_1, \dots, t_e]$. Compaiono solo un numero finito di elementi di $K$, quindi hanno un denominatore comune $f \in A$, $f \ne 0$. Ora ammetti il denominatore $f$ in $A$ e in $B$. L'anello $B_f$ è un'algebra finita sull'anello dei polinomi $A_f[t_1, \dots, t_e]$, che ne è un sottoanello. In geometria questo è un morfismo finito
$$ \psi = (\varphi, t_1, \dots, t_e) : \ D(\varphi^*f) \longrightarrow D(f) \times \mathbb{A}^e , $$ {#eq:vdim-generic-fibre}
ed è dominante e chiuso, quindi suriettivo. Quindi $D(f) \subseteq \varphi(X)$. Per $q \in D(f)$, l'applicazione $\psi$ si restringe a un morfismo finito suriettivo $\varphi^{-1}(q) \to \{ q \} \times \mathbb{A}^e$. Quindi $\dim \varphi^{-1}(q) = e$ per la @prop:vdim-finite. Per la parte 1 nessuna componente è più piccola.

*Parte 2 in generale.* Sia $Y' \subseteq Y$ un insieme aperto affine non vuoto, e ricopri $\varphi^{-1}(Y')$ con insiemi aperti affini non vuoti $X_1, \dots, X_l$. Ogni $X_i$ è denso in $X$, quindi $X_i \to Y'$ è dominante, ed esiste un insieme $V_i \subseteq Y'$ come sopra. Sia $V = V_1 \cap \dots \cap V_l$. Per $q \in V$ gli insiemi $X_i \cap \varphi^{-1}(q)$ formano un ricoprimento aperto della fibra, e ognuno di essi ha dimensione pura $e$.
:::

Seguiamo la parte 2 per l'applicazione $(x, y) \mapsto (x, xy)$. Qui $A = k[u, v]$ e $B = k[x, y]$ con $u = x$ e $v = xy$, quindi $e = 0$. Vale $B_K = K$, poiché $x = u$ e $y = v/u$. Il denominatore comune è $f = u$, e sopra $D(u)$ ogni fibra è un punto.

## La forma di un'immagine

::: definition def:vdim-constructible (Insieme costruibile)
Un sottoinsieme $C$ di una varietà quasi-proiettiva $X$ è un **insieme costruibile** se è un'unione finita di insiemi $U \cap Z$ con $U$ aperto e $Z$ chiuso in $X$.
:::

::: lean def:vdim-constructible
:::

L'immagine nell'@ex:vdim-crush è costruibile: è l'unione dell'insieme aperto $a \ne 0$ e dell'insieme chiuso $\{ (0, 0) \}$. La prossima proposizione dice che un'immagine non può essere peggiore di così.

::: proposition prop:vdim-image (Le immagini sono costruibili) {lean="none: Mathlib has Chevalley's theorem for finitely presented morphisms of schemes, not for morphisms of quasi-projective varieties as sets of points"}
Sia $\varphi : X \to Y$ un morfismo tra varietà quasi-proiettive. Se $C \subseteq X$ è costruibile, allora $\varphi(C)$ è costruibile in $Y$. Se $X$ e $Y$ sono irriducibili e $\varphi$ è dominante, allora $\varphi(X)$ contiene un sottoinsieme aperto non vuoto di $Y$.
:::

::: proof
Il secondo enunciato fa parte del @thm:vdim-fibres. Per il primo, $C$ è un'unione finita di varietà quasi-proiettive $U \cap Z$, e queste hanno un numero finito di componenti. Quindi basta mostrare che $\varphi(X)$ è costruibile per $X$ irriducibile. Usiamo induzione sulla dimensione di $Y' = \overline{\varphi(X)}$, che è irriducibile anche lei. Esiste un sottoinsieme aperto non vuoto $V$ di $Y'$ con $V \subseteq \varphi(X)$, e
$$ \varphi(X) = V \cup \varphi(\varphi^{-1}(Y' \setminus V)) . $$
Ogni componente dell'insieme chiuso $\varphi^{-1}(Y' \setminus V)$ ha la sua immagine in $Y' \setminus V$, la cui dimensione è minore di $\dim Y'$. Quindi queste immagini, in numero finito, sono costruibili per induzione, e $V$ è costruibile in $Y$.
:::

## Le fibre possono solo saltare in alto

::: corollary cor:vdim-semicontinuous (Salti della dimensione della fibra) {lean="none: Mathlib has no theorem on the dimension of fibres of morphisms of varieties, so the semicontinuity of the fibre dimension has no statement there"}
Sia $\varphi : X \to Y$ un morfismo tra varietà quasi-proiettive. Per $p \in X$ sia $e(p)$ la massima dimensione di una componente della fibra $\varphi^{-1}(\varphi(p))$ che contiene $p$. Sia $m \ge 0$.

1. L'insieme $\{ p \in X : e(p) \ge m \}$ è chiuso in $X$.
2. Se $\varphi$ manda insiemi chiusi in insiemi chiusi, per esempio se $X$ è proiettiva (@cor:mrat-image), allora l'insieme $\{ q \in Y : \dim \varphi^{-1}(q) \ge m \}$ è chiuso in $Y$.
:::

La dimostrazione è l'@exr:vdim-semicontinuous. Per l'applicazione $(x, y) \mapsto (x, xy)$ abbiamo $e(p) = 1$ sulla retta $x = 0$ e $e(p) = 0$ fuori, quindi la parte 1 è visibile nella @fig:vdim-fibres. La parte 2 non vale per questa applicazione con $m = 0$, poiché la sua immagine non è chiusa.

::: check chk:vdim-fibres
1. Sia $\varphi : \mathbb{A}^3 \to \mathbb{A}^2$, $\varphi(x, y, z) = (xy, z)$. Trova le dimensioni di tutte le fibre e delle loro componenti.
2. Un morfismo dominante va da una superficie irriducibile a una curva irriducibile. Può avere una fibra che è un insieme finito? Può avere una fibra vuota?
3. L'immagine di $\mathbb{A}^2 \to \mathbb{A}^2$, $(x, y) \mapsto (x, xy)$, è una varietà quasi-proiettiva, cioè un sottoinsieme aperto di un insieme chiuso?
:::
