---
title: Soluzioni
source: content/A8-representations-of-finite-groups/05-induction-reciprocity/solutions.md
source_hash: "1b9ee790"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:indr-opening
1. Gli elementi $1$, $(1\ 2)$ e $(1\ 2\ 3)$ di $S_3$ appartengono alle classi di $1$, $(1\ 2)$ e $(1\ 2\ 3)$ di $S_4$. Quindi $\operatorname{Res}\chi_3 = 3, 1, 0$. Questo è il carattere di $S_3$ su $\{1, 2, 3\}$, che è $1 + \chi$.
2. Un carattere lineare è un omomorfismo $G \to \mathbb{C}^{\times}$. La sua restrizione a $H$ è un omomorfismo $H \to \mathbb{C}^{\times}$, quindi è un carattere lineare di $H$.
3. Poiché $|G| = 2|H|$ e $\langle \chi, \chi \rangle = 1$,
$$ \langle \operatorname{Res}\chi, \operatorname{Res}\chi \rangle_H = \frac{1}{|H|}\Bigl(|G| - \sum_{g \notin H}|\chi(g)|^2\Bigr) = 2 - \frac{1}{|H|}\sum_{g \notin H}|\chi(g)|^2. $$
Se $\chi(g) \ne 0$ per un certo $g \notin H$, la norma è minore di $2$. Essendo un numero intero positivo, è $1$, e $\operatorname{Res}\chi$ è irriducibile per il @thm:chor-irreducibility.
:::

::: answer chk:indr-induced
1. La classe di $(1\ 2)(3\ 4)$ ha $3$ elementi, tutti in $V_4$. Quindi il valore lì è $\frac{24}{4 \cdot 3} \cdot 3 = 6$. Il valore in $1$ è $6$, e le altre classi non incontrano $V_4$. Quindi $\operatorname{Ind}1 = 6, 0, 6, 0, 0$, che è $1 + \operatorname{sgn} + 2\chi_2$.
2. Se $H$ è normale e $g \notin H$, allora $x^{-1}gx \notin H$ per ogni $x$. Quindi ogni termine $\psi^{\circ}(x^{-1}gx)$ è $0$.
3. No. Il grado di $\operatorname{Ind}\psi$ è $2\psi(1)$, che è pari.
:::

::: answer chk:indr-reciprocity
1. L'unico arco in $\bar\lambda$ porta a $\chi$, quindi $\operatorname{Ind}\bar\lambda = \chi$. La formula delle classi dà $2$ in $1$, $\frac{6}{3 \cdot 2}(\omega^2 + \omega) = -1$ in $r$, e $0$ nelle riflessioni.
2. Se $\psi = \psi_1 + \psi_2$ con caratteri $\psi_1$ e $\psi_2$, allora $\operatorname{Ind}\psi = \operatorname{Ind}\psi_1 + \operatorname{Ind}\psi_2$ è una somma di due caratteri, quindi è riducibile.
3. Tutti i caratteri irriducibili $\mu$ di $G$ sono lineari. Per la reciprocità, $\langle \operatorname{Ind}\lambda, \mu \rangle_G = \langle \lambda, \operatorname{Res}\mu \rangle_H$, che è $1$ se $\operatorname{Res}\mu = \lambda$ e $0$ altrimenti. Quindi $\operatorname{Ind}\lambda$ è la somma dei $\mu$ con $\operatorname{Res}\mu = \lambda$, e il suo grado $[G : H]$ è il loro numero.
:::

::: answer chk:indr-permutation
1. L'elemento $(1\ 2)$ fissa $\{\{1, 2\}, \{3, 4\}\}$ e scambia le coppie $\{\{1, 3\}, \{2, 4\}\}$ e $\{\{1, 4\}, \{2, 3\}\}$. Quindi lo stabilizzatore ha $2$ orbite, e il rango è $2$ per la @prop:indr-rank.
2. Lo stabilizzatore di un punto è banale, quindi ha $n$ orbite su $C_n$, e il rango è $n$. Inoltre $\pi = n, 0, \dots, 0$ e $\langle \pi, \pi \rangle = n^2/n = n$.
3. Il gruppo è transitivo sulle $n(n - 1)$ coppie ordinate di punti distinti. La dimensione di un'orbita divide $|G|$ per il teorema orbita-stabilizzatore.
:::

