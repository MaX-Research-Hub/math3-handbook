---
title: Annullatore e supporto
source: content/A7-commutative-algebra/02-localization/06-lclz-support.md
source_hash: "fe5bd73f"
translator: agent
reviewed_by: ""
---

Il modulo $k[x]/(x)$ su $k[x]$ vive nel punto $(x)$: in ogni altro primo $\mathfrak{p}$ l'elemento $x$ è un elemento invertibile di $k[x]_{\mathfrak{p}}$, e la localizzazione è $0$. L'insieme dei punti in cui un modulo non si annulla è il suo supporto.

::: definition def:lclz-annihilator (Annullatore di un modulo)
L'**annullatore di un modulo** $M$ su $A$ è l'ideale $\operatorname{Ann}(M) = \{a \in A : am = 0 \text{ per ogni } m \in M\}$.
:::

::: lean def:lclz-annihilator
:::

::: definition def:lclz-support (Supporto di un modulo)
Il **supporto di un modulo** $M$ su $A$ è l'insieme $\operatorname{Supp} M = \{\mathfrak{p} \in \operatorname{Spec} A : M_{\mathfrak{p}} \neq 0\}$.
:::

::: lean def:lclz-support
:::

Per la @prop:lclz-exact-local, $M = 0$ esattamente quando $\operatorname{Supp} M$ è vuoto. Per un modulo ciclico $A/I$ l'annullatore è $I$. Per l'@eq:lclz-quotient, $(A/I)_{\mathfrak{p}} = A_{\mathfrak{p}}/IA_{\mathfrak{p}}$, e per il @lem:lclz-ideals questo è $0$ esattamente quando $I$ incontra $A \setminus \mathfrak{p}$, cioè quando $I \not\subseteq \mathfrak{p}$. Quindi
$$ \operatorname{Supp}(A/I) = V(I) . $$ {#eq:lclz-supp-cyclic}

::: theorem thm:lclz-support (Il supporto di un modulo finitamente generato)
Sia $M$ un $A$-modulo finitamente generato. Allora $\operatorname{Supp} M = V(\operatorname{Ann}(M))$. In particolare $\operatorname{Supp} M$ è chiuso.
:::

::: proof
Sia $\mathfrak{p}$ un primo con $\operatorname{Ann}(M) \not\subseteq \mathfrak{p}$, e scegliamo $a \in \operatorname{Ann}(M)$ con $a \notin \mathfrak{p}$. Allora $m/s = am/(as) = 0$ per ogni $m/s \in M_{\mathfrak{p}}$, quindi $\mathfrak{p} \notin \operatorname{Supp} M$. Questa metà non richiede nessuna finitezza.

Viceversa, siano $m_1, \dots, m_n$ generatori di $M$ e supponiamo $M_{\mathfrak{p}} = 0$. Allora ogni $m_i/1 = 0$, quindi $u_i m_i = 0$ per un certo $u_i \notin \mathfrak{p}$. Il prodotto $u = u_1 \cdots u_n$ non sta in $\mathfrak{p}$ e annulla ogni $m_i$, quindi $u \in \operatorname{Ann}(M)$ e $\operatorname{Ann}(M) \not\subseteq \mathfrak{p}$.
:::

::: lean thm:lclz-support
:::

Due moduli sul piano mostrano che cosa vede il supporto (@fig:lclz-support). Per $k[x, y]/(xy)$ il supporto è $V(xy)$, i due assi. Per $k[x, y]/(x^2, xy)$ è $V(x^2, xy) = V(x)$, l'asse $y$, poiché un primo che contiene $x^2$ contiene $x$. Questo modulo differisce da $k[x, y]/(x)$, ma solo nell'origine. In un primo $\mathfrak{p} \ni x$ con $y \notin \mathfrak{p}$, l'elemento $y$ è invertibile, quindi $x = xy/y$ sta in $(x^2, xy)A_{\mathfrak{p}}$, e le due localizzazioni coincidono. Il supporto non ricorda questo punto immerso, già incontrato nell'@ex:prsp-embedded.

::: figure fig:lclz-support {fig=a7-lclz-support width=0.9}
I supporti, disegnati con i loro punti reali. Pannello (a): il supporto di $k[x, y]/(xy)$, i due assi. Pannello (b): il supporto di $k[x, y]/(x^2, xy)$, l'asse $y$. Il cerchietto segna l'origine, l'unico punto in cui questo modulo è più grande di $k[x, y]/(x)$.
:::

Allo stesso modo $k[x]/(x^2)$ e $k[x]/(x)$ hanno lo stesso supporto $\{(x)\}$ su $k[x]$, sebbene il primo abbia dimensione $2$ su $k$. Se il modulo non è finitamente generato, il supporto può essere diverso da $V(\operatorname{Ann}(M))$, e può non essere chiuso. Per $\mathbb{Q}$ su $\mathbb{Z}$ tutto va bene: $\operatorname{Ann}(\mathbb{Q}) = 0$, e $\mathbb{Q}_{\mathfrak{p}} = \mathbb{Q} \neq 0$ in ogni primo, quindi $\operatorname{Supp}\mathbb{Q} = \operatorname{Spec}\mathbb{Z} = V(0)$. Ma $\operatorname{Supp}(\mathbb{Q}/\mathbb{Z})$ è l'insieme dei primi non nulli, che non è chiuso (@exr:lclz-support-qz).

::: proposition prop:lclz-support-exact (Supporto in una successione esatta)
Per una successione esatta $0 \to M' \to M \to M'' \to 0$, $\operatorname{Supp} M = \operatorname{Supp} M' \cup \operatorname{Supp} M''$.
:::

::: proof
La successione $0 \to M'_{\mathfrak{p}} \to M_{\mathfrak{p}} \to M''_{\mathfrak{p}} \to 0$ è esatta. Quindi $M_{\mathfrak{p}} = 0$ esattamente quando $M'_{\mathfrak{p}} = 0$ e $M''_{\mathfrak{p}} = 0$.
:::

::: lean prop:lclz-support-exact
:::

Quindi il supporto di $M \oplus N$ è $\operatorname{Supp} M \cup \operatorname{Supp} N$. Per $\mathbb{Z}/12 \cong \mathbb{Z}/4 \oplus \mathbb{Z}/3$ è $\{(2), (3)\}$, come prevede $V(12)$. Allo stesso modo il supporto di $k[x]/(x^2(x - 1))$ su $k[x]$ è $V(x^2(x - 1)) = \{(x), (x - 1)\}$. In $(x)$ il fattore $x - 1$ è invertibile, e l'anello localizzato è $k[x]_{(x)}/(x^2)$, con un nilpotente. In $(x - 1)$ è $k[x]_{(x - 1)}/(x - 1) \cong k$.

::: check chk:lclz-support
1. Trova il supporto di $\mathbb{Z}/60$ su $\mathbb{Z}$, e di $\mathbb{Z} \oplus \mathbb{Z}/2$.
2. Trova $\operatorname{Ann}(\mathbb{Z}/4 \oplus \mathbb{Z}/6)$ e il supporto di questo modulo.
3. Su $k[x, y]$, trova il supporto di $k[x, y]/(x) \oplus k[x, y]/(y - 1)$.
:::
