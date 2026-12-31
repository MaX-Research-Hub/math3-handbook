---
title: Note
source: content/D1-discrete-mathematics/14-ramsey/notes.md
source_hash: "6d342977"
translator: agent
reviewed_by: ""
---

## Storia

F. P. Ramsey dimostrò il suo teorema nel 1930, come lemma in un articolo su un problema di logica: il problema della decisione per una classe di formule [@ramsey1930]. Morì nello stesso anno, a 26 anni. Il teorema divenne molto noto grazie a un articolo di P. Erdős e G. Szekeres del 1935 [@erdos1935]. Lo ritrovarono studiando punti nel piano e dimostrarono la stima $R(s, t) \le \binom{s + t - 2}{s - 1}$ della Sezione 2. Il problema della festa con sei persone apparve come problema di gara negli anni cinquanta. A. W. Goodman contò i triangoli monocromatici nel 1959 [@goodman1959].

Nel 1947 Erdős dimostrò la stima dal basso $R(k, k) > 2^{k/2}$ mediante un conteggio [@erdos1947]. Questo breve articolo è spesso considerato l'inizio del metodo probabilistico del Capitolo 15. R. E. Greenwood e A. M. Gleason calcolarono $R(3, 4) = 9$, $R(3, 5) = 14$, $R(4, 4) = 18$ e $R(3, 3, 3) = 17$ nel 1955 [@greenwood1955]. Per i valori successivi servirono i computer: B. McKay e S. Radziszowski dimostrarono $R(4, 5) = 25$ nel 1995. S. Radziszowski tiene aggiornata una rassegna di tutti i valori e le stime note per i numeri di Ramsey piccoli [@radziszowski2026]. Le voci più recenti comprendono la stima $R(5, 5) \le 46$ di V. Angeltveit e B. McKay [@angeltveit2024].

I. Schur dimostrò il suo teorema nel 1916, per le congruenze [@schur1916], e B. L. van der Waerden dimostrò il suo nel 1927 [@waerden1927]. Entrambi vennero prima dell'articolo di Ramsey. Lavori successivi mostrarono che i tre risultati appartengono a un'unica teoria. Il libro di R. L. Graham, B. L. Rothschild e J. H. Spencer è il riferimento standard [@graham1990].

## Dove porta

Il divario tra $\sqrt{2}^{\,k}$ e $4^k$ per $R(k, k)$ è una questione centrale della combinatoria. M. Campos, S. Griffiths, R. Morris e J. Sahasrabudhe migliorarono la base della stima dall'alto sotto 4 [@campos2026], il primo miglioramento esponenziale dal 1935. La stima dal basso deriva ancora da colorazioni casuali, e nessuna costruzione esplicita le si avvicina.

I computer risolvono i casi piccoli. M. Heule ha dimostrato che $S(5) = 160$ con un risolutore SAT [@heule2018], e la dimostrazione di $R(4, 5) = 25$ richiese una vasta ricerca. Dimostrazioni di questo tipo pongono la domanda di come fidarsi di un calcolo, a cui i verificatori di dimostrazioni formali danno una risposta.

La teoria di Ramsey si estende ben oltre i grafi. E. Szemerédi dimostrò nel 1975 che ogni insieme di interi con densità positiva contiene progressioni aritmetiche arbitrariamente lunghe, una forma molto più forte del teorema di van der Waerden. B. Green e T. Tao dimostrarono nel 2004 che i numeri primi contengono progressioni aritmetiche arbitrariamente lunghe. In logica, J. Paris e L. Harrington trovarono nel 1977 una variante del teorema di Ramsey finito che è vera ma non dimostrabile nell'aritmetica di Peano.

## Altri libri

La Sezione 8.3 del manuale di D. B. West sulla teoria dei grafi tratta i numeri di Ramsey con molti esercizi [@west2001]. M. Aigner e G. M. Ziegler presentano la dimostrazione di Erdős per conteggio e altri ragionamenti brevi dello stesso tipo [@aigner2018]. Il libro di Graham, Rothschild e Spencer tratta la teoria di Ramsey in profondità, con i teoremi di Schur e van der Waerden e molte generalizzazioni [@graham1990].
