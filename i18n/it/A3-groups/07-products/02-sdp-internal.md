---
title: Prodotti diretti interni
source: content/A3-groups/07-products/02-sdp-internal.md
source_hash: "f7cfe23f"
translator: agent
reviewed_by: ""
---

Un prodotto diretto è costruito dall'esterno: prendiamo due gruppi e formiamo le coppie. Spesso un gruppo è dato in partenza, e la domanda è se sia un prodotto diretto di due suoi sottogruppi. In $\mathbb{Z}/6$ prendiamo $H = \{0, 2, 4\}$ e $K = \{0, 3\}$. Ogni elemento di $\mathbb{Z}/6$ è una somma $h + k$ in modo unico:
$$ 0 = 0 + 0, \quad 1 = 4 + 3, \quad 2 = 2 + 0, \quad 3 = 0 + 3, \quad 4 = 4 + 0, \quad 5 = 2 + 3 . $$
Quindi $\mathbb{Z}/6$ sembra $H \times K \cong \mathbb{Z}/3 \times \mathbb{Z}/2$ dall'interno. Questa sezione trova le condizioni perché ciò avvenga.

## La definizione

::: definition def:sdp-internal-direct (Prodotto diretto interno)
Un gruppo $G$ è il **prodotto diretto interno** di due sottogruppi $H$ e $K$ quando
1. $H$ e $K$ sono normali in $G$,
2. $H \cap K = \{e\}$, e
3. $HK = G$, cioè ogni elemento di $G$ è un prodotto $hk$ con $h \in H$ e $k \in K$.
:::

Il prodotto diretto $G \times H$ della @def:sdp-direct-product è il prodotto diretto interno dei suoi sottogruppi $G \times \{e\}$ e $\{e\} \times H$. Entrambi sono normali, come abbiamo visto nella @sec:sdp-external, si intersecano solo in $(e, e)$, e $(g, e)(e, h) = (g, h)$. Il teorema seguente dà il viceversa.

