---
title: Soluzioni
source: content/A8-representations-of-finite-groups/10-frobenius-schur/solutions.md
source_hash: "ed3095ce"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:fsi-opening
1. Il carattere segno dà matrici $1 \times 1$ uguali a $\pm 1$, che sono reali. Quindi ha tipo reale.
2. Gli elementi di $D_4$ sono $r^k$ e $r^k s$ con $0 \le k \le 3$. Poiché $sr^ks = r^{-k}$, ogni $(r^k s)^2 = r^k r^{-k} = 1$, e $(r^2)^2 = 1$. Quindi solo $r$ e $r^3$ hanno ordine $4$.
3. Per la @prop:chor-constructions, $\overline{\chi}$ è il carattere di $V^*$. Poiché $\langle \overline{\chi}, \overline{\chi} \rangle = \langle \chi, \chi \rangle = 1$, è irriducibile per il @thm:chor-irreducibility. Poiché $\chi$ non è a valori reali, $\overline{\chi} \ne \chi$.
:::

::: answer chk:fsi-forms
1. Le matrici $\rho(r)$ e $\rho(s)$ sono ortogonali, quindi $\rho(g)^{\mathsf T} I \rho(g) = I$ per $g = r, s$. Gli elementi $g$ con $\rho(g)^{\mathsf T}\rho(g) = I$ formano un sottogruppo, e $r$ e $s$ generano $D_4$. Quindi $I$ è invariante.
2. Qui $g$ agisce come il numero $\chi(g)$. È una radice dell'unità reale, quindi $\chi(g) = \pm 1$ e $B(gu, gv) = \chi(g)^2 uv = uv$.
3. Per la @prop:fsi-self-dual, una forma invariante non nulla rende $\chi$ a valori reali. Un carattere di tipo complesso non è a valori reali.
:::

::: answer chk:fsi-indicator
1. Qui $\nu(1) = \frac{1}{|G|}\sum_g 1 = 1$.
2. Scriviamo $\chi = \sum_s m_s\chi_s$ con $\chi_s$ irriducibili. L'indicatore è lineare in $\chi$, quindi $\nu(\chi) = \sum_s m_s\nu(\chi_s)$ è un numero intero per il @thm:fsi-indicator. Dunque $\nu(\overline{\chi}) = \overline{\nu(\chi)} = \nu(\chi)$.
3. La somma è $|G|\nu(\chi)$, e $\nu(\chi) \in \{1, 0, -1\}$ per il @thm:fsi-indicator.
:::

::: answer chk:fsi-square-roots
1. Tutti e tre i caratteri di $S_3$ hanno $\nu = 1$, quindi $r(1) = 1 + 1 + 2 = 4$. Senza $1$ restano $3$ elementi di ordine $2$, le tre trasposizioni.
2. Sia $C_4 = \langle g \rangle$. I quadrati di $1, g, g^2, g^3$ sono $1, g^2, 1, g^2$, quindi $r = 2, 0, 2, 0$. I caratteri $\chi_k(g) = i^k$ hanno $\nu = 1, 0, 1, 0$ per $k = 0, 1, 2, 3$, poiché $\chi_0$ e $\chi_2$ hanno valori reali mentre $\chi_1$ e $\chi_3$ no. Allora $\chi_0 + \chi_2$ assume i valori $2, 0, 2, 0$, come afferma il teorema.
3. Ogni $x \in G$ è radice quadrata di esattamente un elemento, $x^2$. Quindi $\sum_g r(g)$ conta ogni $x$ una volta.
:::

::: answer chk:fsi-real-classes
1. Le classi di $D_4$ sono $\{1\}$, $\{r^2\}$, $\{r, r^3\}$, $\{s, r^2 s\}$ e $\{rs, r^3 s\}$. Poiché $r^{-1} = r^3$ e gli altri elementi hanno ordine al più $2$, ogni classe contiene gli inversi dei suoi elementi. Le classi di $Q_8$ sono $\{1\}$, $\{-1\}$, $\{\pm i\}$, $\{\pm j\}$ e $\{\pm k\}$, e $i^{-1} = -i$, $j^{-1} = -j$, $k^{-1} = -k$.
2. Sia $C_6 = \langle g \rangle$. È abeliano, quindi la classe di $g^k$ è reale esattamente quando $g^{2k} = 1$, cioè per $k = 0$ e $k = 3$. Il carattere $\chi_m(g) = e^{2\pi i m/6}$ è a valori reali esattamente quando $e^{2\pi i m/6} = \pm 1$, cioè per $m = 0$ e $m = 3$. Ce ne sono due di ciascun tipo, come afferma la @prop:fsi-real-count.
3. L'ordine $15$ è dispari, quindi per il @cor:fsi-odd-order c'è un solo carattere, quello banale.
:::

