---
title: Soluzioni
source: content/A8-representations-of-finite-groups/04-character-tables/solutions.md
source_hash: "26c0b0b4"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ctab-opening
1. $\frac{1}{24}(1 \cdot 2 \cdot 3 + 6 \cdot 0 \cdot 1 + 3 \cdot 2 \cdot (-1) + 8 \cdot (-1) \cdot 0 + 6 \cdot 0 \cdot (-1)) = \frac{1}{24}(6 - 6) = 0$.
2. $\chi_2$ vale $0$ nelle due classi in cui $\operatorname{sgn}$ vale $-1$, e $\operatorname{sgn}$ vale $1$ in tutte le altre. Quindi il prodotto è uguale a $\chi_2$ in ogni classe.
3. Le righe $1$, $\operatorname{sgn}$ e $\chi_2$, con i valori $1, 1, 2$. Le righe $\chi_3$ e $\chi_3'$ vi assumono il valore $-1$.
:::

::: answer chk:ctab-columns
1. $1 + 1 + 0 + 1 + 1 = 4$. Il centralizzatore contiene $\langle (1\ 2\ 3\ 4) \rangle$, che ha $4$ elementi, quindi è questo gruppo ciclico.
2. La prima colonna dà $|G| = \sum_\chi \chi(1)^2$ e ci sono $r$ termini, ciascuno almeno $1$. Tutti i gradi sono $1$ esattamente quando $|G| = r$, cioè quando ogni classe ha un solo elemento, cioè quando $G$ è abeliano.
3. Cinque quadrati la cui somma è $8$, con il grado banale $1$ tra essi. Il gruppo non è abeliano, altrimenti avrebbe $8$ classi. Quindi non tutti i gradi sono $1$ e l'unica scelta è $1, 1, 1, 1, 2$.
:::

::: answer chk:ctab-kernels
1. $\operatorname{sgn} \cdot \chi_2 = \chi_2$, quindi il nucleo è $V_4$.
2. Le righe il cui nucleo contiene $V_4$: $1$, $\operatorname{sgn}$ e $\chi_2$. Danno la tabella di $S_3$.
3. Sia $\rho$ fedele e irriducibile. Ciascun $g \in Z(G)$ agisce come uno scalare $c(g)$ per il @cor:rgal-center-scalar, e $g \mapsto c(g)$ è un omomorfismo $Z(G) \to \mathbb{C}^\times$. È iniettivo poiché $\rho$ è fedele. Un sottogruppo finito di $\mathbb{C}^\times$ è ciclico, quindi $Z(G)$ è ciclico.
:::

::: answer chk:ctab-small
1. Per $n = 8$ ci sono $8/2 + 3 = 7$ classi, i quattro caratteri lineari, e $\psi_1, \psi_2, \psi_3$ di grado $2$. Infatti $4 + 3 \cdot 4 = 16$.
2. Con $g = (u, v)$, $u$ di ordine $2$ e $v$ di ordine $3$, i caratteri $\lambda \times \mu$ della @prop:ctab-direct-product mandano $g$ in una radice sesta dell'unità, e le sei scelte danno le sei radici seste. Quindi sono i caratteri $\chi_j$ per $\zeta = e^{2\pi i/6}$, in qualche ordine.
3. I $3$-cicli. La colonna di $(1\ 2\ 3)$ è $1, \omega, \omega^2, 0$, che non è reale. Le altre colonne sono reali, e l'identità e i prodotti di due trasposizioni sono inversi di sé stessi.
:::

::: answer chk:ctab-a5
1. $\frac{1}{60}(9 + 15 + 0 + 12\varphi(1 - \varphi) + 12(1 - \varphi)\varphi)$. Poiché $\varphi(1 - \varphi) = \varphi - \varphi^2 = -1$, si ottiene $\frac{1}{60}(24 - 24) = 0$.
2. $1 + \varphi^2 + (1 - \varphi)^2 + 1 + 0 = 1 + 3 + 1 = 5$. Il centralizzatore è $\langle (1\ 2\ 3\ 4\ 5) \rangle$.
3. $A_4$ è lo stabilizzatore di $5$. Le sue classi $1$, $(1\ 2\ 3)$, $(1\ 2)(3\ 4)$, $(1\ 3\ 2)$ appartengono alle classi di $A_5$ con i valori $3, 0, -1, 0$. Questo è $\psi$.
:::

