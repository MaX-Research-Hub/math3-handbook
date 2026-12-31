---
title: Note
source: content/G17-geometric-group-theory/06-bass-serre-theory/notes.md
source_hash: "365f9554"
translator: agent
reviewed_by: ""
---

## Storia

Schreier dimostrò che i sottogruppi dei gruppi liberi sono liberi [@schreier1927], e Kurosh trovò i sottogruppi dei prodotti liberi [@kurosh1934]. Higman, Neumann e Neumann introdussero le estensioni che portano le loro iniziali, per immergere gruppi in gruppi con una proprietà assegnata [@higmanneumann1949]. Il lemma di Britton viene dal suo lavoro sul problema della parola [@britton1963]. Stallings dimostrò il suo teorema sulle estremità prima per i gruppi privi di torsione [@stallings1968] e poi in generale [@stallings1971].

Serre tenne un corso sugli alberi e gli amalgami al Collège de France nel 1968/69, e da lì nacque il libro *Trees* [@serre1980]. Le Sezioni 6.4 e 6.5 trattano il caso generale. Nell'introduzione dell'edizione francese del 1977 Serre scrive che le sue definizioni e i suoi teoremi nella forma definitiva, e le dimostrazioni, sono dovuti a Bass. Il libro studia anche la proprietà FA. Un articolo successivo di Bass dà la teoria con i rivestimenti di grafi di gruppi [@bass1993].

## Dove porta

Il Capitolo 7 studia i gruppi amenabili, che non contengono nessun gruppo libero di rango $2$. Il Capitolo 8 studia una proprietà per le rappresentazioni unitarie che implica la proprietà FA. G25 tratta gli edifici, nei quali gli alberi sono il caso di dimensione $1$. N5 ha l'azione di $SL(2, \mathbb{Z})$ sul semipiano superiore, e l'albero della Sezione 6.6 sta al suo interno. G18 taglia le $3$-varietà lungo superfici e ottiene spezzamenti dei loro gruppi.

## Altri libri

Il libro di Serre tratta gran parte di questo capitolo. Bridson e Haefliger trattano gli amalgami e gli alberi in [@bridsonhaefliger1999, Capitoli II.12 e III.Γ], e Druţu e Kapovich dimostrano il teorema di Stallings in [@drutukapovich2018, Capitoli 20 e 21].

Mathlib ha forme normali per gli amalgami come `Monoid.PushoutI.NormalWord` e per le estensioni HNN come `HNNExtension.NormalWord` [@mathlib2026]. Il lemma di Britton è `HNNExtension.ReducedWord.toList_eq_nil_of_mem_of_range`. Lì non abbiamo trovato azioni di gruppi sugli alberi.
