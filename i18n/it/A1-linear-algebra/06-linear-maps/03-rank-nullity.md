---
title: Il teorema del rango
source: content/A1-linear-algebra/06-linear-maps/03-rank-nullity.md
source_hash: "1dc024b6"
translator: agent
reviewed_by: ""
---

Un'applicazione lineare può perdere informazioni e può non raggiungere una parte dello spazio di arrivo. Il nucleo misura la perdita, e l'immagine misura ciò che l'applicazione raggiunge. Quando il dominio ha dimensione finita, le dimensioni dei due sono legate da una sola equazione. È il teorema più usato sulle applicazioni lineari.

::: definition def:rank-of-map (Rango di un'applicazione lineare)
Sia $T \colon V \to W$ lineare, con $\operatorname{im} T$ di dimensione finita. Il **rango di un'applicazione lineare** $T$ è la dimensione della sua immagine, $\operatorname{rank} T = \dim \operatorname{im} T$.
:::

::: definition def:nullity (Nullità)
Sia $T \colon V \to W$ lineare, con $\ker T$ di dimensione finita. La **nullità** di $T$ è la dimensione del suo nucleo, $\dim \ker T$.
:::

Per l'applicazione di una matrice $A$, l'immagine è lo spazio delle colonne, e la sua dimensione è il numero di pivot per l'@alg:pivot-columns-basis. Quindi il rango dell'applicazione è il rango della matrice della @def:rank, e la notazione $\operatorname{rank} A$ significa la stessa cosa in entrambi i sensi. Il nucleo è lo spazio nullo, e per il @thm:rank-nullity del Capitolo 2 la sua dimensione è il numero $n - r$ di soluzioni speciali.

## Il teorema

Nel Capitolo 2 abbiamo contato per una matrice: $r$ colonne con pivot e $n - r$ colonne libere, quindi $r + (n - r) = n$. Lo stesso conteggio vale per ogni applicazione lineare, con una dimostrazione che usa le basi al posto dei pivot.

::: theorem thm:rank-nullity-maps (teorema del rango)
Sia $V$ uno spazio vettoriale di dimensione finita, e sia $T \colon V \to W$ lineare. Allora l'immagine di $T$ ha dimensione finita, e
$$ \dim V = \dim \ker T + \dim \operatorname{im} T . $$ {#eq:rank-nullity-maps}
:::

::: proof
Il nucleo è un sottospazio di $V$, quindi ammette una base $\mathbf{k}_1, \dots, \mathbf{k}_q$ per la @prop:subspace-dimension, con $q = \dim \ker T$. Per il @thm:basis-exists possiamo estendere questa lista linearmente indipendente a una base $\mathbf{k}_1, \dots, \mathbf{k}_q, \mathbf{v}_1, \dots, \mathbf{v}_r$ di $V$, quindi $\dim V = q + r$. Mostriamo che $T\mathbf{v}_1, \dots, T\mathbf{v}_r$ è una base di $\operatorname{im} T$. Allora $\dim \operatorname{im} T = r$, e il teorema segue.

Generano l'immagine. Ogni $\mathbf{v}$ in $V$ è $\sum a_i\mathbf{k}_i + \sum b_j\mathbf{v}_j$, quindi per l'@eq:linear-combination-map $T\mathbf{v} = \sum a_i\,T\mathbf{k}_i + \sum b_j\,T\mathbf{v}_j = \sum b_j\,T\mathbf{v}_j$, poiché $T\mathbf{k}_i = \mathbf{0}$.

Sono linearmente indipendenti. Supponiamo che $\sum b_j\,T\mathbf{v}_j = \mathbf{0}$. Allora $T(\sum b_j\mathbf{v}_j) = \mathbf{0}$, quindi $\sum b_j\mathbf{v}_j$ sta nel nucleo, ed è una combinazione $\sum a_i\mathbf{k}_i$. Questo dà $\sum a_i\mathbf{k}_i - \sum b_j\mathbf{v}_j = \mathbf{0}$. La lista dei $\mathbf{k}_i$ e dei $\mathbf{v}_j$ è una base, quindi tutti gli $a_i$ e tutti i $b_j$ sono nulli.
:::

La dimostrazione dice più del conteggio. I vettori $\mathbf{v}_1, \dots, \mathbf{v}_r$ che completano una base del nucleo vengono mandati da $T$ in una base dell'immagine. Quindi $T$ scarta le $q$ direzioni del nucleo e mantiene senza perdite le altre $r$ direzioni.

A parole: la dimensione del dominio è la nullità più il rango. Ogni dimensione di $V$ o si perde nel nucleo o si conserva nell'immagine. Lo spazio di arrivo $W$ non ha alcun ruolo nel conteggio, e può anche avere dimensione infinita.

::: example ex:rank-nullity (Contare le dimensioni)
1. La derivata $D \colon \mathcal{P}_3 \to \mathcal{P}_3$ ha le costanti come nucleo e $\mathcal{P}_2$ come immagine: $4 = 1 + 3$.
2. La traccia $\mathbb{R}^{2 \times 2} \to \mathbb{R}$ non è l'applicazione nulla, quindi la sua immagine è $\mathbb{R}$, di dimensione 1. Il suo nucleo ha dimensione $4 - 1 = 3$, il che è coerente con i tre elementi liberi $a$, $b$, $c$ dell'@ex:kernel-image.
3. L'applicazione $A \mapsto A - A^{\mathsf T}$ su $\mathbb{R}^{3 \times 3}$ ha come nucleo le matrici simmetriche, di dimensione 6. Quindi la sua immagine ha dimensione $9 - 6 = 3$. L'immagine sta nello spazio delle matrici con $A^{\mathsf T} = -A$, che ha anch'esso dimensione 3, quindi l'immagine è tutto quello spazio.
:::

L'ultimo esempio mostra l'uso tipico del teorema: troviamo il nucleo, che spesso è facile, e il teorema dà la dimensione dell'immagine, che spesso è più difficile da vedere. La @fig:rank-nullity segue le potenze della derivata, dove entrambi i numeri cambiano passo dopo passo.

::: figure fig:rank-nullity {fig=a1-rank-nullity width=0.75}
Rango e nullità delle potenze $D^k$ della derivata su $\mathcal{P}_3$, per $k = 0, \dots, 4$. Il nucleo di $D^k$ è $\mathcal{P}_{k-1}$, i polinomi di grado minore di $k$, e l'immagine è $\mathcal{P}_{3-k}$. Ogni barra ha lunghezza $\dim \mathcal{P}_3 = 4$: al crescere di $k$, la nullità prende una dimensione a ogni passo dal rango.
:::

## Che cosa il conteggio esclude

Il teorema del rango esclude molte applicazioni prima ancora di guardarle. L'immagine di $T$ è un sottospazio di $W$, quindi la sua dimensione è al massimo $\dim W$. Il nucleo è $\{\mathbf{0}\}$ esattamente quando la sua dimensione è 0.

::: corollary cor:dimension-bounds (Limiti di dimensione)
Siano $V$ e $W$ di dimensione finita, e sia $T \colon V \to W$ lineare. Se $T$ è iniettiva, allora $\dim V \le \dim W$. Se $T$ è suriettiva, allora $\dim V \ge \dim W$.
:::

::: proof
Se $T$ è iniettiva, il nucleo è $\{\mathbf{0}\}$ per la @prop:kernel-injective, quindi $\dim V = \dim \operatorname{im} T \le \dim W$ per la @prop:subspace-dimension. Se $T$ è suriettiva, l'immagine è $W$, quindi $\dim V = \dim \ker T + \dim W \ge \dim W$.
:::

Quindi un'applicazione lineare non può mandare $\mathbb{R}^3$ in $\mathbb{R}^2$ senza perdite, e non può riempire $\mathbb{R}^3$ da $\mathbb{R}^2$. Per le matrici, il primo enunciato è il @cor:more-unknowns del Capitolo 2: una matrice $m \times n$ con $n > m$ ha un nucleo diverso da $\{\mathbf{0}\}$, quindi $A\mathbf{x} = \mathbf{0}$ ha una soluzione diversa da $\mathbf{0}$. Il secondo enunciato dice che un sistema $A\mathbf{x} = \mathbf{b}$ con più equazioni che incognite non ha soluzione per un certo $\mathbf{b}$.

Quando le due dimensioni sono uguali, le due proprietà diventano una sola.

::: corollary cor:injective-iff-surjective (Iniettiva equivale a suriettiva)
Siano $V$ e $W$ della stessa dimensione finita $n$, e sia $T \colon V \to W$ lineare. Allora $T$ è iniettiva esattamente quando è suriettiva. In particolare questo vale per ogni operatore su uno spazio di dimensione finita.
:::

::: proof
Per la @prop:kernel-injective, $T$ è iniettiva esattamente quando $\dim \ker T = 0$. Per l'@eq:rank-nullity-maps questo vale esattamente quando $\dim \operatorname{im} T = n$. Un sottospazio di $W$ di dimensione $n = \dim W$ è tutto $W$ per la @prop:subspace-dimension, quindi questo vale esattamente quando $T$ è suriettiva.
:::

Per una matrice quadrata, questo dice che $A\mathbf{x} = \mathbf{b}$ ha una soluzione per ogni $\mathbf{b}$ esattamente quando $A\mathbf{x} = \mathbf{0}$ ha solo la soluzione $\mathbf{0}$. Esistenza per tutti i termini noti e unicità sono la stessa proprietà. Il @thm:invertible-matrix raccoglie tutto questo con le altre forme di invertibilità.

::: example ex:interpolation-map (Interpolazione)
Siano $a_0, a_1, \dots, a_n$ $n + 1$ numeri distinti, e sia $E \colon \mathcal{P}_n \to \mathbb{R}^{n+1}$ che manda $p$ nei suoi valori $(p(a_0), \dots, p(a_n))$. Ogni valore è una valutazione, quindi $E$ è lineare. Se $Ep = \mathbf{0}$, allora $p$ ha $n + 1$ radici, e un polinomio di grado al massimo $n$ con più di $n$ radici è il polinomio nullo. Quindi $E$ è iniettiva. Entrambi gli spazi hanno dimensione $n + 1$, quindi per il @cor:injective-iff-surjective $E$ è anche suriettiva. Quindi per qualsiasi valori $b_0, \dots, b_n$ esiste esattamente un polinomio di grado al massimo $n$ con $p(a_i) = b_i$ per ogni $i$.
:::

Non abbiamo costruito il polinomio. L'unicità, che era facile da dimostrare, ha dato l'esistenza senza altro lavoro. Questo schema appare spesso: per un operatore su uno spazio di dimensione finita, se si dimostra che $T\mathbf{v} = \mathbf{0}$ comporta $\mathbf{v} = \mathbf{0}$, allora ogni equazione $T\mathbf{v} = \mathbf{w}$ ha una soluzione.

::: pitfall pit:infinite-dimension
Il @cor:injective-iff-surjective richiede la dimensione finita. Nello spazio di tutte le successioni, lo spostamento a destra $R$ è iniettivo ma non suriettivo, poiché nessuna immagine inizia con un elemento non nullo. Lo spostamento a sinistra $L$ è suriettivo ma non iniettivo, poiché $L(1, 0, 0, \dots) = \mathbf{0}$. L'integrale $J$ nello spazio $\mathcal{P}$ di tutti i polinomi è iniettivo, ma non suriettivo.
:::

::: pitfall pit:rank-nullity-target
Il teorema del rango conta la dimensione del dominio, non dello spazio di arrivo. Per $T \colon \mathbb{R}^2 \to \mathbb{R}^5$ il rango è al massimo 2, e $\dim \ker T + \dim \operatorname{im} T = 2$, non 5.
:::

Nella libreria Lean di questo libro, il teorema del rango del Capitolo 2 per una matrice è il teorema `Math3.A1.rank_add_finrank_ker`, e il teorema di questa sezione per un'applicazione lineare deriva da `LinearMap.finrank_range_add_finrank_ker` di Mathlib. Il commento di ciascuno dei due teoremi Lean nomina l'altro.

::: lean thm:rank-nullity-maps
:::

::: check chk:rank-nullity
1. Un'applicazione lineare $T \colon \mathbb{R}^5 \to \mathbb{R}^3$ è suriettiva. Qual è la dimensione del suo nucleo?
2. Un'applicazione lineare da $\mathcal{P}_4$ a $\mathbb{R}^{2 \times 2}$ può essere iniettiva?
3. Trova il rango e la nullità dell'applicazione $p \mapsto p(1)$ da $\mathcal{P}_3$ a $\mathbb{R}$.
:::