::: answer chk:ctab-class-algebra
1. La somma di $\chi(t)^2\overline{\chi(1)}/\chi(1)$ sulle tre righe è $1 + 1 + 0 = 2$, quindi $a_{tt1} = \frac{9}{6} \cdot 2 = 3$. Infatti $xy = 1$ con trasposizioni significa $y = x$, e ci sono tre scelte.
2. Un prodotto di due trasposizioni è pari, mentre $(1\ 2\ 3\ 4)$ è dispari. La formula dà anche $0$.
3. $A_4$ ha $4$ classi, quindi $4 \cdot 12 = 48$ coppie.
:::

::: answer chk:ctab-dixon
1. Parte 2 dell'elenco nella Sezione 4.7: $(M_iw^\chi)_j = w^\chi_iw^\chi_j$. Quindi $M_iw^\chi = w^\chi_iw^\chi$.
2. Gli ordini degli elementi sono $1, 2, 3, 5$, quindi $e = 30$. Inoltre $31 \equiv 1 \pmod{30}$, $31$ è primo e $31^2 = 961 > 240$.
3. $s = 1 + \frac{4}{6} + \frac{1}{3} + 0 + \frac{4}{6} = \frac{8}{3}$, quindi $\chi(1)^2 = 24 \cdot \frac{3}{8} = 9$ e $\chi(1) = 3$. La riga è $3, 1, -1, 0, -1$, che è $\chi_3$.
:::

::: answer chk:ctab-limits
1. Due, le righe di grado $1$. Quindi $|G : G'| = 2$ e $|G'| = 24$. Infatti $G' = \mathrm{SL}_2(\mathbb{F}_3)$.
2. $1 \subset V_4 \subset A_4$, con fattori di ordini $4$ e $3$.
3. No. $D_4$ ha $2$ elementi di ordine $4$ e $Q_8$ ne ha $6$, e le tabelle sono uguali.
:::

## Esercizi

::: solution exr:ctab-klein
Sia $C_2 \times C_2 = \{1, a, b, ab\}$. I caratteri di $C_2$ sono $1$ e $\varepsilon$ con $\varepsilon(\text{generatore}) = -1$, quindi i prodotti danno la seguente tabella.

| | $1$ | $a$ | $b$ | $ab$ |
|---|---|---|---|---|
| $1 \times 1$ | $1$ | $1$ | $1$ | $1$ |
| $\varepsilon \times 1$ | $1$ | $-1$ | $1$ | $-1$ |
| $1 \times \varepsilon$ | $1$ | $1$ | $-1$ | $-1$ |
| $\varepsilon \times \varepsilon$ | $1$ | $-1$ | $-1$ | $1$ |

Ogni classe ha un elemento. Due righe diverse coincidono in due punti e differiscono in altri due, quindi il loro prodotto scalare è $\frac{1}{4}(1 + 1 - 1 - 1) = 0$, e ogni riga ha norma $1$. Lo stesso vale per le colonne, e ogni colonna ha somma dei quadrati $4 = |C_G(g)|$. I nuclei sono $G$, $\{1, b\}$, $\{1, a\}$ e $\{1, ab\}$. Le loro intersezioni aggiungono $1$. Quindi i sottogruppi normali sono $1$, i tre sottogruppi di ordine $2$ e $G$. Questi sono tutti i sottogruppi, come ci si aspetta per un gruppo abeliano.
:::

::: solution exr:ctab-centralizers
Per $D_5$, con $\varphi^2 = \varphi + 1$ e $(\varphi - 1)^2 = 2 - \varphi$: la colonna di $1$ dà $1 + 1 + 4 + 4 = 10$. La colonna di $r$ dà $1 + 1 + (2 - \varphi) + (\varphi + 1) = 5$, e lo stesso vale per la colonna di $r^2$. La colonna di $s$ dà $1 + 1 = 2$. Le dimensioni delle classi sono $10/10, 10/5, 10/5, 10/2 = 1, 2, 2, 5$.

