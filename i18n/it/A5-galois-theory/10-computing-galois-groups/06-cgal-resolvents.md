---
title: Risolventi
source: content/A5-galois-theory/10-computing-galois-groups/06-cgal-resolvents.md
source_hash: "5ea5e716"
translator: agent
reviewed_by: ""
---

La radice quadrata del discriminante e la risolvente cubica sono due casi di un'unica idea. Si prende un'espressione polinomiale nelle radici e ci si chiede se il gruppo la fissa. Questa sezione espone l'idea in generale e la applica al quinto grado.

Per $F \in K[x_1, \dots, x_n]$ e $\tau \in S_n$, si scrive $\tau F$ per il polinomio $F(x_{\tau(1)}, \dots, x_{\tau(n)})$. Lo stabilizzatore di $F$ è il sottogruppo $H$ delle $\tau$ tali che $\tau F = F$. Se $\tau' = \tau h$ con $h \in H$, allora $\tau' F = \tau F$, quindi $\tau F$ dipende solo dalla classe laterale $\tau H$.

::: definition def:cgal-resolvent (Polinomio risolvente)
Sia $f \in K[x]$ separabile di grado $n$, con radici $\alpha_1, \dots, \alpha_n$. Sia $F \in K[x_1, \dots, x_n]$ con stabilizzatore $H$ in $S_n$, e siano $\tau_1H, \dots, \tau_mH$ le classi laterali di $H$. Il **polinomio risolvente** di $f$ rispetto a $F$ è
$$ R_F(y) = \prod_{k=1}^m \big(y - (\tau_kF)(\alpha_1, \dots, \alpha_n)\big) , $$
di grado $m = [S_n : H]$.
:::

::: lean def:cgal-resolvent
:::

Ogni $\sigma \in S_n$ permuta le classi laterali $\tau_kH$ per moltiplicazione a sinistra. Quindi i coefficienti di $R_F$ sono polinomi simmetrici nelle $\alpha_i$, e appartengono a $K$ per il @cor:splf-symmetric-roots. Per $F = \delta = \prod_{i<j}(x_i - x_j)$ lo stabilizzatore è $A_n$, le classi laterali danno $\pm\delta$, e $R_F = y^2 - \delta^2$, cioè $y^2 - \Delta$ per $f$ monico. Per $F = x_1x_2 + x_3x_4$ lo stabilizzatore è il gruppo $D_4$ della @sec:cgal-quartics, e $R_F$ è la risolvente cubica.

::: proposition prop:cgal-resolvent-root (Che cosa dice una radice razionale di una risolvente) {lean="none: the statement needs the action of the group of f on the roots in a fixed order, and the proof is left to a later pass"}
Nella @def:cgal-resolvent, sia $G \leq S_n$ il gruppo di $f$, che agisce con $\sigma(\alpha_i) = \alpha_{\sigma(i)}$.

1. Se $G \subseteq \tau H\tau^{-1}$ per un certo $\tau \in S_n$, allora $(\tau F)(\alpha)$ è una radice di $R_F$ in $K$.
2. Se $R_F$ ha una radice $(\tau F)(\alpha)$ in $K$ che è radice semplice, allora $G \subseteq \tau H\tau^{-1}$.
:::

::: proof
Per $\sigma \in G$, applicando $\sigma$ a $(\tau F)(\alpha) = F(\alpha_{\tau(1)}, \dots, \alpha_{\tau(n)})$ si ottiene $F(\alpha_{\sigma\tau(1)}, \dots, \alpha_{\sigma\tau(n)}) = (\sigma\tau F)(\alpha)$.

1. Se $\sigma = \tau h\tau^{-1}$ con $h \in H$, allora $\sigma\tau = \tau h$ appartiene a $\tau H$, e $\sigma$ fissa $(\tau F)(\alpha)$. Quindi $G$ fissa questo elemento, che appartiene a $K$ per il @thm:ftgt-galois-equiv.
2. Sia $c = (\tau F)(\alpha) \in K$. Ogni $\sigma \in G$ fissa $c$, quindi $(\sigma\tau F)(\alpha) = c$. È la radice di $R_F$ che corrisponde alla classe laterale $\sigma\tau H$. Poiché $c$ è una radice semplice, una sola classe laterale la produce, quindi $\sigma\tau H = \tau H$ e $\tau^{-1}\sigma\tau \in H$.
:::

