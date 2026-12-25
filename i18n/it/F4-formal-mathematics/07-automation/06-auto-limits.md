---
title: Che cosa non fa l'automazione
source: content/F4-formal-mathematics/07-automation/06-auto-limits.md
source_hash: "3e755510"
translator: agent
reviewed_by: ""
---

Ogni tattica di questo capitolo risolve una classe di problemi, e ognuna ha un limite. Alcuni limiti derivano dalla matematica: nessun programma decide tutti gli enunciati. Altri derivano dal tempo e dal modo in cui le dimostrazioni cambiano quando cambia Mathlib. Questa sezione mostra i limiti e che cosa fare davanti a ciascuno di essi.

## Nessuna tattica decide tutto

Le classi delle Sezioni da 7.2 a 7.4 sono decidibili: equazioni negli anelli commutativi, aritmetica lineare sui campi ordinati, aritmetica di Presburger. L'aritmetica con la moltiplicazione non lo è, e nemmeno la logica del primo ordine in generale. Quindi nessuna tattica dimostra ogni enunciato vero, e le tattiche di ricerca della Sezione 7.5 devono fermarsi da qualche parte. Quando si fermano, l'enunciato può comunque essere vero.

Una tattica può anche essere incompleta all'interno della propria classe. La documentazione di `omega` al pin dice: «Non è ancora una procedura di decisione completa (nessuna ombra "scura" o "grigia")». Ecco un sistema che mostra la lacuna. Appare nella documentazione di `grind`:

```text
example (x y : ℤ) (h1 : 27 ≤ 11 * x + 13 * y) (h2 : 11 * x + 13 * y ≤ 45)
    (h3 : -10 ≤ 7 * x - 9 * y) (h4 : 7 * x - 9 * y ≤ 4) : False := by omega
error: omega could not prove the goal:
a possible counterexample may satisfy the constraints
  -10 ≤ 7*a - 9*b ≤ 4
  27 ≤ 11*a + 13*b ≤ 45
where
 a := x
 b := y
```

Il sistema ha la soluzione razionale $x = y = 3/2$, quindi anche `linarith` fallisce, su `ℤ` e su `ℚ`. Ma non ha soluzione intera. L'eliminazione della Sezione 7.4 calcola l'ombra reale: la proiezione dell'insieme delle soluzioni razionali. Sugli interi, un punto dell'ombra reale non si solleva sempre a un punto intero. L'ombra scura del test di Omega di Pugh [@pugh1991] è un insieme più piccolo i cui punti interi si sollevano sempre. Quando l'ombra scura non ha punti interi e l'ombra reale ne ha uno, il test di Omega cerca nel resto, l'ombra grigia. L'`omega` di Lean si ferma prima di questi passaggi e segnala un possibile controesempio. `grind` dimostra l'obiettivo:

```lean
example (x y : ℤ) (h1 : 27 ≤ 11 * x + 13 * y) (h2 : 11 * x + 13 * y ≤ 45)
    (h3 : -10 ≤ 7 * x - 9 * y) (h4 : 7 * x - 9 * y ≤ 4) : False := by grind
```

## Atomi

Nella pratica, la maggior parte dei fallimenti ha una causa più semplice: la tattica tratta una parte dell'obiettivo come un atomo. Per `linarith`, `Real.log x` è un atomo, quindi non può dimostrare $\ln x \le x - 1$. Dalle il lemma, e allora può:

```lean
example (x : ℝ) (h : 0 < x) : Real.log x ≤ x - 1 := by
  have := Real.log_le_sub_one_of_pos h
  linarith
```

Per `omega`, `2 ^ n` è un atomo, quindi non può dimostrare $2n \le 2^n$ per $n \ge 2$. Qui l'induzione dà il passaggio che manca a `omega`:

```lean
example (n : ℕ) (h : 2 ≤ n) : 2 * n ≤ 2 ^ n := by
  induction n, h using Nat.le_induction with
  | base => norm_num
  | succ k hk ih => rw [pow_succ]; omega
```

Nel passaggio, l'obiettivo è $2(k + 1) \le 2^k \cdot 2$ con l'ipotesi $2k \le 2^k$. Per `omega` tutto questo è lineare nell'atomo $2^k$, e l'obiettivo segue. Leggi il messaggio di errore di una tattica che fallisce per vedere quali sono i suoi atomi: `omega` li elenca dopo `where`, e `linarith` mostra le ipotesi che ha usato.

## Tempo

Una tattica che dura troppo si ferma a un limite. Lean conta il lavoro di elaborazione in *heartbeat* («battiti»), una misura della memoria allocata. Il conteggio è lo stesso su ogni macchina, quindi una dimostrazione che passa su una macchina passa su tutte. L'opzione `maxHeartbeats` fissa il limite per ogni dichiarazione, in migliaia; il valore predefinito è 200 000. Con un limite piccolo, `ring` si ferma su $(a + b + c)^8$:

