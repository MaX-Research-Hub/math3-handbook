---
title: Induzione con funzioni
source: content/A8-representations-of-finite-groups/05-induction-reciprocity/07-indr-functions.md
source_hash: "dee87575"
translator: agent
reviewed_by: ""
---

Il prodotto tensoriale $\mathbb{C}[G] \otimes_{\mathbb{C}[H]} W$ è un modello della rappresentazione indotta. Un secondo modello usa funzioni su $G$ e non richiede alcuna scelta di rappresentanti delle classi laterali.

::: proposition prop:indr-function-model (Rappresentazioni indotte come funzioni)
Sia $\sigma: H \to \mathrm{GL}(W)$ una rappresentazione. Sia $F$ lo spazio delle funzioni $f: G \to W$ tali che $f(hx) = \sigma(h)f(x)$ per ogni $h \in H$ e $x \in G$, con azione $(g \cdot f)(x) = f(xg)$. Allora $F$ è una rappresentazione di $G$ e
$$ \Psi(f) = \frac{1}{|H|}\sum_{x \in G} x \otimes f(x^{-1}) $$
è un isomorfismo $\Psi: F \to \operatorname{Ind}_H^G W$.
:::

::: proof
Se $f \in F$, allora $(g \cdot f)(hx) = f(hxg) = \sigma(h)f(xg)$, quindi $g \cdot f \in F$. Inoltre $(g' \cdot (g \cdot f))(x) = f(xg'g)$, quindi si tratta di un'azione. Per $h \in H$ si ha $xh \otimes f(h^{-1}x^{-1}) = xh \otimes \sigma(h)^{-1}f(x^{-1}) = x \otimes f(x^{-1})$. Dunque i termini sono costanti su ogni classe laterale $xH$, e $\Psi(f) = \sum_i g_i \otimes f(g_i^{-1})$. La sostituzione $x = gy$ dà $\Psi(g \cdot f) = g\Psi(f)$.

Le classi laterali destre $Hg_i^{-1}$ coprono $G$, e $f(hg_i^{-1}) = \sigma(h)f(g_i^{-1})$. Quindi l'applicazione $f \mapsto (f(g_i^{-1}))_i$ è una biiezione $F \to W^t$, e $\dim F = [G : H]\dim W$. Se $\Psi(f) = 0$, allora ogni $f(g_i^{-1})$ è $0$, poiché la somma $\bigoplus_i g_i \otimes W$ è diretta. Quindi $f = 0$, e $\Psi$ è un'applicazione iniettiva tra spazi della stessa dimensione.
:::

::: lean prop:indr-function-model
:::

Per $H = 1$ e $W = \mathbb{C}$, $F$ è lo spazio di tutte le funzioni su $G$, e $g \cdot \delta_y = \delta_{yg^{-1}}$ per l'indicatrice $\delta_y$ di $y$. L'applicazione $\Psi$ manda $\delta_y$ nel vettore della base $e_{y^{-1}}$ di $\mathbb{C}[G]$. Quindi $\operatorname{Ind}_1^G 1$ è la rappresentazione regolare, in entrambi i modelli.

Il modello funzionale dà la seconda aggiunzione. Per una rappresentazione $V$ di $G$, l'applicazione $\phi \mapsto (v \mapsto \phi(v)(1))$ è un isomorfismo $\operatorname{Hom}_G(V, F) \cong \operatorname{Hom}_H(\operatorname{Res}V, W)$. La sua inversa manda $\alpha$ in $v \mapsto (x \mapsto \alpha(xv))$. Quindi $\operatorname{Ind}$ è un aggiunto destro di $\operatorname{Res}$ oltre che un aggiunto sinistro. Per un gruppo infinito e un sottogruppo di indice infinito, i due modelli differiscono.

::: check chk:indr-functions
1. Sia $H = G$. Dimostra che $f \mapsto f(1)$ è un isomorfismo $F \to W$.
2. Sia $H = \{1, (1\ 2)\}$ in $S_3$ e $W = \mathbb{C}$ con l'azione banale. Quanto vale $\dim F$?
3. Nello stesso caso, trova le funzioni in $F$ fissate da $G$.
:::
