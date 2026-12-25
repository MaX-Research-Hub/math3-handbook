---
title: Esercizi
source: content/F2-logic/02-boolean-algebras-sat/exercises.md
source_hash: "d8f4463b"
translator: agent
reviewed_by: ""
---

::: exercise exr:bool-normal-forms {level=1}
Trova una DNF e una CNF per ogni formula, una volta dalla tavola e una volta con l'@alg:bool-cnf.

1. $p \to (q \wedge r)$
2. $\neg (p \to q) \vee r$
3. $(p \leftrightarrow q) \wedge \neg r$
:::

::: exercise exr:bool-complete-sets {level=1}
1. Quali di questi insiemi sono funzionalmente completi: $\{\neg, \to\}$, $\{\vee, \to\}$, $\{\wedge, \bot, \neg\}$, $\{\leftrightarrow, \bot\}$? Per quest'ultimo usa l'@exr:bool-iff-incomplete.
2. Sia $f$ una funzione booleana monotona non costante. Dimostra che $f$ è la funzione di una formula contenente solo $\wedge$ e $\vee$, eliminando i letterali negativi dalla formula del @thm:bool-functional-completeness.
:::

::: exercise exr:bool-small-atoms {level=1}
1. Trova gli atomi di $\mathcal{P}(\{1, 2, 3, 4\})$ e scrivi $\{1, 3, 4\}$ come unione di atomi.
2. I divisori di 30 con $a \vee b = \operatorname{lcm}(a, b)$, $a \wedge b = \gcd(a, b)$, $a' = 30/a$, $0 = 1$ e $1 = 30$ formano un'algebra di Boole. Trova i suoi atomi e l'isomorfismo del @thm:bool-finite-representation.
3. Spiega perché i divisori di 12, con gcd, lcm e $a' = 12/a$, non formano un'algebra di Boole.
:::

::: exercise exr:bool-cnf-blowup {level=2}
1. Dimostra che `product` produce esattamente $2^n$ clausole per $\varphi_n$ della @prop:bool-cnf-blowup.
2. Sia $\psi_n = (p_1 \vee q_1) \wedge \dots \wedge (p_n \vee q_n)$. Dimostra che ogni DNF equivalente a $\psi_n$ ha almeno $2^n$ congiunzioni. Usa la dimostrazione della @prop:bool-cnf-blowup e la dualità.
:::

::: exercise exr:bool-iff-incomplete {level=2}
Chiama una funzione booleana affine se ha la forma $f(a) = c_0 + c_1 a_1 + \dots + c_n a_n$ modulo 2, con costanti $c_i \in \{0, 1\}$.

1. Dimostra che le funzioni di $\neg p$, $p \leftrightarrow q$ e $\bot$ sono affini.
2. Dimostra per induzione che ogni formula in $\neg$, $\leftrightarrow$ e $\bot$ ha una funzione affine.
3. Deduci che $\{\neg, \leftrightarrow, \bot\}$ non è funzionalmente completo, poiché $p \wedge q$ non è affine.
:::

::: exercise exr:bool-finite-cofinite {level=2}
Sia $B$ l'insieme dei sottoinsiemi $A$ di $\mathbb{N}$ tali che $A$ o $\mathbb{N} \setminus A$ sia finito.

1. Dimostra che $B$ è chiuso per unione, intersezione e complementazione, quindi è un'algebra di Boole.
2. Dimostra che gli atomi di $B$ sono gli insiemi $\{n\}$, e che ogni elemento non nullo sta sopra un atomo.
3. Dimostra che $B$ è numerabile, quindi non è isomorfo a $\mathcal{P}(X)$ per nessun insieme $X$.
:::

