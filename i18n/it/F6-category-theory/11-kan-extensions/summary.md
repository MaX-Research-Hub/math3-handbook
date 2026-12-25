---
title: Riepilogo
source: content/F6-category-theory/11-kan-extensions/summary.md
source_hash: "fa2934b7"
translator: agent
reviewed_by: ""
---

- Per un sottogruppo $H$ di $G$, la restrizione dai $G$-insiemi agli $H$-insiemi ha come aggiunto sinistro $X \mapsto G \times_H X$ e come aggiunto destro $X \mapsto \operatorname{Hom}_H(G, X)$ (@thm:kan-induced). Hanno $[G : H] \, |X|$ e $|X|^{[G : H]}$ elementi (@prop:kan-counts).
- Un'estensione di Kan sinistra di $F$ lungo $K$ è un funtore $\operatorname{Lan}_K F$ con una trasformazione universale $\eta \colon F \Rightarrow (\operatorname{Lan}_K F) K$ (@def:kan-left), e un'estensione di Kan destra è duale (@def:kan-right). Quando esistono per ogni $F$, sono l'aggiunto sinistro e l'aggiunto destro della restrizione $K^\ast$ (@thm:kan-adjoint).
- Colimiti e limiti sono le estensioni di Kan lungo il funtore verso $\mathsf{1}$ (@prop:kan-limits), e i $G$-insiemi indotti sono le estensioni di Kan lungo $\mathsf{B}H \to \mathsf{B}G$.
- La formula puntuale calcola $(\operatorname{Lan}_K F)(d)$ come colimite sulla categoria comma $(K \downarrow d)$, e $(\operatorname{Ran}_K F)(d)$ come limite su $(d \downarrow K)$ (@thm:kan-pointwise). Quindi le estensioni di Kan in una categoria cocompleta esistono lungo funtori da una categoria piccola a una localmente piccola, e $\eta$ è un isomorfismo lungo un $K$ pienamente fedele.
- Se $F \dashv G$, allora $G \cong \operatorname{Lan}_F 1$ e $F \cong \operatorname{Ran}_G 1$ (@thm:kan-adjoints), e gli aggiunti sinistri conservano le estensioni di Kan sinistre (@prop:kan-preserve).
- Ogni prefascio è il colimite dei rappresentabili $\mathsf{y}(c)$ sulla sua categoria degli elementi (@thm:kan-density). Un funtore $F$ da una categoria piccola a una categoria cocompleta si estende lungo $\mathsf{y}$ a un aggiunto sinistro, l'unica estensione che conserva i colimiti (@thm:kan-yoneda-extension).
- Un coend $\int^{c} H(c, c)$ è un cocuneo universale (@def:kan-coend). Le classi di coniugio di un gruppo e i prodotti bilanciati $A \times_H X$ sono coend, $\operatorname{Nat}(F, G)$ è un end (@prop:kan-end-nat), e la formula puntuale è un coend (@prop:kan-coend-formula).
- Il pacchetto `kan` calcola Lan, Ran e $G$-insiemi indotti per categorie e gruppi finiti (@alg:kan-lan, @alg:kan-ran).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $G \times_H X$ | il $G$-insieme indotto di un $H$-insieme $X$, le coppie $(g, x)$ a meno di $(g h, x) \sim (g, h x)$ | @sec:kan-induced |
| $\operatorname{Hom}_H(G, X)$ | il $G$-insieme coindotto di un $H$-insieme $X$, le applicazioni $\varphi$ da $G$ a $X$ con $\varphi(h g) = h \varphi(g)$ | @sec:kan-induced |
| $\operatorname{Lan}_{K} F$ | l'estensione di Kan sinistra di un funtore $F$ lungo un funtore $K$ | @sec:kan-definition |
| $\operatorname{Ran}_{K} F$ | l'estensione di Kan destra di un funtore $F$ lungo un funtore $K$ | @sec:kan-definition |
| $K^\ast$ | la restrizione lungo un funtore $K$, il funtore $S \mapsto S K$ tra categorie di funtori | @sec:kan-definition |
| $(K \downarrow d)$ | la categoria comma delle coppie $(c, a)$ con $a$ un morfismo da $K(c)$ a $d$ | @sec:kan-pointwise |
| $(d \downarrow K)$ | la categoria comma delle coppie $(c, a)$ con $a$ un morfismo da $d$ a $K(c)$ | @sec:kan-pointwise |
| $\int^{c} H(c, c)$ | il coend di un funtore $H$ sul prodotto dell'opposta di $\mathcal{C}$ con $\mathcal{C}$ | @sec:kan-coends |
| $\int_{c} H(c, c)$ | l'end di un funtore $H$ sul prodotto dell'opposta di $\mathcal{C}$ con $\mathcal{C}$ | @sec:kan-coends |
