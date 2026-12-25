---
title: Soluzioni
source: content/F5-computability/07-reductions/solutions.md
source_hash: "f80d0c48"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rice-reductions
1. Sì: $f(x) = 0$ per $x$ pari e $f(x) = 1$ per $x$ dispari. No: $0 \in \{ 0 \}$ richiederebbe $f(0) \in \emptyset$.
2. No. I numeri pari sono infiniti e si riducono a $\{ 0 \}$.
3. È iniettiva, poiché $\pi$ è una biiezione da $\mathbb{N}^2$ a $\mathbb{N}$.
:::

::: answer chk:rice-programs
1. La stessa $e \mapsto g(e)$: $\varphi_{g(e)}(7) = 0$ esattamente quando $e \in K$.
2. Sì. Decodifica $e$ e conta le istruzioni.
3. Sì. $W_{g(e)} = W_0 = \mathbb{N}$ se $e \in K$, e $W_{g(e)} = \emptyset \ne W_0$ altrimenti.
:::

::: answer chk:rice-theorem
1. Il primo è un insieme di indici non banale, quindi non è decidibile. Il secondo è decidibile: esegui $P_e$ su $3$ per $3$ passi.
2. La costante $0$, la funzione di $P_0$.
3. $W_u = \emptyset$ è finito, quindi $u \in A$, e si applica il secondo caso: $K \le_1 \mathbb{N} \setminus A$.
:::