::: answer chk:fsi-real-algebra
1. I caratteri $\chi_0$ e $\chi_2$ di $C_4$ hanno tipo reale, mentre $\chi_1$ e $\chi_3 = \overline{\chi_1}$ formano una coppia di tipo complesso. Quindi $\mathbb{R}[C_4] \cong \mathbb{R} \times \mathbb{R} \times \mathbb{C}$ e $1 + 1 + 2 = 4$.
2. Il fattore $M_{\chi_s(1)}(\mathbb{R})$ ha dimensione reale $\chi_s(1)^2$. Il fattore $M_{\psi_t(1)/2}(\mathbb{H})$ ha $4(\psi_t(1)/2)^2 = \psi_t(1)^2$. Il fattore $M_{\theta_u(1)}(\mathbb{C})$ ha $2\theta_u(1)^2 = \theta_u(1)^2 + \overline{\theta_u}(1)^2$. Quindi la somma è $\sum_\chi \chi(1)^2$ su tutti i caratteri irriducibili $\chi$, ed è uguale a $|G|$ per il @thm:msk-regular.
3. I quattro caratteri lineari hanno tipo reale, quindi $m_{\mathbb{R}} = 1$ per essi. Il carattere $\psi$ ha tipo quaternionico, quindi $m_{\mathbb{R}}(\psi) = 2$.
:::

## Esercizi

::: solution exr:fsi-cyclic-three
Sia $C_3 = \langle g \rangle$. I quadrati di $1, g, g^2$ sono $1, g^2, g$. Quindi
$$ \nu(\chi) = \tfrac{1}{3}\bigl(\chi(1) + \chi(g^2) + \chi(g)\bigr) . $$
Questo vale $1$ per il carattere banale. Per $\chi_1$ vale $\frac{1}{3}(1 + \omega^2 + \omega) = 0$, e per $\chi_2$ vale $\frac{1}{3}(1 + \omega^4 + \omega^2) = \frac{1}{3}(1 + \omega + \omega^2) = 0$. Quindi i tipi sono reale, complesso e complesso.
:::

::: solution exr:fsi-s4-involutions
Una permutazione con $\sigma^2 = 1$ è un prodotto di trasposizioni disgiunte. Ce n'è $1$ senza alcuna trasposizione, $\binom{4}{2} = 6$ con una e $3$ con due. Dunque ce ne sono $10$. Le partizioni di $4$ danno $f^{(4)} = 1$, $f^{(3, 1)} = 3$, $f^{(2, 2)} = 2$, $f^{(2, 1, 1)} = 3$ e $f^{(1^4)} = 1$, con somma $10$. I gradi di $S_4$ sono $1, 1, 2, 3, 3$ (@sec:ctab-small), con somma $10$. Questo è coerente con il @cor:fsi-symmetric-involutions e con il @thm:fsi-square-roots, poiché tutti e cinque i caratteri hanno $\nu = 1$.
:::

::: solution exr:fsi-s3-plane
Sia $\chi$ il carattere di grado $2$, con valori $2, 0, -1$ sulle classi di $1$, $(1\ 2)$ e $(1\ 2\ 3)$. Per la formula della @sec:fsi-indicator, $\nu(\chi) = \frac{1}{6}(4 \cdot 2 + 2 \cdot (-1)) = 1$, quindi $\chi$ ha tipo reale.

Per il secondo modo, facciamo agire $S_3$ sul triangolo con vertici $e^{2\pi i k/3}$ in $\mathbb{R}^2 = \mathbb{C}$. La rotazione $R$ della @sec:fsi-opening e la riflessione $\operatorname{diag}(1, -1)$ permutano i vertici, e generano un gruppo di $6$ matrici reali che agisce sui vertici come $S_3$. Le tracce sono $2$ in $1$, $0$ nelle tre riflessioni e $2\cos(2\pi/3) = -1$ nelle due rotazioni. Questo è $\chi$, quindi esiste una base con matrici reali.
:::