Il punto 2 richiede una radice semplice. Se $R_F$ ha una radice multipla, si cambiano le radici: si pone $\beta_i = T(\alpha_i)$ per un opportuno $T \in K[x]$ tale che le $\beta_i$ siano distinte. Allora $\sigma(\beta_i) = \beta_{\sigma(i)}$ per $\sigma \in G$, quindi la proposizione si applica anche alle $\beta_i$. In pratica un $T$ scelto a caso rende separabile la nuova risolvente.

## Il quinto grado e il gruppo di ordine 20

Numeriamo le radici di un polinomio di quinto grado con $\mathbb{Z}/5$, come $\alpha_0, \dots, \alpha_4$. Il Capitolo 8 ha incontrato il gruppo $F_{20}$ delle applicazioni $k \mapsto ak + b$ di $\mathbb{Z}/5$ con $a \neq 0$, come gruppo di $x^5 - 2$ (@prop:kumm-x5-minus-2). È risolubile: le traslazioni $k \mapsto k + b$ formano un sottogruppo normale $C_5$ con quoziente $(\mathbb{Z}/5)^\times \cong C_4$. Il suo sottogruppo $D_5$ delle applicazioni $k \mapsto \pm k + b$ ha ordine 10.

::: proposition prop:cgal-quintic-f20 (I gruppi transitivi risolubili di grado 5) {lean="none: the statement needs the transitive subgroups of S_5 and Galois's criterion in both directions, which are not in Mathlib"}
Un sottogruppo transitivo di $S_5$ diverso da $A_5$ e $S_5$ è contenuto in un coniugato di $F_{20}$. In particolare, un polinomio irriducibile di quinto grado su un campo di caratteristica 0 è risolubile per radicali esattamente quando il suo gruppo è contenuto in un coniugato di $F_{20}$.
:::

::: proof
Sia $G$ transitivo. Allora 5 divide $\lvert G\rvert$, quindi $G$ contiene un sottogruppo $P$ di ordine 5, generato da un 5-ciclo. Supponiamo dapprima che $P$ sia normale in $G$. Numeriamo le radici in modo che $P$ sia generato da $k \mapsto k + 1$. Per $\sigma \in G$, $\sigma(k + 1) = \sigma(k) + a$ per un certo $a \neq 0$, poiché $\sigma P\sigma^{-1} = P$. Quindi $\sigma(k) = ak + \sigma(0)$, e $\sigma \in F_{20}$.

Supponiamo ora che $P$ non sia normale. Il numero di 5-sottogruppi di Sylow di $G$ divide $\lvert G\rvert / 5$, che divide $24$, ed è congruente a $1 \bmod 5$ (@thm:syl-third). Quindi è 6, e $6 \cdot 5$ divide $\lvert G\rvert$. Allora $\lvert G\rvert$ è 30, 60 oppure 120. Un sottogruppo di indice 2 in $S_5$ è $A_5$ (@cor:alt-normal-sn), e il gruppo intero è $S_5$. Un sottogruppo $G$ di ordine 30 avrebbe 4 classi laterali, e $S_5$ che agisce su di esse darebbe un omomorfismo in $S_4$. Il suo kernel è contenuto in $G$ e ha ordine almeno $120/24 = 5$, quindi sarebbe un sottogruppo normale di $S_5$ diverso da $1$, $A_5$ e $S_5$, in contraddizione con il @cor:alt-normal-sn. Lo stesso ragionamento con 3 classi laterali e $S_3$ mostra che $S_5$ non ha alcun sottogruppo di ordine 40.

Per l'ultima affermazione: $A_5$ è semplice e non abeliano (@thm:alt-a5-simple), quindi $A_5$ e $S_5$ non sono risolubili. I sottogruppi di $F_{20}$, che è risolubile, sono risolubili. Il criterio di Galois (@thm:kumm-criterion) completa la dimostrazione.
:::

