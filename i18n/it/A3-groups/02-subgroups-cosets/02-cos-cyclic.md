---
title: Sottogruppi generati e gruppi ciclici
source: content/A3-groups/02-subgroups-cosets/02-cos-cyclic.md
source_hash: "bd9ba86e"
translator: agent
reviewed_by: ""
---

Parti da un elemento $g$ di un gruppo e moltiplicalo per sé stesso e per il suo inverso. Le potenze $g^n$ formano un sottogruppo, il più piccolo che contiene $g$. In $\mathbb{Z}/12$ i multipli di $4$ danno $\{0, 4, 8\}$, e i multipli di $5$ danno tutte le dodici classi. Questa sezione costruisce il più piccolo sottogruppo che contiene un insieme qualsiasi e studia i gruppi che un singolo elemento riempie.

## Il sottogruppo generato da un insieme

::: definition def:cos-generated (Sottogruppo generato da un insieme)
Sia $S$ un sottoinsieme di un gruppo $G$. Il **sottogruppo generato da** $S$, scritto $\langle S \rangle$, è l'intersezione di tutti i sottogruppi di $G$ che contengono $S$. Quando $\langle S \rangle = G$, diciamo che $S$ genera $G$, e gli elementi di $S$ sono [generatori]{.idx} di $G$. Per $S = \{g_1, \dots, g_k\}$ scriviamo $\langle g_1, \dots, g_k \rangle$.
:::

Per la @prop:cos-intersection, $\langle S \rangle$ è un sottogruppo. Contiene $S$ ed è contenuto in ogni sottogruppo che contiene $S$, quindi è il più piccolo sottogruppo con questa proprietà. Questa descrizione è breve, ma non dice quali siano gli elementi. La proposizione seguente lo fa.

::: proposition prop:cos-words (Parole nei generatori)
Il sottogruppo $\langle S \rangle$ è l'insieme di tutti i prodotti $s_1^{\epsilon_1} s_2^{\epsilon_2} \cdots s_k^{\epsilon_k}$ con $k \ge 0$, ogni $s_i$ in $S$ e ogni $\epsilon_i$ uguale a $1$ o $-1$. Il prodotto vuoto, con $k = 0$, è $e$.
:::

::: proof
Sia $W$ l'insieme di questi prodotti, le [parole]{.idx} in $S$. Ogni sottogruppo che contiene $S$ contiene gli inversi degli elementi di $S$ e tutti i loro prodotti, quindi contiene $W$. Quindi $W \subseteq \langle S \rangle$. Viceversa, $W$ è un sottogruppo: contiene $e$, un prodotto di due parole è una parola, e l'inverso di una parola è la parola $s_k^{-\epsilon_k} \cdots s_1^{-\epsilon_1}$. Contiene $S$, quindi $\langle S \rangle \subseteq W$.
:::

In un gruppo finito gli inversi non sono necessari, poiché $s^{-1}$ è una potenza di $s$. Quindi $\langle S \rangle$ è l'insieme dei prodotti di elementi di $S$, che è ciò che calcola la chiusura del Capitolo 1. Per il @thm:grp-dihedral-elements, $D_n = \langle r, s \rangle$. Il Capitolo 1 ha costruito anche $S_4$ come $\langle (1\ 2\ 3\ 4), (1\ 2) \rangle$.

## Gruppi ciclici

Per un singolo elemento le parole sono le potenze: $\langle g \rangle = \{g^n : n \in \mathbb{Z}\}$, poiché per le @prop:grp-exponent-laws ogni prodotto di copie di $g$ e $g^{-1}$ è una potenza di $g$.

::: definition def:cos-cyclic (Gruppo ciclico)
Il sottogruppo $\langle g \rangle$ è il **sottogruppo ciclico** generato da $g$. Un gruppo $G$ è un **gruppo ciclico** quando $G = \langle g \rangle$ per un certo $g$ in $G$, un generatore di $G$.
:::

