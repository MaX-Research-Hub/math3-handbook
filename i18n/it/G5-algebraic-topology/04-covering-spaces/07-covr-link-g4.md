---
title: "Collegamento: il gruppo delle rotazioni"
source: content/G5-algebraic-topology/04-covering-spaces/07-covr-link-g4.md
source_hash: "ccc9c658"
translator: agent
reviewed_by: ""
---

G4 trova un laccio di rotazioni che non si può rimpicciolire, mentre lo stesso laccio percorso due volte sì. Questa sezione legge questo fatto come un enunciato su un rivestimento. I capitoli successivi non ne dipendono.

## Il gruppo delle rotazioni e il trucco della cintura {#sec:covr-link-belt link=G4}

G4 costruisce un'applicazione $\rho \colon S^3 \to SO(3)$ a partire dai quaternioni unitari, con $\rho(q)(v) = q v \bar{q}$ (@thm:lgp-su2-so3). È un omomorfismo su $SO(3)$ con nucleo $\{ 1, -1 \}$, e induce un omeomorfismo da $S^3 / \{ \pm 1 \} = \mathbb{R}P^3$ su $SO(3)$.

::: proposition prop:covr-so3 (Il gruppo fondamentale del gruppo delle rotazioni) {lean="none: the proof needs the cover of the rotation group by the sphere of dimension 3, which Mathlib does not have"}
L'applicazione $\rho$ è un rivestimento a $2$ fogli, $S^3$ è il rivestimento universale di $SO(3)$ e $\pi_1(SO(3)) \cong \mathbb{Z}/2$. La classe non banale è quella del laccio $\gamma$ delle rotazioni $R(\mathbf{n}, \theta)$, $0 \le \theta \le 2 \pi$, attorno a un asse $\mathbf{n}$.
:::

::: proof
Il gruppo $\{ 1, -1 \}$ agisce su $S^3$ con $q \mapsto -q$, e $\rho(-q) = \rho(q)$. Per il @lem:covr-finite-free l'azione è un'azione di tipo rivestimento, quindi l'applicazione quoziente $S^3 \to S^3 / \{ \pm 1 \}$ è un rivestimento (@thm:covr-orbit). Composta con l'omeomorfismo su $SO(3)$, è $\rho$. Quindi $\rho$ è un rivestimento a due fogli, con fibre $\{ q, -q \}$. La sfera $S^3$ è semplicemente connessa, quindi è il rivestimento universale, e $\pi_1(SO(3)) \cong \mathbb{Z}/2$ per il @cor:covr-rpn. Per la parte 2 del @thm:lgp-su2-so3, il sollevamento di $\gamma$ da $1$ è $\theta \mapsto \cos \frac{\theta}{2} + \sin \frac{\theta}{2} \, \mathbf{n}$, che termina in $-1$. Non è un laccio, quindi la classe di $\gamma$ non appartiene all'immagine di $\rho_*$, che è banale.
:::

G4 dimostra direttamente gli stessi due fatti su $\gamma$ (@prop:lgp-loop), con un lemma di sollevamento per $\rho$ che è il caso particolare del @thm:covr-homotopy-lifting. La proposizione li dà subito: $[\gamma]$ è l'elemento di ordine $2$, quindi $[\gamma] \ne 1$ e $[\gamma]^2 = 1$.

Il modello a palla di G4 (@prop:smf-so3-ball) mostra l'omotopia che rimpicciolisce $\gamma^2$. In esso, una rotazione di angolo $\theta \in [0, \pi]$ attorno all'asse $\mathbf{n}$ è il punto $\theta \mathbf{n}$ della palla chiusa di raggio $\pi$, e i punti antipodali della sfera di bordo rappresentano la stessa rotazione. Il laccio $\gamma$ parte dal centro $I$ lungo un diametro fino al punto di bordo $\pi \mathbf{n}$, riappare nel punto antipodale $-\pi \mathbf{n}$ e ritorna al centro. Il laccio $\gamma^2$ attraversa il bordo due volte. La @fig:covr-belt mostra l'omotopia in un piano per il centro.

::: figure fig:covr-belt {fig=g5-covr-belt width=1.0}
Il laccio $\gamma^2$ si rimpicciolisce nel modello a palla di $SO(3)$, disegnato in un piano per il centro. I punti antipodali della circonferenza di bordo sono una stessa rotazione, e ogni attraversamento del bordo è disegnato come una coppia di punti antipodali con lo stesso segno. (a) Il laccio $\gamma^2$ attraversa il bordo due volte, in alto e in basso, con la seconda coppia spostata leggermente per essere visibile. (b) La seconda coppia ruota attorno alla circonferenza. (c) La seconda coppia ha ruotato quasi mezzo giro e i suoi punti sono vicini a quelli della prima coppia, nell'ordine opposto. (d) Quando le coppie si incontrano, i due attraversamenti si cancellano e il laccio passa all'interno della palla, dove si rimpicciolisce fino al centro.
:::

In ogni immagine i due punti di un attraversamento restano antipodali, quindi ogni immagine è un laccio in $SO(3)$. Siano $P$ e $-P$ i punti della prima coppia. Dopo mezzo giro, la seconda coppia si trova in $-P$ e $P$. Allora il laccio va dal centro a $P$ e riappare in $-P$. Entra nella palla e ritorna in $-P$, riappare in $P$ e ritorna al centro. Il pezzo da $-P$ a $-P$ sta nella palla e si rimpicciolisce in quel punto. Il resto va a $P$ e ritorna lungo lo stesso percorso, e si rimpicciolisce nel centro. Un laccio con un solo attraversamento non può essere modificato in questo modo. Il numero di attraversamenti modulo $2$ non cambia quando le coppie di attraversamenti si muovono, si fondono o si separano, e questo numero è la classe in $\mathbb{Z}/2$.

Il trucco della cintura di G4 è la stessa omotopia realizzata con una cintura (@fig:lgp-belt). Tieni fermo un estremo di una cintura e ruota l'altro estremo di $4 \pi$ attorno alla linea della cintura. Per la proposizione, esiste un movimento che elimina questa torsione, e nessun movimento elimina una torsione di $2 \pi$.

::: check chk:covr-link-g4
1. Nel modello a palla, un laccio di rotazioni attraversa la sfera di bordo cinque volte. È nullomotopa in $SO(3)$?
2. Trova i due punti di $S^3$ sopra la rotazione $R(\mathbf{n}, \pi)$, per la parte 2 del @thm:lgp-su2-so3.
:::
