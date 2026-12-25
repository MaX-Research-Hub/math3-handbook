---
title: Riepilogo
source: content/F2-logic/02-boolean-algebras-sat/summary.md
source_hash: "b7be4aab"
translator: agent
reviewed_by: ""
---

- Un letterale è una variabile o la sua negazione, e una clausola è una disgiunzione di letterali (@def:bool-literal). Una CNF è una congiunzione di clausole (@def:bool-cnf), e una DNF è una disgiunzione di congiunzioni di letterali (@def:bool-dnf).
- Ogni formula è equivalente a una DNF e a una CNF (@thm:bool-normal-form): leggile dalla tavola, oppure riscrivi con le leggi della logica (@alg:bool-cnf). Alcune formule richiedono una CNF di dimensione esponenziale (@prop:bool-cnf-blowup).
- Ogni funzione booleana è la funzione di una formula in $\neg$, $\wedge$, $\vee$ (@thm:bool-functional-completeness), quindi $\{\neg, \wedge\}$, $\{\to, \bot\}$ e $\{\uparrow\}$ sono funzionalmente completi. $\{\wedge, \vee, \to\}$ non lo è, poiché le sue formule sono vere quando tutte le variabili sono vere (@prop:bool-monotone-incomplete).
- Un'algebra di Boole ha unione, intersezione, complemento, 0 e 1 con gli assiomi della @def:bool-algebra. Esempi: $\mathcal{P}(X)$, $\mathbf{2}$, i sottoinsiemi finiti e cofiniti di $\mathbb{N}$, e l'algebra di Lindenbaum $\mathcal{L}_V$ delle formule modulo equivalenza (@prop:bool-lindenbaum). Le leggi della @prop:bool-laws seguono dagli assiomi, e $a \leq b$ quando $a \wedge b = a$; in $\mathcal{L}_V$ questo ordine è $\models$. Un'algebra di Boole è un anello con $aa = a$ (@prop:bool-ring).
- Un atomo è un elemento minimo non nullo (@def:bool-atom). Un'algebra di Boole finita è isomorfa all'insieme delle parti dei suoi atomi (@thm:bool-finite-representation), quindi ha $2^n$ elementi. Per $\mathcal{L}_V$ con $n$ variabili questo dà le $2^{2^n}$ classi e di nuovo la DNF.
- Un filtro è un insieme chiuso per intersezione e verso l'alto, contenente 1 (@def:bool-filter), e un ultrafiltro è un filtro proprio massimale (@def:bool-ultrafilter). Un filtro proprio è un ultrafiltro esattamente quando contiene $a$ o $a'$ per ogni $a$ (@prop:bool-ultrafilter-char). Gli ultrafiltri corrispondono agli omomorfismi in $\mathbf{2}$, e per $\mathcal{L}_V$ corrispondono alle assegnazioni di verità.
- In un'algebra di Boole numerabile ogni filtro proprio è contenuto in un ultrafiltro (@lem:bool-ultrafilter-exists), e il lemma di Zorn elimina questa condizione. Teorema di Stone: ogni algebra di Boole è isomorfa a un'algebra di insiemi, tramite $a \mapsto \{U : a \in U\}$ (@thm:bool-stone).
- SAT chiede se un insieme finito di clausole è soddisfacibile (@def:bool-sat). Per le formule di Horn l'algoritmo di marcatura lo decide in tempo lineare (@thm:bool-horn-sat). La trasformazione di Tseitin converte ogni formula in una CNF di dimensione lineare che è soddisfacibile esattamente quando lo è la formula (@prop:bool-tseitin). Il teorema di Cook afferma che ogni problema in NP si riduce a SAT.
- DPLL usa la propagazione unitaria, i letterali puri e la suddivisione (@alg:bool-dpll), ed è corretto (@prop:bool-dpll-correct). Sulle formule dei cassetti $P_n$ richiede tempo esponenziale.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $p \uparrow q$ | il connettivo NAND, con valore 0 solo quando entrambe le parti hanno valore 1 | @sec:bool-complete-sets |
| $a'$ | il complemento di un elemento di un'algebra di Boole | @sec:bool-algebras |
| $a \oplus b$ | la somma in un anello di Boole, $(a \wedge b') \vee (a' \wedge b)$ | @sec:bool-algebras |
| $\mathbf{2}$ | l'algebra di Boole con i due elementi 0 e 1 | @sec:bool-algebras |
| $\mathcal{L}_{V}$ | l'algebra di Lindenbaum delle formule in un insieme di variabili, modulo equivalenza logica | @sec:bool-algebras |
| $\operatorname{At}(B)$ | l'insieme degli atomi di un'algebra di Boole | @sec:bool-atoms |
| $\operatorname{Ult}(B)$ | l'insieme degli ultrafiltri di un'algebra di Boole | @sec:bool-ultrafilters |