::: answer chk:indr-tables
1. La classe di $(1\ 2)(3\ 4)$ non incontra $C_3$. La classe di $(1\ 2\ 3)$ in $A_4$ ha $4$ elementi e incontra $C_3$ solo in $(1\ 2\ 3)$, quindi il valore lì è $\frac{12}{3 \cdot 4} = 1$, e lo stesso vale per $(1\ 3\ 2)$. Quindi $\operatorname{Ind}1 = 4, 0, 1, 1 = 1 + \psi$.
2. Il sottogruppo $\langle i \rangle$ è abeliano di indice $2$, quindi ogni grado è al più $2$. Con $8 = \sum \chi(1)^2$ e $5$ classi, i gradi sono $1, 1, 1, 1, 2$.
3. Entrambi valgono $4$ in $1$ e $0$ fuori da $T$. Sulle traslazioni, i valori sono $\frac{20}{5 \cdot 4}$ volte la somma di $\zeta^{2b}$ per $b \ne 0$, che è $\zeta^2 + \zeta^4 + \zeta + \zeta^3 = -1$.
:::

::: answer chk:indr-artin-brauer
1. In $E = C \times P$, il fattore ciclico $C$ commuta con $C$ e con $P$, quindi è centrale. Il centro di $S_3$ è banale, quindi $C = 1$ e $S_3 = P$ sarebbe un $p$-gruppo. Ma $|S_3| = 6$.
2. In $1, g, g^2, g^3$, $\theta_{C_4} = 0, 4, 0, 4$, e $2 - 2\lambda_2 = 2 - 2, 2 + 2, 2 - 2, 2 + 2$.
3. $\operatorname{Ind}$ manda un carattere in un carattere, il carattere della rappresentazione indotta, ed è lineare. Quindi manda una differenza di caratteri in una differenza di caratteri.
:::

::: answer chk:indr-functions
1. Per $H = G$, $f(x) = \sigma(x)f(1)$, quindi $f$ è determinato da $f(1)$, e ogni $w \in W$ dà una tale $f$. Inoltre $(g \cdot f)(1) = f(g) = \sigma(g)f(1)$, quindi $f \mapsto f(1)$ commuta con $G$.
2. $\dim F = [G : H]\dim W = 3$.
3. Una $f$ fissata da $G$ soddisfa $f(xg) = f(x)$ per ogni $x, g$, quindi è costante, e le costanti stanno in $F$. Lo spazio delle funzioni fissate ha dimensione $1 = \langle \pi, 1 \rangle$.
:::

## Esercizi

::: solution exr:indr-c3-trivial
Il valore in $1$ è $2$. In $r$, la classe $\{r, r^2\}$ sta in $C_3$, e il valore è $\frac{6}{3 \cdot 2}(1 + 1) = 2$. Nelle riflessioni è $0$. Quindi $\operatorname{Ind}1 = 2, 0, 2 = 1 + \operatorname{sgn}$. Nella @fig:indr-reciprocity, gli archi in $1 \in \operatorname{Irr}(C_3)$ portano a $1$ e $\operatorname{sgn}$.
:::

::: solution exr:indr-regular
Per $H = 1$, $\operatorname{Ind}1(g) = \sum_{x \in G}1^{\circ}(x^{-1}gx)$, che è $|G|$ per $g = 1$ e $0$ altrimenti. Questo è $\chi_{\mathrm{reg}}$. Per la reciprocità, $\langle \operatorname{Ind}_1^G 1, \chi \rangle_G = \langle 1, \operatorname{Res}\chi \rangle_1 = \chi(1)$.
:::

::: solution exr:indr-s4-d4
In $S_4$, $r^2 = (1\ 3)(2\ 4)$ e $(1\ 2)(3\ 4)$ sono doppie trasposizioni, $r$ è un $4$-ciclo e $(1\ 3)$ è una trasposizione. Quindi le restrizioni sono
$$ 1 \mapsto 1, \quad \operatorname{sgn} \mapsto 1, 1, -1, -1, 1 = \lambda_3, \quad \chi_2 \mapsto 2, 2, 0, 0, 2 = 1 + \lambda_3, $$
$$ \chi_3 \mapsto 3, -1, -1, 1, -1 = \rho + \lambda_2, \qquad \chi_3' \mapsto 3, -1, 1, -1, -1 = \rho + \lambda_1. $$
La reciprocità legge le stesse molteplicità dal lato di $D_4$:
$$ \operatorname{Ind}1 = 1 + \chi_2, \quad \operatorname{Ind}\lambda_1 = \chi_3', \quad \operatorname{Ind}\lambda_2 = \chi_3, \quad \operatorname{Ind}\lambda_3 = \operatorname{sgn} + \chi_2, \quad \operatorname{Ind}\rho = \chi_3 + \chi_3'. $$
I gradi sono $3, 3, 3, 3, 6$, che è $[S_4 : D_4] = 3$ volte i gradi in $D_4$.
:::

