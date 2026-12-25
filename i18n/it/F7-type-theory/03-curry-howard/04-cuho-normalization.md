---
title: Normalizzazione delle dimostrazioni
source: content/F7-type-theory/03-curry-howard/04-cuho-normalization.md
source_hash: "51a7dba6"
translator: agent
reviewed_by: ""
---

Una derivazione può dimostrare una formula per una via indiretta: introduce un connettivo e subito dopo lo smonta. Questa sezione chiama un passo del genere una *deviazione* e mostra che eliminare una deviazione è un passo di riduzione del termine di prova. Usa poi i teoremi di normalizzazione del Capitolo 2 per dimostrare che ogni derivazione può essere resa priva di deviazioni. Una derivazione priva di deviazioni usa solo sottoformule di ciò che dimostra, e ne seguono tre fatti: la logica intuizionistica è coerente, ha la proprietà della disgiunzione e la ricerca della @sec:cuho-inhabitation può esaminare solo termini in forma normale.

## Deviazioni

Considera una derivazione che termina con ${\to}\mathrm{E}$ la cui premessa principale $A \to B$ è stata derivata per ${\to}\mathrm{I}$. La premessa $A \to B$ viene da una derivazione $D$ di $B$ dall'ipotesi $A$ con etichetta $n$, e la premessa $A$ da una derivazione $E$. Lo stesso $B$ si può derivare senza le due regole e senza questa occorrenza di $A \to B$: in $D$, metti una copia di $E$ al posto di ogni foglia $A$ con etichetta $n$. Come termini, la prima derivazione è $(\lambda x_n{:}A.M) N$ e la seconda è $M[x_n := N]$, quindi la modifica è un passo $\beta$.

Gli altri connettivi hanno deviazioni dello stesso tipo, e ce ne sono altri due tipi, dovuti a $\bot$ e a $\vee$. Nella notazione dei termini, un'*eliminazione* è un termine di una delle forme $M N$, $\operatorname{fst} M$, $\operatorname{snd} M$, $\operatorname{case} M \operatorname{of} \operatorname{inl} x \Rightarrow N_1 \mid \operatorname{inr} y \Rightarrow N_2$ e $\operatorname{abort}_A M$, e $M$ è la sua *parte principale*. È il termine della premessa principale della regola. Un'*introduzione* è un termine di una delle forme $\lambda x{:}A.M$, $\langle M, N \rangle$, $\operatorname{inl}_B M$ e $\operatorname{inr}_A M$. La scrittura $E[M]$ per un'eliminazione di parte principale $M$ dice che cosa l'eliminazione fa a $M$: per esempio, $E[M] = M N$ oppure $E[M] = \operatorname{fst} M$.

::: definition def:cuho-detour (Deviazione)
Una **deviazione** in un termine di prova è un sottotermine di uno dei tre tipi seguenti, e ogni tipo ha un ridotto.

1. Un'eliminazione la cui parte principale è un'introduzione dello stesso connettivo. I ridotti sono
$$ (\lambda x{:}A.M) N \to M[x := N], \qquad \operatorname{fst} \langle M, N \rangle \to M, \qquad \operatorname{snd} \langle M, N \rangle \to N, $$
$$ \operatorname{case} (\operatorname{inl}_B M) \operatorname{of} \operatorname{inl} x \Rightarrow N_1 \mid \operatorname{inr} y \Rightarrow N_2 \to N_1[x := M], $$
e analogamente per $\operatorname{inr}_A M$ con $N_2[y := M]$. Li chiamiamo deviazioni dei tipi $\to$, $\wedge$ e $\vee$.
2. Un'eliminazione $E[\operatorname{abort}_B M]$ la cui parte principale è un abort, del tipo $\bot$. Se $E[\operatorname{abort}_B M]$ ha tipo $C$, il suo ridotto è $\operatorname{abort}_C M$.
3. Un'eliminazione $E[\operatorname{case} M \operatorname{of} \operatorname{inl} x \Rightarrow N_1 \mid \operatorname{inr} y \Rightarrow N_2]$ la cui parte principale è un case, del tipo $\vee\mathrm{c}$. Il suo ridotto è $\operatorname{case} M \operatorname{of} \operatorname{inl} x \Rightarrow E[N_1] \mid \operatorname{inr} y \Rightarrow E[N_2]$, con $x$ e $y$ prima rinominate se sono libere in $E$.

