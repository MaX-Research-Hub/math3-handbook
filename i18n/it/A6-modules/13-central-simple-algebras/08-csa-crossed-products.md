---
title: Prodotti incrociati
source: content/A6-modules/13-central-simple-algebras/08-csa-crossed-products.md
source_hash: "4c8560e8"
translator: agent
reviewed_by: ""
---

## Prodotti incrociati {#sec:csa-link-a5 link=A5}

Questa sezione facoltativa si collega alla teoria di Galois. A5 studia un'[[galois-extension|estensione di Galois]] finita $L/k$ attraverso il suo [[galois-group|gruppo di Galois]] $G$. Con questa estensione si costruiscono algebre centrali semplici che contengono $L$ come sottocampo massimale. Per un teorema di Brauer, Hasse e Noether e di Albert, ogni algebra a divisione centrale su un'estensione finita di $\mathbb{Q}$ è un'algebra ciclica, in particolare un prodotto incrociato [@brauerhassenoether1932]. Questa sezione enuncia i fatti; A10 li dimostra con la coomologia di Galois.

**Prodotti incrociati.** Sia $L/k$ un'estensione di Galois di grado $n$ con gruppo $G$. Sia $c : G \times G \to L^\times$ un'applicazione tale che
$$ c(\sigma, \tau)\, c(\sigma\tau, \rho) = \sigma\bigl(c(\tau, \rho)\bigr)\, c(\sigma, \tau\rho) \quad \text{per ogni } \sigma, \tau, \rho \in G . $$ {#eq:csa-cocycle}
Il prodotto incrociato $(L, G, c)$ è lo spazio vettoriale su $L$ con una base $u_\sigma$, una per ogni $\sigma \in G$, e con il prodotto dato da
$$ u_\sigma\, x = \sigma(x)\, u_\sigma \quad (x \in L), \qquad u_\sigma u_\tau = c(\sigma, \tau)\, u_{\sigma\tau} . $$
La condizione @eq:csa-cocycle afferma che $(u_\sigma u_\tau) u_\rho = u_\sigma (u_\tau u_\rho)$. L'algebra $(L, G, c)$ è centrale semplice su $k$ di grado $n$, e $L$ è un sottocampo massimale. Una nuova base $b_\sigma u_\sigma$ con $b_\sigma \in L^\times$ dà la stessa algebra e modifica $c$. Le funzioni $c$ a meno di questa modifica formano il gruppo di coomologia $H^2(G, L^\times)$. Le classi in $\operatorname{Br}(k)$ che $L$ spezza formano un sottogruppo $\operatorname{Br}(L/k)$, e $[(L, G, c)] \leftrightarrow [c]$ è un isomorfismo $\operatorname{Br}(L/k) \cong H^2(G, L^\times)$.

**Algebre cicliche.** Sia $G$ un gruppo ciclico di ordine $n$ con generatore $\sigma$, e sia $b \in k^\times$. L'algebra ciclica $(L/k, \sigma, b)$ ha base $1, u, \dots, u^{n-1}$ su $L$, con $ux = \sigma(x)u$ per $x \in L$ e $u^n = b$. La sua classe è $1$ esattamente quando $b$ è una [[field-norm|norma di campo]] $N_{L/k}(\gamma)$ con $\gamma \in L^\times$, e
$$ \operatorname{Br}(L/k) \cong k^\times / N_{L/k}(L^\times) . $$

**Le algebre di quaternioni sono cicliche.** Sia $a \in k$ non nullo che non sia un quadrato, e sia $L = k + ki \cong k(\sqrt a)$ dentro $(a, b)_k$, con $\sigma(\sqrt a) = -\sqrt a$. Allora $ji = \sigma(i)j$ e $j^2 = b$, quindi $(a, b)_k = (L/k, \sigma, b)$ con $u = j$. Scriviamo $x = \alpha + \beta j$ con $\alpha = x_0 + x_1 i$ e $\beta = x_2 + x_3 i$ in $L$. Poiché $N_{L/k}(x_0 + x_1\sqrt a) = x_0^2 - ax_1^2$, l'@eq:csa-norm diventa
$$ N(x) = N_{L/k}(\alpha) - b\, N_{L/k}(\beta) . $$
Se $N(x) = 0$ con $x \neq 0$, allora $\beta \neq 0$ e $b = N_{L/k}(\alpha/\beta)$. Viceversa, se $b = N_{L/k}(\gamma)$, allora $\gamma + j$ ha norma $0$. Quindi per la @prop:csa-quaternion-simple, $(a, b)_k \cong M_2(k)$ esattamente quando $b$ è una norma da $k(\sqrt a)$. Per $\mathbb{Q}(\sqrt{-1})/\mathbb{Q}$, il numero $-1$ non è una norma, poiché $x^2 + y^2 = -1$ non ha soluzioni razionali. Quindi $(-1, -1)_{\mathbb{Q}}$ è un anello a divisione, come mostrato nell'@ex:csa-hamilton.
