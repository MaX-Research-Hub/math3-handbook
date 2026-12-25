---
title: "Il λ-cubo"
source: content/F7-type-theory/07-dependent-types/04-dept-cube.md
source_hash: "b79cc738"
translator: agent
reviewed_by: ""
---

In $\Pi n{:}\mathrm{Nat}.\,\mathrm{Vec}\,n$ un tipo dipende da un termine. In $\forall X.X \to X$ un termine prende un tipo come argomento. E $\lambda X.X \to X$ è un operatore di tipi, una funzione dai tipi ai tipi. Queste tre direzioni di dipendenza sono tre modi di formare un tipo Π. Per enunciarle con un unico insieme di regole, tipi e termini condividono una sintassi, e i sort classificano i tipi: $*$ è il sort dei tipi, e $\square$ è il sort di $*$.

::: definition def:dept-pts (Sistema di tipi puro)
Un **sistema di tipi puro** è dato da un insieme $\mathcal{S}$ di sort, un insieme $\mathcal{A}$ di assiomi $s_1 : s_2$ con $s_1, s_2 \in \mathcal{S}$, e un insieme $\mathcal{R}$ di regole $(s_1, s_2, s_3)$ con $s_1, s_2, s_3 \in \mathcal{S}$. I suoi termini sono
$$ t ::= x \mid s \mid \Pi x{:}t.t \mid \lambda x{:}t.t \mid t\,t $$
con la regola β $(\lambda x{:}A.b)\,a \to_\beta b[x := a]$ e l'uguaglianza β $=_\beta$ della @def:ulc-beta-eta. Le sue regole di tipizzazione sono
$$ \dfrac{}{\vdash s_1 : s_2}\ \mathrm{axiom}\ (s_1 : s_2 \in \mathcal{A}) \qquad \dfrac{\Gamma \vdash A : s}{\Gamma, x : A \vdash x : A}\ \mathrm{start} \qquad \dfrac{\Gamma \vdash t : C \quad \Gamma \vdash A : s}{\Gamma, x : A \vdash t : C}\ \mathrm{weakening} $$
$$ \begin{gathered} \dfrac{\Gamma \vdash A : s_1 \quad \Gamma, x : A \vdash B : s_2}{\Gamma \vdash \Pi x{:}A.B : s_3}\ \mathrm{product}\ ((s_1, s_2, s_3) \in \mathcal{R}) \\[8pt] \dfrac{\Gamma, x : A \vdash b : B \quad \Gamma \vdash \Pi x{:}A.B : s}{\Gamma \vdash \lambda x{:}A.b : \Pi x{:}A.B}\ \mathrm{abstraction} \end{gathered} $$
$$ \dfrac{\Gamma \vdash f : \Pi x{:}A.B \quad \Gamma \vdash a : A}{\Gamma \vdash f\,a : B[x := a]}\ \mathrm{application} \qquad \dfrac{\Gamma \vdash t : A \quad \Gamma \vdash B : s \quad A =_\beta B}{\Gamma \vdash t : B}\ \mathrm{conversion} $$
dove $s, s_1, s_2, s_3 \in \mathcal{S}$, e nelle regole inizio e indebolimento la variabile $x$ non è dichiarata in $\Gamma$. Una regola $(s_1, s_2)$ sta per $(s_1, s_2, s_2)$.
:::

::: lean def:dept-pts
:::

La regola di conversione è quella che la @sec:dept-pi ha dato per scontata. Il **λ-cubo** è la famiglia degli otto sistemi di tipi puri con $\mathcal{S} = \{*, \square\}$, l'assioma $* : \square$, la regola $(*, *)$, e un sottoinsieme qualunque di $(\square, *)$, $(*, \square)$ e $(\square, \square)$. La regola $(*, *)$ forma i tipi $A \to B$ del calcolo con tipi semplici, e $(\square, *)$ forma i tipi $\Pi X{:}*.A$ del Sistema F. La regola $(*, \square)$ forma il genere $\mathrm{Nat} \to *$ di una famiglia come $\mathrm{Vec}$, e $(\square, \square)$ forma il genere $* \to *$ degli operatori di tipi. La @fig:dept-cube disegna gli otto vertici.