Un passo $M \to M'$ sostituisce una deviazione in $M$ con il suo ridotto. Un termine di prova è *normale* se non ha deviazioni. Una derivazione ha una deviazione, o è normale, quando lo è il suo termine di prova.
:::

::: lean def:cuho-detour
:::

I passi del terzo tipo sono le *conversioni di commutazione*. Una derivazione con ${\vee}\mathrm{E}$ deriva $C$ due volte, una in ogni ramo, e può poi eliminare $C$ sotto la regola. La conversione sposta l'eliminazione verso l'alto nei due rami, dove può incontrare l'introduzione di $C$ e formare una deviazione del primo tipo. Senza questi passi, un termine in forma normale potrebbe comunque introdurre un connettivo in un ramo di un case ed eliminarlo sotto il case, e la proprietà della sottoformula, più avanti, non varrebbe.

Ogni passo mantiene il tipo. Per il primo tipo la dimostrazione è quella del @thm:stlc-subject-reduction con il lemma di sostituzione (@prop:stlc-substitution). Per gli altri due tipi il ridotto riceve il tipo dalle stesse regole del termine, in un altro ordine. Quindi, per il @thm:cuho-curry-howard, un passo trasforma una derivazione di $A$ in un'altra derivazione di $A$ dalle stesse ipotesi aperte o da meno di esse.

La @fig:cuho-detour mostra una deviazione del tipo $\wedge$. La derivazione forma la coppia $\langle \operatorname{snd} x_1, \operatorname{fst} x_1 \rangle$ di $q \wedge p$ e ne prende la prima componente, che è $\operatorname{snd} x_1$. La derivazione normale prende direttamente la seconda componente di $x_1$.

::: figure fig:cuho-detour {fig=f7-cuho-detour width=1.0}
Una deviazione e la sua eliminazione. A sinistra, la derivazione di $p \wedge q \to q$ con termine di prova $\lambda x_1{:}p \wedge q.\operatorname{fst} \langle \operatorname{snd} x_1, \operatorname{fst} x_1 \rangle$: la regola ${\wedge}\mathrm{I}$ forma $q \wedge p$, e la regola ${\wedge}\mathrm{E}$ sotto di essa prende di nuovo $q$. Le due regole della deviazione sono segnate. A destra, la derivazione normale dopo un passo, con termine di prova $\lambda x_1{:}p \wedge q.\operatorname{snd} x_1$; il ramo che derivava $p$ è sparito.
:::

## Il normalizzatore

Il normalizzatore contrae la deviazione più a sinistra e più esterno finché non resta nessuna deviazione, come fa il riduttore del Capitolo 1 con i redex $\beta$, e stampa il tipo di ogni deviazione.

::: algorithm alg:cuho-normalize (Normalizzare un termine di prova)
Ingressi: un termine di prova $M$ con $\Gamma \vdash M : A$, e un limite sul numero di passi. Uscita: i termini di una riduzione da $M$, con il tipo di ogni passo.

1. Se $M$ è una deviazione, sostituiscila con il suo ridotto, come nella @def:cuho-detour; il ridotto del tipo $\bot$ usa il tipo di $M$, che il contesto $\Gamma$ fornisce.
2. Altrimenti, trova la deviazione più a sinistra e più esterno nelle parti di $M$, con $\Gamma$ esteso con la variabile legata quando la ricerca scende sotto una $\lambda$ o entra in un ramo di un case, e sostituiscila.
3. Ripeti finché non c'è nessuna deviazione, o finché non si raggiunge il limite.
:::

::: lean alg:cuho-normalize
:::

