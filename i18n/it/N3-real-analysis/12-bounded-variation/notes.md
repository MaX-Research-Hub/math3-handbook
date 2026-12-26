---
title: Note
source: content/N3-real-analysis/12-bounded-variation/notes.md
source_hash: "88abdd20"
translator: agent
reviewed_by: ""
---

## Storia

Camille Jordan introdusse le funzioni a variazione limitata in una nota del 1881 sulle serie di Fourier [@jordan1881]. Dirichlet aveva dimostrato che la serie di Fourier di una funzione monotona a tratti converge. Jordan mostrò che una funzione con oscillazione limitata nel senso della @def:bv-variation è la differenza di due funzioni crescenti, cioè il @thm:bv-jordan, e così la dimostrazione di Dirichlet si estende a questa funzione. La stessa nozione misura la lunghezza delle curve nel piano.

Georg Cantor descrisse la funzione che è costante su ogni terzo medio nel 1884, in una lettera sugli insiemi perfetti apparsa su Acta Mathematica [@cantor1884]. La usò contro una proposta di estensione del teorema fondamentale del calcolo: una funzione crescente continua può avere derivata $0$ fuori da un insieme di lunghezza totale $0$ senza essere costante.

Thomas Joannes Stieltjes introdusse il suo integrale in una lunga memoria sulle frazioni continue, apparsa nel 1894 e nel 1895 [@stieltjes1894]. Studiò le frazioni continue le cui ridotte tendono a un integrale di $1/(z + u)$ rispetto a una distribuzione di massa sulla semiretta. Scrisse questo integrale come limite di somme $\sum f(t_i)(\alpha(x_i) - \alpha(x_{i-1}))$, dove $\alpha(x)$ è la massa in $[0, x]$. La stessa memoria risolve il problema dei momenti: quali successioni $c_k$ sono i momenti $\int u^k \, d\alpha$ di una distribuzione di massa? Stieltjes morì alla fine del 1894, prima che apparisse la seconda parte.

Frigyes Riesz dimostrò in una nota del 1909 che ogni funzionale lineare continuo su $C[a, b]$ è un integrale di Stieltjes rispetto a una funzione a variazione limitata, il @thm:bv-riesz [@riesz1909]. Jeremy Gray ricostruisce il lavoro che portò al teorema e alle sue forme successive per le misure [@gray1984]. Laurence Chisholm Young mostrò nel 1936 che l'integrale esiste per alcune coppie di funzioni senza variazione limitata, con una condizione sulla loro oscillazione come quella dell'@exr:bv-young [@young1936].

## Dove porta

N6 trasforma una funzione crescente $\alpha$ in una misura, la misura di Lebesgue-Stieltjes che assegna all'intervallo $(x, y]$ la massa $\alpha(y) - \alpha(x)$. Lì l'integrale rispetto ad $\alpha$ si applica a tutte le funzioni misurabili, e il teorema di Lebesgue mostra che una funzione a variazione limitata ha derivata quasi ovunque. La funzione di Cantor è l'esempio standard di una funzione la cui derivata è $0$ quasi ovunque. N7 enuncia il teorema di rappresentazione di Riesz per spazi compatti nel linguaggio delle misure, e identifica lo spazio duale di $C(K)$. In probabilità, P1 descrive ogni variabile casuale mediante la sua funzione di distribuzione, e la media dell'@eq:bv-mean è il suo valore atteso. I volumi sull'analisi di Fourier dimostrano il teorema di Dirichlet e Jordan sulla convergenza delle serie di Fourier di funzioni a variazione limitata. L'integrale di Young è l'inizio della teoria dei percorsi irregolari per i processi stocastici.

## Altri libri

[@rudin1976, Capitolo 6] definisce l'integrale di Riemann-Stieltjes con somme superiori e inferiori e con i raffinamenti, per integratori crescenti, e dimostra l'esistenza per funzioni integrande continue, il cambio di variabile e il legame con gli integratori a gradini e regolari. Tratta la variazione limitata per le curve. [@apostol1974, Capitolo 7] lavora con i raffinamenti e dimostra l'integrazione per parti, la formula di sommazione di Eulero, il secondo teorema del valor medio e il ruolo delle discontinuità comuni, in modo vicino a questo capitolo. Il suo Capitolo 6 tratta le funzioni a variazione limitata e le curve rettificabili. In Mathlib, la variazione di una funzione su un insieme è `eVariationOn`, una funzione a variazione limitata soddisfa `BoundedVariationOn`, e la funzione variazione è `variationOnFromTo`. L'additività della @prop:bv-additive è `eVariationOn.Icc_add_Icc`. Il @thm:bv-jordan è `LocallyBoundedVariationOn.exists_monotoneOn_sub_monotoneOn`. Le funzioni monotone e lipschitziane hanno variazione limitata per `MonotoneOn.locallyBoundedVariationOn` e `LipschitzOnWith.locallyBoundedVariationOn`, e `LocallyBoundedVariationOn.ae_differentiableWithinAt` è il teorema di Lebesgue citato sopra. L'insieme di Cantor è `cantorSet`. Mathlib non ha l'integrale di Riemann-Stieltjes: usa `StieltjesFunction`, una funzione crescente e continua a destra, e la sua misura, con `StieltjesFunction.measure_Ioc` per la massa di $(x, y]$ [@mathlib2026].
