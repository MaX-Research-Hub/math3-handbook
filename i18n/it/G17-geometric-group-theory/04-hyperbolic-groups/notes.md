---
title: Note
source: content/G17-geometric-group-theory/04-hyperbolic-groups/notes.md
source_hash: "eb4d0ef8"
translator: agent
reviewed_by: ""
---

## Storia

Dehn formulò il problema della parola nel 1911 e lo risolse per i gruppi fondamentali delle superfici chiuse con geometria iperbolica [@dehn1911]. Nel 1912 diede una soluzione più semplice che funziona con le parole: l'algoritmo di questo capitolo [@dehn1912]. Nel 1924 Morse studiò le geodetiche sulle superfici chiuse di genere maggiore di $1$ [@morse1924], e il @thm:hypg-morse porta il suo nome. Nel 1984 Cannon dimostrò che i gruppi discreti di moti dello spazio iperbolico con quoziente compatto hanno un numero finito di tipi di cono, quindi le loro serie di crescita sono razionali [@cannon1984].

Gromov definì i gruppi iperbolici nel 1987 e sviluppò la loro teoria [@gromov1987]. Le note di un seminario a Berna contengono dimostrazioni complete [@ghysdelaharpe1990]. Papasoglu dimostrò nel 1995 che una funzione di Dehn sotto $n^2$ è al più lineare [@papasoglu1995]. Ollivier descrive la teoria dei gruppi casuali [@ollivier2005].

## Dove porta

Il Capitolo 5 conta le estremità di un gruppo, una descrizione più grossolana della sua forma all'infinito. Il Capitolo 9 tratta gli spazi a curvatura non positiva, dove i piani piatti sono ammessi. Nel Capitolo 10 uno spazio su cui agisce un gruppo di classi di applicazioni è iperbolico. A25 continua con la piccola cancellazione, il bordo e i complessi cubici. G2 contiene le isometrie del piano iperbolico.

## Altri libri

Bridson e Haefliger trattano gli spazi e i gruppi iperbolici in [@bridsonhaefliger1999, Capitoli III.H e III.$\Gamma$]. Löh offre un primo corso in [@loh2017, Capitolo 7]. Druţu e Kapovich hanno un lungo capitolo sugli spazi e i gruppi iperbolici [@drutukapovich2018].

Mathlib contiene il lemma del ping-pong come `FreeGroup.injective_lift_of_ping_pong`, e per i prodotti liberi come `Monoid.CoprodI.lift_injective_of_ping_pong` [@mathlib2026]. Non vi abbiamo trovato spazi iperbolici, prodotti di Gromov o presentazioni di Dehn.