Per $A_4$: la colonna di $1$ dà $1 + 1 + 1 + 9 = 12$. Le colonne di $(1\ 2\ 3)$ e $(1\ 3\ 2)$ danno $1 + |\omega|^2 + |\omega^2|^2 + 0 = 3$. La colonna di $(1\ 2)(3\ 4)$ dà $1 + 1 + 1 + 1 = 4$. Nell'ordine delle colonne $1, (1\ 2\ 3), (1\ 2)(3\ 4), (1\ 3\ 2)$ della @fig:ctab-a4 le dimensioni delle classi sono $1, 4, 3, 4$.
:::

::: solution exr:ctab-s3-last-row
Il grado è $\psi(1)$ con $\psi(1)^2 = 6 - 1 - 1$, quindi $\psi(1) = 2$. In una trasposizione $t$, $\psi(t) = -\frac{1}{2}(1 \cdot 1 + 1 \cdot (-1)) = 0$. In un $3$-ciclo $c$, $\psi(c) = -\frac{1}{2}(1 + 1) = -1$. Quindi l'ultima riga è $2, 0, -1$.
:::

::: solution exr:ctab-a4-kernels
La riga $1$ ha nucleo $A_4$. Le righe $\chi_2$ e $\chi_3$ assumono il valore $1$ solo in $1$ e in $(1\ 2)(3\ 4)$, poiché $\omega \ne 1$. Quindi il loro nucleo è $V_4$. La riga $\psi = 3, 0, -1, 0$ assume il valore $3$ solo in $1$, quindi è fedele. Le intersezioni danno $A_4$, $V_4$ e $1$, e questi sono tutti i sottogruppi normali. I caratteri lineari sono $1, \chi_2, \chi_3$, quindi $A_4' = V_4$ di indice $3$. La riga $\psi$ ha $|\psi(g)| = 3$ solo in $g = 1$, quindi $Z(A_4) = 1$ per la @prop:ctab-centre.
:::

::: solution exr:ctab-column-proof
1. $\langle \delta_C, \chi \rangle = \frac{1}{|G|}\sum_{x \in C}\overline{\chi(x)} = |C|\,\overline{\chi(h)}/|G|$.
2. I caratteri irriducibili costituiscono una base ortonormale delle funzioni di classe, quindi $\delta_C = \sum_\chi \langle \delta_C, \chi \rangle\chi$. In $g$ si ottiene
$$ \delta_C(g) = \frac{|C|}{|G|}\sum_\chi \overline{\chi(h)}\chi(g) . $$
Dunque $\sum_\chi \chi(g)\overline{\chi(h)}$ vale $|G|/|C| = |C_G(h)|$ se $g \in C$, e $0$ altrimenti. Se $g \in C$, allora $|C_G(h)| = |C_G(g)|$.
:::

::: solution exr:ctab-kernel-proof
1. Per il punto 4 della @prop:chor-basic, $|\chi(g)| = \chi(1)$ esattamente quando $\rho(g)$ è uno scalare. L'insieme dei $g$ con $\rho(g)$ scalare è chiuso rispetto ai prodotti e agli inversi, ed è chiuso rispetto al coniugio, poiché $\rho(hgh^{-1}) = \rho(h)cI\rho(h)^{-1} = cI$. Contiene $\ker\chi = \ker\rho$, dove lo scalare è $1$.
2. Scriviamo $\rho(g) = c(g)I$ per $g \in Z(\chi)$. Allora $c: Z(\chi) \to \mathbb{C}^\times$ è un omomorfismo con nucleo $\ker\chi$. Quindi $Z(\chi)/\ker\chi$ è isomorfo a un sottogruppo finito di $\mathbb{C}^\times$, che è ciclico.
3. Per $D_4$, $\psi = 2, -2, 0, 0, 0$, quindi $Z(\psi) = \{1, r^2\}$ e $\ker\psi = 1$. Per $A_4$, $\psi = 3, 0, -1, 0$, quindi $Z(\psi) = \ker\psi = 1$.
:::

