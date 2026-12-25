---
title: Soluzioni
source: content/F5-computability/05-lambda-calculus/solutions.md
source_hash: "a73acb20"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:lcalc-terms
1. $(\lambda x.\, ((x y)\, (\lambda z.\, (z x))))$, con la variabile libera $y$ soltanto.
2. I primi due: entrambi sono $\lambda\, \lambda\, 1\, 0$ in forma di de Bruijn. Il terzo è $\lambda\, \lambda\, 0\, 1$.
3. La variabile legata $x$ deve essere rinominata prima: $\lambda x'.\, x z x'$.
:::

::: answer chk:lcalc-beta
1. $(\lambda x y.\, y x) a (\lambda z.\, z) \to_\beta (\lambda y.\, y a)(\lambda z.\, z) \to_\beta (\lambda z.\, z) a \to_\beta a$, quindi $3$ passi.
2. $\lambda x.\, x x$ e $x (\lambda y.\, y)\, z$. Il terzo contiene il redex $(\lambda y.\, y) x$.
:::

::: answer chk:lcalc-church-rosser
1. $M^* = (x x)[z/x] = z z$. Ognuno dei $6$ termini raggiunge $z z$ quando tutti i suoi redex vengono contratti contemporaneamente.
2. Prendi $a \to b$, $a \to c$ e $c \to d$, con $b$ e $d$ normali: $a$ ha le due forme normali $b$ e $d$.
:::

::: answer chk:lcalc-numerals
1. $\mathsf{succ}\, c_1 \to_\beta \lambda f x.\, f (c_1 f x) \to_\beta \lambda f x.\, f ((\lambda x'.\, f x') x) \to_\beta \lambda f x.\, f (f x) = c_2$.
2. $\mathsf{iszero}\, c_2 \twoheadrightarrow_\beta (\lambda z.\, \mathsf{false})((\lambda z.\, \mathsf{false})\, \mathsf{true}) \to_\beta \mathsf{false}$, e $\mathsf{if}\, \mathsf{false}\, M N \twoheadrightarrow_\beta N$.
:::

::: answer chk:lcalc-fixed-points
1. $X = \Theta\, (\lambda x.\, x a)$, poiché $\Theta F =_\beta F (\Theta F) =_\beta (\Theta F)\, a$.
2. L'ordine normale dà $\mathsf{Y}\, \mathsf{I} \to_\beta W W \to_\beta \mathsf{I} (W W) \to_\beta W W$, un ciclo, quindi per il @thm:lcalc-standardization non esiste una forma normale.
:::

::: answer chk:lcalc-equivalence
1. $\lambda x.\, \Omega$: ogni ridotto di $(\lambda x.\, \Omega)\, c_n$ è esso stesso o $\Omega$, e nessuno dei due è normale.
2. Con $F = \lambda x.\, x$ e $G = \lambda x y z.\, \mathsf{succ}\, z$ nella formula per $H$, si definisce l'addizione.
:::

::: answer chk:lcalc-combinators
1. $[x]\, (y x) = \mathsf{S}\, (\mathsf{K} y)\, (\mathsf{S}\, \mathsf{K}\, \mathsf{K})$, e applicato a $a$ dà $\mathsf{K} y a\, (\mathsf{S}\, \mathsf{K}\, \mathsf{K}\, a) \to y\, (\mathsf{S}\, \mathsf{K}\, \mathsf{K}\, a) \twoheadrightarrow y a$. Analogamente $[x]\, (x y) = \mathsf{S}\, (\mathsf{S}\, \mathsf{K}\, \mathsf{K})\, (\mathsf{K} y)$ dà $a y$.
2. $\mathsf{K} a c\, (\mathsf{K} b c) \to a\, (\mathsf{K} b c) \to a b$.
:::

## Esercizi

::: solution exr:lcalc-free
$\{x, y, z\}$: la $x$ alla fine e la $y$ e la $z$ nei corpi sono libere. Una variante α è $(\lambda u.\, u y)(\lambda v.\, v z)\, x$.
:::

::: solution exr:lcalc-first
$(\lambda x y.\, x) a b \to_\beta (\lambda y.\, a) b \to_\beta a$, in $2$ passi. Poi $(\lambda y.\, \lambda z.\, z)\, a b \to_\beta (\lambda z.\, z) b \to_\beta b$, in $3$ passi: $\mathsf{K}\, \mathsf{I}$ sceglie il secondo tra due argomenti.
:::

