---
title: Il doppio duale
source: content/A2-advanced-linear-algebra/03-duality/03-dual-double-dual.md
source_hash: "901936aa"
translator: agent
reviewed_by: ""
---

Lo spazio duale $V^{*}$ è uno spazio vettoriale, quindi ha a sua volta uno spazio duale, $V^{**} = (V^{*})^{*}$, il **doppio duale** di $V$. I suoi elementi sono funzionali di funzionali. Sembra remoto, ma ogni vettore di $V$ ne fornisce uno in modo diretto, e in dimensione finita sono tutti quelli.

## Valutazione in un vettore

Un vettore $v$ si può inserire in ogni funzionale. La regola «inserisci $v$ in $\varphi$» è una funzione di $\varphi$.

::: definition def:dual-evaluation-map (Applicazione di valutazione)
Per $v$ in $V$, sia $\operatorname{ev}_v \colon V^{*} \to F$ l'applicazione $\operatorname{ev}_v(\varphi) = \varphi(v)$. L'applicazione
$$ E \colon V \to V^{**}, \qquad E(v) = \operatorname{ev}_v $$
è l'applicazione di valutazione di $V$.
:::

::: lean def:dual-evaluation-map
:::

Ogni $\operatorname{ev}_v$ è lineare in $\varphi$, poiché le operazioni di $V^{*}$ sono definite da $(\varphi + \psi)(v) = \varphi(v) + \psi(v)$ e $(c\varphi)(v) = c\,\varphi(v)$. Quindi $\operatorname{ev}_v$ appartiene a $V^{**}$. L'applicazione $E$ è lineare in $v$, poiché ogni $\varphi$ è lineare: $\operatorname{ev}_{u + v}(\varphi) = \varphi(u) + \varphi(v)$, e analogamente per i multipli.

