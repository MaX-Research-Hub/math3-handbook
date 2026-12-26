---
title: Note
source: content/A6-modules/03-projective-modules/notes.md
source_hash: "0bf6b9f7"
translator: agent
reviewed_by: ""
---

## Storia

I moduli proiettivi apparvero nella teoria dei numeri prima ancora di avere un nome. Steinitz studiò i moduli finitamente generati sull'anello degli interi di un campo numerico nel 1911 [@steinitz1911]. Dimostrò che ogni modulo di questo tipo privo di torsione è una somma diretta di ideali, e che $I \oplus J \cong R \oplus IJ$, cioè il @thm:proj-steinitz. Le classi di ideale misurano quanto questi moduli si allontanano dall'essere liberi.

Le risoluzioni libere sono ancora più antiche. L'articolo di Hilbert del 1890 sulla teoria delle forme algebriche [@hilbert1890] dimostrò il teorema della base e il teorema sulle sizigie. Quest'ultimo afferma che le relazioni tra i generatori di un modulo su un anello polinomiale hanno a loro volta relazioni, e la catena si interrompe dopo al più $n$ passi per $n$ variabili.

Cartan ed Eilenberg diedero il nome ai moduli proiettivi in *Homological Algebra* [@cartaneilenberg1956], con la proprietà di sollevamento come definizione, e costruirono i funtori derivati mediante risoluzioni proiettive. Kaplansky dimostrò nel 1958 che i moduli proiettivi su un anello locale sono liberi, anche senza la condizione di generazione finita [@kaplansky1958]; l'@exr:proj-kaplansky è il caso finitamente generato.

Serre chiese nel 1955 se ogni modulo proiettivo finitamente generato su $k[x_1, \dots, x_n]$ fosse libero [@serre1955]. Quillen e Suslin risposero affermativamente nel 1976, in modo indipendente e con dimostrazioni diverse [@quillen1976; @suslin1976]. Il @thm:proj-quillen-suslin enuncia il loro teorema.

## Dove porta questo capitolo

Il Capitolo 6 mostra che $\operatorname{Hom}(P, -)$ conserva le successioni esatte esattamente quando $P$ è proiettivo, e il Capitolo 7 mostra che i moduli proiettivi sono piatti: il prodotto tensoriale con essi, come nel Capitolo 5, conserva le iniezioni. Il Capitolo 12 dimostra il lemma di Nakayama su un anello qualsiasi, lo strumento dell'@exr:proj-kaplansky. A7 dimostra il @thm:proj-steinitz per ogni dominio di Dedekind, dove vivono gli ideali della @sec:proj-ideal, e T2 lo usa per gli anelli degli interi. A10 definisce i funtori Ext e Tor mediante risoluzioni proiettive, dimostra il @thm:proj-syzygy e misura un modulo dalla lunghezza minima di una tale risoluzione, la sua dimensione proiettiva.

In Mathlib [@mathlib2026], `Module.Projective R P` è la classe dei moduli proiettivi. La sua definizione richiede una sezione dell'applicazione dal modulo libero su $P$, cioè la forma 2 del @thm:proj-equivalent per una successione, e `Module.projective_lifting_property` dà la proprietà di sollevamento della @def:proj-projective. `Module.Projective.of_free` è l'istanza che rende i moduli liberi proiettivi, `Module.Projective.of_split` afferma che un addendo diretto di un modulo proiettivo è proiettivo, e `Module.Projective.iff_split` è la forma 3. Su un dominio a ideali principali, l'istanza `Module.free_of_finite_type_torsion_free'` rende libero un modulo finitamente generato privo di torsione, il che contiene il @thm:proj-pid-free.

## Altri libri

[@lam1999, Capitolo 1, Sezione 2] tratta i moduli proiettivi con molti esempi, tra cui gli ideali dei domini di Dedekind. [@andersonfuller1992, Capitolo 5] dà il lemma della base duale dell'@exr:proj-dual-basis. [@cartaneilenberg1956, Capitoli I e V] dà i moduli proiettivi e le risoluzioni nel contesto dell'algebra omologica.