::: solution exr:lcalc-add
I termini sono $(\lambda n f x.\, c_2 f (n f x))\, c_3$, poi $\lambda f x.\, c_2 f (c_3 f x)$, $\lambda f x.\, (\lambda y.\, f (f y)) (c_3 f x)$, $\lambda f x.\, f (f (c_3 f x))$, $\lambda f x.\, f (f ((\lambda y.\, f^3 y) x))$ e $c_5$.
:::

::: solution exr:lcalc-and
$\mathsf{and} = \lambda p q.\, p q p$, $\mathsf{or} = \lambda p q.\, p p q$ e $\mathsf{not} = \lambda p.\, p\, \mathsf{false}\, \mathsf{true}$. Per esempio $\mathsf{and}\, \mathsf{true}\, q \twoheadrightarrow_\beta \mathsf{true}\, q\, \mathsf{true} \twoheadrightarrow_\beta q$ e $\mathsf{and}\, \mathsf{false}\, q \twoheadrightarrow_\beta \mathsf{false}$; le altre righe sono analoghe.
:::

::: solution exr:lcalc-strategies
L'ordine normale dà $z$ in un passo. L'ordine applicativo riduce $D D \to_\beta D D D \to_\beta D D D D$, una $D$ in più a ogni passo, e non si ferma mai.
:::

::: solution exr:lcalc-exp-zero
1. $\mathsf{exp}\, c_m c_0 \twoheadrightarrow_\beta c_0 c_m \twoheadrightarrow_\beta \lambda x.\, x$, una forma normale diversa da $c_1$, quindi non β-uguale a $c_1$.
2. $c_n\, (\mathsf{mult}\, c_m)\, c_1 =_\beta (\mathsf{mult}\, c_m)^n c_1 =_\beta c_{m^n}$ per la @prop:lcalc-arithmetic, anche per $n = 0$.
:::

::: solution exr:lcalc-ackermann
1. $\mathsf{ack}\, c_0 =_\beta \mathsf{succ}$, e $\mathsf{ack}\, c_{m + 1} =_\beta T\, (\mathsf{ack}\, c_m)$. Con $g = \mathsf{ack}\, c_m$, $T g c_n =_\beta g^{n + 1} c_1$. Quindi $\mathsf{ack}\, c_{m + 1} c_0 =_\beta g c_1$ e $\mathsf{ack}\, c_{m + 1} c_{n + 1} =_\beta g\, (\mathsf{ack}\, c_{m + 1} c_n)$, le equazioni della @def:prec-ackermann. L'induzione su $m$, e su $n$ al suo interno, dà la tesi.
2. La ricorsione primitiva itera funzioni su numeri. Qui $c_m$ itera $T$, una funzione su funzioni, che è una ricorsione più forte.
:::

::: solution exr:lcalc-weak-cr
1. $M \Rightarrow N_1$ e $M \Rightarrow N_2$, quindi entrambi raggiungono $M^*$ per il passo 3 della dimostrazione del @thm:lcalc-church-rosser, e $\Rightarrow$ è contenuto in $\twoheadrightarrow_\beta$.
2. Sia $b \to a$, $b \to c$, $c \to b$ e $c \to d$. Ogni coppia di ridotti in un passo si incontra, ma $b$ ha le forme normali $a$ e $d$. Quindi l'incontro di passi singoli non dà confluenza, e la dimostrazione del @thm:lcalc-church-rosser richiede la riduzione parallela.
:::

::: solution exr:lcalc-eater
$M = \Theta\, \mathsf{K}$. Allora $M =_\beta \mathsf{K} M$, quindi $M N =_\beta \mathsf{K} M N =_\beta M$. Inoltre $M =_\beta \lambda y.\, M$. Se $M$ avesse la forma normale $P$, allora $\lambda y.\, P$ sarebbe una forma normale di $M$ anch'essa, e $P = \lambda y.\, P$ per il @thm:lcalc-unique-normal-form, il che è impossibile, perché le dimensioni sono diverse.
:::