```go file=examples/F7/cuho/normalize.go region=cuho-detour
// contract gives the reduct of m if m is a detour, with the kind of the detour: an introduction followed by the
// elimination of the same connective (→, ∧, ∨), an elimination of the conclusion of ⊥E (⊥), or an elimination of
// the conclusion of ∨E (∨c, a commuting conversion). The context g gives the types of the free variables.
func contract(g Context, m *Term) (*Term, string) {
    if !elim(m) {
        return nil, ""
    }
    p := m.M
    switch {
    case m.Kind == App && p.Kind == Lam:
        return Subst(p.M, p.X, m.N), "→"
    case m.Kind == Fst && p.Kind == Pair:
        return p.M, "∧"
    case m.Kind == Snd && p.Kind == Pair:
        return p.N, "∧"
    case m.Kind == Case && p.Kind == Inl:
        return Subst(m.N, m.X, p.M), "∨"
    case m.Kind == Case && p.Kind == Inr:
        return Subst(m.P, m.Y, p.M), "∨"
    case p.Kind == Abort:
        a, err := TypeOf(g, m)
        if err != nil {
            panic(err)
        }
        return &Term{Kind: Abort, T: a, M: p.M}, "⊥"
    case p.Kind == Case:
        // E[case M of inl x ⇒ N | inr y ⇒ P] becomes case M of inl x ⇒ E[N] | inr y ⇒ E[P]; x and y are renamed
        // first if E has them free.
        avoid := FreeVars(m)
        c := *p
        if avoid[c.X] {
            z := fresh(c.X, avoid)
            c.N, c.X = Subst(c.N, c.X, Va(z)), z
        }
        if avoid[c.Y] {
            z := fresh(c.Y, avoid)
            c.P, c.Y = Subst(c.P, c.Y, Va(z)), z
        }
        e1, e2 := *m, *m
        e1.M, e2.M = c.N, c.P
        c.N, c.P = &e1, &e2
        return &c, "∨c"
    }
    return nil, ""
}

// Step contracts the leftmost outermost detour of m. It gives the reduct, the kind of the detour and its path, a
// string of 1, 2 and 3 for the parts M, N and P; ok is false if m is normal.
func Step(g Context, m *Term) (r *Term, kind, path string, ok bool) {
    if r, kind := contract(g, m); r != nil {
        return r, kind, "", true
    }
    parts := []**Term{&m.M, &m.N, &m.P}
    for i, q := range parts {
        if *q == nil {
            continue
        }
        h := g
        switch {
        case m.Kind == Lam && i == 0:
            h = g.extend(m.X, m.T)
        case m.Kind == Case && i > 0:
            s, err := TypeOf(g, m.M)
            if err != nil {
                panic(err)
            }
            if i == 1 {
                h = g.extend(m.X, s.A)
            } else {
                h = g.extend(m.Y, s.B)
            }
        }
        if s, kind, path, ok := Step(h, *q); ok {
            c := *m
            *([]**Term{&c.M, &c.N, &c.P}[i]) = s
            return &c, kind, fmt.Sprint(i+1) + path, true
        }
    }
    return m, "", "", false
}

// Normalize contracts detours, leftmost outermost first, until none is left or limit steps are done. It gives the
// terms of the reduction and the kinds of the steps.
func Normalize(g Context, m *Term, limit int) ([]*Term, []string, bool) {
    terms, kinds := []*Term{m}, []string{}
    for len(kinds) < limit {
        r, kind, _, ok := Step(g, m)
        if !ok {
            return terms, kinds, true
        }
        m = r
        terms, kinds = append(terms, m), append(kinds, kind)
    }
    return terms, kinds, false
}
```

`ExampleTrace` stampa due riduzioni. La prima ha una deviazione del tipo $\to$ e una del tipo $\wedge$. La seconda inizia con una conversione di commutazione, che produce due deviazioni del tipo $\to$ da un'unica applicazione a un case:

```text
0  → detour   λz:p ∧ (p → q).(λx:p.snd z x) (fst ⟨fst z, snd z⟩)
1  ∧ detour   λz:p ∧ (p → q).snd z (fst ⟨fst z, snd z⟩)
2  normal     λz:p ∧ (p → q).snd z (fst z)
0  ∨c detour  λz:p ∨ p.λw:q.(case z of inl x ⇒ λv:q.⟨x, v⟩ | inr y ⇒ λv:q.⟨y, w⟩) w
1  → detour   λz:p ∨ p.λw:q.case z of inl x ⇒ (λv:q.⟨x, v⟩) w | inr y ⇒ (λv:q.⟨y, w⟩) w
2  → detour   λz:p ∨ p.λw:q.case z of inl x ⇒ ⟨x, w⟩ | inr y ⇒ (λv:q.⟨y, w⟩) w
3  normal     λz:p ∨ p.λw:q.case z of inl x ⇒ ⟨x, w⟩ | inr y ⇒ ⟨y, w⟩
```

## Normalizzazione

::: theorem thm:cuho-normalization (Normalizzazione delle dimostrazioni)
1. Nel frammento senza $\vee$, ogni termine di prova è fortemente normalizzante: non esiste una sequenza infinita di passi a partire da esso.
2. Ogni termine di prova ha una forma normale: qualche sequenza di passi a partire da esso termina in un termine in forma normale [@prawitz1965].
:::