::: solution exr:indr-gl2-lines
Ogni retta di $\mathbb{F}_2^2$ ha un vettore non nullo, quindi le $3$ rette sono i $3$ vettori non nulli. Una matrice che fissa tutti loro fissa una base, quindi è $I$, e l'azione è fedele. Poiché $|\mathrm{GL}_2(\mathbb{F}_2)| = (4 - 1)(4 - 2) = 6$, l'azione è un isomorfismo su $S_3$. Allora $\pi = 3, 1, 0$ e $\pi - 1 = 2, 0, -1 = \chi$.
:::

::: solution exr:indr-transitivity-modules
Definiamo $\Phi(g \otimes (h \otimes w)) = gh \otimes w$. L'espressione è bilanciata su $\mathbb{C}[K]$ nel prodotto tensoriale interno e su $\mathbb{C}[H]$ in quello esterno: $gh' \otimes (h \otimes w)$ e $g \otimes (h'h \otimes w)$ vanno entrambi in $gh'h \otimes w$. Quindi $\Phi$ è ben definita, e commuta con $G$. L'applicazione $\Phi'(g \otimes w) = g \otimes (1 \otimes w)$ è anch'essa ben definita, poiché $gk \otimes (1 \otimes w) = g \otimes (k \otimes w) = g \otimes (1 \otimes kw)$. Allora $\Phi\Phi' = 1$, e $\Phi'\Phi(g \otimes (h \otimes w)) = gh \otimes (1 \otimes w) = g \otimes (h \otimes w)$. Per i caratteri, l'affermazione segue anche dalla @prop:indr-transitivity e dal @cor:chor-determines.
:::

::: solution exr:indr-push-pull-modules
Sia $\Phi(g \otimes (w \otimes v)) = (g \otimes w) \otimes gv$. Per $h \in H$, $gh \otimes (w \otimes v)$ e $g \otimes (hw \otimes hv)$ vanno entrambi in $(gh \otimes w) \otimes ghv$, quindi $\Phi$ è ben definita. Commuta con $G$: l'elemento $g'$ manda $g \otimes (w \otimes v)$ in $g'g \otimes (w \otimes v)$, e $\Phi$ manda questo in $(g'g \otimes w) \otimes g'gv = g'\bigl((g \otimes w) \otimes gv\bigr)$. È suriettiva, poiché $(g_i \otimes w) \otimes v = \Phi(g_i \otimes (w \otimes g_i^{-1}v))$. Entrambi i membri hanno dimensione $[G : H]\dim W\dim V$, quindi $\Phi$ è un isomorfismo. La sua forma in termini di caratteri è la @prop:indr-push-pull.
:::

::: solution exr:indr-rank-reciprocity
L'elemento $g$ fissa $\pi_X(g)\pi_Y(g)$ punti di $X \times Y$. I valori sono interi, quindi $\langle \pi_X, \pi_Y \rangle = \frac{1}{|G|}\sum_g \pi_X(g)\pi_Y(g)$, che è il numero di orbite su $X \times Y$ per il lemma di Burnside. Con $\pi_X = \operatorname{Ind}_H^G 1$, la reciprocità dà $\langle 1, \operatorname{Res}\pi_Y \rangle_H$, il numero di orbite di $H$ su $Y$. Per i vertici e gli spigoli, con $S_4$, $\frac{1}{24}(4 \cdot 6 + 6 \cdot 2 \cdot 2) = 2$. Lo stabilizzatore $S_3$ del punto $4$ ha due orbite sugli spigoli: quelli che passano per $4$ e quelli che non ci passano.
:::

