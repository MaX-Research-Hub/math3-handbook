---
title: Note
source: content/A2-advanced-linear-algebra/06-jordan-form/notes.md
source_hash: "a28a2bdd"
translator: agent
reviewed_by: ""
---

## Storia

Karl Weierstrass fu il primo a trovare gli invarianti. Nel 1868 studiò un fascio $xB - A$ di forme bilineari con $\det B \neq 0$ sui numeri complessi [@weierstrass1868]. Calcolò il massimo comun divisore $D_j$ dei minori $j \times j$ di $xB - A$ e scompose i quozienti $D_j / D_{j-1}$ in potenze di fattori di primo grado, i divisori elementari. Dimostrò che due fasci di questo tipo sono equivalenti esattamente quando hanno gli stessi divisori elementari. Per $B = I$ i divisori elementari sono i polinomi $(x - \lambda)^k$, uno per ogni blocco $J_k(\lambda)$, ma Weierstrass non scrisse nessuna forma normale.

Camille Jordan scrisse la forma normale nel 1870, nel suo trattato sui gruppi di sostituzioni [@jordan1870]. Lavorò con sostituzioni lineari delle variabili modulo un primo $p$, quindi su $\mathbb{F}_p$, e aggiunse a $\mathbb{F}_p$ le radici dei polinomi dove gli servivano. Suddivise le variabili in gruppi e su ogni gruppo la sostituzione aveva la forma di un blocco $J_k(\lambda)$. Il suo lavoro fu indipendente da quello di Weierstrass.

Nel 1874 le due linee si incontrarono in una disputa pubblica tra Jordan e Leopold Kronecker [@brechenmacher2007]. Kronecker sosteneva che una forma canonica è utile solo quando i suoi invarianti si possono calcolare con operazioni razionali a partire dai coefficienti, come i massimi comuni divisori dei minori. La forma di Jordan richiede le radici del polinomio caratteristico. Jordan rispondeva che la sua forma era più semplice e che mostrava subito la struttura. Entrambi i punti di vista sono ancora in uso. I fattori invarianti e la forma canonica razionale del Capitolo 7 si calcolano su ogni campo. La forma di Jordan mostra la struttura quando il polinomio caratteristico si spezza.

Il diagramma a punti della @sec:jor-nilpotent è il diagramma di Young di una partizione, e il conteggio del @cor:jor-nilpotent-classes mette in relazione la forma di Jordan con la teoria delle partizioni. Gene Golub e James Wilkinson spiegano nel 1976 perché la forma di Jordan non si può calcolare in virgola mobile e cosa può calcolare invece un programma numerico [@golubwilkinson1976].

## Dove porta questo capitolo

Il Capitolo 7 abbandona l'ipotesi che $\chi_T$ si spezzi. Considera $V$ come un modulo su $F[x]$ e trova la forma canonica razionale su ogni campo, con i fattori invarianti di Weierstrass. La forma di Smith li calcola con i massimi comuni divisori dei minori, come nell'@exr:jor-dispute, e i divisori elementari restituiscono la forma di Jordan quando $\chi_T$ si spezza. Il Capitolo 9 dà la forma di Schur, la forma triangolare che un programma può calcolare in modo stabile, e sostituisce la forma di Jordan nei calcoli numerici. In D1, Capitolo 6, una successione lineare con una radice ripetuta $\lambda$ di molteplicità $k$ ha come soluzioni $n^j \lambda^n$ per $j < k$. Esse generano lo stesso spazio degli elementi $\binom{n}{j} \lambda^{n-j}$ di $J_k(\lambda)^n$ nella @prop:jor-power. Le funzioni $t^j e^{\lambda t}$ del @thm:jor-exp-block risolvono le equazioni differenziali lineari a coefficienti costanti con radici ripetute.

## Altri libri

[@axler2024, Capitolo 8] dimostra la forma di Jordan a partire dagli autovettori generalizzati e dagli operatori nilpotenti, come fa questo capitolo, senza determinanti. [@hoffmankunze1971, Capitolo 7] ottiene la forma di Jordan dalla forma razionale e dalla scomposizione ciclica. [@hornjohnson2013, Capitolo 3] dimostra la forma di Jordan per matrici complesse, conta i blocchi con i ranghi delle potenze e dà la forma di Jordan reale nella Sezione 3.4. [@roman2008, Capitolo 8] tratta la forma di Jordan nel linguaggio dei moduli. [@golubwilkinson1976] offre una trattazione completa del problema numerico.
