---
title: "Le regole"
source: content/F7-type-theory/09-inductive-constructions/02-cic-rules.md
source_hash: "b96e715d"
translator: agent
reviewed_by: ""
---

Un giudizio del calcolo ha due parti a sinistra. Il contesto $\Gamma$ contiene le variabili locali, come nel Capitolo 7. L'ambiente globale contiene le costanti, con i loro tipi e, per una definizione, il suo valore.

::: definition def:cic-environment (Ambiente globale)
Un **ambiente globale** $\mathcal{E}$ è una lista finita di dichiarazioni, ciascuna di uno di questi tre generi:

1. un assioma $c : A$;
2. una definizione $c : A := t$;
3. una dichiarazione induttiva di un costruttore di tipi $T$ con i suoi costruttori, come nella @def:indt-declaration, che aggiunge le costanti $T$, $T.c$ per ogni costruttore $c$, e ricursori $T.\mathrm{rec}$.

Ogni nome si dichiara al massimo una volta, e ogni dichiarazione usa solo le costanti dichiarate prima di essa. L'ambiente è ben formato quando, per ogni dichiarazione, $A$ è un tipo e $t : A$ nell'ambiente che la precede, e ogni dichiarazione induttiva soddisfa la @def:cic-inductive in quell'ambiente.
:::

::: lean def:cic-environment
:::

Le costanti di un ambiente hanno tipi chiusi, quindi una costante si può usare in ogni contesto. Una definizione $c : A := t$ dà il passo δ $c \to_\delta t$.

::: definition def:cic-judgement (Le regole)
I sort sono $\mathrm{Sort}\,u$ per $u = 0, 1, 2, \dots$, con $\mathrm{Prop} = \mathrm{Sort}\,0$ e $\mathrm{Type}\,u = \mathrm{Sort}\,(u+1)$. Poniamo $\mathrm{imax}(u, 0) = 0$ e $\mathrm{imax}(u, v) = \max(u, v)$ per $v > 0$. I termini sono quelli della @def:dept-pts con l'aggiunta delle costanti:
$$ t ::= x \mid c \mid \mathrm{Sort}\,u \mid \Pi x{:}t.t \mid \lambda x{:}t.t \mid t\,t. $$
Il giudizio $\mathcal{E}; \Gamma \vdash t : A$ è dato dalle regole
$$ \dfrac{}{\mathcal{E}; \Gamma \vdash \mathrm{Sort}\,u : \mathrm{Sort}\,(u+1)}\ \mathrm{sort} \qquad \dfrac{x : A \in \Gamma}{\mathcal{E}; \Gamma \vdash x : A}\ \mathrm{var} \qquad \dfrac{(c : A) \in \mathcal{E}}{\mathcal{E}; \Gamma \vdash c : A}\ \mathrm{const} $$
$$ \begin{gathered} \dfrac{\mathcal{E}; \Gamma \vdash A : \mathrm{Sort}\,u \quad \mathcal{E}; \Gamma, x : A \vdash B : \mathrm{Sort}\,v}{\mathcal{E}; \Gamma \vdash \Pi x{:}A.B : \mathrm{Sort}\,(\mathrm{imax}(u, v))}\ \Pi \\[8pt] \dfrac{\mathcal{E}; \Gamma, x : A \vdash b : B \quad \mathcal{E}; \Gamma \vdash \Pi x{:}A.B : \mathrm{Sort}\,u}{\mathcal{E}; \Gamma \vdash \lambda x{:}A.b : \Pi x{:}A.B}\ \lambda \end{gathered} $$
$$ \dfrac{\mathcal{E}; \Gamma \vdash f : \Pi x{:}A.B \quad \mathcal{E}; \Gamma \vdash a : A}{\mathcal{E}; \Gamma \vdash f\,a : B[x := a]}\ \mathrm{app} \qquad \dfrac{\mathcal{E}; \Gamma \vdash t : A \quad \mathcal{E}; \Gamma \vdash B : \mathrm{Sort}\,u \quad A \equiv B}{\mathcal{E}; \Gamma \vdash t : B}\ \mathrm{conv} $$
dove $\mathcal{E}$ è ben formato, $\Gamma$ è un contesto ben formato in $\mathcal{E}$, e $(c : A) \in \mathcal{E}$ significa che $\mathcal{E}$ dichiara $c$ con il tipo $A$. La conversione $\equiv$ è la minima congruenza sui termini che contiene

