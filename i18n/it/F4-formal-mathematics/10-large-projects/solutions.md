---
title: Soluzioni
source: content/F4-formal-mathematics/10-large-projects/solutions.md
source_hash: "9db94a44"
translator: agent
reviewed_by: ""
---

## Risposte alle verifiche

::: answer chk:blue-history
1. Ha verificato i *Grundlagen der Analysis* di Landau, che costruisce i sistemi numerici dai numeri naturali ai numeri complessi. Ha finito nel 1977, nella sua tesi.
2. HOL Light ha verificato gran parte della dimostrazione. L'elenco dei grafi planari è uscito da un programma, e Nipkow e altri avevano verificato in Isabelle che l'elenco è completo.
3. Primo: una dimostrazione grande richiede una libreria grande, e la libreria spesso vale più del teorema. Secondo: una dimostrazione grande richiede molte persone, e quindi un piano che permetta di condividere il lavoro.
:::

::: answer chk:blue-blueprint
1. I nodi `def:gcd` e `def:prime`.
2. Un ciclo farebbe sì che un nodo dipendesse, attraverso altri nodi, da sé stesso. Allora nessun ordine collocherebbe ogni nodo dopo i nodi che usa, e la dimostrazione di quel nodo sarebbe circolare.
3. Sì. Prendi un nodo la cui dimostrazione usa un lemma enunciato in Lean ma non dimostrato. Per `leanblueprint` la sua dimostrazione è pronta, perché può usare il lemma attraverso il suo `sorry`. In questo capitolo non è pronta finché il lemma non è dimostrato.
:::

::: answer chk:blue-lte
1. La dimostrazione era lunga e delicata, poche persone l'avevano letta per intero, e Scholze aveva piccoli dubbi su di essa. Una dimostrazione formale avrebbe verificato ogni passo, anche i passi che nessun altro aveva letto.
2. Conteneva la parte più difficile della dimostrazione, e si poteva enunciare e dimostrare senza il resto della matematica condensata. Una volta fatto, i dubbi sull'argomento principale erano svaniti.
3. Una parte del lavoro con un enunciato formale esatto. Le persone possono dimostrarla senza sapere come viene usata, e altre possono usarla prima che sia dimostrata.
:::

::: answer chk:blue-pfr
1. Se $A$ è un sottospazio, allora $A + A = A$, quindi $K = 1$ funziona, e $A$ è coperto da un traslato di sé stesso. La congettura dice che gli insiemi vicini a questo caso sono vicini a un sottospazio.
2. La distanza di Ruzsa richiede solo gli enunciati delle leggi dell'entropia. In Lean un lemma si può usare mentre la sua dimostrazione è ancora `sorry`, così il lavoro sulla distanza di Ruzsa poteva iniziare appena questi enunciati erano in Lean.
3. Il cammino più lungo ha 17 nodi. Ogni nodo su di esso può iniziare solo dopo che il nodo precedente è finito, quindi il cammino richiede 17 giorni, con qualsiasi numero di lavoratori.
:::

::: answer chk:blue-flt
1. Se $a^n + b^n = c^n$ e $p$ divide $n$, allora $(a^{n/p})^p + (b^{n/p})^p = (c^{n/p})^p$. Ogni $n \ge 3$ ha un fattore primo $p \ge 3$ oppure è divisibile per 4. I casi $n = 4$ e $n = 3$ sono vecchi teoremi di Fermat ed Eulero, quindi restano solo i primi $p \ge 5$.
2. Significa che il progetto dimostra il teorema in Lean a partire da un elenco di enunciati pubblicati entro la fine del 1989, ed enuncia in Lean questi risultati senza dimostrazioni. Il teorema di Mazur del 1977, un nodo grigio della figura, è un enunciato di questo tipo.
3. Portare gli oggetti principali della teoria dei numeri moderna in Mathlib, in una forma che altri possano usare. Oppure: dare un documento in cui le persone possano seguire la dimostrazione moderna nodo per nodo.
:::

::: answer chk:blue-contribute
1. Il blueprint dice quali nodi sono pronti, su quali nessuno lavora, e qual è la dimostrazione su carta. Senza la dimostrazione su carta, il codice Lean di un nodo è difficile da scrivere.
2. Esegui `#print axioms` sul tuo nodo. Se `sorryAx` è nell'elenco, trova il `sorry`: nella tua dimostrazione, o in un nodo che la tua dimostrazione usa. Se è in un nodo che usi, il tuo nodo va bene, ma l'avviso viene dall'altro nodo.
3. Una pull request piccola è veloce da rivedere, e un errore in essa è facile da trovare. Una grande aspetta più a lungo, e può entrare in conflitto con il lavoro degli altri mentre aspetta.
:::

## Soluzioni

