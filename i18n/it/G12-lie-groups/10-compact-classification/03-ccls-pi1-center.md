---
title: Il gruppo fondamentale e il centro
source: content/G12-lie-groups/10-compact-classification/03-ccls-pi1-center.md
source_hash: "52376010"
translator: agent
reviewed_by: ""
---

Quali lacci in un gruppo compatto si possono restringere a un punto? Guarda $SO(3)$, dove le rotazioni attorno a un asse formano un toro massimale $T$. Un giro completo, come cammino di rotazioni da $I$ a $I$, è un laccio che non si può restringere. Invece due giri completi formano un laccio che si può restringere. Il motivo è che il doppio giro è l'immagine di un laccio in $SU(2)$, e $SU(2)$ è semplicemente connesso. Il doppio giro corrisponde a una coradice. Ora mostriamo che le coradici danno tutte le relazioni tra i lacci in $T$.

Per $H \in X_*(T)$ sia $\ell_H$ il laccio $\ell_H(s) = \exp(isH)$ con $0 \le s \le 2\pi$. Per una coradice, $\ell_{\alpha^\vee}(s) = \varphi_\alpha(d(s))$ per l'@eq:mtor-phi-torus. Questa è l'immagine di un laccio in $SU(2)$, quindi si restringe a un punto in $G$ (@fig:ccls-loop).

::: figure fig:ccls-loop {fig=g12-ccls-loop width=1.0}
Perché il laccio di una coradice si restringe. A sinistra: il cammino da $0$ ad $\alpha^\vee$ in $i\mathfrak{t}$ dà una curva chiusa in $T$. Al centro: la curva in $T$ è l'immagine della circonferenza massima delle matrici $d(s)$ nella sfera $SU(2)$. A destra: nella sfera la circonferenza si restringe a un punto, attraverso circonferenze che passano per $I$.
:::

## Il reticolo delle coradici di un gruppo semplicemente connesso

::: lemma lem:ccls-simply-connected-lattice (Coradici di un gruppo semplicemente connesso) {lean="none: the statement uses the coroots of a compact Lie group, which this library has not defined yet"}
Sia $\widetilde S$ un gruppo di Lie compatto semplicemente connesso con un toro massimale $T$, e sia $\{\alpha_1, \dots, \alpha_\ell\}$ una base di $\Phi$. Allora $X_*(T) = \mathbb{Z}\Phi^\vee$, e $\alpha_1^\vee, \dots, \alpha_\ell^\vee$ è una base di questo reticolo.
:::

::: proof
Sia $\mathfrak{s}$ l'algebra di Lie di $\widetilde S$. Il gruppo è semisemplice per il @cor:ccls-semisimple. Quindi $\alpha_1^\vee, \dots, \alpha_\ell^\vee$ è una base di $i\mathfrak{t}$. Tutte le coradici stanno in $X_*(T)$ per il @thm:mtor-su2-root. Sia $H \in X_*(T)$. I [[fundamental-weight|pesi fondamentali]] $\omega_1, \dots, \omega_\ell$ soddisfano $\omega_i(\alpha_j^\vee) = \delta_{ij}$, quindi $H = \sum_i \omega_i(H)\alpha_i^\vee$. Mostriamo che $\omega_i(H)$ è un intero. Il peso $\omega_i$ è dominante, quindi esiste un modulo irriducibile di dimensione finita di $\mathfrak{s}_{\mathbb{C}}$ con peso massimo $\omega_i$ (@cor:hwm-finite-classification). Poiché $\widetilde S$ è semplicemente connesso, questo modulo è la derivata di una rappresentazione $\rho$ di $\widetilde S$ (@thm:lcor-integrate). Per un vettore $v \ne 0$ di peso $\omega_i$ ottieni $v = \rho(e)v = \rho(\exp(2\pi iH))v = e^{2\pi i\omega_i(H)}v$. Quindi $\omega_i(H) \in \mathbb{Z}$.
:::

## Il gruppo fondamentale

