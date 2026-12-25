---
title: Sei pronto?
source: content/F4-formal-mathematics/00-front/02-f4-are-you-ready.md
source_hash: "bc892180"
translator: agent
reviewed_by: ""
---

Questo test verifica le competenze che questo libro utilizza da F1, *Dimostrazioni*, e da A1, *Algebra lineare*. Contiene 15 domande. Rispondi alle domande da 1 a 9 e da 12 a 15 con carta e matita, e alle domande 10 e 11 leggendo il codice. La maggior parte delle persone usa circa 40 minuti. Le risposte si trovano nella @sec:f4-answers, e ogni risposta indica la sezione di F1 o A1 che insegna la competenza corrispondente.

Se rispondi bene ad almeno 12 domande, inizia dal Capitolo 1. Se sbagli una domanda, leggi la sezione indicata nella relativa risposta prima di arrivare al capitolo di questo libro che la richiede. Le domande da 1 a 11 sono necessarie dal Capitolo 1 in poi. Le domande da 12 a 15 sono necessarie per il Capitolo 9.

## Enunciati e quantificatori

1. $(p \to q) \to (\neg q \to \neg p)$ è una tautologia? Giustifica la risposta.
2. Scrivi la negazione dell'enunciato «per ogni $\varepsilon > 0$ esiste un $N$ tale che $|a_n| < \varepsilon$ per ogni $n \ge N$», senza usare un «non» davanti a un quantificatore.

## Dimostrazioni e induzione

3. Dimostra che il quadrato di un numero intero dispari è dispari.
4. Dimostra per induzione che $1 + 3 + 5 + \dots + (2n - 1) = n^2$ per ogni numero naturale $n \ge 1$.
5. Il fattoriale è definito da $0! = 1$ e $(n + 1)! = (n + 1) \cdot n!$. Calcola $4!$ a partire da questa definizione, un passo alla volta. Quale teorema di F1 afferma che una definizione di questo tipo determina esattamente una funzione sui numeri naturali?

## Insiemi, funzioni e relazioni

6. Dimostra che $A \cap (B \cup C) = (A \cap B) \cup (A \cap C)$ per tutti gli insiemi $A$, $B$ e $C$.
7. Sia $f : \mathbb{R} \to \mathbb{R}$ con $f(x) = x^2$. Trova l'immagine $f([-1, 2])$ e la controimmagine $f^{-1}([1, 4])$. $f$ è iniettiva?
8. Dimostra che la composizione di due funzioni iniettive è iniettiva.
9. Sui numeri interi, sia $a \sim b$ quando 3 divide $a - b$. Dimostra che $\sim$ è una relazione di equivalenza ed elenca le sue classi di equivalenza.

## Lean

10. Leggi questa dimostrazione. Spiega a parole cosa fa ciascuna delle sue tre righe di tattica e qual è l'obiettivo dopo la riga `constructor`.

```lean
example (p q : Prop) (hp : p) (hq : q) : p ∧ q := by
  constructor
  · exact hp
  · exact hq
```

11. Un file Lean contiene un teorema la cui dimostrazione è `sorry`. Il file compila? Che cosa stampa il comando `#print axioms` per questo teorema?

## Algebra lineare

12. Dimostra che l'insieme dei vettori $(x, y, z)$ in $\mathbb{R}^3$ con $x + y + z = 0$ è un sottospazio. Trova una base e la sua dimensione.
13. Definisci il nucleo e l'immagine di un'applicazione lineare $T : V \to W$. Dimostra che il nucleo è un sottospazio di $V$.
14. Enuncia il teorema rango-nullità. L'applicazione lineare $T : \mathbb{R}^4 \to \mathbb{R}^2$ è data da $T(x_1, x_2, x_3, x_4) = (x_1 + x_2, x_3 + x_4)$. Trova le dimensioni del suo nucleo e della sua immagine.
15. Scrivi la matrice dell'applicazione lineare $T(x, y) = (x + 2y, 3x)$ nella base standard di $\mathbb{R}^2$. Poi scrivi la matrice di $T \circ T$.
