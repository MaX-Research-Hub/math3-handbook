---
title: Riepilogo
source: content/A1-linear-algebra/04-spaces/summary.md
source_hash: "ba05efcd"
translator: agent
reviewed_by: ""
---

- Uno spazio vettoriale è un insieme dotato di un'addizione e di una moltiplicazione per scalari che soddisfano le otto regole del Capitolo 1 (@def:vector-space). Il vettore nullo e ogni opposto sono unici, e dalle regole seguono $0\mathbf{v} = \mathbf{0}$, $c\mathbf{0} = \mathbf{0}$ e $(-1)\mathbf{v} = -\mathbf{v}$.
- Gli spazi $\mathbb{R}^n$, $\mathbb{R}^{m \times n}$ e $\mathcal{P}_n$ usano liste di numeri. Le funzioni definite su un insieme $S$ formano lo spazio vettoriale $\mathcal{F}(S)$, con operazioni definite punto per punto; le successioni sono il caso $S = \{0, 1, 2, \dots\}$.
- Un sottospazio è un sottoinsieme che è uno spazio vettoriale con le stesse operazioni. Criterio per i sottospazi: deve contenere $\mathbf{0}$ ed essere chiuso rispetto a somme e a prodotti per uno scalare (@thm:subspace-test). Le soluzioni di un sistema lineare omogeneo formano sempre un sottospazio.
- Il sottospazio generato da una lista di vettori è il più piccolo sottospazio che li contiene (@thm:span-smallest). Si può aggiungere alla lista un vettore del sottospazio generato, oppure togliere un vettore della lista che è combinazione degli altri, senza cambiare il sottospazio generato.
- Lo spazio delle colonne $C(A)$ è il sottospazio generato dalle colonne di $A$, cioè l'insieme di tutti i vettori $A\mathbf{x}$; il sistema $A\mathbf{x} = \mathbf{b}$ ha una soluzione esattamente quando $\mathbf{b}$ appartiene a $C(A)$. Lo spazio nullo $N(A)$ è l'insieme delle soluzioni di $A\mathbf{x} = \mathbf{0}$.
- L'eliminazione determina entrambi: le soluzioni speciali generano $N(A)$, e le righe nulle della matrice $[A \mid \mathbf{b}]$ ridotta danno le equazioni che caratterizzano $C(A)$. Le operazioni per righe lasciano invariato $N(A)$ e modificano $C(A)$.
- La somma $U + W$ e l'intersezione $U \cap W$ di sottospazi sono sottospazi; l'unione in generale non lo è. La somma è diretta, $U \oplus W$, quando ogni vettore si decompone in un modo solo, e ciò avviene esattamente quando $U \cap W = \{\mathbf{0}\}$ (@thm:direct-sum-criterion).
- Un campo è un sistema numerico con le regole abituali di addizione, moltiplicazione e divisione. Gli spazi vettoriali, l'eliminazione e i risultati di questo capitolo valgono su qualsiasi campo, come $\mathbb{Q}$, $\mathbb{C}$ o $\mathbb{F}_2$.
- Il codice di Hamming è lo spazio nullo di una matrice $3 \times 7$ su $\mathbb{F}_2$. La sindrome di una parola ricevuta è la colonna di $H$ corrispondente alla posizione dell'errore singolo, così un errore può essere corretto.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathcal{P}_n$ | lo spazio vettoriale dei polinomi di grado al massimo $n$ | @sec:examples |
| $\mathcal{P}$ | lo spazio vettoriale di tutti i polinomi | @sec:examples |
| $\mathcal{F}(S)$ | lo spazio vettoriale delle funzioni da un insieme $S$ a $\mathbb{R}$ | @sec:examples |
| $C(A)$ | lo spazio delle colonne di $A$, il sottospazio generato dalle sue colonne | @sec:column-and-null-space |
| $N(A)$ | lo spazio nullo di $A$, le soluzioni di $A\mathbf{x} = \mathbf{0}$ | @sec:column-and-null-space |
| $U + W$ | la somma di due sottospazi | @sec:subspace-sums |
| $U \cap W$ | l'intersezione di due sottospazi | @sec:subspace-sums |
| $U \oplus W$ | la somma diretta di due sottospazi | @sec:subspace-sums |
| $\mathbb{Q}$ | il campo dei numeri razionali | @sec:other-fields |
| $\mathbb{F}_2$ | il campo con i due elementi 0 e 1, dove $1 + 1 = 0$ | @sec:other-fields |
