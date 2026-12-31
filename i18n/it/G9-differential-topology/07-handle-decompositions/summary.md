---
title: Riepilogo
source: content/G9-differential-topology/07-handle-decompositions/summary.md
source_hash: "8f61df5e"
translator: agent
reviewed_by: ""
---

- Un manico di indice $\lambda$ è un mattone $D^\lambda \times D^{n-\lambda}$ incollato lungo $S^{\lambda-1} \times D^{n-\lambda}$ (@def:hndl-handle). La struttura liscia del risultato è unica a meno di un diffeomorfismo che è l'identità sul mattone e all'esterno di un intorno della parte incollata (@lem:hndl-side). A meno di omotopia il manico è una cella di dimensione $\lambda$ (@lem:hndl-core).
- Un'isotopia dell'applicazione di attaccamento non cambia la varietà. I dati dell'attaccamento sono una sfera incorporata e un framing del suo fibrato normale (@prop:hndl-isotopy). I framing di un nodo in $S^3$ sono i numeri interi (@ex:hndl-unknot-framings).
- Attraversare un punto critico di indice $\lambda$ significa attaccare un manico di indice $\lambda$ (@thm:hndl-morse). Così ogni varietà compatta con $\partial W = V \sqcup V'$ ha una decomposizione in manici relativa a $V$ (@cor:hndl-existence), e ogni decomposizione deriva da una funzione di Morse (@prop:hndl-function).
- I manici si possono attaccare secondo l'ordine dei loro indici, e tutti i manici di uno stesso indice allo stesso tempo (@thm:hndl-rearrangement). Letto dall'alto, un manico di indice $\lambda$ è uno di indice $n - \lambda$ (@prop:hndl-dual). In una varietà connessa basta uno 0-manico oppure nessuna (@prop:hndl-one-zero-handle).
- Il complesso di catene di una decomposizione ordinata ha un generatore per ogni manico, e gli elementi delle sue matrici sono i numeri di intersezione $S_\beta \cdot B_\alpha$ delle sfere di attaccamento e delle sfere di cintura. La sua omologia è $H_*(W, V; \mathbb{Z})$ (@thm:hndl-boundary-operator).
- La decomposizione duale ha le matrici trasposte, a meno di segni. Questo dimostra che $H_k(W, V) \cong H^{n-k}(W, V')$ (@thm:hndl-duality).
- Una varietà compatta orientabile di dimensione $4k$ con bordo ha una forma di intersezione e una segnatura (@def:hndl-form-boundary). La forma è unimodulare se ogni componente del bordo ha l'omologia di una sfera (@prop:hndl-radical).
- Uno scorrimento di un manico su un altro aggiunge una colonna di una matrice a un'altra colonna, e il passo inverso alle righe della matrice successiva (@prop:hndl-slide). Una coppia standard di manici si può inserire o togliere (@prop:hndl-standard-pair).
- Gli scorrimenti classificano le superfici chiuse. Una striscia attorta trasforma due strisce diritte intrecciate in due attorte (@lem:hndl-three-bands, @thm:hndl-surfaces).
- Ogni 3-varietà chiusa, connessa e orientabile ha una spezzamento di Heegaard (@prop:hndl-heegaard). La chirurgia su una sfera è ciò che un manico fa al bordo, e la sua traccia è il cobordismo con questo manico (@def:hndl-surgery, @prop:hndl-trace).
- Un link con framing $L$ in $S^3$ dà una 4-varietà $W_L$. La sua forma di intersezione è la matrice di allacciamento, e $H_1(\partial W_L)$ è il conucleo di questa matrice (@prop:hndl-linking-matrix). Ogni 3-varietà chiusa, connessa e orientabile è un bordo di questo tipo (@thm:hndl-lickorish-wallace, senza dimostrazione).
- Un programma calcola gruppi di omologia e cicli dalle matrici con interi esatti, e riduce una matrice con un elenco di scorrimenti (@alg:hndl-homology, @alg:hndl-slides).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $D^\lambda \times D^{n-\lambda}$ | un manico di indice $\lambda$ in dimensione $n$ | @sec:hndl-handles |
| $W \cup_\varphi h$ | la varietà $W$ con un manico $h$ lungo un'applicazione di attaccamento $\varphi$ | @sec:hndl-handles |
| $W_{(\lambda)}$ | il collare con tutti i manici di indice al più $\lambda$ | @sec:hndl-order |
| $N_\lambda$ | il bordo superiore dopo questi manici | @sec:hndl-order |
| $S_\beta$, $B_\alpha$ | una sfera di attaccamento e una sfera di cintura | @sec:hndl-complex |
| $D_\lambda$ | la matrice dell'applicazione di bordo sui manici di indice $\lambda$ | @sec:hndl-complex |
| $Q_W$ | la forma di intersezione di una varietà $W$ con bordo | @sec:hndl-complex |
| $\sigma(W)$ | la segnatura di $W$ | @sec:hndl-complex |
| $V_g$ | il corpo con manici di genere $g$ | @sec:hndl-order |
| $M_\varphi$ | il risultato di una chirurgia su $M$ | @sec:hndl-low |
| $W_L$ | la 4-varietà di un link con framing $L$ | @sec:hndl-low |
| $Q_L$ | la matrice di allacciamento di un link con framing $L$ | @sec:hndl-low |
