---
title: Note
source: content/N9-partial-differential-equations/10-conservation-laws/notes.md
source_hash: "a84cc27f"
translator: agent
reviewed_by: ""
---

## Storia

Nel 1848 Stokes scoprì che le soluzioni regolari per un'onda sonora finiscono dopo un tempo finito, e considerò un salto [@stokes1848]. Riemann studiò due gas separati da un salto e seguì le onde che nascono dal salto [@riemann1860]. Le condizioni al salto portano i nomi di Rankine e Hugoniot, che lavorarono sulla termodinamica dei gas [@rankine1870; @hugoniot1887].

Burgers studiò l'equazione con viscosità come modello di turbolenza [@burgers1948]. Hopf [@hopf1950] e Cole [@cole1951] la risolsero, e Hopf fece tendere la viscosità a $0$. Lax [@lax1957] e Oleinik [@oleinik1957] trattarono flussi convessi generali. Negli stessi anni apparve il modello del traffico [@lighthillwhitham1955; @richards1956], e Godunov pubblicò il suo schema [@godunov1959]. Kružkov trovò le disuguaglianze che valgono per ogni flusso, in un numero qualsiasi di variabili spaziali [@kruzkov1970].

## Dove porta

N22 tratta i sistemi di leggi di conservazione, come le equazioni di un gas. N17 contiene la teoria delle soluzioni di viscosità delle equazioni di Hamilton-Jacobi. N11 definisce le soluzioni deboli delle equazioni ellittiche. Il Capitolo 11 ritorna alle equazioni lineari.

## Altri libri

[@evans2010, Sezioni 3.4 e 4.4] contiene la formula di Lax-Oleinik, il problema di Riemann, i tempi lunghi e la trasformazione di Cole-Hopf. [@dafermos2016] è l'opera completa sulla teoria, per una singola equazione e per i sistemi. [@leveque1992] è un libro breve sulla teoria e sui metodi numerici, e [@leveque2002] lo continua.

Mathlib non ha una teoria delle leggi di conservazione [@mathlib2026]. Gli strumenti delle nostre dimostrazioni ci sono.