::: solution exr:fsi-a4-three
Sulle classi di $1$, $(1\ 2)(3\ 4)$, $(1\ 2\ 3)$ e $(1\ 3\ 2)$ il carattere è $\psi = 3, -1, 0, 0$. Per la formula della @sec:fsi-indicator, $\nu(\psi) = \frac{1}{12}(4 \cdot 3 + 4 \cdot 0 + 4 \cdot 0) = 1$.

Per il secondo modo, prendiamo il tetraedro regolare con vertici $v_1 = (1, 1, 1)$, $v_2 = (1, -1, -1)$, $v_3 = (-1, 1, -1)$ e $v_4 = (-1, -1, 1)$. La matrice $\operatorname{diag}(1, -1, -1)$ manda $v_1, v_2, v_3, v_4$ in $v_2, v_1, v_4, v_3$, quindi agisce come $(1\ 2)(3\ 4)$. La matrice $P$ con $P(x, y, z) = (z, x, y)$ fissa $v_1$ e manda $v_2, v_3, v_4$ in $v_3, v_4, v_2$, quindi agisce come $(2\ 3\ 4)$. Queste due permutazioni generano $A_4$. I vertici generano $\mathbb{R}^3$, quindi una matrice è determinata dalla sua azione su di essi. Così il gruppo di matrici generato da queste due matrici è isomorfo a $A_4$, e l'applicazione inversa è una rappresentazione di $A_4$ con matrici reali. Il suo carattere vale $3$ in $1$, $\operatorname{tr}\operatorname{diag}(1, -1, -1) = -1$ in $(1\ 2)(3\ 4)$ e $\operatorname{tr} P = 0$ nei $3$-cicli. Questo è $\psi$, quindi $\psi$ ha tipo reale.
:::

::: solution exr:fsi-self-dual-matrices
Poiché $\rho(g)^{\mathsf T}\rho(g^{-1})^{\mathsf T} = (\rho(g^{-1})\rho(g))^{\mathsf T} = I$, si ha $(\rho(g)^{\mathsf T})^{-1} = \rho^*(g)$. Quindi $\rho(g)^{\mathsf T}M\rho(g) = M$ vale esattamente quando $M\rho(g) = \rho^*(g)M$.

Nella base duale di $V^*$, l'elemento $g$ agisce tramite $(gf)(v) = f(g^{-1}v)$, con matrice $\rho(g^{-1})^{\mathsf T} = \rho^*(g)$. Quindi le matrici $M$ tali che $M\rho(g) = \rho^*(g)M$ per ogni $g$ sono quelle delle applicazioni equivarianti $V \to V^*$. Il carattere $\overline{\chi}$ di $V^*$ ha norma $1$, quindi $V^*$ è irriducibile (@thm:chor-irreducibility). Se $V$ ammette una forma invariante non nulla, allora la sua matrice è un'applicazione equivariante non nulla e per il lemma di Schur (@thm:ssm-schur) è invertibile, dunque $V \cong V^*$. Se $V \cong V^*$, allora una matrice equivariante invertibile $M$ è la matrice di una forma invariante non nulla.
:::

::: solution exr:fsi-form-matrices
Trasponiamo $\rho(g)^{\mathsf T}M\rho(g) = M$ e otteniamo $\rho(g)^{\mathsf T}M^{\mathsf T}\rho(g) = M^{\mathsf T}$. Come nell'@exr:fsi-self-dual-matrices, le due equazioni dicono $M\rho(g) = \rho^*(g)M$ e $M^{\mathsf T}\rho(g) = \rho^*(g)M^{\mathsf T}$. Dalla prima, $M^{-1}\rho^*(g) = \rho(g)M^{-1}$. Quindi
$$ M^{-1}M^{\mathsf T}\rho(g) = M^{-1}\rho^*(g)M^{\mathsf T} = \rho(g)M^{-1}M^{\mathsf T} . $$
Quindi $C = M^{-1}M^{\mathsf T}$ commuta con ogni $\rho(g)$, e $C = cI$ per la @prop:ssm-schur-closed. Allora $M^{\mathsf T} = cM$. Trasponiamo di nuovo: $M = cM^{\mathsf T} = c^2 M$. Poiché $M \ne 0$, $c = \pm 1$, quindi $M$ è simmetrica o alternante, come nella @prop:fsi-form-type.
:::