::: lean thm:cuho-normalization
:::

Dimostriamo la parte 1; per la parte 2 rimandiamo a Prawitz.

::: proof
La parte 1 è la dimostrazione di Tait del @thm:stlc-strong-normalization con i prodotti dell'@exr:stlc-products, con due modifiche per $\bot$. Sia $\mathrm{Red}_\bot = \mathrm{SN}$, come per un atomo, e chiamiamo un termine *neutro* se non è un'astrazione, non è una coppia e non è un abort. Le dimostrazioni di CR1, CR2 e CR3 per $A \to B$ e per $A \wedge B$ funzionano allora come prima. Nel caso di CR3, un'applicazione $M N$ o una proiezione $\operatorname{fst} M$ di un $M$ neutro non ha passi alla radice. Infatti solo un'introduzione o un abort in testa crea una deviazione alla radice. Le variabili sono neutre e quindi riducibili, come prima. Resta da aggiungere il caso ${\bot}\mathrm{E}$ al @thm:stlc-tait: se $M = \operatorname{abort}_A P$ con $\Gamma \vdash P : \bot$, allora $P[\vec{x} := \vec{N}] \in \mathrm{Red}_\bot = \mathrm{SN}$ per ipotesi induttiva, e il @lem:cuho-abort dà $M[\vec{x} := \vec{N}] \in \mathrm{Red}_A$. Allora ogni termine è riducibile, e quindi in SN per CR1.

La parte 2 è il teorema di normalizzazione di Prawitz per la deduzione naturale intuizionistica, che include le conversioni di commutazione. Prawitz elimina a ogni stadio una deviazione di grado massimo, come nella dimostrazione di Turing del @thm:stlc-weak-normalization. Per contare le conversioni di commutazione misura catene di conclusioni di ${\vee}\mathrm{E}$, chiamate segmenti, invece di singole formule [@prawitz1965].
:::

