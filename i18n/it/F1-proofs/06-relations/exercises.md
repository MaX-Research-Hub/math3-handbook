---
title: Esercizi
source: content/F1-proofs/06-relations/exercises.md
source_hash: "7b463004"
translator: agent
reviewed_by: ""
---

::: exercise exr:rel-test-properties {level=1}
Per ciascuna relazione, stabilisci se è riflessiva, simmetrica, antisimmetrica e transitiva. Dai una breve dimostrazione o un controesempio per ogni risposta.

1. Su $\mathbb{Z}$: $a \mathrel{R} b$ quando $a \leq b + 1$.
2. Su $\mathbb{R}$: $x \mathrel{R} y$ quando $xy > 0$.
3. Su $\mathbb{R}$: $x \mathrel{R} y$ quando $xy \geq 0$.
4. Su $\mathbb{Z}$: $a \mathrel{R} b$ quando $a - b$ è un multiplo di 5.
5. Su $\{1, 2, 3, 4\}$: $R = \{(1, 1), (2, 2), (3, 3), (4, 4), (1, 3), (3, 4), (1, 4)\}$.
6. Sull'insieme delle persone di una città, ciascuna delle quali abita in esattamente una via: $p \mathrel{R} q$ quando $p$ e $q$ abitano nella stessa via.
:::

::: exercise exr:rel-tables-graphs {level=1}
Sia $A = \{1, 2, 3, 4\}$ e $R = \{(1, 2), (2, 3), (3, 4), (4, 1), (2, 2)\}$.

1. Scrivi la tabella di $R$ e disegna il suo grafo orientato.
2. Scrivi $R^{-1}$ come insieme di coppie e disegna il suo grafo orientato.
3. Quali coppie devi aggiungere a $R$ per renderla riflessiva? Quali per renderla simmetrica?
4. $R$ è il grafico di una funzione da $A$ ad $A$? E $R^{-1}$?
:::

::: exercise exr:rel-classes-compute {level=1}
Trova le classi di equivalenza.

1. Congruenza modulo 5 su $\mathbb{Z}$. Elenca cinque elementi di ciascuna classe.
2. Su $\mathbb{R}$, $x \sim y$ quando $x - y \in \mathbb{Z}$. Descrivi $[0]$, $[\frac12]$ e $[\pi]$, e trova un rappresentante di ciascuna classe nell'intervallo $[0, 1)$.
3. Su $\mathbb{R}^2$, $(x, y) \sim (x', y')$ quando $x^2 + y^2 = x'^2 + y'^2$. Descrivi le classi come figure nel piano.
4. La relazione della @def:int-pair. Elenca le coppie $(a, b)$ con $a, b \leq 5$ nella classe di $(1, 3)$.
:::

::: exercise exr:rel-hasse-draw {level=1}
1. Disegna il diagramma di Hasse dei divisori di 30 rispetto alla divisibilità. Confrontalo con la @fig:hasse-subsets e spiega la somiglianza.
2. Disegna il diagramma di Hasse di $\{1, 2, \dots, 8\}$ rispetto alla divisibilità. Trova i suoi elementi massimali e minimali. Esiste un elemento massimo?
3. Disegna il diagramma di Hasse di $\{1, 2, 3, 4\}$ rispetto a $\leq$.
:::

::: exercise exr:rel-bounds-compute {level=1}
In $(\mathbb{R}, \leq)$, trova i maggioranti, i minoranti, l'estremo superiore e l'estremo inferiore di ciascun insieme, se esistono. Indica anche se l'insieme ha un elemento massimo e uno minimo.

1. $(0, 1]$.
2. $\{\frac{1}{n} : n = 1, 2, 3, \dots\}$.
3. $\{x \in \mathbb{R} : x^2 < 4\}$.
4. $\{(-1)^n : n \in \mathbb{N}\}$.
5. $\mathbb{Z}$.
:::

::: exercise exr:rel-five-equivalences {level=2}
1. Scrivi ciascuna delle cinque relazioni di equivalenza su $\{1, 2, 3\}$ come insieme di coppie e dai la partizione di ciascuna.
2. Dimostra che un insieme di quattro elementi ha esattamente 15 partizioni. Contale secondo la grandezza dei blocchi: $4$, $3 + 1$, $2 + 2$, $2 + 1 + 1$ e $1 + 1 + 1 + 1$.
3. Quante relazioni su $\{1, 2, 3\}$ sono riflessive? Quante sono riflessive e simmetriche?
:::

::: exercise exr:rel-congruence-classes {level=2}
Sia $n$ un intero positivo.

1. Dimostra che $a \equiv b \pmod{n}$ se e solo se $a$ e $b$ hanno lo stesso resto nella divisione per $n$.
2. Scrivi la tabella moltiplicativa di $\mathbb{Z}_4$ con le classi $[0], [1], [2], [3]$.
3. Dimostra che il quadrato di ogni intero è congruo a 0 oppure a 1 modulo 4. Concludi che nessun intero della forma $4k + 3$ è una somma di due quadrati.
:::