::: solution exr:fsi-odd-squares
Sia $|G| = m$, con $m$ dispari. Per $x \in G$ si ha $x^m = 1$, quindi $x = x^{m + 1} = (x^2)^{(m + 1)/2}$. Dunque $x$ è determinato da $x^2$ e l'applicazione $x \mapsto x^2$ è iniettiva. Poiché $G$ è finito, si tratta di una biiezione. Quindi
$$ \nu(\chi) = \frac{1}{|G|}\sum_{x \in G}\chi(x^2) = \frac{1}{|G|}\sum_{g \in G}\chi(g) = \langle \chi, 1 \rangle . $$
Per un carattere irriducibile $\chi \ne 1$ questo è $0$ per il @thm:chor-orthogonality, quindi $\chi$ ha tipo complesso per il @thm:fsi-indicator. In particolare non assume valori reali.
:::

::: solution exr:fsi-q8-alternating
Gli elementi $\pm 1$ hanno quadrato $1$, e i sei elementi $\pm i$, $\pm j$, $\pm k$ hanno quadrato $-1$. Con $\psi(1) = 2$ e $\psi(-1) = -2$,
$$ \nu(\psi) = \tfrac{1}{8}\bigl(2 \cdot 2 + 6 \cdot (-2)\bigr) = -1 . $$
Sia $M = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$. Per $g = i$, la matrice $\sigma(i)^{\mathsf T}M\sigma(i)$ ha righe $(-a, b)$ e $(c, -d)$. Quindi l'invarianza rispetto a $i$ dà $a = d = 0$. Per $g = j$, con $a = d = 0$, la matrice $\sigma(j)^{\mathsf T}M\sigma(j)$ ha righe $(0, -c)$ e $(-b, 0)$. Quindi l'invarianza rispetto a $j$ dà $c = -b$. Le forme fissate da $i$ e $j$ sono fissate dal gruppo che generano, che è $Q_8$. Quindi le forme invarianti sono i multipli $b\,\delta$ di $\delta$, la cui matrice ha righe $(0, 1)$ e $(-1, 0)$. Sono alternanti, come predice il @thm:fsi-indicator.
:::

::: solution exr:fsi-a5
Il quadrato di un elemento di $(1\ 2)(3\ 4)$ è $1$. Il quadrato di $(1\ 2\ 3)$ è $(1\ 3\ 2)$, che appartiene alla stessa classe. Il quadrato di $g = (1\ 2\ 3\ 4\ 5)$ è $(1\ 3\ 5\ 2\ 4)$, e il quadrato di $g^2$ è $g^4 = g^{-1}$, che è coniugato a $g$, poiché la colonna di $g$ nel @thm:ctab-a5 è reale (@sec:fsi-real-classes). Quindi l'elevamento al quadrato scambia le due classi di $5$-cicli. Con le dimensioni delle classi $1, 15, 20, 12, 12$,
$$ \nu(\chi) = \tfrac{1}{60}\bigl(16\chi(1) + 20\chi((1\ 2\ 3)) + 12\chi(g) + 12\chi(g^2)\bigr) . $$
Per le cinque righe si ottiene $\frac{1}{60}(16 + 20 + 24) = 1$, $\frac{1}{60}(48 + 0 + 12(\varphi + 1 - \varphi)) = 1$ due volte, $\frac{1}{60}(64 + 20 - 24) = 1$ e $\frac{1}{60}(80 - 20 + 0) = 1$. Quindi tutti e cinque i caratteri hanno tipo reale. Per il @thm:fsi-square-roots, $r(1) = 1 + 3 + 3 + 4 + 5 = 16$, quindi $A_5$ ha $15$ elementi di ordine $2$. Questi sono gli elementi di tipo $(2, 2, 1)$: ci sono $5$ scelte del punto fisso e $3$ modi per accoppiare gli altri quattro punti.
:::

::: solution exr:fsi-young-real
Sia $W$ lo spazio vettoriale reale che ha come base i tabloidi di forma $\lambda$, con $S_n$ che li permuta. La sua complessificazione è $M^\lambda$, con il carattere $\xi^\lambda$. Per la @prop:symr-triangular, $\chi^\lambda$ compare esattamente una volta in $\xi^\lambda$.

