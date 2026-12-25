---
title: "Il paradosso di Girard"
source: content/F7-type-theory/10-universes/05-univ-girard-paradox.md
source_hash: "1331493d"
translator: agent
reviewed_by: ""
---

Questa sezione mantiene la promessa di F4: una teoria dei tipi con un tipo di tutti i tipi è incoerente (@prop:typ-no-type-in-type). Diamo il termine breve di Hurkens, lo verifichiamo a mano e con un programma, e mostriamo che non raggiunge mai una forma normale.

## I sistemi

Il sistema di tipi puro λ\* ha un solo sort $*$, l'assioma $* : *$ e la regola $(*, *)$ (@def:dept-pts). È la teoria di Martin-Löf del 1971 senza gli altri tipi. **Il paradosso di Girard** è il fatto che λ\* è incoerente, o anche il termine che lo dimostra. Hurkens lavorò in un sistema più debole, λU⁻, con i sort $*$, $\square$ e $\triangle$, gli assiomi $* : \square$ e $\square : \triangle$, e le regole $(*, *)$, $(\square, *)$, $(\square, \square)$ e $(\triangle, \square)$ [@hurkens1995]. Nessun sort di λU⁻ è un termine di sé stesso. La regola $(\triangle, \square)$ è quella che manca al calcolo delle costruzioni: forma un genere che quantifica su tutti i generi.

