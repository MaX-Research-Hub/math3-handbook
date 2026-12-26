---
title: Riepilogo
source: content/A3-groups/04-group-actions/summary.md
source_hash: "1e0e403a"
translator: agent
reviewed_by: ""
---

- Un'azione di un gruppo $G$ su un insieme $X$ è una regola $g \cdot x$ con $e \cdot x = x$ e $g \cdot (h \cdot x) = (gh) \cdot x$ (@def:act-action). Un'azione equivale a un omomorfismo $G \to S_X$, ed è fedele quando questo omomorfismo è iniettivo.
- Le orbite $G \cdot x$ formano una partizione di $X$. Lo stabilizzatore $G_x$ è un sottogruppo, e $G_{g \cdot x} = g G_x g^{-1}$. Un'azione con un'unica orbita è transitiva.
- Teorema orbita-stabilizzatore: $|G \cdot x| = [G : G_x]$, quindi $|G| = |G \cdot x| \cdot |G_x|$ (@thm:act-orbit-stabilizer). Il cubo ha $6 \cdot 4 = 24$ rotazioni, e queste agiscono sulle quattro diagonali come $S_4$.
- Teorema di Cayley: ogni gruppo di ordine $n$ è un sottogruppo di $S_n$, tramite l'azione su sé stesso per moltiplicazione a sinistra. L'azione sulle classi laterali di un sottogruppo di indice $n$ dà un omomorfismo in $S_n$, e quindi un sottogruppo il cui indice è il più piccolo primo che divide $|G|$ è normale.
- Per coniugio le orbite sono le classi di coniugio, con $|\operatorname{cl}(x)| = [G : C_G(x)]$, e un sottogruppo $H$ ha $[G : N_G(H)]$ coniugati. L'equazione delle classi è $|G| = |Z(G)| + \sum [G : C_G(x_i)]$.
- Un $p$-gruppo che agisce su $X$ soddisfa $|X| \equiv |X^P| \pmod p$. Quindi un $p$-gruppo diverso da $\{e\}$ ha un centro diverso da $\{e\}$, e ogni gruppo di ordine $p^2$ è abeliano.
- Lemma di Burnside: il numero di orbite è il numero medio di punti fissi (@thm:act-burnside). Con questo si contano 6 colorazioni di una griglia 2 per 2, 14 collane di sei grani in due colori e 10 colorazioni in due colori delle facce di un cubo.
- Teorema di Cauchy: se un primo $p$ divide $|G|$, allora $G$ ha un elemento di ordine $p$ (@thm:act-cauchy). La dimostrazione fa sì che $\mathbb{Z}/p$ permuti le $p$-tuple con prodotto $e$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $G \cdot x$ | l'orbita di $x$ | @sec:act-orbits |
| $G_x$ | lo stabilizzatore di $x$ | @sec:act-orbits |
| $X^g$ | i punti fissati da $g$ | @sec:act-orbits |
| $X^G$ | i punti fissati da ogni elemento di $G$ | @sec:act-orbits |
| $\operatorname{cl}(x)$ | la classe di coniugio di $x$ | @sec:act-class-equation |
| $C_G(x)$ | il centralizzatore di $x$ | @sec:act-class-equation |
| $N_G(H)$ | il normalizzatore del sottogruppo $H$ | @sec:act-class-equation |