Per il @cor:symr-rational, $\chi^\lambda$ assume valori interi. Quindi l'idempotente centrale $e = \frac{\chi^\lambda(1)}{n!}\sum_\sigma \chi^\lambda(\sigma^{-1})\sigma$ del @thm:chor-central-idempotents appartiene a $\mathbb{Q}[S_n] \subseteq \mathbb{R}[S_n]$. Sia $U = eW$. È un sottospazio reale, e $S_n$ lo manda in sé, poiché $e$ è centrale. L'applicazione $e$ è data da una matrice reale, quindi l'immagine di $e$ su $M^\lambda$ è il sottospazio complesso generato da $U$, e $U_{\mathbb{C}} = eM^\lambda$. Per il @thm:chor-central-idempotents, $eM^\lambda$ è la somma delle sottorappresentazioni irriducibili di $M^\lambda$ con carattere $\chi^\lambda$, e ce n'è solo una. Quindi $U$ è una forma reale della rappresentazione con carattere $\chi^\lambda$, e $\chi^\lambda$ ha tipo reale.
:::

::: solution exr:fsi-every-table
Il test `TestBook` in `examples/A8/indicator/indicator_test.go` costruisce ogni gruppo del libro, calcola la sua tabella con l'@alg:ctab-dixon e gli indicatori con l'@alg:fsi-indicator, ed esegue l'@alg:fsi-count-roots. Verifichiamo anche che $\nu = 0$ esattamente sulle righe che non sono reali e che il numero di righe reali è uguale al numero di classi reali. Tutti i controlli hanno successo. Gli indicatori, ordinati, sono i seguenti.

| Gruppo | $\nu$ |
|---|---|
| $C_6$ | $0, 0, 0, 0, 1, 1$ |
| $S_3$, $D_4$, $S_4$, $A_5$, $S_5$ | tutti $1$ |
| $Q_8$ | $-1, 1, 1, 1, 1$ |
| $A_4$ | $0, 0, 1, 1$ |
| $F_{20}$ | $0, 0, 1, 1, 1$ |
| $\mathrm{SL}_2(\mathbb{F}_3)$ | $-1, 0, 0, 0, 0, 1, 1$ |
| $\mathrm{GL}_2(\mathbb{F}_3)$ | $0, 0, 1, 1, 1, 1, 1, 1$ |

Solo $Q_8$ e $\mathrm{SL}_2(\mathbb{F}_3)$ hanno una riga di tipo quaternionico. I gradi di $\mathrm{SL}_2(\mathbb{F}_3)$ sono $1, 1, 1, 2, 2, 2, 3$, e le righe reali sono la riga banale, una riga di grado $2$ e la riga di grado $3$. Una matrice $A \in \mathrm{SL}_2(\mathbb{F}_3)$ con $A^2 = I$ è diagonalizzabile con autovalori $\pm 1$, il cui prodotto è $1$, quindi $A = \pm I$. Dunque $r(1) = 2$. La riga di grado $3$ ha tipo reale, poiché il suo grado è dispari. Per il @thm:fsi-square-roots, $2 = 1 + 3 + 2\nu(\chi)$ per la riga reale $\chi$ di grado $2$, e ciò impone $\nu(\chi) = -1$.
:::

::: solution exr:fsi-lean-quaternion
```lean
import Mathlib.GroupTheory.SpecificGroups.Quaternion

open QuaternionGroup

example (i : ZMod (2 * 2)) :
    orderOf (xa (n := 2) i) = 4 ∧ xa (n := 2) i ^ 2 = a 2 :=
  ⟨orderOf_xa i, xa_sq i⟩
```
Il lemma `QuaternionGroup.orderOf_xa` afferma che ogni `xa i` ha ordine $4$, e `QuaternionGroup.xa_sq` afferma che `xa i ^ 2 = a n`. Per $n = 2$ l'elemento `a 2` ha ordine $2$, quindi è l'elemento $-1$ di $Q_8$. Con `a 1` e `a 3`, che sono $\pm i$ e hanno anch'essi il quadrato `a 2`, si ottengono le sei radici quadrate di $-1$, dato che $r(-1) = 6$ nella @sec:fsi-square-roots.
:::

