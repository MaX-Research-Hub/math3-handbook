---
title: Quali gruppi sono amenabili?
source: content/G17-geometric-group-theory/07-amenability/05-amen-closure.md
source_hash: "29a191aa"
translator: agent
reviewed_by: ""
---

Per studiare un gruppo con insiemi finiti dobbiamo conoscerne bene la forma. Con le misure possiamo costruire nuovi gruppi amenabili a partire da quelli vecchi senza vederne la forma.

::: theorem thm:amen-closure (Proprietà di chiusura)
Sia $G$ un gruppo.

1. Se $G$ è amenabile, allora ogni sottogruppo $H$ di $G$ è amenabile.
2. Se $G$ è amenabile e $N$ è un sottogruppo normale, allora $G/N$ è amenabile.
3. Se $N$ è un sottogruppo normale e tutti e due i gruppi $N$ e $G/N$ sono amenabili, allora $G$ è amenabile.
4. Sia $G$ l'unione di sottogruppi amenabili, due qualsiasi dei quali siano sempre contenuti in un terzo. Allora $G$ è amenabile.
:::

::: proof
Sia $\mu$ una misura invariante su $G$ nelle parti 1 e 2.

*1.* Scegli un insieme $R$ con un elemento in ogni classe laterale $Hx$, così ogni elemento di $G$ è $yr$ con $y \in H$ e $r \in R$ unici. Per $A \subseteq H$ poni $\nu(A) = \mu(AR)$. Insiemi disgiunti $A, A' \subseteq H$ hanno insiemi $AR$ e $A'R$ disgiunti. Inoltre $HR = G$ e $(hA)R = h(AR)$. Quindi $\nu$ è una misura invariante su $H$.

*2.* Sia $\pi \colon G \to G/N$ la proiezione. Allora $\nu(B) = \mu(\pi^{-1}(B))$ è una misura invariante su $G/N$, poiché $\pi^{-1}(\pi(g)B) = g\pi^{-1}(B)$.

