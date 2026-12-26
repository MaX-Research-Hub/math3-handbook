---
title: Il going down e la dimensione
source: content/A7-commutative-algebra/12-flatness/06-flt-going-down.md
source_hash: "e1faeb67"
translator: agent
reviewed_by: ""
---

Il Capitolo 5 ha definito il going down per un'estensione $A \subseteq B$ (@def:intx-lying-over). Per ogni omomorfismo di anelli $\varphi : A \to B$ diciamo nello stesso modo che un primo $\mathfrak{q}$ di $B$ sta sopra a $\mathfrak{p} = \varphi^{-1}(\mathfrak{q})$. Per $\varphi$ *vale il going down* quando, dati due primi $\mathfrak{p}' \subseteq \mathfrak{p}$ di $A$ e un primo $\mathfrak{q}$ di $B$ sopra $\mathfrak{p}$, esiste sempre un primo $\mathfrak{q}' \subseteq \mathfrak{q}$ di $B$ sopra $\mathfrak{p}'$. Nel @thm:intx-going-down questo dipendeva da una base integralmente chiusa. La piattezza lo garantisce senza condizioni sugli anelli.

::: theorem thm:flt-going-down (Gli omomorfismi piatti hanno il going down)
Ogni omomorfismo di anelli piatto $\varphi : A \to B$ ha il going down. Più in generale, siano $\mathfrak{p}_0 \subseteq \mathfrak{p}_1 \subseteq \dots \subseteq \mathfrak{p}_n$ primi di $A$ e $\mathfrak{q}_n$ un primo di $B$ sopra $\mathfrak{p}_n$. Allora esistono primi $\mathfrak{q}_0 \subseteq \mathfrak{q}_1 \subseteq \dots \subseteq \mathfrak{q}_n$ di $B$ con $\mathfrak{q}_i$ sopra $\mathfrak{p}_i$ per ogni $i$.
:::

::: proof
Siano $\mathfrak{p}' \subseteq \mathfrak{p}$ e $\mathfrak{q}$ sopra $\mathfrak{p}$. Per il punto 3 della @prop:flt-base-change, l'omomorfismo locale $A_{\mathfrak{p}} \to B_{\mathfrak{q}}$ è piatto. Per il @cor:flt-local-faithful è suriettivo sugli spettri. Quindi un primo di $B_{\mathfrak{q}}$ sta sopra $\mathfrak{p}'A_{\mathfrak{p}}$. Per il @thm:lclz-prime-correspondence è $\mathfrak{q}'B_{\mathfrak{q}}$ per un primo $\mathfrak{q}' \subseteq \mathfrak{q}$ di $B$. Le composizioni $A \to A_{\mathfrak{p}} \to B_{\mathfrak{q}}$ e $A \to B \to B_{\mathfrak{q}}$ coincidono. Contraendo lungo l'una e lungo l'altra si ottiene $\varphi^{-1}(\mathfrak{q}') = \mathfrak{p}'$. Per una catena, applichiamo questo passo prima a $\mathfrak{p}_{n - 1} \subseteq \mathfrak{p}_n$ e $\mathfrak{q}_n$, poi a $\mathfrak{p}_{n - 2} \subseteq \mathfrak{p}_{n - 1}$ e al nuovo primo, e così via (@fig:flt-going-down).
:::

::: lean thm:flt-going-down
:::

::: figure fig:flt-going-down {fig=a7-flt-going-down width=0.8}
Going down per l'omomorfismo piatto $k[t] \to k[x, y]$ con $t \mapsto xy$. La catena $(0) \subset (t)$ in basso e il primo $\mathfrak{q}_1 = (x, y)$ sopra $(t)$ sono dati. Il punto vuoto è un primo ottenuto con il going down, $\mathfrak{q}_0 = (0)$, e la linea tratteggiata è la nuova inclusione.
:::

Il going down non implica la piattezza, nemmeno per omomorfismi finiti tra domini (@exr:flt-cusp).

## La formula della dimensione