::: solution exr:fsi-indicator-trace
Sia $\Phi_A(T) = A^{\mathsf T}TA$ e siano $E_{kl}$ le matrici elementari. L'elemento $(k, l)$ di $A^{\mathsf T}E_{kl}A$ è $A_{kk}A_{ll}$. Quindi la traccia di $\Phi_A$ è $\sum_{k, l}A_{kk}A_{ll} = \operatorname{tr}(A)^2$. Sulle matrici simmetriche prendiamo la base $E_{kk}$ e $E_{kl} + E_{lk}$ con $k < l$. Il coefficiente di $E_{kk}$ in $\Phi_A(E_{kk})$ è $A_{kk}^2$, e il coefficiente di $E_{kl} + E_{lk}$ in $\Phi_A(E_{kl} + E_{lk})$ è $A_{kk}A_{ll} + A_{lk}A_{kl}$. Quindi la traccia è
$$ \sum_k A_{kk}^2 + \sum_{k < l}\bigl(A_{kk}A_{ll} + A_{kl}A_{lk}\bigr) = \tfrac{1}{2}\Bigl(\sum_{k, l}A_{kk}A_{ll} + \sum_{k, l}A_{kl}A_{lk}\Bigr) = \tfrac{1}{2}\bigl(\operatorname{tr}(A)^2 + \operatorname{tr}(A^2)\bigr) . $$
L'applicazione $\Phi_A$ lascia invarianti le matrici simmetriche e quelle alternanti, quindi sulle matrici alternanti la traccia è $\frac{1}{2}(\operatorname{tr}(A)^2 - \operatorname{tr}(A^2))$.

Sia $P = \frac{1}{|G|}\sum_g \Phi_{\rho(g)}$. Poiché $\Phi_{\rho(h)}\Phi_{\rho(g)} = \Phi_{\rho(g)\rho(h)} = \Phi_{\rho(gh)}$, si ottiene $\Phi_{\rho(h)}P = P$ per ogni $h$, e quindi $P^2 = P$. L'immagine di $P$ è l'insieme delle $T$ tali che $\Phi_{\rho(h)}T = T$ per ogni $h$, cioè le matrici delle forme invarianti. La traccia di una proiezione è la dimensione della sua immagine. Con $\operatorname{tr}\rho(g) = \chi(g)$ e $\operatorname{tr}\rho(g)^2 = \chi(g^2)$, questo dà
$$ a = \frac{1}{|G|}\sum_g \tfrac{1}{2}\bigl(\chi(g)^2 + \chi(g^2)\bigr), \qquad b = \frac{1}{|G|}\sum_g \tfrac{1}{2}\bigl(\chi(g)^2 - \chi(g^2)\bigr) . $$
Quindi $a - b = \nu(\chi)$, e le ultime tre frasi della dimostrazione del @thm:fsi-indicator completano il ragionamento.
:::

::: solution exr:fsi-roots-center
Ogni $x$ ha esattamente un quadrato, quindi $z = \sum_x x^2 = \sum_g r(g)\,g$. Per $h \in G$, $hzh^{-1} = \sum_x (hxh^{-1})^2 = z$, poiché $x \mapsto hxh^{-1}$ è una biiezione. Dunque $z$ è centrale. Sia $V$ irriducibile con carattere $\chi$. Allora $z$ agisce su $V$ come un'applicazione equivariante, quindi come uno scalare $c_\chi$ per la @prop:ssm-schur-closed. La sua traccia è $\sum_x \chi(x^2) = |G|\nu(\chi)$, quindi $c_\chi = |G|\nu(\chi)/\chi(1)$.

Per il @thm:chor-central-idempotents, $e_\chi$ agisce come $1$ su $V$ e come $0$ sulle altre rappresentazioni irriducibili. Quindi $z - \sum_\chi c_\chi e_\chi$ agisce come $0$ su ogni rappresentazione irriducibile, e dunque su $\mathbb{C}[G]$, che è una somma di queste. Applicando a $1 \in \mathbb{C}[G]$, si ottiene $z = \sum_\chi c_\chi e_\chi$. Con $e_\chi = \frac{\chi(1)}{|G|}\sum_g \chi(g^{-1})g$, il coefficiente di $g$ è
$$ r(g) = \sum_\chi \frac{|G|\nu(\chi)}{\chi(1)} \cdot \frac{\chi(1)}{|G|}\chi(g^{-1}) = \sum_\chi \nu(\chi)\chi(g^{-1}) . $$
Poiché $x^2 = g$ esattamente quando $(x^{-1})^2 = g^{-1}$, si ha $r(g^{-1}) = r(g)$. Quindi $r(g) = \sum_\chi \nu(\chi)\chi(g)$.
:::

