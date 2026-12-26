---
title: Dimensione di Krull
source: content/A7-commutative-algebra/01-prime-spectrum/07-prsp-dimension.md
source_hash: "a3f43387"
translator: agent
reviewed_by: ""
---

Un punto sta su una curva, e una curva sta su una superficie. Nella @fig:prsp-opening il punto chiuso $(2, x)$ sta sulla fibra $V(2)$, che sta nella superficie intera $V(0)$. Per il @thm:prsp-irreducible questi insiemi chiusi irriducibili sono i primi $(2, x) \supsetneq (2) \supsetneq (0)$. Contare i passi in catene del genere dà una dimensione per ogni anello.

::: definition def:prsp-chain (Catena di ideali primi)
Una **catena di ideali primi** di lunghezza $n$ in un anello $A$ è una successione $\mathfrak{p}_0 \subsetneq \mathfrak{p}_1 \subsetneq \dots \subsetneq \mathfrak{p}_n$ di ideali primi di $A$.
:::

::: lean def:prsp-chain
:::

La lunghezza conta le inclusioni strette, non i primi. Un singolo primo è una catena di lunghezza $0$.

::: definition def:prsp-krull-dimension (Dimensione di Krull)
La **dimensione di Krull** $\dim A$ di un anello non nullo $A$ è l'estremo superiore delle lunghezze delle catene di ideali primi di $A$. È un numero $0, 1, 2, \dots$ oppure $\infty$. Per l'anello nullo poniamo $\dim 0 = -\infty$.
:::

::: lean def:prsp-krull-dimension
:::

::: definition def:prsp-height (Altezza di un ideale primo)
L'**altezza di un ideale primo** $\mathfrak{p}$ di $A$ è l'estremo superiore $\operatorname{ht}(\mathfrak{p})$ delle lunghezze delle catene di ideali primi $\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_n = \mathfrak{p}$ che terminano in $\mathfrak{p}$.
:::

::: lean def:prsp-height
:::

L'anello nullo non ha catene, e l'estremo superiore dell'insieme vuoto è $-\infty$. L'altezza di $\mathfrak{p}$ guarda verso il basso a partire da $\mathfrak{p}$, e i primi minimali sono i primi di altezza $0$. Il Capitolo 2 mostra che $\operatorname{ht}(\mathfrak{p})$ è la dimensione di un anello che vede solo i primi contenuti in $\mathfrak{p}$, la localizzazione in $\mathfrak{p}$.

::: example ex:prsp-dim-small (Anelli di dimensione 0 e 1)
Un campo ha l'unico primo $(0)$, quindi la sua dimensione è $0$. L'anello $k[x]/(x^2)$ ha un solo primo, quindi anche la sua dimensione è $0$. L'anello $\mathbb{Z}/12$ ha i primi $(2)$ e $(3)$, e nessuno contiene l'altro, quindi $\dim\mathbb{Z}/12 = 0$. Un anello di dimensione $0$ è un anello in cui ogni primo è massimale.

Sia $A$ un dominio a ideali principali che non è un campo, come $\mathbb{Z}$ o $k[x]$. Un primo non nullo è $(p)$ con $p$ irriducibile, ed è massimale (@prop:ufd-pid-irreducible-maximal). Quindi ogni catena ha la forma $(0) \subsetneq (p)$ oppure è più corta. Un elemento non nullo e non invertibile sta in un ideale massimale, che non è $(0)$, quindi una catena del genere esiste e $\dim A = 1$. Qui $\operatorname{ht}(0) = 0$ e $\operatorname{ht}(p) = 1$.
:::

Per il @thm:prsp-irreducible una catena di primi $\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_n$ è la stessa cosa di una catena $V(\mathfrak{p}_0) \supsetneq \dots \supsetneq V(\mathfrak{p}_n)$ di insiemi chiusi irriducibili. Quindi $\dim A$ è l'estremo superiore delle lunghezze delle catene di sottoinsiemi chiusi irriducibili di $\operatorname{Spec} A$. Questa definizione ha senso per ogni spazio topologico. Mathlib la formula come `topologicalKrullDim` e dimostra che coincide con `ringKrullDim` per uno spettro. Per $\operatorname{Spec}\mathbb{Z}$ le catene più lunghe sono $\operatorname{Spec}\mathbb{Z} \supsetneq \{(p)\}$, di lunghezza $1$, quindi $\operatorname{Spec}\mathbb{Z}$ è una curva.

::: proposition prop:prsp-dim-zx (La dimensione di $\mathbb{Z}[x]$)
$\dim\mathbb{Z}[x] = 2$.
:::

::: proof
La catena $(0) \subsetneq (2) \subsetneq (2, x)$ ha lunghezza $2$. Qui $(2)$ è primo perché $\mathbb{Z}[x]/(2) \cong \mathbb{F}_2[x]$ è un dominio, e $(2, x)$ è massimale perché $\mathbb{Z}[x]/(2, x) \cong \mathbb{F}_2$. Le inclusioni sono strette, perché $x \notin (2)$ e $2 \neq 0$. Quindi $\dim\mathbb{Z}[x] \ge 2$.