::: solution exr:ctab-direct-product-proof
Come nella dimostrazione della @prop:ctab-direct-product, $\chi \times \psi$ è il carattere di $V \otimes W$, e il prodotto scalare si scompone in $\langle \chi, \chi' \rangle\langle \psi, \psi' \rangle$. Quindi i caratteri $\chi \times \psi$ sono ortonormali, dunque irriducibili e a due a due distinti. I loro gradi soddisfano
$$ \sum_{\chi, \psi}(\chi(1)\psi(1))^2 = \Big(\sum_\chi \chi(1)^2\Big)\Big(\sum_\psi \psi(1)^2\Big) = |G||H| . $$
Per il @cor:chor-sum-squares i quadrati dei gradi di tutti i caratteri irriducibili di $G \times H$ sommano a $|G||H|$. Un ulteriore carattere irriducibile aggiungerebbe un quadrato positivo, quindi non ce ne sono.

Per $C_2 \times S_3$ i gradi sono $1, 1, 2$ due volte, cioè $1, 1, 1, 1, 2, 2$. Per $S_3 \times S_3$ sono i prodotti di $1, 1, 2$ con $1, 1, 2$: $1, 1, 1, 1, 2, 2, 2, 2, 4$, e $4 + 16 + 16 = 36$.
:::

::: solution exr:ctab-d5
1. Con le dimensioni $1, 2, 2, 5$: $\langle \psi_1, \psi_1 \rangle = \frac{1}{10}(4 + 2(2 - \varphi) + 2(\varphi + 1)) = \frac{1}{10} \cdot 10 = 1$, e lo stesso vale per $\psi_2$. Inoltre $\langle \psi_1, \psi_2 \rangle = \frac{1}{10}(4 + 2(\varphi - 1)(-\varphi) + 2(-\varphi)(\varphi - 1)) = \frac{1}{10}(4 - 4(\varphi^2 - \varphi)) = 0$.
2. $\psi_1^2 = 4, 2 - \varphi, \varphi + 1, 0$. La somma $\chi_1 + \chi_2 + \psi_2$ è $1 + 1 + 2 = 4$ in $1$, $2 - \varphi$ in $r$, $1 + 1 + \varphi - 1 = \varphi + 1$ in $r^2$, e $1 - 1 + 0 = 0$ in $s$.
3. I nuclei sono $D_5$ per $\chi_1$, $\langle r \rangle$ per $\chi_2$, e $1$ per $\psi_1$ e $\psi_2$, poiché $\varphi - 1 \ne 2$ e $-\varphi \ne 2$. Quindi i sottogruppi normali sono $1$, $\langle r \rangle$ e $D_5$.
:::

::: solution exr:ctab-commuting-proof
1. Per l'azione per coniugio, i punti fissi di $g$ sono $C_G(g)$ e le orbite sono le classi. Il lemma di Burnside dà $k = \frac{1}{|G|}\sum_g |C_G(g)|$. La somma conta le coppie $(g, x)$ con $gx = xg$, quindi vale $k|G|$.
2. Se $G/Z(G) = \langle xZ(G) \rangle$, allora ogni elemento è della forma $x^az$ con $z$ centrale, e due elementi di questa forma commutano. Quindi $G$ sarebbe abeliano. Perciò $G/Z(G)$ non è ciclico. Il centro fornisce $|Z(G)|$ classi di dimensione $1$. Ogni altra classe ha dimensione almeno $2$, quindi ce ne sono al più $(|G| - |Z(G)|)/2$, e $k \le (|G| + |Z(G)|)/2$.
3. Un gruppo di ordine $1$, $2$ o $3$ è ciclico, quindi $|G/Z(G)| \ge 4$ e $|Z(G)| \le |G|/4$. La probabilità è $k|G|/|G|^2 = k/|G| \le \frac{1}{2}(1 + \frac{1}{4}) = \frac{5}{8}$. Per $D_4$, $k = 5$ e $|G| = 8$.
:::

