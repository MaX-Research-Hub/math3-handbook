---
title: Riepilogo
source: content/F5-computability/08-computably-enumerable/summary.md
source_hash: "79001744"
translator: agent
reviewed_by: ""
---

- Un insieme è ricorsivamente enumerabile quando è il dominio $W_e$ di una funzione calcolabile parziale. Equivalentemente, è l'immagine di una tale funzione, oppure è vuoto o è l'immagine di una funzione totale, oppure è la proiezione di una relazione decidibile (@def:cenum-ce, @thm:cenum-equivalent-forms, @fig:cenum-forms). Gli insiemi r.e. sono chiusi per unione, intersezione, controimmagini e proiezione (@prop:cenum-union, @prop:cenum-projection).
- Un insieme è decidibile esattamente quando esso e il suo complementare sono r.e.; per decidere si attende che il numero compaia in uno dei due elenchi (@thm:cenum-complement, @alg:cenum-decide, @fig:cenum-two-listers). $K$ e $K_0$ sono r.e. e non decidibili, quindi i loro complementari non sono r.e. (@prop:cenum-k-ce).
- Le conseguenze di una teoria con assiomi r.e. formano un insieme r.e., e una teoria completa di questo tipo è decidibile (@thm:cenum-theories, @prop:cenum-complete-decidable, @fig:cenum-theory).
- Teorema di Rice-Shapiro: una funzione appartiene a una classe r.e. esattamente quando una sua parte finita vi appartiene. Quindi $\mathrm{Tot}$, $\overline{\mathrm{Tot}}$, $E$ e $\mathrm{Fin}$ non sono r.e. (@thm:cenum-rice-shapiro, @prop:cenum-tot, @fig:cenum-rice-shapiro, @fig:cenum-landscape).
- Teorema di ricorsione di Kleene: ogni funzione calcolabile totale $f$ ammette un $e$ tale che $\varphi_{f(e)} = \varphi_e$, anzi infiniti; vale anche una versione con parametri. Dà una nuova dimostrazione del teorema di Rice (@thm:cenum-recursion, @prop:cenum-parameters, @fig:cenum-recursion).
- Un certo programma restituisce il proprio numero, e un programma Go stampa il proprio testo tramite un modello con un buco. Il lemma diagonale di F2 è la stessa costruzione (@prop:cenum-quine, @fig:cenum-quine).
- $\{ e : \varphi_e(e) = 0 \}$ e $\{ e : \varphi_e(e) = 1 \}$ sono r.e., disgiunti e ricorsivamente inseparabili (@def:cenum-inseparable, @thm:cenum-inseparable, @fig:cenum-inseparable).

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\overline{A}$ | il complementare $\mathbb{N} \setminus A$ | @sec:cenum-complement |
| $\theta \subseteq \psi$ | $\psi$ estende la funzione finita $\theta$ | @sec:cenum-rice-shapiro |
| $E$ | gli indici della funzione vuota | @sec:cenum-rice-shapiro |
| $\mathrm{Fin}$ | gli indici con dominio finito | @sec:cenum-rice-shapiro |