::: theorem thm:ccls-fundamental-group (Il gruppo fondamentale dalle coradici) {lean="none: the statement uses the coroots of a compact Lie group, which this library has not defined yet"}
Sia $T$ un toro massimale di un gruppo di Lie compatto connesso $G$. L'applicazione $H \mapsto [\ell_H]$ è un omomorfismo da $X_*(T)$ su $\pi_1(G, e)$, e il suo nucleo è $\mathbb{Z}\Phi^\vee$. Quindi
$$ \pi_1(G) \cong X_*(T)/\mathbb{Z}\Phi^\vee . $$ {#eq:ccls-pi1}
:::

::: proof
Sia $\mathfrak{g} = \mathfrak{z} \oplus \mathfrak{s}$, e sia $p \colon \widetilde S \to G$ come nel @thm:ccls-structure. Il gruppo $\widehat G = \mathfrak{z} \times \widetilde S$ è semplicemente connesso, e $q(Z, k) = \exp(Z)p(k)$ è un omomorfismo in $G$ con derivata biiettiva. Quindi $q$ è il rivestimento universale di $G$, e possiamo usare l'algebra di Lie $\mathfrak{g}$ per $\widehat G$. Sia $\widehat{\exp}$ l'applicazione esponenziale di $\widehat G$. Sia $\mathfrak{t}_{\mathfrak{s}} = \mathfrak{t} \cap \mathfrak{s}$, e sia $T_S$ il toro massimale di $\widetilde S$ con questa algebra di Lie.

*Il sollevamento di $\ell_H$.* Il cammino $s \mapsto \widehat{\exp}(isH)$ è il sollevamento di $\ell_H$ che parte da $e$. Per il @thm:lcor-universal-cover-group l'applicazione che manda una classe di lacci nell'estremo finale del sollevamento è un isomorfismo da $\pi_1(G, e)$ a $\ker q$. Quindi dobbiamo studiare l'applicazione $H \mapsto \widehat{\exp}(2\pi iH)$ da $X_*(T)$ a $\ker q$. È un omomorfismo, perché $\mathfrak{t}$ è abeliano.

*Il nucleo.* Scrivi $H = H_1 + H_2$ con $H_1 \in i\mathfrak{z}$ e $H_2 \in i\mathfrak{t}_{\mathfrak{s}}$. Allora $\widehat{\exp}(2\pi iH)$ è la coppia $2\pi iH_1$ e $\exp(2\pi iH_2) \in \widetilde S$. È l'elemento neutro esattamente quando $H_1 = 0$ e $H_2 \in X_*(T_S)$. Per il @lem:ccls-simply-connected-lattice questo significa che $H \in \mathbb{Z}\Phi^\vee$.

*Suriettività.* Un elemento di $\ker q$ è centrale in $\widehat G$. Il centro di $\widehat G$ è $\mathfrak{z} \times Z(\widetilde S)$, e $Z(\widetilde S) \subseteq T_S$ per il @cor:mtor-center. Quindi ogni elemento di $\ker q$ è $\widehat{\exp}(2\pi iH)$ con un $H \in i\mathfrak{t}$. Poiché $q$ lo manda in $e$, si ha $\exp(2\pi iH) = e$ in $G$, quindi $H \in X_*(T)$.
:::

::: corollary cor:ccls-simply-connected (Gruppi semplicemente connessi) {lean="none: the statement uses the coroots of a compact Lie group, which this library has not defined yet"}
Un gruppo di Lie compatto connesso $G$ è semplicemente connesso esattamente quando $X_*(T) = \mathbb{Z}\Phi^\vee$, e anche esattamente quando $G$ è semisemplice e $X^*(T) = P$.
:::

::: proof
Il primo enunciato è l'@eq:ccls-pi1. Se $X_*(T) = \mathbb{Z}\Phi^\vee$, allora le coradici generano $i\mathfrak{t}$, quindi nessun $H \ne 0$ in $i\mathfrak{t}$ è uno zero di tutte le radici, e $\mathfrak{z} = 0$. Per un $G$ semisemplice il reticolo $P$ è il duale di $\mathbb{Z}\Phi^\vee$ per l'@eq:ccls-weight-lattice, e $X^*(T)$ è il duale di $X_*(T)$. Quindi le due uguaglianze sono equivalenti.
:::

::: example ex:ccls-classical-pi1 (I gruppi classici)
Usiamo le coordinate dell'@ex:mtor-classical-tori, quindi $X_*(T) = \mathbb{Z}^n$ per $U(n)$, $SO(2n)$, $SO(2n + 1)$ e $Sp(n)$. Sia $\mathbf{e}_1, \dots, \mathbf{e}_n$ la base standard. Se una radice è $\alpha$ nelle coordinate duali, allora $\alpha^\vee = 2\alpha/(\alpha, \alpha)$ per il prodotto scalare standard, che $W$ lascia invariante.

- $U(n)$: le coradici sono $\mathbf{e}_j - \mathbf{e}_k$. Generano i vettori interi con somma $0$. Quindi $\pi_1(U(n)) \cong \mathbb{Z}$, con la somma delle coordinate.
- $SU(n)$: qui $X_*(T)$ è formato dai vettori interi con somma $0$. Quindi $\pi_1(SU(n)) = 0$.
- $SO(2n + 1)$: le radici $\pm\mathbf{e}_j \pm \mathbf{e}_k$ sono i loro stesse coradici, e $\pm\mathbf{e}_j$ ha coradice $\pm2\mathbf{e}_j$. Generano i vettori interi con somma pari. Quindi $\pi_1 \cong \mathbb{Z}/2$.
- $SO(2n)$ con $n \ge 2$: le coradici $\pm\mathbf{e}_j \pm \mathbf{e}_k$ generano lo stesso reticolo, e $\pi_1 \cong \mathbb{Z}/2$. Per $n = 1$ non ci sono coradice, e $\pi_1(SO(2)) \cong \mathbb{Z}$.
- $Sp(n)$: la radice $\pm2\mathbf{e}_j$ ha coradice $\pm\mathbf{e}_j$. Quindi $\mathbb{Z}\Phi^\vee = \mathbb{Z}^n$ e $\pi_1(Sp(n)) = 0$.

Questi sono i gruppi del @thm:gsub-pi1-classical, che lì venivano da sfere e successioni esatte.
:::

## Il centro

Sia $P^\vee = \{H \in i\mathfrak{t} : \alpha(H) \in \mathbb{Z} \text{ per ogni } \alpha \in \Phi\}$. Se $G$ è semisemplice, questo è il reticolo duale di $\mathbb{Z}\Phi$.

::: theorem thm:ccls-center (Il centro dalle radici) {lean="none: the statement uses the roots of a compact Lie group, which this library has not defined yet"}
Sia $T$ un toro massimale di un gruppo di Lie compatto connesso $G$.

1. $Z(G) \cong \operatorname{Hom}(X^*(T)/\mathbb{Z}\Phi, U(1))$, e $H \mapsto \exp(2\pi iH)$ dà un isomorfismo $P^\vee/X_*(T) \cong Z(G)$.
2. Se $G$ è semisemplice, allora $|Z(G)| \cdot |\pi_1(G)| = [P : \mathbb{Z}\Phi]$. Questo numero è il determinante della matrice di Cartan.
3. Sia $\widetilde S$ compatto semplicemente connesso, con i reticoli $\mathbb{Z}\Phi \subseteq P$. Per ogni reticolo $L$ con $\mathbb{Z}\Phi \subseteq L \subseteq P$ esiste esattamente un sottogruppo $\Gamma$ di $Z(\widetilde S)$ tale che il toro massimale di $\widetilde S/\Gamma$ ha reticolo dei caratteri $L$. Quindi questi quozienti corrispondono ai sottogruppi di $P/\mathbb{Z}\Phi$.
:::

::: proof
*Parte 1.* Il primo enunciato è il @lem:ccls-center-bound. Per $t = \exp(2\pi iH)$ si ha $e^\alpha(t) = e^{2\pi i\alpha(H)}$. Quindi $t$ è centrale esattamente quando $H \in P^\vee$, e $t = e$ esattamente quando $H \in X_*(T)$.

*Parte 2.* Per due reticoli $M \subseteq N$ dello stesso rango esiste una base $n_1, \dots, n_r$ di $N$ e interi $d_j \ge 1$ tali che $d_1n_1, \dots, d_rn_r$ sia una base di $M$ (@prop:snf-stacked). Quindi $N/M$ e il quoziente $M^*/N^*$ dei reticoli duali sono tutti e due isomorfi a $\bigoplus_j \mathbb{Z}/d_j$. Con $M = \mathbb{Z}\Phi^\vee$ e $N = X_*(T)$ ottieni $|\pi_1(G)| = [P : X^*(T)]$. Poiché $|Z(G)| = [X^*(T) : \mathbb{Z}\Phi]$, il prodotto è $[P : \mathbb{Z}\Phi]$. Questo indice è il determinante per la @prop:hwm-index.

*Parte 3.* Per la parte 1 e il @lem:ccls-simply-connected-lattice si ha $Z(\widetilde S) \cong P^\vee/\mathbb{Z}\Phi^\vee$. Quindi i sottogruppi $\Gamma$ corrispondono ai reticoli $L'$ con $\mathbb{Z}\Phi^\vee \subseteq L' \subseteq P^\vee$, e $L'$ è il reticolo dei cocaratteri di $\widetilde S/\Gamma$. Il suo duale $L$ è il reticolo dei caratteri, e $L' \mapsto L$ è una biiezione con i reticoli compresi tra $\mathbb{Z}\Phi$ e $P$.
:::

Il reticolo più grande $L = P$ dà $\widetilde S$, e quello più piccolo $L = \mathbb{Z}\Phi$ dà $\widetilde S/Z(\widetilde S)$, che ha centro banale. Reticoli diversi possono dare gruppi isomorfi, come mostra la @prop:ccls-four-groups.

::: proposition prop:ccls-centers (Centri dei gruppi semplicemente connessi) {lean="none: the proof is long and is left to a later pass"}
Sia $\Phi$ irriducibile. Il gruppo $P/\mathbb{Z}\Phi$ è ciclico di ordine $n + 1$ per il tipo $A_n$, e di ordine $2$ per $B_n$ e $C_n$. Per $D_n$ è $\mathbb{Z}/4$ se $n$ è dispari, e $\mathbb{Z}/2 \times \mathbb{Z}/2$ se $n$ è pari. Ha ordine $3$ per $E_6$ e $2$ per $E_7$, ed è banale per $E_8$, $F_4$ e $G_2$.
:::

::: proof
Gli ordini sono i determinanti della @prop:dynk-det. Un gruppo di ordine $1$, $2$ o $3$ è ciclico. Per $A_n$ il gruppo è duale del centro di $SU(n + 1)$, che è ciclico (@prop:mtor-classical). Sia il tipo $D_n$ con $n \ge 4$. Il reticolo $\mathbb{Z}\Phi$ è formato dagli $m \in \mathbb{Z}^n$ con somma pari. Un vettore $\lambda$ sta in $P$ esattamente quando tutti i $\lambda_j \pm \lambda_k$ con $j \ne k$ sono interi. Quindi tutti i $\lambda_j$ sono interi, oppure tutti stanno in $\tfrac{1}{2} + \mathbb{Z}$. Con $\mathbf{s} = \tfrac{1}{2}(1, \dots, 1)$ le quattro classi sono quelle di $0$, $\mathbf{e}_1$, $\mathbf{s}$ e $\mathbf{s} + \mathbf{e}_1$. Qui $2\mathbf{e}_1 \in \mathbb{Z}\Phi$. Il vettore $2\mathbf{s} = (1, \dots, 1)$ ha somma $n$, quindi sta in $\mathbb{Z}\Phi$ esattamente quando $n$ è pari. Se $n$ è dispari, allora la classe di $\mathbf{s}$ ha ordine $4$. Se $n$ è pari, allora tutte le classi hanno ordine al più $2$.
:::

::: example ex:ccls-su4 (I tre gruppi di $\mathfrak{su}(4)$)
Qui $P/\mathbb{Z}\Phi$ è ciclico di ordine $4$, quindi ha tre sottogruppi. Danno $SU(4)$ con $\pi_1 = 0$, $SU(4)/\{\pm I\}$ con $\pi_1 \cong \mathbb{Z}/2$, e $PSU(4) = SU(4)/Z(SU(4))$ con $\pi_1 \cong \mathbb{Z}/4$. I tre gruppi fondamentali sono diversi, quindi i tre gruppi non sono isomorfi. Il secondo è $SO(6)$: per il @thm:lcor-low-rank ha algebra $\mathfrak{su}(4)$, e il suo gruppo fondamentale ha ordine $2$.
:::

::: check chk:ccls-pi1
1. Quali sono le coradici e $X_*(T)$ per $SO(3)$, nella coordinata per cui $X_*(T) = \mathbb{Z}$?
2. Perché il laccio di una coradice in $T$ è contraibile in $G$, ma non in $T$?
3. Che cosa dice il @thm:ccls-center su $Z(G)$ se $G$ è un toro?
:::