::: solution exr:fsi-real-count-trace
Se $f$ è una funzione di classe, allora anche $Tf$ lo è, poiché $(hgh^{-1})^{-1} = hg^{-1}h^{-1}$. Per una classe $C$ sia $1_C$ la sua funzione indicatrice. Allora $T1_C = 1_{C^{-1}}$, dove $C^{-1}$ è la classe degli inversi. Quindi $T$ permuta questa base e la sua traccia è il numero di classi tali che $C^{-1} = C$, cioè il numero di classi reali. Nella base $\operatorname{Irr}(G)$ (@thm:chor-basis), $T\chi = \overline{\chi}$ per la @prop:chor-basic, e $\overline{\chi}$ è ancora irriducibile. Quindi $T$ permuta anche questa base e la sua traccia è il numero di caratteri $\chi$ a valori reali. La traccia non dipende dalla base.
:::

::: solution exr:fsi-quaternionic-even
1. Per il @thm:fsi-real-realizable, $V$ è un modulo sinistro sull'anello dei quaternioni $\mathbb{H}$. Un modulo di dimensione finita su $\mathbb{H}$ ammette una base, quindi $V \cong \mathbb{H}^m$ e $\dim_{\mathbb{R}} V = 4m$. Dunque $n = \dim_{\mathbb{C}} V = 2m$. Nel secondo modo, $\chi$ è a valori reali, quindi $V$ possiede una forma invariante non nulla per la @prop:fsi-self-dual. Non è simmetrica per il @thm:fsi-real-realizable, quindi è alternante e non degenere per la @prop:fsi-form-type. Dunque il suo rango è $n$ e $n$ è pari per il @thm:form-symplectic-basis.
2. Sia $E = \operatorname{End}_{\mathbb{R}G}(V_{\mathbb{R}})$. Contiene lo scalare $i$ e l'applicazione $J$ del @thm:fsi-real-realizable, che sono lineari su $\mathbb{R}$ e commutano con $G$. Dunque contiene il sottospazio generato da $1$, $i$, $J$, $iJ$, una copia di $\mathbb{H}$. In una base complessa $e_1, \dots, e_n$ di $V$, prendiamo la base reale $e_1, \dots, e_n, ie_1, \dots, ie_n$ di $V_{\mathbb{R}}$. Una matrice complessa $X + iY$ diventa la matrice reale a blocchi $X, -Y$ e $Y, X$, con traccia $2\operatorname{tr} X = 2\operatorname{Re}\operatorname{tr}(X + iY)$. Dunque $V_{\mathbb{R}}$ ha il carattere $2\operatorname{Re}\chi = 2\chi$, e $(V_{\mathbb{R}})_{\mathbb{C}} \cong V \oplus V$. Per l'@eq:fsi-hom-complex, $\mathbb{C} \otimes E \cong M_2(\mathbb{C})$, quindi $\dim_{\mathbb{R}} E = 4$ e $E \cong \mathbb{H}$.

Se $V_{\mathbb{R}}$ non fosse semplice, sarebbe $U \oplus U'$ con $U, U' \ne 0$, per il @thm:msk-maschke. La proiezione su $U$ lungo $U'$ è un idempotente $e \in E$ con $e \ne 0, 1$. Ma $e(e - 1) = 0$ e un anello a divisione non ha divisori dello zero. Quindi $V_{\mathbb{R}}$ è semplice.
:::

::: solution exr:fsi-frobenius-schur1906
Per un $g$ unitario, $g^{-1} = g^* = \overline{g}^{\mathsf T}$, quindi $(g^{\mathsf T})^{-1} = \overline{g}$. Dunque $g^{\mathsf T}Sg = S$ equivale a $Sg = \overline{g}S$, e il suo coniugato è $\overline{S}\,\overline{g} = g\overline{S}$.

