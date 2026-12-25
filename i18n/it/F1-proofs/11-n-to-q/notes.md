---
title: Note
source: content/F1-proofs/11-n-to-q/notes.md
source_hash: "3b7b6436"
translator: agent
reviewed_by: ""
---

## Storia

Per la maggior parte della storia, i numeri naturali non ebbero bisogno di alcuna fondazione. Euclide dimostrò fatti su di essi e nessuno chiese cosa fossero. La questione nacque nel XIX secolo, quando i numeri reali dell'analisi furono posti su una base solida. Richard Dedekind costruì i numeri reali a partire dai razionali mediante tagli nel 1872 [@dedekind1872]. Ciò che restava era l'inizio: i numeri naturali.

Hermann Grassmann aveva già definito l'addizione e la moltiplicazione per ricorsione in un manuale scolastico del 1861, e dimostrò le loro regole per induzione. Dedekind andò oltre nel suo libro del 1888 [@dedekind1888]. Definì un *einfach unendliches System*, un «sistema semplicemente infinito», che è il nostro sistema di Peano, e capì che le definizioni ricorsive richiedono una dimostrazione. Dimostrò il teorema di ricorsione e dimostrò che due sistemi di questo tipo sono gli stessi a meno dei nomi dei loro elementi (@exr:nq-peano-unique). Giuseppe Peano pubblicò i suoi assiomi un anno dopo, in un breve libro scritto in latino e in una nuova notazione logica [@peano1889]. I suoi assiomi dicono lo stesso di quelli di Dedekind, e Peano riconobbe il debito verso il libro di Dedekind. Il nome «assiomi di Peano» si è conservato, in parte perché la forma di Peano era breve e facile da citare.

Leopold Kronecker disse, come riferì Heinrich Weber, che Dio fece i numeri interi e che tutto il resto è opera dell'uomo. Le costruzioni di questo capitolo lo prendono alla lettera, con «i numeri naturali» al posto di «i numeri interi». John von Neumann diede nel 1923 i numeri naturali insiemistici $0 = \varnothing$ e $s(n) = n \cup \{n\}$, così che ogni numero è l'insieme dei numeri che lo precedono. I *Grundlagen der Analysis* di Edmund Landau, del 1930, costruirono tutta la catena dagli assiomi di Peano ai numeri complessi in 301 teoremi numerati, senza figure e senza motivazione [@landau1930]. Nella prefazione Landau chiede allo studente di dimenticare ciò che ha appreso. Molti libri successivi, incluso questo capitolo, seguono l'ordine di Landau.

Anche la lacuna in $\sqrt2$ è antico. La tavoletta cuneiforme babilonese YBC 7289, risalente al periodo tra il 1800 e il 1600 a.C., mostra un quadrato con la sua diagonale e il valore di $\sqrt2$ in base 60 come $1;24,51,10$, che è circa $1.4142130$. Il metodo della @sec:gaps-in-q, che sostituisce $b$ con la media di $b$ e $\frac{2}{b}$, produce valori di questo tipo, ed Erone di Alessandria lo descrisse nel primo secolo. I Greci sapevano dalla dimostrazione del @thm:no-rational-square-two che nessun rapporto di numeri interi ha quadrato 2. Eudosso costruì una teoria dei rapporti tra lunghezze che evitava il problema, e gli storici confrontano i tagli di Dedekind con questa teoria.

## Dove porta questo capitolo

N1, Capitolo 1, prende i numeri reali come un campo ordinato completo e dimostra i primi risultati da questo assioma. Enuncia la lacuna della @prop:rationals-gap come @prop:reals-rationals-gap, con un'applicazione diversa: la dimostrazione lì invia $q$ a $\frac{2q + 2}{q + 2}$, che porta un razionale positivo verso $\sqrt2$ in un solo passo da entrambi i lati. N1 traccia inoltre le costruzioni per tagli e per successioni di Cauchy. A1 lavora con campi in generale. Le dimostrazioni della @prop:nq-int-rules e della @prop:rat-pair-field-ops sono i primi casi di una costruzione dell'algebra, il campo delle frazioni di un dominio d'integrità. S23 aggiunge i numeri complessi. Il Capitolo 12 mostra come un assistente di dimostrazione verifica dimostrazioni come quelle di questo capitolo, e perché il tipo induttivo `MyNat` della @sec:numbers-in-lean è un sistema di Peano per costruzione.

## Altri libri

*Analysis I* di Tao inizia con gli assiomi di Peano e costruisce gli interi, i razionali e i reali nei primi capitoli, con molti esercizi che chiedono di dimostrare ogni regola [@tao2016]. *Foundations of Analysis* di Landau riporta ogni dimostrazione per esteso [@landau1930]. Il saggio di Dedekind è ancora leggibile ed se ne trova gratis la traduzione inglese [@dedekind1888]. *How to Prove It* di Velleman costruisce gli interi e i razionali come insiemi quoziente nel capitolo sulle relazioni [@velleman2019], e *Book of Proof* di Hammack dà le stesse costruzioni in forma più breve [@hammack2018]. *Naive Set Theory* di Halmos costruisce i numeri naturali dagli insiemi e dimostra il teorema di ricorsione [@halmos1960]. Il Natural Number Game permette di dimostrare le regole della @sec:nat-arithmetic in Lean, in un browser, un livello alla volta [@buzzard2023]. Lean stesso definisce $\mathbb{Q}$. In Mathlib, il file `Mathlib/Data/Rat/Defs.lean` dimostra le prime regole dei numeri razionali e il file `Mathlib/Basic/Real/Basic.lean` definisce $\mathbb{R}$ [@mathlib2026].