::: lemma lem:sdp-commute (Sottogruppi normali che si intersecano solo nell'identità)
Siano $H$ e $K$ sottogruppi normali di $G$ con $H \cap K = \{e\}$. Allora $hk = kh$ per ogni $h \in H$ e $k \in K$.
:::

::: proof
Consideriamo il commutatore $c = h k h^{-1} k^{-1}$. Scriviamolo come $c = (h k h^{-1}) k^{-1}$. Poiché $K$ è normale, $h k h^{-1} \in K$, quindi $c \in K$. Scriviamolo come $c = h (k h^{-1} k^{-1})$. Poiché $H$ è normale, $k h^{-1} k^{-1} \in H$, quindi $c \in H$. Quindi $c \in H \cap K = \{e\}$, e $hk = kh$.
:::

::: theorem thm:sdp-internal-direct (Prodotti diretti interno ed esterno)
Sia $G$ il prodotto diretto interno di $H$ e $K$. Allora l'applicazione
$$ f \colon H \times K \to G, \qquad f(h, k) = hk $$
è un isomorfismo. Ogni elemento di $G$ è un prodotto $hk$ con $h \in H$ e $k \in K$ in modo unico.
:::

::: proof
L'applicazione $f$ è un omomorfismo. Per il @lem:sdp-commute possiamo far passare $k_1$ oltre $h_2$:
$$ f(h_1, k_1) f(h_2, k_2) = h_1 k_1 h_2 k_2 = h_1 h_2 k_1 k_2 = f(h_1 h_2, k_1 k_2) . $$
L'applicazione è suriettiva, poiché $HK = G$. Il suo nucleo è l'insieme delle coppie con $hk = e$, cioè $h = k^{-1}$. Questo elemento appartiene a $H \cap K = \{e\}$, quindi $h = k = e$, e $f$ è iniettiva. Un omomorfismo biiettivo è un isomorfismo. L'unicità dei fattori è l'iniettività di $f$.
:::

Per i gruppi finiti possiamo sostituire la terza condizione con un conteggio. Se $H$ e $K$ sono normali con $H \cap K = \{e\}$, allora $|HK| = |H| \cdot |K|$ per la formula del prodotto (@prop:cos-product-formula). Quindi $HK = G$ esattamente quando $|H| \cdot |K| = |G|$.

Ogni condizione della definizione è necessaria. In $S_3$ i sottogruppi $A_3 = \langle (1\ 2\ 3) \rangle$ e $K = \langle (1\ 2) \rangle$ si intersecano in $\{e\}$, e $|A_3| \cdot |K| = 6$, quindi $A_3 K = S_3$. Ma $K$ non è normale, e $S_3$ non è abeliano, quindi non è isomorfo a $\mathbb{Z}/3 \times \mathbb{Z}/2$. Il pannello sinistro della @fig:sdp-opening nell'introduzione mostra $\mathbb{Z}/3 \times \mathbb{Z}/2$, e il pannello destro mostra $S_3$. La sezione successiva trova un prodotto che si adatta a $S_3$.

## Esempi

::: example ex:sdp-internal (Prodotti diretti interni)
1. Il gruppo di Klein $V_4 = \{e, a, b, c\}$ della @def:grp-klein-four è abeliano, quindi ogni sottogruppo è normale. I sottogruppi $\langle a \rangle$ e $\langle b \rangle$ si intersecano in $\{e\}$, e il loro prodotto ha $2 \cdot 2 = 4$ elementi. Quindi $V_4 \cong \mathbb{Z}/2 \times \mathbb{Z}/2$. La coppia $\langle a \rangle$, $\langle c \rangle$ funziona altrettanto bene, quindi i fattori non sono determinati dal gruppo.
2. In $\mathbb{Z}/6$, i sottogruppi $\{0, 2, 4\} \cong \mathbb{Z}/3$ e $\{0, 3\} \cong \mathbb{Z}/2$ si intersecano in $\{0\}$, e $3 \cdot 2 = 6$. Questo è $\mathbb{Z}/6 \cong \mathbb{Z}/3 \times \mathbb{Z}/2$ ancora una volta, come nel @thm:sdp-crt.
3. Il gruppo ciclico $\mathbb{Z}/4$ non è un prodotto diretto interno di due sottogruppi propri. Il suo unico sottogruppo di ordine 2 è $\{0, 2\}$, e due sottogruppi di ordine 2 dovrebbero intersecarsi in $\{0\}$.
4. Sia $G$ abeliano di ordine $mn$ con $\gcd(m, n) = 1$. Poni $H = \{g : g^m = e\}$ e $K = \{g : g^n = e\}$. Allora $G$ è il prodotto diretto interno di $H$ e $K$ (@exr:sdp-coprime-split). Il Capitolo 8 parte da questa scomposizione.
:::

## L'esagono

Il gruppo diedrale $D_6$ dell'esagono regolare ha 12 elementi: le rotazioni $e, r, \dots, r^5$ e le riflessioni $s, rs, \dots, r^5 s$ (@thm:grp-dihedral-elements). Troviamone due sottogruppi normali.

La rotazione di 180° $r^3$ commuta con ogni elemento. Commuta con le rotazioni, e $s r^3 = r^{-3} s = r^3 s$ per la regola $s r^k = r^{-k} s$ della @prop:grp-dihedral-relations, poiché $r^6 = e$. Quindi $K = \{e, r^3\}$ è un sottogruppo normale di ordine 2.

Sia $H = \{e, r^2, r^4, s, r^2 s, r^4 s\}$. Le rotazioni di $120$ e $240$ gradi e le tre riflessioni in $H$ mandano il triangolo di vertici $p_1, p_3, p_5$ in sé stesso. Quindi $H$ è il gruppo $D_3$ di questo triangolo, e $D_3 \cong S_3$ grazie alla sua azione sui tre vertici. Il sottogruppo $H$ ha indice 2 in $D_6$, quindi è normale per la @prop:hom-index-two. Infine $r^3 \notin H$, quindi $H \cap K = \{e\}$, e $|H| \cdot |K| = 12$.

::: proposition prop:sdp-hexagon (Il gruppo dell'esagono)
$D_6 \cong S_3 \times \mathbb{Z}/2$. Il fattore $S_3$ è il gruppo del triangolo $p_1 p_3 p_5$, e il fattore $\mathbb{Z}/2$ è generato dal mezzo giro.
:::

La dimostrazione è il conteggio sopra con il @thm:sdp-internal-direct. Lo stesso ragionamento funziona per $D_n$ con $n = 2m$ e $m$ dispari (@exr:sdp-dihedral-product). Per $D_4$ non funziona. Ogni sottogruppo di ordine 4 in $D_4$ contiene il mezzo giro $r^2$, e l'unico sottogruppo normale di ordine 2 è $\{e, r^2\}$. Infatti $D_4$ non è affatto un prodotto diretto di due sottogruppi propri (@chk:sdp-internal).

::: check chk:sdp-internal
1. In $\mathbb{Z}/12$, dimostra che $\langle 4 \rangle$ e $\langle 3 \rangle$ danno un prodotto diretto interno. Quale prodotto di gruppi ciclici è?
2. Scrivi $U(8) = \{1, 3, 5, 7\}$ come prodotto diretto interno di due sottogruppi di ordine 2.
3. Spiega perché $D_4$ non è isomorfo a $H \times K$ per gruppi $H$ di ordine 4 e $K$ di ordine 2 qualsiasi.
:::
