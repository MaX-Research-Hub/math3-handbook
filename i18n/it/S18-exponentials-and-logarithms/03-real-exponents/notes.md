---
title: Note
source: content/S18-exponentials-and-logarithms/03-real-exponents/notes.md
source_hash: "08fe0333"
translator: agent
reviewed_by: ""
---

## Storia

La notazione $a^3$ per un esponente intero compare nella *Géométrie* di Cartesio, del 1637. Gli esponenti non interi arrivarono poco dopo. Wallis lavorò con «indici» negativi e frazionari nel suo *Arithmetica Infinitorum* del 1656 [@wallis1656], e in una lettera del 1676 Newton scrisse $a^{1/2}$ per $\sqrt{a}$ e $a^{-1}$ per $\frac{1}{a}$ senza alcun commento. Cajori ricostruisce questi passi nella sua storia della notazione [@cajori1928].

Per lungo tempo nessuno si chiese cosa significhi $2^{\sqrt{2}}$. I matematici davano per scontati i numeri reali e supponevano che una potenza con esponente irrazionale fosse il valore a cui tendono le potenze con frazioni vicine. La questione di che cosa sia un numero reale arrivò solo nel XIX secolo. Nel 1872 Dedekind definì i numeri reali mediante tagli dei numeri razionali e dimostrò la completezza che il @rem:rexp-complete dà per buona [@dedekind1872].

Nella sua conferenza del 1900 a Parigi, Hilbert elencò 23 problemi per il nuovo secolo. Il settimo problema chiede se $2^{\sqrt{2}}$ sia trascendente, cioè non sia radice di alcun polinomio a coefficienti interi [@hilbert1902b]. Nel 1934 Gelfond e Schneider dimostrarono, ognuno da parte sua, che la risposta è sì.

## Dove porta questo capitolo

Questo capitolo rende $x \mapsto b^x$ una funzione su tutti i numeri reali, con la regola d'ordine e le proprietà delle potenze. Il Capitolo 4 disegna il suo grafico e la studia come funzione. La regola d'ordine dice che la funzione è iniettiva, quindi è invertibile: la sua inversa è il logaritmo del Capitolo 7. Il Capitolo 6 incontra la base più importante, il numero $e$.

N1, *Analisi*, segue una strada diversa per arrivare alla stessa funzione. Definisce $e^x$ mediante una serie, il logaritmo naturale come sua inversa e poi $b^x = e^{x \ln b}$. Lì la completezza dei numeri reali è un assioma, e la morsa della Sezione 2 diventa l'enunciato che $b^x$ è continua.

## Altri libri

Axler [@axler2012] tratta gli esponenti razionali e reali con dimostrazioni complete, come passo verso le funzioni esponenziali e i logaritmi. Simmons [@simmons1981] offre una trattazione breve delle potenze e delle loro proprietà. Abbott [@abbott2015] inizia il suo corso di analisi dall'irrazionalità di $\sqrt{2}$ e dalla completezza dei numeri reali, i due fatti su cui poggia questo capitolo.
