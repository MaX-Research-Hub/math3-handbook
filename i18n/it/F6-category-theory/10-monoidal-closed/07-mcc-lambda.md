---
title: Categorie cartesiane chiuse e lambda-calcolo
source: content/F6-category-theory/10-monoidal-closed/07-mcc-lambda.md
source_hash: "f60535d2"
translator: agent
reviewed_by: ""
---

Un programma che somma due numeri è un termine $x + y$ con due variabili libere. Il $\lambda$-calcolo con tipi semplici scrive termini di questo tipo e forma funzioni da essi mediante astrazione $\lambda$. Questa sezione legge ogni termine con variabili libere come un morfismo di una categoria cartesiana chiusa e ogni astrazione come una trasposta.

## Tipi e termini

Fissa un insieme di tipi base $o, o', \dots$. I tipi sono costruiti da essi mediante tre regole: $1$ è un tipo e, per tipi $A$ e $B$, il prodotto $A \times B$ e il tipo funzione $A \to B$ sono tipi. Un contesto $\Gamma = x_1 : A_1, \dots, x_n : A_n$ elenca variabili distinte con i loro tipi. I termini e i loro tipi derivano da queste regole, dove $\Gamma \vdash t : B$ significa «$t$ ha tipo $B$ nel contesto $\Gamma$».

1. Ogni $x_i$ ha tipo $A_i$ e la coppia vuota $\langle\rangle$ ha tipo $1$.
2. Se $s : A$ e $t : B$, allora $\langle s, t \rangle : A \times B$. Se $t : A \times B$, allora $\operatorname{fst} t : A$ e $\operatorname{snd} t : B$.
3. Se $s : A \to B$ e $t : A$, allora l'applicazione $s \, t$ ha tipo $B$.
4. Se $\Gamma, x : A \vdash t : B$, allora $\Gamma \vdash \lambda x. t : A \to B$.

Il calcolo ha equazioni oltre che termini. La regola $\beta$ $(\lambda x. t) \, s = t[s / x]$ sostituisce $s$ a $x$, e la regola $\eta$ $\lambda x. g \, x = g$ vale quando $x$ non è libera in $g$. Le coppie soddisfano le regole $\operatorname{fst} \langle s, t \rangle = s$, $\operatorname{snd} \langle s, t \rangle = t$ e $\langle \operatorname{fst} p, \operatorname{snd} p \rangle = p$, e ogni termine di tipo $1$ è uguale a $\langle\rangle$.

## Termini come morfismi