::: proposition prop:cos-cyclic-order (L'ordine di un sottogruppo ciclico)
Se $g$ ha ordine $n$, allora $\langle g \rangle = \{e, g, \dots, g^{n-1}\}$ ha esattamente $n$ elementi. Se $g$ ha ordine infinito, le potenze $g^k$ sono tutte distinte e $\langle g \rangle$ è infinito.
:::

::: proof
Per ordine finito questo è la @prop:grp-order-divides: le potenze $e, g, \dots, g^{n-1}$ sono distinte, e ogni potenza di $g$ è una di queste. Se $g^a = g^b$ con $a < b$, allora $g^{b-a} = e$ e $g$ ha ordine finito. Quindi per $g$ di ordine infinito le potenze sono distinte.
:::

Quindi i due usi della parola ordine coincidono: l'ordine di $g$ è l'ordine del gruppo $\langle g \rangle$. Un gruppo ciclico è abeliano, poiché $g^a g^b = g^{a+b} = g^b g^a$.

::: example ex:cos-cyclic-groups (Gruppi ciclici e altri)
1. $\mathbb{Z} = \langle 1 \rangle = \langle -1 \rangle$ è ciclico e infinito. I suoi unici generatori sono $1$ e $-1$, poiché $\langle 2 \rangle = 2\mathbb{Z}$ non contiene $1$.
2. $\mathbb{Z}/n = \langle 1 \rangle$ è ciclico di ordine $n$. In $\mathbb{Z}/12$, $\langle 4 \rangle = \{0, 4, 8\}$, $\langle 8 \rangle = \{0, 8, 4\}$ e $\langle 5 \rangle = \mathbb{Z}/12$.
3. $U(5) = \langle 2 \rangle$, poiché le potenze di $2$ modulo 5 sono $2, 4, 3, 1$. Nel Capitolo 1 ciò ha dato $U(5) \cong \mathbb{Z}/4$.
4. $U(8) = \{1, 3, 5, 7\}$ non è ciclico: ogni elemento elevato al quadrato dà $1$, quindi ogni sottogruppo ciclico ha al più 2 elementi.
5. $D_n$ non è ciclico per $n \ge 3$, poiché non è abeliano. Lo stesso vale per $V_4$, con l'argomento usato per $U(8)$.
:::

Ogni gruppo ciclico di ordine $n$ è isomorfo a $\mathbb{Z}/n$. Se $G = \langle g \rangle$ ha ordine $n$, l'applicazione $k \mapsto g^k$ è una biiezione da $\mathbb{Z}/n$ a $G$ per la @prop:grp-order-divides, e trasforma somme in prodotti per le @prop:grp-exponent-laws. Allo stesso modo un gruppo ciclico infinito è isomorfo a $\mathbb{Z}$. Quindi, a meno di isomorfismo, esiste un gruppo ciclico per ogni ordine.

## I sottogruppi di un gruppo ciclico

::: theorem thm:cos-subgroups-of-z (Sottogruppi degli interi)
Ogni sottogruppo $H$ di $\mathbb{Z}$ è $n\mathbb{Z}$ per un unico intero $n \ge 0$.
:::

::: proof
Se $H = \{0\}$, allora $H = 0\mathbb{Z}$. Altrimenti $H$ contiene un intero non nullo e il suo opposto, quindi contiene un intero positivo. Sia $n$ il più piccolo intero positivo in $H$, che esiste per il principio di buon ordinamento di F1. Tutti i multipli di $n$ stanno in $H$, quindi $n\mathbb{Z} \subseteq H$. Sia $a \in H$. L'algoritmo della divisione (@thm:division-algorithm) dà $a = qn + r$ con $0 \le r < n$. Allora $r = a - qn$ sta in $H$, e $r < n$, quindi $r = 0$ per la scelta di $n$. Quindi $a \in n\mathbb{Z}$, e $H = n\mathbb{Z}$. L'intero $n$ è unico, poiché è l'elemento positivo minimo di $n\mathbb{Z}$ per $n \ge 1$.
:::

Il teorema dà di nuovo l'identità di Bézout di F1. L'insieme $a\mathbb{Z} + b\mathbb{Z}$ di tutte le somme $ax + by$ è un sottogruppo di $\mathbb{Z}$, quindi è $d\mathbb{Z}$ per un certo $d \ge 0$. Un divisore comune di $a$ e $b$ divide ogni $ax + by$, quindi divide $d$, e $d$ divide $a$ e $b$ poiché stanno in $d\mathbb{Z}$. Quindi $d = \gcd(a, b)$, e $d = ax + by$ per un certo $x$, $y$.

::: theorem thm:cos-cyclic-subgroups (Sottogruppi di un gruppo ciclico)
Sia $G = \langle g \rangle$ ciclico di ordine $n$. Ogni sottogruppo di $G$ è ciclico, e il suo ordine divide $n$. Per ogni divisore $d$ di $n$, $G$ ha esattamente un sottogruppo di ordine $d$, namely $\langle g^{n/d} \rangle$.
:::

::: proof
Sia $H \le G$, e sia $I = \{k \in \mathbb{Z} : g^k \in H\}$. Per le proprietà delle potenze $I$ è un sottogruppo di $\mathbb{Z}$, e contiene $n$, poiché $g^n = e$. Per il @thm:cos-subgroups-of-z, $I = m\mathbb{Z}$ per un certo $m \ge 1$, e $m$ divide $n$. Ogni elemento di $H$ è $g^k$ con $k$ in $m\mathbb{Z}$, quindi $H = \langle g^m \rangle$ è ciclico. Per la @prop:grp-order-of-power, $g^m$ ha ordine $n/\gcd(n, m) = n/m$, quindi $|H| = n/m$ divide $n$.

Ora sia $d$ un divisore di $n$. Il sottogruppo $\langle g^{n/d} \rangle$ ha ordine $n/(n/d) = d$. Se $H$ è un qualsiasi sottogruppo di ordine $d$, la prima parte dà $H = \langle g^m \rangle$ con $n/m = d$, quindi $m = n/d$, e $H$ è quello stesso sottogruppo.
:::

Quindi i sottogruppi di $\mathbb{Z}/12$ corrispondono ai divisori 1, 2, 3, 4, 6, 12 di 12, e un sottogruppo è contenuto in un altro esattamente quando l'ordine del primo divide l'ordine del secondo. La @fig:cos-lattice-z12 disegna entrambi gli ordini affiancati. Le radici dodicesime dell'unità, i vertici di un dodecagono regolare sulla circonferenza goniometrica, formano un altro gruppo ciclico di ordine 12. I suoi sottogruppi sono le radici dell'unità di ordini 1, 2, 3, 4, 6 e 12, che la @fig:cos-roots-subgroups disegna come poligoni regolari.

::: figure fig:cos-lattice-z12 {fig=a3-cos-lattice-z12 width=0.85}
I sottogruppi di $\mathbb{Z}/12$ e i divisori di 12. A sinistra una linea sale da $H$ a $K$ quando $H \le K$ senza nulla in mezzo; a destra sale da $d$ a $e$ quando $d$ divide $e$. Il sottogruppo $\langle 12/d \rangle$ di ordine $d$ si trova nella posizione di $d$.
:::

::: figure fig:cos-roots-subgroups {fig=a3-cos-roots-subgroups width=0.95}
I sottogruppi di ordine 2, 3, 4 e 6 delle radici dodicesime dell'unità. Ognuno è un poligono regolare con un vertice nel punto $1$, e il prodotto di due radici somma i loro angoli.
:::

## Generatori di un gruppo ciclico

::: corollary cor:cos-generators (Generatori di un gruppo ciclico)
Sia $G = \langle g \rangle$ di ordine $n$. Allora $g^k$ genera $G$ esattamente quando $\gcd(n, k) = 1$. Quindi $G$ ha esattamente $\varphi(n)$ generatori, dove $\varphi$ è la funzione di Eulero (@def:euler-phi).
:::

::: proof
L'elemento $g^k$ genera $G$ esattamente quando il suo ordine è $n$. Per la @prop:grp-order-of-power il suo ordine è $n/\gcd(n, k)$, che è $n$ esattamente quando $\gcd(n, k) = 1$. Tra $k = 0, \dots, n-1$, il numero di tali $k$ è $\varphi(n)$.
:::

I generatori di $\mathbb{Z}/12$ sono $1$, $5$, $7$ e $11$, e $\varphi(12) = 4$. Contare gli elementi di $\mathbb{Z}/n$ per il sottogruppo che ciascuno genera dà una formula per $\varphi$.

::: proposition prop:cos-phi-sum (La funzione di Eulero sommata sui divisori)
Per ogni $n \ge 1$, la somma di $\varphi(d)$ sui divisori $d$ di $n$ è $n$.
:::

::: proof
Ogni elemento $x$ di $\mathbb{Z}/n$ genera un sottogruppo ciclico $\langle x \rangle$, di qualche ordine $d$ che divide $n$. Per il @thm:cos-cyclic-subgroups quel sottogruppo è l'unico sottogruppo $C_d$ di ordine $d$. Quindi gli elementi di $\mathbb{Z}/n$ si suddividono in classi, una per ogni $d$, e la classe di $d$ è l'insieme dei generatori di $C_d$. Per il @cor:cos-generators essa ha $\varphi(d)$ elementi. Sommando le classi si ottiene $n$.
:::

Per $n = 12$: $\varphi(1) + \varphi(2) + \varphi(3) + \varphi(4) + \varphi(6) + \varphi(12) = 1 + 1 + 2 + 2 + 2 + 4 = 12$.

::: check chk:cos-cyclic
1. Elenca gli elementi di $\langle 6 \rangle$ e di $\langle 9 \rangle$ in $\mathbb{Z}/15$.
2. Quali elementi generano $\mathbb{Z}/8$?
3. $U(9) = \{1, 2, 4, 5, 7, 8\}$ è ciclico?
:::
