---
title: Note
source: content/S20-sequences-and-series/05-geometric-sums/notes.md
source_hash: "a285bdf3"
translator: agent
reviewed_by: ""
---

## Storia

Il Problema 79 del papiro matematico di Rhind, la somma della @sec:gsm-formula, fu copiato dallo scriba Ahmose intorno al 1650 a.C. [@chace1927, pp. 1 e 112]. Chace lo legge come 7 case con 7 gatti in ciascuna casa, ogni gatto caccia 7 topi, e così via. Lo paragona alla filastrocca «As I was going to St Ives». Riporta inoltre che Rodet trovò un problema dello stesso tipo, con ragione 7, nel *Liber abaci* di Leonardo Pisano, detto Fibonacci [@chace1927, p. 112].

Euclide dà un metodo generale per sommare una serie geometrica nella Proposizione 35 del Libro IX degli *Elementi*. A parole, confronta due rapporti. L'ultimo termine meno il primo termine sta alla somma di tutti i termini che precedono l'ultimo come il secondo termine meno il primo termine sta al primo termine. Con $a_1 = a$ e la ragione $r$ questo è il @thm:gsm-sum. Heath la definisce «forse la più interessante» delle proposizioni sui numeri degli *Elementi*, «dato che fornisce un metodo ... per sommare qualsiasi serie di termini in progressione geometrica» [@heath1908, vol. 2, pp. 420 e 421]. La proposizione successiva, IX.36, usa la somma $1 + 2 + 4 + \dots + 2^{n-1}$ per ottenere numeri perfetti, come nell'@exr:gsm-perfect [@heath1908, vol. 2, p. 421].

Una rendita può anche essere pagata per tutta la vita di una persona. Nel 1693 Edmond Halley usò i registri delle nascite e delle morti della città di Breslavia per stimare la mortalità a ogni età. Con queste stime cercò di calcolare il prezzo di rendite di questo tipo [@halley1693]. Un prezzo di questo tipo somma i valori attuali dei pagamenti futuri, come nella @def:gsm-present-value, e ogni pagamento conta solo se la persona è ancora in vita.

Per altri problemi, il testo gratuito di OpenStax [@abramson2021, Sezione 11.4] tratta serie geometriche e rendite con molti esempi svolti, e Rusczyk e Crawford [@rusczyk2008] propongono problemi di gara.

## Dove porta questo capitolo

Il Capitolo 6 scrive le somme di questo capitolo nella forma breve $\sum_{k=0}^{n-1} ar^k$, e il Capitolo 8 dimostra di nuovo il @thm:gsm-sum per induzione. Nel Capitolo 11 il numero di termini cresce senza fine: quando $-1 < r < 1$, la somma $a + ar + ar^2 + \dots$ si avvicina a $\frac{a}{1 - r}$ quanto si vuole. Con questo, un pagamento $P$ a ogni periodo per sempre ha valore attuale $\frac{P}{i}$. S21, *Calcolo combinatorio e probabilità*, usa le serie geometriche per calcolare la probabilità che un gioco finisca in un dato turno. T1 torna ai numeri $2^n - 1$ e ai numeri perfetti.
