---
title: Note
source: content/D1-discrete-mathematics/02-permutations-combinations/notes.md
source_hash: "e941c3c8"
translator: agent
reviewed_by: ""
---

## Storia

I conteggi di selezioni sono tra i risultati più antichi della combinatoria. Gli autori in India contarono i modi per combinare aromi, profumi e le sillabe lunghe e brevi di un verso molti secoli prima che ciò avvenisse in Europa. Nel dodicesimo secolo Bhaskara II diede le regole per disposizioni e selezioni che questo capitolo dimostra. Nel 1321 Levi ben Gerson dimostrò le formule per $n!$, $n^{\underline{k}}$ e $\binom{n}{k}$ con un ragionamento vicino all'induzione. [@knuth2011, Sezione 7.2.1.7] racconta questa storia in dettaglio.

La regola dell'@alg:next-permutation per la permutazione successiva in ordine lessicografico risale a Narayana Pandita nell'India del Trecento ed è stata riscoperta molte volte [@knuth2011, Sezione 7.2.1.2]. B. R. Heap pubblicò il suo metodo nel 1963 [@heap1963], per programmi che avevano bisogno di tutte le permutazioni con il minimo lavoro possibile da una all'altra.

La tabella di palline e scatole della Sezione 6 è dovuta a G.-C. Rota, in lezioni degli anni Sessanta, e [@stanley2012, Sezione 1.9] l'ha resa nota con il nome «twelvefold way». La tabella è un'applicazione della prima metà della combinatoria enumerativa: ogni cella porta a una teoria.

La formula dell'@exr:sel-burnside è chiamata lemma di Burnside dal libro di W. Burnside del 1897 [@burnside1897]. Burnside la attribuì a G. Frobenius, e A. Cauchy la conosceva già prima. La sua dimostrazione nell'esercizio è un doppio conteggio di coppie, come nel Capitolo 1. Il lemma conta oggetti a meno di un gruppo di simmetrie, non solo rotazioni, e la teoria di Pólya per il conteggio si basa su di esso.

## Dove porta

Il Capitolo 3 confronta i due significati di $\binom{n}{k}$ e dimostra identità per conteggio, molte delle quali con i cammini reticolari della Sezione 2. Il Capitolo 5 conta le suriezioni e riempie una cella della tabella, e il Capitolo 8 riempie le celle con i numeri di Stirling e le partizioni. Il Capitolo 7 ritrova stelle e barre come coefficienti di $1/(1 - x)^n$. P1 Probabilità usa i conteggi di questo capitolo in ogni problema con carte, dadi o commissioni. D2 Combinatoria estende la regola di divisione della Sezione 5 alla teoria di Pólya per il conteggio sotto simmetria, e A2 studia le permutazioni di un insieme come gruppo.

## Altri libri

[@lovasz2003, Capitoli 1 e 3] tratta gli stessi conteggi allo stesso ritmo, con rompicapi. [@levin2019, Capitolo 1] è gratuito online e ha molti esercizi su stelle e barre e sui cammini reticolari. [@graham1994, Capitolo 5] tratta i coefficienti binomiali e multinomiali con la notazione del fattoriale decrescente di questo capitolo. [@stanley2012, Capitolo 1] tratta il metodo dei dodici modi in modo completo. [@knuth2011, Sezione 7.2.1] è il riferimento per i programmi che elencano permutazioni e combinazioni.