::: solution exr:lcalc-bracket-beta
Prima dimostra $[x]\, c =_\beta \lambda x.\, c$ per induzione su $c$. $\mathsf{S}\, \mathsf{K}\, \mathsf{K} \twoheadrightarrow_\beta \lambda z.\, \mathsf{K} z (\mathsf{K} z) \twoheadrightarrow_\beta \lambda z.\, z$. $\mathsf{K} c \to_\beta \lambda y.\, c$, che è $\lambda x.\, c$ quando $x$ non compare in $c$. E $\mathsf{S}\, (\lambda x.\, c)(\lambda x.\, d) \twoheadrightarrow_\beta \lambda z.\, c[z/x]\, d[z/x] = \lambda x.\, c d$. Poi induzione su $M$, poiché $=_\beta$ è preservata dall'applicazione e da $\lambda$.
:::

::: solution exr:lcalc-undecidable
Le dimostrazioni della @prop:lcalc-recursive-definable e del @thm:murec-normal-form sono uniformi nel programma. Quindi un programma trasforma ogni programma a registri $e$ in un termine chiuso $F_e$ che λ-definisce la funzione di $e$. Allora $F_e c_x$ ha una forma normale esattamente quando $e$ si ferma su $x$. Un programma che decidesse le forme normali deciderebbe il problema dell'arresto.
:::

::: solution exr:lcalc-church1941
1. Un passo sostituisce $(\lambda x.\, P) Q$ con $P[Q/x]$. Poiché $x$ è libera in $P$, $\operatorname{FV}(P[Q/x]) = (\operatorname{FV}(P) \setminus \{x\}) \cup \operatorname{FV}(Q)$, le variabili libere del redex. Ogni $\lambda$ mantiene la sua variabile, quindi $N$ è un λ-termineI.
2. $c_1$, $\mathsf{succ}$, $\mathsf{add}$ e $\mathsf{mult}$ sono termini λI. $c_0 = \lambda f x.\, x$ e $\mathsf{K}$ non lo sono, poiché scartano un argomento, quindi i numerali di Church partono da $1$.
:::

::: solution exr:lcalc-schonfinkel1924
$\mathsf{B} = \mathsf{S}\, (\mathsf{K}\, \mathsf{S})\, \mathsf{K}$: $\mathsf{B} f g x \to \mathsf{K}\, \mathsf{S} f (\mathsf{K} f)\, g x \to \mathsf{S}\, (\mathsf{K} f)\, g x \twoheadrightarrow f (g x)$. E $\mathsf{C} = \mathsf{S}\, (\mathsf{B}\, \mathsf{B}\, \mathsf{S})\, (\mathsf{K}\, \mathsf{K})$: $\mathsf{C} f x \twoheadrightarrow \mathsf{S} f (\mathsf{K} x)$, e $\mathsf{S} f (\mathsf{K} x)\, y \to f y (\mathsf{K} x y) \to f y x$.
:::

::: solution exr:lcalc-compute
1. I passi sono $12$, $45$, $248$, $1\,525$, $10\,384$ e $78\,831$.
2. Per $m = 0, 1, 2, 3$ e $n = 0, \dots, 3$ i passi sono $6, 6, 6, 6$; $10, 13, 16, 19$; $17, 33, 55, 83$; e $37, 191, 881, 3\,795$, dove $\mathsf{ack}\, c_3 c_3$ raggiunge $c_{61}$.
3. $21$ passi deboli, contro $2$ passi β per $c_2 f x$.
:::

::: solution exr:lcalc-lean
```lean
def Church.mul (m n : Church α) : Church α := fun f => m (n f)

example : Church.mul (two : Church α) three = fun f x => f (f (f (f (f (f x))))) := rfl

def Church.ofNat : ℕ → Church α
  | 0 => fun _ x => x
  | n + 1 => fun f x => f (Church.ofNat n f x)

theorem Church.ofNat_apply (n : ℕ) (f : α → α) (x : α) :
    Church.ofNat n f x = f^[n] x := by
  induction n with
  | zero => rfl
  | succ n ih =>
    show f (Church.ofNat n f x) = f^[n + 1] x
    rw [ih, Function.iterate_succ_apply']

theorem Church.ofNat_add (m n : ℕ) :
    Church.add (Church.ofNat m) (Church.ofNat n) = (Church.ofNat (m + n) : Church α) := by
  funext f x
  show Church.ofNat m f (Church.ofNat n f x) = Church.ofNat (m + n) f x
  simp only [Church.ofNat_apply, Function.iterate_add_apply]
```
:::
