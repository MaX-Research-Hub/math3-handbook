---
title: Monadi e comonadi
source: content/F6-category-theory/08-monads/02-mnd-definition.md
source_hash: "4700e9b2"
translator: agent
reviewed_by: ""
---

Questa sezione definisce una monade su una categoria qualsiasi e la sua duale, una comonade. Su un insieme parzialmente ordinato, una monade è un operatore di chiusura. Ogni aggiunzione dà una monade, e l'aggiunzione del monoide libero dà la monade delle liste.

## La definizione

::: definition def:mnd-monad (Monade)
Sia $\mathcal{C}$ una categoria. Una **monade** su $\mathcal{C}$ è una terna $(T, \eta, \mu)$ formata da un funtore $T \colon \mathcal{C} \to \mathcal{C}$ e due trasformazioni naturali $\eta \colon 1_{\mathcal{C}} \Rightarrow T$ e $\mu \colon T \circ T \Rightarrow T$, tali che per ogni oggetto $X$
$$ \mu_X \circ T(\mu_X) = \mu_X \circ \mu_{T(X)} , \qquad \mu_X \circ \eta_{T(X)} = 1_{T(X)} = \mu_X \circ T(\eta_X) . $$
La trasformazione $\eta$ è l'unità e $\mu$ è la moltiplicazione. La prima equazione è la legge associativa e le altre due sono le leggi unitarie.
:::

::: lean def:mnd-monad
:::

Una monade è un [[functor|funtore]] $T$ con due [[natural-transformation|trasformazioni naturali]], e le leggi confrontano morfismi uscenti da $T(T(T(X)))$ verso $T(X)$. La @fig:mnd-laws traccia le leggi per le liste.

::: figure fig:mnd-laws {fig=f6-mnd-laws width=0.95}
Le leggi unitarie e la legge associativa di una monade, tracciate per la monade delle liste su $X = \{a, b\}$. A sinistra: le leggi unitarie $\mu \circ \eta_T = 1 = \mu \circ T(\eta)$, sulla lista $[a, b]$. L'unità $\eta_T$ racchiude l'intera lista, $T(\eta)$ racchiude ogni lettera, e $\mu$ appiattisce entrambi tornando a $[a, b]$. A destra: la legge associativa $\mu \circ T(\mu) = \mu \circ \mu_T$, su una lista di liste di liste. L'applicazione $T(\mu)$ appiattisce ogni elemento, $\mu_T$ appiattisce il livello esterno, ed entrambi i cammini danno $[a, b, a, b]$. Il programma verifica le leggi unitarie sulle $15$ liste di lunghezza al massimo $3$, e la legge associativa sulle $3307$ liste di liste di liste con al massimo $2$ elementi a ciascun livello.
:::

Seguono tre esempi.

1. Le monadi delle liste, Maybe, delle parti e delle azioni della @sec:mnd-examples sono monadi su $\mathsf{Set}$.
2. Il funtore identità con $\eta = 1$ e $\mu = 1$ è la monade identità su qualsiasi categoria.
3. Sia $M$ un [[monoid|monoide]] con unità $e$. Allora $T(X) = M \times X$ con $\eta_X(x) = (e, x)$ e $\mu_X(m, (n, x)) = (mn, x)$ è una monade su $\mathsf{Set}$. Le leggi della monade sono le leggi di $M$. Per un gruppo $M = G$ questa è la monade delle azioni.

Il pacchetto `monad` memorizza una monade su insiemi finiti mediante tabelle. Un insieme con $n$ elementi è $\{0, \dots, n - 1\}$, e il pacchetto contiene la grandezza di $T(X)$, le tabelle di $\eta_X$ e $\mu_X$, e la tabella di $T(f)$ per ogni applicazione $f$. L'@alg:mnd-laws verifica le tre leggi.

::: algorithm alg:mnd-laws (Le leggi della monade su un insieme finito)
1. sia $t = |T(X)|$, e calcola le tabelle $\eta_X$, $\mu_X$, $\eta_{T(X)}$, $T(\eta_X)$, $\mu_{T(X)}$ e $T(\mu_X)$
2. se $\mu_X \circ \eta_{T(X)} \ne 1$ sui $t$ elementi di $T(X)$, fermati: la legge unitaria sinistra non vale
3. se $\mu_X \circ T(\eta_X) \ne 1$, fermati: la legge unitaria destra non vale
4. se $\mu_X \circ T(\mu_X) \ne \mu_X \circ \mu_{T(X)}$ su $T(T(T(X)))$, fermati: la legge associativa non vale
5. restituisci vero
:::