```text
set_option maxHeartbeats 200 in
example (a b c : ℝ) : (a + b + c) ^ 8 = (c + b + a) ^ 8 := by ring
error: (deterministic) timeout at `«Mathlib.Tactic.Ring.Common.evalMulProd»`, maximum number of heartbeats (200) has been reached

Note: Use `set_option maxHeartbeats <num>` to set the limit.

Hint: Additional diagnostic information may be available using the `set_option diagnostics true` command.
```

La @fig:auto-timing mostra il tempo di quattro tattiche su quattro famiglie di obiettivi di dimensione $n$ crescente, misurato sul server di questo libro. `ring` dimostra $(a + b + c)^n = (c + b + a)^n$; la forma normale ha $(n + 1)(n + 2)/2$ monomi, e anche i loro coefficienti crescono. `linarith` dimostra $x_0 < x_n$ dalla catena $x_0 < x_1 < \dots < x_n$, `omega` dimostra $x_0 + n \le x_n$ dalla stessa catena su `ℤ`, e `grind` dimostra di nuovo il primo obiettivo.

::: figure fig:auto-timing {fig=f4-auto-timing width=0.9}
Il tempo di quattro tattiche su obiettivi di dimensione $n$, su scala logaritmica, il minimo di tre esecuzioni. `ring` espande $(a + b + c)^n$ e il suo tempo cresce di un fattore circa 70 da $n = 2$ a $n = 16$. Le altre tre dimostrano una catena di $n$ disuguaglianze e i loro tempi restano sotto un quarto di secondo.
:::

Il tempo di `ring` cresce con la dimensione della forma normale, e a $n = 16$ servono 10 secondi. Una dimostrazione che richiede secondi per un singolo passaggio è un campanello d'allarme. Spesso un problema più piccolo aiuta: qui, `congr 1` riduce l'obiettivo a $a + b + c = c + b + a$, e `ring` lo dimostra subito. Se un passaggio è lento, scopri quale tattica è lenta e dalle un problema più piccolo.

## Dimostrazioni fragili

Una dimostrazione è fragile quando una piccola modifica altrove la rompe. L'automazione causa due tipi di fragilità.

Il primo è una chiamata a `simp` a metà di una dimostrazione. L'obiettivo che `simp` lascia dipende dall'insieme di simp, e l'insieme di simp cambia con Mathlib. Il passaggio successivo, scritto per l'obiettivo vecchio, allora fallisce. Mathlib ha un linter per queste chiamate, e la sua regola è quella della Sezione 7.1: a metà di una dimostrazione usa `simp only [...]`, partendo da `simp?`, oppure `simpa`, che deve chiudere l'obiettivo. Lo stesso vale per `aesop?` e `grind?`, i cui script non dipendono da insiemi di regole che cambiano.

Il secondo è un passaggio che funziona per caso, come `linarith` con molte ipotesi nel contesto, dove ha trovato un certificato che tu non conosci. Quando un'ipotesi viene rinominata o rimossa, il passaggio si rompe, e il messaggio non dice perché. Nomina i fatti che contano, con `linarith [h1, h2]` o `linarith only [h1, h2]`, e la dimostrazione dice che cosa usa.

## Quando scrivere i passaggi

L'automazione è ideale per i passaggi di routine, dove anche un lettore della dimostrazione su carta direbbe «per calcolo». Scrivi i passaggi da solo quando:

- Il passaggio è l'idea della dimostrazione. Una dimostrazione il cui passaggio principale è `nlinarith [sq_nonneg (a - b), sq_nonneg (a + b)]` nasconde l'idea nei suggerimenti;
- La tattica è lenta, come sopra;
- La tattica fallisce, e il fallimento mostra un fatto mancante. Dimostra il fatto come lemma, come nella Sezione 6.5, e poi chiama la tattica con esso;
- La dimostrazione deve funzionare ancora dopo il prossimo aggiornamento di Mathlib.

Una buona dimostrazione in Lean si legge come una buona dimostrazione su carta: i passaggi principali sono scritti, e quelli di routine sono lasciati a `simp`, `ring`, `linarith` e alle altre tattiche.

::: check chk:auto-limits
1. Una tattica fallisce sul tuo obiettivo. Indica tre motivi diversi e di' come scopri quale vale.
2. Perché il limite di tempo è contato in heartbeat e non in secondi?
3. Riscrivi la dimostrazione `by simp; exact h` di `a + 0 = b`, con `h : a = b`, in modo che non dipenda dall'insieme di simp.
:::
