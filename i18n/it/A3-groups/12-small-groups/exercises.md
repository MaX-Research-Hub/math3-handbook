---
title: Esercizi
source: content/A3-groups/12-small-groups/exercises.md
source_hash: "94336e23"
translator: agent
reviewed_by: ""
---

::: exercise exr:cls-name-units {level=1}
Trova il profilo degli ordini di ciascun gruppo e nomina il gruppo con la tabella della @sec:cls-table.

1. $U(7)$ e $U(9)$.
2. $U(15)$ e $U(16)$.
:::

::: exercise exr:cls-name-shapes {level=1}
Nomina ciascun gruppo.

1. Le rotazioni di una scatola i cui tre spigoli hanno lunghezze diverse.
2. Il sottogruppo $\langle (1\ 2\ 3\ 4), (1\ 3) \rangle$ di $S_4$.
3. Il gruppo $\mathrm{GL}_2(\mathbb{F}_2)$ delle matrici invertibili $2 \times 2$ su $\mathbb{F}_2$.
:::

::: exercise exr:cls-profiles-ten {level=1}
Trova i profili degli ordini di $D_5$, $\mathbb{Z}/10$ e $\mathbb{Z}/2 \times \mathbb{Z}/5$. Quali due di questi gruppi sono isomorfi?
:::

::: exercise exr:cls-count-orders {level=1}
Quanti gruppi ci sono di ordine 22, 25, 26, 33, 35 e 39? Nomina i risultati di questo capitolo che usi.
:::

::: exercise exr:cls-order-nine {level=2}
Sia $G$ un gruppo di ordine 9 senza elementi di ordine 9. Mostra che $G$ è abeliano senza usare l'equazione delle classi. Prendi $a \neq e$ e $H = \langle a \rangle$, e usa il @cor:act-smallest-prime-index per mostrare che $H$ è normale. Poi mostra che il coniugio per un qualsiasi $b \in G$ è un automorfismo di $H$ il cui ordine divide 3, e che $\operatorname{Aut}(H)$ ha ordine 2.
:::

::: exercise exr:cls-order-21 {level=2}
Sia $G = \mathbb{Z}/7 \rtimes_\varphi \mathbb{Z}/3$ con $\varphi_1(x) = 2x$.

1. Mostra che $2$ ha ordine 3 in $U(7)$, così che $\varphi$ è un omomorfismo, e che $G$ non è abeliano.
2. Mostra che ogni elemento $(a, j)$ con $j \neq 0$ ha ordine 3, e trova il profilo degli ordini di $G$.
3. Sia $G'$ il gruppo con $\varphi_1(x) = 4x$ al posto di $2x$. Mostra che $(a, j) \mapsto (a, 2j)$ è un isomorfismo da $G'$ a $G$.
:::

::: exercise exr:cls-tell-twelve {level=2}
Conta gli elementi di ordine 2 e gli elementi di ordine 3 in $D_6$, $A_4$ e $\mathrm{Dic}_3$, e trova il centro di ciascuno. Quali di questi invarianti distinguono tutti e tre i gruppi?
:::

::: exercise exr:cls-two-p {level=2}
Sia $p$ un primo dispari e $G$ un gruppo di ordine $2p$. Senza usare la @prop:cls-2p, mostra che $G$ ha esattamente un elemento di ordine 2 oppure esattamente $p$. Mostra che nel primo caso l'elemento di ordine 2 appartiene al centro, e che $G$ è ciclico.
:::

::: exercise exr:cls-matrices {level=2}
Nomina il gruppo generato dalle due matrici in ogni punto, e dai il suo profilo degli ordini.

1. $A = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ e $B = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$, con elementi reali.
2. $I = \begin{pmatrix} i & 0 \\ 0 & -i \end{pmatrix}$ e $J = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$, con elementi complessi.
:::

::: exercise exr:cls-compute {level=2 compute=true}
Usa il pacchetto `smallgroups` dell'@alg:cls-isomorphic.

1. Per i 28 gruppi di `All`, stampa `Profile`, `Center` e `Subgroups`, e confronta l'output con la tabella della @sec:cls-table.
2. Esegui `Isomorphism` su ogni coppia di gruppi dello stesso ordine, e verifica che non trova alcun isomorfismo.
3. Costruisci la tabella di moltiplicazione di $U(21)$, e usa `Isomorphism` per trovare il gruppo della tabella che corrisponde.
:::

::: exercise exr:cls-pq-choice {level=3}
Siano $p < q$ primi con $p \mid q - 1$, e siano $b$ e $c$ due elementi di ordine $p$ in $U(q)$. Mostra che $\mathbb{Z}/q \rtimes \mathbb{Z}/p$ con $\varphi_1(x) = bx$ e con $\varphi_1(x) = cx$ sono isomorfi. Usa la @prop:fab-field-cyclic per scrivere $c = b^j$ con $p \nmid j$, e generalizza il punto 3 dell'@exr:cls-order-21.
:::