Sia $\mathcal{C}$ una categoria cartesiana chiusa, con un oggetto $[o]$ per ogni tipo base. Poniamo $[1] = 1$, $[A \times B] = [A] \times [B]$ e $[A \to B] = [B]^{[A]}$. Un contesto dà il prodotto $[\Gamma] = [A_1] \times \dots \times [A_n]$, che è $1$ nel contesto vuoto. Per induzione sulle regole, un termine $\Gamma \vdash t : B$ dà un morfismo $[t] \colon [\Gamma] \to [B]$:
$$ [x_i] = \pi_i , \qquad [\langle s, t \rangle] = \langle [s], [t] \rangle , \qquad [\operatorname{fst} t] = \pi_1 \circ [t] , \qquad [s \, t] = \operatorname{ev} \circ \langle [s], [t] \rangle , \qquad [\lambda x. t] = \widehat{[t]} . $$ {#eq:mcc-interpretation}
Qui $\langle\rangle$ va nel morfismo $[\Gamma] \to 1$, e $\operatorname{snd}$ è come $\operatorname{fst}$. Nell'ultima formula $[t]$ è un morfismo $[\Gamma] \times [A] \to [B]$ e la sua trasposta (@eq:mcc-transpose) è un morfismo $[\Gamma] \to [B]^{[A]}$.

In $\mathsf{Set}$ il morfismo $[t]$ è l'applicazione che calcola il valore di $t$ a partire dai valori delle sue variabili libere. La @fig:mcc-lambda mostra il termine $\lambda x. f(x, y)$ nel contesto $y : B$.

::: figure fig:mcc-lambda {fig=f6-mcc-lambda width=0.95}
Il termine $\lambda x. f(x, y)$ come morfismo di una categoria cartesiana chiusa e i suoi valori in $\mathsf{Set}$. (a) Nel contesto $y : B, x : A$, il termine $f(x, y)$ è un morfismo $[f(x, y)] \colon B \times A \to C$. Il termine $\lambda x. f(x, y)$ nel contesto $y : B$ è la sua trasposta $B \to C^A$, la freccia tratteggiata. (b) Per $A = \{0, 1\}$, $B = \{0, 1, 2\}$, $C = \{0, 1\}$ e $f(x, y) = x + y \bmod 2$, la tabella elenca l'applicazione $\lambda x. f(x, y) \colon A \to C$ per ogni $y$, come coppia dei suoi valori in $0$ e $1$. Il programma verifica la regola $\beta$ per ogni $a$ e $y$, e la regola $\eta$ per tutte le $64$ applicazioni $g \colon B \to C^A$.
:::

Le equazioni del calcolo valgono in ogni categoria cartesiana chiusa. La dimostrazione usa la regola di sostituzione $[t[s / x]] = [t] \circ \langle 1_{[\Gamma]}, [s] \rangle$, che segue per induzione su $t$.

::: proposition prop:mcc-beta-eta (Le regole $\beta$ ed $\eta$ valgono) {lean="none: Mathlib has no simply typed lambda calculus, no substitution of terms and no interpretation of terms in a cartesian closed category"}
Siano $\Gamma, x : A \vdash t : B$, $\Gamma \vdash s : A$ e $\Gamma \vdash g : A \to B$. Allora $[(\lambda x. t) \, s] = [t[s / x]]$ e $[\lambda x. g \, x] = [g]$.
:::

::: proof
Per l'@eq:mcc-interpretation e l'@eq:mcc-transpose,
$$ [(\lambda x. t) \, s] = \operatorname{ev} \circ \langle \widehat{[t]}, [s] \rangle = \operatorname{ev} \circ (\widehat{[t]} \times 1_{[A]}) \circ \langle 1_{[\Gamma]}, [s] \rangle = [t] \circ \langle 1_{[\Gamma]}, [s] \rangle , $$
e questo è $[t[s / x]]$. Nel contesto $\Gamma, x : A$ il termine $g$ è $[g] \circ \pi_1$, quindi $[g \, x] = \operatorname{ev} \circ \langle [g] \circ \pi_1, \pi_2 \rangle = \operatorname{ev} \circ ([g] \times 1_{[A]})$. La sua trasposta è $[g]$, per l'unicità nell'@eq:mcc-transpose.
:::

Le regole per le coppie e per $1$ valgono per la definizione di prodotto e di oggetto terminale. Quindi termini che le regole rendono uguali danno morfismi uguali.

## Dimostrazioni, programmi e morfismi

Leggi un tipo come una proposizione: $A \times B$ come «$A$ e $B$», $A \to B$ come «$A$ implica $B$» e $1$ come «vero». Allora le regole per i termini diventano le regole della deduzione naturale per questi connettivi, e un termine di tipo $B$ nel contesto $\Gamma$ è una dimostrazione di $B$ dalle ipotesi $\Gamma$. Questa corrispondenza tra dimostrazioni e programmi è dovuta a Curry e Howard. Lambek aggiunse il terzo aspetto: le dimostrazioni e i programmi sono morfismi di categorie cartesiane chiuse.

Il risultato di Lambek ha due direzioni [@lambek1986]. I tipi e i termini, modulo le equazioni di sopra, formano la categoria cartesiana chiusa libera sui tipi base, e il funtore che questa determina in $\mathcal{C}$ è l'interpretazione $t \mapsto [t]$. Viceversa, ogni categoria cartesiana chiusa ha un linguaggio interno, i cui tipi sono i suoi oggetti e i cui termini sono i suoi morfismi. Quindi un'equazione tra termini vale in tutte le categorie cartesiane chiuse esattamente quando le regole la dimostrano.

Un'algebra di Heyting è una categoria cartesiana chiusa con al massimo un morfismo fra due oggetti. In essa $[A \to B] = [A] \Rightarrow [B]$, e un termine dice solo che $[\Gamma] \le [B]$: la dimostrazione si dimentica e resta solo la dimostrabilità.

## Teoria dei tipi e Lean {#sec:mcc-link-f7 link=F7,F4}

Questa sezione collega il capitolo a F7 e F4, e il resto del libro non ne dipende.

F7 sviluppa il [[simply-typed-lambda-calculus|$\lambda$-calcolo con tipi semplici]] con i tipi semplici della @def:stlc-type, i contesti della @def:stlc-context e i giudizi di tipizzazione della @def:stlc-typing. Le sue regole sono le regole di questa sezione per i tipi funzione. F7 aggiunge poi le coppie ed enuncia la [[curry-howard-correspondence|corrispondenza di Curry-Howard]] (@thm:cuho-curry-howard), con i termini di dimostrazione della @def:cuho-proof-term. L'interpretazione dell'@eq:mcc-interpretation manda questi termini di dimostrazione nei morfismi di ogni categoria cartesiana chiusa, e la @prop:mcc-beta-eta afferma che termini uguali danno morfismi uguali.

Lean è un $\lambda$-calcolo tipato con molti più modi di costruire tipi. F4 introduce i suoi [[function-type|tipi funzione]] (@def:typ-function-type) e scrive una funzione di due argomenti in due modi (@ex:typ-two-ways): come funzione sulle coppie e come funzione che restituisce una funzione. Mathlib ha la biiezione del @thm:mcc-set-ccc per i tipi, come `Equiv.curry`.

```lean
example (A B C : Type) : (A × B → C) ≃ (A → B → C) := Equiv.curry A B C

example (A B C : Type) : (A × B → C) ≃ (A → B → C) :=
  ⟨fun f a b => f (a, b), fun g p => g p.1 p.2, fun _ => rfl, fun _ => rfl⟩
```

La seconda dimostrazione scrive le due applicazioni dell'@alg:mcc-curry. Le regole $\beta$ ed $\eta$ valgono in Lean per definizione, quindi `rfl` dimostra che sono inverse.

::: check chk:mcc-lambda
1. Nel contesto $y : B$, trova il morfismo $[\lambda x. \langle x, y \rangle] \colon [B] \to ([A] \times [B])^{[A]}$ come trasposta di un morfismo $[B] \times [A] \to [A] \times [B]$, e descrivilo in $\mathsf{Set}$.
2. Nel contesto $x : A, y : B$, calcola $[\operatorname{fst} \langle x, y \rangle]$ e verifica che sia uguale a $[x]$.
3. Nell'algebra di Heyting $\{0, 1\}$, calcola $[\lambda x. \lambda y. x]$ per il tipo $A \to (B \to A)$, per tutte e quattro le scelte di $[A]$ e $[B]$.
:::