::: solution exr:blue-read-frontier
I nodi pronti sono `prop:divides-rules`, `thm:division-algorithm`, `def:coprime` e `def:prime`: tutti i nodi che usano sono dimostrati. Gli altri aspettano. Il nodo `thm:bezout` aspetta `prop:divides-rules` e `thm:division-algorithm`. Il nodo `lem:div-coprime-divides` aspetta `thm:bezout` e `def:coprime`. Il lemma di Euclide aspetta `lem:div-coprime-divides` e `def:prime`, e `cor:pc-euclid-many` aspetta il lemma di Euclide. Il nodo `prop:ind-prime-product` aspetta `def:prime`, e il teorema fondamentale aspetta `cor:pc-euclid-many` e `prop:ind-prime-product`.
:::

::: solution exr:blue-draw-short
Un blueprint con cinque nodi: `def:divides`; `prop:divides-rules`, che usa `def:divides`; `def:prime`, che usa `def:divides`; `ex:ind-prime-divisor`, ogni $N \ge 2$ ha un divisore primo, che usa `def:prime`; e `thm:infinitely-many-primes`, che usa `prop:divides-rules`, `def:prime` e `ex:ind-prime-divisor`. La dimostrazione del teorema richiede la regola che $q \mid N$ e $q \mid M$ danno $q \mid N - M$, e il fatto che nessun primo divide 1. Entrambi derivano dalle regole e dalla definizione di primo. Un ordine topologico è l'ordine dell'elenco sopra. Il grafo ha sei archi: da `def:divides` a `prop:divides-rules` e a `def:prime`, da `def:prime` a `ex:ind-prime-divisor` e al teorema, e da `prop:divides-rules` e `ex:ind-prime-divisor` al teorema.
:::

::: solution exr:blue-colours
Negli stati di questo capitolo il nodo è enunciato: non è pronto, perché uno dei nodi che usa non è dimostrato, ma il suo enunciato è in Lean. Secondo la regola di `leanblueprint` la dimostrazione può iniziare: entrambi i nodi che usa sono enunciati, e questo basta.
:::

::: solution exr:blue-history-order
La verifica dei *Grundlagen* in Automath (1977). Il teorema dei quattro colori in Coq (2005). Il teorema sull'ordine dispari in Coq (2012). La conclusione di Flyspeck in HOL Light e Isabelle (2014). La conclusione del Liquid Tensor Experiment in Lean 3 (2022). La congettura PFR in Lean 4 (2023).
:::

::: solution exr:blue-write-chapter
Il criterio del nucleo usa solo le definizioni, il teorema rango-nullità usa la teoria della dimensione, e il corollario usa entrambi.

```latex
\begin{theorem}[Rank-nullity]\label{thm:fla-rank-nullity}
  \lean{LinearMap.finrank_range_add_finrank_ker} \leanok
  \uses{def:fla-kernel, def:fla-image}
  If $V$ has finite dimension, then $\dim \operatorname{im} T + \dim \ker T = \dim V$.
\end{theorem}
\begin{proof}
  \leanok \uses{thm:fla-kernel-image-subspaces}
  Extend a basis of the kernel to a basis of $V$.
\end{proof}

\begin{theorem}\label{thm:fla-kernel-injective}
  \lean{LinearMap.ker_eq_bot} \leanok \uses{def:fla-kernel}
  $T$ is injective exactly when $\ker T = \{0\}$.
\end{theorem}
\begin{proof}
  \leanok
  If $T u = T v$, then $u - v$ is in the kernel.
\end{proof}

\begin{corollary}\label{cor:fla-injective-iff-surjective}
  \lean{LinearMap.injective_iff_surjective} \leanok
  An operator of a space of finite dimension is injective exactly when it is surjective.
\end{corollary}
\begin{proof}
  \leanok \uses{thm:fla-rank-nullity, thm:fla-kernel-injective}
  $T$ is injective iff $\dim \ker T = 0$ iff $\dim \operatorname{im} T = \dim V$.
\end{proof}
```

La dimostrazione del teorema rango-nullità nella Sezione 9.6 usa anche l'esistenza dei complementari. In un blueprint completo sarebbe un nodo in più, oppure un nodo `\mathlibok` che punta a Mathlib.
:::

::: solution exr:blue-orders
Il nodo $a$ viene prima di $b$ e $c$, ed entrambi vengono prima di $d$. Quindi senza $e$ ci sono due ordini, $a, b, c, d$ e $a, c, b, d$. Il nodo $e$ può andare in una delle cinque posizioni di un ordine di questo tipo, quindi ci sono $2 \cdot 5 = 10$ ordini. Due di essi iniziano con $e$: $e, a, b, c, d$ ed $e, a, c, b, d$.
:::

