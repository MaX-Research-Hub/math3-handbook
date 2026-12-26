---
title: Ideali e primi di una localizzazione
source: content/A7-commutative-algebra/02-localization/03-lclz-ideals.md
source_hash: "0fa69479"
translator: agent
reviewed_by: ""
---

Un omomorfismo di anelli trasporta gli ideali in entrambe le direzioni. In avanti, un ideale genera un ideale dell'immagine. All'indietro, la controimmagine di un ideale è un ideale.

::: definition def:lclz-extended-contracted (Ideali esteso e contratto)
Sia $\varphi : A \to B$ un omomorfismo di anelli. Per un ideale $I$ di $A$, l'**ideale esteso** è l'ideale $\varphi(I)B$ di $B$ generato da $\varphi(I)$. Per un ideale $J$ di $B$, l'**ideale contratto** è $\varphi^{-1}(J)$, un ideale di $A$.
:::

::: lean def:lclz-extended-contracted
:::

La contrazione di un primo è un primo, poiché $A/\varphi^{-1}(J)$ si immerge in $B/J$. L'estensione di un primo non è sempre un primo: $(3)$ si estende in $3\mathbb{Z}[i]$, che è primo, ma $(5)$ si estende in $(2 + i)(2 - i)\mathbb{Z}[i]$, che non lo è. Per $\iota : A \to S^{-1}A$ l'estensione di $I$ è $S^{-1}I = \{a/s : a \in I, s \in S\}$, e ogni ideale di $S^{-1}A$ è un'estensione.

::: lemma lem:lclz-ideals (Ideali di $S^{-1}A$)
1. Ogni ideale $J$ di $S^{-1}A$ è l'estensione della propria contrazione: $J = S^{-1}(\iota^{-1}(J))$.
2. Per un ideale $I$ di $A$, $S^{-1}I = S^{-1}A$ esattamente quando $I \cap S \neq \emptyset$.
:::

::: proof
1. Se $a/s \in J$, allora $a/1 = (s/1)(a/s) \in J$, quindi $a \in \iota^{-1}(J)$ e $a/s \in S^{-1}(\iota^{-1}(J))$. L'altra inclusione vale poiché $J$ è un ideale.
2. Se $s \in I \cap S$, allora $1 = s/s \in S^{-1}I$. Se $1/1 = a/s$ con $a \in I$, allora $u(s - a) = 0$ per un certo $u \in S$, quindi $us = ua$ appartiene a $I \cap S$.
:::

::: lean lem:lclz-ideals
:::

Nell'altro ordine l'ideale può crescere. La contrazione di $S^{-1}I$ è l'insieme degli $a \in A$ tali che $sa \in I$ per un certo $s \in S$. Infatti, da $a/1 = b/s$ con $b \in I$ segue $u(sa - b) = 0$, quindi $usa = ub \in I$, e da $sa \in I$ segue $a/1 = sa/s$. Per $I = (6)$ in $\mathbb{Z}$ e $S$ le potenze di $2$, questa contrazione è $(3)$, poiché $2 \cdot 3 \in I$. Quindi gli ideali di $S^{-1}A$ corrispondono agli ideali $I$ di $A$ che coincidono con la contrazione di $S^{-1}I$, e non a tutti gli ideali di $A$.

::: theorem thm:lclz-prime-correspondence (I primi di una localizzazione)
Le applicazioni $\mathfrak{p} \mapsto S^{-1}\mathfrak{p}$ e $\mathfrak{q} \mapsto \iota^{-1}(\mathfrak{q})$ sono biiezioni inverse tra i primi di $A$ che non incontrano $S$ e i primi di $S^{-1}A$. Entrambe conservano le inclusioni.
:::

::: lean thm:lclz-prime-correspondence
:::

La dimostrazione è nell'@exr:lclz-prime-correspondence. Una direzione usa il @lem:lclz-ideals: la contrazione $\iota^{-1}(\mathfrak{q})$ è un primo, non incontra $S$ poiché ogni $\iota(s)$ è invertibile, e si estende di nuovo in $\mathfrak{q}$. La @fig:lclz-correspondence mostra il caso in cui $S$ è l'insieme degli interi primi rispetto a $6$.

::: figure fig:lclz-correspondence {fig=a7-lclz-correspondence width=0.9}
I primi di $\mathbb{Z}$ e di $S^{-1}\mathbb{Z}$, con $S$ gli interi primi rispetto a $6$. I primi $(0)$, $(2)$ e $(3)$ non incontrano $S$ e passano in $S^{-1}\mathbb{Z}$. Ogni altro primo $(p)$ contiene $p \in S$, quindi si estende nell'anello intero.
:::

