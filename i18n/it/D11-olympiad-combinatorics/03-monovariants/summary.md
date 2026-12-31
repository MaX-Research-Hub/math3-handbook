---
title: Riepilogo
source: content/D11-olympiad-combinatorics/03-monovariants/summary.md
source_hash: "2c089c5c"
translator: agent
reviewed_by: ""
---

- Un [[monovariant|monovariante]] è una quantità che ogni mossa cambia in una sola direzione (@def:mono-monovariant). Un invariante dice dove un processo non può arrivare. Un monovariante dice che il processo non può durare per sempre, e come finisce.
- I monovarianti spesso funzionano insieme a un invariante. Nel processo dei segni, il totale cresce a ogni mossa e la somma dei valori assoluti lo blocca (@prop:mono-signs).
- Un monovariante stretto a valori nei numeri naturali ferma ogni processo, dopo al massimo un numero di mosse pari al suo valore iniziale (@thm:mono-stops). La dimostrazione usa il principio del buon ordinamento.
- Nel problema del pentagono dell'IMO 1986, prendi la differenza tra i due vicini di ogni vertice e sia $f$ la somma dei quadrati di queste cinque differenze. Un passo su un numero $y < 0$ abbassa $f$ di esattamente $2 \lvert y \rvert S$, dove $S > 0$ è la somma dei cinque numeri. Così il processo si arresta (@prop:mono-pentagon).
- Un peso sulle caselle di una scacchiera può escludere un obiettivo. Con il peso $x^d$ e $x^2 + x = 1$, nessun salto aumenta il peso dei soldati di Conway. Il semipiano ha peso esattamente 1, quindi nessun esercito finito raggiunge la riga 5 (@prop:mono-conway).
- Le liste di numeri naturali di lunghezza fissata non hanno catene decrescenti infinite nell'ordine lessicografico (@thm:mono-lex-wellfounded), quindi una lista può fare da monovariante. Questo dimostra che un processo si arresta, ma non fornisce una stima sulla sua lunghezza.
- L'intervallo di un monovariante limita il numero di passi. Nelle monete dell'IMO 2019, l'ultima moneta dà $L(C'\mathrm{T}) = L(C')$ e $L(C'\mathrm{H}) = L(\overline{C'}) + n$, e il numero medio di passi è $n(n + 1)/4$ (@prop:mono-bath).
- Un monovariante naturale che non cresce mai è costante da una certa mossa in poi, e le mosse che lo mantengono fisso mostrano come finisce il processo. Nelle monete dell'IMO 2022, il numero di blocchi dà la risposta $n \le k \le \lceil 3n/2 \rceil$ (@prop:mono-oslo).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\overline{C}$ | la fila di monete $C$ letta da destra a sinistra, con ogni moneta girata | @sec:mono-how-long |
