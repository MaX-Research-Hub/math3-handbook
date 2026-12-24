---
title: Note
source: content/S20-sequences-and-series/07-recursion-fibonacci/notes.md
source_hash: "bdeb2a59"
translator: agent
reviewed_by: ""
---

## Storia

Leonardo Pisano, noto oggi come Fibonacci, terminò il *Liber abaci* nel 1202, e una seconda edizione seguì nel 1228 [@oconnor1998fi]. Il problema dei conigli si trova nella terza sezione del libro [@oconnor1998fi]. La traduzione inglese di Laurence Sigler riporta il problema e l'elenco di conteggi di Leonardo a margine [@sigler2002, pagine 404 e 405]. Édouard Lucas studiò a lungo la successione e la sua parente 1, 3, 4, 7, 11 nel 1878 [@lucas1878].

I numeri sono più antichi dei conigli. Parmanand Singh mostra che gli studiosi indiani di metrica contavano i ritmi di sillabe brevi e lunghe con questi numeri. Virahanka, tra il 600 e l'800, Gopala, prima del 1135, e Hemacandra, intorno al 1150, diedero tutti la regola secondo cui ogni conteggio è la somma dei due precedenti [@singh1985].

Euclide definì la divisione di un segmento in estrema e media ragione, la nostra sezione aurea. Keplero la mise in relazione con i rapporti tra i numeri di Fibonacci in una lettera del 1609, e il nome «sezione aurea» apparve a stampa nel 1835 [@oconnor2001gr]. La formula esplicita del @thm:rcs-binet porta il nome di Jacques Binet, che la pubblicò nel 1843 in una memoria sulle equazioni alle differenze lineari [@binet1843]. De Moivre l'aveva trovata nel 1718 [@oconnor2015bi].

## Letture complementari

Graham, Knuth e Patashnik dedicano un'intera sezione ai numeri di Fibonacci, con l'identità di Cassini, l'identità di taglio della @sec:rcs-counting e molte altre [@graham1994, Sezione 6.6]. Il testo libero OpenStax tratta le formule ricorsive e i numeri di Fibonacci con esempi svolti [@abramson2021, Sezione 11.1]. Gelfand e Shen [@gelfand1993] e Rusczyk e Crawford [@rusczyk2008] propongono problemi su successioni e ricorsione, di livello adatto a questo libro. Nell'assistente di dimostrazione Lean, la libreria Mathlib definisce i numeri di Fibonacci come `Nat.fib`, con $F_0 = 0$. Contiene le dimostrazioni dell'identità di Cassini, dell'identità di taglio della @sec:rcs-counting, della formula di Binet e del limite dei rapporti. La sezione aurea è `Real.goldenRatio` [@mathlib2026].

## Dove porta questo capitolo

Il Capitolo 8 trasforma il ragionamento della @prop:rcs-same-start nel principio di dimostrazione per induzione, e dimostra l'identità di Cassini e la formula di Binet in quella forma. I Capitoli 10 e 11 precisano cosa significhi che i rapporti $F_{n+1} / F_n$ si stabilizzano vicino a $\phi$. D1, *Matematica discreta*, risolve ogni ricorrenza lineare a coefficienti costanti con il metodo del @thm:rcs-binet, e F1, *Dimostrazioni*, usa definizioni ricorsive per insiemi e funzioni. In N1, *Analisi*, una regola $a_{n+1} = f(a_n)$ riappare nel metodo di Newton per le radici di un'equazione. A1, *Algebra lineare*, scrive il passo $(F_n, F_{n+1}) \mapsto (F_{n+1}, F_{n+1} + F_n)$ come una matrice, e le sue potenze danno i numeri di Fibonacci.
