---
title: Esercizi
source: content/A8-representations-of-finite-groups/04-character-tables/exercises.md
source_hash: "42ca470d"
translator: agent
reviewed_by: ""
---

::: exercise exr:ctab-klein {level=1}
Scrivi la tabella di $C_2 \times C_2$ con la @prop:ctab-direct-product. Verifica le relazioni tra righe e colonne, ed elenca i sottogruppi normali come intersezioni di nuclei.
:::

::: exercise exr:ctab-centralizers {level=1}
Usa il @thm:ctab-column-orthogonality per determinare gli ordini dei centralizzatori e le dimensioni delle classi di $D_5$ e di $A_4$ a partire dalle tabelle della @fig:ctab-dihedral e della @fig:ctab-a4.
:::

::: exercise exr:ctab-s3-last-row {level=1}
Il gruppo $S_3$ ha tre classi e i caratteri lineari $1$ e $\operatorname{sgn}$. Trova l'ultima riga della sua tabella con il metodo della Sezione 4.2, senza usare una rappresentazione.
:::

::: exercise exr:ctab-a4-kernels {level=1}
Dalla tabella di $A_4$, trova il nucleo di ogni carattere irriducibile, tutti i sottogruppi normali di $A_4$, il sottogruppo derivato e il centro.
:::

::: exercise exr:ctab-column-proof {level=2}
Dimostra il @thm:ctab-column-orthogonality in un secondo modo. Sia $h \in G$ con classe $C$, e sia $\delta_C$ la funzione che vale $1$ su $C$ e $0$ altrove.

1. Dimostra che $\langle \delta_C, \chi \rangle = |C|\,\overline{\chi(h)}/|G|$.
2. Sviluppa $\delta_C$ nella base $\operatorname{Irr}(G)$ delle funzioni di classe (@thm:chor-basis), e valuta in $g$.
:::

::: exercise exr:ctab-kernel-proof {level=2}
Sia $\chi$ il carattere di $\rho$, e sia $Z(\chi) = \{g \in G : |\chi(g)| = \chi(1)\}$.

1. Dimostra che $Z(\chi)$ è l'insieme dei $g$ tali che $\rho(g)$ è uno scalare, e che è un sottogruppo normale contenente $\ker\chi$.
2. Dimostra che $Z(\chi)/\ker\chi$ è ciclico.
3. Trova $Z(\psi)$ e $\ker\psi$ per il carattere $\psi$ di grado $2$ di $D_4$, e per $\psi$ di grado $3$ di $A_4$.
:::

::: exercise exr:ctab-direct-product-proof {level=2}
Dimostra la @prop:ctab-direct-product senza contare le classi. Dimostra che i $\chi \times \psi$ sono ortonormali, e usa il @cor:chor-sum-squares per dimostrare che non esistono altri caratteri irriducibili. Determina poi i gradi dei caratteri irriducibili di $C_2 \times S_3$ e di $S_3 \times S_3$.
:::

::: exercise exr:ctab-d5 {level=2}
Usa la tabella di $D_5$ nella @fig:ctab-dihedral.

1. Verifica che $\psi_1$ e $\psi_2$ sono ortonormali, usando $\varphi^2 = \varphi + 1$.
2. Dimostra che $\psi_1^2 = \chi_1 + \chi_2 + \psi_2$.
3. Trova tutti i sottogruppi normali di $D_5$ dalla tabella.
:::

::: exercise exr:ctab-commuting-proof {level=2}
1. Dimostra la @prop:ctab-commuting-pairs con il lemma di Burnside (@thm:act-burnside) per l'azione di $G$ su sé stesso per coniugio.
2. Sia $G$ un gruppo non abeliano. Dimostra che $G/Z(G)$ non è ciclico, e che $k \le (|G| + |Z(G)|)/2$, dove $k$ è il numero delle classi.
3. Deduci che due elementi scelti a caso in $G$ commutano con probabilità al più $5/8$, e che $D_4$ la raggiunge.
:::

::: exercise exr:ctab-s4-products {level=2}
In $S_4$, sia $t$ la classe delle trasposizioni.

1. Calcola $z_tz_t$ con il @thm:ctab-class-constants.
2. Verifica il risultato contando i prodotti di due trasposizioni.
3. In quanti modi $(1\ 2\ 3\ 4)$ è un prodotto $xy$ di una trasposizione $x$ e un $3$-ciclo $y$? Usa la formula, ed elenca le coppie.
:::

::: exercise exr:ctab-gl2f3-compute {level=2 compute=true}
Costruisci $\mathrm{GL}_2(\mathbb{F}_3)$ come le sue $48$ matrici, oppure come permutazioni degli $8$ vettori non nulli di $\mathbb{F}_3^2$. Calcola le classi con i loro ordini e dimensioni, ed esegui l'@alg:ctab-dixon e l'@alg:ctab-check. Trova le righe che hanno $-I$ nel loro nucleo, e confrontale con la tabella di $S_4$. Verifica che la tabella ha $8$ classi e i gradi $1, 1, 2, 2, 2, 3, 3, 4$, e trova dove compare $i\sqrt{2}$.
:::

::: exercise exr:ctab-lean-commuting {level=2 lean=true}
Mathlib dimostra la @prop:ctab-commuting-pairs come `card_comm_eq_card_conjClasses_mul_card`. Usala per dimostrare l'enunciato seguente. Qui `Nat.card (ConjClasses G)` è il numero $k$ di classi.