::: figure fig:dept-cube {fig=f7-dept-cube width=1.0}
Il λ-cubo, con $\lambda{\to}$ in primo piano, in basso a sinistra. Ogni freccia aggiunge una regola: verso l'alto $(\square, *)$, verso destra $(*, \square)$, verso il fondo $(\square, \square)$. Il Sistema F è $\lambda 2$, il Sistema F$\omega$ (Sistema F con operatori di tipi) è $\lambda\omega$, i tipi Π della @sec:dept-pi danno $\lambda P$, e $\lambda C$ ha tutte e quattro le regole.
:::

La @fig:dept-pts dà tre sistemi come dati. Lean non è un sistema di tipi puro, ma i suoi sort e i suoi tipi Π seguono lo stesso schema.

::: figure fig:dept-pts {fig=f7-dept-pts width=1.0}
Tre sistemi di tipi puri come tabelle di sort $\mathcal{S}$, assiomi $\mathcal{A}$ e regole $\mathcal{R}$. Il calcolo con tipi semplici e $\lambda C$ differiscono solo nelle regole. In Lean i sort formano una torre su $\mathrm{Prop}$, e la regola $(s, \mathrm{Prop}, \mathrm{Prop})$ mantiene ogni tipo Π dentro una proposizione in $\mathrm{Prop}$.
:::

::: lemma lem:dept-pts-basic (Proprietà di ogni sistema di tipi puro)
In ogni sistema di tipi puro valgono le seguenti proprietà.

1. Sostituzione: se $\Gamma, x : A, \Delta \vdash t : C$ e $\Gamma \vdash a : A$, allora $\Gamma, \Delta[x := a] \vdash t[x := a] : C[x := a]$.
2. Generazione: se $\Gamma \vdash t : C$, allora valgono, per certi sort e certi tipi, le premesse della regola (assioma, inizio, prodotto, astrazione o applicazione) che corrisponde alla forma esterna di $t$. Il tipo $C$ è β-uguale al tipo nella conclusione di quella regola.
3. I tipi sono tipati: se $\Gamma \vdash t : C$, allora $C$ è un sort oppure $\Gamma \vdash C : s$ per qualche sort $s$.
4. Iniettività di Π: se $\Pi x{:}A.B =_\beta \Pi x{:}A'.B'$, allora $A =_\beta A'$ e $B =_\beta B'$.
:::

::: proof
Per la parte 1 procediamo per induzione sulla derivazione. Ogni regola va nella stessa regola dopo la sostituzione, e al posto della regola inizio per $x$ stessa si mette la derivazione di $\Gamma \vdash a : A$, indebolita con $\Delta[x := a]$.

Per la parte 2, una derivazione di $\Gamma \vdash t : C$ termina con la regola che corrisponde alla forma esterna di $t$, seguita da passi di indebolimento e di conversione. L'indebolimento passa alle premesse, e la conversione mantiene $C$ β-uguale.

Per la parte 3 procediamo per induzione sulla derivazione. Nel caso dell'applicazione, con $C = B[x := a]$, l'ipotesi induttiva dà $\Gamma \vdash \Pi x{:}A.B : s$, la generazione dà $\Gamma, x : A \vdash B : s_2$, e la sostituzione dà $\Gamma \vdash B[x := a] : s_2$.

Per la parte 4, il teorema di Church-Rosser (@thm:ulc-church-rosser) vale con la stessa dimostrazione, poiché $\Pi$ è solo un legatore in più. Una riduzione di $\Pi x{:}A.B$ resta dentro $A$ e $B$, quindi il ridotto comune è $\Pi x{:}A_2.B_2$ con $A \twoheadrightarrow_\beta A_2$, $A' \twoheadrightarrow_\beta A_2$, $B \twoheadrightarrow_\beta B_2$ e $B' \twoheadrightarrow_\beta B_2$.
:::

::: lean lem:dept-pts-basic
:::

::: theorem thm:dept-subject-reduction (Conservazione del tipo) {lean="none: the proof needs the injectivity of Pi types, which needs the confluence of beta reduction, and the proof is long"}
In ogni sistema di tipi puro, se $\Gamma \vdash t : C$ e $t \to_\beta t'$, allora $\Gamma \vdash t' : C$.
:::

::: proof
Per induzione sulla derivazione, dimostriamo anche che un passo $\Gamma \to_\beta \Gamma'$ nel contesto dà $\Gamma' \vdash t : C$. Quando il redex si trova dentro una premessa o dentro $\Gamma$, si applicano l'ipotesi induttiva e la stessa regola, e un passo di conversione riporta il tipo della conclusione se è cambiato.

