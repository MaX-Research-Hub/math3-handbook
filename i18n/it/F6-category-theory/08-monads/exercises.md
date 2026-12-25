---
title: Esercizi
source: content/F6-category-theory/08-monads/exercises.md
source_hash: "7c7377ac"
translator: agent
reviewed_by: ""
---

::: exercise exr:mnd-maybe-laws {level=1}
Sia $T$ la monade Maybe e $X = \{a\}$. Scrivi gli insiemi $T(X)$, $T(T(X))$ e $T(T(T(X)))$, e le applicazioni $\eta_X$, $\mu_X$, $\eta_{T(X)}$, $T(\eta_X)$, $\mu_{T(X)}$ e $T(\mu_X)$ sotto forma di tabelle. Verifica le tre leggi della @def:mnd-monad. Poi verifica la naturalità di $\mu$ rispetto all'applicazione $\{a, b\} \to \{a\}$.
:::

::: exercise exr:mnd-maybe-algebras {level=1}
Dimostra che ogni punto $x_0 \in X$ determina un'algebra $(X, a)$ per la monade Maybe con $a(\ast) = x_0$, e che ogni algebra si ottiene in questo modo da un unico punto. Dimostra che i morfismi di algebre sono le applicazioni che conservano i punti.
:::

::: exercise exr:mnd-ab-monad {level=1}
Descrivi la monade dell'aggiunzione tra il funtore del gruppo abeliano libero $S \mapsto \mathbb{Z}^{(S)}$ e il funtore dimenticante $\mathsf{Ab} \to \mathsf{Set}$ (@ex:adj-free-three). Per $S = \{x, y\}$, calcola $\mu_S$ sull'elemento $2 e_u + 3 e_v$ di $\mathbb{Z}^{(\mathbb{Z}^{(S)})}$, dove $u = e_x - e_y$ e $v = e_y$.
:::

::: exercise exr:mnd-two-point {level=1}
Trova tutte le monadi sull'insieme parzialmente ordinato $\{0 < 1\}$, usando la @prop:mnd-closure-operator. Dimostra che esattamente una di esse non è l'identità, e trova le sue algebre.
:::

::: exercise exr:mnd-kleisli-partial {level=2}
Sia $\mathsf{Set}_\ast$ la categoria degli insiemi puntati. Usa la @prop:mnd-maybe-partial per considerare il funtore di confronto $L$ del @thm:mnd-initial-terminal per la monade Maybe come un funtore $\mathsf{Par} \to \mathsf{Set}_\ast$. Dimostra che $L$ è pienamente fedele ed [[essentially-surjective-functor|essenzialmente suriettivo]], quindi $\mathsf{Par}$ è equivalente a $\mathsf{Set}_\ast$. $L$ è un isomorfismo di categorie?
:::

::: exercise exr:mnd-power-set-algebras {level=2}
Completa la dimostrazione della @prop:mnd-power-set-algebras. Sia $X$ un reticolo completo con $a(A) = \sup A$. Dimostra che $(X, a)$ è un'algebra per la monade delle parti. Poi dimostra che un'applicazione tra due di queste algebre è un morfismo di algebre esattamente quando conserva tutti gli estremi superiori, e che una tale applicazione è monotona.
:::

::: exercise exr:mnd-action-algebras {level=2}
Sia $G$ un gruppo. Dimostra che le algebre per la monade $G \times -$ sono gli insiemi con un'azione di $G$, e che i morfismi di algebre sono le applicazioni $f$ tali che $f(g x) = g f(x)$. Dimostra che $G \times -$ è la monade di un'aggiunzione tra $\mathsf{Set}$ e la categoria dei $G$-insiemi. Trova le $4$ algebre per $\mathbb{Z}/2 \times -$ su $\{0, 1, 2\}$.
:::

