---
title: Ordine 12
source: content/A3-groups/12-small-groups/05-cls-order-twelve.md
source_hash: "0e1c5e55"
translator: agent
reviewed_by: ""
---

Quattro gruppi di ordine 12 sono familiari. Sono il gruppo ciclico $\mathbb{Z}/12$, il prodotto $\mathbb{Z}/2 \times \mathbb{Z}/6$, le simmetrie $D_6$ di un esagono regolare e le rotazioni di un tetraedro regolare, che il Capitolo 2 ha identificato con $A_4$ (@sec:cos-converse). Un quinto gruppo è meno familiare. Il Capitolo 7 lo ha costruito come prodotto semidiretto $\mathbb{Z}/3 \rtimes \mathbb{Z}/4$ (@ex:sdp-order-12). La @fig:cls-profiles-twelve mostra che i cinque profili sono tutti diversi.

::: figure fig:cls-profiles-twelve {fig=a3-cls-profiles-twelve width=0.75}
I profili degli ordini dei cinque gruppi di ordine 12. Ogni riga è un gruppo e ogni colonna un ordine $d$; il disco conta gli elementi di ordine $d$, con area proporzionale al conteggio. Le righe blu sono gruppi abeliani. Solo $\mathrm{Dic}_3$ ha elementi di ordine 4 senza essere ciclico.
:::

## Il gruppo diciclico

::: definition def:cls-dicyclic (Gruppo diciclico)
Il **gruppo diciclico** $\mathrm{Dic}_3$ è il prodotto semidiretto $\mathbb{Z}/3 \rtimes_\varphi \mathbb{Z}/4$ con $\varphi_1(x) = -x$. In esso, $b = (1, 0)$ ha ordine 3, $y = (0, 1)$ ha ordine 4, e $y b y^{-1} = b^{-1}$. Ogni elemento è $b^i y^j$ con $0 \leq i < 3$ e $0 \leq j < 4$.
:::

L'elemento $y^2$ agisce su $\langle b \rangle$ tramite $\varphi_2 = \varphi_1^2$, che è l'identità. Quindi $y^2$ commuta con $b$ e con $y$, e appartiene al centro. È l'unico elemento di ordine 2: un elemento $b^i y^j$ con $j$ dispari ha ordine 4, e uno con $j = 2$ e $i \neq 0$ ha ordine 6. Quindi il profilo di $\mathrm{Dic}_3$ è $1{:}1 \ 2{:}1 \ 3{:}2 \ 4{:}6 \ 6{:}2$. Il centro è $\{e, y^2\}$, e il quoziente per esso è un gruppo di ordine 6 che non è abeliano, quindi è $S_3$.

La @fig:cls-dicyclic disegna il grafo di Cayley di $\mathrm{Dic}_3$ rispetto ai generatori $b$ e $y$. Le quattro classi laterali di $\langle b \rangle$ sono triangoli. La moltiplicazione a destra per $b$ gira i triangoli delle classi laterali $\langle b \rangle$ e $\langle b \rangle y^2$ in un senso e gli altri due triangoli nell'altro senso, poiché $b^i y b = b^{i - 1} y$.

::: figure fig:cls-dicyclic {fig=a3-cls-dicyclic width=0.6}
Il grafo di Cayley di $\mathrm{Dic}_3$ rispetto ai generatori $b$ (frecce blu) e $y$ (frecce arancioni). I quattro gruppi di tre punti sono le classi laterali $\langle b \rangle y^j$. Le frecce arancioni percorrono tre anelli, e quattro passi lungo un anello riportano al punto di partenza, poiché $y^4 = e$.
:::

L'elemento $a = b y^2$ ha ordine 6, e con $x = y$ soddisfa $x^2 = y^2 = a^3$ e $x a x^{-1} = a^{-1}$. Quindi $\mathrm{Dic}_3$ è un quoziente di $\langle a, x \mid a^6, \ x^2 = a^3, \ x a x^{-1} = a^{-1} \rangle$, per il teorema di von Dyck. Con $a^4$, $x^2 = a^2$ al posto di $a^6$, $x^2 = a^3$, le stesse relazioni danno $Q_8$ (@exr:pres-quaternion). Per ogni $n \geq 2$, le relazioni $a^{2n}$, $x^2 = a^n$ e $x a x^{-1} = a^{-1}$ definiscono un gruppo di ordine $4n$, il gruppo diciclico $\mathrm{Dic}_n$, e $\mathrm{Dic}_2 = Q_8$.

## La classificazione

Serve un fatto su $S_4$.

::: lemma lem:cls-s4-twelve (Il sottogruppo di ordine 12 in S4)
L'unico sottogruppo di ordine 12 in $S_4$ è $A_4$.
:::

::: proof
Sia $H \leq S_4$ con $|H| = 12$. Ha indice 2, quindi contiene il quadrato di ogni elemento di $S_4$ (@lem:cos-index-two-squares). Un 3-ciclo $c$ ha ordine 3, quindi $c = c^4 = (c^2)^2$ è un quadrato. Il quadrato di $(1\ 2\ 3\ 4)$ è $(1\ 3)(2\ 4)$ e allo stesso modo $(1\ 2)(3\ 4)$ e $(1\ 4)(2\ 3)$ sono quadrati di 4-cicli. Quindi $H$ contiene $e$, gli otto 3-cicli e i tre prodotti di due trasposizioni disgiunte. Questi sono 12 elementi, tutti pari, quindi $H = A_4$.
:::

