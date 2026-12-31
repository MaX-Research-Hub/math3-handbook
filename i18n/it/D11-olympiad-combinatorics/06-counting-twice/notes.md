---
title: Note
source: content/D11-olympiad-combinatorics/06-counting-twice/notes.md
source_hash: "61ed95ec"
translator: agent
reviewed_by: ""
---

## Storia

I tre problemi olimpici di questo capitolo provengono da tre Olimpiadi Internazionali di Matematica. Il Problema 1 delle XXVIII Olimpiadi, tenutesi all'Avana nel 1987, è la somma sui punti fissi della @prop:dbc-fixed-points [@imo1987]. Il Problema 3 delle XXX Olimpiadi, tenutesi a Braunschweig nel 1989, è il problema delle distanze uguali dell'@exr:dbc-imo1989 [@imo1989]. Il Problema 2 delle XXXIX Olimpiadi, tenutesi a Taipei nel 1998, è il problema dei giudici [@imo1998]. Tutti e tre ammettono soluzioni brevi con il doppio conteggio, e più lunghe senza di esso.

Il piano di Fano porta il nome di G. Fano, che descrisse una geometria con sette punti nel 1892. La questione di quali sistemi di insiemi regolari esistano risale a T. P. Kirkman e J. Steiner negli anni 1840 e 1850, per i sistemi di terne dell'@exr:dbc-steiner. Kirkman dimostrò che le condizioni di quell'esercizio sono anche sufficienti.

W. Mantel dimostrò nel 1907 che un grafo privo di triangoli ha al più $n^2/4$ archi. P. Turán estese la stima ai grafi privi di sottografi completi di una data dimensione nel 1941. La questione relativa ai 4-cicli è il problema di K. Zarankiewicz: quanti 1 può contenere una tabella di 0 e 1 senza un blocco 2 per 2 di 1? I. Reiman dimostrò la stima dell'@exr:dbc-bipartite-c4 nel 1958, con il conteggio di questo capitolo [@reiman1958]. T. Kővári, V. T. Sós e P. Turán avevano già stimato le tabelle prive di un blocco $t$ per $t$ di 1 nel 1954, contando le stelle di $t$ archi, il metodo dell'@exr:dbc-kst [@kovari1954].

E. Sperner dimostrò la sua stima sulle anticatene nel 1928 [@sperner1928]. La dimostrazione per catene massimali è dovuta a D. Lubell nel 1966, in un articolo di una pagina [@lubell1966]. K. Yamamoto nel 1954 e L. D. Meshalkin nel 1963 trovarono indipendentemente la disuguaglianza del @thm:dbc-lym, e il suo nome riunisce i tre nomi. P. Erdős, Chao Ko e R. Rado dimostrarono il loro teorema nel 1938, ma lo pubblicarono solo nel 1961 [@ekr1961]. G. O. H. Katona trovò la dimostrazione con la circonferenza nel 1972, di nuovo in due pagine [@katona1972].

## Dove porta

Il Capitolo 9 conta gradi, triangoli e cammini nei grafi, e riprende la stima di Mantel e i tornei. Il Capitolo 8 di D3 dimostra il teorema di Turán, la forma generale della stima di Mantel, e il Capitolo 3 di D7 studia il problema di Zarankiewicz e la stima di Kővári, Sós e Turán. L'esponente $2 - 1/t$ di quella stima si sa che è ottimale per $t = 2$ e $t = 3$, e il caso $t = 4$ è aperto. Il Capitolo 6 di D7 tratta le anticatene, la disuguaglianza di LYM e il teorema di Erdős-Ko-Rado come parte della teoria delle famiglie di insiemi.

L'interpretazione di un doppio conteggio come valore atteso è il primo passo del [[probabilistic-method|metodo probabilistico]] del Capitolo 15 di D1. Un conteggio degli insiemi di una famiglia che stanno su una catena casuale o su una circonferenza casuale è una media, e una media garantisce che da qualche parte la quantità è al più la media. I sistemi di insiemi regolari della Sezione 1 sono disegni a blocchi. La loro esistenza, per tutti gli $n$ abbastanza grandi che soddisfano le condizioni di divisibilità, fu dimostrata da P. Keevash nel 2014.

## Altri libri

[@aigner2018] presenta le dimostrazioni del teorema di Sperner per catene e del teorema di Erdős-Ko-Rado con la circonferenza di Katona, e un capitolo sul doppio conteggio con la stima per i grafi privi di 4-cicli. [@engel1998] e [@zeitz2017] trattano il doppio conteggio come tattica per problemi olimpici, con molti esercizi al livello di questo capitolo.
