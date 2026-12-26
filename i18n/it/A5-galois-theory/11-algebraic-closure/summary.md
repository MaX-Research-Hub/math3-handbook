---
title: Riepilogo
source: content/A5-galois-theory/11-algebraic-closure/summary.md
source_hash: "23429cb7"
translator: agent
reviewed_by: ""
---

- Un campo è algebricamente chiuso quando ogni polinomio non costante ha una radice in esso (@def:aclo-closed). Allora ogni polinomio si spezza in fattori lineari, i polinomi irriducibili hanno grado 1 e il campo non ha estensioni algebriche proprie (@thm:aclo-closed-equiv). $\mathbb{C}$ è algebricamente chiuso, mentre $\mathbb{R}$, $\mathbb{Q}$ e $\mathbb{F}_p$ non lo sono.
- Gli elementi di un campo algebricamente chiuso $L$ che sono algebrici su un sottocampo $K$ formano un campo algebricamente chiuso (@prop:aclo-qbar-closed). Per $L = \mathbb{C}$ e $K = \mathbb{Q}$ si ottiene $\overline{\mathbb{Q}}$, il campo dei numeri algebrici.
- Una chiusura algebrica di $K$ è un'estensione algebrica che è algebricamente chiusa (@def:aclo-closure). La costruzione di Artin aggiunge una radice di ogni polinomio in una volta sola tramite un ideale massimale, e ripete il processo (@thm:aclo-existence). Un'immersione di $K$ in un campo algebricamente chiuso si estende a qualsiasi estensione algebrica. Quindi la chiusura algebrica è unica a meno di $K$-isomorfismi, ma l'isomorfismo non è unico (@thm:aclo-uniqueness).
- $\overline{\mathbb{F}}_p$ è l'unione dei campi $\mathbb{F}_{p^{n!}}$ e contiene un sottocampo di ogni ordine $p^n$ (@prop:aclo-fpbar).
- I numeri algebrici sono numerabili, quindi la maggior parte dei numeri reali è trascendente (@prop:aclo-countable). I numeri algebrici reali si possono elencare per passi (@alg:aclo-enumerate) e il procedimento diagonale costruisce un numero fuori dall'elenco.
- Teorema di Liouville: un numero algebrico reale $\alpha$ di grado $d \geq 1$ soddisfa $|\alpha - p/q| \geq c/q^d$ per una costante $c > 0$ (@thm:aclo-liouville). Un numero di Liouville viola ogni limitazione di questo tipo ed è trascendente (@cor:aclo-liouville-transcendental). La costante di Liouville $\sum 10^{-k!}$ ne è un esempio (@ex:aclo-liouville-constant).
- Hermite e Lindemann dimostrarono che $e$ e $\pi$ sono trascendenti, e che $e^\alpha$ lo è per $\alpha$ algebrico $\neq 0$ (@prop:aclo-hermite-lindemann, enunciato senza dimostrazione).
- Gli elementi sono algebricamente indipendenti quando nessun polinomio non nullo si annulla su di essi (@def:aclo-independent). Un insieme indipendente resta tale se si aggiunge un elemento trascendente su $K(S)$ (@lem:aclo-adjoin) e vale il lemma di scambio (@prop:aclo-exchange).
- Una base di trascendenza è un insieme indipendente $B$ tale che $L$ è algebrico su $K(B)$ (@def:aclo-basis). Le basi esistono e tutte hanno la stessa cardinalità, il grado di trascendenza (@thm:aclo-degree-invariant). $\mathbb{Q}(x, y, \sqrt{x^2 + y^2})$ ha grado 2, e il grado di $\mathbb{Q}(e, \pi)$ è 1 oppure 2 (@ex:aclo-trdeg). In caratteristica 0 il grado di $K(f_1, \dots, f_m)$ è il rango della matrice jacobiana (@rem:aclo-jacobian).
- I campi algebricamente chiusi con la stessa caratteristica e lo stesso grado di trascendenza sono isomorfi (@prop:aclo-closed-isomorphic). Quindi $\mathbb{C}$ ha automorfismi con $\sigma(\pi) = e$.
- $L/K$ è puramente trascendente quando $L = K(B)$ con $B$ indipendente (@def:aclo-pure). Per $u = f/g \notin K$ con $f$ e $g$ coprimi, $[K(t) : K(u)] = \max(\deg f, \deg g)$ (@lem:aclo-rational-degree). Teorema di Lüroth: ogni campo $M$ con $K \subsetneq M \subseteq K(t)$ è $K(u)$ per un opportuno $u$ (@thm:aclo-luroth). La circonferenza $x^2 + y^2 = 1$ ha campo delle funzioni $K(t)$ (@prop:aclo-circle).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\overline{K}$ | una chiusura algebrica del campo $K$ | @sec:aclo-closure |
| $\operatorname{trdeg}_K L$ | il grado di trascendenza di $L$ su $K$, la cardinalità di una base di trascendenza | @sec:aclo-bases |
