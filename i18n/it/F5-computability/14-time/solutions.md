---
title: Soluzioni
source: content/F5-computability/14-time/solutions.md
source_hash: "67900ad4"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pnp-time
1. $5 \cdot 6 / 2 + 1 = 16$, su $0000$, $0110$, $1001$ e $1111$.
2. $x = 2^n - 1$ ha lunghezza $n$ e richiede $2^n$ passi, quindi il tempo è $2^n$.
3. $R_1$ viene nominato tre volte e $\ell(12) = 4$, quindi $1 + 3 \cdot 4 = 13$.
:::

::: answer chk:pnp-invariance
1. $O(t^2) = O(n^4)$, l'esponente è $4$.
2. Se $i = j$ oppure $i = k$, scrivere $R_i$ distruggerebbe un operando ancora da leggere.
3. $256$, con costo unitario $13$.
:::

::: answer chk:pnp-feasible
1. Un contatore binario conta gli $1$. La funzione inversa scrive $t \ge 2^{k - 1}$ simboli per un numerale di lunghezza $k$.
2. Trovare un codice $u$ di $N$ con $p(|u|) < 2^{|u|}$.
3. Non così com'è scritto, poiché usa il limite di tempo di $D$. Senza orologi diventa la dimostrazione del @thm:halt-halting.
:::

::: answer chk:pnp-cook-levin
1. Per l'invariante ogni riga ha esattamente una testina, quindi tali finestre non si verificano mai e $f$ non deve essere definita su di esse.
2. $(2 + 1)^2 \cdot 12 = 108$.
3. $T \ge n + p(n)$ è necessario per conservare $x \# y$, e quindi fermarsi entro $T$ passi deve significare fermarsi entro $p(n)$ passi.
:::

::: answer chk:pnp-relativize
1. Con l'oracolo, una sola interrogazione, di un passo, decide l'appartenenza. Senza di esso si applica la @prop:pnp-bounded-halting-decidable.
2. Perché la parola aggiunta nella fase $i$ non modifichi le risposte viste dalle macchine precedenti.
:::

## Esercizi

::: solution exr:pnp-successor
Per la @prop:turm-binary-successor la media è $2n + 2 + 2^{-n}$, contro $t_{\mathrm{Succ}}(n) = 2n + 3$.
:::

::: solution exr:pnp-polynomial
La prima affermazione è la transitività di $O$. Per il complementare, si aggiungono righe che scambiano $0$ e $1$ alla fine, due passi in più. Per unione e intersezione, una macchina a due nastri esegue una macchina su ogni copia dell'ingresso e combina le risposte; il @thm:pnp-multitape fornisce una macchina a un nastro.
:::

::: solution exr:pnp-bh
Pal richiede $16$ passi sul palindromo $0110$, quindi la prima parola non appartiene a $\mathrm{BH}$ e la seconda sì.
:::

::: solution exr:pnp-pal-two-tapes
Una riga $p, (a, b) \mapsto (a', b'), D_1 D_2, p'$ agisce su entrambi i nastri. $\mathit{copy}$ ha $(x, \sqcup) \mapsto (x, x)$, RR, e $(\sqcup, \sqcup)$, LL, verso $\mathit{rewind}$: $n + 1$ passi. $\mathit{rewind}$ si muove a sinistra sull'ingresso, poi a destra verso $\mathit{cmp}$: $n + 1$ passi. In $\mathit{cmp}$, $(x, x) \mapsto (\sqcup, x)$, RL, e $(x, y) \mapsto (\sqcup, y)$, RS, $\mathit{rej}$ per $x \ne y$; $\mathit{rej}$ cancella il resto con RS. Sono $n$ passi. Su $(\sqcup, y)$, $\mathit{cmp}$ scrive $1$ e $\mathit{rej}$ scrive $0$, spostandosi a sinistra verso $\mathit{fin}$, e $\mathit{fin}$ si muove a destra e si ferma: $2$ passi. Il totale è $3n + 4$ su ogni parola.
:::

::: solution exr:pnp-simulation
$197 \cdot (128 + 392 + 4 + 5) + 131 = 104\,344$, circa quattro volte $26\,467$. Il limite permette ai segnaposto di spostarsi a ogni giro, cosa che non fanno.
:::

::: solution exr:pnp-np-sigma
Per $A \cup B$ un certificato è un bit che indica un verificatore, seguito dal suo certificato; per $A \cap B$, una coppia. Se $f$ riduce $A$ a $B$ in tempo $r(n)$, allora $V_B(f(x), y)$ è un verificatore per $A$ con certificati di lunghezza $p(r(|x|))$.
:::

::: solution exr:pnp-two-step
$9 \cdot 67 + 3 + 2(126 + 270) + 1 = 1399$. Parity si ferma su $1$ dopo $2$ passi, quindi la formula è soddisfacibile.
:::

::: solution exr:pnp-unit-add
$\mathrm{inc}$ e $\mathrm{add}$ allungano il registro più lungo di una cifra al massimo, e le altre istruzioni non danno registri più lunghi del più lungo. Quindi ogni registro ha al massimo $n + U$ cifre e ogni istruzione costa al massimo $1 + 3(n + U)$.
:::

