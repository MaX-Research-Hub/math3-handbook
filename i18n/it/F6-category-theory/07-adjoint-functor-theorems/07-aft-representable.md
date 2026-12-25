---
title: Funtori rappresentabili
source: content/F6-category-theory/07-adjoint-functor-theorems/07-aft-representable.md
source_hash: "3fc13d47"
translator: agent
reviewed_by: ""
---

Un funtore $H \colon \mathcal{C} \to \mathsf{Set}$ è rappresentabile quando $H \cong \mathcal{C}(A, -)$ per un oggetto $A$ (@def:yon-representable). Il Capitolo 4 ha mostrato che ciò accade esattamente quando la categoria degli elementi $\operatorname{el}(H)$ ha un oggetto iniziale (@thm:yon-elements). Con il @thm:aft-initial, ciò fornisce un criterio di rappresentabilità nella stessa forma del @thm:aft-general.

::: theorem thm:aft-representable (Teorema di rappresentabilità)
Sia $\mathcal{C}$ una categoria completa e sia $H \colon \mathcal{C} \to \mathsf{Set}$ un funtore. Allora $H$ è rappresentabile esattamente quando $H$ conserva i limiti ed esiste un insieme di coppie $(A_i, x_i)$, $i \in I$, con $x_i \in H(A_i)$, con la seguente proprietà. Per ogni oggetto $Y$ e ogni $y \in H(Y)$, esistono $i \in I$ e $h \colon A_i \to Y$ tali che $H(h)(x_i) = y$.
:::

::: proof
Se $H \cong \mathcal{C}(A, -)$, allora $H$ conserva i limiti per il @thm:lim-hom-preserves. Un elemento universale $x \in H(A)$ fornisce l'insieme $\{(A, x)\}$, con la proprietà richiesta per la @def:yon-universal-element.

Viceversa, sia $\mathbf{1} = \{\ast\}$. Un elemento $y \in H(Y)$ è un'applicazione $\mathbf{1} \to H(Y)$, quindi $\operatorname{el}(H)$ è la categoria comma $(\mathbf{1} \downarrow H)$. Poiché $H$ conserva i limiti, questa categoria è completa, per il @lem:aft-comma-complete. Le coppie $(A_i, x_i)$ formano un insieme debolmente iniziale di essa. Per il @thm:aft-initial, $\operatorname{el}(H)$ ha un oggetto iniziale, e per il @thm:yon-elements questo è un elemento universale di $H$. Quindi $H$ è rappresentabile.
:::

::: lean thm:aft-representable
:::

Il teorema usa l'insieme delle soluzioni nel singolo oggetto $\mathbf{1}$, mentre il @thm:aft-general ne richiederebbe uno per ogni insieme $X$. Seguono quattro esempi. Nei primi tre l'oggetto rappresentante può essere costruito esplicitamente, ma il teorema dimostra che esiste senza fornire la costruzione. Il quarto funtore non è rappresentabile.

1. Sia $H \colon \mathsf{Grp} \to \mathsf{Set}$ che manda $G$ nell'insieme delle coppie $(a, b) \in G \times G$ con $a^2 = b^3$. I prodotti e gli equalizzatori di gruppi sono calcolati sugli insiemi sottostanti (@prop:lim-grp-creates), e la relazione $a^2 = b^3$ vale in un prodotto o in un sottogruppo esattamente quando vale in ogni fattore o nel gruppo intero. Quindi $H$ conserva prodotti ed equalizzatori, e dunque tutti i limiti. Una coppia $(a, b)$ in $G$ appartiene al sottogruppo numerabile $\langle a, b \rangle$, per la @prop:aft-size-bound. Quindi le coppie $(K, (a, b))$ con $K$ un gruppo su un sottoinsieme di $\mathbb{N}$ forniscono l'insieme del teorema. L'oggetto rappresentante è il gruppo $\langle a, b \mid a^2 = b^3 \rangle$ presentato da generatori e relazioni (A3, Capitolo 11).
2. Sia $H \colon \mathsf{CRing} \to \mathsf{Set}$ che manda un anello commutativo nel suo insieme $R^{\times}$ delle unità. Un'unità di un prodotto è una famiglia di unità. Se $u$ è un'unità di $R$ che appartiene all'equalizzatore di $f, g \colon R \to R'$, allora anche $u^{-1}$ vi appartiene, poiché $f(u^{-1}) = f(u)^{-1} = g(u)^{-1} = g(u^{-1})$. Quindi $H$ conserva i limiti. Un'unità $u$ appartiene al sottoanello numerabile generato da $u$ e $u^{-1}$. Il teorema fornisce un oggetto rappresentante, e la @prop:yon-ring-units mostra che è $\mathbb{Z}[x, x^{-1}]$.
3. Sia $R$ un anello commutativo e siano $M$ e $N$ moduli su $R$. Sia $H \colon \mathsf{Mod}_R \to \mathsf{Set}$ che manda $L$ nell'insieme delle [[bilinear-map|applicazioni bilineari]] $M \times N \to L$. Conserva i limiti, poiché la bilinearità si verifica in ciascuna coordinata di un prodotto e nel modulo intero per un sottomodulo. Un'applicazione bilineare $b$ assume valori nel sottomodulo generato da $b(M \times N)$, che ha al massimo $\max(|M \times N|, |R|, \aleph_0)$ elementi. L'oggetto rappresentante è il [[tensor-product|prodotto tensoriale]] $M \otimes_R N$, con l'applicazione bilineare universale $(m, n) \mapsto m \otimes n$.
4. Sia $H \colon \mathsf{CBA} \to \mathsf{Set}$ che manda $B$ nell'insieme $B^{\mathbb{N}}$ delle successioni in $B$. È un prodotto di copie del funtore dimenticante, quindi conserva i limiti. Non è rappresentabile: un oggetto rappresentante sarebbe un'algebra di Boole completa libera su $\mathbb{N}$, che non esiste per la @sec:aft-question. Quindi, per il teorema, non esiste alcun insieme di coppie con la proprietà richiesta.

In topologia algebrica, il teorema di rappresentabilità di Brown stabilisce quando un funtore contravariante sulla categoria omotopica dei complessi CW connessi puntati è rappresentabile. La categoria omotopica ha pochi limiti, e due condizioni più deboli, sulle somme wedge di spazi e sui quadrati di Mayer-Vietoris, sostituiscono i limiti del @thm:aft-representable.

::: check chk:aft-representable
1. Quale gruppo rappresenta il funtore $\mathsf{Grp} \to \mathsf{Set}$ che manda $G$ nell'insieme dei suoi elementi $a$ con $a^2 = 1$?
2. Il funtore $\mathsf{Set} \to \mathsf{Set}$ che manda $X$ in $X \times X$ conserva i limiti? Quale insieme lo rappresenta?
3. Perché il funtore $\mathsf{Grp} \to \mathsf{Set}$ che manda $G$ nell'insieme dei suoi elementi di ordine esattamente $2$ non conserva i limiti?
:::