1. Poiché $S^{\mathsf T} = S$, si ha $S^* = \overline{S}$, e $H^* = S^*\overline{S}^{\,*} = \overline{S}S = H$. Per $v \ne 0$, $v^*Hv = v^*S^*Sv = \lVert Sv \rVert^2 > 0$, poiché $S$ è invertibile. Inoltre $Hg = \overline{S}Sg = \overline{S}\,\overline{g}S = g\overline{S}S = gH$. Infine $SH = S\overline{S}S = \overline{H}S$.
2. Per il teorema spettrale, $H$ ha autovalori positivi. Esiste un polinomio $p$ a coefficienti reali tale che $p(\lambda) = \lambda^{-1/2}$ in ogni autovalore $\lambda$, e $K = H^{-1/2} = p(H)$ è hermitiana e definita positiva. Allora $K$ commuta con $G$, e da $SH = \overline{H}S$ si ottiene $SK = Sp(H) = p(\overline{H})S = \overline{K}S$. Quindi $S_1 = SK$ soddisfa $S_1^{\mathsf T} = K^{\mathsf T}S = \overline{K}S = SK = S_1$, e $g^{\mathsf T}S_1g = g^{\mathsf T}SgK = S_1$. Inoltre $\overline{S_1}S_1 = \overline{S}\,\overline{K}SK = \overline{S}SK^2 = HH^{-1} = I$.
3. Sia $U$ simmetrica e unitaria, e scriviamo $U = X + iY$ con $X$ e $Y$ reali. Sono simmetriche, poiché lo è $U$. Da $I = U^*U = (X - iY)(X + iY) = X^2 + Y^2 + i(XY - YX)$ si ricava $XY = YX$. Per il teorema spettrale $\mathbb{R}^n$ è la somma ortogonale degli autospazi di $X$. Poiché $Y$ commuta con $X$, manda ogni autospazio in sé stesso, e il teorema spettrale applicato a $Y$ su ciascuno di essi dà una matrice ortogonale reale $O$ tale che $O^{\mathsf T}XO$ e $O^{\mathsf T}YO$ sono diagonali. Allora $U = ODO^{\mathsf T}$ con $D$ diagonale e unitaria, con elementi $e^{i\theta_k}$. Poniamo $D^{1/2} = \operatorname{diag}(e^{i\theta_k/2})$ e $W = D^{1/2}O^{\mathsf T}$. Allora $W$ è unitaria e $W^{\mathsf T}W = OD^{1/2}D^{1/2}O^{\mathsf T} = U$.
4. Scriviamo $S_1 = W^{\mathsf T}W$ e $g' = WgW^{-1}$, una matrice unitaria. Allora
$$ g'^{\mathsf T}g' = (W^{\mathsf T})^{-1}g^{\mathsf T}W^{\mathsf T}WgW^{-1} = (W^{\mathsf T})^{-1}S_1W^{-1} = I . $$
Quindi $g'^{\mathsf T} = g'^{-1} = g'^*$, il che significa $\overline{g'} = g'$. Dunque $g'$ è reale e ortogonale.

Questa è una seconda dimostrazione del punto 1 del @thm:fsi-real-realizable per una rappresentazione matriciale unitaria.
:::

::: solution exr:fsi-schur-index-q8
1. Sia $I$ la matrice con righe $(0, -1)$ e $(1, 0)$, e sia $J$ la matrice con righe $(a, b)$ e $(b, -a)$. Allora $I^2 = -1$ e $J^2 = (a^2 + b^2)\cdot 1 = -1$. Il prodotto $IJ$ ha righe $(-b, a)$ e $(a, b)$, mentre $JI$ ha righe $(b, -a)$ e $(-a, -b)$, quindi $IJ = -JI$. Poniamo $K = IJ$. Allora $K^2 = IJIJ = -I^2J^2 = -1$ e $IJK = K^2 = -1$. Queste sono le relazioni $i^2 = j^2 = k^2 = ijk = -1$, che danno la tabella di moltiplicazione di $Q_8$. Le otto matrici sono distinte, poiché un breve calcolo con $a^2 + b^2 \ne 0$ mostra che $1$, $I$, $J$, $K$ sono linearmente indipendenti. Quindi $\pm 1$, $\pm I$, $\pm J$, $\pm K$ formano una rappresentazione di $Q_8$ su $F$. Le tracce di $I$, $J$ e $K$ sono $0$, quindi il carattere è $2, -2, 0, 0, 0$, cioè $\psi$.
2. In $\mathbb{Q}(i)$ prendiamo $a = i$ e $b = 0$. In $\mathbb{Q}(\sqrt{-2})$ prendiamo $a = \sqrt{-2}$ e $b = 1$. In entrambi i casi $a^2 + b^2 = -1$, quindi $m_F(\psi) = 1$.
3. Sia $F \subseteq \mathbb{R}$. Una rappresentazione su $F$ con carattere $\psi$ avrebbe matrici reali, ma $\psi$ ha tipo quaternionico poiché $\nu(\psi) = -1$. Quindi $m_F(\psi) \ge 2$. Per la @sec:fsi-real-algebra, $m_F(\psi) \le \psi(1) = 2$. Quindi $m_F(\psi) = 2$. In un campo contenuto in $\mathbb{R}$ l'equazione $a^2 + b^2 = -1$ non ha soluzione, quindi lì il punto 1 non si applica.
:::
