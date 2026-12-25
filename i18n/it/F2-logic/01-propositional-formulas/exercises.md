---
title: Esercizi
source: content/F2-logic/01-propositional-formulas/exercises.md
source_hash: "091b02b2"
translator: agent
reviewed_by: ""
---

::: exercise exr:plf-is-formula {level=1}
Quali di queste stringhe sono formule? Per ogni formula, dai una sequenza di costruzione. Per ogni stringa che non è una formula, spiega perché, usando il @lem:plf-forms o il @lem:plf-parenthesis-count.

1. $(p \wedge (q \vee r))$
2. $\neg (p) \to q$
3. $((p \to q))$
4. $(\neg p \leftrightarrow \neg \neg q)$
5. $(p \wedge q \wedge r)$
6. $\bot \bot$
:::

::: exercise exr:plf-trees {level=1}
Disegna l'albero di formazione di ogni formula e indica il suo connettivo principale, la sua profondità e il numero delle sue sottoformule.

1. $((p \to q) \wedge (q \to p))$
2. $\neg \neg (p \vee \neg q)$
3. $(((p \wedge q) \wedge r) \vee \neg (p \to \bot))$
:::

::: exercise exr:plf-evaluate {level=1}
Sia $v(p) = 1$, $v(q) = 0$ e $v(r) = 1$. Calcola $\overline{v}(\varphi)$ per ogni formula, nodo per nodo.

1. $((p \to q) \vee (q \to r))$
2. $\neg (p \leftrightarrow (q \vee \neg r))$
3. $(((p \wedge q) \to r) \leftrightarrow (p \to (q \to r)))$
:::

::: exercise exr:plf-tautologies {level=1}
Stabilisci con una tavola di verità quali formule sono tautologie. Per ciascuna che non lo è, dai un'assegnazione con valore 0.

1. $p \to (q \to p)$
2. $((p \to q) \to p) \to p$
3. $(p \to q) \vee (q \to p)$
4. $(p \vee q) \to (p \wedge q)$
5. $\bot \to p$
6. $((p \to q) \wedge (q \to r)) \to (p \to r)$
:::

::: exercise exr:plf-smallest-set {level=2}
Si dice che un insieme $S$ di stringhe è chiuso quando contiene ogni variabile e $\bot$, e $\neg \sigma \in S$ e $(\sigma \circ \tau) \in S$ per ogni $\sigma, \tau \in S$ e ogni connettivo binario $\circ$.

1. Dimostra che l'insieme delle formule è chiuso e che è un sottoinsieme di ogni insieme chiuso. Quindi è l'intersezione di tutti gli insiemi chiusi.
2. Dimostra che l'insieme delle stringhe in cui il numero di parentesi aperte è uguale al numero di occorrenze di connettivi binari è chiuso. Deduci che $(p)$ e $((p \wedge q))$ non sono formule.
:::

::: exercise exr:plf-recursion-parts {level=2}
Dimostra questa versione del @thm:plf-recursion-formulas, in cui le regole possono usare le parti stesse. Sia $a$ come lì, e siano $h_\neg$ e $h_\circ$ funzioni tali che $h_\neg(\psi, x) \in X$ e $h_\circ(\psi, \chi, x, y) \in X$ per ogni formula $\psi$, $\chi$ e ogni $x, y \in X$. Allora esiste un'unica $F$ tale che $F(\alpha) = a(\alpha)$, $F(\neg \psi) = h_\neg(\psi, F(\psi))$ e $F((\psi \circ \chi)) = h_\circ(\psi, \chi, F(\psi), F(\chi))$. (Applica il teorema con valori nell'insieme delle coppie $(\varphi, x)$.) Verifica che $\operatorname{Sub}$ è definito da una ricorsione di questo tipo.
:::

::: exercise exr:plf-consequence-both {level=2}
Siano $\Gamma$ e $\Delta$ insiemi di formule.

1. Dimostra che $\Gamma \models \varphi$ e $\Gamma \models \neg \varphi$ valgono entrambi esattamente quando $\Gamma$ è insoddisfacibile.
2. Dimostra che se $\Gamma \subseteq \Delta$ e $\Gamma \models \varphi$, allora $\Delta \models \varphi$.
3. Dimostra che se $\Gamma \models \varphi$ e $\Gamma \cup \{\varphi\} \models \psi$, allora $\Gamma \models \psi$.
4. Dimostra che $\Gamma \models \varphi \wedge \psi$ esattamente quando $\Gamma \models \varphi$ e $\Gamma \models \psi$. Mostra con un esempio che $\Gamma \models \varphi \vee \psi$ non implica che $\Gamma \models \varphi$ oppure $\Gamma \models \psi$.
:::