::: solution exr:blue-workers-bound
Ogni giorno i lavoratori dimostrano al massimo $k$ nodi, quindi dopo $t$ giorni sono dimostrati al massimo $kt$ nodi. Tutti i $n$ nodi sono dimostrati solo quando $kt \ge n$, cioè $t \ge \lceil n/k \rceil$. Siano $v_1, \dots, v_L$ i nodi di un cammino più lungo, con un arco da $v_i$ a $v_{i+1}$. Il nodo $v_{i+1}$ può iniziare solo in un giorno dopo che $v_i$ è dimostrato, quindi $v_i$ è dimostrato nel giorno $i$ o dopo, e $v_L$ nel giorno $L$ o dopo. Per il grafo PFR il limite è $\max(17, 47) = 47$ per due lavoratori, $\max(17, 24) = 24$ per quattro, e $\max(17, 12) = 17$ per otto. Il programma impiega 47, 24 e 17 giorni, quindi i suoi piani sono i migliori possibili.
:::

::: solution exr:blue-eight-days
Il cammino più lungo è `thm:well-ordering`, `thm:division-algorithm`, `thm:bezout`, `lem:div-coprime-divides`, `thm:euclid-lemma`, `cor:pc-euclid-many` e il teorema fondamentale. In un piano di sette giorni l'$i$-esimo nodo di questo cammino deve essere dimostrato esattamente nel giorno $i$. Quindi `thm:bezout` è dimostrato nel giorno 3, e tutti i nodi che usa sono dimostrati entro il giorno 2: `prop:divides-rules`, `thm:division-algorithm`, `thm:well-ordering`, e con `def:gcd` anche `def:divides`. I nodi `prop:divides-rules` e `def:gcd` usano `def:divides`, quindi `def:divides` è dimostrato nel giorno 1 ed entrambi quei nodi nel giorno 2. Il nodo `thm:division-algorithm` è anch'esso dimostrato nel giorno 2. Sono tre nodi nel giorno 2 per due lavoratori, il che è impossibile. Quindi a due lavoratori servono almeno otto giorni.
:::

::: solution exr:blue-leanblueprint-ready
Tutte le 13 dimostrazioni possono iniziare subito: ogni nodo è enunciato, quindi ogni nodo che una dimostrazione usa è enunciato. A due lavoratori servono $\lceil 13/2 \rceil = 7$ giorni, e a 13 lavoratori basta un giorno. Questo non contraddice l'@exr:blue-workers-bound, perché quel limite suppone che una dimostrazione possa iniziare solo quando i nodi che usa sono dimostrati. Con `sorry` in Lean, una dimostrazione può usare un lemma che non ha ancora una dimostrazione, quindi le catene non impongono più un ordine sul lavoro. Il giorno dell'ultima dimostrazione è il primo giorno in cui l'intero teorema ha una dimostrazione senza `sorry`.
:::

::: solution exr:blue-frontier-run
L'esecuzione di `go test -v` supera i test `TestFTA`, `TestPFR`, `TestFrontierAllAtOnce`, `TestCycle` e `TestParseErrors`. Il test qui sotto dimostra tutti i nodi pronti in ogni giro e controlla le dimensioni delle frontiere.

```go file=examples/F4/blueprint/blueprint_test.go region=rounds
func TestFrontierAllAtOnce(t *testing.T) {
    g := load(t, "pfr.txt")
    done := map[string]bool{}
    var sizes []int
    for len(done) < len(g.Nodes) {
        front := Ready(g, done)
        sizes = append(sizes, len(front))
        for _, v := range front {
            done[v] = true
        }
    }
    want := []int{13, 14, 9, 11, 8, 4, 5, 9, 5, 5, 3, 2, 1, 1, 1, 1, 2}
    if len(sizes) != len(want) {
        t.Fatalf("sizes %v", sizes)
    }
    for i := range want {
        if sizes[i] != want[i] {
            t.Fatalf("sizes %v, want %v", sizes, want)
        }
    }
}
```

Ci sono 17 giri, con frontiere di 13, 14, 9, 11, 8, 4, 5, 9, 5, 5, 3, 2, 1, 1, 1, 1 e 2 nodi. Nel giro $i$ il test dimostra i nodi il cui cammino più lungo che termina in essi ha $i$ nodi, come mostra un'induzione su $i$. Quindi il numero di giri è il numero di nodi su un cammino più lungo, 17.
:::

::: solution exr:blue-ready-lean
Il codice Lean delle soluzioni forma un unico file. Un nodo è pronto quando non è finito e ogni nodo che usa è finito. La prima affermazione segue dalla definizione. Per la seconda, la relazione `uses` non ha cicli su un tipo finito, quindi è ben fondata, e un nodo non finito e minimo per `uses` è pronto.

