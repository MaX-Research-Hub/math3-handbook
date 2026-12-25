---
title: Esercizi
source: content/F7-type-theory/07-dependent-types/exercises.md
source_hash: "9f5c06c9"
translator: agent
reviewed_by: ""
---

::: exercise exr:dept-replicate {level=1}
Una funzione $\mathrm{replicate}$ prende $n$ e $a : \mathrm{Nat}$ e restituisce il vettore di lunghezza $n$ con tutte le componenti uguali ad $a$. Scrivi il suo tipo Π e usa $\Pi\mathrm{E}$ due volte per trovare il tipo di $\mathrm{replicate}\,(\mathrm{succ}\,\mathrm{zero})\,\mathrm{zero}$.
:::

::: exercise exr:dept-arrow {level=1}
Quali di questi tipi Π sono frecce? Scrivi ciascuna freccia nella forma $A \to B$.

1. $\Pi n{:}\mathrm{Nat}.\,\mathrm{Vec}\,n$.
2. $\Pi n{:}\mathrm{Nat}.\,\mathrm{Nat}$.
3. $\Pi v{:}\mathrm{Vec}\,\mathrm{zero}.\,\mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero})$.
4. $\Pi A{:}\mathrm{Type}.\,A \to A$.
:::

::: exercise exr:dept-pair-projections {level=1}
Sia $p = (\mathrm{succ}\,\mathrm{zero}, \mathrm{cons}\,\mathrm{zero}\,\mathrm{zero}\,\mathrm{nil}) : \Sigma n{:}\mathrm{Nat}.\,\mathrm{Vec}\,n$. Trova i tipi di $\mathrm{fst}\,p$ e $\mathrm{snd}\,p$ e dimostra che il secondo è convertibile con $\mathrm{Vec}\,(\mathrm{succ}\,\mathrm{zero})$.
:::

::: exercise exr:dept-corner {level=1}
Nel contesto $A : *$, indica il tipo di ciascun termine e il vertice più piccolo in cui ne ha uno.

1. $\lambda F{:}* \to *.\,\lambda X{:}*.\,F\,(F\,X)$.
2. $\lambda P{:}A \to *.\,\lambda x{:}A.\,P\,x \to P\,x$.
3. $\lambda X{:}*.\,\lambda Y{:}*.\,\Pi Z{:}*.\,(X \to Y \to Z) \to Z$.
:::

::: exercise exr:dept-elim-from-proj {level=2}
Aggiungi la regola η $p \equiv (\mathrm{fst}\,p, \mathrm{snd}\,p)$ alla somma forte. Mostra che $c[x := \mathrm{fst}\,p, y := \mathrm{snd}\,p]$ ha allora il tipo di $\Sigma\mathrm{E}$ e soddisfa la sua regola di calcolo. Perché è necessaria la regola η?
:::

::: exercise exr:dept-place {level=2}
Colloca il Sistema F, $F\omega$ (Sistema F con operatori di tipo) e la LF, il quadro logico, nel λ-cubo. Per ciascuno, dai un termine che ha un tipo in quel vertice e in nessun vertice più piccolo.
:::

::: exercise exr:dept-conversion {level=2}
Mostra con le regole dell'@eq:dept-infer e dell'@eq:dept-check che $\mathrm{cons}\,(\mathrm{succ}\,\mathrm{zero})\,\mathrm{zero}\,(\mathrm{cons}\,\mathrm{zero}\,\mathrm{zero}\,\mathrm{nil})$ viene accettato rispetto a $\mathrm{Vec}\,((\lambda m.\,\mathrm{succ}\,m : \mathrm{Nat} \to \mathrm{Nat})\,(\mathrm{succ}\,\mathrm{zero}))$. In quale cambio di modalità i due tipi sono scritti in modo diverso?
:::

::: exercise exr:dept-exists-snd {level=2}
1. Una seconda proiezione di $\exists x{:}A.\,P\,x$ avrebbe tipo $P\,w$ per un termine $w$ di $A$ costruito dalla dimostrazione $h$, con $w = n$ quando $h$ è $\langle n, q\rangle$. Usa la @prop:dept-exists per mostrare che per $A = \mathrm{Nat}$ in generale un $w$ così non esiste.
2. In Lean, `fun h : ∃ n : Nat, n > 2 => match h with | ⟨n, _⟩ => n` viene rifiutato. Quale regola della @sec:dept-sigma applica il messaggio di errore?
3. Mostra che un uso del testimone dentro una dimostrazione è consentito: dai una dimostrazione in Lean di `(∃ n : Nat, n > 2) → ∃ n : Nat, n > 1`.
:::