*3.* Siano $\nu$ e $\lambda$ misure invarianti su $N$ e $G/N$. Per $A \subseteq G$ e $g \in G$ poni $f_A(g) = \nu(g^{-1}A \cap N)$, la parte della classe laterale $gN$ che $A$ riempie. Per $n \in N$ si ha $(gn)^{-1}A \cap N = n^{-1}(g^{-1}A \cap N)$, quindi $f_A(gn) = f_A(g)$. Quindi $f_A$ è una funzione limitata su $G/N$, e definiamo
$$ \mu(A) = \int_{G/N} f_A \, d\lambda . $$ {#eq:amen-extension}
Se $A$ e $A'$ sono disgiunti, allora $f_{A \cup A'} = f_A + f_{A'}$, quindi $\mu$ è additiva, e $f_G = 1$ dà $\mu(G) = 1$. Per $u \in G$ si ha $f_{uA}(g) = \nu(g^{-1}uA \cap N) = f_A(u^{-1}g)$. Per il @lem:amen-integral l'integrale di questa funzione su $G/N$ è uguale a quello di $f_A$. Quindi $\mu(uA) = \mu(A)$.

*4.* Sia $K$ un sottogruppo finitamente generato di $G$. Ogni suo generatore sta in uno dei sottogruppi dati, quindi tutti stanno in un sottogruppo comune. Per la parte 1 il gruppo $K$ è amenabile. Ora usa la @prop:amen-local.
:::

::: corollary cor:amen-solvable (Gruppi risolubili)
Ogni gruppo risolubile è amenabile. Più in generale, un gruppo è amenabile se ha un sottogruppo risolubile di indice finito.
:::

::: proof
Un gruppo abeliano finitamente generato ha crescita polinomiale, quindi è amenabile (@prop:amen-growth). Per la @prop:amen-local ogni gruppo abeliano è amenabile. Un gruppo risolubile ha una serie $G = G_0 \supseteq G_1 \supseteq \dots \supseteq G_n = 1$ in cui ogni $G_{i+1}$ è normale in $G_i$ con quoziente abeliano (@def:solv-solvable). Risali da $G_n$ a $G_0$ con la parte 3 del @thm:amen-closure.

Sia $H$ un sottogruppo risolubile di indice finito in $G$. L'intersezione $N$ dei coniugati $gHg^{-1}$ è normale, e ha indice finito, poiché i coniugati sono in numero finito. Il gruppo $N$ è risolubile come sottogruppo di $H$ (@thm:solv-closure). Il gruppo finito $G/N$ è amenabile, quindi lo è anche $G$.
:::

::: corollary cor:amen-free-subgroup (Sottogruppi liberi)
Un gruppo con un sottogruppo libero di rango $2$ non è amenabile.
:::

::: proof
Altrimenti $F_2$ sarebbe amenabile per la parte 1 del @thm:amen-closure, ma $h = 2$ per $F_2$ (@ex:amen-first).
:::

::: example ex:amen-list (Gruppi che conosciamo)
Il gruppo del lampionaio $L_2$ e $BS(1, 2)$ sono risolubili, quindi sono amenabili. Per $L_2$ abbiamo visto gli insiemi, e per $BS(1, 2)$ li trovi nell'@exr:amen-solvable-sets. Questi gruppi hanno crescita esponenziale. Il gruppo $SL(2, \mathbb{Z})$ ha un sottogruppo libero di rango $2$ (@ex:hypg-sanov), quindi non è amenabile. Lo stesso vale per ogni gruppo iperbolico che è infinito e non contiene $\mathbb{Z}$ come sottogruppo di indice finito (@thm:hypg-free-subgroup). Un esempio è il gruppo fondamentale di una superficie chiusa di genere almeno $2$.
:::

## I gruppi elementari

Quali gruppi otteniamo se partiamo dai gruppi amenabili più semplici e usiamo solo le quattro operazioni?

::: definition def:amen-elementary (Gruppo elementare amenabile)
Chiamiamo *chiusa* una classe di gruppi se contiene, con ogni suo membro, tutti i gruppi isomorfi, e poi tutti i sottogruppi, i quozienti e le estensioni dei membri, e tutte le unioni di membri come nella parte 4 del @thm:amen-closure. Un **gruppo elementare amenabile** è un gruppo che sta in ogni classe chiusa che contiene tutti i gruppi finiti e tutti i gruppi abeliani.
:::

I gruppi amenabili formano una classe così, quindi ogni gruppo elementare amenabile è amenabile. I gruppi risolubili sono elementari amenabili. Ogni gruppo amenabile è elementare? Day osservò nel 1957 che non era noto [@day1957]. La risposta è no: il gruppo $\mathfrak{G}$ di Grigorchuk è amenabile per la sua crescita. Ma un gruppo elementare amenabile finitamente generato in cui ogni elemento ha ordine finito è finito, e $\mathfrak{G}$ è un gruppo infinito di questo tipo (@thm:grow-grigorchuk). L'@exr:amen-chou contiene la dimostrazione. La @fig:amen-map ordina le classi.

::: figure fig:amen-map {fig=g17-amen-map width=1.0}
Classi di gruppi finitamente generati, ognuna contenuta nella successiva, con un esempio che non sta nella classe precedente. A destra della linea i gruppi non sono amenabili. Quasi tutti quelli che conosciamo hanno un sottogruppo libero di rango $2$, e la Sezione 7.8 ne presenta alcuni che non lo hanno. Il gruppo $A_5 \wr \mathbb{Z}$ è il gruppo del lampionaio con lampadine in $A_5$ al posto di $\mathbb{Z}/2$, e $B(2, 665)$ è un gruppo di Adian della Sezione 7.8.
:::

::: check chk:amen-closure
1. Il gruppo di tutte le permutazioni di $\mathbb{N}$ che spostano solo un numero finito di elementi è amenabile? È finitamente generato?
2. Sia $G$ l'unione di una successione crescente di gruppi che non sono tutti amenabili. Allora $G$ non è mai amenabile?
3. Nella parte 3 del teorema poni $G = \mathbb{Z}$ e $N = 2\mathbb{Z}$. Quale misura dell'insieme dei multipli di $4$ dà l'@eq:amen-extension?
:::