::: exercise exr:rel-kernel-equivalence {level=2}
Sia $f \colon A \to B$ una funzione, e su $A$ poni $a \sim a'$ quando $f(a) = f(a')$.

1. Dimostra che $\sim$ è una relazione di equivalenza.
2. Dimostra che la classe di $a$ è la controimmagine $f^{-1}(\{f(a)\})$.
3. Dimostra che $\bar f([a]) = f(a)$ definisce una funzione $\bar f \colon A/{\sim} \to B$ e che $\bar f$ è iniettiva.
4. Concludi che $\bar f$ è una biiezione da $A/{\sim}$ all'immagine $f(A)$.
:::

::: exercise exr:rel-intersection-union {level=2}
Siano $R$ e $S$ relazioni di equivalenza su un insieme $A$, viste come sottoinsiemi di $A \times A$.

1. Dimostra che $R \cap S$ è una relazione di equivalenza. Quali sono le sue classi, in termini delle classi di $R$ e di $S$?
2. Mostra con un esempio su $\{1, 2, 3\}$ che $R \cup S$ non è necessariamente una relazione di equivalenza. Quale proprietà può non valere?
3. L'intersezione di due ordini parziali su $A$ è un ordine parziale?
:::

::: exercise exr:rel-well-defined {level=2}
Stabilisci se ciascuna regola è ben definita. Dimostralo, oppure dai due rappresentanti di una classe con valori diversi.

1. $f \colon \mathbb{Z}_6 \to \mathbb{Z}_3$, $f([a]) = [a]$.
2. $g \colon \mathbb{Z}_3 \to \mathbb{Z}_6$, $g([a]) = [a]$.
3. $h \colon \mathbb{Z}_6 \to \mathbb{Z}_6$, $h([a]) = [3a]$.
4. $k \colon \mathbb{Z}_5 \to \mathbb{Z}_5$, $k([a]) = [a^3 + 2a]$.
5. $p \colon \mathbb{Z}_4 \to \mathbb{Z}_4$, $p([a]) = [2^a]$, solo per $a \geq 0$.
:::

::: exercise exr:rel-lean-equivalence {level=2 lean=true}
In Lean con Mathlib, `Equivalence r` significa che la relazione `r` è riflessiva, simmetrica e transitiva. La dimostrazione seguente mostra che «stesso resto nella divisione per 3» è una relazione di equivalenza su `ℕ`. La tattica `constructor` suddivide l'obiettivo nelle tre proprietà, e ogni `·` inizia la dimostrazione di una di esse.

```lean
example : Equivalence (fun a b : ℕ => a % 3 = b % 3) := by
  constructor
  · intro a
    rfl
  · intro a b h
    exact h.symm
  · intro a b c hab hbc
    sorry
```

La prima parte vale per `rfl`, poiché entrambi i membri sono `a % 3`. Nella seconda parte, `h` è l'equazione `a % 3 = b % 3`, e `h.symm` la inverte. Sostituisci `sorry` con una riga, nello stesso stile, che dimostri `a % 3 = c % 3` da `hab` e `hbc`. Poi modifica la dimostrazione per mostrare lo stesso per il resto della divisione per 7.
:::

::: exercise exr:rel-rationals-quotient {level=3}
Sia $F = \mathbb{Z} \times (\mathbb{Z} \setminus \{0\})$, l'insieme delle coppie $(a, b)$ di interi con $b \neq 0$. La coppia $(a, b)$ rappresenta la frazione $\frac{a}{b}$. Poniamo $(a, b) \sim (c, d)$ quando $ad = bc$.

1. Dimostra che $\sim$ è una relazione di equivalenza su $F$. Nella dimostrazione della transitività, usa che $d \neq 0$.
2. Dimostra che la regola $[(a, b)] + [(c, d)] = [(ad + bc, bd)]$ è ben definita. Perché vale $bd \neq 0$?
3. Dimostra che la regola $[(a, b)] \cdot [(c, d)] = [(ac, bd)]$ è ben definita.
4. Mostra che la regola $[(a, b)] \mapsto a$ non è ben definita.
:::

::: exercise exr:rel-maximal-finite {level=3}
1. Dimostra che ogni sottoinsieme finito non vuoto $S$ di un insieme parzialmente ordinato ha un elemento massimale. (Parti da un elemento qualsiasi; se non è massimale, passa a uno più grande. Perché questo processo deve terminare?)
2. Dimostra che se un insieme parzialmente ordinato finito ha esattamente un elemento massimale, allora quell'elemento è l'elemento massimo.
3. Mostra che il punto 2 non vale per gli insiemi parzialmente ordinati infiniti. Prendi $A = \mathbb{N} \cup \{m\}$, dove $\mathbb{N}$ ha il suo ordine $\leq$ e $m$ è confrontabile solo con sé stesso. Dimostra che $m$ è l'unico elemento massimale e che $A$ non ha un elemento massimo.
:::

