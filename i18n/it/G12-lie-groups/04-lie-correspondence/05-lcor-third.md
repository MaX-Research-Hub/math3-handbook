---
title: Il terzo teorema di Lie
source: content/G12-lie-groups/04-lie-correspondence/05-lcor-third.md
source_hash: "217bb767"
translator: agent
reviewed_by: ""
---

Ogni algebra di Lie deriva da un gruppo di Lie? Per una subalgebra di $\mathfrak{gl}(n, \mathbb{R})$ la risposta è sì, per il @thm:lcor-subgroup. In generale abbiamo solo uno spazio vettoriale con una parentesi graffa. Questa sezione costruisce il gruppo per due classi ampie di algebre. Per le rimanenti usiamo un teorema che questo libro enuncia senza dimostrazione.

## Prodotti semidiretti di gruppi semplicemente connessi

Siano $N$ e $H$ gruppi di Lie, con algebre $\mathfrak{n}$ e $\mathfrak{h}$. Se $H$ agisce su $N$ in modo liscio con automorfismi $\alpha_h$, allora $H$ agisce su $\mathfrak{n}$ con $d(\alpha_h)_e$, e $\mathfrak{h}$ agisce su $\mathfrak{n}$ con derivazioni $\delta(A)$. Questi sono i dati della @prop:gliea-semidirect-algebra. Ora partiamo da $\delta$.