::: solution exr:indr-dihedral
Il commutatore $srs^{-1}r^{-1} = r^{-2}$ genera $\langle r^2 \rangle$, che è normale, e $D_n/\langle r^2 \rangle$ ha ordine $4$ con tutti i quadrati banali. Quindi i quattro caratteri lineari mandano $r$ e $s$ in $\pm 1$ indipendentemente, per la @prop:rgal-linear-abelianization. Per la Sezione 5.5, $\operatorname{Ind}\lambda_k$ ha norma $1$ esattamente quando $2k \not\equiv 0$, cioè per $k \ne 0, n/2$. Per $1 \le k < l \le n/2 - 1$, la reciprocità dà $\langle \operatorname{Ind}\lambda_k, \operatorname{Ind}\lambda_l \rangle = \langle \lambda_k, \lambda_l + \lambda_{-l} \rangle = 0$, poiché $k \not\equiv \pm l$. Quindi questi $n/2 - 1$ caratteri di grado $2$ sono distinti. Poiché $4 + 4(n/2 - 1) = 2n$, l'elenco è completo per il @cor:chor-sum-squares.
:::

::: solution exr:indr-affine-p
Le traslazioni formano un sottogruppo normale $T \cong C_p$ con $F/T \cong (\mathbb{Z}/p)^{\times}$, ciclico di ordine $p - 1$. Coniugare $x \mapsto x + b$ con $x \mapsto cx$ dà $x \mapsto x + cb$, quindi le traslazioni non banali formano una sola classe, e i commutatori riempiono $T$. Quindi $F$ ha $p - 1$ caratteri lineari. Un'applicazione $x \mapsto ax + b$ con $a \ne 1$ fissa $b/(1 - a)$ ed è coniugata a $x \mapsto ax$. Il suo centralizzatore è $\{x \mapsto a'x\}$, quindi la sua classe ha $p$ elementi, le applicazioni $x \mapsto ax + b$. Questo dà $1 + 1 + (p - 2) = p$ classi, e un carattere irriducibile in più, di grado $d$ con $p(p - 1) = (p - 1) + d^2$, quindi $d = p - 1$. Sia $\theta(x \mapsto x + b) = \zeta^b$ con $\zeta = e^{2\pi i/p}$. Allora $\operatorname{Ind}_T\theta$ vale $p - 1$ in $1$, $\frac{p(p - 1)}{p(p - 1)}\sum_{b \ne 0}\zeta^b = -1$ sulle traslazioni, e $0$ altrove. La sua norma è $\frac{(p - 1)^2 + (p - 1)}{p(p - 1)} = 1$.
:::

::: solution exr:indr-q8
Le classi sono $\{1\}$, $\{-1\}$, $\{\pm i\}$, $\{\pm j\}$ e $\{\pm k\}$. Il quoziente $Q_8/\{\pm 1\}$ ha ordine $4$ e tutti i suoi quadrati sono banali, quindi è $V_4$. I suoi quattro caratteri danno $1, 1, \pm 1, \pm 1, \pm 1$ con il prodotto degli ultimi tre uguale a $1$. Sia $\lambda(i) = i$ su $\langle i \rangle$. La formula delle classi dà $\operatorname{Ind}\lambda = 2, -2, 0, 0, 0$: in $-1$ il valore è $\frac{8}{4 \cdot 1}\lambda(-1) = -2$, e in $\pm i$ è $\frac{8}{4 \cdot 2}(i - i) = 0$. La sua norma è $\frac{1}{8}(4 + 4) = 1$, e $4 + 4 = 8$ completa la tabella.
:::

::: solution exr:indr-compute
Il test `TestS5Pairs` in `examples/A8/induce/induce_test.go` fa questo. Estende ogni permutazione dei punti alle $10$ coppie, costruisce $S_5$ con `Closure`, e chiama `PermRank` sui punti e sulle coppie. Sulle classi dei tipi $1^5$, $2\,1^3$, $3\,1^2$, $2^2\,1$, $4\,1$, $3\,2$ e $5$, di dimensioni $1, 10, 20, 15, 30, 20, 24$, le coppie danno $\pi = 10, 4, 1, 2, 0, 1, 0$, e
$$ \langle \pi, \pi \rangle = \tfrac{1}{120}(100 + 160 + 20 + 60 + 20) = 3. $$
Con $\chi_4 = 4, 2, 1, 0, 0, -1, -1$, $\langle \pi, \chi_4 \rangle = \frac{1}{120}(40 + 80 + 20 - 20) = 1$. Quindi $\chi_5 = \pi - 1 - \chi_4 = 5, 1, -1, 1, -1, 1, 0$, con norma $\frac{1}{120}(25 + 10 + 20 + 15 + 30 + 20) = 1$. Il test verifica che $1$, $\chi_4$ e $\chi_5$ siano ortonormali. Per $A_5$, il test `TestA5SixPoints` trova i $6$ sottogruppi di ordine $5$, fa agire $A_5$ su di essi per coniugio, e trova il rango $2$, quindi l'azione è doppiamente transitiva per il @thm:indr-doubly-transitive.
:::

