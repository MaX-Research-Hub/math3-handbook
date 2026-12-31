---
title: Fibrati e successione esatta
source: content/G12-lie-groups/03-closed-subgroups/06-gsub-bundles.md
source_hash: "bf8c8927"
translator: agent
reviewed_by: ""
---

L'applicazione $\Psi$ dell'@eq:gsub-tube dice più del solo fatto che $G/H$ è una varietà. Su un insieme piccolo di classi laterali, il gruppo $G$ è il prodotto di quell'insieme con $H$.

::: definition def:gsub-principal-bundle (Fibrato principale) {lean="none: Mathlib has fiber bundles, but not principal bundles"}
Sia $H$ un gruppo di Lie. Un **fibrato principale** con gruppo $H$ è un'applicazione liscia $p \colon P \to M$ con un'azione liscia a destra di $H$ su $P$, tale che $M$ sia ricoperta da aperti $N$ con diffeomorfismi
$$ \Psi \colon N \times H \to p^{-1}(N) , \qquad p(\Psi(m, h)) = m , \quad \Psi(m, h)h' = \Psi(m, hh') . $$ {#eq:gsub-local-trivial}
:::

Ogni fibra $p^{-1}(m)$ è un'orbita di $H$, e solo $e \in H$ ha un punto fisso su $P$. Un'applicazione $\Psi$ come nella definizione è una [[local-trivialization|banalizzazione locale]].

::: theorem thm:gsub-bundle (Il gruppo come fibrato sul quoziente) {lean="none: the statement uses principal bundles, which Mathlib does not have"}
Sia $H$ un sottogruppo chiuso di un gruppo di Lie $G$. Allora $\pi \colon G \to G/H$ è un fibrato principale con gruppo $H$, che agisce su $G$ con $(g, h) \mapsto gh$.
:::

::: proof
Per $g \in G$ siano $N_g$ e $\sigma_g$ come nella dimostrazione del @thm:gsub-quotient, e identifica $N_g$ con $V$ con la carta $\varphi_g$. L'applicazione $(Y, h) \mapsto g\Psi(Y, h) = g(\exp Y)h$ è un diffeomorfismo di $V \times H$ su $\pi^{-1}(N_g)$. Il suo valore sta nella classe laterale $\varphi_g(Y)$, e il prodotto a destra per $h'$ manda $h$ in $hh'$.
:::

::: example ex:gsub-frames (I riferimenti della sfera)
Sia $\pi \colon SO(3) \to S^2$, $\pi(A) = Ae_3$. La fibra sopra $p$ è l'insieme delle matrici $(v, w, p)$ con $v, w$ base ortonormale orientata del piano tangente in $p$, ed è una circonferenza. Sopra una circonferenza di latitudine i riferimenti formano un toro (@fig:gsub-bundle). Ma $SO(3)$ non è il prodotto $S^2 \times SO(2)$ (@exr:gsub-frames).
:::

::: figure fig:gsub-bundle {fig=g12-gsub-bundle width=1.0}
Il fibrato $SO(3) \to S^2$ sopra una circonferenza di latitudine. (a) In ogni punto $p$ della circonferenza, un riferimento $(v, w)$ del piano tangente, con $v$ lungo la circonferenza. (b) Tutti i riferimenti sopra la circonferenza formano un toro. Le sue coordinate sono la posizione di $p$ e l'angolo di rotazione del riferimento. La curva orizzontale è la scelta in (a), e la circonferenza verticale è una fibra.
:::

## Sollevamento

Sia $I = [0, 1]$ e sia $\Pi_n = (I^n \times \{0\}) \cup (\partial I^n \times I)$, la base e i lati del cubo $I^{n+1}$. Per $n = 0$ è il punto $0$ di $I$.

::: lemma lem:gsub-homotopy-lifting (Sollevamento di omotopie) {lean="none: Mathlib has the lifting of homotopies only for covering maps"}
Sia $p \colon P \to M$ un fibrato principale. Sia $F \colon I^n \times I \to M$ continua e sia $f \colon \Pi_n \to P$ continua con $p \circ f = F$ su $\Pi_n$. Allora esiste un'applicazione continua $\tilde F \colon I^n \times I \to P$ con $p \circ \tilde F = F$ e $\tilde F = f$ su $\Pi_n$.
:::

::: proof
Supponi prima che $P = N \times H$. Allora $f = (F, f_2)$ con $f_2 \colon \Pi_n \to H$. La proiezione del cubo da un punto sopra il centro della faccia superiore è una retrazione $r \colon I^n \times I \to \Pi_n$. L'applicazione $\tilde F = (F, f_2 \circ r)$ è un sollevamento.

In generale, per il @thm:cpt-lebesgue-number esiste un $m$ tale che $F$ manda ogni cubo di lato $1/m$ della griglia in $I^n \times I$ in un insieme aperto $N$ con una banalizzazione locale. Costruiamo $\tilde F$ sugli strati $I^n \times [i/m, (i+1)/m]$ uno dopo l'altro, partendo dal fondo. All'interno di uno strato trattiamo le facce $D$ della griglia di $I^n$ secondo l'ordine delle loro dimensioni, a partire dai punti. Se $D$ sta in $\partial I^n$, allora $f$ definisce $\tilde F$ su $D \times [i/m, (i+1)/m]$. Altrimenti $\tilde F$ è già noto sulla base di questa scatola e sui suoi lati, che stanno sopra facce di dimensione minore. Il primo caso lo estende alla scatola. Le parti coincidono dove si incontrano, quindi formano un'applicazione continua.
:::

Per $n = 0$ il lemma solleva cammini. Il sollevamento non è unico se $\dim H > 0$.

## La successione esatta

Fissa i punti base $e \in G$ e $e \in H$, e $o = eH \in G/H$. Sia $i \colon H \to G$ l'inclusione. Per un gruppo di Lie $G$ sia $\pi_0(G)$ l'insieme delle sue componenti. È il gruppo $G/G_0$. L'insieme $\pi_0(G/H)$ in generale non ha prodotto, solo il punto base, la componente di $o$. La successione qui sotto è *esatta* in un posto se l'immagine dell'applicazione entrante è il nucleo dell'applicazione successiva. Il nucleo è l'insieme degli elementi che vanno nell'elemento neutro o nel punto base. Tra gruppi questo è il significato abituale di [[exact-sequence|successione esatta]].

Sia $\gamma$ un laccio in $G/H$ in $o$. Per il @lem:gsub-homotopy-lifting con $n = 0$ c'è un cammino $g$ in $G$ con $g(0) = e$ e $\pi \circ g = \gamma$. Allora $g(1) \in H$, e definiamo
$$ \partial \colon \pi_1(G/H, o) \to \pi_0(H) , \qquad \partial[\gamma] = \text{la componente di } g(1)^{-1} . $$ {#eq:gsub-boundary}

::: theorem thm:gsub-exact-sequence (La successione esatta di un quoziente) {lean="none: Mathlib has homotopy groups, but not the long exact sequence of a fibration"}
Sia $H$ un sottogruppo chiuso di un gruppo di Lie $G$. Non chiediamo che $G$ o $H$ sia connesso. La successione
$$ \pi_1(H) \xrightarrow{i_*} \pi_1(G) \xrightarrow{\pi_*} \pi_1(G/H) \xrightarrow{\partial} \pi_0(H) \xrightarrow{i_*} \pi_0(G) \xrightarrow{\pi_*} \pi_0(G/H) $$ {#eq:gsub-sequence}
è esatta, e l'ultima applicazione è suriettiva. Le prime quattro applicazioni sono omomorfismi di gruppi. Se ogni applicazione continua $S^2 \to G/H$ è omotopa a un'applicazione costante, allora $i_* \colon \pi_1(H) \to \pi_1(G)$ è iniettiva.
:::

::: proof
*L'applicazione $\partial$.* Sia $F$ un'omotopia di lacci in $o$ da $\gamma$ a $\gamma'$ e siano $g, g'$ dei sollevamenti da $e$. Scrivi $F(s, t)$ con $t$ lungo i lacci. Solleva $F$ con il lemma per $n = 1$. I dati sono il lato inferiore $t = 0$ con il sollevamento costante $e$, e i lati $s = 0$ e $s = 1$ con $g$ e $g'$. Sul lato superiore $t = 1$ il sollevamento è un cammino in $H$ da $g(1)$ a $g'(1)$. Quindi $\partial$ è ben definita. Siano $g_1, g_2$ dei sollevamenti di $\gamma_1, \gamma_2$ e sia $h_1 = g_1(1)$. Il cammino $t \mapsto g_2(t)h_1$ solleva $\gamma_2$ e parte da $h_1$. Quindi $g_1$ seguito da questo cammino solleva $\gamma_1 \cdot \gamma_2$. L'estremo è $g_2(1)g_1(1)$, con l'inverso $g_1(1)^{-1}g_2(1)^{-1}$. Quindi $\partial$ è un omomorfismo.

*In $\pi_1(G)$.* Un laccio in $H$ va in un laccio costante. Sia $g$ un laccio in $G$ in $e$ tale che $\pi \circ g$ sia omotopo al laccio costante per un'omotopia di lacci $F(t, s)$. Solleva $F$ con $g$ sulla base $s = 0$ ed $e$ sui lati. Sulla faccia superiore $s = 1$ il sollevamento è un laccio in $H$. Quindi $[g] \in i_*\pi_1(H)$.

*In $\pi_1(G/H)$.* Se $g$ è un laccio in $G$, allora solleva $\pi \circ g$, e $\partial[\pi \circ g]$ è la componente di $e$. Viceversa, sia $g$ un sollevamento di $\gamma$ con $g(1) \in H_0$. Sia $c$ un cammino in $H_0$ da $g(1)$ a $e$. Allora $g \cdot c$ è un laccio in $G$, e $\pi \circ (g \cdot c)$ è $\gamma$ seguito dal cammino costante. Quindi $[\gamma] = \pi_*[g \cdot c]$.

*In $\pi_0(H)$.* In $G$, il sollevamento $g$ di $\gamma$ unisce $e$ a $g(1)$, quindi $g(1)^{-1} \in G_0$. Viceversa, sia $h \in H \cap G_0$ e sia $g$ un cammino in $G$ da $e$ a $h^{-1}$. Allora $\pi \circ g$ è un laccio in $o$, e $\partial$ manda la sua classe nella componente di $h$.

*In $\pi_0(G)$.* Se $g \in G$ sta in una componente che contiene un $h \in H$, allora $gH$ sta nella componente di $hH = o$. Viceversa, sia $\gamma$ un cammino in $G/H$ da $gH$ a $o$. Un sollevamento che parte da $g$ arriva in $H$. Quindi la componente di $g$ contiene un elemento di $H$. L'ultima applicazione è suriettiva perché $\pi$ lo è.

*Iniettività.* Sia $c$ un laccio in $H$ omotopo al laccio costante in $G$. L'omotopia è un'applicazione $F \colon I^2 \to G$ con $c$ sulla base ed $e$ sugli altri tre lati. Quindi $\pi \circ F$ è costante su $\partial I^2$, ed è $\hat f \circ q$ per l'applicazione quoziente $q \colon I^2 \to I^2/\partial I^2 = S^2$ e un'applicazione continua $\hat f \colon S^2 \to G/H$. Se $\hat f$ è omotopa a un'applicazione costante, si estende a un'applicazione continua $\hat F$ della palla $D^3$: sulla sfera di raggio $r$ si usa l'omotopia al tempo $1 - r$. Sia $b = q(\partial I^2)$. L'applicazione
$$ I^2 \times I \to G/H , \qquad (x, s) \mapsto \hat F((1 - s)q(x) + sb) $$
è $\pi \circ F$ per $s = 0$. È $o$ per $s = 1$ e per $x \in \partial I^2$. Sollevala con il lemma per $n = 2$, dove il sollevamento è $F(x)$ per $s = 0$ e, sui lati, $F(x)$ per ogni $s$. Per $s = 1$ il sollevamento è un'applicazione $I^2 \to H$ con gli stessi valori di $F$ su $\partial I^2$. Quindi $c$ è omotopo al laccio costante in $H$.
:::

::: example ex:gsub-sequence-so3 (Perché $S^2$ conta)
Per $SO(3) \to S^2$ con $H = SO(2)$ la successione inizia con $\mathbb{Z} \to \pi_1(SO(3)) \to 1$. Quindi il giro completo attorno a $e_3$ genera $\pi_1(SO(3))$, un gruppo con due elementi, e $i_*$ non è iniettiva. L'identità di $S^2$ non è omotopa a un'applicazione costante (@cor:pou-sphere-identity, che usa anche un'applicazione liscia vicina a una continua).
:::

::: check chk:gsub-bundles
1. Sia $H = \{\pm I\}$ in $G = SU(2)$. Scrivi la successione esatta e trova $\pi_1(SO(3))$ da essa.
2. Sia $G/H$ semplicemente connesso e $G$ connesso. Dimostra che $H$ è connesso.
3. Un fibrato principale $\pi \colon G \to G/H$ ha una sezione liscia $s$, un'applicazione con $\pi \circ s = \mathrm{id}$. Dimostra che $G$ è diffeomorfo a $G/H \times H$.
:::
