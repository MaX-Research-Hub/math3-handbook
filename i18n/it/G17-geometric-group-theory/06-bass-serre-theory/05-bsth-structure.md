---
title: "Il teorema di struttura"
source: content/G17-geometric-group-theory/06-bass-serre-theory/05-bsth-structure.md
source_hash: "370919e0"
translator: agent
reviewed_by: ""
---

Un grafo di gruppi dà un gruppo e un albero. Ora partiamo da un gruppo su un albero e ricaviamo il grafo di gruppi.

## Dall'albero al gruppo

Il gruppo $G$ agisca senza inversioni su un albero $T$, e conservi le direzioni dei lati. Sia $Y = G \backslash T$. Scegli tre cose.

- *Vertici.* Sia $T_0$ un sottoalbero come nel @lem:bsth-lift. La sua immagine $Y_0$ è un albero massimale di $Y$. Per un vertice $v$ di $Y$ sia $\tilde{v}$ il vertice di $T_0$ sopra $v$, e sia $G_v$ lo stabilizzatore di $\tilde{v}$.
- *Lati.* Per un lato $e$ di $Y$ sia $\tilde{e}$ un lato di $T$ sopra $e$ che inizia in $T_0$. Per $e$ in $Y_0$ prendi il lato in $T_0$. Sia $G_e$ lo stabilizzatore di $\tilde{e}$.
- *Elementi.* La fine di $\tilde{e}$ sta nell'orbita di $\tilde{w}$ con $w = e_+$. Scegli $t_e \in G$ in modo che questa fine sia $t_e\tilde{w}$, con $t_e = 1$ per $e$ in $Y_0$.

Ora $G_e$ fissa l'inizio di $\tilde{e}$, quindi come $\alpha_e \colon G_e \to G_{e_-}$ possiamo prendere l'inclusione. Fissa anche $t_e\tilde{w}$, quindi $\omega_e(c) = t_e^{-1}ct_e$ sta in $G_{e_+}$. Questo è un grafo di gruppi $(\mathcal{G}, Y)$, e le relazioni dell'@eq:bsth-relations valgono in $G$. Esiste quindi un omomorfismo $\Phi \colon \pi_1(\mathcal{G}, Y_0) \to G$ che è l'inclusione su ogni $G_v$ e manda la lettera $t_e$ nell'elemento $t_e$.

::: theorem thm:bsth-structure (Teorema di struttura) {lean="none: Mathlib has no graphs of groups"}
$\Phi$ è un isomorfismo, e $T$ è isomorfo all'albero di Bass-Serre $T(\mathcal{G})$. In particolare, se $G \backslash T$ è un lato $e$ con due estremi distinti, allora $G = G_{e_-} *_{G_e} G_{e_+}$. Se è un laccio, allora $G$ è un'estensione HNN di $G_v$.
:::

::: proof
Scrivi $\pi$ per $\pi_1(\mathcal{G}, Y_0)$ e definisci un'applicazione $f \colon T(\mathcal{G}) \to T$ con $xG_v \mapsto \Phi(x)\tilde{v}$ e $x\alpha_e(G_e) \mapsto \Phi(x)\tilde{e}$. È ben definita e conserva gli inizi. Conserva anche le fini, poiché $xt_eG_{e_+}$ va in $\Phi(x)t_e\tilde{w}$, la fine di $\Phi(x)\tilde{e}$. Inoltre $f(xy) = \Phi(x)f(y)$ per $x \in \pi$.

*$f$ è iniettiva.* Per il @lem:bsth-local basta guardare i lati in un vertice, e possiamo prendere il vertice $G_v$. Due lati che vi iniziano sono $g\alpha_e(G_e)$ e $g'\alpha_{e'}(G_{e'})$ con $g, g' \in G_v$. Se $g\tilde{e} = g'\tilde{e}'$, allora $e = e'$ e $g^{-1}g' \in G_e$, quindi i lati coincidono. Due lati che vi finiscono sono $gt_e^{-1}\alpha_e(G_e)$ e $g't_{e'}^{-1}\alpha_{e'}(G_{e'})$ con $g, g' \in G_v$. Se hanno la stessa immagine, allora $e = e'$ e $t_eg^{-1}g't_e^{-1} \in G_e$. Quindi $g^{-1}g' \in \omega_e(G_e)$, e di nuovo i lati coincidono.

*$f$ è suriettiva.* Supponi di no. L'immagine contiene $T_0$, quindi qualche lato $d$ di $T$ non è nell'immagine, ma uno dei suoi estremi sì. Dopo una traslazione con un elemento di $\Phi(\pi)$ questo estremo è $\tilde{v} \in T_0$. Sia $d = g\tilde{e}$ con $g \in G$. Se $d$ inizia in $\tilde{v}$, allora anche $\tilde{e}$ inizia in $\tilde{v}$ e $g \in G_v \subseteq \Phi(\pi)$. Se $d$ finisce in $\tilde{v} = gt_e\tilde{w}$, allora $\tilde{w} = \tilde{v}$ e $gt_e \in G_v$. Quindi di nuovo $g \in \Phi(\pi)$. In tutti e due i casi $d$ è nell'immagine, una contraddizione.

