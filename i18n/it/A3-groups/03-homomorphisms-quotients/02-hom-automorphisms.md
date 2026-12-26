---
title: Coniugio e automorfismi
source: content/A3-groups/03-homomorphisms-quotients/02-hom-automorphisms.md
source_hash: "1235dbf9"
translator: agent
reviewed_by: ""
---

Ruota un esagono regolare di $60°$, riflettilo rispetto all'asse orizzontale e ruotalo indietro. Il risultato è di nuovo una riflessione, ma rispetto all'asse ruotato di $60°$ (@fig:hom-conjugation). Spostarsi in un altro posto, fare qualcosa lì e tornare è il coniugio. È la più utile delle applicazioni da un gruppo a sé stesso.

::: figure fig:hom-conjugation {fig=a3-hom-conjugation width=0.55}
Un esagono regolare con vertici da 1 a 6. La riflessione $s$ ha asse passante per i vertici 1 e 4. La sua coniugata $rsr^{-1}$ mediante la rotazione $r$ è la riflessione rispetto all'asse passante per i vertici 2 e 5, cioè l'asse di $s$ ruotato di $r$.
:::

## Automorfismi

::: definition def:hom-automorphism (Automorfismo)
Un **automorfismo** di un gruppo $G$ è un isomorfismo da $G$ a $G$. Gli automorfismi di $G$ formano un gruppo $\operatorname{Aut}(G)$ rispetto alla composizione.
:::

La composizione di due automorfismi è un omomorfismo biiettivo per la @prop:hom-basic, e l'applicazione inversa di un automorfismo è a sua volta un omomorfismo. La composizione delle applicazioni è associativa e l'applicazione identità è l'elemento neutro. Quindi $\operatorname{Aut}(G)$ è un gruppo.

Un automorfismo è un cambio di nomi degli elementi che lascia invariata la tabella di Cayley. Esso manda ogni elemento in un elemento dello stesso ordine, per il punto 3 della @prop:hom-basic applicata all'automorfismo e al suo inverso. È determinato dai suoi valori su un insieme di generatori, poiché manda una parola nei generatori nella stessa parola nelle loro immagini.

::: example ex:hom-automorphisms (Gruppi di automorfismi)
1. Un automorfismo di $\mathbb{Z}$ manda il generatore $1$ in un generatore, quindi in $1$ o in $-1$. Sia $x \mapsto x$ sia $x \mapsto -x$ sono automorfismi, quindi $\operatorname{Aut}(\mathbb{Z})$ ha due elementi.
2. Nel [[klein-four-group|gruppo di Klein]] $V_4 = \{e, a, b, c\}$ (@def:grp-klein-four) il prodotto di due elementi distinti di $\{a, b, c\}$ è il terzo. Quindi ogni permutazione di $a$, $b$, $c$ che fissa $e$ lascia invariata la tabella, e $\operatorname{Aut}(V_4)$ è una copia di $S_3$.
3. Per $k$ in $\mathbb{Z}/n$, l'applicazione $\mu_k(a) = ka$ è un omomorfismo da $\mathbb{Z}/n$ a sé stesso. È un automorfismo esattamente quando $k$ è un elemento invertibile. Per $n = 5$ i quattro automorfismi sono $\mu_1, \mu_2, \mu_3, \mu_4$.
:::

::: proposition prop:hom-aut-cyclic (Automorfismi di un gruppo ciclico)
L'applicazione $k \mapsto \mu_k$ è un isomorfismo dal gruppo degli elementi invertibili $U(n)$ (@def:grp-units-mod-n) a $\operatorname{Aut}(\mathbb{Z}/n)$.
:::

La dimostrazione è nell'@exr:hom-aut-cyclic-proof. Usa due fatti: un automorfismo $\varphi$ è determinato da $k = \varphi(1)$, e $\varphi(1)$ deve essere un generatore, il che per il @cor:cos-generators significa $\gcd(k, n) = 1$. Quindi $\operatorname{Aut}(\mathbb{Z}/n)$ ha $\varphi(n)$ elementi, dove questa $\varphi$ è la funzione di Eulero.

## Coniugio

::: definition def:hom-conjugation (Coniugio)
Sia $g$ un elemento di un gruppo $G$. Il **coniugio** per $g$ è l'applicazione $c_g : G \to G$, $c_g(x) = gxg^{-1}$. Due elementi $x$ e $y$ sono **coniugati** quando $y = gxg^{-1}$ per un certo $g$ in $G$.
:::

