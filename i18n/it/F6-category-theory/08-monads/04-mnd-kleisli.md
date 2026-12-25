---
title: Le categorie di Kleisli ed Eilenberg-Moore
source: content/F6-category-theory/08-monads/04-mnd-kleisli.md
source_hash: "9860b141"
translator: agent
reviewed_by: ""
---

Ogni aggiunzione dà una monade. Questa sezione fa il percorso inverso: ogni monade deriva da un'aggiunzione, anzi da due. La categoria di Kleisli usa solo le algebre libere, mentre la categoria di Eilenberg-Moore usa tutte le algebre. Tra le aggiunzioni con una data monade, queste due sono la più piccola e la più grande.

## La categoria di Kleisli

::: definition def:mnd-kleisli (Categoria di Kleisli)
Sia $(T, \eta, \mu)$ una monade su $\mathcal{C}$. La **categoria di Kleisli** $\mathcal{C}_T$ ha come oggetti gli oggetti di $\mathcal{C}$. Un morfismo $X \to Y$ in $\mathcal{C}_T$ è un morfismo $f \colon X \to T(Y)$ in $\mathcal{C}$. Il composto di $f \colon X \to T(Y)$ e $g \colon Y \to T(Z)$ è
$$ g \circ_T f = \mu_Z \circ T(g) \circ f , $$
e l'identità di $X$ è $\eta_X$.
:::

::: lean def:mnd-kleisli
:::

Le leggi di una categoria seguono dalle leggi della monade. Per $f \colon X \to T(Y)$, la naturalità di $\eta$ e la legge unitaria sinistra danno $f \circ_T \eta_X = \mu_Y \circ T(f) \circ \eta_X = \mu_Y \circ \eta_{T(Y)} \circ f = f$. La legge unitaria destra dà $\eta_Y \circ_T f = \mu_Y \circ T(\eta_Y) \circ f = f$. Per $h \colon Z \to T(W)$, la naturalità di $\mu$ e la legge associativa danno
$$ h \circ_T (g \circ_T f) = \mu_W \circ \mu_{T(W)} \circ T(T(h)) \circ T(g) \circ f = \mu_W \circ T(\mu_W \circ T(h) \circ g) \circ f = (h \circ_T g) \circ_T f . $$

Seguono tre casi particolari. In ciascuno un morfismo di Kleisli è un'applicazione con un effetto: può fallire, può avere più valori, oppure può avere una lista di valori.

::: proposition prop:mnd-maybe-partial (Funzioni parziali come morfismi di Kleisli)
La categoria di Kleisli della monade Maybe è isomorfa alla categoria $\mathsf{Par}$ degli insiemi e delle funzioni parziali. Il funtore è l'identità sugli oggetti e legge $f \colon X \to Y + 1$ come la funzione parziale definita sugli $x$ con $f(x) \ne \ast$.
:::

::: proof
Ogni funzione parziale da $X$ a $Y$ deriva da un'unica applicazione $X \to Y + 1$, quindi il funtore è una biiezione su ogni insieme Hom. L'identità $\eta_X$ è l'inclusione $X \to X + 1$, che è definita ovunque. Siano $f \colon X \to Y + 1$ e $g \colon Y \to Z + 1$. L'applicazione $T(g)$ è $g$ su $Y$ e manda $\ast$ nel nuovo punto esterno, e $\mu_Z$ fonde i due punti nuovi. Quindi $(g \circ_T f)(x)$ è $g(f(x))$ quando $f(x) \in Y$, e $\ast$ quando $f(x) = \ast$. Questo è il composto di funzioni parziali: è definito in $x$ quando $f$ è definita in $x$ e $g$ è definita in $f(x)$.
:::

::: lean prop:mnd-maybe-partial
:::

La @fig:mnd-kleisli calcola un composto di funzioni parziali in questo modo.

::: figure fig:mnd-kleisli {fig=f6-mnd-kleisli width=0.95}
Il composto di Kleisli di due applicazioni parziali, per la monade Maybe su $X = \{0, 1, 2, 3\}$. A sinistra: $f \colon X \to X + 1$ manda $0, 1, 3$ in $1, 3, 0$ e $2$ nel punto nuovo $\star$, e $g \colon X \to X + 1$ manda $0, 2, 3$ in $2, 3, 1$ e $1$ in $\star$. L'applicazione $T(g)$ estende $g$ con $\star \mapsto \star$, e $\mu$ fonde i due punti nuovi. A destra: il composto $\mu \circ T(g) \circ f$ è il composto delle applicazioni parziali. È definito su $2$ dei $4$ punti, con $1 \mapsto 1$ e $3 \mapsto 2$. Il programma calcola il composto in entrambi i modi e verifica che coincidano. Verifica le leggi di identità della categoria di Kleisli su tutte le $625$ applicazioni da $X$ a $X + 1$, e la legge associativa per $f$ tra due qualsiasi di esse.
:::

