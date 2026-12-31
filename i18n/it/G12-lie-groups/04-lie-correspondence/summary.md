---
title: Riepilogo
source: content/G12-lie-groups/04-lie-correspondence/summary.md
source_hash: "164a13ec"
translator: agent
reviewed_by: ""
---

- Ogni sottoalgebra $\mathfrak{h}$ di $\mathfrak{g}$ è l'algebra di un unico sottogruppo di Lie connesso, il gruppo generato da $\exp \mathfrak{h}$ (@thm:lcor-subgroup). Un'applicazione liscia in $G$ con valori in esso è liscia anche come applicazione in esso (@lem:lcor-leaf).
- Il rivestimento universale di un gruppo di Lie connesso è un gruppo di Lie. Il nucleo della proiezione è discreto, centrale e isomorfo a $\pi_1(G)$ (@thm:lcor-universal-cover-group). Quindi $\pi_1(G)$ è abeliano (@prop:lcor-pi1-abelian).
- Se $G$ è semplicemente connesso, ogni omomorfismo delle algebre si integra in un unico omomorfismo dei gruppi (@thm:lcor-integrate). Per un $G$ connesso questo succede esattamente quando il suo integrale su $\widetilde G$ è banale su $\pi_1(G)$ (@cor:lcor-descend).
- Ogni algebra di Lie reale di dimensione finita è l'algebra di un gruppo di Lie semplicemente connesso (@thm:lcor-lie-third). La dimostrazione è completa per le algebre con centro $0$ e per le algebre risolubili, negli altri casi usa il teorema di Ado.
- I gruppi connessi con una stessa algebra sono i quozienti di quello semplicemente connesso per sottogruppi centrali discreti (@cor:lcor-equivalence).
- $\mathrm{Spin}(n)$ è $SU(2)$, $SU(2) \times SU(2)$, $Sp(2)$ e $SU(4)$ per $n = 3, 4, 5, 6$. $SL(2, \mathbb{C})$ riveste $SO(1, 3)_0$ (@thm:lcor-low-rank).
- Il gruppo di rivestimento universale di $SL(2, \mathbb{R})$ non è un gruppo di matrici (@thm:lcor-not-matrix).
- $SU(n)$ e $SL(n, \mathbb{C})$ hanno le stesse rappresentazioni, continue e olomorfe (@prop:lcor-unitary-trick).
- Un cammino di rotazioni si solleva passo per passo (@alg:lcor-lift). L'angolo del fattore polare dà il numero di avvolgimento in $SL(2, \mathbb{R})$ (@alg:lcor-winding).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathcal{D}^{\mathfrak{h}}$ | la distribuzione invariante a sinistra della sottoalgebra $\mathfrak{h}$ | @sec:lcor-subgroups |
| $\widetilde{G}$ | il gruppo di rivestimento universale di $G$ | @sec:lcor-universal-cover |
| $\widetilde{F}$ | l'integrale di un omomorfismo sul gruppo di rivestimento universale | @sec:lcor-integrate |
| $\operatorname{Aut}(G)$ | il gruppo degli automorfismi di $G$ | @sec:lcor-third |
| $\mathrm{Spin}(n)$ | il gruppo di spin, il gruppo di rivestimento universale di $SO(n)$ | @sec:lcor-spin |
| $\varphi_{\mathbb{C}}$ | l'estensione lineare complessa di $\varphi$ | @sec:lcor-not-matrix |
| $V_m$ | i polinomi omogenei di grado $m$ in due variabili, una rappresentazione di $SU(2)$ di dimensione $m + 1$ | @sec:lcor-unitary-trick |
| $\sigma(A)$ | il quaternione unitario con parte reale positiva associato alla rotazione $A$ | @sec:lcor-computing |
| $w(\gamma)$ | il numero di avvolgimento di un cammino chiuso in $SL(2, \mathbb{R})$ | @sec:lcor-computing
