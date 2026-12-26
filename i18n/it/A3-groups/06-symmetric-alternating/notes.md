---
title: Note
source: content/A3-groups/06-symmetric-alternating/notes.md
source_hash: "9a403259"
translator: agent
reviewed_by: ""
---

## Storia

La semplicità del gruppo alternato risale agli albori della teoria dei gruppi. [Évariste Galois]{.idx} scrisse la sua ultima lettera ad Auguste Chevalier nel maggio 1832. Vi osservò che un gruppo che non si può scomporre nel suo senso ha almeno $5 \cdot 4 \cdot 3 = 60$ permutazioni, quando il loro numero non è primo. [Camille Jordan]{.idx} dimostrò nel suo *Traité des substitutions* del 1870 che il gruppo alternato di $n \geq 5$ lettere è semplice [@jordan1870].

Noyes Chapman, un direttore di ufficio postale dello Stato di New York, creò il quindici attorno al 1874. Nel 1880 divenne una mania negli Stati Uniti e in Europa. L'anno prima, William Woolsey Johnson e William Edward Story avevano pubblicato due note sull'American Journal of Mathematics [@johnson1879]. Johnson dimostrò con l'argomento della @prop:alt-fifteen-puzzle che metà delle disposizioni non è raggiungibile. Story dimostrò che l'altra metà lo è. Dal 1891 Sam Loyd affermò di aver inventato il gioco e offrì un premio per la posizione con 14 e 15 scambiati. I documenti non avvalorano la sua pretesa di invenzione.

Ernő Rubik costruì il suo cubo nel 1974. L'ordine della @sec:alt-puzzles segue dagli invarianti e da una dimostrazione che non ce ne sono altri. Il sistema GAP calcola l'ordine a partire dai sei generatori con una catena di stabilizzatori [@gap-rubik], come fa il nostro pacchetto. Nel luglio 2010 Tomas Rokicki, Herbert Kociemba, Morley Davidson e John Dethridge dimostrarono con un vasto calcolo che ogni posizione può essere risolta in al più 20 rotazioni di faccia, e che alcune posizioni ne richiedono 20 [@rokicki2013].

Otto Schreier dimostrò il lemma del @lem:alt-schreier nel 1927, in un articolo sui sottogruppi dei gruppi liberi [@schreier1927]. Charles Sims lo utilizzò con catene di stabilizzatori per calcolare con gruppi di permutazioni al calcolatore [@sims1970]. Oggi il metodo porta il nome di algoritmo di Schreier-Sims, e le sue forme più rapide, con elementi casuali e limiti sul lavoro, si trovano nel libro di Seress [@seress2003].

## Dove porta questo capitolo

Il Capitolo 7 costruisce il gruppo del cubo dalle sue parti, come prodotto di un gruppo di torsioni e un gruppo di permutazioni, usando i prodotti intrecciati, un tipo di prodotto semidiretto. Il Capitolo 9 mostra che ogni gruppo finito è costruito a partire da gruppi semplici, e i gruppi semplici $A_n$ di questo capitolo compaiono nella serie di composizione di $S_n$. Il Capitolo 10 mostra che $S_n$ non è risolubile per $n \geq 5$, perché $A_n$ è semplice e non abeliano. A5 ne ricava il teorema che l'equazione generale di grado 5 non è risolubile per radicali.

## Altri libri

[@dummitfoote2004, Sezioni 3.5, 4.3 e 4.6] trattano il segno, le classi di $S_n$ e la semplicità di $A_n$. [@rotman1995, Capitolo 3] tratta i gruppi simmetrici insieme alle azioni. [@seress2003] è una trattazione moderna degli algoritmi per gruppi di permutazioni.
