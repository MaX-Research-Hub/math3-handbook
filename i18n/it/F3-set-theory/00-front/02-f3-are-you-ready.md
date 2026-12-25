---
title: Sei pronto?
source: content/F3-set-theory/00-front/02-f3-are-you-ready.md
source_hash: "ca6cfde9"
translator: agent
reviewed_by: ""
---

Questo test verifica le abilità di F1, *Dimostrazioni*, che questo libro usa. Ha 15 domande. Svolgile con una matita e senza computer. Di solito servono circa 40 minuti. Le risposte si trovano nella parte finale del libro, nella @sec:f3-answers, e ogni risposta indica la sezione di F1 che insegna quell'abilità. Le domande usano la notazione di F1, con $A \preceq B$ quando esiste un'iniezione da $A$ a $B$ e $A \approx B$ quando esiste una biiezione.

Se rispondi bene ad almeno 12 domande, inizia dal Capitolo 1. Se sbagli una domanda, leggi la sezione indicata dalla relativa risposta prima di arrivare al capitolo di questo libro che la richiede. Le domande da 1 a 6 sono necessarie dal Capitolo 1 in poi. Le domande da 7 a 9 e la 14 sono necessarie per i Capitoli da 2 a 5, e le domande da 10 a 13 per i Capitoli da 6 a 8. La domanda 15 è necessaria solo per le sezioni su Lean alla fine dei capitoli.

## Insiemi

1. Sia $X = \{1, 2, 3, 4, 5, 6\}$, $A = \{1, 2, 3, 4\}$ e $B = \{3, 4, 5\}$. Calcola $A \cup B$, $A \cap B$, $A \setminus B$ e $X \setminus (A \cup B)$. Poi dimostra che $(X \setminus A) \cap (X \setminus B) = X \setminus (A \cup B)$ per tutti gli insiemi $X$, $A$ e $B$.
2. Scrivi $\mathcal{P}(\{0, 1\})$ e $\{0, 1\} \times \{a, b, c\}$. Se $A$ ha $n$ elementi, quanti elementi ha $\mathcal{P}(A)$? Dimostra che $\mathcal{P}(A) \cap \mathcal{P}(B) = \mathcal{P}(A \cap B)$ per tutti gli insiemi $A$ e $B$. È sempre vero che $\mathcal{P}(A) \cup \mathcal{P}(B) = \mathcal{P}(A \cup B)$?

## Funzioni

3. Siano $f, g \colon \mathbb{N} \to \mathbb{N}$ con $f(n) = 2n$, e $g(n) = n/2$ per $n$ pari e $g(n) = (n - 1)/2$ per $n$ dispari. Quale tra $f$ e $g$ è iniettiva, e qual è suriettiva? Calcola $g \circ f$ e $f \circ g$. Poi dimostra che la composizione di due iniezioni è un'iniezione.
4. Sia $f \colon \mathbb{Z} \to \mathbb{N}$ con $f(n) = |n|$. Trova due inverse destre diverse di $f$. Perché $f$ non ha un'inversa sinistra? F1 enuncia un assioma che dà un'inversa destra per ogni suriezione tra insiemi infiniti. Quale assioma è?

## Relazioni

5. Sia $A = \{1, 2, 3, 4, 5, 6\}$ con la partizione $\{\{1, 4\}, \{2, 5, 6\}, \{3\}\}$. Quante coppie ordinate ha la relazione di equivalenza di questa partizione? Poi, su $\mathbb{N} \times \mathbb{N}$, poni $(a, b) \sim (c, d)$ quando $a + d = b + c$. Dimostra che $\sim$ è transitiva.
6. Ordina $\mathcal{P}(\{1, 2, 3\})$ con $\subseteq$. Trova tutti i maggioranti e l'estremo superiore di $\{\{1\}, \{2\}\}$. Poi rimuovi l'insieme $\{1, 2, 3\}$. Quali elementi dell'insieme rimasto sono massimali? Ha un elemento massimo?

## Induzione e ricorsione

7. Dimostra per induzione che $2^n > n$ per ogni $n \in \mathbb{N}$. Poi dimostra per induzione forte che ogni numero naturale $n \ge 12$ è una somma di 4 e 5.
8. Enuncia il principio del buon ordinamento per $\mathbb{N}$. Usalo per dimostrare che non esiste una successione $n_0 > n_1 > n_2 > \dots$ di numeri naturali che decresce all'infinito. Vale lo stesso per $\mathbb{Z}$? Vale per l'insieme dei numeri razionali $q \ge 0$?
9. Sia $B_0 = \emptyset$ e $B_{n+1} = B_n \cup \{B_n\}$ per ogni $n \in \mathbb{N}$. Scrivi $B_1$, $B_2$ e $B_3$, e conta gli elementi di $B_3$. Dimostra che $B_n \subseteq B_{n+1}$ per ogni $n$. Quale teorema di F1 afferma che le due equazioni definiscono esattamente una successione?

## Cardinalità

10. Dimostra che l'insieme di tutti i sottoinsiemi finiti di $\mathbb{N}$ è numerabile.
11. Sia $f \colon \mathbb{N} \to \mathcal{P}(\mathbb{N})$ con $f(n) = \{k(n + 1) : k \in \mathbb{N}\}$, l'insieme dei multipli di $n + 1$. Trova l'insieme $D = \{n \in \mathbb{N} : n \notin f(n)\}$, e verifica che $D \ne f(n)$ per ogni $n$. Poi dimostra che l'insieme di tutte le successioni di 0 e 1 è più che numerabile.
12. Enuncia il teorema di Cantor sull'insieme delle parti. Poi sia $U$ un insieme tale che ogni sottoinsieme di $U$ sia un elemento di $U$. Dimostra che esiste una suriezione da $U$ su $\mathcal{P}(U)$, e concludi che non esiste un insieme di questo tipo $U$.
13. Enuncia il teorema di Schröder-Bernstein. Usalo per dimostrare che $\mathbb{N} \times \mathbb{N} \approx \mathbb{N}$, con le applicazioni $n \mapsto (n, 0)$ e $(m, n) \mapsto 2^m 3^n$.

## I numeri naturali

14. Sia $P = \{1, 2, 4, 8, \dots\}$ l'insieme delle potenze di 2, con $z = 1$ e $s(x) = 2x$. È $(P, z, s)$ un sistema di Peano? Per il teorema di ricorsione, esiste esattamente una funzione $g \colon \mathbb{N} \to P$ con $g(0) = 1$ e $g(n + 1) = 2g(n)$. Qual è $g$, ed è una biiezione?

## Lean

15. Scrivi una dimostrazione in Lean, nello stile di F1, Sezione 12.4, di `example {α : Type} (A B C : Set α) : A ∩ B ⊆ A ∪ C`. Spiega a parole che cosa fa ogni riga della tua dimostrazione.