::: exercise exr:bool-ring {level=2}
Dimostra la @prop:bool-ring. Prima mostra che $a \oplus 0 = a$, $a \oplus a = 0$ e $a \oplus b = (a \vee b) \wedge (a \wedge b)'$. Per l'associatività di $\oplus$, osserva che le unioni delle otto intersezioni $a_1 \wedge b_1 \wedge c_1$, con $a_1 \in \{a, a'\}$ e così via, formano un'algebra di Boole finita che contiene $a$, $b$ e $c$. Per il @thm:bool-finite-representation puoi calcolare in un insieme delle parti.
:::

::: exercise exr:bool-dpll-hand {level=2}
Esegui l'@alg:bool-dpll a mano sulle clausole $p \vee q \vee r$, $\neg p \vee q$, $\neg q \vee r$, $\neg r \vee p$, $\neg p \vee \neg q \vee \neg r$. Ramifica sul primo letterale della prima clausola. Disegna l'albero di ricerca e dai la risposta.
:::

::: exercise exr:bool-ultrafilter-char {level=3}
1. Dimostra che le condizioni 2 e 3 della @prop:bool-ultrafilter-char sono equivalenti per un filtro proprio.
2. Dimostra che ogni ultrafiltro di un'algebra di Boole finita è il filtro principale di un atomo.
3. Dimostra che un filtro proprio $F$ è l'intersezione degli ultrafiltri che lo contengono, quando ogni filtro proprio è contenuto in un ultrafiltro.
:::

::: exercise exr:bool-tseitin {level=3}
Dimostra la @prop:bool-tseitin. Mostra che, per un'assegnazione $v$ sulle variabili di $\varphi$, esiste esattamente un'estensione $w$ che soddisfa le clausole dei nodi, cioè $w(x_\psi) = \overline{v}(\psi)$, per induzione sulle sottoformule. Poi osserva la clausola unitaria $x_\varphi$.
:::

::: exercise exr:bool-atomless {level=3}
Sia $V = \{p_0, p_1, \dots\}$. Dimostra che $\mathcal{L}_V$ non ha atomi. Dato $[\varphi] \neq 0$, prendi una variabile $p$ che non compare in $\varphi$, e confronta $[\varphi \wedge p]$ con $[\varphi]$ e con 0.
:::

::: exercise exr:bool-2sat {level=3}
Una 2-CNF è una CNF le cui clausole hanno al più due letterali. Costruisci un grafo orientato i cui vertici sono i letterali, con gli archi $\overline{\ell_1} \to \ell_2$ e $\overline{\ell_2} \to \ell_1$ per ogni clausola $\ell_1 \vee \ell_2$. Tratta una clausola $\ell$ come $\ell \vee \ell$.

1. Mostra che se esiste un cammino da $\ell$ a $m$, ogni assegnazione che soddisfa la 2-CNF e rende vero $\ell$ rende vero $m$.
2. Deduci che la 2-CNF è insoddisfacibile se qualche $p$ ha un cammino da $p$ a $\neg p$ e un cammino da $\neg p$ a $p$.
3. Dimostra il viceversa. Se nessun $p$ è così, assegna le variabili una alla volta: scegli un letterale $\ell$ senza cammino da $\ell$ a $\overline{\ell}$, rendi vero ogni letterale raggiungibile da $\ell$, e ripeti. Verifica che nessuna clausola diventa falsa.
4. Applica il metodo a $p \vee q$, $\neg p \vee q$, $p \vee \neg q$, $\neg p \vee \neg q$.
:::

::: exercise exr:bool-huntington {level=4 source=huntington1904}
Il primo insieme di postulati di E. V. Huntington per l'algebra della logica è vicino alla @def:bool-algebra, e non contiene l'associatività. Questo esercizio dimostra l'associatività a partire dalle quattro coppie di assiomi della @def:bool-algebra e dalle leggi da 1 a 4 della @prop:bool-laws, le cui dimostrazioni non l'hanno usata.

1. Dimostra: se $a \wedge x = a \wedge y$ e $a' \wedge x = a' \wedge y$, allora $x = y$.
2. Sia $x = a \vee (b \vee c)$ e $y = (a \vee b) \vee c$. Mostra che $a \wedge x = a = a \wedge y$.
3. Mostra che $a' \wedge x = a' \wedge (b \vee c) = a' \wedge y$. Concludi $x = y$, e ottieni l'associatività di $\wedge$ per dualità.
:::

::: exercise exr:bool-stone-ideals {level=4 source=stone1936}
M. H. Stone lavorò con anelli di Boole e i loro ideali. Sia $B$ un'algebra di Boole vista come anello, come nella @prop:bool-ring.

1. Dimostra che un sottoinsieme $I$ è un ideale dell'anello, cioè un sottogruppo rispetto a $\oplus$ con $ab \in I$ per $a \in I$ e $b \in B$, esattamente quando $0 \in I$, $a \vee b \in I$ per $a, b \in I$, e $b \leq a \in I$ implica $b \in I$.
2. Dimostra che $I$ è un tale ideale esattamente quando $\{a' : a \in I\}$ è un filtro, e che gli ideali massimali diversi da $B$ corrispondono agli ultrafiltri.
3. Riformula il @thm:bool-stone in termini di ideali massimali.
:::

::: exercise exr:bool-shannon {level=4 source=shannon1938}
C. E. Shannon descrisse i circuiti a interruttori con l'algebra di Boole. Due interruttori in serie lasciano passare la corrente quando entrambi sono chiusi, e due in parallelo quando uno è chiuso.

1. Mostra che la serie è $\wedge$ e il parallelo è $\vee$ sui valori chiuso $= 1$ e aperto $= 0$.
2. Dimostra l'espansione di Shannon: per ogni funzione booleana $f$, $f(x, y) = (x \wedge f(1, y)) \vee (x' \wedge f(0, y))$, dove $y$ rappresenta gli altri argomenti.
3. Un circuito è $(x \wedge y) \vee (x \wedge y') \vee (x' \wedge y)$. Usa le leggi della @prop:bool-laws per trovare un circuito con due interruttori che fa lo stesso.
:::

::: exercise exr:bool-quine {level=4 source=quine1952}
W. V. Quine studiò la DNF più breve di una funzione booleana. Un implicante di $f$ è una congiunzione $\mu$ di letterali con $\mu \models f$, ed è primo se nessuna congiunzione di un sottoinsieme proprio dei suoi letterali è un implicante.

1. Dimostra che una DNF più breve di $f$, con il minor numero totale di letterali, è una disgiunzione di implicanti primi.
2. Trova gli implicanti primi della funzione di maggioranza della @fig:bool-dnf-from-table, e una DNF più breve.
3. Trova gli implicanti primi della funzione $(p \wedge q) \vee (\neg p \wedge r)$. Mostra che $q \wedge r$ è uno di essi, e che una DNF più breve può farne a meno.
:::

::: exercise exr:bool-davis-putnam {level=4 source=davis1960}
La procedura di M. Davis e H. Putnam elimina una variabile senza ramificare. Per un insieme $S$ di clausole e una variabile $p$, sia $S_p$ l'insieme delle clausole che contengono $p$, $S_{\neg p}$ quelle che contengono $\neg p$, e $R$ le restanti. Il risolvente di $C \in S_p$ e $D \in S_{\neg p}$ è $(C \setminus \{p\}) \cup (D \setminus \{\neg p\})$.

1. Dimostra che $S$ è soddisfacibile esattamente quando $R$ insieme a tutti i risolventi è soddisfacibile.
2. Applica la regola alle sei clausole della @fig:bool-opening, eliminando prima $p$.
3. Mostra che la regola può quadruplicare il numero delle clausole. M. Davis, G. Logemann e D. Loveland l'hanno sostituita con la ramificazione [@davis1962]; spiega perché la ramificazione richiede meno memoria.
:::

::: exercise exr:bool-compute-dpll {level=2 compute=true}
Usa examples/F2/sat, oppure scrivi un tuo risolutore.

1. Verifica che DPLL coincide con la tavola di verità su 1000 formule casuali con al più 12 variabili.
2. Conta le chiamate di DPLL su $P_n$ per $n \leq 8$, e confronta con la @fig:bool-pigeonhole.
3. Cambia la scelta del letterale di ramificazione, e misura l'effetto su $P_n$ e su CNF casuali con 3 letterali per clausola, 50 variabili e 213 clausole.
:::
