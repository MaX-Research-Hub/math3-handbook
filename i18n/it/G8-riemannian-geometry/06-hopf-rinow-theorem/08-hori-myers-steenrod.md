---
title: Le applicazioni che conservano le distanze
source: content/G8-riemannian-geometry/06-hopf-rinow-theorem/08-hori-myers-steenrod.md
source_hash: "4b8fac1d"
translator: agent
reviewed_by: ""
---

Un'isometria di varietà riemanniane conserva le lunghezze delle curve e le distanze. Ora consideriamo un'applicazione che conserva tutte le distanze, senza supporre che abbia una derivata. È un'isometria? Confrontiamo prima le distanze vicino a $p$ con le distanze nello spazio tangente.

::: lemma lem:hori-two-vectors (Due geodetiche brevi)
Sia $M$ connessa, $p \in M$ e $v, w \in T_pM$. Allora
$$ \lim_{t \to 0, \, t > 0} \frac{d(\exp_p(tv), \exp_p(tw))}{t} = |v - w| . $$ {#eq:hori-two-vectors}
:::

::: proof
Usa le coordinate normali $x$ in $p$, con $g_{ij}(0) = \delta_{ij}$ (@prop:rgeo-normal-coordinates). Sia $0 < \eta < 1$. Esiste un $\rho > 0$ tale che sulla palla normale $B_\rho(p)$ la norma di un vettore tangente è compresa tra $1 - \eta$ e $1 + \eta$ volte la sua norma euclidea nelle coordinate. Sia $R > \max(|v|, |w|)$ e $3Rt < \rho$. Nelle coordinate i punti sono $tv$ e $tw$. Il segmento che li unisce sta in $B_\rho(p)$, quindi $d \le (1 + \eta) t|v - w|$. Una curva che li unisce ed esce da $B_{3Rt}(p)$ ha lunghezza almeno $4Rt$, mentre passando per $p$ si ha $d \le 2Rt$. Quindi per calcolare $d$ contano solo le curve in $B_\rho(p)$, e la loro lunghezza è almeno $(1 - \eta)t|v - w|$. Poiché $\eta$ può essere scelto piccolo a piacere, segue il limite.
:::

::: theorem thm:hori-myers-steenrod (Myers-Steenrod)
Siano $M$ e $N$ varietà riemanniane connesse. Sia $\varphi \colon M \to N$ un'applicazione da $M$ su $N$ tale che
$$ d_N(\varphi(x), \varphi(y)) = d_M(x, y) \qquad \text{per ogni } x, y \in M . $$ {#eq:hori-keeps}
Allora $\varphi$ è un diffeomorfismo liscio e un'isometria di varietà riemanniane.
:::

Questo è il **teorema di Myers-Steenrod**.

::: proof
Per l'@eq:hori-keeps, $\varphi$ è continua e iniettiva. Essendo suriettiva, ha inversa, e anche $\varphi^{-1}$ conserva le distanze.

*Geodetiche.* Fissa $p \in M$ e poni $p' = \varphi(p)$. Scegli $\varepsilon > 0$ tale che $\exp_p$ e $\exp_{p'}$ siano diffeomorfismi dalle palle di raggio $\varepsilon$ alle palle normali. Sia $v \in T_pM$ con $|v| < \varepsilon$ e sia $c(t) = \exp_p(tv)$ per $0 \le t \le 1$. Per il @cor:rgeo-shortest-is-geodesic, $d(c(s), c(t)) = |s - t||v|$ per $s$, $t$ vicini. Quindi anche $\varphi \circ c$ ha la stessa proprietà e, per il @lem:hori-metric-geodesic, è una geodetica di $N$ di velocità $|v|$. Sia $A(v) \in T_{p'}N$ la sua velocità in $0$. Allora $|A(v)| = |v|$ e
$$ \varphi(\exp_p v) = \exp_{p'}(A(v)) \qquad (|v| < \varepsilon) . $$ {#eq:hori-conjugate}
La curva corrispondente a $sv$ con $0 \le s \le 1$ è $t \mapsto c(st)$, quindi $A(sv) = sA(v)$. Esiste quindi un unico prolungamento di $A$ a tutto $T_pM$ con $A(sv) = sA(v)$ per ogni $s \ge 0$. Vale ancora $|A(v)| = |v|$.

*Prodotti scalari.* Siano $v, w \in T_pM$. Per l'@eq:hori-conjugate e l'@eq:hori-keeps, i punti $\exp_p(tv)$ e $\exp_p(tw)$ distano quanto $\exp_{p'}(tA(v))$ e $\exp_{p'}(tA(w))$, per $t > 0$ piccolo. Dividi per $t$ e fai tendere $t \to 0$. Il @lem:hori-two-vectors dà $|v - w| = |A(v) - A(w)|$. Poiché $A$ conserva le norme, da $|v - w|^2 = |v|^2 - 2\langle v, w\rangle + |w|^2$ segue $\langle A(v), A(w) \rangle = \langle v, w \rangle$.

*$A$ è lineare.* Siano $a, b \in \mathbb{R}$ e $u = av + bw$. Il numero $|A(u) - aA(v) - bA(w)|^2$ è una combinazione di prodotti scalari di $A(u)$, $A(v)$, $A(w)$. Coincidono con i prodotti scalari di $u$, $v$, $w$, quindi il numero vale $|u - av - bw|^2 = 0$. Quindi $A$ è lineare e iniettiva. Quindi $\dim M \le \dim N$. Lo stesso ragionamento applicato a $\varphi^{-1}$ dà $\dim N \le \dim M$, quindi $A$ è un isomorfismo.

*$\varphi$ è liscia.* Per l'@eq:hori-conjugate, $\varphi = \exp_{p'} \circ A \circ \exp_p^{-1}$ sulla palla $B_\varepsilon(p)$. È una composizione di applicazioni lisce. La sua derivata in $p$ è $A$, che conserva i prodotti scalari. Poiché $p$ è un punto qualsiasi, $\varphi$ è un'isometria locale. Essendo biiettiva, è un diffeomorfismo.
:::

Nella dimostrazione si usa due volte che $\varphi$ è suriettiva: per l'uguaglianza delle dimensioni e alla fine per l'inversa. Senza questa ipotesi l'applicazione $x \mapsto (x, 0)$ da $\mathbb{R}$ a $\mathbb{R}^2$ conserva le distanze ma non è un'isometria.

::: pitfall pit:hori-two-isometries (Due significati di «isometrico»)
Un'applicazione liscia $F$ con $|dF v| = |v|$ conserva le lunghezze delle curve. Non è detto che conservi le distanze. Per esempio, due punti antipodali della circonferenza unitaria distano $\pi$ sulla circonferenza e $2$ nel piano.
:::

## Il gruppo delle isometrie

Le isometrie di $M$ con la composizione formano un gruppo, il **gruppo delle isometrie di una varietà riemanniana**. Lo indichiamo con $\operatorname{Iso}(M)$ e usiamo la topologia compatta-aperta. Per $M$ compatta coincide con la topologia della distanza $D(\varphi, \psi) = \max_x d(\varphi(x), \psi(x))$.

Enunciamo senza dimostrazione che per ogni $M$ connessa il gruppo $\operatorname{Iso}(M)$ è un gruppo di Lie che agisce in modo liscio su $M$ [@myerssteenrod1939]; vedi anche [@kobayashinomizu1963]. Un'isometria è determinata dall'immagine di un punto e di una base ortonormale (@thm:rgeo-isometry-rigidity). Quindi la dimensione di $\operatorname{Iso}(M)$ è al più $n + \frac{1}{2} n(n - 1) = \frac{1}{2} n(n + 1)$, con $n = \dim M$. Gli spazi $\mathbb{R}^n$, $S^n$ e $\mathbb{H}^n$ raggiungono questo valore.

::: proposition prop:hori-isometry-compact (Gruppi di isometrie compatti)
Se $M$ è compatta e connessa, allora $\operatorname{Iso}(M)$ è un gruppo topologico compatto.
:::

::: proof
Le isometrie conservano $d$, quindi $D(\alpha\varphi\beta, \alpha\psi\beta) = D(\varphi, \psi)$ per $\alpha, \beta \in \operatorname{Iso}(M)$. Quindi $D(\varphi\psi, \varphi_0\psi_0) \le D(\varphi, \varphi_0) + D(\psi, \psi_0)$ e $D(\varphi^{-1}, \psi^{-1}) = D(\psi, \varphi)$. Quindi prodotti e inversi sono continui.

Sia $(\varphi_k)$ una successione in $\operatorname{Iso}(M)$ e siano $\iota \colon M \to \mathbb{R}^N$ e $\Lambda$ come nella dimostrazione del @thm:hori-closed-geodesic. Le applicazioni $\iota \circ \varphi_k$ sono limitate e $|\iota(\varphi_k(x)) - \iota(\varphi_k(y))| \le \Lambda \, d(x, y)$. Quindi, per il @thm:fsp-ascoli, una successione estratta converge uniformemente. Come in quella dimostrazione esiste un'applicazione $\varphi \colon M \to M$ tale che $D(\varphi_k, \varphi) \to 0$ lungo la successione estratta. Al limite si ha $d(\varphi(x), \varphi(y)) = d(x, y)$.

L'applicazione $\varphi$ è suriettiva. Sia $y \in M$ e $y = \varphi_k(x_k)$. Allora $d(y, \varphi(x_k)) \le D(\varphi_k, \varphi) \to 0$. L'insieme $\varphi(M)$ è compatto, quindi $y \in \varphi(M)$. Per il @thm:hori-myers-steenrod, $\varphi$ è un'isometria. Quindi ogni successione in $\operatorname{Iso}(M)$ ha una successione estratta che converge a un elemento di $\operatorname{Iso}(M)$, e questo spazio metrico è compatto.
:::

Per esempio, $\operatorname{Iso}(S^n) = O(n + 1)$. Il gruppo di $\mathbb{R}^n$ contiene le traslazioni e non è compatto.

::: check chk:hori-myers-steenrod
1. Sia $\varphi \colon \mathbb{R}^n \to \mathbb{R}^n$ un'applicazione che conserva le distanze euclidee ed è suriettiva. Che cosa afferma il teorema e quale formula si ottiene per $\varphi$?
2. Sia $M$ compatta e sia $\varphi \colon M \to M$ un'applicazione che conserva le distanze. Dimostra che $\varphi$ è suriettiva.
3. Quale passaggio della dimostrazione della compattezza non funziona per $M = \mathbb{R}^n$?
:::
