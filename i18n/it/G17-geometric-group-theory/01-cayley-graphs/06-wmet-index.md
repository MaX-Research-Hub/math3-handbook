---
title: Sottogruppi di indice finito
source: content/G17-geometric-group-theory/01-cayley-graphs/06-wmet-index.md
source_hash: "57b78a6b"
translator: agent
reviewed_by: ""
---

Visti da lontano, gli interi pari sembrano tutti gli interi. Questa sezione mostra che un sottogruppo di indice finito condivide le proprietà di finitezza del gruppo. La dimostrazione conta le celle del complesso di Cayley.

## Generatori e relatori

Sia $H$ un sottogruppo di $G$ di indice finito $m$. Usiamo le classi laterali destre $Hg$, poiché i lati del grafo di Cayley moltiplicano a destra: i lati con etichetta $s$ vanno da $Hg$ a $Hgs$ (@fig:wmet-index).

::: figure fig:wmet-index {fig=g17-wmet-index width=0.95}
Il sottogruppo $H = \langle a^2, b, aba^{-1} \rangle$ di indice $2$ in $F_2$, le parole con un numero pari di lettere $a^{\pm 1}$. (a) La palla di raggio $4$ nel grafo di Cayley di $F_2$, con lati da $g$ a $ga$, a destra, e a $gb$, in alto. I punti pieni stanno in $H$, i punti vuoti stanno nell'altra classe laterale $Ha$. (b) Il quoziente del grafo di Cayley per $H$ ha un vertice per ogni classe laterale. Dei suoi $4$ lati, uno è un albero massimale (spesso), e gli altri $3$ danno generatori liberi di $H$.
:::

::: theorem thm:wmet-finite-index (Indice finito e presentazioni finite)
Sia $H$ un sottogruppo di indice finito $m$ in $G$.

1. Se $G$ è finitamente generato, allora $H$ è finitamente generato.
2. Se $G$ è finitamente presentato, allora $H$ è finitamente presentato. Se $G$ ha una presentazione con $k$ generatori e $l$ relatori, allora $H$ ne ha una con $m(k - 1) + 1$ generatori e $ml$ relatori.
:::

::: proof
Sia $\langle S \mid R \rangle$ una presentazione di $G$ con $k$ lettere, dove $k$ è finito ma $R$ può essere infinito, e sia $X$ il suo complesso di Cayley. Per il @thm:wmet-cayley-complex è semplicemente connesso, e l'azione di $G$ è di rivestimento. Lo stesso vale per $H$, e per il @thm:covr-orbit il quoziente $X_H = H \backslash X$ ha $\pi_1(X_H) \cong H$.

Il complesso $X_H$ ha $m$ vertici, uno per ogni classe laterale destra. Allo stesso modo ha $mk$ lati, e $m$ dischi per ogni $r \in R$. Il suo grafo è connesso e finito, quindi ammette un albero massimale con $m - 1$ lati (@lem:svk-maximal-tree). Per il @thm:svk-graph-free il gruppo del grafo è libero sui $mk - (m - 1) = m(k - 1) + 1$ lati esterni all'albero. Per il @thm:svk-attach-cell ogni disco aggiunge un relatore. Quindi $H$ è generato da $m(k - 1) + 1$ elementi, e se $R$ ha $l$ elementi, allora $ml$ relatori bastano.
:::

I generatori sono espliciti. Un lato con etichetta $s$ esterno all'albero dà $t s (t')^{-1} \in H$, dove $t$ e $t'$ sono le parole dei cammini lungo l'albero da $H$ ai suoi due estremi. Nella @fig:wmet-index questo dà $b$, $aba^{-1}$ e $a^2$.

Per un gruppo libero non ci sono relatori, e il conteggio è la formula di Schreier (@prop:pres-schreier-index). Per $\mathbb{Z}^2$ il quoziente $X_H$ è un toro formato da $m$ quadrati.

I sottogruppi di indice infinito si comportano diversamente: G5 ha mostrato che il sottogruppo dei commutatori di $F_2$ è libero di rango infinito.

