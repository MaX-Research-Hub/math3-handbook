---
title: Note
source: content/G17-geometric-group-theory/03-growth/notes.md
source_hash: "b38ed4e5"
translator: agent
reviewed_by: ""
---

## Storia

Švarc nel 1955 e Milnor nel 1968 studiarono la crescita dei gruppi fondamentali, per questioni di volume e curvatura [@svarc1955; @milnor1968]. Nello stesso anno Milnor e Wolf trattarono i gruppi risolubili [@milnor1968b; @wolf1968]. Bass e Guivarc'h determinarono il grado per i gruppi nilpotenti [@bass1972; @guivarch1973]. Grigorchuk rispose alla domanda di Milnor sulla crescita intermedia nel 1983 [@grigorchuk1985; @grigorchuk2014, Sezione 3]. Il @lem:grow-kronecker risale a Kronecker [@kronecker1857].

Gromov dimostrò il suo teorema nel 1981 [@gromov1981b]. La sua dimostrazione prende un limite degli spazi $(G, \frac1n d)$, come nella Sezione 2.7. La crescita polinomiale fa di questo limite uno spazio di dimensione finita. Un teorema sul gruppo delle isometrie di uno spazio di questo tipo fornisce quindi l'azione per matrici che abbiamo trovato con le funzioni armoniche. Van den Dries e Wilkie semplificarono la costruzione del limite con gli ultrafiltri [@vandendrieswilkie1984]. Nel 2010 Kleiner diede la dimostrazione con le funzioni armoniche [@kleiner2010], con idee di Colding e Minicozzi sulle funzioni armoniche sulle varietà. Shalom e Tao la resero finita [@shalomtao2010].

## Dove porta

Il Capitolo 4 studia i gruppi iperbolici. Hanno crescita esponenziale, oppure sono finiti o virtualmente $\mathbb{Z}$. Il Capitolo 7 usa la disuguaglianza nella dimostrazione del @lem:grow-laplacian: un gruppo di crescita subesponenziale è amenabile. L'operatore $A$ descrive una passeggiata aleatoria su $G$, e P4 tratta le passeggiate aleatorie. N43 tratta i gruppi approssimati e il teorema di Breuillard, Green e Tao.

## Altri libri

Tao dimostra il teorema di Gromov nel modo di questo capitolo e con i gruppi approssimati in [@tao2014]. Druţu e Kapovich lo dimostrano con i coni asintotici [@drutukapovich2018]. De la Harpe scrive della crescita e del gruppo di Grigorchuk in [@delaharpe2000, Capitoli VI-VIII], e Mann ha un libro solo sulla crescita [@mann2011].

Mathlib contiene il lemma di Fekete come `Subadditive.tendsto_lim` e i gruppi virtualmente nilpotenti come `Group.IsVirtuallyNilpotent` [@mathlib2026]. Non abbiamo trovato lì una dimostrazione del teorema di Gromov.