::: solution exr:pnp-bh-exp
Con un contatore binario, $t < 2^m$ passi simulati costano $O(m)$ ciascuno, $O(m 2^m)$ su tre nastri e il suo quadrato su uno.
:::

::: solution exr:pnp-multitape-general
Con $n \le t$ e $t + 1 \le 2t$, $(t + 1)(4t + 2k + 5) \le 8t^2 + (4k + 10)t \le (4k + 18) t^2$ e $2t + 3 \le 5t^2$. Se $t < n$, il limite è al massimo $(t + 1)(4n + 2k + 5) + 2n + 3 = O(n (t + 1))$, quindi il tempo è $O((n + t)^2)$ in tutti i casi.
:::

::: solution exr:pnp-register-div
La divisione in colonna confronta e sottrae $R_k$ spostato una volta per ciascuna delle $b$ cifre di $R_j$, $O(\lambda)$ passi ciascuna. Quindi costa $O(\lambda^2)$, come $\mathrm{mul}$, e il limite $c(n + C)^2$ resta valido.
:::

::: solution exr:pnp-two-way-tableau
Usa le celle $-T, \dots, T$, e la regola locale senza il caso speciale alla cella $0$. Nell'@eq:pnp-tableau-count, sostituisci le $(T + 1)^2$ celle di (a) con $(T + 1)(2T + 1)$, le $T + 1$ clausole (b) con $2T + 1$, e le $T - 1$ celle interne di (c) con $2T - 1$. Il conteggio resta $O(T^2)$.
:::

::: solution exr:pnp-conp
Sia $A$ NP-completo con $A \in \mathrm{coNP}$. Per $B \in \mathrm{NP}$, $B \le_p A$ dà $\overline{B} \le_p \overline{A} \in \mathrm{NP}$, quindi $\overline{B} \in \mathrm{NP}$ per l'@exr:pnp-np-sigma e $B \in \mathrm{coNP}$. Quindi $\mathrm{NP} \subseteq \mathrm{coNP}$. Se $B \in \mathrm{coNP}$, allora $\overline{B} \in \mathrm{NP} \subseteq \mathrm{coNP}$, quindi $B \in \mathrm{NP}$.
:::

::: solution exr:pnp-bh-np-complete
Il certificato è $y$, con $|y| = t$, verificato come nella @prop:pnp-bounded-halting-decidable. Per $A \in \mathrm{NP}$ con $M$ e $p$ della @prop:pnp-np-sigma-one, $x \mapsto \langle M \rangle \# x \# 1^{p(|x|)}$ riduce $A$ a $\mathrm{BH}_N$.
:::

::: solution exr:pnp-cook1971
Un'assegnazione che la rende falsa certifica che una formula non è una tautologia. Per $A \in \mathrm{coNP}$ sia $f$ una riduzione di $\overline{A}$ a CNF-SAT. Allora $x \in A$ esattamente quando $\neg f(x)$ è una tautologia, e le leggi di De Morgan trasformano $\neg f(x)$ in DNF in tempo lineare.
:::

::: solution exr:pnp-baker1975
Elenchiamo le macchine con oracolo $M_1, M_2, \dots$ con orologi $n^i$, ciascuna macchina infinite volte. Siano $n_0 = 0$ e $B_0 = \emptyset$. Nella fase $i$ scegliamo $n_i > n_{i - 1}^{i - 1}$ con $n_i^i < 2^{n_i}$. $M_i$ interroga al massimo $n_i^i$ parole su $1^{n_i}$, tutte di lunghezza al massimo $n_i^i < n_{i + 1}$. Se risponde $1$, poniamo $B_i = B_{i - 1}$; altrimenti aggiungiamo una parola di lunghezza $n_i$ che non ha interrogato. $B = \bigcup B_i$ coincide con $B_{i - 1}$ sulle parole che $M_i$ interroga, quindi $M_i^B$ risponde come nella fase $i$ e sbaglia su $1^{n_i}$. Ogni macchina che lavora in tempo polinomiale è qualche $M_i$, quindi $L_B \notin \mathrm{P}^B$.
:::

::: solution exr:pnp-compute
1. $8$, le parole con un numero dispari di $1$.
2. $8449$, $12\,147$, $16\,519$, $21\,565$, $27\,285$ e $33\,679$, come dà l'@eq:pnp-tableau-count. Poiché $337 (T + 1)^2 - N = 683 T + 268$, il rapporto tende a $337 = 67 + 270$, le clausole (a) di una cella e (c) di una cella interna.
:::

::: solution exr:pnp-lean
```lean
import Mathlib.Computability.TuringMachine.Computable

open Turing Computability

example : Nonempty (TM2ComputableInPolyTime encodeBool encodeBool (id : Bool → Bool)) :=
  ⟨idComputableInPolyTime encodeBool⟩

example : (idComputableInPolyTime encodeBool).time = 1 := rfl
```
:::
