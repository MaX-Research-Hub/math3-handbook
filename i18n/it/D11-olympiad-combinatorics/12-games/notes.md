---
title: Note
source: content/D11-olympiad-combinatorics/12-games/notes.md
source_hash: "69a16681"
translator: agent
reviewed_by: ""
---

## Storia

Nel 1913 E. Zermelo si chiese che cosa significhi per un giocatore di scacchi trovarsi in una posizione vincente e quante mosse possa richiedere una vittoria così [@zermelo1913]. Autori successivi hanno riassunto il suo risultato così: un giocatore può assicurarsi la vittoria, oppure entrambi possono assicurarsi almeno il pareggio. È l'idea alla base del @thm:cgt-zermelo. U. Schwalbe e P. Walker confrontano questi enunciati con il suo articolo e osservano che Zermelo non usò l'induzione all'indietro [@schwalbe2001]. C. L. Bouton risolse Nim e gli diede il nome nel 1901 [@bouton1901]. Sei anni dopo W. A. Wythoff risolse il gioco con due mucchi che porta il suo nome e la sua soluzione usa il rapporto aureo [@wythoff1907]. R. P. Sprague nel 1935 [@sprague1935] e P. M. Grundy nel 1939 [@grundy1939] dimostrarono il @thm:cgt-sprague-grundy indipendentemente l'uno dall'altro. Nel 1956 R. K. Guy e C. A. B. Smith calcolarono i valori di Kayles e di molti altri giochi dello stesso tipo e dimostrarono che il periodo di Kayles è 12 [@guy1956].

P. Hein inventò Hex nel 1942 e, a partire da dicembre 1942, ne scrisse sul giornale danese Politiken sotto il nome di Polygon [@hayward2019]. J. Nash riscoprì il gioco a Princeton nel 1948. M. Gardner attribuisce a Nash la dimostrazione che il primo giocatore in Hex ha una strategia vincente, cioè la dimostrazione con il furto della strategia della @prop:cgt-hex-first [@lagarias1999]. D. Gale descrisse Chomp nel 1974 [@gale1974] e nel 1979 dimostrò il teorema di Hex e mostrò che è equivalente al teorema del punto fisso di Brouwer nel piano [@gale1979].

Tre problemi del capitolo vengono dalla gara Putnam. Il mucchio della @prop:cgt-prime-heap è il Problema A2 del 2006 [@putnam2006], il poliedro della @prop:cgt-polyhedron è il Problema B2 del 2002 [@putnam2002] e i pioli della @prop:cgt-pegs sono il Problema B2 del 2020 [@putnam2020].

## Dove porta

Tutti i giochi di questo capitolo sono imparziali: entrambi i giocatori hanno le stesse mosse disponibili. In un gioco partigiano, come gli scacchi o il Go, i giocatori hanno mosse diverse. J. H. Conway costruì una teoria dei giochi partigiani negli anni Settanta, in cui ogni gioco ha un valore che può essere un numero, un *nimber* come i valori di questo capitolo, o nessuno dei due. Questa teoria è l'oggetto di [@berlekamp2001].

C21, sulla teoria dei giochi, studia giochi di un altro tipo, in cui i giocatori scelgono simultaneamente e con informazione nascosta. I suoi teoremi di esistenza usano il teorema del punto fisso di Brouwer, il teorema che Gale mise in relazione con Hex.

Questo è l'ultimo capitolo di D11. I metodi dei capitoli precedenti tornano qui. Le posizioni P formano un insieme invariante come nel Capitolo 2, le dimostrazioni che i giochi terminano sono monovarianti come nel Capitolo 3 e una strategia vincente è una costruzione come nel Capitolo 11.

## Altri libri

[@berlekamp2001] è il libro classico sui giochi combinatori, con Nim, Kayles, il gioco di Wythoff e molti altri nel suo primo volume. [@engel1998] contiene un capitolo sui giochi con molti problemi brevi del tipo dell'@exr:cgt-take-three e dell'@exr:cgt-dominoes.