::: lean alg:mnd-laws
:::

I passi 2 e 3 richiedono $O(t)$ passi, e il passo 4 richiede $O(|T(T(T(X)))|)$ passi. Per la monade delle parti su $2$ punti, $t = 4$ e $|T(T(T(X)))| = 2^{16}$. La funzione `CheckLaws` verifica anche la naturalità su tutte le applicazioni tra insiemi piccoli. Ecco le tre leggi.

```go file=examples/F6/monad/monad.go region=laws
t := T.Size(n)
mu, eta := T.Mult(n), T.Unit(n)
if !equal(then(T.Unit(t), mu), identity(t)) { // μ ∘ η_T = 1
    return fmt.Errorf("monad: the left unit law fails on %d points", n)
}
if !equal(then(T.Map(eta, t), mu), identity(t)) { // μ ∘ T(η) = 1
    return fmt.Errorf("monad: the right unit law fails on %d points", n)
}
left := then(T.Map(mu, t), mu) // μ ∘ T(μ) on T(T(T(X)))
right := then(T.Mult(t), mu)   // μ ∘ μ_T on T(T(T(X)))
if !equal(left, right) {
    return fmt.Errorf("monad: the associative law fails on %d points", n)
}
```

## Comonadi

Inverti le frecce. Un **comonade** su $\mathcal{C}$ è una terna $(T, \varepsilon, \delta)$ formata da un funtore $T \colon \mathcal{C} \to \mathcal{C}$ e da due trasformazioni naturali $\varepsilon \colon T \Rightarrow 1_{\mathcal{C}}$ e $\delta \colon T \Rightarrow T \circ T$ con
$$ T(\delta_X) \circ \delta_X = \delta_{T(X)} \circ \delta_X , \qquad \varepsilon_{T(X)} \circ \delta_X = 1_{T(X)} = T(\varepsilon_X) \circ \delta_X . $$
Una comonade su $\mathcal{C}$ è una monade sulla categoria opposta $\mathcal{C}^{\mathrm{op}}$. Seguono tre esempi.

1. L'interno di una topologia su $X$ è una comonade sull'insieme parzialmente ordinato dei sottoinsiemi di $X$, poiché $\mathrm{int}(A) \subseteq A$ e $\mathrm{int}(A) \subseteq \mathrm{int}(\mathrm{int}(A))$.
2. Su $\mathsf{Top}$, sia $T(X)$ l'insieme $X$ con la topologia discreta. L'applicazione identità $T(X) \to X$ è continua, ed è $\varepsilon_X$. L'applicazione $\delta_X$ è l'identità di $T(X)$.
3. Su $\mathsf{Set}$, fissa un insieme $A$. Allora $T(X) = X \times A$ con $\varepsilon_X(x, a) = x$ e $\delta_X(x, a) = ((x, a), a)$ è una comonade. Un'applicazione $T(X) \to Y$ è un'applicazione $X \to Y$ che può leggere un valore in $A$.

## Monadi su un insieme parzialmente ordinato

Un insieme parzialmente ordinato $P$ è una categoria con un morfismo $x \to y$ quando $x \le y$ (@def:cat-preorder). Ricorda che un operatore di chiusura su $P$ è un'applicazione monotona $c$ con $x \le c(x)$ e $c(c(x)) = c(x)$.

::: proposition prop:mnd-closure-operator (Le monadi su un insieme parzialmente ordinato sono operatori di chiusura)
Sia $P$ un insieme parzialmente ordinato. Una monade su $P$ è la stessa cosa di un'applicazione monotona $c \colon P \to P$ con $x \le c(x)$ e $c(c(x)) \le c(x)$ per ogni $x$. Una tale applicazione soddisfa $c(c(x)) = c(x)$, quindi è un operatore di chiusura.
:::