::: exercise exr:mnd-ab-monadic {level=2}
Usa il @thm:mnd-beck per dimostrare che il funtore dimenticante $\mathsf{Ab} \to \mathsf{Set}$ è monadico. Segui la dimostrazione della @prop:mnd-grp-monadic, e verifica che il prodotto su $C$ è commutativo.
:::

::: exercise exr:mnd-comonad-product {level=2}
Fissa un insieme $A$. Verifica che $T(X) = X \times A$ con $\varepsilon_X(x, a) = x$ e $\delta_X(x, a) = ((x, a), a)$ è una comonade su $\mathsf{Set}$. Una coalgebra è un'applicazione $c \colon X \to T(X)$ tale che $\varepsilon_X \circ c = 1$ e $T(c) \circ c = \delta_X \circ c$. Dimostra che le coalgebre sono le coppie formate da un insieme $X$ e da un'applicazione $X \to A$. Trova un'aggiunzione la cui comonade è $T$.
:::

::: exercise exr:mnd-from-adjunction {level=3}
Dimostra la metà comonade del @thm:mnd-from-adjunction, e indica l'identità triangolare o il quadrato naturale usato a ogni passo. Poi calcola la comonade $F G$ dell'aggiunzione del monoide libero: descrivi $F G(M)$, $\varepsilon_M$ e $\delta_M$ per un monoide $M$, e valuta $\delta_M$ sulla parola $(m_1)(m_2)$.
:::

::: exercise exr:mnd-list-monoids {level=3}
Completa la dimostrazione del @thm:mnd-list-monoids. Sia $M$ un monoide, e sia $a$ l'applicazione che manda una lista nel prodotto dei suoi elementi, con $a([\,]) = e$. Dimostra che $(M, a)$ è un'algebra per la monade delle liste, usando la legge associativa generale. Dimostra che le due costruzioni, dalle algebre ai monoidi e viceversa, sono inverse. Deduci che il funtore di confronto dell'aggiunzione del monoide libero è un isomorfismo di categorie.
:::

::: exercise exr:mnd-initial-terminal {level=3}
Dimostra il punto 2 del @thm:mnd-initial-terminal. Dimostra che $L$ è un funtore, che $G \circ L = G_T$ e $L \circ F_T = F$, e che nessun altro funtore ha queste due proprietà. Poi dimostra che $L$ è pienamente fedele, così che $\mathcal{C}_T$ è equivalente alla sottocategoria piena di $\mathcal{D}$ sugli oggetti $F(X)$.
:::

::: exercise exr:mnd-beck {level=3}
Dimostra il viceversa del @thm:mnd-beck. Prima sia $G = U^T$. Siano $f, g \colon (A, \alpha) \to (B, b)$ morfismi di algebre, e sia $e \colon B \to C$ con $s$ e $t$ un coequalizzatore scisso di $f$ e $g$ in $\mathcal{C}$. Dimostra che $c = e \circ b \circ T(s)$ rende $(C, c)$ un'algebra, che $e$ è allora un morfismo di algebre, e che è un coequalizzatore in $\mathcal{C}^T$. Dimostra che $U^T$ crea questo coequalizzatore. Poi passa a un qualsiasi $G$ monadico tramite l'equivalenza $K$.
:::

::: exercise exr:mnd-chaus {level=3}
Sia $X$ un insieme. Dai a $\beta X$ la topologia con a base gli insiemi $\widehat{A}$ per $A \subseteq X$. Dimostra che $\beta X$ è compatto e di Hausdorff. Dimostra che ogni applicazione $f$ da $X$ a uno spazio compatto di Hausdorff $K$ si estende a un'unica applicazione continua $\beta X \to K$, ovvero $\mathcal{U} \mapsto \lim f(\mathcal{U})$. Deduci che $X \mapsto \beta X$ è aggiunto sinistro del funtore dimenticante $\mathsf{CHaus} \to \mathsf{Set}$, e che la sua monade è la monade degli ultrafiltri. Descrivi questa monade su un insieme finito.
:::

