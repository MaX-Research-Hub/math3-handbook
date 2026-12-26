---
title: Le fibre
source: content/A7-commutative-algebra/07-principal-ideal-theorem/08-kpit-fibres.md
source_hash: "88ab8352"
translator: agent
reviewed_by: ""
---

Sia $\varphi : (A, \mathfrak{m}, k) \to (B, \mathfrak{n}, l)$ un omomorfismo locale di anelli locali, cioè $\varphi(\mathfrak{m}) \subseteq \mathfrak{n}$. Per il @thm:lclz-fibre, i primi di $B$ che stanno sopra $\mathfrak{m}$ corrispondono ai primi di $B \otimes_A k = B/\mathfrak{m}B$. La dimensione di $B$ è al più la dimensione di $A$ più quella della fibra sul punto chiuso.

::: proposition prop:kpit-fibre-dimension (Dimensione e fibre)
Sia $\varphi : (A, \mathfrak{m}, k) \to (B, \mathfrak{n}, l)$ un omomorfismo locale di anelli locali noetheriani. Allora
$$ \dim B \le \dim A + \dim B/\mathfrak{m}B . $$ {#eq:kpit-fibre}
:::

::: proof
Siano $d = \dim A$ ed $e = \dim B/\mathfrak{m}B$, entrambi finiti per il @cor:kpit-local-finite. Per il punto 2 del @thm:kpit-converse esistono $x_1, \dots, x_d \in \mathfrak{m}$ con $\operatorname{rad}(x_1, \dots, x_d) = \mathfrak{m}$. Per la @prop:nart-radical-power, $\mathfrak{m}^r \subseteq (x_1, \dots, x_d)$ per un opportuno $r$. Allo stesso modo, applicato all'anello locale $B/\mathfrak{m}B$, esistono $y_1, \dots, y_e \in \mathfrak{n}$ e $t \ge 1$ con $\mathfrak{n}^t \subseteq \mathfrak{m}B + (y_1, \dots, y_e)$. Sia $K$ l'ideale di $B$ generato dai $\varphi(x_i)$ e dai $y_j$. Allora
$$ \mathfrak{n}^{tr} \subseteq (\mathfrak{m}B + (y_1, \dots, y_e))^r \subseteq \mathfrak{m}^r B + (y_1, \dots, y_e) \subseteq K . $$
Quindi $\mathfrak{n}$ è il solo primo che contiene $K$, e $K$ ha $d + e$ generatori. Per il @thm:kpit-height, $\dim B = \operatorname{ht}(\mathfrak{n}) \le d + e$.
:::

::: lean prop:kpit-fibre-dimension
:::

::: example ex:kpit-blow-up (Una fibra troppo grande)
Sia $A$ l'anello $k[x, y]$ localizzato in $(x, y)$ e sia $B$ l'anello $k[x, u]$ localizzato in $(x, u)$. Sia $\varphi$ l'applicazione che manda $x$ in $x$ e $y$ in $xu$. Allora $\mathfrak{m}B = (x, xu) = (x)$ e $B/\mathfrak{m}B$ è $k[u]$ localizzato in $(u)$, di dimensione $1$. Quindi l'@eq:kpit-fibre dà $2 \le 2 + 1$, una disuguaglianza stretta. L'applicazione $(x, u) \mapsto (x, xu)$ schiaccia tutta la retta $x = 0$ sull'origine (@fig:kpit-fibre).
:::

::: figure fig:kpit-fibre {fig=a7-kpit-fibre width=0.85}
L'applicazione $(x, u) \mapsto (x, xu)$ dell'@ex:kpit-blow-up. Le rette orizzontali $u = c$ del piano in (a) vanno nelle rette $y = cx$ per l'origine in (b). La retta $x = 0$, disegnata con un tratto più spesso, va nell'origine. È la fibra sull'origine, di dimensione $1$.
:::

L'uguaglianza vale nell'@eq:kpit-fibre quando $\varphi$ ha la proprietà di going down per i primi di $B$ e le loro contrazioni in $A$. Il Capitolo 12 dimostra l'uguaglianza per gli omomorfismi piatti, per i quali vale il going down. L'uguaglianza non vale per l'applicazione dell'@ex:kpit-blow-up, quindi per questa applicazione il going down non vale, e l'applicazione non è piatta.

La @fig:kpit-map raccoglie i risultati del capitolo.

::: figure fig:kpit-map {fig=a7-kpit-map width=0.95}
Il capitolo in una sola figura. Il teorema dell'ideale principale dà il criterio per la fattorizzazione unica e il teorema dell'altezza, che dà la dimensione finita degli anelli locali. Il lemma di scansamento dei primi e il teorema dell'altezza danno il viceversa. Dal viceversa derivano la dimensione di $A[x]$ e, insieme al risultato locale, la limitazione con le fibre.
:::

::: check chk:kpit-fibres
1. Sia $A = B = k[t]_{(t)}$ e sia $\varphi$ l'applicazione che manda $t$ in $t^2$. Calcola $B/\mathfrak{m}B$ e verifica l'@eq:kpit-fibre.
2. Elenca i primi di $B$ che stanno sopra $\mathfrak{m}$ nell'@ex:kpit-blow-up.
:::