::: proof
Un funtore $c \colon P \to P$ è un'applicazione sugli oggetti che manda $x \le y$ in $c(x) \le c(y)$, poiché ogni insieme Hom ha al massimo un elemento. Una trasformazione naturale $1 \Rightarrow c$ è una famiglia di morfismi $x \to c(x)$, quindi esiste esattamente quando $x \le c(x)$ per ogni $x$, ed è allora unica. I quadrati di naturalità commutano, poiché due morfismi con gli stessi estremi sono uguali. Allo stesso modo, una trasformazione naturale $c \circ c \Rightarrow c$ esiste esattamente quando $c(c(x)) \le c(x)$ per ogni $x$. Le tre leggi sono equazioni tra morfismi con gli stessi estremi, quindi valgono. Infine, $c(x) \le c(c(x))$ per $x \le c(x)$ applicato all'elemento $c(x)$, quindi $c(c(x)) = c(x)$.
:::

::: lean prop:mnd-closure-operator
:::

Seguono tre esempi.

1. Sia $X$ uno spazio topologico. La chiusura $A \mapsto \overline{A}$ sull'insieme parzialmente ordinato $(\mathcal{P}(X), \subseteq)$ soddisfa $A \subseteq \overline{A}$ e $\overline{\overline{A}} = \overline{A}$. Conserva le unioni finite, quindi è monotona (@thm:tsp-closure-axioms). Quindi ogni [[kuratowski-closure-operator|operatore di chiusura]] di Kuratowski è una monade su $\mathcal{P}(X)$. La @fig:mnd-closure ne mostra uno su $3$ punti.
2. Sia $G$ un gruppo. L'applicazione che manda un sottoinsieme $A$ nel sottogruppo $\langle A \rangle$ che genera è una monade su $(\mathcal{P}(G), \subseteq)$. È l'operatore di chiusura della [[galois-connection|connessione di Galois]] tra sottoinsiemi e sottogruppi (@prop:adj-galois-closure).
3. Sull'insieme parzialmente ordinato $(\mathbb{R}, \le)$, l'arrotondamento per eccesso $x \mapsto \lceil x \rceil$ è una monade, poiché $x \le \lceil x \rceil$ e $\lceil \lceil x \rceil \rceil = \lceil x \rceil$.

::: figure fig:mnd-closure {fig=f6-mnd-closure width=0.85}
La chiusura di una topologia su $3$ punti, come monade sull'insieme parzialmente ordinato degli $8$ sottoinsiemi. Lo spazio $X = \{a, b, c\}$ ha insiemi aperti $\varnothing$, $\{a\}$, $\{b\}$, $\{a, b\}$ e $X$, quindi i suoi insiemi chiusi sono $X$, $\{b, c\}$, $\{a, c\}$, $\{c\}$ e $\varnothing$. L'insieme parzialmente ordinato dei sottoinsiemi è disegnato mediante il suo diagramma di Hasse, con gli insiemi chiusi in colore, e una freccia tratteggiata va da ciascuno dei $3$ insiemi che non sono chiusi alla loro chiusura. L'unità è $A \subseteq \mathrm{cl}(A)$ e la moltiplicazione è $\mathrm{cl}(\mathrm{cl}(A)) \subseteq \mathrm{cl}(A)$. Il programma verifica che $\mathrm{cl}$ è monotona con queste due proprietà, e che le algebre, gli insiemi $A$ con $\mathrm{cl}(A) \subseteq A$, sono i $5$ insiemi chiusi.
:::

## Monadi da aggiunzioni

Sia $F \dashv G$ un'[[adjunction|aggiunzione]] con $F \colon \mathcal{C} \to \mathcal{D}$ e $G \colon \mathcal{D} \to \mathcal{C}$. La sua [[adjunction-unit|unità]] è $\eta \colon 1 \Rightarrow G F$ e la sua [[adjunction-counit|counità]] è $\varepsilon \colon F G \Rightarrow 1$. Soddisfano le [[triangle-identities|identità triangolari]] $\varepsilon_{F(X)} \circ F(\eta_X) = 1$ e $G(\varepsilon_Y) \circ \eta_{G(Y)} = 1$ (@thm:adj-unit-counit).

