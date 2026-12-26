---
title: Note
source: content/N10-dynamical-systems/09-horseshoe/notes.md
source_hash: "e0a0283c"
translator: agent
reviewed_by: ""
---

## Storia

Cartwright e Littlewood studiarono l'equazione di van der Pol con un parametro grande e una forzata periodica. Scoprirono che per certi valori dei parametri ha soluzioni periodiche di due periodi molto diversi affiancate [@cartwright1945]. Levinson semplificò la loro equazione in una lineare a tratti e trovò infinite soluzioni periodiche, codificate da successioni di simboli [@levinson1949]. Il ferro di cavallo di Smale nacque dalla lettura dell'articolo di Levinson.

L'articolo di Smale del 1965 [@smale1965] dimostrò che un diffeomorfismo con un punto omoclinico trasversale ha un'iterata coniugata a uno shift su un insieme di Cantor, e quindi infiniti punti periodici. Poincaré aveva visto l'intreccio di un'orbita omoclinica trasversale nel problema dei tre corpi [@poincare1890], e Birkhoff aveva trovato orbite periodiche che si accumulano su un punto di questo tipo. La rassegna di Smale del 1967 [@smale1967] espose il programma dei sistemi iperbolici: l'Assioma A, la decomposizione spettrale e la congettura di stabilità strutturale. La memoria di Anosov dello stesso anno [@anosov1967] dimostrò che i diffeomorfismi che oggi portano il suo nome, e i flussi geodetici delle varietà a curvatura negativa, sono strutturalmente stabili.

Hénon propose la sua applicazione nel 1976 come modello semplice dell'applicazione di Poincaré delle equazioni di Lorenz [@henon1976], e ne trovò l'attrattore per via numerica. Devaney e Nitecki trovarono i parametri per i quali ha un ferro di cavallo [@devaney1979]. Le lezioni di Moser [@moser1973] dimostrarono il teorema di Smale e Birkhoff con una coniugazione con lo shift sulle successioni, e lo usarono nel problema dei tre corpi.

## Dove porta

Il Capitolo 10 misura il caos del ferro di cavallo con la sua entropia topologica $\log 2$, e torna all'attrattore di Hénon e all'attrattore di Lorenz con gli esponenti di Ljapunov. Il Capitolo 11 studia le medie delle funzioni lungo le orbite, e lo shift del Capitolo 8 ne è un esempio. La stabilità strutturale degli insiemi iperbolici, di cui il @thm:hors-persistence è un caso, porta alla teoria dei diffeomorfismi che soddisfano l'Assioma A [@smale1967] e alla congettura di stabilità, dimostrata da Robbin, Robinson e Mañé.

## Altri libri

[@katok1995, Capitolo 6] tratta gli insiemi iperbolici, i campi di coni, le varietà stabili, il lemma lambda e il teorema di Smale e Birkhoff in dimensione qualsiasi. [@katok1995, Capitolo 18] tratta la struttura prodotto locale e la stabilità strutturale degli insiemi iperbolici. [@guckenheimer1983, Capitolo 5] dà il ferro di cavallo e il teorema di Smale e Birkhoff, e [@guckenheimer1983, Capitolo 6] il teorema di Šilnikov e l'esplosione omoclinica delle equazioni di Lorenz, con attenzione alle applicazioni. [@devaney2003, Parte seconda] sviluppa il ferro di cavallo e l'applicazione di Hénon al livello di questo capitolo. [@palis1982, Capitolo 2] dimostra il lemma lambda e il teorema di Hartman-Grobman. [@moser1973] dà la codifica con le successioni e il suo uso nella meccanica celeste.

Mathlib non ha insiemi iperbolici né varietà stabili. Ha però i pezzi che servono agli enunciati di questo capitolo. Mathlib scrive una coniugazione come `Function.Semiconj f ga gb`, cioè $f \circ g_a = g_b \circ f$. I punti periodici e i loro periodi minimi sono `Function.IsPeriodicPt f n x` e `Function.minimalPeriod f x`. `cantorSet` è l'insieme di Cantor $C$ dei terzi centrali. Gli shift sono in `SymbolicDynamics.FullShift`, come nel Capitolo 8. L'@exr:hors-lean verifica l'inversa dell'applicazione di Hénon.