```lean
import Mathlib

example (G : Type*) [Group G] [Finite G] :
    Nat.card {p : G × G // Commute p.1 p.2} = Nat.card (ConjClasses G) * Nat.card G := by
  sorry
```
:::

::: lean exr:ctab-lean-commuting
:::

::: exercise exr:ctab-normal-proof {level=3}
Sia $N$ un sottogruppo normale di $G$, e sia $\operatorname{Irr}(G \mid N)$ l'insieme dei $\chi \in \operatorname{Irr}(G)$ con $N \subseteq \ker\chi$.

1. Dimostra che $\sum_{\chi \in \operatorname{Irr}(G \mid N)}\chi(1)^2 = |G : N|$.
2. Dimostra che $\theta_N = \sum_{\chi \in \operatorname{Irr}(G \mid N)}\chi(1)\chi$ assume il valore $|G : N|$ su $N$ e $0$ fuori da $N$.
3. Deduci di nuovo che $N = \bigcap_{\chi \in \operatorname{Irr}(G \mid N)}\ker\chi$.
:::

::: exercise exr:ctab-class-constants-proof {level=3}
Siano $C_1, \dots, C_m$ delle classi, non necessariamente distinte, con $h_t \in C_t$, e sia $g \in G$. Sia $N(g)$ il numero delle successioni $(x_1, \dots, x_m)$ con $x_t \in C_t$ e $x_1x_2\cdots x_m = g$.

1. Dimostra che
$$ N(g) = \frac{|C_1|\cdots|C_m|}{|G|}\sum_{\chi \in \operatorname{Irr}(G)}\frac{\chi(h_1)\cdots\chi(h_m)\overline{\chi(g)}}{\chi(1)^{m-1}} . $$
2. Verifica che il caso $m = 1$ è il @thm:ctab-column-orthogonality.
3. In $A_5$, conta le terne $(x, y, w)$ con $x$ di ordine $2$, $y$ di ordine $3$, $w$ nella classe di $(1\ 2\ 3\ 4\ 5)$, e $xyw = 1$.
:::

::: exercise exr:ctab-sl2f3 {level=3}
Sia $G = \mathrm{SL}_2(\mathbb{F}_3)$.

1. Dimostra che $|G| = 24$, che $-I$ è l'unico elemento di ordine $2$, e che $G/\{\pm I\} \cong A_4$, tramite l'azione sulle quattro rette di $\mathbb{F}_3^2$.
2. Sia $a = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ e $b = \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$. Dimostra che $aba^{-1}b^{-1} = -I$.
3. Supponi che $G$ abbia $7$ classi. Dimostra che i gradi dei suoi caratteri irriducibili sono $1, 1, 1, 2, 2, 2, 3$.
:::

::: exercise exr:ctab-three-classes {level=3}
Sia $G$ un gruppo finito con esattamente tre classi.

1. Siano $c_2$ e $c_3$ gli ordini dei centralizzatori delle due classi diverse da $\{1\}$. Dimostra che $1 = 1/|G| + 1/c_2 + 1/c_3$.
2. Trova tutte le soluzioni con $c_2, c_3 \le |G|$.
3. Deduci che $G$ è $C_3$ oppure $S_3$.
:::

::: exercise exr:ctab-burnside-method {level=4 source=burnside1911}
Burnside calcolò le tabelle su $\mathbb{C}$ a partire dalle matrici di classe. Sia $G = D_4$, con le classi $1$, $\{r^2\}$, $\{r, r^3\}$, $\{s, r^2s\}$ e $\{rs, r^3s\}$.

1. Calcola le matrici di classe $M_r$ e $M_s$ delle classi di $r$ e $s$.
2. Dimostra che $M_r$ ha autovalori $2, 2, -2, -2, 0$, quindi non spezza $\mathbb{C}^5$ in rette.
3. Spezza i suoi autospazi con $M_s$, e ritrova la tabella di $D_4$.
4. Dimostra che per ogni gruppo esiste una combinazione $\sum_i c_iM_i$ con opportuni numeri complessi $c_i$ che ha $r$ autovalori distinti.
:::

::: exercise exr:ctab-dixon-mod-p {level=4 source=dixon1967}
Esegui a mano l'@alg:ctab-dixon per $A_4$. Numera le sue classi $1$, $a$, $b$, $a'$, con $g = (1\ 2\ 3) \in a$, $(1\ 2)(3\ 4) \in b$ e $g^{-1} \in a'$.

1. Dimostra che $e = 6$, e che $p = 7$ è il più piccolo primo con $p \equiv 1 \pmod 6$ e $p^2 > 48$.
2. Dimostra che $M_a$ ha le righe $(0, 1, 0, 0)$, $(0, 0, 0, 4)$, $(0, 3, 0, 0)$, $(4, 0, 4, 0)$.
3. Trova gli autovalori e gli autovettori di $M_a$ modulo $7$.
4. Recupera i gradi, e i valori modulo $7$, con $z = 3$ come elemento di ordine $6$.
5. Recupera il valore di un carattere lineare in $g$ come elemento di $\mathbb{Z}[\zeta_6]$ dalla formula per $m_t$.
:::