::: answer chk:rice-pcp
1. $1, 2$ è una corrispondenza per ciascuna: $ab \cdot b = a \cdot bb$ e $a \cdot bb = ab \cdot b$.
2. $\frac{\# A 1}{\# B \sqcup 1}$, poi $\frac{1}{1}$, poi $\frac{\#}{\#}$.
3. Un simbolo vuoto in fondo a destra di una configurazione non cambia nulla nell'esecuzione: la testina legge comunque una cella vuota lì.
:::

::: answer chk:rice-word
1. Sì: entrambi si riducono alla parola vuota. Le classi formano il gruppo $\mathbb{Z}$, con $a$ come $1$ e $b$ come $-1$.
2. La riga $B, 1 \mapsto 1, \mathrm{R}, H$, usata come regola $B 1 \to 1 H$.
3. Sì, esattamente una: ogni tessera ha $b = c = 0$, e ogni riga si legge $0000$.
:::

::: answer chk:rice-church
1. Senza di esso, i numerali potrebbero tutti avere lo stesso valore. Nella struttura con un solo elemento $0$ e $S(0) = 0$, $S$ è iniettiva.
2. $\forall t \, \forall x \, \bigl( \mathsf{Q}_A(t, x) \wedge \mathsf{C}_{\sqcup}(t, x) \to \mathsf{Q}_B(S(t), S(x)) \wedge \mathsf{C}_1(S(t), x) \wedge F(t, x) \bigr)$.
3. Non sempre. Per l'alacre castoro sul nastro vuoto, prendi $\mathbb{N}$ con $\mathsf{Q}_A$ vero solo in $(0, 0)$, $\mathsf{Q}_B$ solo in $(1, 1)$, ogni altro $\mathsf{Q}_q$ vuoto, e i $\mathsf{C}_a$ veri solo dove $\iota$ e $\mathsf{C}_1(1, 0)$ richiedono. Allora $\alpha$, $\iota$ e $\rho$ senza $F$ valgono, e $\eta$ fallisce. Sì: la struttura prevista di un'esecuzione che non si ferma soddisfa comunque il resto e non $\eta$.
:::

::: answer chk:rice-mathematics
1. No: $\det A = -1$, quindi $A^k \ne 0$. No: poiché $B^4 = -B$, le potenze di $B$ sono $\pm B$, $\pm B^2$ e $\pm B^3$, nessuna uguale a $0$.
2. Una procedura di decisione per $K$ deve essere un unico programma per tutti gli $e$. Sapere che uno tra due programmi è corretto per ogni $e$ non fornisce un singolo programma.
3. Sì. Una singola domanda è decidibile: $x = 1, y = 0$ è una soluzione, quindi il programma «rispondi sì» la decide.
:::

## Esercizi

::: solution exr:rice-index-sets
Il primo e il terzo sono insiemi di indici, poiché dipendono solo da $\varphi_e$. Entrambi sono non banali, quindi nessuno dei due è decidibile per il @thm:rice-rice. Il secondo non è un insieme di indici, per il lemma di riempimento, ed è decidibile.
:::

::: solution exr:rice-pcp-small
La corrispondenza è $2, 1, 1, 3$: entrambe le parole sono $101111110$. Per la seconda istanza, una corrispondenza che inizia con $\frac{ab}{aba}$ lascia la parola inferiore in anticipo di $a$. La tessera successiva confronta allora $ab$ con $aaba$, oppure $ba$ con $ab$, ed entrambi i confronti falliscono. Una corrispondenza che inizia con $\frac{ba}{b}$ lascia la parola superiore in anticipo di $a$. La tessera successiva confronta allora $aab$ con $aba$, oppure $aba$ con $b$, ed entrambi i confronti falliscono.
:::

::: solution exr:rice-decidable-reduces
Sia $b_1 \in B$ e $b_0 \notin B$. Sia $f(x) = b_1$ se $x \in A$ e $f(x) = b_0$ altrimenti. È totale e calcolabile poiché $A$ è decidibile. $K$ non è né $\emptyset$ né $\mathbb{N}$: $0 \in K$ e $22 \notin K$.
:::

::: solution exr:rice-one-matrix
Se $A^k = 0$, ogni autovalore $\lambda$ di $A$ su $\mathbb{C}$ soddisfa $\lambda^k = 0$, quindi il polinomio caratteristico è $t^3$. Per il teorema di Cayley-Hamilton, $A^3 = 0$. Quindi calcolare $A^3$ decide la domanda.
:::

::: solution exr:rice-constant
Con $g$: $\varphi_{g(e)}$ è la costante $0$ se $e \in K$ e non è definita da nessuna parte altrimenti, quindi $g$ riduce $K$ all'insieme. Con Rice: l'insieme è un insieme di indici, contiene $0$ e non contiene $22$, quindi non è decidibile.
:::

::: solution exr:rice-pcp-bound
Dato $b$, un programma deciderebbe il problema: prova tutte le sequenze di al massimo $b(n)$ tessere, che sono in numero finito, e risponde sì se una è una corrispondenza. Questo contraddice il @thm:rice-pcp.
:::

::: solution exr:rice-semi-thue
Usa $T_{M_K}$ dalla dimostrazione del @thm:rice-word-semigroups. Poiché $T_{M_K}$ è deterministica sulle parole con un solo stato, la derivazione in avanti da $[q_0 1^e]$ segue l'esecuzione, quindi $[q_0 1^e] \Rightarrow^* [h]$ esattamente quando $e \in K$.
:::

::: solution exr:rice-satisfiable
$\sigma$ ha un modello esattamente quando $\neg \sigma$ non è valido. Una procedura di decisione per i modelli deciderebbe la validità, in contraddizione con il @thm:rice-church. Se un programma elencasse gli enunciati con un modello, elencerebbe gli enunciati $\sigma$ che non sono validi: quelli con $\neg \sigma$ nella lista. Eseguilo accanto al programma della @prop:henk-listable: ogni $\sigma$ appare in una lista, e questo decide la validità.
:::

::: solution exr:rice-k-complete
Sia $P_c$ il programma che, su $(x, y)$, esegue $\Phi(a, x)$ e restituisce $0$. Sia $f(x) = s^1_1(c, x)$. Allora $P_{f(x)}$ su qualsiasi ingresso si ferma esattamente quando $x \in W_a$, quindi $f(x) \in K \iff x \in A$. $f$ è iniettiva per l'@exr:halt-smn-length.
:::

::: solution exr:rice-rice1953
$\{ e : W_e \in \mathcal{C} \}$ dipende solo da $\varphi_e$, poiché $W_e$ è il suo dominio, quindi è un insieme di indici. Per $\mathcal{C} = \{ \emptyset \}$, l'indice $u = 22$ della funzione vuota appartiene all'insieme $E$, e la dimostrazione dà $K \le_1 \mathbb{N} \setminus E$.
:::

::: solution exr:rice-post1946
Sia $\kappa$ la funzione che sostituisce ogni $c_i$ con $0 1^i$. Ogni parola codificata si spezza in un unico modo in blocchi $0 1^i$, alle sue lettere $0$. Quindi $\kappa(x) = \kappa(y)$ implica $x = y$. Una sequenza è una corrispondenza dell'istanza codificata esattamente quando $\kappa$ della sua parola superiore uguaglia $\kappa$ della sua parola inferiore, quindi esattamente quando è una corrispondenza dell'istanza originale. La codifica è calcolabile, quindi riduce il problema al problema con due lettere.
:::

::: solution exr:rice-compute
1. La corrispondenza $1, 2, 3, 1, 4$ con la parola $abcaaabc$; nessuna corrispondenza con al massimo $30$ tessere tra le prime tre.
2. I blocchi sono $A \sqcup$, $1 B \sqcup$, $A 1 1$, $B \sqcup 1 1$, $A \sqcup 1 1 1$, $1 B 1 1 1$, $1 1 H 1 1$, poi $1 1 H 1$, $1 1 H$, $1 H$ e $H$. I primi sette sono l'esecuzione di $6$ passi, con simboli vuoti aggiunti.
3. $36$ tessere e $102$ lettere: le $50$ lettere con una stella ciascuna, e $\star \$$. La ricerca visita $14\,133$ stati.
4. $12$ passi, attraverso le $13$ parole della @fig:rice-thue.
:::

::: solution exr:rice-lean
```lean
open Nat.Partrec in
theorem out_zero_not_computable :
    ¬ComputablePred fun c : Code => (0 : ℕ) ∈ c.eval 0 := by
  have h := ComputablePred.rice₂ {c : Code | (0 : ℕ) ∈ c.eval 0}
    (fun cf cg e => by simp [e])
  intro hc
  rcases h.1 hc with h0 | h1
  · have : Code.zero ∈ {c : Code | (0 : ℕ) ∈ c.eval 0} := Part.mem_some 0
    rw [h0] at this
    simp at this
  · have : Code.succ ∈ {c : Code | (0 : ℕ) ∈ c.eval 0} := by
      rw [h1]; trivial
    simp [Code.eval] at this
```

L'insieme dei codici è un insieme di indici, quindi `rice₂` dice che è vuoto o è tutto. `Code.zero` restituisce $0$ e vi appartiene, e `Code.succ` restituisce $1$ e non vi appartiene.
:::