::: exercise exr:plf-depth {level=2}
Sia $\varphi$ di lunghezza $\ell$ e profondità $d$.

1. Dimostra che $\ell \leq 2^{d+2} - 3$.
2. Dimostra che $d \leq \ell - 1$.
3. Per ogni $d$, trova una formula con l'uguaglianza nel punto 1 e una con l'uguaglianza nel punto 2.
:::

::: exercise exr:plf-equivalences {level=2}
Dimostra le equivalenze da 1 a 3, con tavole di verità o con una catena di sostituzioni come nella @sec:plf-substitution, e confuta la 4.

1. $p \leftrightarrow q \equiv (p \to q) \wedge (q \to p)$
2. $\neg (p \leftrightarrow q) \equiv p \leftrightarrow \neg q$
3. $(p \leftrightarrow q) \leftrightarrow r \equiv p \leftrightarrow (q \leftrightarrow r)$
4. $p \to (q \to r) \equiv (p \to q) \to r$
:::

::: exercise exr:plf-count-neg-and {level=2}
Sia $N_k$ il numero delle formule costruite dalle variabili $p$ e $q$ con i connettivi $\neg$ e $\wedge$, con $k$ occorrenze di connettivi in totale. Dimostra che $N_0 = 2$ e $N_k = N_{k-1} + \sum_{i=0}^{k-1} N_i N_{k-1-i}$ per $k \geq 1$, e calcola $N_1, \dots, N_4$.
:::

::: exercise exr:plf-readability-by-count {level=3}
Sia $\varphi = (\psi \circ \chi)$ una formula. Per un'occorrenza di un connettivo binario in $\varphi$, sia $c(\tau)$ il suo conteggio, dove $\tau$ è la parte di $\varphi$ prima di quell'occorrenza.

1. Dimostra che il connettivo principale $\circ$ ha conteggio 1 e che ogni altro connettivo binario di $\varphi$ ha conteggio almeno 2.
2. Deduci di nuovo il @thm:plf-unique-readability, senza il @cor:plf-no-prefix.
3. Descrivi un algoritmo che trova il connettivo principale di una formula con una singola passata da sinistra a destra.
:::

::: exercise exr:plf-replacement-direct {level=3}
Dimostra la @prop:plf-replacement direttamente per induzione su $\chi$, senza il @lem:plf-substitution-values. Poi dimostra una forma più forte: se $\Gamma \models \psi \leftrightarrow \psi'$, allora $\Gamma \models \chi[\psi/p] \leftrightarrow \chi[\psi'/p]$.
:::

::: exercise exr:plf-polish {level=3}
Assegna a ogni variabile e a $\bot$ il peso 1, a $\neg$ il peso 0 e a ogni connettivo binario il peso $-1$. Il peso di una stringa è la somma dei pesi dei suoi simboli.

1. Dimostra che la forma polacca di ogni formula ha peso 1 e che ogni suo segmento iniziale proprio non vuoto ha peso al più 0.
2. Dimostra che nessun segmento iniziale proprio di una forma polacca è una forma polacca, e deduci la leggibilità unica per le forme polacche.
3. Dimostra il viceversa del punto 1: ogni stringa non vuota di questi simboli, con peso 1 e con ogni segmento iniziale proprio non vuoto di peso al più 0, è la forma polacca di una formula.
:::

::: exercise exr:plf-catalan {level=3}
Sia $T_n$ come nella @prop:plf-catalan. Una formula contata da $T_n$ ha la forma polacca di $n$ simboli $\wedge$ e $n + 1$ simboli $p$, in un certo ordine.

1. Usa l'@exr:plf-polish per dimostrare che $T_n$ è il numero delle stringhe di $n$ simboli $\wedge$ e $n + 1$ simboli $p$ i cui segmenti iniziali propri non vuoti hanno peso al più 0.
2. Prendi una qualsiasi stringa di $n$ simboli $\wedge$ e $n + 1$ simboli $p$. Dimostra che esattamente una delle sue $2n + 1$ rotazioni (sposta una parte finale in testa) ha la proprietà del punto 1.
3. Deduci che $T_n = \frac{1}{2n+1} \binom{2n+1}{n} = \frac{1}{n+1} \binom{2n}{n}$.
:::