::: lemma lem:wmet-finitely-many (Conteggio dei sottogruppi di indice finito)
Sia $m \ge 1$.

1. Un gruppo finitamente generato ha solo un numero finito di sottogruppi di indice $m$.
2. Ogni sottogruppo $H$ di indice $m$ in un gruppo $G$ contiene un sottogruppo normale $N$ di $G$ con $[G : N] \le m!$.
:::

::: proof
Sia $H$ di indice $m$. Numera le classi laterali sinistre di $H$ da $1$ a $m$, con $1$ per $H$. La moltiplicazione a sinistra le permuta, quindi dà un omomorfismo $\varphi \colon G \to S_m$, e $H$ è l'insieme dei $g$ con $\varphi(g)(1) = 1$. Quindi $\varphi$ determina $H$. Il nucleo $N$ di $\varphi$ è contenuto in $H$, e $G/N$ si immerge in $S_m$. Questa è la parte 2. Se $k$ elementi generano $G$, un omomorfismo è determinato dalle loro immagini. Quindi ci sono al più $(m!)^k$ omomorfismi in $S_m$, e altrettanti sottogruppi di indice $m$ al più.
:::

## Gruppi uguali a meno di indice finito

::: definition def:wmet-commensurable (Gruppi commensurabili)
Due gruppi $G_1$ e $G_2$ sono **gruppi commensurabili** se esistono sottogruppi $H_1 \le G_1$ e $H_2 \le G_2$ di indice finito con $H_1 \cong H_2$.
:::

Questa è una relazione di equivalenza. Per la transitività, sia $H_1 \cong H_2$ per sottogruppi di $G_1$ e $G_2$, e $K_2 \cong K_3$ per sottogruppi di $G_2$ e $G_3$, tutti di indice finito. Allora $H_2 \cap K_2$ ha indice finito in $G_2$. Le sue copie in $H_1$ e in $K_3$ sono isomorfe, e hanno indice finito in $G_1$ e $G_3$.

::: example ex:wmet-free-commensurable (Gruppi liberi)
Per $k \ge 2$ le parole in $F_2$ la cui somma degli esponenti di $a$ è divisibile per $k - 1$ formano un sottogruppo di indice $k - 1$. È libero di rango $(k - 1)(2 - 1) + 1 = k$. Quindi tutti i gruppi liberi $F_k$ con $k \ge 2$ sono commensurabili. Non sono commensurabili con $\mathbb{Z}$. Un sottogruppo di indice finito in $\mathbb{Z}$ è ciclico infinito, e un sottogruppo di indice finito in $F_k$ ha rango almeno $k$.
:::

::: definition def:wmet-virtually (Proprietà virtuali)
Sia $P$ una proprietà di gruppi. Un gruppo ha la proprietà $P$ **virtualmente** se ha un sottogruppo di indice finito con la proprietà $P$.
:::

I gruppi virtualmente banali sono i gruppi finiti. Il gruppo diedrale infinito, generato dalle riflessioni di $\mathbb{R}$ in $0$ e in $\frac12$, è virtualmente $\mathbb{Z}$, poiché le sue traslazioni formano un sottogruppo di indice $2$. Non è abeliano, ma è virtualmente abeliano. Il teorema di Gromov, traguardo di questo libro, afferma che un gruppo finitamente generato con crescita polinomiale è virtualmente nilpotente.

Per il @thm:wmet-finite-index «finitamente generato» e «finitamente presentato» passano ai sottogruppi $H$ di indice finito. Passano anche verso l'alto. I generatori di $H$ e un elemento per ogni classe laterale di $H$ generano $G$, e per le presentazioni vedi l'@exr:wmet-extension.

::: check chk:wmet-index
1. Sia $H$ di indice $3$ in un gruppo con $2$ generatori e $1$ relatore. Quale presentazione dà il @thm:wmet-finite-index per $H$?
2. $\mathbb{Z}^2$ è commensurabile con $\mathbb{Z}$?
3. Quanti sottogruppi di indice $2$ ha $F_2$?
:::
