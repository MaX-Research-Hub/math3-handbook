---
title: Una ricerca, passo per passo
source: content/F4-formal-mathematics/06-lemma-search/06-srch-worked.md
source_hash: "29b6c736"
translator: agent
reviewed_by: ""
---

Questa sezione segue una ricerca dall'enunciato alla dimostrazione finale, con ogni passaggio e il suo risultato così come li ha dati il server. Il fatto viene dall'@exr:elem-exp-inequalities: per ogni reale $x > -1$ con $x \ne 0$,
$$
\ln(1 + x) < x .
$$
La @fig:srch-worked mostra i passaggi in fila.

::: figure fig:srch-worked {fig=f4-srch-worked width=1.0}
I passaggi della ricerca di questa sezione. I primi tre falliscono: indovinare il nome, `exact?` sull'obiettivo e un pattern Loogle per l'obiettivo. Il quarto cambia l'obiettivo nella forma $\ln y < y - 1$, e poi `exact?` trova il lemma della Sezione 6.1. La tattica `linarith` completa la dimostrazione.
:::

## Passo 1: indovinare il nome

La conclusione è `Real.log (1 + x) < x`. Secondo le convenzioni, si legge `log`, `one_add`, `lt` e `self`, dato che il membro destro è la variabile del membro sinistro. Quindi il primo tentativo è `Real.log_one_add_lt_self`.

```text
#check Real.log_one_add_lt_self
```

```text
error: Unknown constant `Real.log_one_add_lt_self`
```

## Passo 2: exact?

```text
example (x : ℝ) (hx : -1 < x) (h0 : x ≠ 0) : Real.log (1 + x) < x := by exact?
```

```text
error: `exact?` could not close the goal. Try `apply?` to see partial suggestions.
```

## Passo 3: un pattern

La query Loogle `⊢ Real.log (1 + _) < _` non ha trovato nessuna delle 27 dichiarazioni che usano quelle costanti. La query più larga `Real.log (1 + _)` ha trovato 15 lemmi. Uno di essi è `Real.log_one_add_le_self`, che afferma $\ln(1 + x) \le x$ per $x > -1$. Ma questa è la disuguaglianza debole, e al pin `#check` risponde `Unknown constant`: il lemma è più recente del pin, come aveva avvertito la Sezione 6.3. Quindi nessuna delle tre ricerche ha trovato un lemma per l'obiettivo così com'è enunciato.

## Passo 4: cambiare l'obiettivo

La Sezione 6.1 ha trovato il lemma per $\ln y < y - 1$, ed è lo stesso fatto. Con $y = 1 + x$, le ipotesi $x > -1$ e $x \ne 0$ diventano $y > 0$ e $y \ne 1$, e la conclusione diventa $\ln(1 + x) < (1 + x) - 1 = x$.

Allora perché `exact?` non lo ha trovato? La conclusione del lemma è `Real.log ?y < ?y - 1`. Per unificarla con `Real.log (1 + x) < x`, la ricerca pone `?y` uguale a `1 + x`, e poi deve rendere `1 + x - 1` uguale a `x`. Questi due termini sono uguali come numeri reali, ma non sono lo stesso termine, e l'unificazione non fa algebra sui numeri reali. Una ricerca trova un lemma solo per un obiettivo nella forma della libreria. Quindi metti l'obiettivo in quella forma, con le ipotesi su $y$ nel contesto:

```lean
example (x : ℝ) (hx : -1 < x) (h0 : x ≠ 0) : Real.log (1 + x) < 1 + x - 1 := by
  have h1 : 0 < 1 + x := by linarith
  have h2 : 1 + x ≠ 1 := by
    intro h
    apply h0
    linarith
  exact?
```

```text
Try this:
  [apply] exact Real.log_lt_sub_one_of_pos h1 h2
```

## Passo 5: la dimostrazione

Il resto è aritmetica. Il lemma dà $\ln(1 + x) < 1 + x - 1$, e `linarith` lo trasforma in $\ln(1 + x) < x$.

```lean
theorem F4.log_one_add_lt_self {x : ℝ} (hx : -1 < x) (h0 : x ≠ 0) :
    Real.log (1 + x) < x := by
  have h1 : 0 < 1 + x := by linarith
  have h2 : 1 + x ≠ 1 := by
    intro h
    apply h0
    linarith
  have h3 := Real.log_lt_sub_one_of_pos h1 h2
  linarith
```

I due passaggi `have` dimostrano le ipotesi del lemma, e `linarith` completa entrambi. Il teorema ha il nome del Passo 1, nel namespace `F4`, dato che al pin Mathlib non lo contiene.

## Che cosa insegna la ricerca

Conta il costo. I tre passaggi falliti sono durati meno di un minuto in totale, e il Passo 4 ha richiesto un'idea: la sostituzione $y = 1 + x$. Questo è lo schema abituale. La libreria ha la forma pulita di un fatto, qui $\ln y < y - 1$, e l'obiettivo ha una forma spostata da una sostituzione o da un'identità algebrica. La ricerca non vede attraverso lo spostamento. Tu sì, e poi la ricerca fa il resto.

N1 ha dimostrato lo stesso fatto da $e^x > 1 + x$, prendendo il logaritmo di entrambi i membri. L'@exr:srch-worked-exp ti chiede di seguire quella strada in Lean, con `Real.add_one_lt_exp`.

::: check chk:srch-worked
1. Perché `exact?` ha fallito su `Real.log (1 + x) < x` ma ha funzionato su `Real.log (1 + x) < 1 + x - 1`?
2. Che cosa usa `linarith` per chiudere l'obiettivo alla fine del Passo 5?
3. La versione di Mathlib usata da Loogle, più recente, contiene `Real.log_one_add_le_self`. Perché non dimostra l'obiettivo di questa sezione?
:::
