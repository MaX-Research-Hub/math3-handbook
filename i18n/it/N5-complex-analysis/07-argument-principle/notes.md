---
title: Note
source: content/N5-complex-analysis/07-argument-principle/notes.md
source_hash: "9c6594ed"
translator: agent
reviewed_by: ""
---

## Storia

Cauchy contava le radici di un'equazione all'interno di una curva chiusa negli anni Trenta dell'Ottocento, con il suo calcolo dei residui e il suo calcolo degli indici. Il conteggio tramite l'integrale di $f'/f$ è la stessa idea nella forma del @thm:argp-argument-principle.

Eugène Rouché studiò la stessa questione per la serie di Lagrange, che esprime una radice di $z = a + t \varphi(z)$ come serie di potenze in $t$. Nella sua memoria del 1862 dimostrò che se $|g| < |f|$ su una curva chiusa, allora $f$ e $f + g$ hanno lo stesso numero di zeri al suo interno [@rouche1862]. Ne aveva bisogno per stabilire quale radice dell'equazione la serie fornisce.

Adolf Hurwitz dimostrò il suo teorema nel 1889, in un articolo sugli zeri delle funzioni di Bessel [@hurwitz1889]. Trovò gli zeri delle funzioni di Bessel come limiti degli zeri di polinomi che convergono a esse. Nel 1895 l'ingegnere Aurel Stodola gli chiese quando tutte le radici di un polinomio reale hanno parte reale negativa, una questione nata dal controllo delle turbine. Hurwitz rispose con i determinanti del @thm:argp-routh-hurwitz [@hurwitz1895]. Edward Routh aveva trovato una regola equivalente nel 1877 contando con le successioni di Sturm.

Harry Nyquist lavorava sugli amplificatori con retroazione ai Bell Telephone Laboratories. Nel 1932 diede la regola del @thm:argp-nyquist [@nyquist1932]. La sua convenzione di segno per il circuito è diversa, quindi la sua regola ha il punto $1$ al posto di $-1$. Gábor Szegő dimostrò nel 1924 che gli zeri riscalati delle somme parziali di $e^z$ tendono alla curva dell'@eq:argp-szego [@szego1924]. Delves e Lyness trasformarono le somme di potenze del @thm:argp-power-sums in un programma nel 1967 [@delveslyness1967]. Dividono un disco grande in dischi più piccoli finché ogni parte contiene pochi zeri, come nell'@exr:argp-delves-lyness.

## Dove porta

Il Capitolo 9 usa la @prop:argp-univalent-derivative per dimostrare che le applicazioni univalenti sono conformi in ogni punto. Il Capitolo 10 usa il @cor:argp-univalent-limits per dimostrare che il limite delle applicazioni nella dimostrazione del teorema di rappresentazione conforme di Riemann è univalente. Il Capitolo 11 conta gli zeri delle funzioni intere in dischi grandi con la formula di Jensen, un integrale di $\log |f|$ che è un parente stretto del principio dell'argomento. Il Capitolo 13 applica il @thm:argp-argument-principle a un parallelogramma di periodi e dimostra che una funzione ellittica assume ogni valore tante volte quanti sono i suoi poli.

## Altri libri

[@ahlfors1979, Capitolo 4] dimostra il principio dell'argomento per cicli, il teorema di Rouché e la forma locale del @thm:argp-local-form. [@steinshakarchi2003, Capitolo 3] presenta il principio dell'argomento, il teorema di Rouché e il teorema dell'applicazione aperta con curve semplici.

In Mathlib [@mathlib2026], la derivata logaritmica è `logDeriv`, con `logDeriv_mul` e `logDeriv_comp`. Il teorema dell'applicazione aperta è `AnalyticAt.eventually_constant_or_nhds_le_map_nhds` in un punto e `AnalyticOnNhd.is_constant_or_isOpen` su una regione, come nell'@exr:argp-lean. Il teorema `AnalyticOnNhd.eq_const_of_re_eq_const` afferma che una funzione con parte reale costante su una regione è costante. Il numero di radici di un polinomio è limitato dal suo grado in `Polynomial.card_roots'`. Il principio dell'argomento, il teorema di Rouché e il teorema di Hurwitz non sono ancora in Mathlib.