Il caso rimanente è la regola di applicazione quando $t = (\lambda x{:}A.b)\,a$ è il redex e $t' = b[x := a]$. Le premesse sono $\lambda x{:}A.b : \Pi x{:}A'.B'$ e $a : A'$, con $C = B'[x := a]$. La generazione dà $\Gamma, x : A \vdash b : B$ e $\Gamma \vdash \Pi x{:}A.B : s$ con $\Pi x{:}A.B =_\beta \Pi x{:}A'.B'$. Per l'iniettività di Π, $A =_\beta A'$ e $B =_\beta B'$. La generazione dà $\Gamma \vdash A : s_1$, quindi la conversione dà $\Gamma \vdash a : A$, e la sostituzione dà $\Gamma \vdash b[x := a] : B[x := a]$. Le parti 3, 2 e 1 per $\Pi x{:}A'.B'$ danno $\Gamma \vdash C : s_2$, e $B[x := a] =_\beta C$, quindi la conversione dà $\Gamma \vdash b[x := a] : C$.
:::

::: theorem thm:dept-cube (Il λ-cubo)
1. Se due sistemi del cubo hanno insiemi di regole $\mathcal{R} \subseteq \mathcal{R}'$, allora ogni giudizio derivabile con $\mathcal{R}$ è derivabile con $\mathcal{R}'$. Quindi ogni freccia della @fig:dept-cube è un'inclusione.
2. Nel contesto $A : *$, il termine $\lambda B{:}*.\,\lambda x{:}B.x$ ha un tipo esattamente nei sistemi con $(\square, *)$, il termine $\lambda x{:}A.A$ esattamente in quelli con $(*, \square)$, e il termine $\lambda B{:}*.\,B \to B$ esattamente in quelli con $(\square, \square)$. Quindi gli otto sistemi tipizzano otto insiemi di termini diversi.
:::

::: proof
La parte 1 vale perché una derivazione con $\mathcal{R}$ usa solo regole di $\mathcal{R}'$. Per la parte 2 trattiamo il primo termine; gli altri due sono analoghi. Con $(\square, *)$ il termine ha il tipo $\Pi B{:}*.\,B \to B$, poiché $(*, *)$ dà $B \to B : *$ nel contesto $A : *, B : *$.

Viceversa, sia $A : * \vdash \lambda B{:}*.\,\lambda x{:}B.x : C$. La generazione dà un tipo $D$ di $\lambda x{:}B.x$ in $\Gamma = A : *, B : *$ con $A : * \vdash \Pi B{:}*.D : s$, e poi $A : * \vdash * : s_1$, $\Gamma \vdash D : s_2$ e una regola $(s_1, s_2, s_3)$. La generazione per $*$ dà $s_1 =_\beta \square$, quindi $s_1 = \square$, poiché termini in forma normale distinti non sono β-uguali. La generazione per la λ interna dà $D =_\beta B \to B$, e per il teorema di Church-Rosser e la conservazione del tipo $\Gamma \vdash B \to B : s_2$. Entrambe le parti di $B \to B$ hanno sort $*$, e l'unica regola del cubo che inizia con $(*, *)$ è $(*, *, *)$, quindi $s_2 = *$. Quindi la regola $(\square, *)$ è nel sistema.
:::

::: lean thm:dept-cube
:::

::: algorithm alg:dept-pts (Inferenza dei tipi in un sistema di tipi puro)
Ingressi: i sort, gli assiomi e le regole di un sistema, un contesto, e un termine $t$. Uscita: un tipo di $t$, oppure la prima regola che fallisce.

1. Se $t$ è un sort $s$, restituisci $s'$ con $s : s' \in \mathcal{A}$, oppure fallisci con «nessun assioma».
2. Se $t$ è una variabile, restituisci il suo tipo nel contesto.
3. Se $t = \Pi x{:}A.B$, inferisci il sort $s_1$ di $A$ e, aggiungendo $x : A$, il sort $s_2$ di $B$, entrambi a meno di normalizzazione. Restituisci $s_3$ se $(s_1, s_2, s_3) \in \mathcal{R}$, oppure fallisci con «nessuna regola».
4. Se $t = \lambda x{:}A.b$, aggiungi $x : A$, inferisci il tipo $B$ di $b$, verifica con il passo 3 che $\Pi x{:}A.B$ abbia un sort, e restituisci $\Pi x{:}A.B$.
5. Se $t = f\,a$, normalizza il tipo di $f$ in $\Pi x{:}A.B$, inferisci il tipo $A'$ di $a$, confronta le forme normali di $A$ e $A'$, e restituisci $B[x := a]$.
:::

