---
title: Note
source: content/N5-complex-analysis/03-cauchy-theorem/notes.md
source_hash: "ac40c7d7"
translator: agent
reviewed_by: ""
---

## Storia

Augustin-Louis Cauchy definì l'integrale di una funzione di variabile complessa tra due limiti complessi in una memoria stampata nel 1825. Dimostrò che il valore non cambia quando si sposta il cammino, purché la funzione rimanga finita e continua tra i due cammini [@cauchy1825]. In una nota del 1846 enunciò il teorema per una curva chiusa e lo dimostrò a partire dalla formula del teorema di Green, che enunciò senza dimostrazione [@cauchy1846]. Quella è la dimostrazione della @prop:cint-green, e richiede una derivata continua.

Édouard Goursat eliminò questa condizione. Nel 1900 dimostrò il teorema per una funzione con derivata complessa in ogni punto, senza alcuna condizione sulla derivata, dividendo la regione in quadrati piccoli [@goursat1900]. Alfred Pringsheim mostrò nel volume successivo che la suddivisione è più semplice per i triangoli [@pringsheim1901], e la sua forma, con triangoli incapsulati, è la dimostrazione del @thm:cint-goursat nella maggior parte dei libri.

La forma generale del @thm:cint-general ha molte dimostrazioni. John Dixon fornì nel 1971 una dimostrazione di una pagina che usa solo la formula integrale per i dischi e il teorema di Liouville [@dixon1971], e il Capitolo 4 la segue.

## Dove porta

Il Capitolo 4 usa il teorema di Cauchy sui dischi per dimostrare la formula integrale di Cauchy, e da essa la dimostrazione del @thm:cint-general. Il Capitolo 5 sviluppa una funzione olomorfa su una corona circolare in una serie di Laurent. Il Capitolo 6 calcola integrali reali con il teorema dei residui, la stima con la lunghezza e le curve a buco di serratura. Il principio dell'argomento del Capitolo 7 è l'indice della curva immagine $f \circ \gamma$ rispetto a $0$. Il Capitolo 10 dimostra il teorema di rappresentazione conforme di Riemann per regioni semplicemente connesse.

## Altri libri

[@ahlfors1979, Capitolo 4] dimostra il teorema di Goursat per i rettangoli ed enuncia il teorema di Cauchy per cicli con la condizione sugli indici, come nel @thm:cint-general. [@steinshakarchi2003, Capitolo 2] dimostra il teorema di Goursat per i triangoli, poi il teorema di Cauchy sui dischi e su regioni delimitate da curve semplici, con omotopia e semplice connessità nel Capitolo 3. [@needham2023, Capitoli 7-9] spiega l'integrale, l'indice e la deformazione delle curve con molte figure. [@trefethen2014] analizza la convergenza geometrica del metodo dei trapezi dell'@alg:cint-trapezoid per funzioni integrande periodiche. In Mathlib l'integrale lungo una circonferenza è `circleIntegral`, e gli integrali lungo cammini sono `curveIntegral`. La @prop:cint-circle-powers è `circleIntegral.integral_sub_zpow_of_ne`. Il teorema di Goursat per i rettangoli è `Complex.integral_boundary_rect_eq_zero_of_differentiableOn`, e le primitive sui dischi derivano da `DifferentiableOn.isExactOn_ball` [@mathlib2026].
