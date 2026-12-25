---
title: Note
source: content/F2-logic/05-first-order-languages/notes.md
source_hash: "62c13be1"
translator: agent
reviewed_by: ""
---

## Storia

Il *Begriffsschrift* di G. Frege del 1879 fornì il primo linguaggio formale per la logica con quantificatori, insieme a implicazione e negazione e a regole di dimostrazione [@frege1879]. La sua notazione è bidimensionale e il suo quantificatore su tutti gli oggetti è l'$\forall$ di questo capitolo.

C. S. Peirce, in un articolo del 1885 sull'algebra della logica, introdusse la parola «quantificatore» [@peirce1885]. Scrisse i due quantificatori come una somma e un prodotto su tutti gli oggetti: $\exists x \, \varphi$ come un lungo «o» delle istanze di $\varphi$, e $\forall x \, \varphi$ come un lungo «e». Su un universo finito questo è esattamente ciò che calcola l'@alg:fol-eval.

L'articolo di A. Tarski sul concetto di verità nei linguaggi formalizzati definisce la soddisfazione di una formula per ricorsione sulla formula, e la verità di un enunciato a partire da essa [@tarski1971]. La @def:fol-satisfaction è una forma di questa definizione, e l'@exr:fol-tarski-sequences la confronta con la definizione per successioni.

## Dove porta questo capitolo

Il Capitolo 6 aggiunge le regole di deduzione naturale per $\forall$, $\exists$ e $=$ alle regole del Capitolo 3. Le regole per l'eliminazione di $\forall$ e l'introduzione di $\exists$ sono il @cor:fol-instance letta come regole, e la loro condizione è la sostituibilità della @def:fol-substitutable. La correttezza si dimostra per induzione sulle derivazioni con il @thm:fol-substitution e il @thm:fol-coincidence. Il Capitolo 7 dimostra che le regole derivano ogni conseguenza $\Gamma \models \varphi$, con il piano del Capitolo 4 e nuovi simboli di costante come testimoni. Il Capitolo 8 dimostra la compattezza e i teoremi di Löwenheim e Skolem sulle dimensioni dei modelli; con la compattezza, nessun insieme di enunciati ha esattamente le strutture finite come suoi modelli. Il Capitolo 9 dimostra che $(\mathbb{Q}, <)$ e $(\mathbb{R}, <)$ soddisfano gli stessi enunciati, e studia gli insiemi che le formule definiscono. F8, *Teoria dei modelli*, parte da questi capitoli.

## Altri libri

H. Enderton, *A Mathematical Introduction to Logic* [@enderton2001], definisce termini e formule atomiche in forma polacca, come fa questo capitolo, dimostra l'unicità della lettura per conteggio, e tratta la sostituzione con la stessa nozione di termine sostituibile. H.-D. Ebbinghaus, J. Flum e W. Thomas, *Mathematical Logic* [@ebbinghaus2021], definiscono la soddisfazione con assegnazioni, e dimostrano i lemmi di coincidenza, sostituzione e isomorfismo. D. van Dalen, *Logic and Structure* [@vandalen2013], introduce le strutture prima della sintassi di termini e formule, e tratta anche le forme prenesse.
