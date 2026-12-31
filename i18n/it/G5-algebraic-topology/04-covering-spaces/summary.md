---
title: Riepilogo
source: content/G5-algebraic-topology/04-covering-spaces/summary.md
source_hash: "5bb0f837"
translator: agent
reviewed_by: ""
---

- Un'applicazione di rivestimento è un'applicazione per la quale ogni punto ha un intorno aperto uniformemente rivestito. Su una base connessa, tutte le fibre hanno lo stesso numero di punti (@def:covr-covering, @lem:covr-sheets-constant).
- I sollevamenti da uno spazio connesso che coincidono in un punto coincidono dappertutto. Cammini e omotopie si sollevano (@prop:covr-unique-lift, @thm:covr-homotopy-lifting, @cor:covr-path-homotopy).
- Il gruppo $\pi_1(X, x_0)$ agisce a destra sulla fibra, $p_*$ è iniettivo sullo stabilizzatore $H$ di $\tilde{x}_0$, e il numero di fogli è l'indice di $H$. Gli altri punti della fibra danno i coniugati di $H$ (@prop:covr-injective, @prop:covr-sheets, @lem:covr-conjugate).
- Un'applicazione $f$ da uno spazio connesso per archi e localmente connesso per archi si solleva esattamente quando $f_* \pi_1(Y) \subseteq p_* \pi_1(\tilde{X})$. Così ogni applicazione $\mathbb{R}P^2 \to S^1$ è nullomotopa, e due rivestimenti sono isomorfi esattamente quando i loro sottogruppi sono coniugati (@thm:covr-lifting-criterion, @prop:covr-rp2-circle, @prop:covr-isomorphic).
- Il gruppo di rivestimento è $N(H) / H$, e il rivestimento è normale esattamente quando $H$ è normale (@thm:covr-deck-group).
- Per un'azione di tipo rivestimento di $G$ su uno spazio semplicemente connesso e localmente connesso per archi $Y$, il gruppo di $Y / G$ è $G$. Questo dà $\pi_1(\mathbb{R}P^n) = \mathbb{Z}/2$ per $n \ge 2$, il gruppo della bottiglia di Klein, e $\pi_1(L(m, r)) = \mathbb{Z}/m$ (@thm:covr-orbit, @cor:covr-rpn, @ex:covr-klein, @prop:covr-lens).
- Uno spazio connesso per archi, localmente connesso per archi e semilocalmente semplicemente connesso ha un rivestimento universale, formato dalle classi di cammini da $x_0$. I suoi rivestimenti connessi corrispondono alle classi di coniugazione dei sottogruppi di $\pi_1$, con l'ordine invertito (@thm:covr-universal, @thm:covr-classification).
- I rivestimenti di un bouquet sono i grafi di Schreier, e quelli finiti sono dati da tuple di permutazioni. Così ogni sottogruppo di un gruppo libero è libero, di rango $n (k - 1) + 1$ per indice $n$ in $F_k$ (@prop:covr-schreier, @cor:covr-permutations, @cor:covr-nielsen-schreier).
- La piegatura decide l'appartenenza e l'indice finito per i sottogruppi finitamente generati di un gruppo libero, e la ricorsione di Hall conta i sottogruppi di indice $n$ (@prop:covr-folding, @prop:covr-hall-count).
- Il gruppo delle trecce è il gruppo dello spazio di $n$ punti nel piano, e si proietta su $S_n$ con nucleo il gruppo delle trecce pure (@prop:covr-braids).
- I quaternioni unitari rivestono $SO(3)$ due volte, quindi $\pi_1(SO(3)) = \mathbb{Z}/2$, e questo spiega il trucco della cintura (Sezione 4.7).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\tilde{X}$ | un rivestimento di $X$ | @sec:covr-lifting |
| $p^{-1}(x)$ | la fibra di $p$ sopra il punto $x$ | @sec:covr-lifting |
| $\tilde{f}$ | un sollevamento di un'applicazione $f$ attraverso un rivestimento | @sec:covr-lifting |
| $\tilde{x} \cdot [f]$ | l'estremo del sollevamento da $\tilde{x}$ di un laccio $f$ | @sec:covr-lifting |
| $H$ | il sottogruppo $p_* \pi_1(\tilde{X}, \tilde{x}_0)$ di un rivestimento | @sec:covr-lifting |
| $\operatorname{Deck}(\tilde{X})$ | il gruppo di rivestimento di un rivestimento | @sec:covr-deck |
| $N(H)$ | il normalizzatore di $H$ in $\pi_1(X, x_0)$ | @sec:covr-deck |
| $L(m, r)$ | lo spazio lenticolare, lo spazio delle orbite di $S^3$ per $\mathbb{Z}/m$ | @sec:covr-deck |
| $W$ | l'orecchino delle Hawaii | @sec:covr-classification |
| $X_H$ | il rivestimento che corrisponde al sottogruppo $H$ | @sec:covr-classification |
| $X_k$ | il bouquet di $k$ circonferenze | @sec:covr-graphs |
| $\Sigma_H$ | il grafo di Schreier di un sottogruppo $H$ di un gruppo libero | @sec:covr-graphs |
| $\mathrm{Conf}_n$, $\mathrm{UConf}_n$ | gli spazi delle $n$-uple ordinate e disordinate di punti distinti nel piano | @sec:covr-graphs |
| $B_n$, $P_n$ | il gruppo delle trecce e il gruppo delle trecce pure su $n$ fili | @sec:covr-graphs |