::: proposition prop:flt-dimension-formula (Dimensione di un omomorfismo locale piatto)
Sia $\varphi : (A, \mathfrak{m}) \to (B, \mathfrak{n})$ un omomorfismo locale di anelli locali noetheriani. Se $\varphi$ ha il going down, in particolare se $\varphi$ è piatto, allora
$$ \dim B = \dim A + \dim B/\mathfrak{m}B . $$ {#eq:flt-dimension}
:::

::: proof
La disuguaglianza $\le$ vale per ogni omomorfismo locale di anelli locali noetheriani, per la @prop:kpit-fibre-dimension. Per $\ge$, poniamo $d = \dim A$ ed $e = \dim B/\mathfrak{m}B$. Entrambi sono finiti (@cor:kpit-local-finite), e $B/\mathfrak{m}B \neq 0$ poiché $\mathfrak{m}B \subseteq \mathfrak{n}$. Esiste quindi una catena $\mathfrak{q}_0 \subsetneq \dots \subsetneq \mathfrak{q}_e$ di primi di $B$ che contengono $\mathfrak{m}B$. Il primo $\varphi^{-1}(\mathfrak{q}_0)$ contiene $\mathfrak{m}$, quindi è $\mathfrak{m}$. Sia $\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_d$ una catena di primi di $A$ di lunghezza $d$. Termina in $\mathfrak{p}_d = \mathfrak{m}$. Per il going down, partendo da $\mathfrak{q}_0$ sopra $\mathfrak{p}_d$, esistono primi $\mathfrak{q}'_0 \subseteq \dots \subseteq \mathfrak{q}'_{d - 1} \subseteq \mathfrak{q}_0$ con $\mathfrak{q}'_i$ sopra $\mathfrak{p}_i$. Tutte le inclusioni sono strette, perché le contrazioni sono diverse. Allora
$$ \mathfrak{q}'_0 \subsetneq \dots \subsetneq \mathfrak{q}'_{d - 1} \subsetneq \mathfrak{q}_0 \subsetneq \mathfrak{q}_1 \subsetneq \dots \subsetneq \mathfrak{q}_e $$
ha lunghezza $d + e$, quindi $\dim B \ge d + e$.
:::

::: lean prop:flt-dimension-formula
:::

La @fig:flt-dimension mostra la formula per la famiglia $xy = t$.

::: figure fig:flt-dimension {fig=a7-flt-dimension width=0.85}
La formula della dimensione nell'origine della famiglia $xy = t$. Spazio totale: il piano, di dimensione $2$, con i due assi come fibra sopra $t = 0$. Base: la retta $t$, di dimensione $1$. La fibra nell'origine ha dimensione $1$, e $2 = 1 + 1$.
:::

Questo è il caso di uguaglianza che il Capitolo 7 aveva lasciato aperto. Vale in ogni primo di un omomorfismo piatto $A \to B$ di anelli noetheriani. Se $\mathfrak{q}$ sta sopra $\mathfrak{p}$, allora per la @prop:flt-base-change e la @prop:lclz-height
$$ \operatorname{ht}(\mathfrak{q}) = \operatorname{ht}(\mathfrak{p}) + \dim B_{\mathfrak{q}}/\mathfrak{p}B_{\mathfrak{q}} . $$ {#eq:flt-height}

::: example ex:flt-dimension (Tre omomorfismi in un punto chiuso)
1. Per $k[t]_{(t)} \to k[x, y]_{(x, y)}$, $t \mapsto xy$, l'anello della fibra è $k[x, y]_{(x, y)}/(xy)$, di dimensione $1$, e $2 = 1 + 1$. L'omomorfismo è piatto per l'@eq:flt-xy-basis.
2. Per lo scoppiamento dell'@eq:flt-blow-up nelle origini, l'anello della fibra è $k[u]_{(u)}$, di dimensione $1$, e $2 < 2 + 1$. Quindi $k[x, y] \to k[x, u]$ non è piatto. Non vale nemmeno il going down. Il primo $(x)$ di $k[x, y]$ è contenuto in $(x, y)$, e $(x, u)$ sta sopra $(x, y)$. Ma un primo di $k[x, u]$ che contiene $x$ contiene $xu$, l'immagine di $y$. Quindi nessun primo di $k[x, u]$ sta sopra $(x)$.
3. Per $k[x^2, x^3] \to k[x]$ nelle origini, l'anello della fibra è $k[x]/(x^2)$, di dimensione $0$, e $1 = 1 + 0$. La formula vale, ma l'omomorfismo non è piatto (@exr:flt-cusp).
:::

Il terzo omomorfismo mostra che la formula è necessaria per la piattezza ma non sufficiente.

::: check chk:flt-going-down
1. Verifica l'@eq:flt-dimension per $\mathbb{Z}_{(p)} \to \mathbb{Z}_{(p)}[x]_{(p, x)}$.
2. Sia $A \to B$ un omomorfismo locale piatto di anelli locali noetheriani con $\mathfrak{m}B = \mathfrak{n}$. Confronta le dimensioni.
3. Per $\mathbb{Z} \to \mathbb{Z}/2$ vale il going down?
:::