::: proposition prop:dual-evaluation-injective (L'applicazione di valutazione è iniettiva)
Per ogni spazio vettoriale $V$, di qualsiasi dimensione, l'applicazione di valutazione $E \colon V \to V^{**}$ è iniettiva. Equivalentemente, per ogni $v \neq 0$ esiste un funzionale $\varphi$ con $\varphi(v) \neq 0$.
:::

::: proof
I due enunciati dicono la stessa cosa, poiché $E(v) = 0$ significa $\varphi(v) = 0$ per ogni $\varphi$. Sia $v \neq 0$. L'insieme $\{v\}$ è linearmente indipendente, quindi fa parte di una base di $V$ per il @thm:fld-basis-exists. Per il @thm:fld-free-on-basis esiste un funzionale che vale 1 su $v$ e 0 sugli altri vettori della base.
:::

::: lean prop:dual-evaluation-injective
:::

In dimensione infinita la dimostrazione usa il lemma di Zorn, attraverso l'esistenza di una base. Per $V = F[x]$ non serve alcuna scelta: un polinomio non nullo ha un coefficiente non nullo, e il funzionale che lo legge è quello che serve.

::: theorem thm:dual-double-dual (Il doppio duale)
Se $V$ è di dimensione finita, l'applicazione di valutazione $E \colon V \to V^{**}$ è un isomorfismo.
:::

::: proof
Per il @thm:dual-basis due volte, $\dim V^{**} = \dim V^{*} = \dim V$. Per la @prop:dual-evaluation-injective, $E$ è iniettiva, quindi il suo nucleo è 0. Per il teorema del rango, la sua immagine ha dimensione $\dim V$, quindi $E$ è suriettiva.
:::

::: lean thm:dual-double-dual
:::

## Nessuna base necessaria

Il teorema dice di più di $V \cong V^{**}$. Due spazi qualsiasi della stessa dimensione finita sono isomorfi, e vale anche $V \cong V^{*}$, tramite $b_i \mapsto \varphi_i$. Il punto è che $E$ è definita senza una base, mentre l'applicazione $V \to V^{*}$ no. La @fig:dual-double-dual mostra i tre spazi e le tre applicazioni.

::: figure fig:dual-double-dual {fig=a2-dual-double-dual width=0.8}
Lo spazio $V$, il suo duale $V^{*}$ e il suo doppio duale $V^{**}$. L'applicazione $v \mapsto \operatorname{ev}_v$ in basso non richiede alcuna scelta. Le applicazioni tratteggiate $V \to V^{*}$ e $V^{*} \to V^{**}$, che mandano una base nella sua base duale, richiedono una base e cambiano quando cambia la base.
:::

::: example ex:dual-iso-depends (L'applicazione da V al suo duale dipende dalla base)
In $\mathbb{R}^2$, la base canonica manda $e_1$ nel funzionale $x$. Ora prendi la base $b_1 = (2, 1)$, $b_2 = (1, 1)$ dell'@ex:dual-skew, con base duale $\varphi_1 = x - y$, $\varphi_2 = -x + 2y$. L'applicazione $b_i \mapsto \varphi_i$ manda $e_1 = b_1 - b_2$ in $\varphi_1 - \varphi_2 = 2x - 3y$. Due basi danno due funzionali diversi per lo stesso vettore $e_1$.
:::

Con $E$ questo non può accadere. Prendi una base qualsiasi $b_1, \dots, b_n$ di $V$, la sua base duale $\varphi_1, \dots, \varphi_n$, e la base duale di questa, una base di $V^{**}$. L'applicazione di valutazione ha $E(b_i)(\varphi_j) = \varphi_j(b_i) = \delta_{ij}$, quindi manda $b_i$ nell'$i$-esimo vettore di quella base di $V^{**}$. In queste coordinate la sua matrice è $I$, per ogni base. I matematici chiamano un'applicazione come $E$ naturale: commuta con tutti gli isomorfismi, nozione che la teoria delle categorie rende precisa.

In dimensione finita identifichiamo quindi $v$ con $\operatorname{ev}_v$ e scriviamo $V^{**} = V$. Allora un vettore è un funzionale di funzionali: $v(\varphi) = \varphi(v)$. Gli spazi $V$ e $V^{*}$ svolgono ruoli alla pari, e ogni enunciato su $V$ e $V^{*}$ ha un enunciato speculare con i ruoli scambiati. Le sezioni successive usano spesso questo fatto.

## Dimensione infinita

::: proposition prop:dual-double-dual-infinite (L'applicazione di valutazione non è suriettiva in dimensione infinita)
Se $V$ è di dimensione infinita, l'applicazione di valutazione $E \colon V \to V^{**}$ non è suriettiva.
:::

::: proof
Sia $(b_i)_{i \in I}$ una base di $V$, con $I$ infinito, e siano $\varphi_i$ i funzionali coordinate. Sia $\sigma$ la somma di tutte le coordinate, $\sigma(v) = \sum_i \varphi_i(v)$. Ogni $v$ ha solo un numero finito di coordinate non nulle, quindi la somma è finita e $\sigma$ è un funzionale. Non appartiene al sottospazio generato $U$ dai $\varphi_i$. Una combinazione finita dei $\varphi_i$ è pari a 0 su ogni $b_j$ con $j$ esterno a un insieme finito, mentre $\sigma(b_j) = 1$.

Quindi la famiglia $(\varphi_i)_{i \in I}$ insieme a $\sigma$ è linearmente indipendente in $V^{*}$. Estendila a una base di $V^{*}$ (@thm:fld-basis-exists). Per il @thm:fld-free-on-basis esiste un $\theta$ in $V^{**}$ con $\theta(\varphi_i) = 0$ per ogni $i$ e $\theta(\sigma) = 1$. Supponiamo $\theta = \operatorname{ev}_v$. Allora $\varphi_i(v) = 0$ per ogni $i$, quindi tutte le coordinate di $v$ sono 0 e $v = 0$. Ma $\operatorname{ev}_0(\sigma) = 0 \neq 1$. Quindi $\theta$ non appartiene all'immagine di $E$.
:::

::: lean prop:dual-double-dual-infinite
:::

Per $V = F[x]$ il funzionale $\sigma$ è $\operatorname{ev}_1$ dell'@ex:dual-polys-not-basis. L'elemento $\theta$ di $V^{**}$ nella dimostrazione non si può scrivere esplicitamente: deriva dal lemma di Zorn. Questo è tipico dei duali di spazi di dimensione infinita nell'algebra pura. L'analisi usa un duale più piccolo, i funzionali continui su uno spazio normato. Per molti spazi dell'analisi quel duale ha un doppio duale uguale allo spazio stesso, ma è un teorema diverso, su un duale diverso.

::: check chk:dual-double-dual
1. In $V = \mathbb{R}^2$, il vettore $v = (1, 2)$ dà $\operatorname{ev}_v$ in $V^{**}$. Trova $\operatorname{ev}_v(\varphi)$ per $\varphi(x, y) = 3x - y$.
2. Perché la dimostrazione del @thm:dual-double-dual non funziona per $V = F[x]$?
3. È vero che $\operatorname{ev}_v + \operatorname{ev}_w = \operatorname{ev}_{v + w}$? Quale proprietà di $E$ è questa?
:::
