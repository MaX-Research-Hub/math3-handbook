---
title: Sei pronto?
source: content/F7-type-theory/00-front/02-f7-are-you-ready.md
source_hash: "171669ab"
translator: agent
reviewed_by: ""
---

Questo test verifica le cose che il libro usa da F2 Logica e F4 Matematica formale. Contiene 15 domande. Svolgi le prime nove con una matita e senza computer. Per le domande da 10 a 15 puoi usare Lean per controllare le risposte dopo averle scritte. Di solito ci vogliono circa 45 minuti. Le risposte sono in fondo al libro, nella @sec:f7-answers, e ogni risposta indica la sezione che insegna quell'argomento.

Se rispondi bene a 12 domande o più, inizia dal Capitolo 1. Se sbagli una domanda, leggi la sezione indicata nella risposta prima di arrivare al capitolo di questo libro che la richiede. Le domande da 1 a 5 sono necessarie dal Capitolo 2 in poi. Le domande da 6 a 8 sono necessarie per i Capitoli 3 e 7. La domanda 9 è necessaria per i Capitoli 6 e 13. Le domande da 10 a 15 sono necessarie per i Capitoli da 7 a 12.

## Deduzione naturale

1. Dai una derivazione in deduzione naturale di $(p \to q) \to ((q \to r) \to (p \to r))$. Indica quale passo scarica ciascuna ipotesi.
2. Dai una derivazione di $\neg \neg (p \vee \neg p)$ che non usi RAA.
3. F2 dava una tabella a tre valori $0 < \frac{1}{2} < 1$ con $a \to b = 1$ se $a \le b$ e $a \to b = b$ se $a > b$. Calcola il valore della legge di Peirce $((p \to q) \to p) \to p$ quando $p$ ha valore $\frac{1}{2}$ e $q$ ha valore $0$. Che cosa mostra il risultato?
4. Enuncia il teorema di deduzione per il sistema di Hilbert di F2.
5. Sia $\varphi$ una formula costruita a partire da variabili proposizionali con solo $\to$. Sia $c(\varphi)$ il numero di simboli $\to$ in $\varphi$ e $v(\varphi)$ il numero di occorrenze di variabili. Dimostra per induzione sulle formule che $v(\varphi) = c(\varphi) + 1$.

## Logica del primo ordine

6. Nella formula $\exists y \, R(x, y)$, quali variabili sono libere e quali sono legate? Si può sostituire $y$ a $x$ in questa formula? Che cosa va storto se sostituiamo $x$ con $y$ senza attenzione?
7. Uno studente deriva $\forall x \, P(x)$ dall'ipotesi aperta $P(x)$ con la regola ${\forall}\mathrm{I}$. Quale condizione viola questo passo? Dai una struttura che mostri che il passo non è corretto.
8. Dai una derivazione di $\exists x \, P(x) \to \neg \forall x \, \neg P(x)$ che non usi RAA.
9. Enuncia il secondo teorema di incompletezza di Gödel nella forma di F2.

## Lean

10. Dai i tipi dei termini `fun (n : ℕ) => n + 1` e `fun (α : Type) (a : α) => a`. In quale universo si trova il tipo del secondo termine?
11. Scrivi `Prop`, `Type` e `Type 1` nella forma `Sort u`. Perché Lean non ha `Type : Type`?
12. Scrivi un termine, non una dimostrazione con tattiche, del tipo `p ∧ q → q ∧ p`, dove `p q : Prop`.
13. Il ricursore `Nat.rec` dà una funzione `f : ℕ → ℕ` con `f 0 = z` e `f (n + 1) = s n (f n)`. Prendi `z = 5` e `s n r = r + 2`. Calcola `f 3` e dai una formula per `f n`.
14. Sia `n : ℕ` una variabile. Quale tra le equazioni `2 + 2 = 4`, `n + 0 = n` e `0 + n = n` dimostra Lean con `rfl`? Perché una di queste non funziona?
15. Nomina i tre assiomi standard di Lean. Che cosa mostra `#print axioms` per un teorema? Quale dei tre assiomi usa la dimostrazione di `Classical.em`?
