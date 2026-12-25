---
title: Note
source: content/N1-calculus/02-sequences/notes.md
source_hash: "b92b1b9c"
translator: agent
reviewed_by: ""
---

## Storia

I matematici usarono i limiti per duemila anni prima di definirli. Archimede trovò l'area di un segmento parabolico con una somma di aree, ognuna $\tfrac14$ della precedente. Dimostrò il risultato con una doppia riduzione all'assurdo: l'area non può essere né maggiore né minore di $\tfrac43$ del triangolo. Il ragionamento ha la logica di un limite, senza la parola. Newton parlò di rapporti ultimi e Leibniz di quantità infinitesime, e i loro critici, come Berkeley nel 1734, chiedevano che cosa fossero tali quantità.

Augustin-Louis Cauchy diede la prima risposta operativa nel suo *Cours d'analyse* del 1821 [@cauchy1821]. Definì il limite a parole: i valori successivi di una variabile si avvicinano a un valore fisso quanto si vuole. Nelle sue dimostrazioni usò disuguaglianze con quantità piccole $\varepsilon$ e $\delta$, gli stessi strumenti che la teoria delle approssimazioni del XVIII secolo aveva usato per stimare gli errori. Grabiner ricostruisce questa storia in [@grabiner1983]. Cauchy non rispettò sempre l'ordine corretto dei quantificatori, e alcuni dei suoi teoremi sono falsi così come li enunciò.

Karl Weierstrass e i suoi studenti a Berlino, a partire dagli anni Cinquanta dell'Ottocento, scrissero la definizione con i quantificatori nella forma della @def:sequence-limit, senza movimento e senza variabili che «si avvicinano». Eduard Heine pubblicò la forma di Weierstrass nel 1872. La notazione $\lim$ con la freccia $n \to \infty$ scritta sotto entrò in uso all'inizio del XX secolo.

## Dove porta questo capitolo

Il Capitolo 3 dimostra che una successione converge senza conoscerne il limite: una successione monotona e limitata converge, e converge anche una successione di Cauchy. Definisce inoltre il numero $e$ come limite di $(1 + 1/n)^n$. Il Capitolo 4 tratta una serie come la successione delle sue somme parziali, e la @prop:geometric-sequence-limit dà subito la serie geometrica. Il Capitolo 5 definisce il limite di una funzione e lo collega ai limiti di successioni, e la forma $\varepsilon$ e $\delta$ della continuità segue lo stesso gioco della @sec:seq-limit-definition. Nei volumi successivi la disuguaglianza $\lvert a_n - L \rvert < \varepsilon$ diventa una palla in uno spazio metrico, e poi un intorno in uno spazio topologico; le dimostrazioni di questo capitolo restano valide quasi parola per parola.

## Altri libri

[@abbott2015, Capitolo 2] tratta gli stessi argomenti con molti buoni esercizi, e inizia con un rompicapo sulle serie riordinate. [@spivak2008, Capitolo 22] tratta le successioni dopo i limiti delle funzioni, con una lunga serie di problemi. [@rudin1976, Capitolo 3] espone i risultati per gli spazi metrici, in modo breve e completo. [@polya1972, Parte prima] è una raccolta di problemi più difficili sulle successioni, e l'@exr:seq-sine-iteration è uno di essi.