::: theorem thm:cls-order-twelve (Gruppi di ordine 12)
Ogni gruppo di ordine 12 è isomorfo a esattamente uno tra
$$ \mathbb{Z}/12, \qquad \mathbb{Z}/2 \times \mathbb{Z}/6, \qquad A_4, \qquad D_6, \qquad \mathrm{Dic}_3 . $$
:::

::: proof
I profili nella @fig:cls-profiles-twelve sono tutti diversi, quindi a due a due i cinque gruppi non sono isomorfi. Sia $|G| = 12 = 2^2 \cdot 3$. Per il @thm:syl-third, il numero $n_3$ di 3-sottogruppi di Sylow divide 4 ed è congruo a 1 modulo 3, quindi $n_3 = 1$ oppure $n_3 = 4$.

*Caso $n_3 = 1$.* Il 3-sottogruppo di Sylow $N$ è normale, e un 2-sottogruppo di Sylow $H$ di ordine 4 lo interseca in $\{e\}$, quindi $H$ è un complemento e $G \cong \mathbb{Z}/3 \rtimes_\varphi H$ (@thm:sdp-internal-semidirect). Per la @prop:cls-p-squared, $H$ è $\mathbb{Z}/4$ oppure $\mathbb{Z}/2 \times \mathbb{Z}/2$, e $\varphi$ è un omomorfismo da $H$ a $\operatorname{Aut}(\mathbb{Z}/3) = \{x \mapsto x, \ x \mapsto -x\}$. L'@ex:sdp-order-12 esamina le possibilità. Per $H = \mathbb{Z}/4$, il $\varphi$ banale dà $\mathbb{Z}/12$, e $\varphi_1(x) = -x$ dà $\mathrm{Dic}_3$. Per $H = \mathbb{Z}/2 \times \mathbb{Z}/2$, il $\varphi$ banale dà $\mathbb{Z}/3 \times \mathbb{Z}/2 \times \mathbb{Z}/2 \cong \mathbb{Z}/2 \times \mathbb{Z}/6$, e le altre tre possibilità danno tutte $D_6$.

*Caso $n_3 = 4$.* Siano $P_1, \dots, P_4$ i 3-sottogruppi di Sylow. $G$ agisce su di essi per coniugio, e questo dà un omomorfismo $\psi : G \to S_4$. Per il @thm:syl-second l'azione ha un'orbita, quindi lo stabilizzatore $N_G(P_1)$ di $P_1$ ha indice 4, e ha ordine 3. Contiene $P_1$, quindi coincide con $P_1$, e allo stesso modo per ogni $P_i$. Il nucleo di $\psi$ fissa ogni $P_i$, quindi è contenuto in $P_1 \cap P_2$, che è $\{e\}$, poiché due sottogruppi distinti di ordine 3 si intersecano solo in $e$. Quindi $\psi$ è iniettivo, e $G$ è isomorfo alla sua immagine, un sottogruppo di ordine 12 in $S_4$. Per il @lem:cls-s4-twelve l'immagine è $A_4$.
:::

Il secondo caso dice di più su $A_4$. I suoi quattro 3-sottogruppi di Sylow contengono otto elementi di ordine 3, e gli altri quattro elementi formano l'unico 2-sottogruppo di Sylow $\{e, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3)\}$. Nel tetraedro della @fig:cls-tetrahedron-a4, i 3-sottogruppi di Sylow sono le rotazioni attorno ai quattro assi che passano per un vertice e il centro della faccia opposta. Gli elementi di ordine 2 sono i mezzi giri attorno ai tre assi che passano per i punti medi di spigoli opposti.

::: figure fig:cls-tetrahedron-a4 {fig=a3-cls-tetrahedron-a4 width=0.9}
$A_4$ come rotazioni di un tetraedro regolare. (a) Un asse per un vertice e il centro della faccia opposta; i giri di $120^\circ$ e $240^\circ$ hanno ordine 3, e i quattro assi di questo tipo danno otto elementi. (b) Un asse per i punti medi di due spigoli opposti; il mezzo giro ha ordine 2, e i tre assi di questo tipo danno tre elementi.
:::

Quindi i cinque gruppi di ordine 12 si distinguono in base a $n_3$. In quattro di essi il 3-sottogruppo di Sylow è normale, e sono costruiti a partire da esso e da un gruppo di ordine 4. In $A_4$ è invece normale il 2-sottogruppo di Sylow, e $A_4 \cong (\mathbb{Z}/2 \times \mathbb{Z}/2) \rtimes \mathbb{Z}/3$, dove un 3-ciclo permuta i tre elementi di ordine 2.

::: check chk:cls-order-twelve
1. Trova un elemento di ordine 6 in $D_6$, e dimostra che $D_6$ non ha elementi di ordine 4.
2. Sia $G = \mathbb{Z}/3 \rtimes \mathbb{Z}/4$ come nella @def:cls-dicyclic. Calcola $(b y)^2$ e l'ordine di $b y$.
3. Quali dei cinque gruppi di ordine 12 hanno un 2-sottogruppo di Sylow normale?
:::
