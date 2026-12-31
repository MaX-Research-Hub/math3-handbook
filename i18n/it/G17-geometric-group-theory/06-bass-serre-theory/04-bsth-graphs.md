---
title: "Grafi di gruppi"
source: content/G17-geometric-group-theory/06-bass-serre-theory/04-bsth-graphs.md
source_hash: "4f29471c"
translator: agent
reviewed_by: ""
---

Per un amalgama il grafo quoziente dell'albero è un lato, e per un'estensione HNN è un laccio. Ora prendiamo un grafo qualsiasi, mettiamo un gruppo in ogni vertice e in ogni lato, e incolliamo.

::: definition def:bsth-graph-of-groups (Grafo di gruppi)
Un **grafo di gruppi** $(\mathcal{G}, Y)$ è un grafo $Y$ con un gruppo $G_v$ per ogni vertice $v$, un gruppo $G_e$ per ogni lato $e$, e due omomorfismi iniettivi $\alpha_e \colon G_e \to G_{e_-}$ e $\omega_e \colon G_e \to G_{e_+}$ per ogni lato.
:::

::: definition def:bsth-fundamental-group (Gruppo fondamentale di un grafo di gruppi)
I **gruppi fondamentali di grafi di gruppi** sono definiti mediante un albero massimale $Y_0$ di $Y$. Il gruppo $\pi_1(\mathcal{G}, Y_0)$ è generato da tutti i gruppi $G_v$ e da una lettera $t_e$ per ogni lato $e$ di $Y$, con le relazioni
$$ t_e \, \omega_e(c) \, t_e^{-1} = \alpha_e(c) \quad \text{per } c \in G_e , \qquad t_e = 1 \quad \text{per ogni lato } e \text{ di } Y_0 . $$ {#eq:bsth-relations}
:::

Se $Y$ è un lato con due estremi distinti, allora $t_e = 1$, e il gruppo è l'amalgama $G_{e_-} *_{G_e} G_{e_+}$. Se $Y$ è un laccio, allora il gruppo è l'estensione HNN di $G_v$ con $C = \omega_e(G_e)$ e $D = \alpha_e(G_e)$. Se tutti i gruppi sono banali, ottieni il gruppo fondamentale del grafo $Y$, il gruppo libero sui lati esterni a $Y_0$ (@thm:svk-graph-free).

::: example ex:bsth-graph (Tre vertici e quattro lati)
La @fig:bsth-graph mostra un grafo di gruppi con i gruppi dei vertici $\langle x \rangle \cong \mathbb{Z}/4$, $\langle y \rangle \cong \mathbb{Z}/6$ e $\langle z \rangle \cong \mathbb{Z}/3$. L'albero massimale ha i lati $e_1$ e $e_2$, che danno le relazioni $x^2 = y^3$ e $y^2 = z$. Il lato $e_3$ ha il gruppo banale e non dà nessuna relazione. Il laccio $e_4$ ha il gruppo $\mathbb{Z}/2$ e la relazione $t_4x^2t_4^{-1} = x^2$. Il gruppo fondamentale è $\langle x, y, t_3, t_4 \mid x^4, y^6, x^2 = y^3, [t_4, x^2] \rangle$.
:::

::: figure fig:bsth-graph {fig=g17-bsth-graph width=0.75}
Un grafo di gruppi. I lati spessi formano l'albero massimale, e i lati sottili $e_3$ e $e_4$ danno le lettere stabili $t_3$ e $t_4$.
:::

## Parole lungo cammini

Per studiare questo gruppo per tutti i grafi in una volta, anche quelli infiniti, usiamo il lemma di Britton. Sia $P$ il prodotto libero di tutti i $G_v$. Il *gruppo dei cammini* $F(\mathcal{G})$ è generato da $P$ e da tutte le lettere $t_e$, con le sole prime relazioni dell'@eq:bsth-relations. È un'estensione HNN di $P$ con una lettera stabile per ogni lato, per gli isomorfismi $\omega_e(c) \mapsto \alpha_e(c)$. Quindi il @thm:bsth-britton vale in esso. Una parola
$$ g_0 \, t_{e_1}^{\varepsilon_1} \, g_1 \cdots t_{e_n}^{\varepsilon_n} \, g_n $$ {#eq:bsth-path-word}
è una *parola-cammino* da $v_0$ a $v_n$ se i lati $e_1, \dots, e_n$ con questi segni formano un cammino in $Y$ attraverso i vertici $v_0, \dots, v_n$, e $g_k \in G_{v_k}$ per ogni $k$.

::: lemma lem:bsth-path-group (Parole-cammino) {lean="none: Mathlib has no graphs of groups"}
Fissa un vertice $v_0$. Allora $\pi_1(\mathcal{G}, Y_0)$ è isomorfo al sottogruppo di $F(\mathcal{G})$ formato dagli elementi dati da parole-cammino da $v_0$ a $v_0$. I gruppi $G_v$ sono sottogruppi di $\pi_1(\mathcal{G}, Y_0)$. Se una parola-cammino da $v_0$ a $v_0$ è $1$ in $\pi_1(\mathcal{G}, Y_0)$, allora è $1$ in $F(\mathcal{G})$.
:::

::: proof
Per ogni vertice $v$ sia $p_v$ il prodotto delle lettere $t_e^{\pm 1}$ lungo il cammino ridotto in $Y_0$ da $v_0$ a $v$. Definisci $\sigma(g) = p_v g p_v^{-1}$ per $g \in G_v$, e $\sigma(t_e) = p_{e_-} t_e \, p_{e_+}^{-1}$. Per un lato $e$ di $Y_0$ questo dà $\sigma(t_e) = 1$, e valgono anche le prime relazioni. Quindi $\sigma$ è un omomorfismo $\pi_1(\mathcal{G}, Y_0) \to F(\mathcal{G})$. Sia $\rho$ l'omomorfismo nell'altro verso che manda ogni generatore in se stesso. Allora $\rho(p_v) = 1$, quindi $\rho\sigma$ è l'identità, e $\sigma$ è iniettivo. Su $G_v$ è una coniugazione, e $G_v \to P \to F(\mathcal{G})$ è iniettivo. Quindi $G_v$ è un sottogruppo di $\pi_1(\mathcal{G}, Y_0)$.

Ogni $\sigma(g)$ e $\sigma(t_e)$ è una parola-cammino da $v_0$ a $v_0$. Ora prendi una parola-cammino $w$ da $v_0$ a $v_0$ in $\pi_1(\mathcal{G}, Y_0)$ e applica $\sigma$. I fattori $p_{v_k}^{-1}p_{v_k}$ tra due lettere si cancellano, e $p_{v_0} = 1$. Il risultato è $w$ in $F(\mathcal{G})$. Questo dimostra le altre due affermazioni.
:::

Il sottogruppo delle parole-cammino non dipende da $Y_0$. Quindi, a meno di isomorfismi, il gruppo fondamentale non dipende dall'albero massimale, e scriviamo $\pi_1(\mathcal{G})$.

## L'albero di Bass-Serre

::: definition def:bsth-tree (Albero di Bass-Serre)
Sia $G = \pi_1(\mathcal{G}, Y_0)$. L'**albero di Bass-Serre** $T(\mathcal{G})$ è il seguente grafo. Per ogni vertice $v$ di $Y$ le classi laterali $gG_v$ in $G$ sono vertici. Per ogni lato $e$ di $Y$ le classi laterali $g\alpha_e(G_e)$ sono lati. Il lato $g\alpha_e(G_e)$ parte da $gG_{e_-}$ e arriva a $gt_eG_{e_+}$.
:::

L'arrivo è ben definito, poiché $\alpha_e(c)t_e = t_e\omega_e(c)$. Il gruppo $G$ agisce a sinistra senza inversioni, e il grafo quoziente è $Y$. Gli stabilizzatori sono i coniugati dei gruppi $G_v$ e $\alpha_e(G_e)$. Per un solo lato otteniamo gli alberi delle Sezioni 6.2 e 6.3.

::: theorem thm:bsth-graph-tree (L'albero di Bass-Serre è un albero) {lean="none: Mathlib has no graphs of groups"}
$T(\mathcal{G})$ è un albero.
:::

::: proof
*Connesso.* I vertici $G_v$ e i lati $\alpha_e(G_e)$ con $e$ in $Y_0$ formano una copia $\tilde{Y}_0$ di $Y_0$, poiché $t_e = 1$ per questi lati. Per $g \in G_v$ i sottografi $\tilde{Y}_0$ e $g\tilde{Y}_0$ hanno in comune il vertice $G_v$. Un lato unisce $\tilde{Y}_0$ a $t_e\tilde{Y}_0$. Quindi per ogni generatore $s$ e ogni $h \in G$ i sottografi $h\tilde{Y}_0$ e $hs\tilde{Y}_0$ stanno nella stessa componente, e c'è una sola componente.

*Nessun ciclo.* Prendi un cammino chiuso ridotto di lunghezza $n \geq 1$. Dopo una traslazione parte dal vertice $G_{v_0}$. Un lato che parte da $hG_v$ ha la forma $hg\alpha_e(G_e)$ con $g \in G_v$, e porta a $hgt_eG_{e_+}$. Un lato che arriva a $hG_v$ riporta a $hgt_e^{-1}G_{e_-}$ per qualche $g \in G_v$. Quindi i vertici del cammino sono $h_kG_{v_k}$ con $h_0 = 1$ e $h_{k+1} = h_kg_kt_{e_{k+1}}^{\varepsilon_{k+1}}$, dove $g_k \in G_{v_k}$. Il cammino è chiuso, quindi $v_n = v_0$ e $h_n \in G_{v_0}$. Per $g_n = h_n^{-1}$ otteniamo una parola-cammino come nell'@eq:bsth-path-word che è $1$ in $G$. Per il @lem:bsth-path-group è $1$ anche in $F(\mathcal{G})$, quindi contiene un pizzico, per esempio $t_eg_kt_e^{-1}$ con $g_k = \omega_e(c)$. Allora il cammino procede in avanti attraverso il lato $h_{k-1}g_{k-1}\alpha_e(G_e)$ e poi indietro attraverso il lato $h_{k-1}g_{k-1}t_eg_kt_e^{-1}\alpha_e(G_e)$. Poiché $t_eg_kt_e^{-1} = \alpha_e(c)$, questi lati sono uguali, e il cammino non è ridotto. L'altro tipo di pizzico è analogo.
:::

::: check chk:bsth-graphs
1. Sia $Y$ un lato con i gruppi dei vertici $\mathbb{Z}/2$ e $\mathbb{Z}/2$ e il gruppo del lato banale. Quale gruppo e quale albero ottieni?
2. Sia $Y$ un cammino $v_1, v_2, v_3$ con due lati e gruppi dei lati banali. Quanto vale $\pi_1(\mathcal{G})$?
3. Calcola la valenza del vertice $G_v$ di $T(\mathcal{G})$ a partire dal grafo di gruppi.
:::