```lean
namespace F4.Sol

def Ready {α : Type} (uses : α → α → Prop) (done : Set α) (b : α) : Prop :=
  b ∉ done ∧ ∀ a, uses a b → a ∈ done

theorem ready_independent {α : Type} (uses : α → α → Prop) (done : Set α) (a b : α)
    (ha : Ready uses done a) (hb : Ready uses done b) : ¬ uses a b :=
  fun hab => ha.1 (hb.2 a hab)

theorem exists_ready {α : Type} [Finite α] (uses : α → α → Prop)
    (acyclic : ∀ a, ¬ Relation.TransGen uses a a) (done : Set α) (h : ∃ b, b ∉ done) :
    ∃ b, Ready uses done b := by
  have : Std.Irrefl (Relation.TransGen uses) := ⟨acyclic⟩
  have wf : WellFounded uses :=
    (Finite.wellFounded_of_trans_of_irrefl (Relation.TransGen uses)).mono
      (fun _ _ hab => Relation.TransGen.single hab)
  obtain ⟨b, hb, hmin⟩ := wf.has_min doneᶜ h
  refine ⟨b, hb, fun a hab => ?_⟩
  by_contra ha
  exact hmin a ha hab
```

La relazione `Relation.TransGen uses` è transitiva, e `acyclic` dice che è irreflessiva. Su un tipo finito una relazione di questo tipo è ben fondata per `Finite.wellFounded_of_trans_of_irrefl`, e `WellFounded.mono` trasferisce questo a `uses`, che è contenuta in essa. Quindi `WellFounded.has_min` dà un nodo `b` fuori da `done` tale che `b` non usa nessun nodo fuori da `done`. È il cammino della dimostrazione su carta, in una forma che Mathlib ha già pronta.
:::

::: solution exr:blue-two-nodes
La definizione di `IsCoprime a b` è `∃ u v, u * a + v * b = 1`. Moltiplica per `c`: allora `c = a * (u * c) + v * (b * c)`, e `a` divide entrambi i termini.

```lean
theorem coprime_dvd (a b c : ℤ) (hab : IsCoprime a b) (h : a ∣ b * c) : a ∣ c := by
  obtain ⟨u, v, huv⟩ := hab
  have hc : c = a * (u * c) + v * (b * c) := by linear_combination (-c) * huv
  rw [hc]
  exact dvd_add (dvd_mul_right a _) (dvd_mul_of_dvd_right h v)

theorem euclid_lemma (p a b : ℤ) (hp : Irreducible p) (h : p ∣ a * b) :
    p ∣ a ∨ p ∣ b := by
  by_cases ha : p ∣ a
  · exact Or.inl ha
  · exact Or.inr (coprime_dvd p a b ((Irreducible.coprime_iff_not_dvd hp).2 ha) h)

end F4.Sol
```

Il lemma `Irreducible.coprime_iff_not_dvd` dice che un elemento irriducibile `p` è coprimo con `a` esattamente quando non divide `a`. Questi due teoremi sono due nodi del blueprint, e il secondo usa il primo, come dice il suo arco nella @fig:blue-frontier.
:::

::: solution exr:blue-kepler
La dimostrazione del 1998 aveva tre tipi di calcolo: un gran numero di programmi lineari, la verifica di molte disuguaglianze non lineari con l'aritmetica degli intervalli, e l'elenco dei grafi planari «tame». Flyspeck ha verificato le disuguaglianze e i programmi lineari in HOL Light. Per i programmi lineari, un risolutore esterno trovava le risposte, e HOL Light verificava brevi certificati di esse. Nipkow e i suoi coautori hanno verificato l'elenco dei grafi in Isabelle, e le due parti si incontrano in un enunciato su questo elenco. Quindi il risultato si fonda su due sistemi, perché il lavoro sui grafi era avvenuto in Isabelle. Confronta la tua lettura con l'introduzione dell'articolo [@hales2017].
:::

::: solution exr:blue-lte-lessons
Un confine di astrazione è una definizione o un enunciato in Lean che divide il lavoro. Da una parte le persone lo dimostrano, dall'altra le persone lo usano, e nessuna delle due parti ha bisogno dei dettagli dell'altra. Nello sviluppo guidato da una specifica, il team scrive prima l'enunciato formale, come specifica, e la dimostrazione dopo. Nel Capitolo 9, la dimensione `Module.finrank` di Mathlib è un confine di astrazione: la dimostrazione del teorema rango-nullità usa le sue leggi, non la sua definizione. Gli enunciati formali della Sezione 9.1, verificati con `sorry` prima delle loro dimostrazioni, sono un piccolo caso di una specifica che viene prima. Confronta la tua risposta con l'articolo [@commelin2024].
:::
