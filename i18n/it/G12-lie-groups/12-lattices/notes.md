---
title: Note
source: content/G12-lie-groups/12-lattices/notes.md
source_hash: "6e91923f"
translator: agent
reviewed_by: ""
---

## Storia

La riduzione è più antica dei gruppi di Lie. Cominciò con le forme quadratiche: una base $v_1, \dots, v_n$ di un reticolo dà la forma $\sum_{i,j} \langle v_i, v_j \rangle x_ix_j$, e una buona base dà coefficienti piccoli. Lagrange e Gauss trattarono due variabili e Hermite trattò $n$ variabili intorno al 1850 [@hermite1851]. Minkowski fece dei reticoli di punti e dei corpi convessi l'oggetto di un libro, la geometria dei numeri [@minkowski1896]. I libri [@cassels1997] e il volume T2 di questo manuale proseguono in questa direzione.

Nel 1945 Siegel dimostrò il teorema del valore medio [@siegel1945b], e un anno dopo Mahler pubblicò l'articolo con il suo criterio [@mahler1946]. Macbeath e Rogers tornarono al teorema del valore medio nel 1958 [@macbeathrogers1958]. Nel 1962 Borel e Harish-Chandra dimostrarono che i punti interi di un gruppo semisemplice su $\mathbb{Q}$ formano un reticolo [@borelharishchandra1962]. E, nello stesso anno, Mostow e Tamagawa [@mostowtamagawa1962] dimostrarono il criterio di compattezza che Godement aveva congetturato. Nel @thm:mahl-siegel e il @thm:mahl-mahler abbiamo seguito l'ordine moderno consueto: prima la riduzione delle basi, poi il criterio.

## Lavori recenti

Lo spazio $X_n$ è ormai uno strumento principale della teoria dei numeri, perché le domande sugli interi diventano domande sulle orbite. Oppenheim congetturò che una forma quadratica indefinita non degenere in almeno tre variabili assume valori interi non nulli arbitrariamente piccoli, a meno che non sia un multiplo di una forma a coefficienti razionali. Margulis dimostrò ciò studiando le orbite di $SO(2, 1)$ in $X_3$ [@margulis1989]. Il @lem:mahl-closed-orbit è il caso eccezionale: per una forma intera l'orbita è chiusa.

La Sezione 12.8 contiene un analogo per due numeri contemporaneamente. La congettura di Littlewood afferma che $\inf_q q\,\lVert q\alpha \rVert\,\lVert q\beta \rVert = 0$ per ogni $\alpha$ e $\beta$ reali. Si tratta di un enunciato sulle orbite di un gruppo di matrici diagonali in $X_3$. Einsiedler, Katok e Lindenstrauss dimostrarono che l'insieme delle eccezioni $(\alpha, \beta)$ ha dimensione di Hausdorff $0$ [@einsiedlerkatoklindenstrauss2006]. La congettura stessa è ancora aperta. I numeri mal approssimabili, invece, non sono rari: formano un insieme di dimensione di Hausdorff piena. Dani usò un teorema di Schmidt di questo tipo per matrici per dimostrare che le orbite limitate costituiscono un insieme grande [@dani1985].

## Altri libri

Il libro standard sui reticoli nei gruppi di Lie è [@raghunathan1972], e [@margulis1991] tratta i gruppi semisemplici. [@einsiedlerward2011] usa gli spazi $X_2$ e $\mathrm{Heis}/\Gamma$ nella teoria ergodica, con un capitolo sulle frazioni continue e uno sul flusso geodetico. La geometria iperbolica di $\mathcal{F}$ appartiene al volume G2, e i flussi su $X_n$ al volume X8.

Mathlib ha il dominio $\mathcal{F}$ come `ModularGroup.fd`, e la parte 1 del @thm:mahl-modular come `ModularGroup.exists_smul_mem_fd` [@mathlib2026]. Ha il covolume di un sottogruppo come `MeasureTheory.covolume`. Non ha gli insieme di Siegel, il criterio di Mahler né il teorema del valore medio di Siegel.
