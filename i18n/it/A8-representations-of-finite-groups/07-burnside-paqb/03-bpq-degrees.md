---
title: I gradi dividono l'ordine
source: content/A8-representations-of-finite-groups/07-burnside-paqb/03-bpq-degrees.md
source_hash: "b818191a"
translator: agent
reviewed_by: ""
---

I gradi di $S_4$ sono $1, 1, 2, 3, 3$, e ciascuno divide $24$. I gradi di $A_5$ sono $1, 3, 3, 4, 5$, e ciascuno divide $60$. Questa sezione dimostra che ciò accade sempre. La dimostrazione divide la relazione di ortogonalità per $\chi(1)$ e richiede un'altra famiglia di interi algebrici: i valori dei caratteri centrali.

## Caratteri centrali

Sia $\chi \in \operatorname{Irr}(G)$ e sia $C$ una classe con somma di classe $z_C$ (@prop:chor-class-sums). Per la @def:chor-central-character, $z_C$ agisce sulla rappresentazione di $\chi$ come lo scalare $\omega_\chi(z_C)$. Scriviamo $\omega_\chi(C)$ per questo scalare. Per $g \in C$,
$$ \omega_\chi(C) = \frac{|C|\,\chi(g)}{\chi(1)} . $$

::: proposition prop:bpq-central-integral (I caratteri centrali sono interi) {lean="none: the proof needs the central character of an irreducible representation on the class sums of the group algebra, which is long and left to a later pass"}
Sia $\chi \in \operatorname{Irr}(G)$. Per ogni classe $C$ di $G$, $\omega_\chi(C)$ è un intero algebrico.
:::

::: proof
Sia $M$ lo $\mathbb{Z}$-sottomodulo generato dai numeri $\omega_\chi(E)$, che sono in numero finito, al variare di $E$ tra le classi. La classe di $1$ ha somma di classe $1$, che agisce come identità, quindi $1 = \omega_\chi(\{1\}) \in M$. Per la @prop:chor-class-sums, $z_Cz_E = \sum_F a_{CEF}z_F$ con interi $a_{CEF}$. L'applicazione $\omega_\chi$ è un omomorfismo di algebre, quindi
$$ \omega_\chi(C)\,\omega_\chi(E) = \sum_F a_{CEF}\,\omega_\chi(F) \in M . $$
Dunque $\omega_\chi(C)M \subseteq M$, e si applica il punto 3 della @prop:bpq-module-criterion.
:::

Per $S_4$ tutti i valori $\omega_\chi(C)$ sono interi (@fig:bpq-central). Per esempio, $\chi_2 = 2, 0, 2, -1, 0$ dà $\omega_{\chi_2} = 8 \cdot (-1)/2 = -4$ sulla classe di $(1\ 2\ 3)$. Non sono per forza razionali. Per $A_5$, il carattere $\chi_3$ di grado $3$ dà $\omega_{\chi_3} = 12\varphi/3 = 2 + 2\sqrt 5$ sulla classe $K$ del Capitolo 4, che è radice di $x^2 - 4x - 16$.

::: figure fig:bpq-central {fig=a8-bpq-central width=0.95}
A sinistra: la tabella di $S_4$, con le dimensioni delle classi $1, 6, 3, 8, 6$ sopra le colonne. A destra: i caratteri centrali $\omega_\chi(C) = |C|\chi(g)/\chi(1)$. Ogni elemento a destra è un intero, e ogni riga a destra inizia con $1$.
:::

## Il teorema

