---
title: Note
source: content/D1-discrete-mathematics/01-counting/notes.md
source_hash: "ccc949f9"
translator: agent
reviewed_by: ""
---

## Storia

La regola della somma e la regola del prodotto sono vecchie quanto il conteggio stesso, e nessuno può indicare la prima persona che le ha usate. I primi testi in India, in Medio Oriente e in Europa le impiegavano per molti conteggi. Si contavano le parole che si possono formare con un alfabeto, i sapori che si possono combinare da un elenco e i metri di un verso. Questi conteggi sono l'oggetto del Capitolo 2, che racconta una parte di questa storia.

Il conteggio delle strette di mano è apparso a stampa prima della maggior parte della teoria dei grafi. Eulero lo scrisse nel 1736 nel suo articolo sui sette ponti di Königsberg, pubblicato nel 1741 [@euler1741]. Osservò che i numeri di ponti nelle quattro parti della città sommano al doppio del numero dei ponti, dato che ogni ponte ha due estremità. La dimostrazione della @prop:handshake-count è il suo ragionamento detto in altri termini. La formula $v - e + f = 2$ dell'@ex:cnt-soccer-ball è pure sua, da un articolo successivo.

Il doppio conteggio ha molti nomi. Alcuni libri lo chiamano principio di Fubini, dal teorema sull'ordine di integrazione in un integrale doppio, dato che l'@eq:cnt-double cambia l'ordine di una doppia somma nello stesso modo. Altri lo chiamano conteggio in due modi. [@aigner2018] ha un capitolo a lui dedicato, con dimostrazioni che stanno in poche righe.

La dimostrazione biiettiva divenne un metodo a sé nel Novecento. [@stanley2012] chiede in molti esercizi una dimostrazione combinatoria, per biiezione o per doppio conteggio, e valuta ogni esercizio secondo la sua difficoltà. [@benjamin2003] dimostra più di duecento identità, ciascuna con un conteggio di un insieme in due modi.

Le tabelle di 0 e 1 con date somme di riga e di colonna dell'@exr:cnt-permutation-matrices hanno una lunga storia in statistica, dove sono tabelle con totali fissi. Anand, Dumir e Gupta trovarono il conteggio per somme pari a 2 con le funzioni generatrici nel 1966 [@anand1966], e per somme generali non si conosce nessuna formula chiusa.

## Dove porta

Il Capitolo 2 usa la regola del prodotto per contare disposizioni e selezioni, e il Capitolo 3 mostra che il numero $s(n, k)$ dell'@ex:cnt-complement-bijection è il coefficiente binomiale. Il Capitolo 4 trasforma la regola della somma nel principio dei cassetti, e il Capitolo 5 corregge la regola della somma per gli insiemi che si sovrappongono. Il conteggio delle strette di mano torna nel Capitolo 9 come primo teorema sui grafi. P1 Probabilità divide un conteggio per un altro, e ogni probabilità su un insieme finito con esiti equiprobabili è un conteggio di questo capitolo. D2 Combinatoria fa della dimostrazione biiettiva il suo strumento principale.

## Altri libri

[@lovasz2003, Capitolo 1] tratta le stesse regole con molti rompicapi, ed è il libro più vicino a questo capitolo. [@levin2019, Capitolo 1] è gratuito online e ha molti esercizi con suggerimenti. [@stanley2012, Capitolo 1] è più difficile e va molto più lontano; la sua prima sezione conta con le biiezioni fin dalla prima pagina. [@benjamin2003] è un libro di dimostrazioni per conteggio che un lettore di questo capitolo può affrontare subito.
