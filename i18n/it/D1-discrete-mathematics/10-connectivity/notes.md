---
title: Note
source: content/D1-discrete-mathematics/10-connectivity/notes.md
source_hash: "dd3e341a"
translator: agent
reviewed_by: ""
---

## Storia

Eulero affermò nel 1736 che un multigrafo connesso con al più due vertici di grado dispari ammette un percorso che attraversa tutti gli archi, ma non ne diede una dimostrazione [@euler1741]. Hierholzer fornì la dimostrazione cucendo insieme percorsi chiusi. Morì nel 1871 e il suo collega Wiener scrisse l'articolo nel 1873 basandosi su ciò che ricordava di una conversazione [@hierholzer1873].

Hamilton scoprì il calcolo icosiano alla base del suo gioco nel 1856 e presentò il gioco dell'Icosiano nel 1857. Nel 1855 Kirkman si era chiesto se esistono cicli di questo tipo sui poliedri, un anno prima del primo lavoro di Hamilton [@kirkman1856]. Dirac dimostrò la sua condizione sul grado nel 1952 [@dirac1952] e Ore la sostituì con una condizione sulle coppie nel 1960 [@ore1960]. Bondy e Chvátal scoprirono la chiusura nel 1976 [@bondy1976] e molte condizioni più vecchie ne seguono. Karp incluse il problema del ciclo hamiltoniano tra i suoi primi problemi NP-completi nel 1972.

La visita in ampiezza compare nei lavori di Moore sui labirinti, esposti in una conferenza nel 1957 e pubblicati nel 1959 [@moore1959], e di Lee sul tracciato dei collegamenti elettrici nel 1961 [@lee1961]. Tarry diede nel 1895 una regola per percorrere un labirinto passando una sola volta per ogni corridoio in ciascuna delle due direzioni [@tarry1895], e la visita in profondità segue un caso particolare della sua regola. Hopcroft e Tarjan mostrarono all'inizio degli anni settanta quanto la visita in profondità possa scoprire in tempo lineare, tra cui i ponti della @sec:depth-first-search [@tarjan1972].

## Dove porta

Il Capitolo 11 studia gli alberi, cioè i grafi connessi privi di cicli; gli alberi di ricerca di questo capitolo ne sono esempi. Il Capitolo 12 usa cammini che alternano due tipi di archi per trovare accoppiamenti. Il Capitolo 13 colora grafi, e un grafo ammette una colorazione con due colori esattamente quando è bipartito. In A1 le potenze della matrice di adiacenza contano le passeggiate, e P1 fa muovere un camminatore a caso su un grafo. I cammini minimi nei grafi pesati, come nell'algoritmo di Dijkstra, appartengono a un volume successivo sugli algoritmi, così come la teoria della NP-completitudine.

## Altri libri

[@west2001, Sections 1.2 and 7.2] tratta passeggiate, connettività, circuiti euleriani e cicli hamiltoniani, con molti esercizi. [@bondy2008, Chapters 3, 6 and 18] approfondisce gli stessi argomenti, inclusa la chiusura. [@diestel2017, Chapters 1 and 10] è breve e denso. [@lovasz2003, Chapter 7] è un inizio più accessibile.