::: theorem thm:mnd-from-adjunction (La monade di un'aggiunzione)
Sia $F \dashv G$ un'aggiunzione con unità $\eta$ e counità $\varepsilon$, dove $F \colon \mathcal{C} \to \mathcal{D}$. Allora $T = G F$ con l'unità $\eta$ e la moltiplicazione $\mu_X = G(\varepsilon_{F(X)})$ è una monade su $\mathcal{C}$. Dualmente, $F G$ con la counità $\varepsilon$ e $\delta_Y = F(\eta_{G(Y)})$ è una comonade su $\mathcal{D}$.
:::

::: proof
La famiglia $\mu_X = G(\varepsilon_{F(X)})$ è naturale in $X$. Per $f \colon X \to X'$, la naturalità di $\varepsilon$ nel morfismo $F(f)$ dà $\varepsilon_{F(X')} \circ F G F(f) = F(f) \circ \varepsilon_{F(X)}$. Applicando $G$ si ottiene $\mu_{X'} \circ T(T(f)) = T(f) \circ \mu_X$.

La legge unitaria sinistra è la seconda identità triangolare in $Y = F(X)$:
$$ \mu_X \circ \eta_{T(X)} = G(\varepsilon_{F(X)}) \circ \eta_{G(F(X))} = 1_{G(F(X))} . $$
La legge unitaria destra è $G$ applicata alla prima identità triangolare:
$$ \mu_X \circ T(\eta_X) = G(\varepsilon_{F(X)}) \circ G(F(\eta_X)) = G(\varepsilon_{F(X)} \circ F(\eta_X)) = 1 . $$
Per la legge associativa, applichiamo la naturalità di $\varepsilon$ al morfismo $\varepsilon_{F(X)} \colon F G F(X) \to F(X)$. Questo dà $\varepsilon_{F(X)} \circ F G(\varepsilon_{F(X)}) = \varepsilon_{F(X)} \circ \varepsilon_{F G F(X)}$. Applicando $G$ si ottiene
$$ \mu_X \circ T(\mu_X) = G(\varepsilon_{F(X)}) \circ G(\varepsilon_{F G F(X)}) = \mu_X \circ \mu_{T(X)} . $$
La parte della comonade è la stessa dimostrazione con i ruoli di $\eta$ e $\varepsilon$ scambiati, e l'@exr:mnd-from-adjunction la esplicita.
:::

::: lean thm:mnd-from-adjunction
:::

Seguono tre esempi.

1. *Liste.* Sia $F \colon \mathsf{Set} \to \mathsf{Mon}$ che manda $S$ nel monoide libero $S^\ast$, e sia $G$ il funtore dimenticante. Allora $G F(S) = S^\ast$, e $\eta_S(s) = [s]$. La counità $\varepsilon_M$ moltiplica una lista di elementi di un monoide $M$. In $M = S^\ast$ concatena una lista di liste, quindi $\mu_S$ appiattisce. Questa è la monade delle liste.
2. *Maybe.* Sia $F$ che manda un insieme $X$ nell'insieme puntato $(X + 1, \ast)$, e sia $G$ il funtore che dimentica il punto base. Un'applicazione di insiemi puntati $X + 1 \to Y$ è un'applicazione $X \to Y$, poiché $\ast$ deve andare nel punto base. La counità $\varepsilon_{(Y, y_0)} \colon G(Y) + 1 \to Y$ è l'identità su $Y$ e manda $\ast$ in $y_0$. In $F(X)$ fonde i due nuovi punti. Questa è la monade Maybe.
3. *Spazi discreti.* Per $D \dashv U$ (@prop:adj-discrete-indiscrete), $U D(S) = S$ e sia $\eta$ sia $\mu$ sono identità. La monade su $\mathsf{Set}$ è la monade identità. La comonade $D U$ su $\mathsf{Top}$ è il seconda comonade qui sopra.

Anche altre due monadi della @sec:mnd-examples provengono da aggiunzioni. La monade delle azioni proviene dal $G$-insieme libero $G \times X$ e dal funtore dimenticante. La monade delle parti proviene dal reticolo completo libero, rispetto agli estremi superiori, come mostra la @sec:mnd-algebras. Una connessione di Galois $f \dashv g$ tra insiemi parzialmente ordinati dà l'operatore di chiusura $g \circ f$, che è la monade dell'aggiunzione.

::: check chk:mnd-definition
1. Qual è la monade $G F$ dell'aggiunzione $- \times Y \dashv (-)^Y$ su $\mathsf{Set}$? Scrivi $\eta_X$.
2. Sull'insieme parzialmente ordinato $\{0 < 1 < 2\}$, l'applicazione $c$ con $c(0) = 1$, $c(1) = 1$ e $c(2) = 2$ è una monade? E l'applicazione con $c(0) = 2$, $c(1) = 1$ e $c(2) = 2$?
3. Per l'aggiunzione del gruppo libero, descrivi $\mu_S$ su una parola di parole.
:::
