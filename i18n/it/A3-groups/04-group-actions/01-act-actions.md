---
title: Azioni
source: content/A3-groups/04-group-actions/01-act-actions.md
source_hash: "2eb6f4f9"
translator: agent
reviewed_by: ""
---

Le rotazioni di un cubo spostano le sue facce, i suoi vertici e i suoi spigoli. Le simmetrie di un quadrato spostano i suoi vertici. Una matrice invertibile sposta i vettori di $\mathbb{R}^n$. In ogni caso gli elementi di un gruppo spostano i punti di un insieme, e due spostamenti eseguiti uno dopo l'altro danno lo spostamento del prodotto. Questa è un'azione.

## Gruppi che spostano un insieme

::: definition def:act-action (Azione)
Sia $G$ un gruppo e $X$ un insieme. Un'**azione** di $G$ su $X$ è un'applicazione $G \times X \to X$, scritta $(g, x) \mapsto g \cdot x$, tale che per ogni $x \in X$ e $g, h \in G$:

1. $e \cdot x = x$;
2. $g \cdot (h \cdot x) = (gh) \cdot x$.

In tal caso diciamo che $G$ agisce su $X$.
:::

La seconda regola dice che agire per $h$ e poi per $g$ è lo stesso che agire per il prodotto $gh$, letto da destra verso sinistra come nel resto del libro. Quando l'azione è chiara, scriviamo $gx$ al posto di $g \cdot x$.

::: example ex:act-examples (Azioni)
1. $S_n$ agisce su $\{1, 2, \dots, n\}$ con $\sigma \cdot i = \sigma(i)$. Le regole valgono perché $\sigma(\tau(i)) = (\sigma\tau)(i)$. Allo stesso modo $S_X$ agisce su $X$, per ogni insieme $X$.
2. $D_n$ agisce sugli $n$ vertici di un $n$-gono regolare, e anche sui suoi $n$ lati e sul piano.
3. $\mathrm{GL}_n(\mathbb{R})$ agisce su $\mathbb{R}^n$ con $A \cdot \mathbf{v} = A\mathbf{v}$. La seconda regola è $A(B\mathbf{v}) = (AB)\mathbf{v}$, la proprietà associativa del prodotto tra matrici.
4. Un gruppo $G$ agisce su sé stesso per moltiplicazione a sinistra, $g \cdot x = gx$. La seconda regola è la proprietà associativa.
5. Un gruppo $G$ agisce su sé stesso per coniugio, $g \cdot x = gxg^{-1}$. Qui $e \cdot x = x$, e $g \cdot (h \cdot x) = g(hxh^{-1})g^{-1} = (gh)x(gh)^{-1}$.
6. Sia $H$ un sottogruppo di $G$. Allora $G$ agisce sull'insieme delle classi laterali sinistre di $H$ con $g \cdot aH = gaH$. La regola è ben definita: se $aH = bH$, allora $b = ah$ per un certo $h \in H$, quindi $gbH = gahH = gaH$.
7. Le 24 rotazioni di un cubo agiscono sulle sue 6 facce, sui suoi 8 vertici, sui suoi 12 spigoli e sulle sue 4 diagonali principali, le rette per due vertici opposti.
8. Ogni gruppo agisce su ogni insieme con $g \cdot x = x$. Questa è l'azione banale.
:::

::: pitfall pit:act-right-multiplication (Moltiplicazione a destra)
La regola $g \cdot x = xg$ non è un'azione di $G$ su sé stesso a meno che $G$ non sia abeliano. Con questa regola $g \cdot (h \cdot x) = xhg$, mentre $(gh) \cdot x = xgh$. La regola $g \cdot x = xg^{-1}$ è un'azione, poiché $xh^{-1}g^{-1} = x(gh)^{-1}$.
:::

## Un'azione è un omomorfismo

Fissa $g$ e considera l'applicazione $x \mapsto g \cdot x$ su $X$. Agire per $g^{-1}$ la annulla, poiché $g^{-1} \cdot (g \cdot x) = e \cdot x = x$. Quindi ogni elemento di $G$ determina una permutazione di $X$, un elemento del gruppo simmetrico $S_X$ (@def:grp-symmetric-group).

