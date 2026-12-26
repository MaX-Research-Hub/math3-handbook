---
title: Soluzioni
source: content/A8-representations-of-finite-groups/06-mackey-theory/solutions.md
source_hash: "3facabb6"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:mck-opening
1. Poiché $C_3$ è normale, $C_3gC_3 = gC_3C_3 = gC_3$. Quindi le classi laterali doppie sono le due classi laterali $C_3$ e $(1\ 2)C_3$.
2. Entrambe le classi laterali doppie hanno $12$ elementi. Per $g = 1$, $H \cap Y = \{1, (1\ 2)\}$, quindi $|HY| = 6 \cdot 4/2 = 12$. L'altra classe laterale doppia contiene gli altri $12$ elementi.
3. La classe laterale doppia di $1$ è $HK$. C'è una sola classe laterale doppia esattamente quando essa coincide con tutto $G$.
:::

::: answer chk:mck-formula
1. Qui $K \backslash G / 1$ è l'insieme delle classi laterali destre $Ks$, e $K_s = 1$. Quindi $\operatorname{Res}_K\chi_{\mathrm{reg}} = [G : K]\operatorname{Ind}_1^K 1$, che è $[G : K]$ volte il carattere regolare di $K$.
2. Poiché $H$ è normale, $HsH = sH$ e $H_s = H \cap sHs^{-1} = H$. Ogni termine è $\operatorname{Ind}_H^H{}^s\psi = {}^s\psi$, uno per ogni classe laterale $sH$.
3. Ci sono due classi laterali doppie $S_3 \backslash S_4 / Y$ (domanda 2 della Sezione 6.1). Ogni termine è $\langle 1, 1 \rangle = 1$, quindi la risposta è $2$. Infatti $\operatorname{Ind}_Y 1 = 1 + \chi_2 + \chi_3$ e $\operatorname{Ind}_{S_3}1 = 1 + \chi_3$.
:::

::: answer chk:mck-criterion
1. Qui $H$ è normale, e gli elementi esterni a $H$ formano una sola classe laterale $sH$. Poiché ${}^{sh}\psi = {}^s({}^h\psi) = {}^s\psi$ per $h \in H$, la condizione della @prop:mck-normal-criterion per un solo $s$ equivale a quella per tutti.
2. In $D_6$, ${}^s\lambda_k = \lambda_{-k}$, e $\lambda_{-k} \ne \lambda_k$ esattamente quando $2k \not\equiv 0 \pmod 6$. Quindi $\operatorname{Ind}\lambda_k$ è irriducibile per $k = 1, 2, 4, 5$ ed è riducibile per $k = 0, 3$.
3. Prendiamo $s \notin H$. Su $H_s$ entrambe le restrizioni nella condizione 2 sono il carattere banale, quindi non sono disgiunte.
:::

::: answer chk:mck-clifford
1. Ogni carattere irriducibile di un gruppo abeliano è lineare, quindi $\theta(1) = 1$.
2. Con $\lambda_1(r) = i$ e $srs^{-1} = r^{-1}$, ${}^s\lambda_1(r) = \lambda_1(r^{-1}) = -i$. Quindi ${}^s\lambda_1 \ne \lambda_1$, e $I_{D_4}(\lambda_1) = C_4$.
3. Per il @cor:mck-index-two, $\chi$ si spezza esattamente quando è $0$ all'esterno di $A_3$. Ciò vale per il carattere $2, 0, -1$ di grado $2$, che si restringe ai due caratteri lineari di $A_3$ diversi da $1$. I caratteri $1$ e $\operatorname{sgn}$ restano irriducibili.
:::

::: answer chk:mck-little-group
1. Scriviamo $D_4 = C_4 \rtimes \langle s \rangle$. Le orbite su $\hat C_4$ sono $\{\lambda_0\}$, $\{\lambda_2\}$ e $\{\lambda_1, \lambda_3\}$. I due caratteri fissi hanno piccolo gruppo $C_2$ e danno $4$ caratteri lineari. La coppia dà un carattere di grado $2$.
2. Qui $H$ fissa ogni $\lambda \in \hat A$. Ogni orbita è un singolo carattere $\lambda$ con piccolo gruppo $H$, quindi i caratteri irriducibili sono i prodotti $\lambda\rho$, con $\lambda \in \hat A$ e $\rho \in \operatorname{Irr}(H)$.
3. Ha $q$ caratteri irriducibili. Il coniugio per $x \mapsto x + c$ manda $x \mapsto ax + b$ in $x \mapsto ax + b + (1 - a)c$, e il coniugio per $x \mapsto dx$ lo manda in $x \mapsto ax + db$. Quindi le classi sono $\{1\}$, le $q - 1$ traslazioni diverse da $1$, e per ogni $a \ne 1$ le $q$ applicazioni con questo $a$. Ciò dà $1 + 1 + (q - 2) = q$ classi.
:::

