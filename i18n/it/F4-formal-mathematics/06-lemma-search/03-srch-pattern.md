---
title: Ricerca per pattern
source: content/F4-formal-mathematics/06-lemma-search/03-srch-pattern.md
source_hash: "cd155d4f"
translator: agent
reviewed_by: ""
---

La tattica `exact?` ha bisogno di un obiettivo e trova solo i lemmi che lo chiudono. Spesso si vuole qualcos'altro: tutti i lemmi su `Real.log` e la sottrazione, oppure un lemma di una forma che si sa scrivere ma le cui ipotesi non si conoscono. Per questo si usa la ricerca per forma dell'enunciato.

::: definition def:srch-type-search (Ricerca per pattern) {lean="none: a service and a command, not a declaration"}
Una **ricerca per pattern** prende un termine con dei buchi e restituisce le dichiarazioni il cui tipo contiene un'istanza di esso. Un buco `_` corrisponde a qualsiasi termine. Un buco nominato `?a` corrisponde anch'esso a qualsiasi termine, ma tutte le copie di `?a` nel pattern devono corrispondere allo stesso termine.
:::

## Loogle

Loogle è un servizio web di Joachim Breitner che cerca in Mathlib per pattern [@breitner2026loogle]. Una query è una lista di filtri separati da virgole, e una dichiarazione deve superarli tutti. Esistono quattro tipi di filtro.

| Filtro | Esempio | Mantiene le dichiarazioni |
| ------------------- | ------------------------------- | -------------------------------------------- |
| una costante | `Real.log` | il cui enunciato usa `Real.log` |
| una parte di un nome | `"sub_one"` | il cui nome contiene `sub_one` |
| un pattern | `Real.log ?x ≤ ?x - 1` | il cui enunciato contiene il pattern |
| una conclusione | `⊢ Real.log _ < _ - 1` | la cui conclusione corrisponde al pattern |

Nell'ultimo tipo, il simbolo `⊢` si può scrivere come `|-`. Ecco le risposte del servizio alla data di scrittura, con i conteggi che esso stampa.

| Query | Risposte |
| --------------------------------- | ----------------------------------------------------- |
| `Real.log` | 710 dichiarazioni |
| `Real.log, "sub_one"` | 7, a partire da `Real.log_le_sub_one_of_pos` |
| `Real.log ?x ≤ ?x - 1` | 1 su 34: `Real.log_le_sub_one_of_pos` |
| `⊢ Real.log _ < _ - 1` | 1 su 32: `Real.log_lt_sub_one_of_pos` |
| `Nat.Prime ?p → 2 ≤ ?p` | 1 su 94: `Nat.Prime.two_le` |
| `_ ∣ _ → _ ≤ _` | 58 su 354, a partire da `Nat.le_of_dvd` |

La forma «1 su 34» mostra come funziona la ricerca. Nel primo passo, trova le dichiarazioni che usano tutte le costanti del pattern: per `Real.log ?x ≤ ?x - 1` queste sono `Real.log`, `≤`, la sottrazione e `1` su `ℝ`, e 34 dichiarazioni le usano tutte. Questo passo è veloce, poiché Loogle conserva per ogni costante la lista delle dichiarazioni che la usano. Nel secondo passo, verifica ciascuna delle 34 rispetto al pattern per unificazione, come fa `exact?`. La @fig:srch-loogle-pattern mostra i due passi.

::: figure fig:srch-loogle-pattern {fig=f4-srch-loogle-pattern width=1.0}
I due passi di una ricerca Loogle sul pattern `Real.log ?x ≤ ?x - 1`, con i buchi colorati. Delle 710 dichiarazioni che usano `Real.log`, 34 usano tutte le costanti del pattern. Di queste, solo `Real.log_le_sub_one_of_pos` contiene il pattern. `Real.one_sub_inv_le_log_of_pos` usa le stesse costanti, ma in un'altra forma, quindi non corrisponde.
:::

## Scrivere una buona query

Una buona query ha abbastanza costanti da rendere piccolo il primo passo, e un pattern abbastanza lasco da catturare la forma in cui Mathlib enuncia il fatto.

