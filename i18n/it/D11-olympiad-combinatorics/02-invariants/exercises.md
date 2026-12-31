---
title: Esercizi
source: content/D11-olympiad-combinatorics/02-invariants/exercises.md
source_hash: "53cd9328"
translator: agent
reviewed_by: ""
---

::: exercise exr:ivt-board-thirty {level=1}
I numeri $1, 2, \dots, 30$ sono scritti su una lavagna. Una mossa cancella due numeri $a$ e $b$ e scrive $\lvert a - b \rvert$. Dimostra che l'ultimo numero è dispari.
:::

::: exercise exr:ivt-cups {level=1}
Sette bicchieri sono capovolti. Dimostra che se una mossa gira esattamente quattro bicchieri, i bicchieri non possono mai stare tutti rivolti verso l'alto. Poi trova tre mosse che girano tutti e sette i bicchieri quando una mossa gira esattamente cinque bicchieri.
:::

::: exercise exr:ivt-inversions-count {level=1}
Conta le inversioni di $5\,1\,4\,2\,3$ e di $2\,3\,4\,5\,1$. Ciascuna è pari o dispari?
:::

::: exercise exr:ivt-sum-board {level=1}
I numeri $1, 2, \dots, 20$ sono scritti su una lavagna. Una mossa cancella due numeri $a$ e $b$ e scrive $a + b - 1$. Trova una quantità che non cambia e usala per trovare l'ultimo numero.
:::

::: exercise exr:ivt-difference-final {level=2}
Sulla lavagna $1, 2, \dots, 10$ con le mosse $a, b \mapsto \lvert a - b \rvert$ della Sezione 1, mostra che l'ultimo numero può essere ciascuno di $1, 3, 5, 7, 9$, e nient'altro.
:::

::: exercise exr:ivt-chameleons {level=2}
Un'isola ha 14 camaleonti grigi, 15 marroni e 17 cremisi, con la regola della Sezione 3. Mostra che tutti possono diventare marroni e indica gli incontri.
:::

::: exercise exr:ivt-product-board {level=2}
I numeri $1, 2, \dots, n$ sono scritti su una lavagna, e una mossa cancella $a$ e $b$ e scrive $a + b + ab$. Trova l'ultimo numero.
:::

::: exercise exr:ivt-harmonic {level=2}
I numeri $1, 2, 3, 4, 5, 6$ sono scritti su una lavagna, e una mossa cancella $a$ e $b$ e scrive $\frac{ab}{a + b}$. Trova l'ultimo numero.
:::

::: exercise exr:ivt-cycle-parity {level=2}
Una permutazione $p$ di $n$ oggetti ha $c$ cicli, inclusi i punti fissi. Mostra che $\operatorname{inv}(p) \equiv n - c \pmod 2$. Usa questo fatto per mostrare che un ciclo di lunghezza pari è una permutazione dispari.
:::

::: exercise exr:ivt-shifted-fifteen {level=2}
Un gioco del 15 ha lo spazio vuoto nell'angolo in alto a sinistra e poi le tessere $1, 2, \dots, 15$ in ordine, riga per riga. Si può risolvere?
:::

::: exercise exr:ivt-knights {level=2}
Un vecchio rompicapo mette due cavalli bianchi negli angoli in alto di una scacchiera tre per tre e due cavalli neri negli angoli in basso. Una mossa sposta un cavallo come negli scacchi verso una casella vuota. Mostra che non si può mai arrivare ad avere i cavalli bianchi su due angoli opposti e i cavalli neri sugli altri due angoli. (Disegna il grafo delle mosse del cavallo sulle otto caselle diverse dal centro.)
:::

::: exercise exr:ivt-bfs-code {level=2 compute=true}
Modifica il programma della Sezione 6 per una scacchiera due per tre con le tessere da 1 a 5, risolta come $1\,2\,3$ sopra $4\,5$ e lo spazio vuoto. Quante posizioni possono raggiungere quella risolta? Quante mosse richiede la posizione più lontana, e quali sono? Verifica che il test di parità del @thm:ivt-fifteen, modificato per questa scacchiera, sia completo.
:::

::: exercise exr:ivt-lean {level=2 lean=true}
In Lean 4 con Mathlib, definisci le stringhe del rompicapo MIU come liste su un tipo con le tre lettere M, I e U, e le quattro regole come una relazione. Dimostra che il numero di lettere I in una stringa derivabile non è divisibile per 3, e concludi la @prop:ivt-miu. Poi enuncia il @thm:ivt-swap-parity con `Equiv.Perm.sign` e `Equiv.swap`.
:::

::: exercise exr:ivt-pentagon-win {level=3}
Completa il gioco del pentagono dell'@ex:ivt-pentagon: mostra che il gioco si può vincere nel vertice $k$ con $k \equiv W \pmod 5$. (Trova una combinazione di turni che aggiunge 1 a due vertici adiacenti a un vertice $v$ e $-2$ a $v$, e una che sposta 5 da un vertice al suo vicino.)
:::

::: exercise exr:ivt-miu-complete {level=3}
Mostra che nel rompicapo MIU ogni stringa $\mathrm{M}\mathrm{I}^k$ con $3 \nmid k$ è derivabile, dove $\mathrm{I}^k$ è la stringa di $k$ lettere I.
:::

::: exercise exr:ivt-lamps-circle {level=3}
Ora $n \ge 4$ lampade sono disposte in cerchio, tutte spente, e una mossa accende o spegne tre lampade vicine. Mostra che ogni stato è raggiungibile se $3 \nmid n$, e che esattamente $2^{n-2}$ stati sono raggiungibili se $3 \mid n$.
:::

::: exercise exr:ivt-chameleon-rule {level=3}
Un'isola ha $g$ camaleonti grigi, $b$ camaleonti marroni e $c$ camaleonti cremisi, con la regola della Sezione 3. Mostra che tutti possono diventare cremisi se e solo se $g \equiv b \pmod 3$, con un'eccezione: tutti i camaleonti sono grigi, o tutti sono marroni, e il loro numero è un multiplo di 3.
:::

::: exercise exr:ivt-fifteen-solvable {level=4 source=johnson1879}
Dimostra che ogni posizione del gioco del 15 con $\operatorname{inv} + d$ pari è risolvibile.
:::

## Approfondimento

- Un invariante dimostra che qualcosa non può accadere, e una costruzione dimostra che qualcosa può accadere. Prendi un problema di questo capitolo e discuti con un amico quale delle due metà è stata più difficile, e perché.
- La Sezione 4 dice che un invariante di una lavagna di numeri deve essere simmetrico. Rifletti su che cosa cambia quando i numeri sono disposti in fila e una mossa può combinare solo numeri vicini.
- Insegna il gioco del 15 a qualcuno che non ha visto la dimostrazione. Dagli prima la posizione del 1880, e lascia che provi. Poi guidalo alle inversioni con il disegno a fili della @fig:ivt-inversions.
- Un piccolo progetto: scrivi un programma che trova il grafo degli stati delle lampade in fila per $n$ da 3 a 12 e conta le sue componenti. Confronta il conteggio con i quattro valori dell'invariante della @prop:ivt-lamps.