::: lemma lem:lcor-semidirect (Integrazione di un'azione con derivazioni) {lean="none: the proof needs the integration of homomorphisms of Lie algebras, which this library has not stated yet"}
Siano $N$ e $H$ gruppi di Lie semplicemente connessi, e sia $\delta \colon \mathfrak{h} \to \operatorname{Der}(\mathfrak{n})$ un omomorfismo di algebre di Lie. Esiste un prodotto semidiretto $N \rtimes H$ la cui algebra di Lie è $\mathfrak{n} \oplus \mathfrak{h}$ con la parentesi graffa @eq:gliea-semidirect-bracket. È semplicemente connesso.
:::

::: proof
*Passo 1: automorfismi di $\mathfrak{n}$.* Lo spazio $\operatorname{Der}(\mathfrak{n})$ è una subalgebra di $\mathfrak{gl}(\mathfrak{n})$. Per il @thm:lcor-integrate l'applicazione $\delta$ si integra in un omomorfismo $a \colon H \to GL(\mathfrak{n})$, $h \mapsto a_h$, con $a_{\exp A} = e^{\delta(A)}$. Se $D$ è una derivazione, allora $e^{tD}$ è un automorfismo di $\mathfrak{n}$: per $X, Y \in \mathfrak{n}$ le curve $e^{tD}[X, Y]$ e $[e^{tD}X, e^{tD}Y]$ soddisfano tutte e due $u' = Du$ con $u(0) = [X, Y]$. Il gruppo $H$ è generato da $\exp \mathfrak{h}$, quindi ogni $a_h$ è un automorfismo di $\mathfrak{n}$.

*Passo 2: automorfismi di $N$.* Per il @cor:lcor-simply-connected-iso ogni $a_h$ si integra in un automorfismo $\alpha_h$ di $N$. Gli automorfismi $\alpha_{hh'}$ e $\alpha_h \circ \alpha_{h'}$ hanno lo stesso differenziale $a_ha_{h'}$, quindi sono uguali.

*Passo 3: l'applicazione $(h, n) \mapsto \alpha_h(n)$ è liscia.* Sia $O$ un intorno aperto di $0$ in $\mathfrak{n}$ tale che $\exp$ la mandi diffeomorficamente su un insieme aperto $W \subseteq N$. Vale $\alpha_h(\exp X) = \exp(a_hX)$, e questa è una funzione liscia di $(h, X)$. Quindi l'applicazione è liscia su $H \times W$. Sia $n_0 \in N$. Poiché $N$ è connessa, $n_0 = w_1 \cdots w_m$ con $w_i \in W$ oppure $w_i^{-1} \in W$. Per $n = n_0w$ con $w \in W$,
$$ \alpha_h(n) = \alpha_h(w_1) \cdots \alpha_h(w_m) \, \alpha_h(n_0^{-1}n) . $$
Ogni fattore è una funzione liscia di $(h, n)$ su $H \times n_0W$.

*Passo 4.* Quindi $N \rtimes H$ è definito (@def:gliea-semidirect). Per la @prop:gliea-semidirect-algebra la sua algebra di Lie ha la parentesi graffa del lemma, con le derivazioni $\frac{d}{dt}\big|_{t = 0} \, a_{\exp tA} = \delta(A)$. La varietà è $N \times H$, quindi è semplicemente connessa.
:::

## Il teorema

::: theorem thm:lcor-lie-third (Il terzo teorema di Lie) {lean="none: the proof needs the theorem of Ado, which Mathlib does not have"}
Sia $\mathfrak{g}$ un'algebra di Lie reale di dimensione finita. Esiste un gruppo di Lie semplicemente connesso con un'algebra di Lie isomorfa a $\mathfrak{g}$, ed è unico a meno di isomorfismo.
:::

Questo è il **terzo teorema di Lie**. L'unicità è il @cor:lcor-simply-connected-iso. Dimostriamo l'esistenza completamente in due casi: se il centro di $\mathfrak{g}$ è $0$, e se $\mathfrak{g}$ è [[solvable-lie-algebra|risolvibile]]. Il primo caso contiene tutte le algebre semisemplici. Il caso generale usa il teorema di Ado, che l'A9 enuncia senza dimostrazione nella @sec:ssla-limits: ogni algebra di Lie di dimensione finita su un campo di caratteristica $0$ ammette una rappresentazione fedele di dimensione finita.

::: proof
*Caso 1: il centro è $0$.* Il nucleo di $\operatorname{ad} \colon \mathfrak{g} \to \mathfrak{gl}(\mathfrak{g})$ è il centro (@prop:lalg-adjoint). Quindi $\mathfrak{g}$ è isomorfa alla subalgebra $\operatorname{ad} \mathfrak{g}$ di $\mathfrak{gl}(\mathfrak{g})$, che è l'algebra di Lie di $GL(\mathfrak{g})$. Per il @thm:lcor-subgroup esiste un sottogruppo di Lie connesso $G_1$ di $GL(\mathfrak{g})$ con l'algebra $\operatorname{ad} \mathfrak{g}$. Il suo rivestimento universale è semplicemente connesso e ha la stessa algebra.

*Caso 2: $\mathfrak{g}$ è risolvibile.* Usiamo induzione su $\dim \mathfrak{g}$. Per $\mathfrak{g} = 0$ prendiamo il gruppo con un elemento. Sia $\mathfrak{g} \ne 0$. Poiché $\mathfrak{g}$ è risolvibile, $[\mathfrak{g}, \mathfrak{g}] \ne \mathfrak{g}$. Sia $\mathfrak{n}$ un sottospazio di codimensione $1$ che contiene $[\mathfrak{g}, \mathfrak{g}]$, e sia $x \in \mathfrak{g}$ con $x \notin \mathfrak{n}$. Allora $[\mathfrak{g}, \mathfrak{n}] \subseteq [\mathfrak{g}, \mathfrak{g}] \subseteq \mathfrak{n}$, quindi $\mathfrak{n}$ è un ideale, ed è risolvibile (@prop:nsol-solvable-closed). Per induzione esiste un gruppo semplicemente connesso $N$ con l'algebra $\mathfrak{n}$. Sia $\delta \colon \mathbb{R} \to \operatorname{Der}(\mathfrak{n})$ dato da $\delta(s) = s \operatorname{ad} x$, ristretto a $\mathfrak{n}$. Per il @lem:lcor-semidirect esiste un gruppo semplicemente connesso $N \rtimes \mathbb{R}$ con l'algebra $\mathfrak{n} \oplus \mathbb{R}$ e la parentesi graffa
$$ [(X, s), (Y, t)] = ([X, Y] + s[x, Y] - t[x, X], \, 0) . $$
Questa è la parentesi graffa di $X + sx$ e $Y + tx$ in $\mathfrak{g}$. Quindi $(X, s) \mapsto X + sx$ è un isomorfismo da questa algebra a $\mathfrak{g}$.

*Caso generale, dal teorema di Ado.* Una rappresentazione fedele di $\mathfrak{g}$ su uno spazio reale $V$ di dimensione finita rende $\mathfrak{g}$ isomorfa a una subalgebra di $\mathfrak{gl}(V)$. Si procede come nel caso 1 con $GL(V)$ al posto di $GL(\mathfrak{g})$.
:::

La dimostrazione del caso 2 mostra di più. A ogni passo la varietà è $N \times \mathbb{R}$. Quindi un gruppo di Lie semplicemente connesso con algebra di Lie risolvibile di dimensione $d$ è diffeomorfo a $\mathbb{R}^d$.

::: pitfall pit:lcor-ado (Che cosa non dice il teorema di Ado)
Il teorema di Ado rende ogni *algebra* di dimensione finita un'algebra di matrici. Non rende il *gruppo* semplicemente connesso un gruppo di matrici. Il sottogruppo di $GL(V)$ nella dimostrazione ha l'algebra giusta, ma il suo rivestimento universale potrebbe non ammettere una rappresentazione fedele. La Sezione 4.7 contiene un esempio.
:::

## Tutti i gruppi connessi con una data algebra

::: corollary cor:lcor-equivalence (I gruppi con una data algebra) {lean="none: the statement uses the universal covering group, which Mathlib does not have"}
Sia $G$ un gruppo di Lie semplicemente connesso con algebra di Lie $\mathfrak{g}$.

1. Se $\Gamma$ è un sottogruppo discreto del centro di $G$, allora $G/\Gamma$ è un gruppo di Lie connesso con algebra di Lie isomorfa a $\mathfrak{g}$, e $\pi_1(G/\Gamma) \cong \Gamma$. Ogni gruppo di Lie connesso con algebra di Lie isomorfa a $\mathfrak{g}$ è isomorfo a uno di questi.
2. Due gruppi di questo tipo $G/\Gamma$ e $G/\Gamma'$ sono isomorfi esattamente quando esiste un automorfismo $f$ di $G$ tale che $f(\Gamma) = \Gamma'$.
3. $f \mapsto df_e$ è un isomorfismo dal gruppo $\operatorname{Aut}(G)$ degli automorfismi di $G$ a $\operatorname{Aut}(\mathfrak{g})$.
:::

::: proof
1\. Un sottogruppo discreto è chiuso, e $\Gamma$ è normale poiché è centrale. Per il @cor:gsub-quotient-group il quoziente $G/\Gamma$ è un gruppo di Lie, e la proiezione $q \colon G \to G/\Gamma$ è un omomorfismo il cui differenziale ha nucleo $0$ ed è surgettivo. Quindi $q$ è il rivestimento universale di $G/\Gamma$, e $\pi_1(G/\Gamma) \cong \ker q = \Gamma$ (@thm:lcor-universal-cover-group). Viceversa sia $G'$ un gruppo di Lie connesso con un isomorfismo $\varphi \colon \mathfrak{g} \to \mathfrak{g}'$. Si integra in un omomorfismo $F \colon G \to G'$. Per il @lem:lcor-covering-hom, $F$ è surgettivo e il suo nucleo $\Gamma$ è discreto e centrale. L'applicazione indotta $G/\Gamma \to G'$ è un omomorfismo biiettivo di gruppi di Lie, quindi è un isomorfismo (@cor:gliea-bijective).

2\. Siano $q$ e $q'$ le due proiezioni. Se $f(\Gamma) = \Gamma'$, allora $q' \circ f$ ha nucleo $\Gamma$ e induce un isomorfismo $G/\Gamma \to G/\Gamma'$. Viceversa sia $F \colon G/\Gamma \to G/\Gamma'$ un isomorfismo. L'isomorfismo $(dq'_e)^{-1} \circ dF \circ dq_e$ di $\mathfrak{g}$ si integra in un automorfismo $f$ di $G$. Gli omomorfismi $q' \circ f$ e $F \circ q$ hanno lo stesso differenziale, quindi sono uguali. I loro nuclei sono $f^{-1}(\Gamma')$ e $\Gamma$.

3\. Questo è il @cor:lcor-simply-connected-iso per $H = G$, con l'unicità del @thm:lcor-integrate.
:::

Quindi per elencare i gruppi connessi con l'algebra $\mathfrak{g}$ servono tre cose: il gruppo semplicemente connesso, il suo centro e l'azione di $\operatorname{Aut}(\mathfrak{g})$ sui sottogruppi discreti del centro.

::: example ex:lcor-so4-groups (I gruppi con l'algebra $\mathfrak{so}(4)$)
Vedremo nel @thm:lcor-low-rank che $SU(2) \times SU(2)$ è il rivestimento universale di $SO(4)$, con nucleo $\{(1, 1), (-1, -1)\}$. Quindi sia $G = SU(2) \times SU(2)$. Il suo centro è $\{1, -1\} \times \{1, -1\}$ (@ex:gliea-center-sun). Questo gruppo ha cinque sottogruppi. Danno cinque quozienti, mostrati nella @fig:lcor-groups:

| $\Gamma$ | $G/\Gamma$ |
| --- | --- |
| $\{(1, 1)\}$ | $SU(2) \times SU(2)$ |
| $\{(1, 1), (-1, 1)\}$ | $SO(3) \times SU(2)$ |
| $\{(1, 1), (1, -1)\}$ | $SU(2) \times SO(3)$ |
| $\{(1, 1), (-1, -1)\}$ | $SO(4)$ |
| il centro | $SO(3) \times SO(3)$ |

L'automorfismo $(p, q) \mapsto (q, p)$ di $G$ manda il secondo sottogruppo nel terzo, quindi questi due gruppi sono isomorfi. Nessun automorfismo manda il quarto sottogruppo nel secondo o nel terzo. Per vederlo, osserva che $\mathfrak{su}(2) \oplus \mathfrak{su}(2)$ ha esattamente due ideali semplici, i due addendi (@thm:kill-simple-ideals). Quindi un automorfismo di $G$ lascia invarianti o scambia i sottogruppi $SU(2) \times \{1\}$ e $\{1\} \times SU(2)$. Lascia quindi invariante l'insieme $\{(-1, 1), (1, -1)\}$ degli elementi del centro che appartengono a uno di essi e non sono l'elemento neutro. Quindi fissa $(-1, -1)$.

Quindi a meno di isomorfismo esistono esattamente quattro gruppi di Lie connessi con l'algebra $\mathfrak{so}(4)$. I gruppi $SO(4)$ e $SO(3) \times SU(2)$ hanno tutti e due un gruppo fondamentale con due elementi, ma non sono isomorfi.
:::

::: figure fig:lcor-groups {fig=g12-lcor-groups width=1.0}
I gruppi con l'algebra $\mathfrak{so}(4)$. Ogni riga è un rivestimento a due fogli, dal gruppo superiore al gruppo inferiore. Accanto a ogni gruppo è indicato il sottogruppo $\Gamma$ del centro di $SU(2) \times SU(2)$, dove $\pm$ sta per l'elemento $\pm 1$. I due gruppi uniti dalla tratteggiata sono isomorfi.
:::

::: example ex:lcor-axb (I gruppi con l'algebra di $x \mapsto ax + b$)
Sia $\mathfrak{g}$ dotata di base $x, y$ con $[x, y] = y$. Per la @prop:lalg-dim-two questa è l'unica algebra di Lie reale di dimensione $2$ non abeliana, a meno di isomorfismo. La costruzione del caso 2 dà il gruppo $\mathbb{R} \rtimes \mathbb{R}$ con
$$ (b, s)(b', s') = (b + e^sb', \, s + s') . $$
Questo è il gruppo delle applicazioni $x \mapsto e^sx + b$ della retta reale. È semplicemente connesso. Un elemento $(b, s)$ del centro soddisfa $b + e^sb' = b' + e^{s'}b$ per ogni $b'$ e $s'$. Con $b' = 0$ ottieni $b = 0$, e quindi $e^s = 1$. Quindi il centro è banale, e per il @cor:lcor-equivalence questo è l'unico gruppo di Lie connesso con l'algebra $\mathfrak{g}$.
:::

::: check chk:lcor-third
1. Quali gruppi di Lie connessi hanno algebra di Lie $\mathbb{R}$?
2. Dove nella dimostrazione del caso 2 si usa che $\mathfrak{g}$ è risolvibile?
3. Sia $G$ un gruppo di Lie connesso con centro $\{e\}$, e sia $\mathfrak{g}$ la sua algebra. $G$ è un gruppo di matrici?
:::