::: answer chk:mck-gl2
1. $|B| = q(q - 1)^2 = 36$, $|T| = (q - 1)^2 = 9$ e $|U| = q = 4$, e $9 \cdot 4 = 36$.
2. Le rette fisse sono $\langle e_1 \rangle$, con autovalore $a$, e $\langle e_2 \rangle$, con autovalore $b$. Poiché $\det = ab$, $W(\alpha, \beta) = \alpha(a)\beta(b) + \alpha(b)\beta(a)$.
3. Ci sono $q(q - 1)/2 = 6$ caratteri cuspidali, ciascuno di grado $q - 1 = 3$.
:::

## Esercizi

::: solution exr:mck-s3-double-cosets
La classe laterale doppia di $1$ è $H$, con $2$ elementi, e $|H| \cdot |H|/|H \cap H| = 2$. Per $g = (1\ 3)$, $H \cap gHg^{-1} = \{1, (1\ 2)\} \cap \{1, (2\ 3)\} = 1$, quindi $|HgH| = 4$. È il complemento $\{(1\ 3), (2\ 3), (1\ 2\ 3), (1\ 3\ 2)\}$ di $H$. Quindi ci sono due classi laterali doppie, con $2 + 4 = 6$ elementi.
:::

::: solution exr:mck-a4-inertia
Il coniugio per $(1\ 2\ 3)$ permuta ciclicamente i tre caratteri diversi da $1$ (Sezione 6.4). Quindi $A_4/V_4 \cong C_3$ sposta $\mu$, e $I_{A_4}(\mu) = V_4$. Per la @prop:mck-normal-criterion, $\operatorname{Ind}\mu$ è irriducibile, e il suo grado è $[A_4 : V_4] = 3$.
:::

::: solution exr:mck-gl2-order
La prima colonna è uno degli $8$ vettori non nulli, e la seconda colonna è uno dei $9 - 3 = 6$ vettori fuori dalla retta della prima. Quindi $|G| = 48$. Inoltre $|B| = q(q - 1)^2 = 12$, e ci sono $q + 1 = 4 = 48/12$ rette. Per il @thm:mck-gl2-degrees ci sono $2$ caratteri di grado $1$, $2$ di grado $3$, $1$ di grado $4$ e $3$ di grado $2$. Come verifica, $2 + 18 + 16 + 12 = 48$.
:::

::: solution exr:mck-s4-s3
L'applicazione $gS_3 \mapsto g(4)$ identifica $S_4/S_3$ con $\{1, 2, 3, 4\}$, quindi le classi laterali doppie corrispondono alle orbite $\{4\}$ e $\{1, 2, 3\}$ di $S_3$. Sono $S_3$, con $6$ elementi, e $S_3(3\ 4)S_3$, con $6 \cdot 6/2 = 18$ elementi, poiché $S_3 \cap (3\ 4)S_3(3\ 4) = \{1, (1\ 2)\}$. La formula dà
$$ \operatorname{Res}_{S_3}\operatorname{Ind}_{S_3}^{S_4}1 = 1 + \operatorname{Ind}_{\{1, (1\ 2)\}}^{S_3}1 = 2 \cdot 1 + \chi, $$
con i valori $4, 2, 1$ in $1$, $(1\ 2)$ e $(1\ 2\ 3)$. Questi sono i numeri di punti fissi di questi elementi su $\{1, 2, 3, 4\}$.
:::