::: solution exr:ctab-s4-products
1. Con $|C_t| = 6$, il fattore è $36/24 = 3/2$. Le somme $\sum_\chi \chi(t)^2\overline{\chi(g)}/\chi(1)$ lungo le cinque righe sono: per $g = 1$, $1 + 1 + 0 + 1 + 1 = 4$; per $(1\ 2)(3\ 4)$, $1 + 1 + 0 - \frac{1}{3} - \frac{1}{3} = \frac{4}{3}$; per $(1\ 2\ 3)$, $1 + 1 + 0 + 0 + 0 = 2$; per $(1\ 2)$ e per $(1\ 2\ 3\ 4)$, $0$, poiché i termini si annullano a coppie. Quindi $z_tz_t = 6z_1 + 2z_{(1\,2)(3\,4)} + 3z_{(1\,2\,3)}$.
2. Dei $36$ prodotti, $6$ sono del tipo $x \cdot x = 1$. Due trasposizioni con un punto in comune danno un $3$-ciclo, e ci sono $24$ coppie ordinate di questo tipo, $3$ per ciascuno degli $8$ $3$-cicli. Due trasposizioni con punti disgiunti danno uno dei $3$ prodotti di due trasposizioni, con $6$ coppie ordinate, $2$ per ciascuno. Infatti $6 + 24 + 6 = 36$.
3. Il fattore è $6 \cdot 8/24 = 2$, e la somma è $1 + (-1)(1)(-1) + 0 + 0 + 0 = 2$ su $\chi(t)\chi(c)\overline{\chi((1\,2\,3\,4))}/\chi(1)$. Quindi ci sono $4$ coppie. Con $x = (a\ b)$, $y = x(1\ 2\ 3\ 4)$ deve essere un $3$-ciclo, il che accade quando $a, b$ sono adiacenti nel ciclo: $x = (1\ 2), (2\ 3), (3\ 4), (1\ 4)$.
:::

::: solution exr:ctab-gl2f3-compute
Il file di test costruisce il gruppo con `groups.Book()` e `characters.ClassesOf` ne calcola le classi. Mettiamo le classi nell'ordine $1$; $8$ di ordine $3$; $12$ di ordine $2$; $6$ di ordine $8$; $6$ di ordine $4$; altre $6$ di ordine $8$; $8$ di ordine $6$; e $-I$. `Table` restituisce queste righe, qui riordinate per mettere per primi i cinque sollevamenti, e `Check` dà esito positivo.

| | $1$ | $3$ | $2$ | $8$ | $4$ | $8'$ | $6$ | $-I$ |
|---|---|---|---|---|---|---|---|---|
| dimensione | $1$ | $8$ | $12$ | $6$ | $6$ | $6$ | $8$ | $1$ |
| | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ |
| | $1$ | $1$ | $-1$ | $-1$ | $1$ | $-1$ | $1$ | $1$ |
| | $2$ | $-1$ | $0$ | $0$ | $2$ | $0$ | $-1$ | $2$ |
| | $3$ | $0$ | $1$ | $-1$ | $-1$ | $-1$ | $0$ | $3$ |
| | $3$ | $0$ | $-1$ | $1$ | $-1$ | $1$ | $0$ | $3$ |
| | $2$ | $-1$ | $0$ | $-i\sqrt{2}$ | $0$ | $i\sqrt{2}$ | $1$ | $-2$ |
| | $2$ | $-1$ | $0$ | $i\sqrt{2}$ | $0$ | $-i\sqrt{2}$ | $1$ | $-2$ |
| | $4$ | $1$ | $0$ | $0$ | $0$ | $0$ | $-1$ | $-4$ |

Le prime cinque righe assumono in $-I$ il valore del grado, quindi sono sollevamenti da $S_4$. Con l'applicazione $\mathrm{GL}_2(\mathbb{F}_3) \to S_4$, le classi di ordine $3$ e $6$ vanno nei $3$-cicli, e i $12$ elementi di ordine $2$ vanno nelle trasposizioni. Gli elementi di ordine $4$ vanno nella classe di $(1\ 2)(3\ 4)$, ed entrambe le classi di ordine $8$ vanno nei $4$-cicli. Così le cinque righe sono $1$, $\operatorname{sgn}$, $\chi_2$, $\chi_3$ e $\chi_3'$. Il valore $i\sqrt{2} = \zeta_8 + \zeta_8^3$ compare nelle due righe fedeli di grado $2$, sugli elementi di ordine $8$. Con $e = 24$ il programma lo dà come $\zeta_{24}^3 + \zeta_{24}^9$.
:::