::: exercise exr:mnd-manes {level=4 source=manes1969}
Dimostra il viceversa del @thm:mnd-manes. Sia $(X, a)$ un'algebra per la monade degli ultrafiltri. Chiama $A \subseteq X$ chiuso quando $a(\mathcal{U}) \in A$ per ogni ultrafiltro $\mathcal{U}$ che contiene $A$. Dimostra che gli insiemi chiusi formano una topologia, che $\mathcal{U}$ converge a $x$ esattamente quando $a(\mathcal{U}) = x$, e che questa topologia è compatta e di Hausdorff. Dimostra che questa è l'unica topologia compatta di Hausdorff con $a = \lim$, e che i morfismi di algebre sono continui.
:::

::: exercise exr:mnd-moggi {level=4 source=moggi1991}
Sia $T$ una monade su $\mathsf{Set}$. Definisci $t_{X, Y} \colon X \times T(Y) \to T(X \times Y)$ ponendo $t(x, w) = T(y \mapsto (x, y))(w)$. Dimostra che $t$ è naturale in $X$ e $Y$, che $t(x, \eta_Y(y)) = \eta_{X \times Y}(x, y)$, e che $t$ commuta con $\mu$. Dimostra che $t$ è l'unica famiglia naturale in $X$ che coincide con questa formula per $X = \{\ast\}$. Poi usa $t$ per dare un significato al programma `do let y ← m x; f x y` con $m \colon X \to T(Y)$ e $f \colon X \times Y \to T(Z)$.
:::

::: exercise exr:mnd-compute {level=2 compute=true}
Usa la funzione `Algebras` del pacchetto `monad` con la monade delle parti per contare le algebre su un insieme con $3$ elementi. Spiega la risposta con la @prop:mnd-power-set-algebras: elenca i reticoli completi su $\{0, 1, 2\}$. Poi conta le algebre della monade Maybe e di $\mathbb{Z}/3 \times -$ su $3$ punti, e spiega entrambe le risposte.
:::

::: exercise exr:mnd-lean {level=2 lean=true}
In Mathlib, `Adjunction.toMonad` è la monade del @thm:mnd-from-adjunction. La sua unità è `η` e la sua moltiplicazione è `μ`. Dimostra che le definizioni coincidono con quelle del testo, con `rfl`:

```lean
import Mathlib.CategoryTheory.Monad.Adjunction
open CategoryTheory

example {C D : Type*} [Category C] [Category D] {F : C ⥤ D} {G : D ⥤ C}
    (adj : F ⊣ G) (X : C) : adj.toMonad.obj X = G.obj (F.obj X) :=
  sorry

example {C D : Type*} [Category C] [Category D] {F : C ⥤ D} {G : D ⥤ C}
    (adj : F ⊣ G) (X : C) :
    adj.toMonad.μ.app X = G.map (adj.counit.app (F.obj X)) :=
  sorry
```
:::

::: lean exr:mnd-lean
:::

## Parliamone

- Una monade assomiglia a un monoide, con $\mu$ come prodotto e $\eta$ come unità. Spiega a un amico in che senso una monade è un monoide, e in quale categoria.
- La categoria di Kleisli contiene solo le algebre libere, mentre la categoria di Eilenberg-Moore le contiene tutte. Per i monoidi, quali oggetti stanno nella prima e quali nella seconda?
- I gruppi sono monadici su $\mathsf{Set}$ e gli spazi topologici no, ma gli spazi compatti di Hausdorff sì. Rifletti su cosa questo dice circa la differenza tra una struttura algebrica e una topologia.
- Un programmatore Go scrive `if err != nil { return err }` dopo ogni passo. Spiega come la monade Maybe, o una monade degli errori, nasconde queste righe.
- Un piccolo progetto: con il pacchetto `monad`, scrivi la monade $M \times -$ per il monoide $\{0, 1\}$ moltiplicativo, verifica le sue leggi con `CheckLaws`, e conta le sue algebre su $2$ e $3$ punti.