::: exercise exr:rel-int-pairs-multiplication {level=3}
Usa la relazione $\sim$ della @def:int-pair.

1. Trova la coppia $(e, f)$ tale che la regola $[(a, b)] \cdot [(c, d)] = [(e, f)]$ dia come risultato $(a - b)(c - d)$, con $e$ e $f$ costruiti da $a, b, c, d$ solo con addizione e moltiplicazione.
2. Dimostra che questa regola è ben definita. (Cambia una coppia alla volta.)
3. Dimostra che $[(0, 1)] \cdot [(0, 1)] = [(1, 0)]$, cioè $(-1) \cdot (-1) = 1$.
:::

::: exercise exr:rel-lub-lcm {level=3}
Ordina gli interi positivi per divisibilità.

1. Dimostra che l'estremo superiore di $\{a, b\}$ è il minimo comune multiplo di $a$ e $b$. Puoi usare il fatto che ogni multiplo comune di $a$ e $b$ è un multiplo del loro minimo comune multiplo (il Capitolo 8 lo dimostra).
2. Trova l'estremo superiore dell'insieme di tutti gli interi positivi, oppure dimostra che non esiste.
3. Aggiungi 0 all'insieme e ordina $\mathbb{N}$ per divisibilità, dove $a \mid 0$ per ogni $a$. Mostra che 0 è l'elemento massimo e che ogni sottoinsieme di $\mathbb{N}$ ha un estremo superiore. (Puoi usare il fatto che ogni insieme non vuoto di interi positivi ha un elemento minimo.)
:::

::: exercise exr:rel-lean-dvd-trans {level=3 lean=true}
In Lean, `a ∣ b` (si digita `\mid`) significa `∃ c, b = a * c`. Dimostra che la divisibilità è transitiva su `ℕ`:

```lean
example (a b c : ℕ) (h1 : a ∣ b) (h2 : b ∣ c) : a ∣ c := by
  obtain ⟨k, hk⟩ := h1
  sorry
```

Dopo `obtain`, l'ipotesi `hk` è `b = a * k`. Prendi il fattore di `h2` nello stesso modo. Poi dai il fattore dell'obiettivo come una coppia `⟨_, _⟩` di un numero e una dimostrazione, come nella dimostrazione dell'@ex:rel-divides-order. La tattica `rw` con `hk`, la seconda equazione e `Nat.mul_assoc` chiude la dimostrazione. Infine trova il lemma di Mathlib che dimostra l'enunciato in una riga.
:::

::: exercise exr:rel-szpilrajn {level=4 source=szpilrajn1930}
Un ordine totale $\leq$ su $A$ estende un ordine parziale $\preceq$ se $a \preceq b$ implica $a \leq b$. Per esempio, $\leq$ sugli interi positivi estende la divisibilità.

1. Sia $\preceq$ un ordine parziale su un insieme finito $A$ con $n$ elementi. Dimostra che esiste un ordine totale su $A$ che estende $\preceq$. Prendi un elemento minimo $a_1$ di $A$ (esiste per l'@exr:rel-maximal-finite, con l'ordine invertito), poi un elemento minimo $a_2$ di $A \setminus \{a_1\}$, e così via. Ordina $A$ come $a_1, a_2, \dots, a_n$ e dimostra che questo ordine estende $\preceq$.
2. Trova tutti gli ordini totali su $\{1, 2, 3, 4, 6, 12\}$ che estendono la divisibilità.
3. Edward Szpilrajn dimostrò nel 1930 che ogni ordine parziale su un insieme qualsiasi, anche infinito, si estende a un ordine totale [@szpilrajn1930]. Per i sottoinsiemi finiti di $\mathbb{N}$ puoi costruire un tale ordine a mano. Trova un ordine totale sull'insieme dei sottoinsiemi finiti di $\mathbb{N}$ in cui $S \subsetneq T$ implica che $S$ viene prima di $T$. (Confronta l'elemento massimo di $(S \setminus T) \cup (T \setminus S)$.)
:::

## Parliamone

- Spiega a un amico perché «ha lo stesso compleanno di» classifica le persone di una scuola in classi, mentre «è amico di» non lo fa. Quale delle tre proprietà di una relazione di equivalenza non vale per l'amicizia?
- Un insieme quoziente «dimentica» alcune differenze tra gli elementi. Trova esempi fuori dalla matematica in cui trattiamo oggetti diversi come uguali: monete dello stesso valore, copie di un libro, note di una canzone in ottave diverse. Qual è la relazione di equivalenza in ogni caso e che cosa rappresentano le classi?
- L'ordine lessicografico è il miglior ordine per un dizionario? Discuti altri ordini sulle parole, come per lunghezza prima dell'alfabeto, e quali proprietà di un ordine totale ciascuno di essi ha.