::: solution exr:ctab-lean-commuting
```lean
import Mathlib

example (G : Type*) [Group G] [Finite G] :
    Nat.card {p : G × G // Commute p.1 p.2} = Nat.card (ConjClasses G) * Nat.card G :=
  card_comm_eq_card_conjClasses_mul_card G
```
Il lemma di Mathlib è proprio l'enunciato. La sua dimostrazione è quella dell'@exr:ctab-commuting-proof: conta le coppie come somma degli ordini dei centralizzatori e applica il lemma di Burnside all'azione per coniugio, le cui orbite sono le classi.
:::

::: solution exr:ctab-normal-proof
1. Per la @prop:ctab-lift, $\operatorname{Irr}(G \mid N)$ è in biiezione con $\operatorname{Irr}(G/N)$, con gli stessi gradi. Per il @cor:chor-sum-squares applicato a $G/N$, i quadrati sommano a $|G/N|$.
2. Nella stessa biiezione, $\theta_N$ è il sollevamento di $\sum_{\psi}\psi(1)\psi$ su $\operatorname{Irr}(G/N)$. Per il @cor:chor-regular questo è il carattere regolare di $G/N$. Vale $|G/N|$ sulla classe laterale $N$ e $0$ altrove. Quindi $\theta_N(g)$ vale $|G : N|$ per $g \in N$ e $0$ altrimenti.
3. Per il punto 2, $\ker\theta_N = \{g : \theta_N(g) = \theta_N(1)\} = N$. Per il punto 2 della @prop:ctab-kernel, $\ker\theta_N$ è l'intersezione dei nuclei dei $\chi \in \operatorname{Irr}(G \mid N)$.
:::

::: solution exr:ctab-class-constants-proof
1. Sia $z_t$ la somma di classe di $C_t$. Il coefficiente di $g$ in $z_1z_2\cdots z_m$ è $N(g)$. Il prodotto è centrale, quindi $N$ è costante sulle classi, e $z_1\cdots z_m = \sum_k N(g_k)z_k$. Applichiamo il carattere centrale $\omega_\chi$:
$$ \prod_{t=1}^{m}\frac{|C_t|\chi(h_t)}{\chi(1)} = \sum_k N(g_k)\frac{|C_k|\chi(g_k)}{\chi(1)} . $$
Moltiplichiamo per $\chi(1)\overline{\chi(g)}$ e sommiamo su $\chi$. Per il @thm:ctab-column-orthogonality il secondo membro diventa $N(g)|G|$. Dividendo per $|G|$ si ottiene la formula.
2. Per $m = 1$, $N(g)$ vale $1$ se $g \in C_1$ e $0$ altrimenti. La formula dice $N(g) = \frac{|C_1|}{|G|}\sum_\chi \chi(h_1)\overline{\chi(g)}$, che è l'ortogonalità delle colonne.
3. Prendiamo $m = 3$, $g = 1$ e le classi di dimensioni $15$, $20$, $12$. La somma $\sum_\chi \chi(h_1)\chi(h_2)\chi(h_3)/\chi(1)$ vale $1$ dalla riga banale. Per $\chi_3$ e $\chi_3'$ il fattore $\chi(h_2) = 0$, per $\chi_4$ il fattore $\chi(h_1) = 0$, e per $\chi_5$ il fattore $\chi(h_3) = 0$. Quindi si hanno $\frac{15 \cdot 20 \cdot 12}{60} \cdot 1 = 60$ terne.
:::