::: lemma lem:cuho-abort (L'abort di un termine normalizzante è riducibile)
Nel frammento senza $\vee$, se $P \in \mathrm{SN}$ ha tipo $\bot$, allora $\operatorname{abort}_A P \in \mathrm{Red}_A$ per ogni formula $A$.
:::

::: proof
Per induzione su $A$. Un ridotto di un passo di $\operatorname{abort}_A P$ è $\operatorname{abort}_A P'$ con $P \to P'$, oppure $\operatorname{abort}_A Q$ se $P = \operatorname{abort}_\bot Q$, cioè una deviazione del tipo $\bot$ alla radice. In entrambi i casi il nuovo termine $P'$ o $Q$ ha una coppia $(\nu, |\cdot|)$ più piccola, nell'ordine che guarda prima $\nu$ e poi la dimensione, poiché $\nu(Q) \le \nu(P)$ e $Q$ è più piccolo di $P$.

Se $A$ è un atomo o $\bot$, dobbiamo mostrare $\operatorname{abort}_A P \in \mathrm{SN}$. Per induzione sulla coppia di $P$, ogni ridotto in un passo è in SN, quindi $\operatorname{abort}_A P$ è in SN.

Se $A = B \to C$, sia $N \in \mathrm{Red}_B$; mostriamo $(\operatorname{abort}_A P) N \in \mathrm{Red}_C$ per CR3 per $C$, poiché questa applicazione è neutra. Qui $N \in \mathrm{SN}$ per CR1, e procediamo per induzione su $\nu(N)$ e sulla coppia di $P$. I suoi ridotti in un passo sono di due tipi. Il ridotto $\operatorname{abort}_C P$ della deviazione alla radice è in $\mathrm{Red}_C$ per ipotesi induttiva sul tipo. I termini $(\operatorname{abort}_A P') N$, $(\operatorname{abort}_A Q) N$ e $(\operatorname{abort}_A P) N'$ sono in $\mathrm{Red}_C$ per induzione su $\nu(N)$ e sulla coppia di $P$, con CR2 per $N'$. Se $A = B \wedge C$, lo stesso ragionamento vale per $\operatorname{fst} (\operatorname{abort}_A P)$ e $\operatorname{snd} (\operatorname{abort}_A P)$.
:::

::: lean lem:cuho-abort
:::

Le conversioni di commutazione sono il motivo per cui il teorema è diviso in due parti. La normalizzazione forte vale anche con esse, ma la dimostrazione richiede più del metodo di Tait come presentato nel Capitolo 2. I termini riducibili di $A \vee B$ devono essere definiti attraverso i termini case che li smontano, e Girard dà la dimostrazione in questa forma [@girard1989].

## La forma di un termine in forma normale

Scrivi $S$ per una *spina*, una variabile seguita da una lista di eliminazioni che non sono né case né abort:
$$ S ::= x \mid S N \mid \operatorname{fst} S \mid \operatorname{snd} S. $$
In $S = x\,E_1 \cdots E_k$, la variabile $x$ è la *testa* della spina.

::: lemma lem:cuho-normal-shape (Forma dei termini in forma normale)
Ogni termine di prova normale è di una delle forme
$$ N ::= \lambda x{:}A.N \mid \langle N, N \rangle \mid \operatorname{inl}_B N \mid \operatorname{inr}_A N \mid S \mid \operatorname{abort}_A S \mid \operatorname{case} S \operatorname{of} \operatorname{inl} x \Rightarrow N \mid \operatorname{inr} y \Rightarrow N, $$
dove gli argomenti $N$ nelle spine sono anch'essi normali.
:::

::: proof
Per induzione sul termine in forma normale $M$. Se $M$ è una variabile o un'introduzione, ha una delle forme, e le sue parti sono normali. Se $M$ è un'eliminazione, la sua parte principale $P$ è normale. Non è un'introduzione, altrimenti $M$ sarebbe una deviazione del primo tipo (un termine tipato non può eliminare un'introduzione di un altro connettivo). Non è un abort né un case, altrimenti $M$ sarebbe una deviazione del secondo o terzo tipo. Quindi per ipotesi induttiva $P$ è una spina, e $M$ è una spina più lunga, oppure $\operatorname{abort}_A P$, oppure un case su $P$.
:::

::: lean lem:cuho-normal-shape
:::

## La proprietà della sottoformula

::: theorem thm:cuho-subformula (Proprietà della sottoformula)
Sia $\Gamma \vdash N : A$ con $N$ normale. Allora il tipo di ogni sottotermine di $N$, nel contesto in cui compare, è una sottoformula di $A$ o di una formula di $\Gamma$. In particolare ogni formula in una derivazione normale di $A$ è una sottoformula di $A$ o di un'ipotesi aperta.
:::

::: lean thm:cuho-subformula
:::

Così i termini in forma normale hanno la **proprietà della sottoformula**: una derivazione normale non usa nessuna formula che non sia parte della sua conclusione o delle sue ipotesi aperte. Le [[subformula|sottoformule]] sono quelle di F2: l'insieme $\operatorname{Sub}(A)$ contiene $A$ e, se $A$ è $B \wedge C$, $B \vee C$ oppure $B \to C$, contiene gli insiemi $\operatorname{Sub}(B)$ e $\operatorname{Sub}(C)$.

::: proof
Dimostriamo prima che, per una spina $S$ con $\Gamma \vdash S : B$, $B$ è una sottoformula del tipo della testa di $S$. Procediamo per induzione su $S$: il tipo di $S N$ è il lato destro del tipo di $S$, e il tipo di $\operatorname{fst} S$ o $\operatorname{snd} S$ è una metà del tipo di $S$.

Ora dimostriamo il teorema per induzione su $N$, usando le forme del @lem:cuho-normal-shape. Se $N = \lambda x{:}B.N_1$ con $A = B \to C$, i tipi in $N_1$ sono, per ipotesi induttiva, sottoformule di $C$, di $B$ o di $\Gamma$, e $B$ e $C$ sono sottoformule di $A$. Per le coppie e le iniezioni vale lo stesso. Se $N$ è una spina $x\,E_1 \cdots E_k$, la testa ha tipo $\Gamma(x)$, e ogni prefisso $x\,E_1 \cdots E_i$ ha come tipo una sottoformula di $\Gamma(x)$. Un argomento $N_i$ in $E_i$ ha come tipo il lato sinistro $D$ del tipo $D \to D'$ del prefisso che lo precede. Per ipotesi induttiva i tipi in $N_i$ sono sottoformule di $D$ o di $\Gamma$, e $D$ è una sottoformula di $\Gamma(x)$. Se $N = \operatorname{abort}_A S$, i tipi in $S$ sono sottoformule di $\Gamma$ per il caso della spina, e il tipo di $N$ è $A$ stesso. Se $N = \operatorname{case} S \operatorname{of} \operatorname{inl} x \Rightarrow N_1 \mid \operatorname{inr} y \Rightarrow N_2$, allora $S$ ha tipo $B \vee C$ in $\operatorname{Sub}$ di una formula di $\Gamma$. I tipi in $N_1$ sono sottoformule di $A$, di $B$ o di $\Gamma$ per ipotesi induttiva, e $B$ è una sottoformula di $B \vee C$. Lo stesso vale per $N_2$.
:::

La dimostrazione usa la forma normale in un punto: nel caso della spina, il tipo viene dalla testa, non dalla conclusione. La derivazione della @fig:cuho-detour mostra che la proprietà non vale per una derivazione con una deviazione del primo tipo: $q \wedge p$ non è una sottoformula di $p \wedge q \to q$, benché $p$ e $q$ lo siano.

## Coerenza e proprietà della disgiunzione

::: proposition prop:cuho-consistency (Coerenza)
Non esiste un termine di prova chiuso di $\bot$. Quindi $\nvdash_{\mathrm{i}} \bot$: la logica intuizionistica è coerente.
:::

::: proof
Sia $\vdash M : \bot$. Per il @thm:cuho-normalization, $M$ ha una forma normale $N$, e $\vdash N : \bot$. Per il @lem:cuho-normal-shape, $N$ è un'introduzione, una spina, un abort di una spina o un case su una spina. Non è un'introduzione, perché nessuna introduzione ha tipo $\bot$. Nelle altre tre forme, $N$ è $S$, $\operatorname{abort}_\bot S$ o un case su $S$, per una spina $S$ che non sta dentro una $\lambda$ né in un ramo di $N$. La testa di $S$ è una variabile, e poiché $S$ non è sotto alcun legatore di $N$, la testa è libera in $N$. Quindi $N$ non è chiuso: contraddizione.
:::

::: lean prop:cuho-consistency
:::

::: proposition prop:cuho-disjunction (Proprietà della disgiunzione)
Se $\vdash_{\mathrm{i}} A \vee B$, allora $\vdash_{\mathrm{i}} A$ oppure $\vdash_{\mathrm{i}} B$.
:::

::: proof
Prendiamo un termine chiuso di $A \vee B$ e la sua forma normale $N$. Come nella dimostrazione precedente, $N$ non è una spina, un abort né un case, poiché questi hanno una variabile libera. Quindi $N$ è un'introduzione di tipo $A \vee B$, cioè $\operatorname{inl}_B N_1$ con $\vdash N_1 : A$ oppure $\operatorname{inr}_A N_2$ con $\vdash N_2 : B$. Per il @thm:cuho-curry-howard, $\vdash_{\mathrm{i}} A$ nel primo caso e $\vdash_{\mathrm{i}} B$ nel secondo.
:::

::: lean prop:cuho-disjunction
:::

La **proprietà della disgiunzione** è la lettura BHK di $\vee$ che diventa vera: una dimostrazione di $A \vee B$ indica quale lato vale, e la forma normale della dimostrazione mostra quale. La logica classica non ce l'ha: in logica classica $\vdash p \vee \neg p$, ma né $p$ né $\neg p$ sono derivabili, poiché ciascuno è falso sotto una valutazione.

La dimostrazione fornisce anche un metodo: per trovare quale lato di una dimostrazione chiusa di $A \vee B$ vale, normalizzala ed esamina il costruttore più esterno.

::: check chk:cuho-normalization
1. Che tipo di deviazione è $\operatorname{snd} (\operatorname{abort}_{p \wedge q} f)$, e qual è il suo ridotto?
2. Normalizza $\lambda a{:}p.\lambda b{:}q.(\lambda x{:}p \wedge q.\langle \operatorname{snd} x, \operatorname{fst} x \rangle) \langle a, b \rangle$, e indica il tipo di ogni passo.
3. Il termine $\lambda x{:}p \vee q.\operatorname{case} x \operatorname{of} \operatorname{inl} y \Rightarrow \operatorname{inr}_q y \mid \operatorname{inr} z \Rightarrow \operatorname{inl}_p z$ è normale? $\operatorname{case} x \operatorname{of} \operatorname{inl} y \Rightarrow y \mid \operatorname{inr} z \Rightarrow z$ nel contesto $x : p \vee p$ è normale?
:::
