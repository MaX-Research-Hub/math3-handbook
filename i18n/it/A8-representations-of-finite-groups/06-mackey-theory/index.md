---
title: Teoria di Mackey
source: content/A8-representations-of-finite-groups/06-mackey-theory/index.md
source_hash: "156ece0c"
translator: agent
reviewed_by: ""
---

Nel Capitolo 5 abbiamo indotto il carattere $\varepsilon$ di $H = \{1, (1\ 2)\}$ a $S_3$ e abbiamo trovato $\operatorname{Ind}\varepsilon = \operatorname{sgn} + \chi$, che è riducibile. Abbiamo anche indotto un carattere di $C_3$ e trovato il carattere irriducibile $\chi$. Che cosa decide tra i due casi? Raggruppiamo i sei elementi di $S_3$ negli insiemi $HgH$. L'insieme $H$ ha $2$ elementi e l'insieme $H(1\ 3)H$ contiene gli altri $4$ (@fig:mck-opening). Ciascun insieme di questo tipo dà un termine nella norma di un carattere indotto, e l'insieme $H$ dà sempre $\langle \psi, \psi \rangle$. La norma è $1$ solo quando gli altri termini sono $0$.

::: figure fig:mck-opening {fig=a8-mck-opening width=0.95}
I sei elementi di $S_3$ in una griglia, con una riga per ogni classe laterale sinistra $gH$ e una colonna per ogni classe laterale destra $Hg$ di $H = \{1, (1\ 2)\}$. La classe laterale doppia $H$ è la casella colorata di dimensione $2$, e la classe laterale doppia $H(1\ 3)H$ contiene gli altri $4$ elementi. A differenza delle classi laterali, le due classi laterali doppie hanno dimensioni diverse.
:::

Questo capitolo calcola la restrizione di una rappresentazione indotta a un secondo sottogruppo. La risposta di Mackey è una somma sulle classi laterali doppie $KsH$, e dà un criterio di irriducibilità per una rappresentazione indotta. Quando il sottogruppo è normale, il teorema di Clifford descrive la restrizione di una rappresentazione irriducibile, e il gruppo d'inerzia di un carattere riduce lo studio di $G$ a un gruppo più piccolo. Per un prodotto semidiretto con un sottogruppo normale abeliano, questo dà tutti i caratteri irriducibili: il metodo del piccolo gruppo. Le ultime sezioni trovano tutti i caratteri irriducibili di $\mathrm{GL}_2$ su un campo finito e i loro gradi, come promesso in A4, Sezione 10.8. Un pacchetto Go trova le classi laterali doppie e i gradi per primi piccoli.

## Obiettivi

Dopo questo capitolo saprai:

- trovare le classi laterali doppie di due sottogruppi e contarne gli elementi;
- enunciare e dimostrare la formula di Mackey per i caratteri e per i moduli;
- verificare se una rappresentazione indotta è irriducibile con il criterio di Mackey;
- usare il teorema di Clifford e il gruppo d'inerzia per restringere una rappresentazione a un sottogruppo normale;
- elencare i caratteri irriducibili di un prodotto semidiretto con un sottogruppo normale abeliano;
- trovare i caratteri irriducibili di $\mathrm{GL}_2$ su un campo finito e i loro gradi.

## Prerequisiti

Dal Capitolo 3 servono i caratteri e il loro prodotto scalare (@def:chor-character, @def:chor-inner-product), e le relazioni di ortogonalità (@thm:chor-orthogonality). Servono anche il criterio $\langle \chi, \chi \rangle = 1$ (@thm:chor-irreducibility), il numero di caratteri irriducibili (@thm:chor-basis) e la somma dei quadrati dei gradi (@cor:chor-sum-squares). Dal Capitolo 4 servono i sollevamenti da un quoziente (@prop:ctab-lift) e i nuclei (@def:ctab-kernel). Dal Capitolo 5 servono i caratteri indotti (@thm:indr-induced-character), la reciprocità di Frobenius (@thm:indr-frobenius-reciprocity), la formula del prodotto (@prop:indr-push-pull) e le azioni doppiamente transitive (@thm:indr-doubly-transitive). Da A3 servono le [[coset|classi laterali]], il teorema orbita-stabilizzatore (@thm:act-orbit-stabilizer) e i [[semidirect-product|prodotti semidiretti]] (@def:sdp-semidirect). Da A4 servono le classi di $\mathrm{GL}_2$ su un campo finito (@prop:canf-classes-gl2), e da A6 il [[induced-module|modulo indotto]] (@def:hadj-induced-module).
