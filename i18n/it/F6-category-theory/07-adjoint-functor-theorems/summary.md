---
title: Riepilogo
source: content/F6-category-theory/07-adjoint-functor-theorems/summary.md
source_hash: "6b8dc006"
translator: agent
reviewed_by: ""
---

- Un funtore che conserva i limiti non ha necessariamente un aggiunto sinistro. Il funtore da $\mathsf{Ord}^{\mathrm{op}}$ alla categoria con un solo oggetto e il funtore dimenticante delle algebre di Boole complete falliscono per motivi di grandezza (@sec:aft-question, @thm:aft-gaifman-hales).
- Una categoria completa con un insieme debolmente iniziale ha un oggetto iniziale, per un prodotto e un equalizzatore comune (@thm:aft-initial). Una categoria completa piccola è un preordine (@thm:aft-freyd-preorder).
- Un aggiunto sinistro in $X$ è un oggetto iniziale della categoria comma $(X \downarrow G)$ (@lem:aft-comma-initial), che è completa quando $G$ conserva i limiti (@lem:aft-comma-complete).
- Il teorema generale del funtore aggiunto sinistro: un funtore da una categoria completa ha un aggiunto sinistro esattamente quando conserva i limiti e soddisfa la condizione dell'insieme delle soluzioni (@thm:aft-general). Per gli insiemi parzialmente ordinati questa è la formula dell'@alg:aft-poset.
- Un limite alla grandezza degli oggetti generati fornisce gli insiemi delle soluzioni. Ciò dà i gruppi liberi, le abelianizzazioni e i moduli liberi (@prop:aft-free-group, @prop:aft-abelianization), e la compattificazione di Stone-Čech tramite il limite $2^{2^{|D|}}$ su uno spazio di Hausdorff con un insieme denso $D$ (@prop:aft-stone-cech).
- Una categoria completa e ben potenziata, con un insieme coseparatore ha un oggetto iniziale (@lem:aft-special-initial). Da ciò segue il teorema speciale del funtore aggiunto: un funtore da una tale categoria ha un aggiunto sinistro esattamente quando conserva i limiti (@thm:aft-special). L'intervallo $[0, 1]$ è un coseparatore degli spazi compatti di Hausdorff, e i gruppi non hanno un insieme coseparatore (@prop:aft-grp-no-coseparator).
- Un funtore verso $\mathsf{Set}$ su una categoria completa è rappresentabile esattamente quando conserva i limiti e ha un insieme delle soluzioni in un punto (@thm:aft-representable).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $(X \downarrow G)$ | la categoria comma dei morfismi da $X$ ai valori di un funtore $G$ | @sec:aft-general |
| $\operatorname{Sub}(X)$ | i sottooggetti di un oggetto $X$ | @sec:aft-special |