Gli altri due casi particolari sono i seguenti.

1. *Relazioni.* Un'applicazione $f \colon X \to \mathcal{P}(Y)$ è una [[relation|relazione]] $R_f = \{(x, y) : y \in f(x)\}$ da $X$ a $Y$. Il composto di Kleisli manda $x$ in $\bigcup_{y \in f(x)} g(y)$. Quindi $z \in (g \circ_T f)(x)$ quando esiste un $y$ tale che $(x, y) \in R_f$ e $(y, z) \in R_g$. Questo è il composto di relazioni, quindi la categoria di Kleisli della monade delle parti è la categoria $\mathsf{Rel}$ degli insiemi e delle relazioni.
2. *Liste.* Un'applicazione $f \colon X \to Y^\ast$ dà una lista di valori per ogni ingresso. Il composto applica $g$ a ogni elemento di $f(x)$ e concatena le liste. Per $f(1) = [2, 3]$, $g(2) = [5]$ e $g(3) = [6, 7]$, il composto manda $1$ in $[5, 6, 7]$.

Il pacchetto `monad` compone i morfismi di Kleisli tramite l'@alg:mnd-kleisli.

::: algorithm alg:mnd-kleisli (Composto di Kleisli su insiemi finiti)
1. calcola la tabella di $T(g) \colon T(Y) \to T(T(Z))$ e la tabella di $\mu_Z$
2. per ogni $x \in X$
3. | sia $h(x) = \mu_Z(T(g)(f(x)))$
4. restituisci $h$
:::

::: lean alg:mnd-kleisli
:::

Il costo è di $O(|X|)$ passi dopo le tabelle del passo 1, che costano $O(|T(Y)| + |T(T(Z))|)$. Ecco il ciclo.

```go file=examples/F6/monad/monad.go region=kleisli
Tg := T.Map(g, T.Size(k)) // T(g): T(Y) → T(T(Z))
mu := T.Mult(k)           // μ: T(T(Z)) → T(Z)
h := make([]int, len(f))
for x, y := range f {
    h[x] = mu[Tg[y]]
}
```

## La categoria di Eilenberg-Moore

::: definition def:mnd-eilenberg-moore (Categoria di Eilenberg-Moore)
Sia $T$ una monade su $\mathcal{C}$. La **categoria di Eilenberg-Moore** $\mathcal{C}^T$ ha come oggetti le algebre per $T$ e come morfismi i morfismi di algebre. Il funtore dimenticante $U^T \colon \mathcal{C}^T \to \mathcal{C}$ manda $(X, a)$ in $X$.
:::

::: lean def:mnd-eilenberg-moore
:::

Per la @sec:mnd-algebras, la categoria di Eilenberg-Moore della monade delle liste è $\mathsf{Mon}$, e quella della monade Maybe è la categoria degli insiemi puntati. Quella della monade delle parti è la categoria dei reticoli completi e delle applicazioni che conservano gli estremi superiori.