::: solution exr:indr-lean-char-tensor
```lean
import Mathlib.RepresentationTheory.Character

example {k G V W : Type*} [Field k] [Group G] [AddCommGroup V] [Module k V]
    [AddCommGroup W] [Module k W] [FiniteDimensional k V] [FiniteDimensional k W]
    (ρ : Representation k G V) (σ : Representation k G W) (g : G) :
    (ρ.tprod σ).character g = ρ.character g * σ.character g := by
  rw [Representation.char_tensor, Pi.mul_apply]
```
Il lemma `Representation.char_tensor` afferma l'uguaglianza delle funzioni, $\chi_{\rho \otimes \sigma} = \chi_\rho \cdot \chi_\sigma$. `Pi.mul_apply` valuta il prodotto di due funzioni in $g$.
:::

::: solution exr:indr-doubly-transitive-commutant
Sia $P_g$ la matrice di permutazione di $g$. Allora $(P_gTP_g^{-1})_{gx, gy} = T_{x, y}$, quindi $T$ commuta con tutti i $P_g$ esattamente quando $T_{gx, gy} = T_{x, y}$. Una $T$ di questo tipo è costante su ogni orbita di $G$ su $X \times X$. Le matrici indicatrici delle $r$ orbite formano una base, quindi lo spazio ha dimensione $r$. Per la @prop:chor-hom-dim, questa dimensione è $\dim \operatorname{End}_G(\mathbb{C}X) = \langle \pi, \pi \rangle$.
:::

::: solution exr:indr-artin-span
Sia $\varphi$ una funzione di classe con $\langle \varphi, \operatorname{Ind}_A\lambda \rangle_G = 0$ per tutti gli $A$ e $\lambda$ di questo tipo. Per la reciprocità, $\langle \operatorname{Res}_A\varphi, \lambda \rangle_A = 0$ per ogni carattere lineare $\lambda$ di $A$. Questi caratteri formano una base delle funzioni di classe di $A$ (@thm:chor-basis e il @thm:rgal-abelian-degree-one), quindi $\operatorname{Res}_A\varphi = 0$. Ogni $g$ sta nel sottogruppo ciclico $\langle g \rangle$, quindi $\varphi(g) = 0$. Il complemento ortogonale del sottospazio generato è $0$, quindi il sottospazio generato è l'insieme di tutte le funzioni di classe.
:::

::: solution exr:indr-function-character
Le classi laterali $Hg_i^{-1}$ coprono $G$ senza sovrapposizioni, quindi $F = \bigoplus_i F_i$, e $f \mapsto f(g_i^{-1})$ identifica $F_i$ con $W$. La funzione $g \cdot f$ ha supporto $(\text{supporto di } f)g^{-1}$, quindi $g$ manda $F_i$ in $F_j$ con $Hg_i^{-1}g^{-1} = Hg_j^{-1}$, cioè $gg_iH = g_jH$. Solo gli $F_i$ con $g_i^{-1}gg_i \in H$ contribuiscono alla traccia. Per questi,
$$ (g \cdot f)(g_i^{-1}) = f\bigl((g_i^{-1}gg_i)g_i^{-1}\bigr) = \sigma(g_i^{-1}gg_i)f(g_i^{-1}), $$
quindi la traccia su $F_i$ è $\psi(g_i^{-1}gg_i)$. La somma è $\sum_i \psi^{\circ}(g_i^{-1}gg_i) = \operatorname{Ind}\psi(g)$.
:::