::: theorem thm:bpq-degree-divides (I gradi dividono l'ordine) {lean="none: the proof needs the central character of an irreducible representation on the class sums of the group algebra, which is long and left to a later pass"}
Per ogni $\chi \in \operatorname{Irr}(G)$, il grado $\chi(1)$ divide $|G|$.
:::

::: proof
Siano $C_1, \dots, C_r$ le classi, con $g_k \in C_k$. Poiché $\langle \chi, \chi \rangle = 1$ (@thm:chor-orthogonality),
$$ |G| = \sum_{g \in G}\chi(g)\overline{\chi(g)} = \sum_{k=1}^r |C_k|\,\chi(g_k)\overline{\chi(g_k)} . $$
Dividiamo per $\chi(1)$:
$$ \frac{|G|}{\chi(1)} = \sum_{k=1}^r \omega_\chi(C_k)\,\overline{\chi(g_k)} . $$
Ogni $\omega_\chi(C_k)$ è un intero algebrico per la @prop:bpq-central-integral. Ogni $\overline{\chi(g_k)} = \chi(g_k^{-1})$ lo è per la @prop:bpq-character-values. Quindi la somma è un intero algebrico per il @thm:bpq-ring. Essendo razionale, è un intero per la @prop:bpq-rational.
:::

L'@alg:ctab-check controlla questa divisibilità per ogni tabella che costruisce. Un vincolo più forte sostituisce $|G|$ con l'indice del centro.

::: corollary cor:bpq-center-degree (I gradi dividono l'indice del centro) {lean="none: the proof needs the central character of an irreducible representation on the class sums of the group algebra, which is long and left to a later pass"}
Per ogni $\chi \in \operatorname{Irr}(G)$, il grado $\chi(1)$ divide $[G : Z(G)]$.
:::

Qui lo enunciamo senza dimostrazione. La dimostrazione applica il @thm:bpq-degree-divides alle potenze tensoriali di $\chi$ come caratteri dei gruppi $G \times \dots \times G$, e la svolge l'@exr:bpq-tate [@serre1977, Sezione 6.5]. Per $D_4$ e $Q_8$ l'indice è $8/2 = 4$, e il grado $2$ lo divide. Per $\mathrm{GL}_2(\mathbb{F}_3)$ il centro è $\{\pm I\}$ con indice $24$, e i gradi $1, 2, 3, 4$ dividono $24$.

## Gruppi di ordine $p^2$ e $p^3$

::: corollary cor:bpq-order-p2 (Gruppi di ordine p al quadrato e p al cubo)
Sia $p$ un primo.

1. Un gruppo di ordine $p^2$ è abeliano.
2. Un gruppo di ordine $p^3$ non abeliano ha $p^2$ caratteri lineari e $p - 1$ caratteri irriducibili di grado $p$.
:::

::: proof
Sia $|G| = p^n$ con $n \le 3$. Ogni grado divide $p^n$ per il @thm:bpq-degree-divides, e $\chi(1)^2 \le |G|$ per il @cor:chor-sum-squares. Per la @prop:rgal-linear-abelianization e il @thm:rgal-abelian-degree-one, il numero $\ell$ di caratteri lineari è $[G : G']$, che è una potenza di $p$.

1. Per $n = 2$ ogni grado è $1$ o $p$. Un carattere di grado $p$ insieme al carattere banale darebbe $1 + p^2 > |G|$ nel @cor:chor-sum-squares. Quindi tutti i gradi sono $1$, $\ell = |G|$, e $G' = 1$.
2. Per $n = 3$ ogni grado è $1$ o $p$, poiché $p^4 > p^3$. Sia $k$ il numero dei caratteri di grado $p$, così che $p^3 = \ell + kp^2$. Poiché $G$ non è abeliano, $G' \ne 1$ e $\ell < p^3$. Quindi $k \ge 1$, e $\ell = p^3 - kp^2$ è un multiplo di $p^2$ minore di $p^3$. Dunque $\ell = p^2$ e $k = p - 1$.
:::

::: lean cor:bpq-order-p2
:::

A3 ha dimostrato il punto 1 usando il centro (@cor:act-order-p-squared). Per $p = 2$, il punto 2 dà i gradi $1, 1, 1, 1, 2$ di $D_4$ e di $Q_8$.

Per $p = 3$, il punto 2 dà $9$ caratteri lineari e $2$ caratteri di grado $3$, e $9 + 2 \cdot 9 = 27$. Un esempio è il gruppo delle matrici $3 \times 3$ triangolari superiori su $\mathbb{F}_3$ con $1$ sulla diagonale. Il suo centro è formato dalle matrici che differiscono da $I$ solo nell'elemento in alto a destra, quindi ha ordine $3$ e indice $9$. Il grado $3$ divide $9$, come richiede il @cor:bpq-center-degree. Sia $\chi$ di grado $3$. Per il @cor:rgal-center-scalar, ogni $z$ nel centro agisce come uno scalare, quindi $|\chi(z)|^2 = 9$. I tre elementi del centro danno $3 \cdot 9 = 27 = |G|$ in $|G|\langle \chi, \chi \rangle = \sum_g |\chi(g)|^2$. Quindi $\chi$ è $0$ fuori dal centro.

La divisibilità esclude alcuni elenchi di gradi che la somma dei quadrati ammette. Per un gruppo di ordine $20$, l'elenco $1, 1, 3, 3$ ha somma dei quadrati $20$, ma $3 \nmid 20$. Quindi nessun gruppo di ordine $20$ ha questi gradi. L'elenco $1, 1, 1, 1, 4$ supera entrambi i controlli, e il gruppo $F_{20}$ della Sezione 7.6 ha questi gradi.

::: check chk:bpq-degrees
1. Calcola $\omega_\chi(C)$ per $\chi_4 = 4, 0, 1, -1, -1$ di $A_5$ sulle sue cinque classi, di dimensioni $1, 15, 20, 12, 12$.
2. Un gruppo di ordine $12$ può avere un carattere irriducibile di grado $3$? Di grado $4$?
3. Sia $|G| = 4|Z(G)|$. Quali gradi possono avere i suoi caratteri irriducibili?
:::
