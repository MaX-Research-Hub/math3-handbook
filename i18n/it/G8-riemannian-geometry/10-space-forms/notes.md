---
title: Note
source: content/G8-riemannian-geometry/10-space-forms/notes.md
source_hash: "1022e373"
translator: agent
reviewed_by: ""
---

## Storia

Clifford trovò una superficie chiusa con $K = 0$ nello spazio ellittico $S^3/\{\pm 1\}$. Il toro della @fig:scc-clifford è di questo tipo. Killing riferisce che Clifford la descrisse in una conferenza non pubblicata e che Klein sviluppò l'idea [@killing1891]. Hopf scrive che Klein propose il problema di trovare tutti i tipi di varietà chiuse a curvatura costante [@hopf1926b]. Killing lo trattò in $n$ dimensioni, anche per varietà non chiuse, e lo ridusse a gruppi di moti senza punti fissi. Propose il nome «forme spaziali di Clifford-Klein». Hopf dimostrò il risultato con il rivestimento universale e diede infinite forme spaziali sferiche con gruppi non ciclici.

Threlfall e Seifert studiarono i gruppi finiti su $S^3$ e le loro celle [@seifertthrelfall1931]. Poincaré aveva trovato una varietà con l'omologia di $S^3$ e un gruppo non banale [@poincare1904]. Weber e Seifert mostrarono che si tratta del dodecaedro sferico con le facce incollate. Trovarono quella iperbolica nello stesso articolo e dimostrarono che la condizione sugli spigoli basta [@weberseifert1933].

Hilbert chiese nel 1900 se esistono solo un numero finito di gruppi di moti di $\mathbb{R}^n$ con una cella compatta. Bieberbach dimostrò il @thm:scc-bieberbach [@bieberbach1911] e la finitezza [@bieberbach1912]. Scrive nel secondo articolo che Frobenius aveva semplificato le sue dimostrazioni. Il @lem:scc-frobenius porta il nome di Frobenius per questo motivo. La dimostrazione nella Sezione 10.6 è stata riorganizzata per questo libro. Buser diede una dimostrazione geometrica [@buser1985]. Hantzsche e Wendt trovarono tutte le varietà piatte compatte di dimensione $3$ [@hantzschewendt1935]. Conway e Rossetti descrivono le dieci con immagini e nomi e chiamano la varietà della @prop:scc-hantzsche-wendt il didicosmo [@conwayrossetti2003].

## Dove porta

Il Capitolo 11 ritorna alle sfere e agli spazi iperbolici come spazi simmetrici, e allo spazio lenticolare come quoziente di uno spazio simmetrico. I gruppi del piano con quoziente compatto sono i $17$ gruppi della carta da parati di G2. G31 studia i gruppi discreti di $\mathbb{H}^3$ e G18 dimostra che le varietà iperboliche chiuse di dimensione $n \ge 3$ sono determinate dai loro gruppi.

## Altri libri

[@docarmo1992, Capitolo 8] dimostra il teorema di Killing e Hopf con il teorema di Cartan e tratta le isometrie di $\mathbb{H}^n$. Si trova anche in [@lee2018, Capitolo 12] e in [@petersen2016, Capitolo 5]. [@wolf2011] è il testo standard sull'argomento, con la classificazione di tutte le forme spaziali sferiche. [@ratcliffe2019] costruisce varietà iperboliche incollando poliedri, anche poliedri non compatti, e dimostra i tre teoremi di Bieberbach.

Mathlib ha i rivestimenti, i gruppi ortogonali e il gruppo $SL(2, \mathbb{Z})$ con il suo dominio fondamentale nel semipiano superiore. Non contiene ancora le forme spaziali né i teoremi di Bieberbach [@mathlib2026].
