---
title: Note
source: content/A9-lie-algebras/06-root-space-decomposition/notes.md
source_hash: "9871183f"
translator: agent
reviewed_by: ""
---

## Storia

Killing trovò le radici in una serie di articoli iniziata nel 1888 [@killing1888]. Per un elemento $x$ di un'algebra di Lie studiò l'equazione caratteristica $\det(t - \operatorname{ad} x) = 0$, le cui radici sono funzioni di $x$. Da qui deriva il nome «radice». Prese un $x$ per cui $0$ ha la molteplicità minima. Le stringhe di radici e i numeri interi della Sezione 6.7 si trovano nel secondo articolo [@killing1888b], così come l'algebra $G_2$. Diverse sue dimostrazioni avevano lacune. Cartan fornì dimostrazioni complete nella sua tesi del 1894 [@cartan1894], e la sottoalgebra $H$ porta ora il suo nome. Hawkins racconta questa storia in [@hawkins2000]. Il teorema di coniugio (@thm:rtsp-conjugacy) è dovuto a Chevalley.

## Dove porta questo capitolo

Il Capitolo 7 prende le proprietà del @thm:rtsp-euclidean come definizione di sistema di radici e studia questi insiemi di vettori senza un'algebra di Lie. Il Capitolo 8 studia il gruppo generato dalle riflessioni. Il Capitolo 9 classifica i sistemi di radici e ritorna da essi alle algebre. Il Capitolo 10 racchiude tutti i commutatori di un'algebra in un'unica algebra associativa, e i Capitoli 11 e 12 studiano i pesi di tutti i moduli.

In Mathlib [@mathlib2026] una sottoalgebra di Cartan è `LieSubalgebra.IsCartanSubalgebra` e uno spazio della radice è `LieAlgebra.rootSpace`. Per algebre con forma di Killing non degenere, il @thm:rtsp-dim-one è `LieAlgebra.IsKilling.finrank_rootSpace_eq_one` e `LieAlgebra.IsKilling.rootSystem` fornisce le radici come sistema di radici. Il teorema di coniugio non è ancora in Mathlib.

## Altri libri

[@humphreys1972, Sezione 8] segue lo stesso percorso dalle sottoalgebre torali massimali allo spazio euclideo, e le sue Sezioni 15 e 16 trattano le sottoalgebre di Cartan in generale. [@erdmannwildon2006, Capitolo 10] procede lentamente, con molti esempi. [@fultonharris1991, Parte III] calcola le radici e i moduli di ogni serie classica in lezioni a sé stanti.
