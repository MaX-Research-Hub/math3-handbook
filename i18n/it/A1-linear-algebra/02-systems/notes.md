---
title: Note
source: content/A1-linear-algebra/02-systems/notes.md
source_hash: "12dc9803"
translator: agent
reviewed_by: ""
---

## Storia

Il più antico resoconto noto del metodo di eliminazione si trova nel Capitolo 8 dei *Nove capitoli sull'arte matematica*, una raccolta cinese di problemi con metodi, compilata circa duemila anni fa. Il problema del grano che apre il capitolo viene da lì. Il suo metodo, *fangcheng*, scrive i coefficienti di un sistema come colonne di bastoncini da calcolo su una tavoletta e annulla gli elementi moltiplicando in croce e sottraendo colonne intere, l'eliminazione senza frazioni dell'@ex:nine-chapters. Gestisce anche i numeri negativi, con regole per sommarli e sottrarli, molto prima che tali numeri fossero accettati in Europa [@hart2011, Capitolo 1].

In Europa la regola dei libri di testo per eliminare le incognite una alla volta appare nelle lezioni di algebra di Isaac Newton (1707), pubblicate come *Arithmetica Universalis*, e si diffuse nei manuali del XVIII secolo [@grcar2011]. Carl Friedrich Gauss (1809) usò l'eliminazione per risolvere le equazioni normali dei minimi quadrati quando calcolò le orbite dei pianeti, e introdusse una notazione che fu adottata da astronomi e topografi [@grcar2011]. Grcar ricostruisce come il metodo arrivò a portare il nome di Gauss a metà del XX secolo, tra i primi utenti dei computer elettronici [@grcar2011]. La variante che annulla sia sopra sia sotto i pivot prende il nome da Wilhelm Jordan (1888), un geodeta che la descrisse in un manuale di topografia; Althoen e McLaughlin scoprirono che B.-I. Clasen aveva pubblicato lo stesso metodo nello stesso anno [@althoen1987].

Gustav Kirchhoff (1845) enunciò da studente le leggi dei circuiti della @sec:networks [@kirchhoff1845]. David Hilbert (1894) studiò la matrice che oggi porta il suo nome in un articolo sui polinomi di Legendre [@hilbert1894]; il suo uso come test per programmi al computer arrivò molto più tardi [@higham2002, Capitolo 28]. La dimostrazione del @thm:rref-unique per induzione sulle colonne proviene da una nota di una pagina di Thomas Yuster (1984) [@yuster1984]. L'analisi degli arrotondamenti nell'eliminazione, che mostra perché il pivoting parziale funziona in pratica, fu una delle grandi conquiste dell'analisi numerica negli anni cinquanta e sessanta; Trefethen e Bau ne danno un breve resoconto [@trefethenbau1997, Lezione 22].

## Dove porta questo capitolo

Il Capitolo 3 scrive ogni operazione per righe come moltiplicazione per una matrice e trasforma l'eliminazione nella fattorizzazione $A = LU$. Il Capitolo 4 chiama spazio nullo l'insieme delle soluzioni di $A\mathbf{x} = \mathbf{0}$. Il Capitolo 5 mostra che le soluzioni speciali ne costituiscono una base. Il Capitolo 6 trasforma il @thm:rank-nullity nel teorema rango-nullità per ogni applicazione lineare. Le condizioni equivalenti per una matrice quadrata alla fine della @sec:homogeneous si sviluppano nella lunga lista di condizioni per una matrice invertibile nel Capitolo 3 e nel Capitolo 7.

L'eliminazione è ancora il modo in cui i computer risolvono sistemi densi: le routine della libreria LAPACK, usata da quasi tutti i programmi scientifici, usano l'eliminazione con pivoting parziale, organizzata a blocchi perché i numeri restino in memoria veloce. I grandi sistemi sparsi, come quelli derivanti dalla simulazione di fluidi o di strutture, vengono risolti con un'eliminazione che conserva gli zeri oppure con metodi iterativi, oggetto di C3 Algebra lineare numerica. Se l'eliminazione con pivoting parziale possa perdere molte cifre su una matrice che si presenta in pratica, quando nel caso peggiore ne perde tutte, non è ancora del tutto chiarito. Trefethen e Bau discutono ciò che si sa [@trefethenbau1997, Lezione 22].

Nella libreria Lean che accompagna questo libro, la riduzione per righe è una funzione calcolabile, e gli enunciati della @sec:row-reduction sono dimostrati per tale funzione. Il modulo collega il rango del libro, il numero dei pivot, al rango che Mathlib definisce per dimensione.

## Altri libri

Strang [@strang2023, Capitolo 2] sviluppa l'eliminazione con l'immagine per colonne e la fattorizzazione $A = LU$ fin dall'inizio, con molte figure. Hefferon [@hefferon2020, Capitolo I, Sezione I] dimostra con cura i risultati di questo capitolo, con una dimostrazione diversa dell'unicità della forma ridotta, e il suo libro si può leggere gratis. Trefethen e Bau [@trefethenbau1997, Lezioni 20-22] contano le operazioni dell'eliminazione e ne spiegano la stabilità per un lettore che ha terminato questo volume. Hart [@hart2011] racconta per esteso la storia della tavoletta da calcolo, con traduzioni dei problemi dei *Nove capitoli*.