Una risolvente rileva $F_{20}$. Sia
$$ s_1 = \sum_{k \in \mathbb{Z}/5} x_kx_{k+1}, \qquad s_2 = \sum_{k \in \mathbb{Z}/5} x_kx_{k+2}, \qquad F = (s_1 - s_2)^2 . $$
Un'applicazione $k \mapsto ak + b$ con $a = \pm 1$ conserva le coppie a distanza 1, quindi fissa $s_1$ e $s_2$. Con $a = \pm 2$ scambia la distanza 1 con la distanza 2, quindi scambia $s_1$ e $s_2$. Dunque $F_{20}$ fissa $F$. Lo stabilizzatore di $F$ è allora $F_{20}$ oppure $S_5$, poiché nessun sottogruppo sta strettamente tra i due. Un sottogruppo intermedio avrebbe ordine 40 o 60, e la dimostrazione sopra esclude 40, mentre l'unico sottogruppo di ordine 60 è $A_5$, che non contiene il 4-ciclo $k \mapsto 2k$. Inoltre $F$ non è simmetrica: vale $25$ in $(1, 2, 3, 0, 0)$ e $1$ in $(1, 0, 3, 2, 0)$. Quindi lo stabilizzatore è $F_{20}$ e $R_F$ ha grado 6.

::: proposition prop:cgal-sextic-resolvent (La risolvente di sesto grado) {lean="none: the statement rests on the transitive subgroups of S_5 and on Galois's criterion in both directions, which are not in Mathlib"}
Sia $f \in K[x]$ un polinomio irriducibile di quinto grado su un campo di caratteristica 0, e sia $R_F$ la sua risolvente rispetto al polinomio $F$ qui sopra, la *risolvente di sesto grado*. Se $f$ è risolubile per radicali, allora $R_F$ ha una radice in $K$. Se $R_F$ ha una radice semplice in $K$, allora $f$ è risolubile per radicali.
:::

::: proof
Basta combinare la @prop:cgal-quintic-f20 con i due punti della @prop:cgal-resolvent-root, per $H = F_{20}$.
:::

::: example ex:cgal-sextic-four (Quattro polinomi di quinto grado)
I coefficienti di $R_F$ sono interi, poiché $F$ ha coefficienti interi e $f$ è monico in $\mathbb{Z}[x]$. Quelli della tabella sono calcolati dalle radici con 80 cifre e poi arrotondati.

| $f$ | $\Delta(f)$ | $R_F$ | gruppo |
| --- | --- | --- | --- |
| $x^5 - 2$ | $2^4 \cdot 5^5$ | $y(y^5 - 51200000)$ | $F_{20}$ |
| $x^5 - 5x + 12$ | $8000^2$ | $(y - 100)\,g(y)$ | $D_5$ |
| $x^5 + x^4 - 4x^3 - 3x^2 + 3x + 1$ | $121^2$ | $y\,h(y)$ | $C_5$ |
| $x^5 - 4x + 2$ | $-2^4 \cdot 13259$ | irriducibile | $S_5$ |

Qui $g$ e $h$ sono polinomi di grado cinque privi delle radici $100$ e $0$. Per $x^5 - 4x + 2$,
$$ R_F = y^6 + 160y^5 + 14080y^4 + 573440y^3 + 11468800y^2 + 59949056y + 419430400 , $$
che non ha radici razionali, quindi $x^5 - 4x + 2$ non è risolubile per radicali.
:::

Nelle righe centrali il discriminante è un quadrato, quindi $G$ è contenuto in un coniugato di $F_{20} \cap A_5$. Questo è il gruppo diedrale $D_5$. I suoi sottogruppi transitivi sono $D_5$ e $C_5$. Per $x^5 - 5x + 12$, lo schema modulo 3 è $1\,2\,2$, quindi $G$ contiene un elemento di ordine 2, e $G = D_5$. Il terzo polinomio ha la radice $2\cos(2\pi/11)$, e il suo campo di spezzamento è il sottocampo reale di $\mathbb{Q}(\zeta_{11})$, di grado 5. Quindi il suo gruppo è $C_5$, e i suoi schemi sono solo $1^5$ e $5$.

Il metodo si generalizza. Il metodo di Stauduhar scende lungo il reticolo dei sottogruppi transitivi di $S_n$. A ogni passo calcola una risolvente rispetto a un sottogruppo massimale e controlla se ha radici, conoscendo le radici di $f$ con precisione elevata. I sistemi di algebra computerizzata usano raffinamenti di questo metodo, insieme al teorema di Dedekind.

::: check chk:cgal-resolvents
1. Quale sottogruppo di $S_4$ è lo stabilizzatore di $F = x_1 + x_2$, e qual è il grado di $R_F$?
2. La risolvente $R_F$ del punto 1 può avere una radice razionale semplice quando $f$ è un polinomio irriducibile di quarto grado?
3. Perché $F_{20} \cap A_5$ è uguale a $D_5$?
:::