::: theorem thm:mnd-eilenberg-moore (Ogni monade deriva da un'aggiunzione)
Sia $T$ una monade su $\mathcal{C}$.

1. Il funtore $F^T \colon \mathcal{C} \to \mathcal{C}^T$ con $F^T(X) = (T(X), \mu_X)$ e $F^T(f) = T(f)$ è aggiunto sinistro di $U^T$. L'unità è $\eta$, la counità in $(Y, b)$ è $b$, e la monade di $F^T \dashv U^T$ è $T$.
2. Il funtore $F_T \colon \mathcal{C} \to \mathcal{C}_T$ con $F_T(X) = X$ e $F_T(f) = \eta_Y \circ f$ è aggiunto sinistro di $G_T \colon \mathcal{C}_T \to \mathcal{C}$, con $G_T(Y) = T(Y)$ e $G_T(g) = \mu_Z \circ T(g)$. La monade di $F_T \dashv G_T$ è $T$.
:::

::: proof
1. La coppia $(T(X), \mu_X)$ è l'algebra libera della @sec:mnd-algebras, e $T(f)$ è un morfismo di algebre. La legge associativa $b \circ \mu_Y = b \circ T(b)$ dice che $b \colon (T(Y), \mu_Y) \to (Y, b)$ è un morfismo di algebre. Per un morfismo di algebre $h \colon (Y, b) \to (Y', b')$, la naturalità della counità è $h \circ b = b' \circ T(h)$, che è la definizione. Le identità triangolari sono $\mu_X \circ T(\eta_X) = 1$ e $b \circ \eta_Y = 1$, la legge unitaria destra e la legge unitaria dell'algebra. Per il @thm:adj-unit-counit questa è un'aggiunzione. La sua monade è $U^T F^T = T$, con unità $\eta$ e moltiplicazione $U^T(\mu_X) = \mu_X$.
2. Il funtore $F_T$ conserva i composti, poiché $F_T(g) \circ_T F_T(f) = \mu \circ T(\eta) \circ T(g) \circ \eta \circ f = \eta \circ g \circ f$ per la legge unitaria e la naturalità di $\eta$. Il funtore $G_T$ conserva i composti, poiché $G_T(g \circ_T f) = \mu \circ T(\mu) \circ T(T(g)) \circ T(f) = \mu \circ T(g) \circ \mu \circ T(f)$ per la legge associativa e la naturalità di $\mu$. Entrambi conservano le identità, poiché $F_T(1_X) = \eta_X$ e $G_T(\eta_X) = \mu_X \circ T(\eta_X) = 1$. Gli insiemi Hom $\mathcal{C}_T(F_T(X), Y)$ e $\mathcal{C}(X, G_T(Y))$ sono entrambi l'insieme dei morfismi $X \to T(Y)$. In termini di unità e counità, l'unità è $\eta_X$ e la counità in $Y$ è $1_{T(Y)}$, letto come morfismo di Kleisli $T(Y) \to Y$. Le identità triangolari sono $1_{T(X)} \circ_T (\eta_{T(X)} \circ \eta_X) = \eta_X$ e $\mu_Y \circ \eta_{T(Y)} = 1$. Per $g \colon Y \to T(Y')$, la naturalità della counità dice $\mu_{Y'} \circ T(g) = \mu_{Y'} \circ \eta_{T(Y')} \circ \mu_{Y'} \circ T(g)$, che è la legge unitaria sinistra. Infine, $G_T F_T(f) = \mu_Y \circ T(\eta_Y) \circ T(f) = T(f)$ e $G_T(1_{T(X)}) = \mu_X$.
:::

::: lean thm:mnd-eilenberg-moore
:::

## Kleisli è iniziale, Eilenberg-Moore è terminale

Fissa una monade $T$ su $\mathcal{C}$. Considera tutte le aggiunzioni $F \dashv G$, con $F \colon \mathcal{C} \to \mathcal{D}$, la cui monade è $T$. Il @thm:mnd-eilenberg-moore ne dà due, e la @fig:mnd-adjunctions mostra come si confrontano con qualsiasi altra.

::: figure fig:mnd-adjunctions {fig=f6-mnd-adjunctions width=0.85}
L'aggiunzione di Kleisli, l'aggiunzione di Eilenberg-Moore e un'aggiunzione $F \dashv G$ con la stessa monade $T$, collegate dai due funtori di confronto. Le tre aggiunzioni $F_T \dashv G_T$, $F \dashv G$ e $F^T \dashv U^T$ hanno tutte la monade $T$ su $\mathcal{C}$. Il funtore di confronto $L$ va dalla categoria di Kleisli $\mathcal{C}_T$ a $\mathcal{D}$, e il funtore di confronto $K$ va da $\mathcal{D}$ alla categoria di Eilenberg-Moore $\mathcal{C}^T$. Soddisfano $L \circ F_T = F$, $G \circ L = G_T$, $K \circ F = F^T$ e $U^T \circ K = G$. Il programma verifica queste quattro equazioni per la monade Maybe, con $\mathcal{D}$ la categoria degli insiemi puntati, su tutti gli oggetti e i morfismi tra insiemi con al massimo $3$ punti.
:::

::: theorem thm:mnd-initial-terminal (Kleisli è iniziale ed Eilenberg-Moore è terminale)
Sia $F \dashv G$ un'aggiunzione con unità $\eta$, counità $\varepsilon$ e monade $T$, dove $F \colon \mathcal{C} \to \mathcal{D}$.

1. Esiste esattamente un funtore $K \colon \mathcal{D} \to \mathcal{C}^T$ con $U^T \circ K = G$ e $K \circ F = F^T$. È $K(Y) = (G(Y), G(\varepsilon_Y))$ e $K(h) = G(h)$.
2. Esiste esattamente un funtore $L \colon \mathcal{C}_T \to \mathcal{D}$ con $G \circ L = G_T$ e $L \circ F_T = F$. È $L(X) = F(X)$ e $L(f) = \varepsilon_{F(Y)} \circ F(f)$ per $f \colon X \to T(Y)$.
:::

::: lean thm:mnd-initial-terminal
:::

Il funtore $K$ è il **funtore di confronto** dell'aggiunzione.

::: proof
Dimostriamo il punto 1; il punto 2 è l'@exr:mnd-initial-terminal. Intanto, $K(Y)$ è un'algebra. La legge unitaria $G(\varepsilon_Y) \circ \eta_{G(Y)} = 1$ è un'identità triangolare. La naturalità di $\varepsilon$ nel morfismo $\varepsilon_Y$ dà $\varepsilon_Y \circ \varepsilon_{F G(Y)} = \varepsilon_Y \circ F G(\varepsilon_Y)$. Applicando $G$ si ottiene la legge associativa
$$ G(\varepsilon_Y) \circ \mu_{G(Y)} = G(\varepsilon_Y) \circ T(G(\varepsilon_Y)) . $$
Per $h \colon Y \to Y'$, la naturalità di $\varepsilon$ in $h$ dà $G(h) \circ G(\varepsilon_Y) = G(\varepsilon_{Y'}) \circ T(G(h))$, quindi $G(h)$ è un morfismo di algebre. Quindi $K$ è un funtore, e $U^T \circ K = G$. Inoltre $K(F(X)) = (T(X), G(\varepsilon_{F(X)})) = (T(X), \mu_X) = F^T(X)$, e $K(F(f)) = T(f)$.

