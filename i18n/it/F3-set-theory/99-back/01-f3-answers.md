---
title: Risposte a «Sei pronto?»
source: content/F3-set-theory/99-back/01-f3-answers.md
source_hash: "e1399169"
translator: agent
reviewed_by: ""
---

## Sei pronto?

Queste sono le risposte alla @sec:f3-are-you-ready all'inizio del libro. Dopo ogni risposta, le parentesi indicano la sezione di F1 che insegna quell'abilità. Se hai sbagliato una domanda, leggi quella sezione e poi rifai la domanda.

1. $A \cup B = \{1, 2, 3, 4, 5\}$, $A \cap B = \{3, 4\}$, $A \setminus B = \{1, 2\}$ e $X \setminus (A \cup B) = \{6\}$. Per la legge, $x \in (X \setminus A) \cap (X \setminus B)$ significa che $x \in X$, $x \notin A$ e $x \notin B$. Questo equivale a $x \in X$ e non ($x \in A$ o $x \in B$), cioè $x \in X \setminus (A \cup B)$. I due insiemi hanno gli stessi elementi, quindi sono uguali. Questa è una delle leggi di De Morgan. (F1, Sezioni 4.3 e 4.4.)
2. $\mathcal{P}(\{0, 1\}) = \{\emptyset, \{0\}, \{1\}, \{0, 1\}\}$, e $\{0, 1\} \times \{a, b, c\}$ ha le sei coppie $(0, a)$, $(0, b)$, $(0, c)$, $(1, a)$, $(1, b)$ e $(1, c)$. Se $A$ ha $n$ elementi, allora $\mathcal{P}(A)$ ha $2^n$ elementi. Un insieme $S$ appartiene a $\mathcal{P}(A) \cap \mathcal{P}(B)$ se e solo se $S \subseteq A$ e $S \subseteq B$, cioè $S \subseteq A \cap B$. La seconda uguaglianza può non valere: per $A = \{0\}$ e $B = \{1\}$, l'insieme $\{0, 1\}$ appartiene a $\mathcal{P}(A \cup B)$ ma non a $\mathcal{P}(A) \cup \mathcal{P}(B)$. (F1, Sezioni 4.2 e 4.6.)
3. $f$ è iniettiva, poiché $2m = 2n$ dà $m = n$, e non è suriettiva, poiché 1 non è un valore. $g$ è suriettiva, poiché $g(2n) = n$, e non è iniettiva, poiché $g(0) = g(1) = 0$. $g \circ f$ è l'identità di $\mathbb{N}$. $f \circ g$ manda $n$ in $n$ per $n$ pari e in $n - 1$ per $n$ dispari. Se $f$ e $g$ sono iniettive e $g(f(a)) = g(f(b))$, allora $f(a) = f(b)$ poiché $g$ è iniettiva, e quindi $a = b$ poiché $f$ è iniettiva. (F1, Sezioni 5.3 e 5.4.)
4. Le funzioni $h_1(n) = n$ e $h_2(n) = -n$ da $\mathbb{N}$ a $\mathbb{Z}$ sono inverse destre, poiché $f(h_1(n)) = f(h_2(n)) = n$. Una funzione con un'inversa sinistra è iniettiva, e $f$ non lo è, poiché $f(1) = f(-1)$. L'assioma è l'assioma della scelta. (F1, Sezioni 5.5 e 10.8.)
5. La relazione ha $2^2 + 3^2 + 1^2 = 14$ coppie: ogni blocco di $k$ elementi dà $k^2$ coppie. Per la transitività, siano $a + d = b + c$ e $c + f = d + e$. Sommando le due equazioni si ottiene $a + d + c + f = b + c + d + e$, e cancellando $c + d$ si ha $a + f = b + e$, quindi $(a, b) \sim (e, f)$. (F1, Sezioni 6.2, 6.4 e 11.3.)
6. I maggioranti di $\{\{1\}, \{2\}\}$ sono gli insiemi che contengono 1 e 2: $\{1, 2\}$ e $\{1, 2, 3\}$. Il minimo è $\{1, 2\}$. Dopo aver rimosso $\{1, 2, 3\}$, gli elementi massimali sono $\{1, 2\}$, $\{1, 3\}$ e $\{2, 3\}$. Non esiste un elemento massimo, poiché nessun insieme rimasto contiene tutti e tre. (F1, Sezioni 6.6 e 6.7.)
7. Per $n = 0$, $2^0 = 1 > 0$. Se $2^n > n$, allora $2^{n+1} = 2^n + 2^n > n + 1$, poiché $2^n \ge 1$. Per la seconda affermazione, $12 = 4 + 4 + 4$, $13 = 4 + 4 + 5$, $14 = 4 + 5 + 5$ e $15 = 5 + 5 + 5$. Per $n \ge 16$, il numero $n - 4 \ge 12$ è una somma di 4 e 5 per ipotesi induttiva, e un 4 in più dà $n$. (F1, Sezioni 7.2 e 7.3.)
8. Ogni insieme non vuoto di numeri naturali ha un elemento minimo. Se $n_0 > n_1 > n_2 > \dots$ fosse una successione di numeri naturali, allora l'insieme $\{n_0, n_1, n_2, \dots\}$ avrebbe un elemento minimo $n_k$, ma $n_{k+1} < n_k$. In $\mathbb{Z}$ la successione $-1 > -2 > -3 > \dots$ decresce senza fine. Nei razionali $q \ge 0$ la successione $1 > 1/2 > 1/4 > \dots$ fa lo stesso. (F1, Sezione 7.4.)
9. $B_1 = \{\emptyset\}$, $B_2 = \{\emptyset, \{\emptyset\}\}$ e $B_3 = \{\emptyset, \{\emptyset\}, \{\emptyset, \{\emptyset\}\}\}$, che ha 3 elementi. Per ogni $n$, $B_{n+1} = B_n \cup \{B_n\}$ contiene $B_n$ come sottoinsieme per definizione di unione, e non serve induzione. Il teorema di ricorsione dice che le due equazioni definiscono una e una sola successione. (F1, Sezioni 7.5 e 11.1.)
10. Per ogni $n$, sia $F_n = \mathcal{P}(\{0, 1, \dots, n\})$. Ogni $F_n$ è finito, con $2^{n+1}$ elementi. Ogni sottoinsieme finito di $\mathbb{N}$ ha un elemento massimo $n$, oppure è vuoto, quindi appartiene a qualche $F_n$. Quindi l'insieme dei sottoinsiemi finiti è l'unione di una quantità numerabile di insiemi finiti, gli $F_n$, ed è numerabile. Si può anche elencarlo: si elenca $F_0$, poi i nuovi insiemi di $F_1$, poi i nuovi insiemi di $F_2$, e così via. (F1, Sezioni 10.3 e 10.4.)
11. $n \in f(n)$ significa che $n + 1$ divide $n$, il che vale solo per $n = 0$. Quindi $D = \{1, 2, 3, \dots\}$. Per $n = 0$, $f(0) = \mathbb{N}$ contiene 0, mentre $D$ no. Per $n \ge 1$, $n$ sta in $D$ ma non in $f(n)$. Per la seconda parte, sia $s_0, s_1, s_2, \dots$ un elenco di successioni di 0 e 1, e sia $t(n) = 1 - s_n(n)$. Allora $t$ differisce da ogni $s_n$ nella posizione $n$, quindi l'elenco non contiene $t$. Nessun elenco contiene tutte le successioni. (F1, Sezioni 10.5 e 10.6.)
12. Il teorema di Cantor dice che per ogni insieme $A$ non esiste una suriezione da $A$ su $\mathcal{P}(A)$. Sia $U$ come nella domanda. Manda ogni $x \in U$ che è un sottoinsieme di $U$ in $x$, e manda ogni altro $x \in U$ in $\emptyset$. Ogni sottoinsieme $S$ di $U$ è un elemento di $U$ e viene mandato in sé stesso, quindi l'applicazione è una suriezione da $U$ su $\mathcal{P}(U)$. Questo contraddice il teorema di Cantor. Il Capitolo 1 usa questo ragionamento per dimostrare che non esiste l'insieme di tutti gli insiemi. (F1, Sezioni 4.7 e 10.6.)
13. Se $A \preceq B$ e $B \preceq A$, allora $A \approx B$. L'applicazione $n \mapsto (n, 0)$ è un'iniezione da $\mathbb{N}$ a $\mathbb{N} \times \mathbb{N}$. L'applicazione $(m, n) \mapsto 2^m 3^n$ è un'iniezione da $\mathbb{N} \times \mathbb{N}$ a $\mathbb{N}$, poiché la scomposizione in primi è unica. Quindi $\mathbb{N} \times \mathbb{N} \approx \mathbb{N}$. (F1, Sezioni 9.3 e 10.7.)
14. Sì. $z = 1$ non è un valore di $s$, poiché ogni valore $2x$ è almeno 2. L'applicazione $s$ è iniettiva. Se un sottoinsieme di $P$ contiene 1 ed è chiuso rispetto a $s$, allora contiene $2^n$ per ogni $n$ per induzione, quindi è tutto $P$. La funzione è $g(n) = 2^n$, ed è una biiezione da $\mathbb{N}$ a $P$. (F1, Sezione 11.1.)
15. Ecco una dimostrazione.

    ```lean
    example {α : Type} (A B C : Set α) : A ∩ B ⊆ A ∪ C := by
      intro x hx
      left
      exact hx.1
    ```

    La riga `intro x hx` dice «sia $x \in A \cap B$», e `hx` è il fatto $x \in A \cap B$. L'obiettivo è allora $x \in A \cup C$. La tattica `left` sceglie la parte sinistra dell'unione, quindi l'obiettivo diventa $x \in A$. Il termine `hx.1` è la prima parte del fatto $x \in A \cap B$, cioè $x \in A$, e `exact` chiude l'obiettivo con esso. (F1, Sezioni 12.2 e 12.4.)