::: solution exr:mck-size-fibers
L'applicazione è suriettiva. Sia $h'gk' = hgk$. Allora $h^{-1}h' = g(kk'^{-1})g^{-1}$, quindi $x = h^{-1}h'$ appartiene a $H \cap gKg^{-1}$. Viceversa, ogni $x \in H \cap gKg^{-1}$ dà la coppia $(hx, g^{-1}x^{-1}gk)$, che viene mandata in $hxg \cdot g^{-1}x^{-1}gk = hgk$. Queste due regole sono inverse l'una dell'altra. Quindi ogni fibra ha $|H \cap gKg^{-1}|$ elementi, e $|H|\,|K| = |HgK| \cdot |H \cap gKg^{-1}|$.
:::

::: solution exr:mck-normal-norm
Per la reciprocità e la domanda 2 della Sezione 6.2,
$$ \langle \operatorname{Ind}\psi, \operatorname{Ind}\psi \rangle_G = \langle \operatorname{Res}_H\operatorname{Ind}\psi, \psi \rangle_H = \sum_{sH \in G/H}\langle {}^s\psi, \psi \rangle_H. $$
Se $\psi$ è irriducibile, anche ogni ${}^s\psi$ lo è, e il termine vale $1$ quando ${}^s\psi = \psi$ e $0$ altrimenti (@thm:chor-orthogonality). Le classi laterali con ${}^s\psi = \psi$ sono le classi laterali di $H$ in $I_G(\psi)$. Quindi la norma è $[I_G(\psi) : H]$, ed essa vale $1$ esattamente quando $I_G(\psi) = H$. Se $\psi$ è riducibile, il termine per $sH = H$ è $\langle \psi, \psi \rangle \ge 2$, e gli altri termini sono almeno $0$ (@cor:chor-multiplicity). Quindi $\operatorname{Ind}\psi$ è riducibile. Con il @thm:chor-irreducibility, ciò dimostra la @prop:mck-normal-criterion.
:::

::: solution exr:mck-rank-pairs
Il rango è $\langle \pi, \pi \rangle$ per $\pi = \operatorname{Ind}_H^G 1$ (@prop:indr-rank). Per il @cor:mck-intertwining con $K = H$ e $\psi = \varphi = 1$, ogni termine è $\langle 1, 1 \rangle = 1$, quindi il rango è $|H \backslash G / H|$. Per $S_n$ sulle coppie, sia $H = S_2 \times S_{n-2}$ lo stabilizzatore della coppia $\{1, 2\}$. Le classi laterali doppie corrispondono alle orbite di $H$ sulle coppie. Una coppia incontra $\{1, 2\}$ in $2$, $1$ o $0$ punti, e $H$ è transitivo sulle coppie di ciascun tipo. Per $n \ge 4$ tutti e tre i tipi si realizzano, quindi il rango è $3$.
:::

::: solution exr:mck-affine-seven
Il gruppo ha ordine $42$. Per la domanda 3 della Sezione 6.5, le classi sono $\{1\}$, le $6$ traslazioni diverse da $1$, e per ogni $a \in \{3, 2, 6, 4, 5\}$ le $7$ applicazioni $x \mapsto ax + b$. Le dimensioni sono $1, 6, 7, 7, 7, 7, 7$. L'elemento $3$ genera $(\mathbb{Z}/7)^{\times}$, con $3^k = 3, 2, 6, 4, 5$ per $k = 1, \dots, 5$. Sia $\omega = e^{2\pi i/6}$. Per la @prop:mck-affine-group la tabella è

| | $1$ | $x + b$ | $3x + b$ | $2x + b$ | $6x + b$ | $4x + b$ | $5x + b$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $\chi_j$ | $1$ | $1$ | $\omega^j$ | $\omega^{2j}$ | $\omega^{3j}$ | $\omega^{4j}$ | $\omega^{5j}$ |
| $\psi_6$ | $6$ | $-1$ | $0$ | $0$ | $0$ | $0$ | $0$ |

per $j = 0, \dots, 5$. Per $j \ne j'$, $42\langle \chi_j, \chi_{j'} \rangle = 1 + 6 + 7\sum_{k=1}^{5}\omega^{(j - j')k} = 7 - 7 = 0$. Inoltre $42\langle \chi_j, \psi_6 \rangle = 6 - 6 = 0$, $42\langle \psi_6, \psi_6 \rangle = 36 + 6 = 42$, e $42\langle \chi_j, \chi_j \rangle = 7 + 35 = 42$.
:::

::: solution exr:mck-steinberg-norm
Sommiamo $|\mathrm{St}|^2$ per le dimensioni delle classi sulle quattro famiglie della tabella nella Sezione 6.6:
$$ |G|\,\langle \mathrm{St}, \mathrm{St} \rangle = (q - 1)q^2 + \frac{(q - 1)(q - 2)}{2}q(q + 1) + \frac{q(q - 1)}{2}q(q - 1). $$
Ciò è $\frac{q(q - 1)}{2}\bigl(2q + (q^2 - q - 2) + (q^2 - q)\bigr) = q(q - 1)(q^2 - 1) = |G|$. La famiglia con un blocco dà $0$.
:::

::: solution exr:mck-index-two-induction
Sia $s \notin N$. Poiché ${}^s\psi = \psi$, la norma di $\operatorname{Ind}\psi$ è $[I_G(\psi) : N] = 2$ per l'@exr:mck-normal-norm. Quindi $\operatorname{Ind}\psi = \chi_1 + \chi_2$ con $\chi_1, \chi_2$ irriducibili distinti. Per la @prop:indr-push-pull, $\varepsilon \cdot \operatorname{Ind}\psi = \operatorname{Ind}(\psi \cdot \operatorname{Res}\varepsilon) = \operatorname{Ind}\psi$, quindi moltiplicare per $\varepsilon$ permuta $\{\chi_1, \chi_2\}$. Ora $\operatorname{Res}_N\operatorname{Ind}\psi = 2\psi$ per il @thm:mck-formula, e $\langle \operatorname{Res}\chi_i, \psi \rangle = \langle \chi_i, \operatorname{Ind}\psi \rangle = 1$. Quindi $\operatorname{Res}\chi_1 = \operatorname{Res}\chi_2 = \psi$. Poiché $\operatorname{Res}\chi_1$ è irriducibile, $\chi_1\varepsilon \ne \chi_1$ per il @cor:mck-index-two. Quindi $\chi_1\varepsilon = \chi_2$.
:::

::: solution exr:mck-compute
Il test `TestGL2` in `examples/A8/mackey/mackey_test.go` chiama `Principal` per $p = 3, 5, 7$ e ordina i gradi da `Degrees`. Troviamo $8$, $24$ e $48$ caratteri. Per $q = 3$ i gradi sono $1, 1, 2, 2, 2, 3, 3, 4$. Per $q = 5$ sono $1$ quattro volte, $4$ dieci volte, $5$ quattro volte e $6$ sei volte, e $4 + 160 + 100 + 216 = 480$. Per $q = 7$ sono $1$ sei volte, $6$ ventuno volte, $7$ sei volte e $8$ quindici volte, e $6 + 756 + 294 + 960 = 2016$. I numeri di cuspidali sono $3$, $10$ e $21$, che è $q(q - 1)/2$. `Principal` verifica internamente che i caratteri conservati siano ortonormali, e che il quadrato del grado cuspidale, moltiplicato per il numero dei cuspidali, dia il resto.
:::

::: solution exr:mck-lean-double-coset
```lean
import Mathlib.GroupTheory.DoubleCoset

example {G : Type*} [Group G] (H K : Subgroup G) (a : G) :
    a ∈ DoubleCoset.doubleCoset a (H : Set G) K := by
  exact DoubleCoset.mem_doubleCoset_self H K a
```
Il lemma scrive $a = 1 \cdot a \cdot 1$ con $1 \in H$ e $1 \in K$. Il lemma `DoubleCoset.doubleCoset_eq_of_mem` afferma che $HbK = HaK$ per $b \in HaK$, quindi due classi laterali doppie sono uguali o disgiunte.
:::

::: solution exr:mck-intertwining-direct
Per la @def:indr-induced-character,
$$ \langle \operatorname{Ind}\psi, \operatorname{Ind}\varphi \rangle = \frac{1}{|G|\,|H|\,|K|}\sum_{g, x, y \in G}\psi^{\circ}(x^{-1}gx)\overline{\varphi^{\circ}(y^{-1}gy)}. $$
Poniamo $g = xhx^{-1}$ e $z = y^{-1}x$. Per ogni $z$ ci sono $|G|$ coppie $(x, y)$, quindi la somma è $\frac{1}{|H|\,|K|}\sum_{z \in G}f(z)$, dove $f(z) = \sum_{h \in H}\psi(h)\overline{\varphi^{\circ}(zhz^{-1})}$. Poiché $\psi$ e $\varphi$ sono funzioni di classe, $f(kzh') = f(z)$ per $k \in K$ e $h' \in H$. Quindi $f$ è costante su ogni $KsH$, che ha $|K|\,|H|/|K_s|$ elementi per la @prop:mck-double-coset-size. Inoltre $shs^{-1} \in K$ esattamente quando $shs^{-1} \in K_s$, quindi $f(s) = |K_s|\,\langle {}^s\psi, \varphi \rangle_{K_s}$. Sommando si ottiene il @cor:mck-intertwining.

Per la formula, sia $\varphi \in \operatorname{Irr}(K)$. Per la reciprocità, il prodotto scalare di $\operatorname{Res}_K\operatorname{Ind}\psi$ con $\varphi$ è il primo membro, e quello di $\sum_s\operatorname{Ind}_{K_s}^K\operatorname{Res}{}^s\psi$ con $\varphi$ è il secondo membro. Due funzioni di classe su $K$ con gli stessi prodotti scalari con tutti i caratteri di $\operatorname{Irr}(K)$ sono uguali (@thm:chor-basis).
:::

::: solution exr:mck-clifford-module
Per $n \in N$ e $w \in W$, $n(gw) = g(g^{-1}ng)w \in gW$, poiché $g^{-1}ng \in N$. Quindi $gW$ è stabile rispetto a $N$. L'applicazione $w \mapsto gw$ è lineare e biiettiva da ${}^gW$ a $gW$, e trasporta l'azione ${}^g\sigma(n)w = (g^{-1}ng)w$ nell'azione di $n$ su $gW$. Quindi $gW \cong {}^gW$, e $gW$ è irriducibile. La somma $\sum_g gW$ è non nulla e stabile rispetto a $G$, quindi è $V$. Per il teorema di Maschke (@thm:msk-maschke) per $N$, una somma di sottospazi $N$-irriducibili è una somma diretta di alcuni di essi, quindi $\operatorname{Res}_N V = \bigoplus_{g \in R}gW$ per un insieme $R$.

Per $\theta \in \operatorname{Irr}(N)$, sia $V_\theta$ la somma dei sottospazi $N$-irriducibili con carattere $\theta$. Per il primo passo, $g$ manda $V_\theta$ su $V_{{}^g\theta}$. Ogni addendo $gW$ ha carattere ${}^g\theta_W$, dove $\theta_W$ è il carattere di $W$. Quindi le parti non nulle sono le $V_{{}^g\theta_W}$, e $G$ le permuta transitivamente. Lo stabilizzatore di $V_{\theta_W}$ è $I_G(\theta_W)$. Ciò è il @thm:mck-clifford per i moduli.
:::

::: solution exr:mck-little-group-count
Il punto 1 si dimostra come nel testo. Ogni elemento di $A$ fissa ogni carattere in $\hat A$, quindi $G_i$ è lo stabilizzatore di $\lambda_i$ in $G$. Applichiamo il @thm:mck-formula a $\operatorname{Res}_A\operatorname{Ind}_{G_i}^G$. Poiché $A$ è normale e $A \subseteq G_i$, $AsG_i = sG_i$ e $A_s = A$. Quindi $\operatorname{Res}_A\theta_{i, \rho} = \rho(1)\sum_{sG_i}{}^s\lambda_i$, che è $\rho(1)$ volte la somma sull'orbita di $\lambda_i$. Ogni componente irriducibile di $\theta_{i, \rho}$ ha la sua restrizione ad $A$ dentro questa orbita. Quindi per $i \ne j$, $\theta_{i, \rho}$ e $\theta_{j, \rho'}$ non hanno componenti irriducibili comuni, e $\langle \theta_{i, \rho}, \theta_{j, \rho'} \rangle = 0$.

Ora sia $i = j$, e scriviamo $\eta = \tilde\lambda_i\tilde\rho$ e $\eta' = \tilde\lambda_i\tilde\rho'$. Per la reciprocità $\langle \theta_{i, \rho}, \theta_{i, \rho'} \rangle = \langle \operatorname{Res}_{G_i}\operatorname{Ind}\eta, \eta' \rangle$. Per il @thm:mck-formula con $H = K = G_i$, il termine per $s = 1$ è $\eta$. Per $s \notin G_i$, $A \subseteq K_s$, e lo stesso ragionamento mostra che la restrizione del termine ad $A$ è una somma di caratteri ${}^{xs}\lambda_i$ con $xs \notin G_i$, quindi non è $\lambda_i$. Ma $\operatorname{Res}_A\eta' = \rho'(1)\lambda_i$. Quindi questi termini sono ortogonali a $\eta'$, e
$$ \langle \theta_{i, \rho}, \theta_{i, \rho'} \rangle = \langle \eta, \eta' \rangle_{G_i} = \langle \tilde\rho, \tilde\rho' \rangle_{G_i} = \langle \rho, \rho' \rangle_{H_i}, $$
poiché $|\tilde\lambda_i| = 1$ e $\tilde\rho\overline{\tilde\rho'}$ è costante sulle classi laterali di $A$. Quindi i $\theta_{i, \rho}$ sono ortonormali: sono irriducibili e distinti, di gradi $[G : G_i]\rho(1) = [H : H_i]\rho(1)$. Il conteggio dopo la dimostrazione dà $\sum\theta_{i, \rho}(1)^2 = |G|$. Per il @cor:chor-sum-squares, nessun carattere irriducibile di $G$ manca.
:::

::: solution exr:mck-borel
Scriviamo $u(b) = \begin{pmatrix} 1 & b \\ 0 & 1 \end{pmatrix}$ e $t = \operatorname{diag}(a, d)$. Allora $tu(b)t^{-1} = u(ab/d)$. Con $\tau_c(u(b)) = \tau(cb)$ come nella dimostrazione della @prop:mck-affine-group, ${}^t\tau_c = \tau_{cd/a}$. Quindi $T$ ha due orbite su $\hat U$. L'orbita $\{\tau_0\}$ ha piccolo gruppo $T$ e dà $(q - 1)^2$ caratteri lineari di $B$, tutti uguali a $1$ su $U$. L'orbita dei $q - 1$ caratteri $\tau_c$ con $c \ne 0$ ha piccolo gruppo $Z = \{aI\}$, di ordine $q - 1$, e dà $q - 1$ caratteri di grado $[T : Z] = q - 1$. Come verifica, $(q - 1)^2 + (q - 1)(q - 1)^2 = |B|$.

Sia $\chi$ cuspidale. Una componente lineare di $\operatorname{Res}_B\chi$ è $1$ su $U$, quindi dà un vettore fisso rispetto a $U$. Ciò è falso, quindi ogni componente irriducibile ha grado $q - 1$. Poiché $\chi(1) = q - 1$, $\operatorname{Res}_B\chi$ è un singolo carattere irriducibile.
:::

::: solution exr:mck-cuspidal-values
Usiamo la tabella delle classi della Sezione 6.6. Ogni classe ellittica è l'insieme dei coniugati di un elemento $\zeta \in E^{\times} \setminus F^{\times}$, e incontra $E^{\times}$ in $\{\zeta, \zeta^q\}$. Quindi una somma sulle classi ellittiche di una funzione di $\{\zeta, \zeta^q\}$ è la metà della somma su $E^{\times} \setminus F^{\times}$. Per $a \in F$, $a^q = a$, quindi $\varphi^q = \varphi$ su $F^{\times}$.

Norma. Poniamo $\mu = \varphi\,\overline{\varphi^q}$, un carattere lineare di $E^{\times}$ diverso da $1$, con $\mu = 1$ su $F^{\times}$. Allora $|\varphi(\zeta) + \varphi(\zeta^q)|^2 = 2 + 2\operatorname{Re}\mu(\zeta)$, e $\sum_{E^{\times} \setminus F^{\times}}\mu = 0 - (q - 1)$. Quindi la somma ellittica è $\frac{1}{2}\bigl(2(q^2 - q) - 2(q - 1)\bigr) = (q - 1)^2$, e
$$ |G|\,\langle \chi_{\varphi}, \chi_{\varphi} \rangle = (q - 1)(q - 1)^2 + (q - 1)(q^2 - 1) + q(q - 1)(q - 1)^2 = q(q - 1)^2(q + 1). $$

L'elenco 1-3. Per il punto 4 del @thm:mck-principal-series, $W(\alpha, \beta)$ è $(q + 1)\alpha\beta(a)$ in $aI$, $\alpha\beta(a)$ in $J(a)$ e $0$ nelle classi ellittiche, e $\chi_{\varphi}$ è $0$ nelle classi spezzate. Con $s = \sum_{a \in F^{\times}}\varphi(a)\overline{\alpha\beta(a)}$, il prodotto scalare moltiplicato per $|G|$ è $(q - 1)(q + 1)s - (q^2 - 1)s = 0$. Per $\alpha(\det)$, poniamo $s' = \sum_a\varphi(a)\overline{\alpha(a^2)}$. Le classi scalari e quelle con un blocco danno $(q - 1)s' - (q^2 - 1)s'$. La norma $N(\zeta) = \zeta^{q+1}$ soddisfa $\det\zeta = N(\zeta)$, e $\varphi \ne \alpha \circ N$ poiché $\alpha \circ N$ è invariante per $\zeta \mapsto \zeta^q$. Quindi $\sum_{E^{\times}}\varphi\,\overline{\alpha \circ N} = 0$, e le classi ellittiche danno $-q(q - 1)(0 - s') = q(q - 1)s'$. Il totale è $0$. Poiché $\alpha(\det)\mathrm{St} = W(\alpha, \alpha) - \alpha(\det)$, anch'esso è ortogonale.

Due caratteri. Sia $\varphi' \notin \{\varphi, \varphi^q\}$ e $s = \sum_{F^{\times}}\varphi\overline{\varphi'}$. Allora anche $\varphi'^q \notin \{\varphi, \varphi^q\}$, poiché $x^{q^2} = x$ su $E$. Quindi i quattro prodotti $\varphi\overline{\varphi'}$, $\varphi\overline{\varphi'^q}$, $\varphi^q\overline{\varphi'}$, $\varphi^q\overline{\varphi'^q}$ hanno somma $0$ su $E^{\times}$, e ciascuno ha somma $s$ su $F^{\times}$. Il totale è $(q - 1)^2s + (q^2 - 1)s + q(q - 1)\frac{1}{2}(-4s) = (q - 1)s\bigl((q - 1) + (q + 1) - 2q\bigr) = 0$.

La dimostrazione mostra che $\chi_{\varphi}$ è una combinazione intera di caratteri. Con norma $1$ e $\chi_{\varphi}(1) = q - 1 > 0$, esso è irriducibile per la @prop:chor-virtual-irreducible, ed è cuspidale poiché non compare nell'elenco.
:::

::: solution exr:mck-tensor
Per la @prop:indr-push-pull con $K \le G$, $\operatorname{Ind}_K\varphi \cdot \operatorname{Ind}_H\psi = \operatorname{Ind}_K(\varphi \cdot \operatorname{Res}_K\operatorname{Ind}_H\psi)$. Sviluppiamo $\operatorname{Res}_K\operatorname{Ind}_H\psi$ con il @thm:mck-formula. Per la @prop:indr-push-pull con $K_s \le K$, $\varphi \cdot \operatorname{Ind}_{K_s}^K\operatorname{Res}{}^s\psi = \operatorname{Ind}_{K_s}^K(\operatorname{Res}_{K_s}\varphi \cdot \operatorname{Res}{}^s\psi)$. Quindi la @prop:indr-transitivity dà il teorema.

Per $\psi = \varphi = 1$, il primo membro è $\pi_{G/H}\pi_{G/K}$, il carattere di permutazione di $G$ su $G/H \times G/K$, poiché $g$ fissa una coppia esattamente quando fissa entrambe le componenti. Ogni orbita di $G$ sulle coppie contiene una coppia $(sH, K)$, e due coppie $(sH, K)$ e $(s'H, K)$ giacciono nella stessa orbita esattamente quando $KsH = Ks'H$. Lo stabilizzatore di $(sH, K)$ è $K \cap sHs^{-1} = K_s$. Quindi il teorema scompone l'azione nelle sue orbite, ciascuna isomorfa a $G/K_s$, con il carattere di permutazione $\operatorname{Ind}_{K_s}^G 1$.
:::
