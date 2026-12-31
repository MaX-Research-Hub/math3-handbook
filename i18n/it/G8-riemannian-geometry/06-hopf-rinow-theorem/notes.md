---
title: Note
source: content/G8-riemannian-geometry/06-hopf-rinow-theorem/notes.md
source_hash: "56a57c5c"
translator: agent
reviewed_by: ""
---

## Storia

Hopf e Rinow dimostrarono il loro teorema nel 1931 per le superfici [@hopfrinow1931]. Cohn-Vossen lo estese a spazi metrici più generali nell'articolo [@cohnvossen1936]. Le note di Bishop [@bishop2013, Sezione 8] fanno risalire all'articolo di de Rham la breve dimostrazione con le geodetiche da un punto [@derham1952]. Myers e Steenrod studiarono il gruppo di tutte le applicazioni che conservano le distanze [@myerssteenrod1939]. Nomizu e Ozeki resero ogni metrica completa con un fattore [@nomizuozeki1961]. Il teorema sulle isometrie locali porta anche il nome di Ambrose [@ambrose1956].

## Dove porta

Il Capitolo 7 mostra che una varietà completa con una minorazione positiva per $\operatorname{Ric}$ è compatta. Il Capitolo 8 usa il @thm:hori-covering per mostrare che $\exp_p$ è un rivestimento quando $K \le 0$. Usa inoltre le geodetiche dell'@exr:hori-deck come assi di isometrie. Il Capitolo 10 determina le varietà complete a curvatura costante. I Capitoli 8 e 9 usano semirette. G17 studia gli spazi di lunghezza che non sono varietà.

## Altri libri

[@lee2018, Capitolo 6] e [@docarmo1992, Capitolo 7] dimostrano il teorema di Hopf-Rinow in modo simile alla Sezione 6.3. [@petersen2016] tratta la completezza nella Sezione 5.7 e le semirette nella Sezione 7.3. Per gli spazi di lunghezza vedi [@bridsonhaefliger1999, Capitolo I.3].

Mathlib ha la classe `ProperSpace` per gli spazi metrici con palle chiuse compatte, e i sollevamenti come `IsCoveringMap`. Con `IsRiemannianManifold` può affermare che una distanza deriva da una metrica. Non contiene ancora il teorema di Hopf-Rinow [@mathlib2026].