Scriviamo $\bot = \Pi q{:}*.\,q$ e $\neg A = A \to \bot$, e per un genere $X$ scriviamo $\mathcal{P}X$ per $X \to *$, i predicati su $X$. Il termine di Hurkens è costruito dalle definizioni
$$ U = \Pi X{:}\square.\,((\mathcal{P}\mathcal{P}X \to X) \to \mathcal{P}\mathcal{P}X), \qquad \sigma = \lambda s{:}U.\,s\,U\,\tau, $$
$$ \tau = \lambda t{:}\mathcal{P}\mathcal{P}U.\,\lambda X{:}\square.\,\lambda f{:}\mathcal{P}\mathcal{P}X \to X.\,\lambda p{:}\mathcal{P}X.\,t\,(\lambda x{:}U.\,p\,(f\,(x\,X\,f))), $$
$$ \Delta = \lambda y{:}U.\,\neg\,\Pi p{:}\mathcal{P}U.\,(\sigma\,y\,p \to p\,(\tau\,(\sigma\,y))), \qquad \Omega = \tau\,(\lambda p{:}\mathcal{P}U.\,\Pi x{:}U.\,(\sigma\,x\,p \to p\,x)). $$ {#eq:univ-hurkens-defs}
Qui $U : \square$ per la regola $(\triangle, \square)$, mentre $\tau : \mathcal{P}\mathcal{P}U \to U$, $\sigma : U \to \mathcal{P}\mathcal{P}U$, $\Delta : \mathcal{P}U$ e $\Omega : U$. In λ\* gli stessi termini hanno un tipo con $*$ al posto di $\square$.

## Leggere i termini

Leggi un elemento di $U$ come un punto, un predicato $p : \mathcal{P}U$ come una classe di punti, e $\sigma\,x$ come una classe di classi. Diciamo che $y$ è un *predecessore* di $x$ quando $y$ appartiene a ogni classe di $\sigma\,x$, e che una classe $p$ è *induttiva* quando $\sigma\,x\,p$ implica $p\,x$ per ogni $x$. Il punto $\Omega$ è $\tau$ della classe delle classi induttive, e $\Delta$ contiene i punti $y$ per cui $\tau\,(\sigma\,y)$ non è un predecessore.

L'applicazione $\sigma$ è quasi una retrazione di $U$ su $\mathcal{P}\mathcal{P}U$, con $\tau$ come sua sezione. Un passo β dà $\sigma\,(\tau\,t) \to \tau\,t\,U\,\tau$, e altri tre danno $\lambda p{:}\mathcal{P}U.\,t\,(\lambda x{:}U.\,p\,(\tau\,(x\,U\,\tau)))$, e $x\,U\,\tau$ è il ridotto di $\sigma\,x$. Quindi per $t : \mathcal{P}\mathcal{P}U$ e $p : \mathcal{P}U$,
$$ \sigma\,(\tau\,t)\,p =_\beta t\,(\lambda y{:}U.\,p\,(\tau\,(\sigma\,y))). $$ {#eq:univ-sigma-tau}

Quindi una classe appartiene a $\sigma\,(\tau\,t)$ quando la sua immagine inversa sotto $\tau \circ \sigma$ appartiene a $t$. Tra gli insiemi nessun $U$ ha applicazioni così. In λU⁻ il tipo $\mathcal{P}\mathcal{P}U$ è un tipo di predicati, non un insieme di sottoinsiemi, e le applicazioni esistono.

## Il paradosso

::: theorem thm:univ-hurkens (Hurkens)
In λU⁻, con le definizioni dell'@eq:univ-hurkens-defs, i termini
$$ \ell_1 = \lambda p{:}\mathcal{P}U.\,\lambda h_1{:}\Pi x{:}U.\,(\sigma\,x\,p \to p\,x).\,h_1\,\Omega\,(\lambda x{:}U.\,h_1\,(\tau\,(\sigma\,x))) $$
$$ \ell_2 = \lambda h_0.\,h_0\,\Delta\,(\lambda x{:}U.\,\lambda h_2{:}\sigma\,x\,\Delta.\,\lambda h_3.\,h_3\,\Delta\,h_2\,(\lambda p{:}\mathcal{P}U.\,h_3\,p')) \, (\lambda p{:}\mathcal{P}U.\,h_0\,p'), $$
con $p' = \lambda y{:}U.\,p\,(\tau\,(\sigma\,y))$ e i domini di $h_0$ e $h_3$ dati nella dimostrazione, hanno i tipi
$$ \ell_1 : \Pi p{:}\mathcal{P}U.\,(\Pi x{:}U.\,\sigma\,x\,p \to p\,x) \to p\,\Omega, \qquad \ell_2 : \neg\,\Pi p{:}\mathcal{P}U.\,(\Pi x{:}U.\,\sigma\,x\,p \to p\,x) \to p\,\Omega. $$
Quindi $\ell_2\,\ell_1 : \bot$ è un termine chiuso di λU⁻.
:::

::: proof
Il primo tipo dice che $\Omega$ appartiene a ogni classe induttiva. Siano $p$ una classe e $h_1$ una dimostrazione che $p$ è induttiva. Allora $h_1\,\Omega$ richiede una dimostrazione di $\sigma\,\Omega\,p$. Per l'@eq:univ-sigma-tau, $\sigma\,\Omega\,p$ è β-uguale a $\Pi x{:}U.\,\sigma\,x\,p' \to p'\,x$, che dice che $p'$ è induttiva. Quindi prendiamo $x : U$ e una dimostrazione $h$ di $\sigma\,x\,p'$, e dobbiamo dimostrare $p'\,x$, cioè $p\,(\tau\,(\sigma\,x))$. Il termine $h_1\,(\tau\,(\sigma\,x))$ lo dimostra da una dimostrazione di $\sigma\,(\tau\,(\sigma\,x))\,p$, che è β-uguale a $\sigma\,x\,p'$ per l'@eq:univ-sigma-tau con $t = \sigma\,x$. Quindi lo stesso $h_1\,(\tau\,(\sigma\,x))$ ha il tipo $\sigma\,x\,p' \to p'\,x$, per conversione, e $\ell_1$ è tipato.

Per $\ell_2$, sia $h_0$ una dimostrazione che $\Omega$ appartiene a ogni classe induttiva. Primo, $\Delta$ è induttiva. Siano $x : U$ e $h_2 : \sigma\,x\,\Delta$, e sia $h_3 : \Pi p{:}\mathcal{P}U.\,\sigma\,x\,p \to p\,(\tau\,(\sigma\,x))$; ne ricaviamo $\bot$, e questo dimostra $\Delta\,x$. Il termine $h_3\,\Delta\,h_2$ dimostra $\Delta\,(\tau\,(\sigma\,x))$, una negazione, quindi richiede una dimostrazione che $\sigma\,(\tau\,(\sigma\,x))\,p$ implica $p\,(\tau\,(\sigma\,(\tau\,(\sigma\,x))))$ per ogni $p$. Per l'@eq:univ-sigma-tau l'ipotesi è $\sigma\,x\,p'$, e $h_3\,p'$ la trasforma in $p'\,(\tau\,(\sigma\,x))$, che è la conclusione. Quindi $h_0\,\Delta\,(\dots)$ dimostra $\Delta\,\Omega$, cioè $\neg\,\Pi p.\,\sigma\,\Omega\,p \to p\,(\tau\,(\sigma\,\Omega))$. Infine, per ogni $p$ una dimostrazione di $\sigma\,\Omega\,p$ dice che $p'$ è induttiva, per l'@eq:univ-sigma-tau, e $h_0\,p'$ la trasforma in $p'\,\Omega = p\,(\tau\,(\sigma\,\Omega))$. È proprio l'argomento che $\Delta\,\Omega$ richiede per dare $\bot$, e $\ell_2$ è tipato. Ogni passo usa solo le regole di λU⁻ e la conversione β.
:::

::: lean thm:univ-hurkens
:::

Nella lettura di prima, $\Omega$ è ben fondata, poiché appartiene a ogni classe induttiva, e la dimostrazione di $\ell_2$ mostra che $\tau\,(\sigma\,\Omega)$ è un predecessore di $\Omega$, mentre $\Delta\,\Omega$ dice che non lo è. $\Omega$ è come l'ordine di tutti gli ordini ben fondati, che è ben fondato e minore di sé stesso, come nel paradosso di Burali-Forti (@thm:wo-burali-forti). La @fig:univ-hurkens disegna la catena di termini.

::: figure fig:univ-hurkens {fig=f7-univ-hurkens width=1.0}
I passi del paradosso di Hurkens come catena di termini. Da sinistra: l'universo $U$ e le applicazioni $\tau$ e $\sigma$, l'equazione $\sigma\,(\tau\,t)\,p = t\,(\lambda y.\,p\,(\tau\,(\sigma\,y)))$, poi il punto $\Omega$ e la classe $\Delta$. Due riquadri in basso danno $\ell_1$, «$\Omega$ appartiene a ogni classe induttiva», e $\ell_2$, «questo è falso»; entrambi usano l'equazione, disegnata con frecce tratteggiate. La catena finisce con $\ell_2\,\ell_1 : \bot$.
:::

::: theorem thm:univ-girard (Girard) {lean="none: the closed term of the paradox in a pure type system and the proof of its type are long"}
Prendiamo un sistema di tipi puro con un sort $s$, l'assioma $s : s$ e la regola $(s, s)$. Allora il tipo $\Pi q{:}s.\,q$ ha un termine chiuso, quindi in ogni contesto ogni tipo $A : s$ ha un termine. In λ\* questo termine non ha forma normale.
:::

::: proof
Mandiamo $*$, $\square$ e $\triangle$ in $s$. Questa applicazione manda gli assiomi e le regole di λU⁻ nell'assioma $s : s$ e nella regola $(s, s)$. Una derivazione in λU⁻ diventa una derivazione nel nuovo sistema, passo per passo, poiché ogni regola della @def:dept-pts va nella stessa regola. Quindi l'immagine di $\ell_2\,\ell_1$ ha il tipo $\Pi q{:}s.\,q$, e applicato ad $A$ dà un termine di $A$.

Supponiamo che il termine abbia una forma normale $n$ in λ\*. Per la conservazione del tipo (@thm:dept-subject-reduction), $\vdash n : \Pi q{:}*.\,q$. Un'applicazione in forma normale ha in testa una variabile, un sort o un tipo Π. In un termine tipato la testa non è un sort né un tipo Π, poiché il suo tipo è un sort, che non è β-uguale a un tipo Π per il teorema di Church e Rosser. Quindi un termine chiuso in forma normale tipato è un sort, un tipo Π o un'astrazione. Un sort e un tipo Π hanno per tipo un sort, e $\Pi q{:}*.\,q$ è un termine in forma normale che non è un sort. Per il teorema di Church e Rosser (@thm:ulc-church-rosser) termini in forma normale distinti non sono β-uguali, quindi $n = \lambda q{:}B.\,m$. La generazione e l'iniettività di Π (@lem:dept-pts-basic) danno $q : * \vdash m : q$ con $m$ normale. Di nuovo, $m$ non è un sort, né un tipo Π, né un'astrazione, i cui tipi sono sort o tipi Π. Quindi $m$ è una variabile con argomenti, per l'osservazione fatta prima, e l'unica variabile è $q$, il cui tipo $*$ non è un tipo Π. Quindi $m = q$, e il suo tipo $*$ non è β-uguale a $q$. Questa è una contraddizione.
:::

## Eseguire il paradosso

Il verificatore del Capitolo 7, `examples/F7/dept`, prende i sort, gli assiomi e le regole di un sistema come dati (@alg:dept-pts). Con un solo sort `*` e l'assioma `* : *` verifica λ\*, e con tre sort λU⁻. Il programma `univ` scrive le definizioni dell'@eq:univ-hurkens-defs, trova il tipo del risultato e lo riduce in ordine normale con un limite sul numero di passi.

::: algorithm alg:univ-hurkens (Il termine di Hurkens con Type : Type) {lean="none: the algorithm runs the reduction of the term of Hurkens, which is not written as a term in Lean"}
Ingressi: un limite $N$ sui passi e un passo $K$ per la traccia. Uscita: i tipi del termine, la dimensione del termine ogni $K$ passi, e come è finita l'esecuzione.

1. Espandi le definizioni in un unico termine chiuso $P$.
2. Deduci il tipo di $P$ con l'@alg:dept-pts in λ\* e in λU⁻, e prova nel calcolo delle costruzioni.
3. Contrai il redex β più a sinistra e più esterno di $P$, al massimo $N$ volte. Ogni $K$ passi, stampa il numero di nodi di $P$.
4. Fermati a una forma normale, o dopo $N$ passi.
:::

I passi 3 e 4 sono il ciclo di `Hurkens`, dove `Step` contrae un redex:

```go file=examples/F7/univ/hurkens.go region=univ-hurkens
for n := 1; n <= limit; n++ {
    u, ok := Step(t)
    if !ok {
        return append(out, fmt.Sprintf("normal form after %d steps", n-1))
    }
    t = u
    if n%report == 0 {
        out = append(out, fmt.Sprintf("step %d: size %d", n, Size(t)))
    }
}
return append(out, fmt.Sprintf("no normal form within %d steps", limit))
```

`univ -hurkens 20000 -every 1000` inizia con

```text
λ*: paradox : Π(q : *). q (size 2553)
λU⁻: paradox : Π(q : Type0). q
λC: Π(X : *). (((X → *) → *) → X) → (X → *) → * does not fit *
step 1000: size 19175
step 2000: size 26083
```

e termina con `step 20000: size 79239` e `no normal form within 20000 steps`. In λU⁻ il programma scrive `Type0`, `Type1` e `Type2` per $*$, $\square$ e $\triangle$. Il calcolo delle costruzioni rifiuta il termine dove $\sigma$ applica $s : U$ a $U$ stesso: lì $X$ percorre i tipi in $*$, e $U$ è un genere. La @fig:univ-loop disegna l'esecuzione. Per il @thm:univ-girard nessun limite basta.

::: figure fig:univ-loop {fig=f7-univ-loop width=1.0}
L'esecuzione del verificatore con `* : *` sul termine di Hurkens. Gli assiomi danno i passi β e il numero di nodi del termine, ogni 1000 passi. La dimensione parte da 2553 e raggiunge 79239 al limite, con piccoli cali lungo il percorso. Un riquadro in basso a destra ricorda che il termine ha un tipo in λ\* e in λU⁻, ma non nel calcolo delle costruzioni.
:::

## Una forma dentro Lean

Lean non ha un tipo di tutti i tipi, ma un universo alla Tarski (@sec:univ-hierarchy) può svolgerne il ruolo. Supponiamo che un tipo `V : Type` contenga un codice per ogni tipo di `Type`, con un decodificatore `El` e applicazioni `enc` e `dec` che da un lato sono inverse. Allora la dimostrazione del @thm:univ-hurkens funziona con `El (code A)` al posto di `A`, e dimostra la proposizione

```lean
def HurkensStatement : Prop :=
  ∀ (V : Type) (El : V → Type) (code : Type → V)
    (enc : ∀ A, A → El (code A)) (dec : ∀ A, El (code A) → A),
    (∀ A a, dec A (enc A a) = a) → False
```

La dimostrazione in Lean prende `UT := ∀ X : V, (P (P (El X)) → El X) → P (P (El X))` con `P X := X → Prop`, e pone `U := El (code UT)`. L'@eq:univ-sigma-tau diventa una riscrittura con `h`, e il resto segue la dimostrazione qui sopra. Lean 4.36.0 la accetta, e `#print axioms` riporta che non dipende da nessun assioma. Quindi nessun tipo di `Type` può contenere i codici di tutti i tipi di `Type`.

::: check chk:univ-girard-paradox
1. In λ\*, qual è il tipo di $\Pi q{:}*.\,q$? Perché un termine chiuso di questo tipo dà un termine di ogni tipo $A : *$?
2. Quale regola di λU⁻ manca nel calcolo delle costruzioni, e quale tipo del termine di Hurkens la richiede?
:::