::: proposition prop:act-action-hom (Azioni e omomorfismi)
Sia $G$ un gruppo che agisce su $X$. Per $g \in G$ sia $\sigma_g : X \to X$ l'applicazione $\sigma_g(x) = g \cdot x$. Allora:

1. ogni $\sigma_g$ è una biiezione, con inversa $\sigma_{g^{-1}}$;
2. l'applicazione $g \mapsto \sigma_g$ è un omomorfismo $G \to S_X$.

Viceversa, un omomorfismo $\rho : G \to S_X$ determina un'azione $g \cdot x = \rho(g)(x)$.
:::

::: proof
1. $\sigma_{g^{-1}}(\sigma_g(x)) = g^{-1} \cdot (g \cdot x) = (g^{-1}g) \cdot x = x$, e allo stesso modo $\sigma_g(\sigma_{g^{-1}}(x)) = x$.
2. $\sigma_{gh}(x) = (gh) \cdot x = g \cdot (h \cdot x) = \sigma_g(\sigma_h(x))$, quindi $\sigma_{gh} = \sigma_g \sigma_h$.

Per il viceversa, $\rho(e)$ è l'identità di $S_X$ per la @prop:hom-basic, e $\rho(gh) = \rho(g)\rho(h)$ è la seconda regola di un'azione.
:::

Quindi un'azione di $G$ su un insieme di $n$ punti è la stessa cosa di un omomorfismo $G \to S_n$, una volta numerati i punti. Il nucleo di questo omomorfismo è l'insieme degli elementi che fissano ogni punto.

::: definition def:act-faithful (Azione fedele)
Il nucleo di un'azione di $G$ su $X$ è l'insieme dei $g \in G$ tali che $g \cdot x = x$ per ogni $x \in X$. L'azione è **fedele** quando il suo nucleo è $\{e\}$, cioè quando elementi diversi di $G$ spostano $X$ in modi diversi.
:::

Questo è il nucleo dell'omomorfismo $G \to S_X$, quindi è un sottogruppo normale di $G$ (@prop:hom-kernel-normal). Per il primo teorema di isomorfismo (@thm:hom-first-isomorphism), $G$ modulo il nucleo è isomorfo a un sottogruppo di $S_X$. Un'azione fedele rende $G$ stesso isomorfo a un gruppo di permutazioni di $X$.

::: example ex:act-kernels (Nuclei di azioni)
1. L'azione di $D_n$ sugli angoli dell'$n$-gono è fedele: una simmetria che fissa ogni angolo è l'identità.
2. L'azione di $\mathrm{GL}_n(\mathbb{R})$ su $\mathbb{R}^n$ è fedele: $A\mathbf{e}_j = \mathbf{e}_j$ per ogni $j$ implica che $A = I$.
3. Il nucleo dell'azione di $G$ su sé stesso per coniugio è l'insieme degli elementi $g$ tali che $gxg^{-1} = x$ per ogni $x$, cioè il centro $Z(G)$: l'azione è fedele esattamente quando $Z(G) = \{e\}$, come per $S_3$.
4. $\mathrm{GL}_2(\mathbb{R})$ agisce anche sull'insieme delle rette per l'origine di $\mathbb{R}^2$: il nucleo è l'insieme delle matrici $cI$ con $c \neq 0$, poiché una matrice che lascia invariata ogni retta ha ogni vettore non nullo come autovettore.
:::

::: check chk:act-actions
1. $g \cdot x = g^{-1}x$ definisce un'azione di $G$ su sé stesso?
2. Il gruppo $\mathbb{Z}$ agisce su $\mathbb{R}$ con $k \cdot x = x + k$. Verifica le due regole e trova il nucleo.
3. Scrivi l'omomorfismo $D_4 \to S_4$ dell'azione sui vertici di un quadrato per gli elementi $r$ e $s$.
4. Trova il nucleo dell'azione di $D_4$ sulle due diagonali del quadrato.
:::
