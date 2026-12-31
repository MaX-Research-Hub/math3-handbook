---
title: "Collegamento: submersioni su ℂ"
source: content/G13-schemes/10-smooth-morphisms/11-smo-link-g4.md
source_hash: "754aba8d"
translator: agent
reviewed_by: ""
---

Questa sezione è per chi conosce le varietà da G4. Nessun capitolo successivo dipende da essa.

## Morfismi lisci e submersioni {#sec:smo-link-g4-submersions link=G4}

Tutti gli schemi di questa sezione sono di tipo finito su $\mathbb{C}$. Per $X = V(h_1, \dots, h_m) \subseteq \mathbb{A}^N_{\mathbb{C}}$ l'insieme $X(\mathbb{C})$ dei punti chiusi è un sottoinsieme di $\mathbb{C}^N$ e porta la topologia usuale. Un morfismo tra due schemi di questo tipo è dato da polinomi, quindi è continuo sui punti complessi. Quindi la topologia non dipende dall'embedding e puoi incollarla per ogni $X$. Se $X$ è liscio su $\mathbb{C}$, allora $X(\mathbb{C})$ è una varietà complessa. Per le varietà affini questo è la Sezione 5.8 di G7 (@sec:tspc-link-g4). Ecco l'enunciato relativo.

::: proposition prop:smo-submersion (Submersioni) {lean="none: the statement compares with the submersions of G4, a link that is left to a later pass"}
Sia $f : X \to S$ un morfismo di schemi lisci su $\mathbb{C}$ e sia $x \in X(\mathbb{C})$. Allora $f$ è liscio in $x$ esattamente quando l'applicazione olomorfa $X(\mathbb{C}) \to S(\mathbb{C})$ è una submersione in $x$. In questo caso, vicino a $x$ e in coordinate locali opportune, è una proiezione $\mathbb{C}^{e + d} \to \mathbb{C}^e$, dove $d$ è la dimensione relativa. Se $f$ è étale in $x$, è un omeomorfismo olomorfo da un intorno di $x$ su un aperto.
:::

*Dalla liscezza alla submersione.* Vicino a $s = f(x)$ sia $S = V(h) \subseteq \mathbb{C}^m$. Vicino a $x$ sia $X$ dato su $S$ dalle equazioni $f_1, \dots, f_r$ negli $x_1, \dots, x_n$, come nell'@eq:smo-standard. I coefficienti degli $f_i$ sono polinomi nelle coordinate $c \in \mathbb{C}^m$. Puoi quindi considerare gli $f_i$ come polinomi su $\mathbb{C}^m \times \mathbb{C}^n$. La matrice $(\partial f_i/\partial x_j)_{i, j \le r}$ è invertibile in $x$. Per il @thm:implicit-function le equazioni $f_1 = \dots = f_r = 0$ equivalgono, vicino a $x$, a
$$ (x_1, \dots, x_r) = G(c, x_{r + 1}, \dots, x_n) $$
con una funzione liscia $G$. Come in G7, la sua derivata è lineare su $\mathbb{C}$, quindi $G$ è olomorfa. Quindi vicino a $x$ lo spazio $X(\mathbb{C})$ è il prodotto di un aperto di $S(\mathbb{C})$ con un aperto di $\mathbb{C}^{n - r}$, e $f$ è la proiezione. Questa è una submersione (@def:sie-submersion). Per $n = r$ è localmente un isomorfismo olomorfo.

*Dalla submersione alla liscezza.* Questa parte usa solo algebra. Lo spazio tangente di $X(\mathbb{C})$ in $x$ è il duale di $\Omega_{X/\mathbb{C}} \otimes \kappa(x)$. Quindi $f$ è una submersione in $x$ esattamente quando $\Omega_{S/\mathbb{C}} \otimes \kappa(s) \to \Omega_{X/\mathbb{C}} \otimes \kappa(x)$ è iniettiva. Siano $t_1, \dots, t_e$ coordinate étale di $S$ in $s$. Allora i $d(f^\flat(t_i))$ sono indipendenti in $x$. Aggiungi funzioni $g_1, \dots, g_d$ e ottieni coordinate étale di $X$ in $x$ (@thm:smo-etale-local). Quindi vicino a $x$ e $s$ sia $X$ sia $S \times \mathbb{A}^d$ sono étale su $\mathbb{A}^{e + d}$. Per l'@exr:smo-etale-maps il morfismo $(f, g) : X \to S \times \mathbb{A}^d$ è étale. La sua composizione con la proiezione su $S$ è $f$, ed è liscia.

Che cosa abbiamo usato dall'esterno? Da N2 abbiamo usato il teorema delle funzioni implicite per funzioni reali. Dall'analisi complessa abbiamo usato che una funzione liscia con derivata lineare complessa è olomorfa. Da G4 abbiamo usato carte e submersioni. Per il teorema del rango (@thm:sie-rank-theorem) ogni submersione tra varietà è localmente una proiezione. In geometria algebrica un morfismo étale prende il posto della carta (@thm:smo-etale-local), perché gli aperti di Zariski sono troppo grandi per fare da carte.

::: example ex:smo-link-power (L'applicazione potenza)
Il morfismo $z \mapsto z^n$ da $\mathbb{G}_m$ a se stesso è étale su $\mathbb{C}$. Sui punti complessi ogni punto dell'immagine ha un piccolo disco sopra il quale l'applicazione è $n$ copie del disco. Nella topologia di Zariski un aperto non vuoto $U$ dell'immagine ha sempre controimmagine connessa, per ogni $n$, poiché $\mathbb{G}_m$ è irriducibile.
:::

::: check chk:smo-link-g4
1. L'applicazione $(x, y) \mapsto x^2 + y^2$ da $\mathbb{C}^2$ a $\mathbb{C}$ è una submersione in $(1, i)$? Quale curva è la fibra per questo punto?
2. L'applicazione $x \mapsto x^3$ da $\mathbb{R}$ a $\mathbb{R}$ è un omeomorfismo. Come morfismo di $\mathbb{A}^1_{\mathbb{R}}$, $x \mapsto x^3$ è étale in $0$?
:::