::: exercise exr:plf-iff-parity {level=3}
Sia $\varphi$ una formula in cui occorrono solo variabili, $\neg$ e $\leftrightarrow$.

1. Dimostra per induzione su $\varphi$ che per ogni assegnazione $v$, $\overline{v}(\varphi) \equiv c + \sum_p n_p v(p) \pmod 2$, dove $n_p$ è il numero di occorrenze della variabile $p$ in $\varphi$, e $c$ è il numero di occorrenze di $\neg$ e $\leftrightarrow$.
2. Deduci che $\varphi$ è una tautologia esattamente quando ogni variabile occorre un numero pari di volte in $\varphi$ e $\neg$ occorre un numero pari di volte.
3. $((p \leftrightarrow q) \leftrightarrow (q \leftrightarrow p))$ è una tautologia? E $(p \leftrightarrow (\neg p \leftrightarrow q))$?
:::

::: exercise exr:plf-post {level=4 source=post1921}
Emil Post studiò la parte proposizionale del *Principia Mathematica*. Le sue formule usano $\neg$ e $\vee$, con $\varphi \to \psi$ abbreviazione di $\neg \varphi \vee \psi$. I teoremi sono le formule derivate da cinque assiomi con due regole. Gli assiomi sono
$$ \begin{gathered} (p \vee p) \to p, \quad q \to (p \vee q), \quad (p \vee q) \to (q \vee p), \\ (p \vee (q \vee r)) \to (q \vee (p \vee r)), \quad (q \to r) \to ((p \vee q) \to (p \vee r)) . \end{gathered} $$
Le regole sono la sostituzione (da $\varphi$ deriva $\varphi[\psi/p]$) e il modus ponens (da $\varphi$ e $\varphi \to \psi$ deriva $\psi$).

1. Dimostra che ogni assioma è una tautologia.
2. Dimostra che ogni teorema è una tautologia, per induzione sulla lunghezza di una derivazione.
3. Deduci che il sistema è coerente: nessuna formula $\varphi$ ha sia $\varphi$ sia $\neg \varphi$ tra i teoremi. Mostra anche che $p$ non è un teorema.
:::

::: exercise exr:plf-frege {level=4 source=frege1879}
Il *Begriffsschrift* di Gottlob Frege scriveva le formule in due dimensioni. «Se $B$, allora $A$» è disegnato con $A$ su una linea orizzontale e $B$ su una linea inferiore che la congiunge con un tratto verticale. Un piccolo tratto verticale sotto una linea nega ciò che lo segue. Gli assiomi proposizionali del libro sono, nella nostra notazione, $a \to (b \to a)$; $(c \to (b \to a)) \to ((c \to b) \to (c \to a))$; $(d \to (b \to a)) \to (b \to (d \to a))$; $(b \to a) \to (\neg a \to \neg b)$; $\neg \neg a \to a$; e $a \to \neg \neg a$.

1. Dimostra che i sei assiomi sono tautologie.
2. Il disegno di una formula di Frege è un albero disegnato di lato. Spiega perché la sua notazione non ha bisogno di parentesi.
3. Mostra che ogni formula in $\neg$, $\wedge$, $\vee$, $\to$ e $\leftrightarrow$ è equivalente a una in $\neg$ e $\to$, così che i due connettivi di Frege non perdono nulla.
:::

::: exercise exr:plf-compute-table {level=2 compute=true}
Usa il pacchetto examples/F2/formula, o scrivi il tuo lettore, per stampare la tavola di verità di una formula data come stringa.

1. Stampa le tavole delle formule dell'@exr:plf-tautologies e controlla le tue risposte.
2. Sia $\varphi_n = ((\dots((p_1 \leftrightarrow p_2) \leftrightarrow p_3) \dots) \leftrightarrow p_n)$. Conta le righe con valore 1 per $n = 1, \dots, 12$, e spiega i conteggi con l'@exr:plf-iff-parity.
3. Misura il tempo della tavola di $\varphi_n$ per $n = 16, 18, 20, 22$, e stima il tempo per $n = 40$.
:::