::: exercise exr:dept-leibniz {level=2}
Dimostra la simmetria dell'uguaglianza di Leibniz: dai un termine di $\Pi A{:}*.\,\Pi x\,y{:}A.\,\mathrm{Eq}\,A\,x\,y \to \mathrm{Eq}\,A\,y\,x$, con $\mathrm{Eq}$ come nell'@eq:dept-leibniz, e verificane il tipo.
:::

::: exercise exr:dept-nbe-hand {level=2}
Esegui a mano l'@alg:dept-nbe su $(\lambda x\,y.\,x)\,y$, con $y$ libera. Scrivi il valore, la chiamata che fa la rilettura e il risultato. Perché la variabile legata deve essere rinominata?
:::

::: exercise exr:dept-compute {level=2}
Esegui il comando `dept -check` di `examples/F7/dept` sull'esempio Π $\lambda n\,v.\,\mathrm{cons}\,n\,\mathrm{zero}\,v$ rispetto a $\Pi n{:}\mathrm{Nat}.\,\mathrm{Vec}\,n \to \mathrm{Vec}\,(\mathrm{succ}\,n)$ e sull'esempio Σ $(\mathrm{one}, \mathrm{cons}\,\mathrm{zero}\,\mathrm{zero}\,\mathrm{nil})$ rispetto a $\Sigma n{:}\mathrm{Nat}.\,\mathrm{Vec}\,n$. Conta le righe di ciascuna modalità. In quale passo di conversione dell'esempio Σ il tipo è cambiato prima del confronto, e con quale regola?
:::

::: exercise exr:dept-sr-sigma {level=3}
Estendi la conservazione del tipo (@thm:dept-subject-reduction) alle regole di proiezione della somma forte, nel sistema del verificatore. Enuncia i casi di generazione e di iniettività per Σ che usi.
:::

::: exercise exr:dept-decidable-go {level=3}
Dimostra che `conv` risponde sì sui valori di due tipi tipati $A$ e $B$ esattamente quando $A \equiv B$. Poi dai un termine non tipato in forma normale su cui `Normalize` non termina e indica il passo della dimostrazione che non vale più.
:::

::: exercise exr:dept-bidir-annotate {level=3}
Sia $\Gamma \vdash t : A$ nel sistema del verificatore, con $t$ non normale. Annota ogni λ applicata e ogni coppia proiettata con il rispettivo tipo, poi rimuovi i domini di tutte le λ. Dimostra che il risultato viene accettato rispetto ad $A$.
:::

::: exercise exr:dept-fomega {level=3}
Estendi la @prop:dept-system-f a $F\omega$: traduci i suoi tipi di genere, tipi e termini in $\lambda\omega$ e dimostra che la tipizzazione è conservata.
:::

::: exercise exr:dept-coquand1988 {level=4 source=coquand1988}
Secondo Coquand e Huet. Lavora in $\lambda C$ e usa il @thm:dept-coc-sn.

1. Mostra che nessun termine chiuso normale ha tipo $\bot = \Pi C{:}*.\,C$ e concludi che $\lambda C$ è coerente.
2. Trova tutti i termini chiusi in forma normale del tipo $\Pi X{:}*.\,X \to X$.
:::

::: exercise exr:dept-barendregt1992 {level=4 source=barendregt1992}
Secondo Barendregt. Definisci un'applicazione $|\cdot|$ da $\lambda P$ a $\lambda{\to}$ che elimina la dipendenza dei tipi dai termini. Una variabile $P$ di un genere diventa una variabile di tipo, $|P\,t| = |P|$, $|\lambda x{:}A.B| = |B|$ per una famiglia, $|\Pi x{:}A.B| = |A| \to |B|$, e sui termini $|\lambda x{:}A.t| = \lambda x{:}|A|.\,|t|$ e $|t\,u| = |t|\,|u|$.

1. Mostra che $A \equiv B$ per due tipi $A$ e $B$ implica $|A| = |B|$.
2. Mostra che $\Gamma \vdash t : A$ con $A$ un tipo implica $|\Gamma| \vdash |t| : |A|$, dove $|\Gamma|$ mantiene le variabili di termine con i tipi cancellati.
3. Mostra che un passo β su un redex di termini va in un passo β, e dai un passo β che non va in nessun passo.
:::

::: exercise exr:dept-lean-sigma {level=2 lean=true}
Sia `p : (n : Nat) × Fin (n + 1)` uguale a `⟨3, 2⟩`. Dimostra in Lean con `rfl` che `p.fst = 3` e `p.snd = 2`. Perché il secondo enunciato è ben formato, e che tipo prende il numerale `2`?
:::

::: lean exr:dept-lean-sigma
:::