- **Usa `?a` per legare insieme delle posizioni.** Il pattern `Real.log ?x ≤ ?x - 1` richiede lo stesso termine su entrambi i membri. Con `_` al posto di `?x`, corrisponderebbe anche a $\ln x \le y - 1$.
- **Metti la conclusione dopo `⊢`.** Un pattern senza `⊢` può corrispondere a qualsiasi parte dell'enunciato. La query `_ ∣ _ → _ ≤ _` ha trovato 58 dichiarazioni. La query `⊢ _ ∣ _ → _ ≤ _` richiede un'ipotesi `_ ∣ _` e la conclusione `_ ≤ _`, e ne ha trovate 53.
- **Scrivi la forma di Mathlib.** Mathlib scrive `a < b`, non `b > a`, ed enuncia i fatti per il tipo più generale possibile. Un pattern con `>` o con `ℝ` al posto di un tipo variabile può perdere il lemma.
- **Dai una costante.** Un pattern con soli simboli generali ha troppi candidati. La query `?a * ?b = ?b * ?a` usa solo la moltiplicazione e l'uguaglianza, e il servizio l'ha interrotta al suo limite di tempo, senza risposte.

Un pattern che non trova nulla dice qualcosa comunque: il fatto non è in Mathlib in questa forma. La Sezione 6.5 parte da una query del genere.

## Cercare dentro Lean

Mathlib ha la libreria `LeanSearchClient` [@gadgil2024leansearchclient], che invia una query a Loogle dal file e mostra le risposte nell'infoview. Il suo comando `#loogle` accetta le stesse query. Ecco le prime tre risposte, ciascuna con un pulsante che inserisce la riga `#check` nel file:

```text
#loogle Real.log, "sub_one"
```

```text
Loogle Search Results
  [apply] #check Real.log_le_sub_one_of_pos --  {x : ℝ} (hx : 0 < x) : Real.log x ≤ x - 1
  [apply] #check Real.log_lt_sub_one_of_pos --  {x : ℝ} (hx1 : 0 < x) (hx2 : x ≠ 1) : Real.log x < x - 1
  [apply] #check Real.self_sub_one_le_mul_log --  {x : ℝ} (h0 : 0 ≤ x) : x - 1 ≤ x * Real.log x
```

Il comando invia la query allo stesso servizio web e mostra le sue prime 6 risposte; la pagina web ne ha mostrate 7. Quindi `#loogle` cerca anche nella versione di Mathlib su cui gira il servizio, che è più recente del pin di questo libro. È un'avvertenza generale: un servizio web mostra la propria versione di Mathlib. Un nome che esso dà potrebbe mancare nel tuo pin, oppure essere stato rinominato. Per esempio, il servizio elenca `Real.log_one_add_le_self`, $\ln(1 + x) \le x$ per $x > -1$, ma nel pin `#check` riporta `Unknown constant`. Verifica ogni nome nel tuo progetto prima di usarlo.

Il comando `#find` di Mathlib cerca per pattern dentro Lean, tra le dichiarazioni dei tuoi import, quindi mostra sempre la tua versione. Il suo costo cresce con gli import. Con due import piccoli, ha risposto immediatamente:

```text
import Mathlib.Tactic.Find
import Mathlib.Data.Nat.Prime.Defs

#find Nat.Prime _ → 2 ≤ _
```

```text
Nat.Prime.two_le: ∀ {p : ℕ}, Nat.Prime p → 2 ≤ p
```

Con `import Mathlib`, lo stesso comando è rimasto in esecuzione sul server per 25 minuti senza una risposta, finché un limite di tempo non lo ha interrotto. Quindi usa `#find` in un file piccolo con gli import necessari al fatto, e Loogle per una ricerca su tutto Mathlib.

::: check chk:srch-pattern
1. Scrivi una query Loogle per i lemmi che dicono che la radice quadrata di un quadrato è il valore assoluto.
2. Il pattern `Real.log _ ≤ _ - 1` può corrispondere a più dichiarazioni di `Real.log ?x ≤ ?x - 1`? Perché?
3. Loogle dà un nome e `#check` nel tuo progetto riporta `Unknown constant`. Dai due motivi.
:::