::: solution exr:ctab-sl2f3
1. $|\mathrm{GL}_2(\mathbb{F}_3)| = (9 - 1)(9 - 3) = 48$, e il determinante lo manda su $\mathbb{F}_3^\times$ di ordine $2$, quindi $|G| = 24$. Se $A^2 = I$, allora $A$ è diagonalizzabile con autovalori $\pm 1$, poiché $x^2 - 1$ ha due radici distinte. Il determinante $1$ impone autovalori uguali, quindi $A = \pm I$. Il gruppo agisce sulle quattro rette per $0$. Il nucleo è formato dagli scalari di determinante $1$, cioè $\{\pm I\}$. Quindi l'immagine ha ordine $12$. Un sottogruppo $H$ di indice $2$ in $S_4$ è normale e contiene ogni quadrato. Ogni $3$-ciclo è il quadrato di un $3$-ciclo, e i $3$-cicli generano $A_4$. Quindi $H = A_4$.
2. $ab = \begin{pmatrix} -1 & 1 \\ 1 & 1 \end{pmatrix}$, $a^{-1} = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ e $b^2 = -I$, quindi $b^{-1} = -b$. Allora $aba^{-1} = \begin{pmatrix} -1 & -1 \\ -1 & 1 \end{pmatrix} = -b$, e $aba^{-1}b^{-1} = (-b)(-b) = b^2 = -I$.
3. I quattro caratteri di $A_4$ si sollevano a caratteri di gradi $1, 1, 1, 3$, con $-I$ nei loro nuclei. Ogni carattere lineare ha $G'$ nel nucleo, e $-I \in G'$ per il punto 2. Quindi ogni carattere lineare è uno di questi sollevamenti. Gli altri tre caratteri hanno grado almeno $2$, e i loro quadrati sommano a $24 - 12 = 12$. Se un grado fosse $3$ o più, gli altri due quadrati sommerebbero al più a $3$, ma ciascuno è almeno $4$. Quindi i gradi sono $2, 2, 2$.
:::

::: solution exr:ctab-three-classes
1. Per la @prop:act-class-size le classi hanno dimensioni $1$, $|G|/c_2$ e $|G|/c_3$. La loro somma è $|G|$. Dividiamo per $|G|$.
2. Sia $n = |G|$ e $c_2 \le c_3$. Il caso $c_2 = 1$ è impossibile, poiché allora $1/n + 1/c_3 = 0$. Se $c_2 \ge 4$, allora $1/n \ge 1/2$, quindi $n \le 2 < c_2$, il che è impossibile. Se $c_2 = 3$, allora $1/n + 1/c_3 = 2/3$ con $c_3 \ge 3$, quindi $1/n \ge 1/3$ e $n = c_3 = 3$. Se $c_2 = 2$, allora $1/c_3 = 1/2 - 1/n$, quindi $c_3 = 2n/(n - 2)$. Allora $n - 2$ divide $2n$ e quindi divide $4$, e $n = 3, 4, 6$. Qui $n = 3$ dà $c_3 = 6 > n$. Quindi le soluzioni sono $(n; c_2, c_3) = (3; 3, 3), (4; 2, 4), (6; 2, 3)$.
3. Un gruppo di ordine $4$ è abeliano e ha $4$ classi, quindi $n = 4$ è escluso. Un gruppo di ordine $3$ è $C_3$. Per $n = 6$ le dimensioni delle classi sono $1, 3, 2$, quindi $G$ non è abeliano. Esiste un elemento $s$ di ordine $2$ per il teorema di Cauchy. Il suo centralizzatore contiene $\langle s \rangle$, quindi il suo ordine è pari ed è $2$. Quindi la classe di $s$ ha $3$ elementi e $\langle s \rangle$ non è normale. L'azione di $G$ sulle $3$ classi laterali di $\langle s \rangle$ ha un nucleo normale contenuto in $\langle s \rangle$, quindi uguale a $1$. Quindi $G$ si immerge in $S_3$ e $G \cong S_3$.
:::

