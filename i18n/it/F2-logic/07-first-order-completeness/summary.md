---
title: Riepilogo
source: content/F2-logic/07-first-order-completeness/summary.md
source_hash: "53e5b144"
translator: agent
reviewed_by: ""
---

- Il teorema di completezza di Gödel afferma che $T \models \varphi$ implica $T \vdash \varphi$ (@thm:henk-completeness). È equivalente al teorema di esistenza del modello: ogni teoria coerente ha un modello (@thm:henk-model-existence). Con la correttezza, $\vdash$ e $\models$ sono la stessa relazione (@cor:henk-strong-completeness).
- La dimostrazione ha quattro passi (@fig:henk-plan): testimoni, teoria coerente massimale, modello dei termini e lemma di verità.
- A ogni enunciato $\exists x \, \varphi$ si associa una nuova costante $c$ e l'assioma del testimone $\exists x \, \varphi \to \varphi[c/x]$, in stadi $\mathcal{L} \subseteq \mathcal{L}_1 \subseteq \mathcal{L}_2 \subseteq \cdots$ (@def:henk-witness). Una nuova costante si comporta come una variabile (@lem:henk-new-constant). Gli assiomi dei testimoni mantengono quindi coerente la teoria e non dimostrano nuovi enunciati di $\mathcal{L}$ (@thm:henk-witness-conservative).
- Il lemma di Lindenbaum del Capitolo 4, applicato a un elenco degli enunciati di $\mathcal{L}^{+}$, fornisce una teoria di Henkin coerente massimale $T^{*}$ (@thm:henk-lindenbaum). Contiene $\exists x \, \varphi$ esattamente quando contiene qualche istanza $\varphi[t/x]$ (@prop:henk-maximal-properties).
- Il modello dei termini ha come elementi i termini chiusi modulo l'uguaglianza dimostrabile (@def:henk-term-model). Le regole per l'uguaglianza lo rendono ben definito, e un enunciato atomico è vero nel modello esattamente quando la teoria lo deriva (@prop:henk-well-defined).
- Il lemma di verità afferma che il modello dei termini di $T^{*}$ soddisfa esattamente gli enunciati di $T^{*}$ (@thm:henk-truth-lemma). Si dimostra per induzione sul numero di connettivi e quantificatori, usando i testimoni nel caso di $\exists$.
- Una teoria coerente in un linguaggio numerabile ha un modello numerabile (@cor:henk-countable-model). Con il lemma di Zorn il teorema vale per linguaggi di qualsiasi cardinalità (@prop:henk-any-language).
- La chiusura per congruenza calcola quali equazioni chiuse deriva un insieme finito di equazioni chiuse, usando *union-find* (@alg:henk-congruence-closure, @prop:henk-closure-correct).
- Un programma può elencare gli enunciati validi (@prop:henk-listable), ma nessun programma decide la validità (@thm:henk-church). La completezza riguarda la logica. L'incompletezza del Capitolo 11 riguarda le teorie.
