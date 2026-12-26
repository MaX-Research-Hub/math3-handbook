---
title: Note
source: content/N7-functional-analysis/03-bounded-operators/notes.md
source_hash: "d325138c"
translator: agent
reviewed_by: ""
---

## Storia

Gli operatori limitati nascono dalle equazioni integrali. Ivar Fredholm risolse le equazioni del secondo tipo, $f - T_k f = g$ con un nucleo continuo, come limiti di sistemi lineari finiti nel 1903 [@fredholm1903]. Le comunicazioni di David Hilbert dal 1904 al 1910 iniziarono con le equazioni integrali [@hilbert1904]. La quarta, del 1906, le trasformò in forme in infinite variabili e chiamò limitata una forma quando resta limitata per $\sum x_i^2 \le 1$ [@hilbert1906]. Nel 1911 Issai Schur dimostrò il criterio della @prop:bop-schur e mostrò che $\pi$ è la costante ottimale nella disuguaglianza di Hilbert (@thm:bop-hilbert-inequality) [@schur1911].

I primi duali furono trovati nel 1907. Frigyes Riesz e Maurice Fréchet dimostrarono, indipendentemente, che ogni funzionale lineare limitato su $L^2$ è un prodotto scalare [@riesz1907; @frechet1907]. Riesz descrisse il duale di $C[a, b]$ con integrali di Stieltjes nel 1909 [@riesz1909], e il duale di $L^p$ con $L^q$ nel 1910 [@riesz1910]. Nel suo articolo del 1918 sulle equazioni $x - K x = y$ lavorò nello spazio normato $C[a, b]$ con la norma operatore e avviò la teoria degli operatori compatti [@riesz1918].

Il libro di Stefan Banach del 1932 [@banach1932] introdusse lo spazio degli operatori limitati tra spazi di Banach e chiamò spazio coniugato il duale di uno spazio. Vi elencò i funzionali limitati sugli spazi di successioni e di funzioni, come in questo capitolo, e usò i duali per confrontare spazi.

## Dove porta

Il Capitolo 4 dimostra che ogni spazio normato ha molti funzionali limitati, con il teorema di Hahn-Banach. Costruisce un funzionale su $\ell^\infty$ che non è della forma $\varphi_b$, e la Sezione 4.7 lo trasforma in un limite di Banach. Il Capitolo 5 dimostra il teorema dell'inverso limitato nella Sezione 5.4 e con esso il viceversa del @thm:bop-closed-range. Il Capitolo 6 determina i duali degli spazi $L^p$, e il Capitolo 7 studia la topologia debole\* su un duale, con il teorema di Alaoglu nella Sezione 7.5. Il Capitolo 8 definisce l'aggiunto e lo spettro di un operatore, e la Sezione 8.5 dimostra la formula per il raggio spettrale. I Capitoli 9 e 10 studiano gli operatori compatti come $V$ e $K$, e diagonalizzano $K$ e $V^* V$.

## Altri libri

[@folland1999, Sezione 5.1] definisce gli operatori limitati e gli spazi duali, e [@folland1999, Sezione 7.3] trova il duale di $C_0(X)$. [@brezis2011, Capitolo 4] trova i duali degli spazi $L^p$, e gli spazi $\ell^p$ sono il caso della misura di conteggio.

In Mathlib [@mathlib2026], un operatore limitato è un'applicazione lineare continua `E →L[𝕜] F`, con la norma `ContinuousLinearMap.opNorm` e la stima `le_opNorm`. Il duale di uno spazio normato è `StrongDual 𝕜 E`. Il teorema `SeparatingDual.completeSpace_continuousLinearMap_iff` è il @thm:bop-complete. `Units.isOpen` dice che gli elementi invertibili di un anello normato completo formano un insieme aperto, e `NormedRing.inverse_one_sub` è la serie di Neumann. Un isomorfismo isometrico è un `LinearIsometryEquiv`. L'accoppiamento di $\ell^q$ con $\ell^p$ è un caso particolare di `lp.dualPairing`, con la stima `lp.norm_dualPairing`. Il fatto che questa applicazione sia suriettiva sul duale, come nel @thm:bop-dual-ellp, non c'è ancora in Mathlib.
