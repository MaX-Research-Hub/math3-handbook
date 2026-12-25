---
title: L'alacre castoro
source: content/F5-computability/02-turing-machines/07-turm-busy-beaver.md
source_hash: "1d610291"
translator: agent
reviewed_by: ""
---

Ogni macchina di Turing con $n$ stati e due simboli si può scrivere, e queste macchine sono in numero finito. Alcune si fermano sul nastro vuoto e altre no. Tra quelle che si fermano, una gira più a lungo di tutte le altre e una lascia più simboli $1$. Radó chiese quanto a lungo e quanti, e le risposte crescono più in fretta di qualsiasi funzione calcolabile [@rado1962]. Questa sezione definisce le due funzioni e le calcola per $n \le 3$ con una ricerca.

## Due funzioni di $n$

Le macchine di Radó hanno gli stati $A, B, C, \dots$, $n$ in tutto, e uno stato di arresto $H$, e l'alfabeto del nastro $\{ \sqcup, 1 \}$. Ognuna delle $2n$ righe, una per ogni stato e simbolo, scrive un simbolo, si muove a sinistra o a destra e passa a uno degli $n + 1$ stati. Il passo verso $H$ conta, e scrive e si muove come gli altri. Quindi la tabella è totale, e la macchina si ferma quando entra in $H$. Ogni riga si può scegliere in $2 \cdot 2 \cdot (n + 1)$ modi, quindi ci sono
$$ \bigl(4(n + 1)\bigr)^{2n} $$ {#eq:turm-beaver-count}
macchine con $n$ stati: $64$ per $n = 1$, $20\,736$ per $n = 2$ e $16\,777\,216$ per $n = 3$.

::: definition def:turm-busy-beaver (Funzioni dell'alacre castoro)
Sia $n \ge 1$. Considera le macchine con $n$ stati sopra che si fermano quando partono da $A$ sul nastro vuoto. Tra queste, $\Sigma(n)$ è il numero massimo di $1$ lasciati sul nastro al momento dell'arresto, e $S(n)$ è il numero massimo di passi prima dell'arresto. La funzione $n \mapsto \Sigma(n)$ è la **funzione dell'alacre castoro**. La lettera $\Sigma$ qui è una funzione di $n$, non l'alfabeto di ingresso $\Sigma$ della @def:turm-machine.
:::

::: lean def:turm-busy-beaver
:::

Entrambe sono definite per ogni $n$: la macchina la cui prima riga porta a $H$ si ferma dopo $1$ passo, e le macchine sono in numero finito, quindi ogni massimo è calcolato su un insieme finito non vuoto. Una macchina che lascia $\Sigma(n)$ uni li scrive ciascuno in un passo distinto, quindi $\Sigma(n) \le S(n)$. Con un solo stato, la macchina $A, \sqcup \mapsto 1, \mathrm{R}, H$ dà $\Sigma(1) = S(1) = 1$; una macchina con un solo stato la cui prima riga non porta a $H$ torna per sempre in $A$, poiché incontra solo celle vuote.

## Una ricerca

Per trovare $\Sigma(n)$ e $S(n)$ si fa girare ogni macchina. Il problema sono le macchine che non si fermano: la ricerca non può aspettare per sempre. Quindi fa girare ogni macchina per al massimo $N$ passi.

::: algorithm alg:turm-busy-beaver (Cerca tra le macchine con $n$ stati)
1. ingresso: $n \ge 1$ e un limite $N$ sul numero di passi
2. $\sigma \leftarrow 0$, $s \leftarrow 0$
3. per ciascuna delle $\bigl(4(n + 1)\bigr)^{2n}$ tabelle: esegui la macchina da $A$ sul nastro vuoto per al massimo $N$ passi. Se entra in $H$ dopo $t$ passi con $k$ uni sul nastro, poni $\sigma \leftarrow \max(\sigma, k)$ e $s \leftarrow \max(s, t)$
4. restituisci $\sigma$ e $s$, con una macchina per ciascuno
:::

Il risultato è un limite inferiore: $\sigma \le \Sigma(n)$ e $s \le S(n)$. È il valore esatto quando ogni macchina che non si è fermata dopo $N$ passi non si ferma mai, e la ricerca non lo verifica. La funzione Go `Search` realizza l'@alg:turm-busy-beaver. Il suo ciclo interno mantiene il nastro come un array di $2N + 3$ celle e conta i simboli $1$ man mano che li scrive:

```go file=examples/F5/tm/beaver.go region=beaver
// run runs the machine on the blank tape for at most limit steps, and returns
// the steps, the ones on the tape at the end, and whether it halted.
func (b BB) run(limit int, tape []uint8) (steps, ones int, halted bool) {
    clear(tape)
    pos, q := len(tape)/2, 0
    for steps < limit {
        i := 2*q + int(tape[pos])
        ones += int(b.W[i]) - int(tape[pos])
        tape[pos] = b.W[i]
        pos += int(b.M[i])
        q = int(b.N2[i])
        steps++
        if q == b.N {
            return steps, ones, true
        }
    }
    return steps, ones, false
}
```

Con $N = 50$ la ricerca trova $\Sigma(2) \ge 4$ e $S(2) \ge 6$ tra $9784$ macchine che si fermano, e $\Sigma(3) \ge 6$ e $S(3) \ge 21$ tra $7\,571\,840$, in pochi secondi. La @fig:turm-busy-beaver fa girare i due campioni con tre stati.

::: figure fig:turm-busy-beaver {fig=f5-turm-busy-beaver width=1.0}
I campioni con tre stati come diagrammi spazio-tempo, con il tempo che scorre verso il basso. Una cella piena contiene $1$ e la cella incorniciata si trova sotto la testina. A sinistra, una macchina che dura più a lungo, $21$ passi, quindi $S(3) = 21$: lascia $4$ uni. A destra, una macchina che lascia $6$ uni, quindi $\Sigma(3) = 6$, dopo $14$ passi. Le tabelle si trovano alla destra dei diagrammi.
:::

Per dimostrare che i limiti sono i valori, si deve mostrare che ogni macchina che supera i $50$ passi gira per sempre. Lin lo fece per $n = 3$, con un programma che ordinava le macchine rimanenti secondo gli schemi delle loro esecuzioni e controllava a mano le poche che restavano [@lin1965]. Brady lo fece per $n = 4$ [@brady1983]. I valori noti sono

| $n$ | $1$ | $2$ | $3$ | $4$ | $5$ |
|---|---|---|---|---|---|
| $\Sigma(n)$ | $1$ | $4$ | $6$ | $13$ | $4098$ |
| $S(n)$ | $1$ | $6$ | $21$ | $107$ | $47\,176\,870$ |

I valori $\Sigma(5)$ e $S(5)$ sono stati determinati nel 2024 da una collaborazione, bbchallenge, che ha dimostrato che nessuna delle macchine rimanenti a cinque stati si ferma mai, con una dimostrazione verificata in Coq [@bbchallenge2026]. La macchina che dura più a lungo, trovata da Marxen e Buntrock nel 1989, lascia $4098$ uni. Per $n = 6$ esistono macchine il cui numero di passi è una torre di potenze di $2$ troppo alta per essere scritta in decimale, e nessuno conosce $\Sigma(6)$ né $S(6)$.

## Perché nessun programma calcola $\Sigma$

La ricerca funziona per ogni $n$, allora perché non si può farla girare per ogni $n$? Perché nessun limite $N$ è noto in anticipo. Per ogni $N$ esistono $n$ tali che qualche macchina con $n$ stati si ferma dopo più di $N$ passi, e la ricerca non può distinguere una macchina che si ferma tardi da una che non si ferma mai. Il Capitolo 6 dimostra che questo non si può rimediare. $\Sigma(n)$ cresce più in fretta di ogni funzione calcolabile, quindi $\Sigma$ non è calcolabile, e nemmeno $S$ lo è. Se lo fosse, un programma potrebbe far girare ogni macchina con $n$ stati per $S(n)$ passi e decidere quali si fermano, cosa che il problema dell'arresto del Capitolo 6 vieta. La tabella sopra mostra già la crescita: da $107$ a $47\,176\,870$ in un solo passo di $n$.

::: check chk:turm-busy-beaver
1. Conta le macchine con $2$ stati tramite l'@eq:turm-beaver-count. Perché vale $\Sigma(n) \le S(n)$?
2. Esegui la macchina $A, \sqcup \mapsto 1, \mathrm{R}, B$; $A, 1 \mapsto 1, \mathrm{L}, B$; $B, \sqcup \mapsto 1, \mathrm{L}, A$; $B, 1 \mapsto 1, \mathrm{R}, H$ sul nastro vuoto. Quanti passi servono e quanti $1$ lascia?
3. Dimostra che $\Sigma(n + 1) \ge \Sigma(n) + 1$: da una macchina con $n$ stati che lascia $\Sigma(n)$ uni, costruiscine una con $n + 1$ stati che ne lascia uno in più.
:::
