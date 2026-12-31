---
title: Note
source: content/D1-discrete-mathematics/05-inclusion-exclusion/notes.md
source_hash: "83308202"
translator: agent
reviewed_by: ""
---

## Storia

Il problema dei cappelli risale a un gioco di carte. Nella prima edizione del suo libro sui giochi d'azzardo, del 1708, P. R. de Montmort studiò un gioco con le tredici carte di un seme. Le carte vengono girate una alla volta mentre un giocatore conta da uno a tredici, e Montmort chiese quale fosse la probabilità che nessuna carta occupasse la posizione corrispondente al suo numero. Nella seconda edizione [@montmort1713] pubblicò la sua soluzione e le lettere con N. Bernoulli, che contengono la dimostrazione del @thm:derangement-count e la ricorrenza dell'@exr:ie-derangement-recurrence. La regola dei segni per $n$ insiemi del @thm:inclusion-exclusion fu usata da A. de Moivre nei suoi lavori sulla probabilità, e nel XIX secolo J. J. Sylvester e altri la formularono in generale.

L. Eulero studiò nel XVIII secolo il numero $\varphi(n)$ di F1, Capitolo 9, nei suoi lavori sui resti, e dimostrò la formula del prodotto. La lettera $\varphi$ è dovuta a C. F. Gauss, e il nome «totiente» a Sylvester. Il crivello che elimina i multipli è molto più antico: è attribuito a Eratostene, che lavorò ad Alessandria nel III secolo a.C. I crivelli con segni, nella forma di questo capitolo, sono il punto di partenza della teoria dei crivelli in teoria dei numeri, che conta i primi con stime come quelle della Sezione 6.

E. Lucas formulò il problema del ménage dell'@exr:ie-menage nel suo libro di teoria dei numeri [@lucas1891]. J. Touchard trovò la formula dell'esercizio nel 1934 [@touchard1934], senza una dimostrazione completa, e I. Kaplansky diede la dimostrazione con il principio di inclusione-esclusione nel 1943 [@kaplansky1943], con il conteggio delle coppie di vicini della parte 2. C. E. Bonferroni pubblicò le disuguaglianze della Sezione 6 nel 1936 [@bonferroni1936], per le probabilità di unioni di eventi, e la statistica le usa ancora per controllare molti test simultaneamente.

## Dove porta

Il Capitolo 6 risolve in generale le ricorrenze come $D_n = (n-1)(D_{n-1} + D_{n-2})$. Il Capitolo 7 ritrova la formula per $D_n$ a partire da una funzione generatrice esponenziale, e il Capitolo 8 studia i numeri di Stirling $S(n, k)$ della Sezione 4 con la loro ricorrenza. Il principio generale ha una versione per ogni insieme parzialmente ordinato finito, chiamata inversione di Möbius, trattata in D2 Combinatoria; il @thm:inclusion-exclusion è il caso dei sottoinsiemi di $[n]$. In teoria dei numeri la stessa idea dà la funzione di Möbius e i crivelli che contano i primi. P1 Probabilità usa il principio e le disuguaglianze di Bonferroni per la probabilità di un'unione di eventi, con le dismutazioni come primo esempio.

## Altri libri

[@levin2019, Capitolo 1] è disponibile gratuitamente online e contiene una sezione sul principio con dismutazioni, suriezioni e molti esercizi. [@lovasz2003] tratta l'inclusione-esclusione con gli stessi esempi allo stesso ritmo. [@stanley2012, Capitolo 2] è il riferimento per i metodi del crivello in combinatoria, incluso il problema del ménage e l'inversione di Möbius. [@graham1994, Sezione 4.9] studia $\varphi(n)$ e la funzione di Möbius, e [@graham1994, Capitolo 5] conta le dismutazioni. [@hardy2008, Capitolo 16] dimostra le proprietà di $\varphi(n)$ in teoria dei numeri.
