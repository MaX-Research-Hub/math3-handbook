---
title: Note
source: content/G17-geometric-group-theory/02-quasi-isometries/notes.md
source_hash: "f3e4812e"
translator: agent
reviewed_by: ""
---

## Storia

Nel 1955 Švarc dimostrò che la crescita del volume delle palle nel rivestimento universale di una varietà compatta dipende solo dal gruppo fondamentale [@svarc1955]. Milnor ritrovò il risultato e lo pubblicò nel 1968, con stime della crescita di $\pi_1(M)$ date dalla curvatura di $M$ [@milnor1968]. Il @thm:qiso-svarc-milnor risale a questi due articoli. Il nome Švarc è scritto anche Schwarz.

Poincaré costruì gruppi di moti del piano iperbolico mediante poligoni nel 1882 [@poincare1882]. Nel 1911 Dehn usò la tassellazione con $4g$-goni per risolvere il problema della parola nei gruppi di superficie [@dehn1911]. Gromov fece delle quasi-isometrie un argomento a sé. Nella sua dimostrazione che i gruppi a crescita polinomiale sono virtualmente nilpotenti prese limiti di spazi riscalati [@gromov1981b]. Van den Dries e Wilkie costruirono questi limiti con ultrafiltri [@vandendrieswilkie1984]. Nel 1987 seguì la teoria dei gruppi iperbolici di Gromov [@gromov1987].

## Dove porta

Il Capitolo 3 studia la crescita delle palle e il Capitolo 4 gli spazi iperbolici, dove le quasi-geodetiche restano vicine alle geodetiche. I Capitoli 5-7 usano gli invarianti della Sezione 2.5. G2 guarda le tassellazioni del piano iperbolico con molti altri poligoni. G30 studia i reticoli, i gruppi nell'ultima riga della tabella della Sezione 2.8.

## Altri libri

Bridson e Haefliger dimostrano il lemma di Švarc-Milnor per gli spazi metrici in [@bridsonhaefliger1999, Capitolo I.8]. Löh dà un'introduzione lenta e accurata con molti esempi in [@loh2017, Capitolo 5]. Druţu e Kapovich trattano il materiale di questo capitolo e i coni asintotici in [@drutukapovich2018, Capitoli 8 e 10], e molti risultati di rigidità nei Capitoli 16, 20 e 23-25. De la Harpe fornisce molti esempi di gruppi e problemi aperti in [@delaharpe2000, Capitolo IV].

Mathlib ha gli spazi propri come `ProperSpace` [@mathlib2026]. Non abbiamo trovato quasi-isometrie né il lemma di Švarc-Milnor lì.
