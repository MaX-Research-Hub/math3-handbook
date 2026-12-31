---
title: Note
source: content/G6-riemann-surfaces/02-branched-coverings/notes.md
source_hash: "b68b71e5"
translator: agent
reviewed_by: ""
---

## Storia

L'articolo di Riemann del 1857 sulle funzioni abeliane [@riemann1857] raffigurava una funzione algebrica come una superficie distesa sul piano, con fogli uniti lungo tagli nei punti di ramificazione. Contò il genere di una superficie di questo tipo a partire dalla sua ramificazione, il conteggio che la Sezione 2.4 dimostra. Puiseux aveva studiato i rami di una funzione algebrica vicino a un punto critico nel 1850 [@puiseux1850], con le serie di potenze con esponenti frazionari dell'@eq:brc-puiseux e i cicli delle radici attorno a ogni punto.

Hurwitz rese preciso il conteggio nel 1891 [@hurwitz1891a]. Descrisse una superficie sulla sfera con punti di diramazione dati mediante le permutazioni dei suoi fogli attorno a essi, e contò le superfici di ogni tipo. Questa è la forma del teorema di esistenza enunciato dopo il @thm:brc-existence. Nel 1893 dimostrò che una superficie di genere $g \ge 2$ ha al più $84 (g - 1)$ automorfismi [@hurwitz1893]. Klein aveva trovato la quartica della Sezione 2.7 e le sue $168$ simmetrie nel 1879 [@klein1879], in uno studio sulla trasformazione delle funzioni ellittiche di ordine $7$. Fricke trovò una seconda superficie che raggiunge questo massimo, di genere $7$ con $504$ automorfismi [@fricke1899]. Macbeath dimostrò nel 1961 che il massimo è raggiunto per infiniti generi [@macbeath1961], e studiò la superficie di genere $7$ nel 1965 [@macbeath1965]. I saggi nel volume di Levy sulla quartica di Klein [@levy1999] ne raccontano la storia, ed Elkies [@elkies1999] ne tratta l'aritmetica.

## Dove porta

Il Capitolo 3 introduce le forme differenziali su una superficie e usa la formula di Riemann-Hurwitz per dimostrare che gli zeri meno i poli di un differenziale meromorfo sono $2g - 2$. Il Capitolo 8 dimostra che ogni superficie di Riemann compatta è la superficie di una funzione algebrica, il che completa il teorema di esistenza della Sezione 2.6. Il Capitolo 10 ricopre la quartica di Klein con ettagoni, e il suo gruppo di $168$ automorfismi riappare come quoziente del gruppo triangolare $(2, 3, 7)$.

In Mathlib [@mathlib2026], un'applicazione di rivestimento è `IsCoveringMap`. L'esponenziale $\mathbb{C} \to \mathbb{C} \setminus \{ 0 \}$ è un'applicazione di rivestimento per `Complex.isCoveringMap_exp`. Il sollevamento di cammini è `IsCoveringMap.liftPath`, e l'azione delle classi di cammino su una fibra, la monodromia della @def:brc-monodromy, è `IsCoveringMap.monodromy`. I rivestimenti ramificati, il loro grado e la formula di Riemann-Hurwitz non sono ancora in Mathlib.

## Altri libri

Ahlfors [@ahlfors1979, Capitolo 8] costruisce la superficie di una funzione algebrica a partire dai germi e dal prolungamento analitico, come nelle Sezioni 2.5 e 2.8. Hatcher [@hatcher2002, Sezione 1.3] dimostra la classificazione dei rivestimenti usata nella Sezione 2.6.