Per la disuguaglianza opposta usiamo due fatti che l'@exr:prsp-dim-zx dimostra. Primo, un primo non nullo $P$ con $P \cap \mathbb{Z} = 0$ è $(f)$ per un $f$ irriducibile di grado positivo. Secondo, ogni primo strettamente più grande di un $(f)$ del genere contiene un numero primo. Sia $P_0 \subsetneq \dots \subsetneq P_n$ una catena. Gli ideali $P_i \cap \mathbb{Z}$ sono primi di $\mathbb{Z}$ che crescono con $i$, quindi quelli iniziali sono $0$ e gli altri sono uno stesso ideale $(p)$. Per il secondo fatto, al più due primi della catena intersecano $\mathbb{Z}$ in $0$, cioè $(0)$ e un $(f)$. I primi con $P_i \cap \mathbb{Z} = (p)$ stanno in $V(p) \cong \operatorname{Spec}\mathbb{F}_p[x]$, di dimensione $1$, quindi ce ne sono al più due. Se ce ne sono due, il più piccolo è $(p)$, il punto generico della fibra. Quindi una catena di lunghezza $3$ sarebbe $(0) \subsetneq (f) \subsetneq (p) \subsetneq P_3$. Allora $p$ dividerebbe $f$, il che è impossibile per un $f$ irriducibile di grado positivo. Quindi $n \le 2$.
:::

::: lean prop:prsp-dim-zx
:::

Lo stesso conteggio mostra che cosa sono i tre tipi di punti. I punti chiusi $(p, f)$ hanno altezza $2$, i primi $(p)$ e $(f)$ hanno altezza $1$, e $(0)$ ha altezza $0$. La @fig:prsp-chain mostra la catena della dimostrazione come una superficie, una curva e un punto.

::: figure fig:prsp-chain {fig=a7-prsp-chain width=0.9}
La catena $(0) \subsetneq (2) \subsetneq (2, x)$ in $\operatorname{Spec}\mathbb{Z}[x]$, letta come insiemi chiusi: la superficie intera $V(0)$, la fibra $V(2)$ sopra $2$, e il punto chiuso $V(2, x)$. Una catena di primi di lunghezza $2$ è una catena di insiemi chiusi irriducibili di lunghezza $2$.
:::

::: proposition prop:prsp-height-dim (Altezza e dimensione)
Per ogni primo $\mathfrak{p}$ di un anello $A$,
$$ \operatorname{ht}(\mathfrak{p}) + \dim A/\mathfrak{p} \le \dim A . $$ {#eq:prsp-height-dim}
:::

::: proof
Prendiamo una catena $\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_r = \mathfrak{p}$ in $A$ e una catena $\mathfrak{q}_0 \subsetneq \dots \subsetneq \mathfrak{q}_s$ in $A/\mathfrak{p}$. Per il teorema di corrispondenza i $\mathfrak{q}_i$ sono $\mathfrak{p}'_i/\mathfrak{p}$ per primi $\mathfrak{p} \subseteq \mathfrak{p}'_0 \subsetneq \dots \subsetneq \mathfrak{p}'_s$ di $A$. Allora $\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_r \subseteq \mathfrak{p}'_0 \subsetneq \dots \subsetneq \mathfrak{p}'_s$, e togliendo $\mathfrak{p}'_0$ se coincide con $\mathfrak{p}$ si ottiene una catena di lunghezza almeno $r + s$. Quindi $r + s \le \dim A$, e prendendo gli estremi superiori su entrambe le catene si ottiene l'@eq:prsp-height-dim.
:::

::: lean prop:prsp-height-dim
:::

La disuguaglianza può essere stretta. Sia $A = k[x] \times k$. Per l'@eq:prsp-spec-product, $\operatorname{Spec} A$ è una retta insieme a un punto in più, il primo $\mathfrak{p} = k[x] \times 0$. Allora $\dim A = 1$, mentre $\operatorname{ht}(\mathfrak{p}) = 0$ e $\dim A/\mathfrak{p} = \dim k = 0$. Per i domini finitamente generato su un campo, il Capitolo 6 mostra che vale l'uguaglianza.

## Anelli di polinomi

In $k[x_1, \dots, x_n]$ la catena
$$ (0) \subsetneq (x_1) \subsetneq (x_1, x_2) \subsetneq \dots \subsetneq (x_1, \dots, x_n) $$ {#eq:prsp-poly-chain}
ha lunghezza $n$. Ogni ideale è primo, perché il quoziente per $(x_1, \dots, x_i)$ è $k[x_{i + 1}, \dots, x_n]$, un dominio. Le inclusioni sono strette, perché $x_{i + 1} \notin (x_1, \dots, x_i)$, come si vede ponendo $x_1 = \dots = x_i = 0$. Quindi $\dim k[x_1, \dots, x_n] \ge n$. Il Capitolo 6 dimostra l'uguaglianza. L'anello $k[x_1, x_2, \dots]$ in infinite variabili contiene la catena dell'@eq:prsp-poly-chain per ogni $n$, quindi la sua dimensione è $\infty$, benché sia un dominio.

Il Capitolo 7 mostra che ogni primo di un anello noetheriano ha altezza finita, e presenta l'esempio di Nagata di un anello noetheriano di dimensione infinita.

::: check chk:prsp-dimension
1. Trova $\dim\mathbb{Z}/n$ per $n \ge 2$, e $\dim(\mathbb{Z} \times \mathbb{Z})$.
2. Trova l'altezza di $(3, x^2 + 1)$ in $\mathbb{Z}[x]$ tramite una catena di lunghezza $2$ che vi termina.
3. Trova una catena di lunghezza $3$ in $k[x, y, z]$ che parta da $(0)$ e passi per $(xy - z)$.
:::
