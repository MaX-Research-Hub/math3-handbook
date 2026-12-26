---
title: Note
source: content/N7-functional-analysis/04-hahn-banach/notes.md
source_hash: "77f6de95"
translator: agent
reviewed_by: ""
---

## Storia

Hans Hahn dimostrò il teorema di estensione con la stessa norma nel 1927, per spazi normati reali [@hahn1927]. Si chiedeva quando un sistema di equazioni lineari $f(x_i) = c_i$ ha una soluzione $f$ con una stima sulla norma, come nell'@exr:hahn-moments-1927. Hahn estese il funzionale un passo alla volta, come nella @prop:hahn-one-step, e usò l'induzione transfinita per arrivare a tutto lo spazio.

Stefan Banach riscoprì il teorema nel 1929 e sostituì la norma con un funzionale sublineare [@banach1929]. È il @thm:hahn-dominated. Il secondo articolo della serie trasse le conseguenze per i duali degli spazi di Banach e per le equazioni lineari [@banach1929b]. Il libro di Banach del 1932 mise il teorema alla base della teoria e costruì i limiti di Banach della Sezione 4.7 [@banach1932]. Banach aveva già usato lo stesso tipo di ragionamento nel 1923, per una misura invariante sulla retta, come nell'@exr:hahn-invariant-mean-1923 [@banach1923].

Stanisław Mazur diede la forma geometrica nel 1933 [@mazur1933]. Separò un insieme convesso con un punto interno da un punto esterno con un iperpiano chiuso, usando il funzionale di Minkowski, come nelle Sezioni 4.5 e 4.6. H. F. Bohnenblust e A. Sobczyk dimostrarono la forma complessa nel 1938, con il passaggio dalla parte reale al funzionale del @thm:hahn-complex [@bohnenblustsobczyk1938].

## Dove porta

Il Capitolo 5 usa i funzionali normanti del @thm:hahn-norming per dimostrare che un insieme debolmente limitato è limitato. Il Capitolo 6 determina i duali degli spazi $L^p$. Dimostra che il duale di $L^\infty[0, 1]$ è più grande di $L^1[0, 1]$, con un funzionale costruito a partire da un limite di Banach, e studia gli spazi riflessivi, in cui l'immersione canonica $J$ è suriettiva. Il Capitolo 7 mostra nella Sezione 7.3 che gli insiemi chiusi e convessi sono debolmente chiusi, per il @cor:hahn-closed-convex. La Sezione 7.7 dimostra il teorema di Krein-Milman con il @thm:hahn-separation-strict.

## Altri libri

[@folland1999, Sezione 5.2] dimostra il teorema di Hahn-Banach nella sua forma analitica, la forma complessa e le conseguenze della Sezione 4.3. [@brezis2011, Capitolo 1] dimostra la forma analitica, le due forme geometriche della Sezione 4.6 con il funzionale di Minkowski di un insieme convesso, e l'immersione nel biduale.

In Mathlib [@mathlib2026], il @thm:hahn-dominated è `exists_extension_of_le_sublinear`, e l'estensione con la stessa norma del @thm:hahn-norming è `exists_extension_norm_eq`. Il funzionale normante è `exists_dual_vector`, come nell'@exr:hahn-lean. Il duale di uno spazio normato è `StrongDual 𝕜 E`. Il funzionale di Minkowski di un insieme è `gauge`. I teoremi di separazione sono `geometric_hahn_banach_open` (@thm:hahn-separation-open), `geometric_hahn_banach_closed_compact` (@thm:hahn-separation-strict) e `geometric_hahn_banach_point_closed` (@cor:hahn-closed-convex). L'immersione canonica nel biduale, con la @prop:hahn-bidual-isometry, è `NormedSpace.inclusionInDoubleDualLi`.
