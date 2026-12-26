---
title: Riepilogo
source: content/N5-complex-analysis/07-argument-principle/summary.md
source_hash: "73ae60a9"
translator: agent
reviewed_by: ""
---

- La derivata logaritmica $f'/f$ trasforma i prodotti in somme (@def:argp-log-derivative, @eq:argp-log-rules). In uno zero di ordine $m$ ha residuo $m$, e in un polo di ordine $m$ il residuo è $-m$ (@prop:argp-log-derivative-residues).
- Principio dell'argomento: se $\gamma$ percorre una volta $D$, e $f$ è meromorfa senza zeri né poli su $\gamma^*$, allora $\frac{1}{2\pi i} \oint_\gamma f'/f \, dz$ è il numero degli zeri meno il numero dei poli in $D$. È l'indice di $f \circ \gamma$ rispetto a $0$ (@thm:argp-argument-principle, @eq:argp-winding).
- Teorema di Rouché: se $|f - g| < |f|$ sulla curva, allora $f$ e $g$ hanno lo stesso numero di zeri all'interno (@thm:argp-rouche). Conta gli zeri in dischi e in corone circolari, e mostra che le radici dipendono continuamente dai coefficienti (@cor:argp-roots-continuous).
- Vicino a uno zero di ordine $m$ di $f - f(a)$, $f = f(a) + \varphi^m$ con $\varphi'(a) \ne 0$ (@thm:argp-local-form). Una funzione olomorfa non costante su una regione è un'applicazione aperta (@thm:argp-open-mapping). Una funzione univalente soddisfa $f' \ne 0$ e ammette inversa olomorfa (@def:argp-univalent, @prop:argp-univalent-derivative, @thm:argp-inverse).
- Teorema di Hurwitz: se $f_n \to f \not\equiv 0$ localmente uniformemente, gli zeri di $f_n$ tendono a quelli di $f$ (@thm:argp-hurwitz). I limiti di funzioni univalenti sono univalenti o costanti (@cor:argp-univalent-limits).
- Gli integrali di $z^p f'/f$ sono le somme di potenze degli zeri, e le identità di Newton forniscono il polinomio con tali zeri (@thm:argp-power-sums, @eq:argp-newton, @alg:argp-power-sums). Piccole variazioni dell'argomento si sommano e danno il conteggio degli zeri in un poligono (@alg:argp-count).
- Un polinomio reale è stabile quando i suoi zeri stanno nel semipiano sinistro. La variazione dell'argomento di $p(iy)$ è $\pi (L - R)$ (@prop:argp-imaginary-axis). I criteri di Routh e Hurwitz e di Nyquist decidono la stabilità (@thm:argp-routh-hurwitz, @thm:argp-nyquist).