::: solution exr:ctab-burnside-method
1. Nella base $1, r^2, r, s, rs$ delle classi,
$$ M_r = \begin{pmatrix} 0 & 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 & 0 \\ 2 & 2 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 2 \\ 0 & 0 & 0 & 2 & 0 \end{pmatrix}, \qquad M_s = \begin{pmatrix} 0 & 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 0 & 2 \\ 2 & 2 & 0 & 0 & 0 \\ 0 & 0 & 2 & 0 & 0 \end{pmatrix} . $$
Per esempio, la riga di $r$ in $M_r$ dice $z_rz_r = 2z_1 + 2z_{r^2}$, poiché $r^2 = (r^3)^2$ e $rr^3 = r^3r = 1$.
2. I vettori $w = (1, 1, 2\alpha, 2\beta, 2\alpha\beta)$ con $\alpha, \beta = \pm 1$ e $w = (1, -1, 0, 0, 0)$ soddisfano $M_rw = w_3w$ e $M_sw = w_4w$, come si verifica direttamente. Sono indipendenti, quindi formano una base di autovettori comuni, e $M_r$ ha gli autovalori $2\alpha$, che sono $2, 2, -2, -2$, e $0$.
3. Sull'autospazio di $M_r$ relativo a $2$, $M_s$ ha gli autovalori $2\beta = \pm 2$, e lo stesso vale per $-2$. Quindi $M_r$ e $M_s$ insieme danno cinque rette. La regola $\chi(g_k) = \chi(1)w_k/|C_k|$ con dimensioni $1, 1, 2, 2, 2$ dà le quattro righe $1, 1, \alpha, \beta, \alpha\beta$ con $\chi(1) = 1$. L'ultimo vettore ha $s = 1 + 1 = 2$, quindi $\chi(1)^2 = 4$, e la riga è $2, -2, 0, 0, 0$.
4. Su $w^\chi$ la matrice $M_c = \sum_i c_iM_i$ ha l'autovalore $\sum_i c_iw^\chi_i$. Per $\chi \ne \chi'$ i vettori $w^\chi$ e $w^{\chi'}$ sono diversi, quindi $c \mapsto \sum_i c_i(w^\chi_i - w^{\chi'}_i)$ è una forma lineare non nulla. Il suo nucleo è un iperpiano. Un numero finito di iperpiani non copre $\mathbb{C}^r$, quindi un certo $c$ non appartiene a nessuno di essi. Allora gli $r$ autovalori sono distinti.
:::

::: solution exr:ctab-dixon-mod-p
1. Gli ordini degli elementi sono $1, 2, 3$, quindi $e = 6$. Il più piccolo primo $p \equiv 1 \pmod 6$ è $7$, e $49 > 48$.
2. La riga $j$ di $M_a$ elenca i coefficienti di $z_az_j$. Si ha $z_az_1 = z_a$, $z_az_a = 4z_{a'}$, $z_az_b = 3z_a$ e $z_az_{a'} = 4z_1 + 4z_b$. Per esempio, i $16$ prodotti di due elementi di $a$ sono $4$ volte ogni elemento di $a'$.
3. Modulo $7$ gli autovalori sono $4, 1, 2, 0$, con autovettori $(1, 4, 3, 4)$, $(1, 1, 3, 2)$, $(1, 2, 3, 1)$ e $(1, 0, 6, 0)$. Per esempio, $M_a(1, 1, 3, 2) = (1, 8, 3, 16) \equiv (1, 1, 3, 2)$.
4. Con le dimensioni $1, 4, 3, 4$ e $k^*$ che scambia $a$ e $a'$: i primi tre vettori danno $s \equiv 5$ e $d^2 \equiv 12 \cdot 5^{-1} \equiv 1$, quindi $d = 1$. L'ultimo dà $s = 1 + 36/3 \equiv 6$ e $d^2 \equiv 2$, quindi $d = 3$, la radice minore di $7/2$. I valori $dw_k/|C_k|$ sono $(1, 1, 1, 1)$, $(1, 2, 1, 4)$, $(1, 4, 1, 2)$ e $(3, 0, 6, 0)$. Poiché $z = 3$ ha ordine $6$, $\theta(\omega) = z^2 = 2$, e queste sono le righe $1$, $\chi_2$, $\chi_3$ e $\psi$ modulo $7$.
5. Per la riga $(1, 2, 1, 4)$, le potenze $g^l$ con $l = 0, \dots, 5$ appartengono alle classi $1, a, a', 1, a, a'$, con valori $1, 2, 4, 1, 2, 4$. Allora $m_t = 6^{-1}\sum_l x_lz^{-tl}$ modulo $7$ dà $m_2 = 1$ e $m_t = 0$ per $t \ne 2$. Quindi il valore in $g$ è $\zeta_6^2 = \omega$.
:::