::: lean alg:dept-pts
:::

I passi seguono la generazione, e la normalizzazione usa il metodo della @sec:dept-checking. Il passo 3 in `pts.go` è:

```go file=examples/F7/dept/pts.go region=dept-pts
case *Pi:
    s1, err := r.sortOf(env, t.A)
    if err != nil {
        return nil, err
    }
    env2, done := r.bind(env, t.X, Eval(env, t.A))
    defer done()
    s2, err := r.sortOf(env2, t.B)
    if err != nil {
        return nil, err
    }
    if s3, ok := r.spec.Rules[[2]string{s1, s2}]; ok {
        return &VSort{s3}, nil
    }
    return nil, fmt.Errorf("no rule (%s, %s)", s1, s2)
```

Il comando `dept -cube` prova i tre termini del @thm:dept-cube, e l'identità semplice $\lambda x{:}A.x$ per $(*, *)$, sugli otto vertici. Qui `λω_` sta per $\lambda\underline{\omega}$:

```text
rule  (*,*) (□,*) (*,□) (□,□)
λ→    yes   no    no    no
λ2    yes   yes   no    no
λω_   yes   no    no    yes
λω    yes   yes   no    yes
λP    yes   no    yes   no
λP2   yes   yes   yes   no
λPω_  yes   no    yes   yes
λC    yes   yes   yes   yes
```

In $\lambda{\to}$ l'identità polimorfa fallisce al passo 3 con `no rule (□, *)`.

::: proposition prop:dept-system-f (Il Sistema F è λ2) {lean="none: the translation needs one sequence of indices for the type variables and the term variables of System F, and the proof is long"}
Traduciamo i tipi e i termini del Sistema F (@def:sysf-typing) con $\forall X.A \mapsto \Pi X{:}*.A$, $A \to B \mapsto \Pi y{:}A.B$ con $y$ nuova, $\Lambda X.M \mapsto \lambda X{:}*.M$ e $M\,[A] \mapsto M\,A$, e indichiamo con $M'$ la traduzione di $M$. Se $\Gamma \vdash M : A$ nel Sistema F, allora $\Theta \vdash M' : A'$ in $\lambda 2$ per ogni contesto $\Theta$ che elenca $\Gamma'$ e una dichiarazione $X : *$ per ogni variabile di tipo libera in $\Gamma$, $M$ o $A$, ciascuna prima del suo primo uso.
:::

::: proof
Prima di tutto, se le variabili di tipo libere di $A$ sono dichiarate in $\Theta$, allora $\Theta \vdash A' : *$, per induzione su $A$: una variabile con le regole inizio e indebolimento, una freccia per $(*, *)$, e $\forall X.A$ per $(\square, *)$.

Ora procediamo per induzione sulla derivazione, per tutti questi $\Theta$. Le regole var, ${\to}\mathrm{I}$ e ${\to}\mathrm{E}$ si mappano rispettivamente in inizio con indebolimento, astrazione e applicazione. Per ${\forall}\mathrm{I}$, sia $\Gamma \vdash M : A$ con $X \notin \operatorname{FTV}(\Gamma)$. Allora $\Theta, X : *$ è un contesto della forma richiesta, poiché nessun tipo di $\Gamma'$ usa $X$. L'ipotesi induttiva dà $\Theta, X : * \vdash M' : A'$, e l'astrazione dà $\Theta \vdash \lambda X{:}*.M' : \Pi X{:}*.A'$. Per ${\forall}\mathrm{E}$, la prima affermazione dà $\Theta \vdash B' : *$, e la regola di applicazione dà $\Theta \vdash M'\,B' : A'[X := B']$, e $A'[X := B']$ è la traduzione di $A[X := B]$.
:::

Vale anche il viceversa [@barendregt1992].

::: check chk:dept-cube
1. Quale regola richiede il tipo $\mathrm{Nat} \to *$, e quali vertici la hanno?
2. In quali vertici $\lambda F{:}* \to *.\,F\,A$ ha un tipo, nel contesto $A : *$?
3. Perché l'assioma $* : \square$ non dà un tipo a $\square$?
:::
