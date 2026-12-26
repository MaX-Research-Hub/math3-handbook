---
title: "Collegamento: gli interi algebrici nella teoria dei gruppi"
source: content/A7-commutative-algebra/05-integral-extensions/08-intx-link-a8.md
source_hash: "bc612a2d"
translator: agent
reviewed_by: ""
---

A8 ha bisogno di elementi interi su $\mathbb{Z}$ per dimostrare che il grado di un carattere irriducibile divide l'ordine del gruppo. Li costruisce a mano, solo per numeri complessi. Chi conosce A8 può rileggere il suo Capitolo 7 nel linguaggio di questo capitolo. I capitoli successivi non dipendono da questa sezione.

## Interi algebrici come elementi interi {#sec:intx-link-a8-integers link=A8}

Un [[algebraic-integer|intero algebrico]] (@def:bpq-algebraic-integer) è un numero complesso che è intero su $\mathbb{Z}$, nel senso della @def:intx-integral per $\mathbb{Z} \subseteq \mathbb{C}$. I risultati della Sezione 7.2 di A8 sono casi di questo capitolo.

- Il criterio della @prop:bpq-module-criterion, con i moduli, è il @thm:intx-integral-criteria per $A = \mathbb{Z}$. A8 lo dimostra col fatto che un sottomodulo di $\mathbb{Z}^r$ è libero, poiché $\mathbb{Z}$ è un dominio a ideali principali. Il trucco del determinante non ha bisogno di tale fatto, quindi funziona su ogni anello.
- Il fatto che gli interi algebrici formino un anello (@thm:bpq-ring) è il punto 3 della @prop:intx-tower. L'anello è la chiusura integrale di $\mathbb{Z}$ in $\mathbb{C}$.
- Il punto 1 della @prop:bpq-rational è il @lem:intx-minpoly per $A = \mathbb{Z}$, che è integralmente chiuso per la @prop:intx-ufd-normal. Il punto 2 afferma che $\mathbb{Z}$ è integralmente chiuso. A8 li dimostra con il lemma di Gauss, questo capitolo con la fattorizzazione unica.

I valori dei caratteri centrali (@prop:bpq-central-integral) sono interi per la ragione del punto 1 della @prop:intx-tower. Il gruppo $M$ generato dai numeri $\omega_\chi(E)$ è un anello, poiché le somme di classe si moltiplicano con costanti di struttura intere. È una $\mathbb{Z}$-algebra finita, quindi tutti i suoi elementi sono interi. La dimostrazione che i gradi dividono l'ordine (@thm:bpq-degree-divides) si conclude così con una sola riga di questo capitolo. Il numero $|G|/\chi(1)$ è razionale e intero su $\mathbb{Z}$, quindi appartiene a $\mathbb{Z}$, che è integralmente chiuso.

A8 ha trovato il valore $2 + 2\sqrt 5$ di un carattere centrale di $A_5$, radice di $x^2 - 4x - 16$. Nel linguaggio della @prop:intx-quadratic appartiene a $\mathbb{Q}(\sqrt 5)$ con traccia $4$ e norma $-16$, ed è $4\varphi$ con $\varphi = (1 + \sqrt 5)/2$. Quindi appartiene a $\mathbb{Z}[\varphi]$, la chiusura integrale di $\mathbb{Z}$ in $\mathbb{Q}(\sqrt 5)$, dato che $5 \equiv 1 \pmod 4$. Per questo numero il programma dell'@alg:intx-quadratic restituisce $t = 4$ e $n = -16$.