*$\Phi$ è un isomorfismo.* Per $g \in G$ il vertice $g\tilde{v}$ è $f(xG_v) = \Phi(x)\tilde{v}$ per un qualche $x \in \pi$. Quindi $g \in \Phi(x)G_v \subseteq \Phi(\pi)$. Se $\Phi(x) = 1$, allora $f(xG_v) = \tilde{v} = f(G_v)$, quindi $x \in G_v$. Su $G_v$ l'applicazione $\Phi$ è iniettiva, quindi $x = 1$.
:::

Se tutti gli stabilizzatori sono banali, questo è il @thm:bsth-free. Il teorema descrive anche i sottogruppi.

::: corollary cor:bsth-subgroups (Sottogruppi) {lean="none: Mathlib has no graphs of groups"}
Sia $G = \pi_1(\mathcal{G})$ e sia $H \leq G$. Allora $H$ è il gruppo fondamentale di un grafo di gruppi i cui gruppi dei vertici hanno la forma $H \cap gG_vg^{-1}$ e i cui gruppi dei lati hanno la forma $H \cap g\alpha_e(G_e)g^{-1}$. Se $H \cap gG_vg^{-1} = 1$ per ogni $g$ e ogni $v$, allora $H$ è libero.
:::

::: proof
$H$ agisce su $T(\mathcal{G})$ e questi sono gli stabilizzatori. L'ultima affermazione è il @thm:bsth-free.
:::

## Gruppi finiti

::: proposition prop:bsth-finite (Un gruppo finito fissa un vertice) {lean="none: Mathlib has no actions on trees"}
Un gruppo finito che agisce senza inversioni su un albero fissa un vertice. Quindi ogni sottogruppo finito di $\pi_1(\mathcal{G})$ è contenuto in un coniugato di un gruppo di un vertice.
:::

::: proof
Prendi un vertice $v$. I cammini ridotti tra i punti della sua orbita formano un sottoalbero finito che il gruppo conserva. Rimuovi tutti i vertici di valenza $1$ con i loro lati, e ripeti fino a quando restano almeno tre vertici. Il gruppo conserva ognuno di questi alberi. Alla fine resta un vertice o un lato. Senza inversioni il gruppo fissa un vertice.
:::

Per esempio, un elemento di ordine finito in $\mathbb{Z}/2 * \mathbb{Z}/3$ è coniugato a una potenza di $s$ o di $u$. Inoltre un grafo di gruppi privi di torsione ha gruppo fondamentale privo di torsione.

## Prodotti liberi

::: theorem thm:bsth-kurosh (Teorema dei sottogruppi di Kurosh) {lean="none: Mathlib has no theorem on the subgroups of a free product"}
Sia $G$ il prodotto libero dei gruppi $G_i$, $i \in I$, e sia $H \leq G$. Per ogni $i$ sia $R_i$ un insieme di rappresentanti delle classi doppie $HgG_i$, con $1 \in R_i$. Esiste allora un sottogruppo libero $F_0 \leq H$ tale che $H$ è il prodotto libero di $F_0$ e dei coniugati in $H$ dei gruppi $H \cap gG_ig^{-1}$ con $i \in I$ e $g \in R_i$. Possiamo fare in modo che tra i fattori ci siano i gruppi $H \cap G_i$ stessi.
:::

::: proof
$G$ è il gruppo fondamentale del grafo di gruppi seguente. Un vertice centrale con il gruppo banale è unito a un vertice per ogni $i$, con gruppo $G_i$. Tutti i gruppi dei lati sono banali. Sia $T$ il suo albero e sia $c$ il vertice sopra il vertice centrale che è unito a tutti i vertici $G_i$.

Applica il @thm:bsth-structure all'azione di $H$ su $T$. Tutti i gruppi dei lati sono banali, quindi le uniche relazioni sono $t_e = 1$ per i lati dell'albero massimale. Quindi $H$ è il prodotto libero dei gruppi dei vertici e del gruppo libero $F_0$ generato dalle altre lettere $t_e$. I gruppi dei vertici sono gli stabilizzatori dei vertici di $T_0$. Per i traslati di $c$ sono banali. Il vertice $gG_i$ ha stabilizzatore $H \cap gG_ig^{-1}$. Due vertici $gG_i$ e $g'G_i$ stanno nella stessa orbita di $H$ esattamente quando $HgG_i = Hg'G_i$, e in tal caso i loro stabilizzatori sono coniugati in $H$.

I vertici $G_i$ stanno in orbite diverse, e $c$ li unisce. Quindi questi vertici e $c$ formano un sottoalbero con al più un vertice per ogni orbita, e possiamo scegliere $T_0$ in modo che lo contenga.
:::

Questo è il **teorema dei sottogruppi di Kurosh**. Per esempio, sia $H$ il nucleo dell'applicazione $\mathbb{Z}/2 * \mathbb{Z}/3 \to \mathbb{Z}/2 \times \mathbb{Z}/3$. L'applicazione è iniettiva su tutti e due i fattori, quindi $H$ incontra tutti i loro coniugati solo in $1$. Quindi $H$ è libero.

::: check chk:bsth-structure
1. $G$ agisce su un albero con un'orbita di vertici e due orbite di lati, e gli stabilizzatori dei lati sono banali. Quale forma ha $G$?
2. Sia $H$ il nucleo dell'applicazione $\mathbb{Z}/2 * \mathbb{Z}/2 * \mathbb{Z}/2 \to \mathbb{Z}/2$ iniettiva su ogni fattore. Quale gruppo è $H$?
3. $\mathbb{Z}^2$ è un sottogruppo di un prodotto libero di gruppi finiti?
:::