::: exercise exr:cls-abelian-p-cubed {level=3}
Sia $p$ un primo. Conta gli elementi $x$ con $p x = 0$ in ciascuno tra $\mathbb{Z}/p^3$, $\mathbb{Z}/p^2 \times \mathbb{Z}/p$ e $(\mathbb{Z}/p)^3$. Concludi che i tre gruppi non sono isomorfi a due a due, e usa il @thm:fab-structure per mostrare che ogni gruppo abeliano di ordine $p^3$ è isomorfo a uno di essi.
:::

::: exercise exr:cls-dic3-order {level=3}
Sia $G = \langle a, x \mid a^6, \ x^2 = a^3, \ x a x^{-1} = a^{-1} \rangle$. Mostra che ogni elemento di $G$ è della forma $a^m x^n$ con $0 \leq m < 6$ e $0 \leq n \leq 1$. Usa l'omomorfismo su $\mathrm{Dic}_3$ della @sec:cls-order-twelve per mostrare che $|G| = 12$ e $G \cong \mathrm{Dic}_3$.
:::

::: exercise exr:cls-twelve-no-six {level=3}
Sia $G$ un gruppo di ordine 12 con quattro 3-sottogruppi di Sylow. Senza usare il @thm:cls-order-twelve, mostra quanto segue.

1. $G$ ha esattamente otto elementi di ordine 3.
2. Gli altri quattro elementi formano un sottogruppo normale.
3. $G$ non ha elementi di ordine 6. Usa $n_3 = [G : N_G(P)]$ del @thm:syl-third.
:::

::: exercise exr:cls-abelianization {level=3}
Per ciascuno dei cinque gruppi $G$ di ordine 12, trova il sottogruppo dei commutatori $G'$ e il quoziente $G / G'$ della @prop:hom-abelianization. Mostra che i cinque quozienti distinguono $A_4$, $D_6$ e $\mathrm{Dic}_3$.
:::

::: exercise exr:cls-sixteen-compute {level=3 compute=true}
Usa il pacchetto `smallgroups`. Costruisci undici gruppi di ordine 16: i cinque gruppi abeliani della @sec:cls-beyond, $D_4 \times \mathbb{Z}/2$, $Q_8 \times \mathbb{Z}/2$, `Twist(8, 2, a)` per $a = 3, 5, 7$, e `Twist(4, 4, 3)`.

1. Trova il profilo degli ordini di ciascun gruppo, e i gruppi che condividono un profilo.
2. Mostra con `Center` e `Subgroups` che a due a due gli undici gruppi non sono isomorfi.
:::

::: exercise exr:cls-p-cubed {level=4 source=holder1893}
Sia $p$ un primo dispari e $G$ un gruppo di ordine $p^3$ che non è abeliano. Dimostra la @prop:cls-p-cubed per $G$ in questi passi.

1. Mostra che $|Z(G)| = p$ e $G / Z(G) \cong \mathbb{Z}/p \times \mathbb{Z}/p$. Usa la @prop:act-p-group-center e l'@exr:hom-center-cyclic-quotient.
2. Sia $[x, y] = x y x^{-1} y^{-1}$. Mostra che ogni $[x, y]$ appartiene a $Z(G)$, che $(x y)^n = x^n y^n [y, x]^{n(n-1)/2}$ per $n \geq 1$, e che $x \mapsto x^p$ è un omomorfismo da $G$ a $Z(G)$.
3. Se $x^p = e$ per ogni $x$, scegli $x, y$ le cui immagini generano $G / Z(G)$, e mostra con il teorema di von Dyck che $G \cong U_3(\mathbb{F}_p)$.
4. Altrimenti, sia $a$ di ordine $p^2$ e sia $K$ il nucleo di $x \mapsto x^p$. Trova $b \in K$ con $b \notin \langle a \rangle$, e mostra che $G \cong \mathbb{Z}/p^2 \rtimes_\varphi \mathbb{Z}/p$ con $\varphi_1(x) = (1 + p) x$.
5. Mostra che i due gruppi dei punti 3 e 4 non sono isomorfi.
:::

::: exercise exr:cls-abelian-counts {level=4 source=besche2002 compute=true}
La libreria dei gruppi piccoli di Besche, Eick e O'Brien elenca i gruppi di ogni ordine fino a 2000, escluso 1024.

1. Usa la @prop:fab-count-p-power per contare i gruppi abeliani di ordine 1024, di ordine 1728 e di ordine 2000.
2. Scrivi un programma che conti i gruppi abeliani di ordine $n$ per ogni $n \leq 2000$. Quale ordine ne ha più? Per quanti $n$ il conteggio è 1?
3. Ci sono circa $4{,}9 \cdot 10^{10}$ gruppi di ordine 1024. Stima la frazione di essi che è abeliano.
:::