Per i due tipi principali di localizzazione, il teorema si legge così. I primi che non incontrano $\{1, f, f^2, \dots\}$ sono i primi che non contengono $f$, quindi $\operatorname{Spec} A_f$ corrisponde all'insieme aperto principale $D(f)$ (@eq:prsp-basic-open). I primi che non incontrano $A \setminus \mathfrak{p}$ sono i primi contenuti in $\mathfrak{p}$, quindi $\operatorname{Spec} A_{\mathfrak{p}}$ corrisponde ai primi contenuti in $\mathfrak{p}$. Per l'origine del piano questi sono l'origine, le curve che passano per l'origine e il punto generico (@fig:lclz-at-prime). In entrambi i casi la biiezione è l'applicazione $\operatorname{Spec} S^{-1}A \to \operatorname{Spec} A$ della @prop:prsp-functorial, quindi è continua.

::: figure fig:lclz-at-prime {fig=a7-lclz-at-prime width=0.6}
I primi di $k[x, y]$ contenuti in $\mathfrak{m} = (x, y)$, disegnati con i loro punti reali. Il punto $\mathfrak{m}$, le curve che passano per $\mathfrak{m}$, come $V(y - x)$, $V(x + 2y)$ e $V(y - x^2)$, e il punto generico $(0)$ sopravvivono in $k[x, y]_{\mathfrak{m}}$. Una curva che non passa per l'origine si perde.
:::

La Sezione 3.7 di A4 ha dimostrato che $\mathbb{Z}_{(p)}$ ha un unico ideale massimale (@prop:idom-local), e ha enunciato lo stesso fatto per ogni $R_P$. Ecco la dimostrazione.

::: proposition prop:lclz-local (L'anello $A_{\mathfrak{p}}$ è locale)
Sia $\mathfrak{p}$ un primo di $A$. Allora $A_{\mathfrak{p}}$ è un anello locale e il suo ideale massimale è $\mathfrak{p}A_{\mathfrak{p}} = \{a/s : a \in \mathfrak{p}, s \notin \mathfrak{p}\}$.
:::

::: proof
Se $a \notin \mathfrak{p}$, allora $a/s$ è invertibile con inverso $s/a$. Se $a/s$ è invertibile, con $(a/s)(b/t) = 1$, allora $u(ab - st) = 0$ per un certo $u \notin \mathfrak{p}$. Quindi $uab = ust \notin \mathfrak{p}$, e $a \notin \mathfrak{p}$. Ogni elemento di $\mathfrak{p}A_{\mathfrak{p}}$ ha la forma $a/s$ con $a \in \mathfrak{p}$, poiché $\sum a_i/s_i$ ha un denominatore comune. Quindi gli elementi non invertibili di $A_{\mathfrak{p}}$ sono gli elementi dell'ideale $\mathfrak{p}A_{\mathfrak{p}}$, e $A_{\mathfrak{p}}$ è locale (@def:flen-local-ring).
:::

::: lean prop:lclz-local
:::

La corrispondenza conserva la lunghezza delle catene, quindi calcola le altezze. Ciò mantiene la promessa del Capitolo 1 secondo cui l'altezza di un primo è una dimensione.

::: proposition prop:lclz-height (L'altezza è la dimensione dell'anello locale)
Per ogni primo $\mathfrak{p}$ di $A$, $\operatorname{ht}(\mathfrak{p}) = \dim A_{\mathfrak{p}}$.
:::

::: proof
Per il @thm:lclz-prime-correspondence, le catene $\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_n = \mathfrak{p}$ di primi di $A$ corrispondono alle catene di primi di $A_{\mathfrak{p}}$ che terminano in $\mathfrak{p}A_{\mathfrak{p}}$. Ogni catena di primi di $A_{\mathfrak{p}}$ è contenuta in $\mathfrak{p}A_{\mathfrak{p}}$, per la @prop:lclz-local, quindi si può sempre aggiungere $\mathfrak{p}A_{\mathfrak{p}}$ in cima, e la catena non si accorcia. Quindi gli estremi superiori delle lunghezze coincidono (@def:prsp-height, @def:prsp-krull-dimension).
:::

::: lean prop:lclz-height
:::

Ad esempio, $\mathbb{Z}_{(p)}$ ha dimensione $1$, e $(\mathbb{Z}/12)_{(2)} \cong \mathbb{Z}/4$ ha dimensione $0$. In $k[x, y]$ la catena $(0) \subsetneq (x) \subsetneq (x, y)$ mostra che $\operatorname{ht}(x, y) \ge 2$, e il Capitolo 6 dimostra l'uguaglianza.

::: check chk:lclz-ideals
1. Elenca i primi di $\mathbb{Z}_{(3)}$ e di $\mathbb{Z}_6$.
2. Quali primi di $k[x, y]$ sopravvivono in $k[x, y]_{(x)}$? Qual è la sua dimensione?
3. Estendi il primo $(3)$ di $\mathbb{Z}$ a $\mathbb{Z}[\tfrac13]$.
:::