1. i passi β $(\lambda x{:}A.b)\,a \to_\beta b[x := a]$;
2. i passi δ $c \to_\delta t$ per ogni definizione $c : A := t$ di $\mathcal{E}$;
3. i passi ι dei ricursori di $\mathcal{E}$, come nella @def:indt-recursor;
4. le equazioni η $\lambda x{:}A.f\,x \equiv f$, dove $x$ non è libera in $f$.
:::

::: lean def:cic-judgement
:::

Le regole per sort, Π, λ e applicazione sono quelle del sistema di tipi puro con i sort $\mathrm{Sort}\,u$, gli assiomi $\mathrm{Sort}\,u : \mathrm{Sort}\,(u+1)$ e le regole $(u, v, \mathrm{imax}(u, v))$. La regola per Π ha due casi. Se $B$ è una proposizione, allora $v = 0$ e $\Pi x{:}A.B$ è una proposizione, qualunque sia il sort di $A$: questa è l'impredicatività di `Prop`, la regola $(\square, *)$ del calcolo delle costruzioni. Altrimenti il livello è il massimo, e la gerarchia sopra `Prop` è predicativa: $\Pi x{:}\mathrm{Type}.\,x$ ha tipo $\mathrm{Type}\,1$, non $\mathrm{Type}$. L'assioma $\mathrm{Sort}\,u : \mathrm{Sort}\,u$ darebbe il paradosso di Girard, che il Capitolo 10 costruisce.

Ogni passo ι è un calcolo di un ricursore su un costruttore. Per il ricursore di `Nat`, con motivo $M$ e casi $z$ e $s$, i due passi sono
$$ \mathrm{Nat.rec}\,M\,z\,s\,\mathrm{Nat.zero} \to_\iota z, \qquad \mathrm{Nat.rec}\,M\,z\,s\,(\mathrm{Nat.succ}\,n) \to_\iota s\,n\,(\mathrm{Nat.rec}\,M\,z\,s\,n). $$
L'equazione η fa parte della conversione in Lean, e rende $\lambda x{:}\mathrm{Nat}.\,\mathrm{Nat.succ}\,x$ uguale a $\mathrm{Nat.succ}$. Non è un passo della relazione di riscrittura $\to$: in questo capitolo $\to$ è l'unione di $\to_\beta$, $\to_\delta$ e $\to_\iota$, e $\twoheadrightarrow$ è la sua chiusura riflessiva e transitiva. La @fig:cic-conversion mostra le quattro conversioni su un esempio.

::: figure fig:cic-conversion {fig=f7-cic-conversion width=1.0}
I quattro tipi di conversione su un esempio, dove `Nat.add` è la definizione dell'@eq:cic-add. L'equazione η trasforma `Nat.succ` in un λ-termine. Un passo δ espande `Nat.add`, due passi β mettono gli argomenti al loro posto, e il ricursore calcola su $1 = \mathrm{Nat.succ}\,0$ con un passo ι, due passi β e un passo ι. Il kernel stampa gli stessi passi.
:::

In questo capitolo $\mathrm{add}$ è la definizione
$$ \mathrm{add} : \mathrm{Nat} \to \mathrm{Nat} \to \mathrm{Nat} := \lambda (n\,m : \mathrm{Nat}).\,\mathrm{Nat.rec}\,(\lambda \_.\,\mathrm{Nat})\,n\,(\lambda (k\,\mathit{ih} : \mathrm{Nat}).\,\mathrm{Nat.succ}\,\mathit{ih})\,m, $$ {#eq:cic-add}
ricorsiva sul secondo argomento, come fa `Nat.add` in Lean. Un passo δ, due passi β e un passo ι danno $\mathrm{add}\,n\,0 \twoheadrightarrow n$, quindi $\mathrm{Eq}\,\mathrm{Nat}\,(\mathrm{add}\,n\,0)\,n \equiv \mathrm{Eq}\,\mathrm{Nat}\,n\,n$. Il termine $\mathrm{add}\,0\,n$ è bloccato: il suo ricursore attende che $n$ sia un costruttore.

::: check chk:cic-rules
1. Quale sort ha $\Pi A{:}\mathrm{Prop}.\,A$, e quale ha $\Pi A{:}\mathrm{Type}.\,A$?
2. Scrivi i passi che trasformano $\mathrm{add}\,2\,0$ in $2$.
:::