Il coniugio per $g$ è un omomorfismo: $c_g(x)c_g(y) = gxg^{-1}gyg^{-1} = gxyg^{-1} = c_g(xy)$. È una biiezione, con inversa $c_{g^{-1}}$. Quindi $c_g$ è un automorfismo. Inoltre
$$ c_g(c_h(x)) = g(hxh^{-1})g^{-1} = (gh)x(gh)^{-1} = c_{gh}(x) . $$
Quindi l'applicazione $g \mapsto c_g$ è un omomorfismo da $G$ a $\operatorname{Aut}(G)$. Un automorfismo della forma $c_g$ è un **automorfismo interno**, e gli automorfismi interni formano il sottogruppo $\operatorname{Inn}(G)$, l'immagine di $g \mapsto c_g$.

Il coniugio cambia il punto di vista, e il movimento resta lo stesso. La @fig:hom-conjugation lo mostra per $D_6$. Nel gruppo simmetrico cambia i nomi dei punti.

::: example ex:hom-conjugate-permutations (Coniugazione di una permutazione)
Siano $\sigma$ e $\tau$ permutazioni in $S_n$. Se $\tau(i) = j$, allora
$$ \sigma\tau\sigma^{-1}(\sigma(i)) = \sigma(\tau(i)) = \sigma(j) . $$
Quindi $\sigma\tau\sigma^{-1}$ è $\tau$ con ogni numero $i$ nei suoi cicli sostituito da $\sigma(i)$. Per esempio, con $\sigma = (1\ 2\ 3)$ e $\tau = (1\ 2)(3\ 4)$, si ottiene $\sigma\tau\sigma^{-1} = (2\ 3)(1\ 4)$. Una coniugata di un prodotto di due trasposizioni disgiunte è di nuovo un tale prodotto.
:::

Lo stesso vale in $D_n$ con $r$ la rotazione di $2\pi/n$. Per la @prop:grp-dihedral-relations, $sr^{-1} = rs$, quindi
$$ rsr^{-1} = r(sr^{-1}) = r(rs) = r^2 s . $$
Per il quadrato, con $r = (1\ 2\ 3\ 4)$ e $s = (2\ 4)$, si ha $rsr^{-1} = (1\ 3)$, cioè $s$ con i numeri cambiati secondo $r$.

## Il centro

::: definition def:hom-center (Centro)
Il **centro** di un gruppo $G$ è l'insieme $Z(G) = \{ z \in G : zg = gz \text{ per ogni } g \in G \}$ degli elementi che commutano con ogni elemento.
:::

Un elemento $z$ appartiene al centro esattamente quando $gzg^{-1} = z$ per ogni $g$, cioè quando $c_z$ è l'applicazione identità. Quindi $Z(G)$ è il nucleo di $g \mapsto c_g$, ed è un sottogruppo per la @prop:hom-kernel-image. Un gruppo è abeliano esattamente quando $Z(G) = G$.

::: example ex:hom-centers (Centri)
1. In $D_4$ il mezzo giro $r^2$ commuta con $r$, e $sr^2 = r^{-2}s = r^2 s$, quindi $r^2$ commuta con i generatori e con ogni elemento. Le rotazioni $r$ e $r^3$ non commutano con $s$, poiché $rsr^{-1} = r^2 s \neq s$. Una riflessione $r^k s$ non commuta con $r$, poiché $r(r^k s)r^{-1} = r^{k+2} s$. Quindi $Z(D_4) = \{e, r^2\}$.
2. In $S_3$ nessun elemento diverso da $e$ commuta con tutto. Le trasposizioni non commutano con $(1\ 2\ 3)$, e $(1\ 2\ 3)$ non commuta con $(1\ 2)$. Quindi $Z(S_3) = \{e\}$.
3. In $Q_8$ gli elementi $1$ e $-1$ commutano con tutti, e $ij = k \neq -k = ji$. Quindi $Z(Q_8) = \{1, -1\}$.
:::

::: check chk:hom-automorphisms
1. Elenca gli elementi di $\operatorname{Aut}(\mathbb{Z}/6)$.
2. Calcola $(1\ 2\ 3\ 4)(1\ 3)(1\ 2\ 3\ 4)^{-1}$ mediante la regola del cambio di nomi.
3. Perché un automorfismo manda un elemento di ordine 4 in un elemento di ordine 4?
4. Che cos'è $\operatorname{Inn}(G)$ quando $G$ è abeliano?
:::
