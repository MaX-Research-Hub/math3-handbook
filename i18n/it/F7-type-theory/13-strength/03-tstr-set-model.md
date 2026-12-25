---
title: "Modelli insiemistici"
source: content/F7-type-theory/13-strength/03-tstr-set-model.md
source_hash: "b0232217"
translator: agent
reviewed_by: ""
---

Il secondo metodo della @sec:tstr-ways interpreta i tipi come insiemi. Questa sezione dimostra che un modello così è corretto, verifica che ci valgano gli assiomi di Lean e lo calcola su un insieme finito.

## Tipi come insiemi

::: definition def:tstr-set-model (Modello insiemistico)
Un **modello insiemistico** di una teoria dei tipi assegna a ogni contesto $\Gamma$ un insieme $[\![\Gamma]\!]$ di ambienti, a ogni tipo $A$ in $\Gamma$ un insieme $[\![A]\!]\gamma$ per ogni $\gamma \in [\![\Gamma]\!]$, e a ogni termine $\Gamma \vdash t : A$ un elemento $[\![t]\!]\gamma \in [\![A]\!]\gamma$. I termini uguali per definizione devono avere valori uguali. I tipi Π, λ e l'applicazione si leggono come
$$ [\![\Pi x{:}A.B]\!]\gamma = \prod_{a \in [\![A]\!]\gamma} [\![B]\!](\gamma, a) , \qquad [\![\lambda x{:}A.\,t]\!]\gamma = \bigl( a \mapsto [\![t]\!](\gamma, a) \bigr) , \qquad [\![f\,u]\!]\gamma = [\![f]\!]\gamma\,\bigl([\![u]\!]\gamma\bigr) , $$ {#eq:tstr-pi}
dove il prodotto è l'insieme di tutte le funzioni $g$ su $[\![A]\!]\gamma$ con $g(a) \in [\![B]\!](\gamma, a)$ per ogni $a$.
:::

::: lean def:tstr-set-model
:::

Nel modello insiemistico di Lean, `Nat` è l'insieme $\mathbb{N}$ e $\bot$ è $\emptyset$. Una proposizione è un insieme con al massimo un elemento, quindi `Prop` è l'insieme $\{\emptyset, \{\emptyset\}\}$ dei due valori di verità, e ogni dimostrazione ha valore $\emptyset$. Tutte le dimostrazioni di una proposizione hanno lo stesso valore, e questo rende vera l'irrilevanza delle dimostrazioni (@prop:univ-irrelevance). Un tipo Π il cui codominio è una proposizione è anch'esso una proposizione, ma il prodotto dell'@eq:tstr-pi è un insieme di funzioni, non un valore di verità. Quindi Carneiro lo legge come $\{\emptyset\}$ se ogni $[\![B]\!](\gamma, a)$ non è vuoto e come $\emptyset$ altrimenti, e assegna il valore $\emptyset$ a ogni λ in una proposizione e a ogni applicazione di una dimostrazione [@carneiro2019]. `Type u` è lo stadio $V_{\kappa_u}$ della gerarchia cumulativa con $\kappa_u$ cardinale inaccessibile, come nella @sec:univ-sizes. La @fig:tstr-set-model mostra la lettura di un tipo Π.

::: figure fig:tstr-set-model {fig=f7-tstr-set-model width=1.0}
Un tipo dipendente nel modello insiemistico. Il tipo $A$ è un insieme di tre elementi, e sopra ogni elemento $a$ sta l'insieme $B(a)$. Un elemento di $\Pi x{:}A.B$ è una funzione che sceglie un punto $g(a)$ in ogni insieme $B(a)$, disegnata come un cammino attraverso le colonne. Qui $|\Pi x{:}A.B| = 2 \cdot 3 \cdot 2 = 12$.
:::

## Correttezza per i tipi semplici

Per il calcolo con tipi semplici, il modello richiede un insieme $X$ per il tipo base $o$. Allora $[\![o]\!] = X$, e $[\![A \to B]\!]$ è l'insieme di tutte le funzioni da $[\![A]\!]$ a $[\![B]\!]$. Un ambiente $\rho$ per $\Gamma$ assegna a ogni variabile $x : A$ di $\Gamma$ un elemento $\rho(x) \in [\![A]\!]$. Il valore di un termine è
$$ [\![x]\!]\rho = \rho(x) , \qquad [\![\lambda x{:}A.\,M]\!]\rho = \bigl( a \mapsto [\![M]\!]\rho[x \mapsto a] \bigr) , \qquad [\![M\,N]\!]\rho = [\![M]\!]\rho\,\bigl([\![N]\!]\rho\bigr) . $$ {#eq:tstr-stlc-value}

::: theorem thm:tstr-set-model (Correttezza del modello insiemistico)
Sia $X$ un insieme e sia $\rho$ un ambiente per $\Gamma$. Nel frammento → del calcolo con tipi semplici:

1. se $\Gamma \vdash M : A$, allora $[\![M]\!]\rho \in [\![A]\!]$;
2. se $\Gamma \vdash M : A$ e $M =_{\beta\eta} N$, allora $[\![M]\!]\rho = [\![N]\!]\rho$.
:::

::: proof
La parte 1 si dimostra per induzione sulla derivazione. Una variabile ha valore $\rho(x) \in [\![A]\!]$. Per $\lambda x{:}A.M$ di tipo $A \to B$, l'ipotesi induttiva dà $[\![M]\!]\rho[x \mapsto a] \in [\![B]\!]$ per ogni $a \in [\![A]\!]$, quindi il valore è una funzione da $[\![A]\!]$ a $[\![B]\!]$. Per $M\,N$, una funzione in $[\![A \to B]\!]$ applicata a un elemento di $[\![A]\!]$ è un elemento di $[\![B]\!]$.

Per la parte 2, dimostriamo prima il lemma di sostituzione $[\![M[x := N]]\!]\rho = [\![M]\!]\rho[x \mapsto [\![N]\!]\rho]$, per induzione su $M$. Per la variabile $x$, entrambi i membri sono $[\![N]\!]\rho$, e per un'altra variabile entrambi sono $\rho(y)$. Per un'applicazione, entrambi i membri sono l'applicazione dei valori delle parti, per ipotesi induttiva. Per $\lambda y{:}B.M_1$ con $y$ fresca, entrambi i membri sono la funzione che manda $b$ in $[\![M_1]\!]\rho[x \mapsto [\![N]\!]\rho][y \mapsto b]$. Le due funzioni coincidono in ogni $b$, quindi sono insiemi uguali.

Un passo β alla radice è allora $[\![(\lambda x{:}A.M)\,N]\!]\rho = [\![M]\!]\rho[x \mapsto [\![N]\!]\rho] = [\![M[x := N]]\!]\rho$. Un passo η alla radice è $[\![\lambda x{:}A.\,M\,x]\!]\rho = (a \mapsto [\![M]\!]\rho\,(a)) = [\![M]\!]\rho$, poiché $x$ non è libera in $M$. Un passo dentro un termine ne cambia una parte, e quella parte conserva il suo valore per induzione sulla posizione del passo, con i casi alla radice come base. Il valore del termine intero si calcola dai valori delle parti, e per un passo sotto una λ la stessa equazione vale in ogni argomento della funzione. Quindi ogni passo conserva il valore, e lo stesso fa $=_{\beta\eta}$, che è una catena di passi in entrambe le direzioni.
:::

::: lean thm:tstr-set-model
:::

Quindi con $X = \emptyset$, il frammento → con un tipo base $o$ non ha nessun termine chiuso di tipo $o$, poiché il suo valore sarebbe un elemento di $\emptyset$. Con $X$ non vuoto, i termini con valori diversi non sono βη-uguali. L'@exr:tstr-set-model-sums aggiunge prodotti e somme.

## Gli assiomi nel modello insiemistico

::: proposition prop:tstr-axioms-sound (Gli assiomi di Lean valgono nel modello insiemistico) {lean="none: the set model of Lean is not defined in Lean"}
Nel modello insiemistico di Lean, i tipi di `propext`, `Classical.choice` e `Quot.sound` hanno elementi. Quindi Lean con i tre assiomi è coerente se esiste il modello insiemistico.
:::

::: proof
Il tipo `a = b` ha un elemento esattamente quando $[\![a]\!] = [\![b]\!]$. Il tipo di `propext : (a ↔ b) → a = b` è un tipo Π in una proposizione. Per la lettura di prima, $[\![a \leftrightarrow b]\!]$ non è vuoto esattamente quando $[\![a]\!]$ e $[\![b]\!]$ sono entrambi vuoti o entrambi non vuoti. Ciascuno è $\emptyset$ o $\{\emptyset\}$, quindi in questo caso sono uguali, e $[\![a = b]\!] = \{\emptyset\}$. Quindi il tipo di `propext` ha valore $\{\emptyset\}$, con elemento $\emptyset$.

Per `Classical.choice : Nonempty α → α`, l'insieme $[\![\mathrm{Nonempty}\,\alpha]\!]$ è $\{\emptyset\}$ esattamente quando $[\![\alpha]\!]$ non è vuoto. L'universo $V_{\kappa_u}$ è un insieme, quindi per l'assioma della scelta di ZFC esiste una funzione $F$ che sceglie un elemento $F(A) \in A$ di ogni $A \in V_{\kappa_u}$ non vuoto. Leggiamo `Classical.choice` come la funzione che manda $A$ e la dimostrazione $\emptyset$ in $F(A)$. Per `Quot.sound`, leggiamo `Quot r` come l'insieme delle classi della più piccola relazione di equivalenza che contiene $r$, come nel @thm:lkern-quot-sound. Se $r\,a\,b$ vale, $a$ e $b$ hanno la stessa classe, ed è quello che afferma `Quot.sound`.

Un termine chiuso di $\bot$ che usa i tre assiomi avrebbe un valore in $[\![\bot]\!] = \emptyset$.
:::

## Un modello finito

Con un insieme finito $X$, il modello del calcolo con tipi semplici è finito, e un programma può calcolarlo. Se $|X| = k$, allora $|[\![o]\!]| = k$ e $|[\![A \to B]\!]| = |[\![B]\!]|^{|[\![A]\!]|}$. Su due elementi, $o \to o$ ha $2^2 = 4$ elementi e $(o \to o) \to o \to o$ ne ha $4^4 = 256$. La @fig:tstr-finite mostra le quattro funzioni.

::: figure fig:tstr-finite {fig=f7-tstr-finite width=1.0}
Il modello su $X = \{0, 1\}$. A sinistra, i quattro elementi di $o \to o$: le due costanti, l'identità e lo scambio, ciascuno disegnato come frecce da $X$ a $X$. A destra, i valori dei numerali da $0$ a $5$ per ciascuna delle quattro funzioni. Le righe di $1$, $3$ e $5$ sono uguali e hanno una tinta, le righe di $2$ e $4$ sono uguali e ne hanno un'altra.
:::

::: algorithm alg:tstr-finite-model (Il modello insiemistico finito) {lean="none: the algorithm needs a normalizer for the terms of the arrow fragment and a test of equal values, which are not yet in Lean"}
Ingressi: un numero $k \ge 1$, un contesto $\Gamma$ e un termine $\Gamma \vdash M : A$ del frammento →. Uscita: la forma normale di $M$, e una verifica che $M$ e la sua forma normale abbiano lo stesso valore.

1. Elenca gli elementi di ogni tipo: $X = \{0, \ldots, k - 1\}$ per $o$, e per $A \to B$ ogni tabella di valori dall'elenco di $A$ all'elenco di $B$.
2. Calcola il valore di $M$ mediante l'@eq:tstr-stlc-value, con una funzione Go per ogni λ.
3. Normalizza $M$ con la procedura del Capitolo 2 (@thm:stlc-weak-normalization).
4. Per ogni ambiente $\rho$ di $\Gamma$, confronta i valori di $M$ e della sua forma normale. Due funzioni sono uguali quando coincidono su ogni elemento dell'elenco del loro dominio.
:::

```go file=examples/F7/tstr/model.go region=tstr-eval
// Eval gives the value of a term of the → fragment. The list env holds the
// values of the bound variables, the innermost last, and rho holds the
// values of the free variables.
func (s Model) Eval(m *stlc.Tm, env []Value, rho map[string]Value) Value {
    switch m.Kind {
    case ulc.Var:
        return env[len(env)-1-m.Index]
    case ulc.Free:
        return rho[m.Name]
    case ulc.Lam:
        return Fun(func(x Value) Value {
            return s.Eval(m.Body, append(env[:len(env):len(env)], x), rho)
        })
    }
    return s.Eval(m.Fun, env, rho).(Fun)(s.Eval(m.Arg, env, rho))
}
```

Sui termini del Capitolo 2, `tstr -k 2 -sound` stampa il tipo, il numero di passi della normalizzazione e la forma normale. Ogni termine ha superato la verifica del passo 4.

```text
I         o → o               0 steps  λx.x
K         o → o → o           0 steps  λx.λy.x
S K I     o → o               5 steps  λz.z
twice f   o → o               1 step   λx.f(fx)
2         (o → o) → o → o     0 steps  λf.λx.f(fx)
add 2 1   (o → o) → o → o     6 steps  λf.λx.f(f(fx))
mult 2 2  (o → o) → o → o     6 steps  λf.λx.f(f(f(fx)))
2 2       (o → o) → o → o     5 steps  λx.λx'.x(x(x(xx')))
2 2 2     (o → o) → o → o    24 steps  λx.λx'.x(x(x(x(x(x(x(x(x(x(x(x(x(x(x(xx')))))))))))))))
```

Il modello è corretto, ma un modello finito non distingue tutte le forme normali. Il numerale $\overline{n}$ del Capitolo 2 ha valore $f \mapsto f^n$. Il comando `tstr -k 2 -table 5` stampa $f^n$ per ogni $f$ di $o \to o$, scritto come la lista $f(0)\,f(1)$:

```text
     00 10 01 11
  0  01 01 01 01
  1  00 10 01 11
  2  00 01 01 11
  3  00 10 01 11
  4  00 01 01 11
  5  00 10 01 11
```

Le righe di $1$, $3$ e $5$ sono uguali, e anche le righe di $2$ e $4$. Quindi $\overline{2}$ e $2\,2\,2$ hanno lo stesso valore, benché le loro forme normali $\overline{2}$ e $\overline{16}$ siano diverse.

::: proposition prop:tstr-finite-model (Numerali in un modello finito)
Siano $|X| = k$ e $m < n$. I numerali $\overline{m}$ e $\overline{n}$ hanno lo stesso valore nel modello su $X$ se e solo se $m \ge k - 1$ e ciascuno di $1, \ldots, k$ divide $n - m$.
:::

::: proof
Siano $f : X \to X$ e $x \in X$. La successione $x, f(x), f^2(x), \ldots$ entra in un ciclo di una certa lunghezza $d \le k$ dopo al massimo $k - d \le k - 1$ passi. Se $m \ge k - 1$ e $d$ divide $n - m$, allora $f^m(x)$ sta sul ciclo, e $f^n(x) = f^{n-m}(f^m(x)) = f^m(x)$. Quindi $f^m = f^n$ per ogni $f$.

Viceversa, sia $X = \{0, \ldots, k - 1\}$. Se $m < k - 1$, prendiamo $f(x) = \min(x + 1, k - 1)$. Allora $f^m(0) = m$ e $f^n(0) = \min(n, k - 1) \ne m$. Se qualche $d \le k$ non divide $n - m$, prendiamo la $f$ che fa girare $0, 1, \ldots, d - 1$ in un ciclo e fissa gli altri punti. Allora $f^m(0) \ne f^n(0)$.
:::

::: lean prop:tstr-finite-model
:::

Con $k = 3$ la regola distingue $\overline{2}$ e $\overline{4}$, mediante il ciclo $0 \mapsto 1 \mapsto 2 \mapsto 0$. Su un insieme infinito il modello distingue tutti i numerali (@exr:tstr-infinite-faithful).

::: check chk:tstr-set-model
1. Perché $[\![\mathrm{Prop}]\!] = \{\emptyset, \{\emptyset\}\}$ rende tutte le dimostrazioni di una proposizione uguali nel modello?
2. Per la @prop:tstr-finite-model, qual è il più piccolo $n > 0$ tale che $\overline{0}$ e $\overline{n}$ abbiano lo stesso valore su un insieme di un elemento?
:::