Per l'unicità, sia $K'$ un funtore con le due proprietà. Allora $K'(h) = G(h)$, e $K'(Y) = (G(Y), b)$ per una qualche applicazione di struttura $b$. Il funtore $K'$ manda $\varepsilon_Y \colon F(G(Y)) \to Y$ in un morfismo di algebre $G(\varepsilon_Y) \colon (T(G(Y)), \mu_{G(Y)}) \to (G(Y), b)$, poiché $K' F = F^T$. Quindi $G(\varepsilon_Y) \circ \mu_{G(Y)} = b \circ T(G(\varepsilon_Y))$. Componi entrambi i membri con $T(\eta_{G(Y)})$ a destra. Il membro di sinistra diventa $G(\varepsilon_Y)$ per la legge unitaria destra. Il membro di destra diventa $b \circ T(G(\varepsilon_Y) \circ \eta_{G(Y)}) = b$ per un'identità triangolare. Quindi $b = G(\varepsilon_Y)$ e $K' = K$.
:::

Seguono tre casi particolari.

1. Per l'aggiunzione del monoide libero, $K(M)$ è l'insieme $M$ con l'applicazione che moltiplica una lista. Per il @thm:mnd-list-monoids, $K \colon \mathsf{Mon} \to \mathsf{Set}^T$ è un isomorfismo di categorie.
2. Per gli insiemi puntati della @sec:mnd-definition, $K(Y, y_0)$ è l'algebra per la monade Maybe con $a(\ast) = y_0$. Anche qui $K$ è un isomorfismo. Qui $L$ manda una funzione parziale $X \to Y$ nell'applicazione $X + 1 \to Y + 1$ che manda $\ast$ e i punti in cui la funzione non è definita in $\ast$.
3. Per $D \dashv U$ su $\mathsf{Top}$, la monade è l'identità. La sua unica algebra su un insieme $X$ è $(X, 1_X)$, quindi $\mathsf{Set}^T = \mathsf{Set}$ e $K = U$. Questo $K$ non è pieno: l'applicazione identità dallo spazio indiscreto su $\{0, 1\}$ a quello discreto non è continua. Quindi $K$ non è un'equivalenza (@thm:eqv-criterion).

::: check chk:mnd-kleisli
1. Nella categoria di Kleisli della monade delle parti, qual è il morfismo identità di $X$ come relazione?
2. Per la monade delle liste, sia $f(x) = [x, x]$ e $g(x) = [x, x + 1]$ su $\mathbb{N}$. Calcola $(g \circ_T f)(0)$ e $(f \circ_T g)(0)$.
3. Per l'aggiunzione del gruppo libero, qual è l'algebra $K(G)$ per un gruppo $G$?
:::
