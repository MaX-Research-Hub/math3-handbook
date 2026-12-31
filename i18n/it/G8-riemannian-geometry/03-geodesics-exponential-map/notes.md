---
title: Note
source: content/G8-riemannian-geometry/03-geodesics-exponential-map/notes.md
source_hash: "ff047840"
translator: agent
reviewed_by: ""
---

## Storia

Giovanni Bernoulli chiese la linea più breve tra due punti di una superficie e il giovane Eulero rispose con un'equazione differenziale. Il vecchio nome di una geodetica è «linea più breve», e Gauss lo usò nel 1828. Nell'Articolo 15 della sua memoria dimostra che gli estremi delle linee più brevi di uguale lunghezza da un punto formano una curva normale a tutte queste linee [@gauss1827]. Questo è il @thm:rgeo-gauss-lemma per una superficie. Gauss ne dà due dimostrazioni. La prima è un calcolo come il nostro, e la seconda non richiede alcun calcolo: confronta le lunghezze di due cammini tra linee più brevi con un angolo infinitesimo all'inizio.

Jacobi tenne lezioni di dinamica a Königsberg, e Clebsch le editò dopo la sua morte [@jacobi1866]. La Lezione 6 dice che un arco di circonferenza massima più lungo di $180^\circ$ non è più una linea più breve. Su altre superfici determina il limite con l'inviluppo delle linee più brevi da un punto. La Lezione 28 tratta un punto che si muove su un ellissoide a tre assi senza alcuna forza. Jacobi ne determina il cammino con due integrali, ognuno in una sola variabile. Scrive che fino ad allora il problema era creduto irrisolvibile (@exr:rgeo-ellipsoid-jacobi).

Whitehead dimostrò nel 1932 che ogni punto ha intorni convessi piccoli [@whitehead1932]. Lavorò con i cammini di una connessione, quindi il suo teorema non richiede una metrica.

## Dove porta

Il Capitolo 5 deriva famiglie di geodetiche e con esse l'applicazione esponenziale lontano da $0$. Il Capitolo 6 si chiede quando le geodetiche esistono per tutti i tempi e quando esiste una linea più breve. Il Capitolo 7 esamina la seconda derivata dell'energia e il punto in cui una geodetica smette di essere la più breve. Il Capitolo 11 parte dalle isometrie dell'@exr:rgeo-point-symmetry. I ricoprimenti buoni della Sezione 3.6 mettono in relazione le forme differenziali di una varietà con la sua topologia, come mostrano G4 e [@bott1982].

## Altri libri

[@lee2018, Capitoli 5 e 6] segue lo stesso ordine: prima l'applicazione esponenziale, poi la distanza. [@docarmo1992, Capitolo 3] è breve e include gli intorni convessi. [@milnor1963] tratta le geodetiche come punti critici dell'energia su uno spazio di cammini. [@petersen2016, Capitolo 5] tratta le geodetiche insieme alla distanza.

Mathlib contiene l'esistenza e l'unicità delle curve integrali su varietà, come `exists_isMIntegralCurveAt_of_contMDiffAt` e `isMIntegralCurveOn_Ioo_eqOn_of_contMDiff` [@mathlib2026]. Questo è lo strumento principale per il @thm:rgeo-geodesic-flow. Contiene anche la lunghezza di un cammino in una metrica riemanniana. Non contiene ancora geodetiche né l'applicazione esponenziale di una metrica.