::: solution exr:indr-normal-restriction
Per $h \in H$, ogni $x^{-1}hx$ sta in $H$. Scriviamo $x = g_iy$ con $y \in H$. Allora
$$ \operatorname{Ind}\psi(h) = \frac{1}{|H|}\sum_i\sum_{y \in H}\psi(y^{-1}g_i^{-1}hg_iy) = \sum_i \psi(g_i^{-1}hg_i) = \sum_i \psi^{g_i}(h). $$
Ogni $\psi^g$ è un carattere irriducibile di $H$, con la norma di $\psi$, e $\psi^{gy} = \psi^g$ per $y \in H$. Quindi, per la reciprocità, $\langle \operatorname{Ind}\psi, \operatorname{Ind}\psi \rangle = \langle \psi, \sum_i \psi^{g_i} \rangle$ è il numero delle classi laterali $gH$ con $\psi^g = \psi$. È $1$ esattamente quando $\psi^g \ne \psi$ per ogni $g \notin H$. In $D_n$, $\lambda_k^s = \lambda_{-k}$, che differisce da $\lambda_k$ esattamente quando $2k \not\equiv 0$. In $F_{20}$, il coniugio per $x \mapsto ax$ manda $\theta$ in $b \mapsto \zeta^{b/a}$, che differisce da $\theta$ per $a \ne 1$.
:::

::: solution exr:indr-brauer-reduction
1. $V$ è chiuso rispetto a somme e opposti. Per $\chi \in R(G)$, la @prop:indr-push-pull dà $\chi \cdot \operatorname{Ind}_E\varphi = \operatorname{Ind}_E(\varphi \cdot \operatorname{Res}\chi)$, e $\varphi \cdot \operatorname{Res}\chi \in R(E)$.
2. Un gruppo ciclico $A$ è elementare per ogni primo $p$: è il prodotto del suo $p$-sottogruppo di Sylow e di un gruppo ciclico di ordine primo rispetto a $p$. La dimostrazione del @thm:indr-artin scrive $|G| \cdot 1 = \sum_A \operatorname{Ind}_A\theta_A$ con $\theta_A \in R(A)$.
3. Nessun primo divide sia $|G|$ sia tutti gli $m_p$, poiché $p \nmid m_p$ quando $p$ divide $|G|$. Quindi esistono interi $a$ e $b_p$ con $a|G| + \sum_p b_pm_p = 1$, e $1 = a|G| \cdot 1 + \sum_p b_pm_p \cdot 1 \in V$. Un ideale che contiene $1$ è $R(G)$.
4. Ogni $\varphi \in R(E)$ è una combinazione intera di caratteri irriducibili di $E$, ciascuno della forma $\operatorname{Ind}_{E'}^E\lambda$. Un sottogruppo $E'$ di un gruppo elementare è elementare. Per la @prop:indr-transitivity, $\operatorname{Ind}_E^G\operatorname{Ind}_{E'}^E\lambda = \operatorname{Ind}_{E'}^G\lambda$. Quindi ogni carattere di $G$ è una combinazione intera come nel @thm:indr-brauer. La parte difficile della dimostrazione di Brauer è l'esistenza degli $m_p$ [@serre1977, Capitolo 10].
:::

::: solution exr:indr-frobenius-1898
1. Per $\chi \in \operatorname{Irr}(G)$, $\langle \operatorname{Ind}\psi, \chi \rangle = \langle \psi, \operatorname{Res}\chi \rangle_H$, un intero almeno $0$, poiché entrambi sono caratteri di $H$ (@cor:chor-multiplicity). Per il @thm:chor-basis, $\operatorname{Ind}\psi = \sum_\chi \langle \operatorname{Ind}\psi, \chi \rangle\chi$, e questo è un carattere di grado $[G : H]\psi(1) > 0$.
2. $\langle \operatorname{Res}\chi, \operatorname{Res}\chi \rangle_H = \frac{1}{|H|}\bigl(|G| - \sum_{g \notin H}|\chi(g)|^2\bigr) = [G : H] - \frac{1}{|H|}\sum_{g \notin H}|\chi(g)|^2$. L'uguaglianza vale esattamente quando $\chi(g) = 0$ per ogni $g \notin H$.
3. $\chi_2 = 2, 0, 2, -1, 0$ vale $0$ nelle permutazioni dispari. La sua restrizione $\lambda + \bar\lambda$ ha norma $2 = [S_4 : A_4]$.
:::
