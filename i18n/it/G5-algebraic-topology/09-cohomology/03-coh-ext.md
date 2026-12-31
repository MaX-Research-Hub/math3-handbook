---
title: Risoluzioni libere, Ext e Tor
source: content/G5-algebraic-topology/09-cohomology/03-coh-ext.md
source_hash: "fbfa7a94"
translator: agent
reviewed_by: ""
---

Questa sezione costruisce i gruppi $\operatorname{Ext}(A, G)$ e $\operatorname{Tor}(A, G)$ a partire da una presentazione di $A$ con gruppi liberi. Misurano effetti come la classe $\sigma + \tau$ della Sezione 9.2.

## Risoluzioni libere

::: definition def:coh-resolution (Risoluzione libera)
Una **risoluzione libera di un gruppo abeliano** $A$ è una successione esatta
$$ 0 \to F_1 \xrightarrow{r} F_0 \xrightarrow{q} A \to 0 $$ {#eq:coh-resolution}
in cui $F_0$ e $F_1$ sono gruppi abeliani liberi.
:::

Per il gruppo ciclico $\mathbb{Z}/n$ con $n \ge 1$ la successione $0 \to \mathbb{Z} \xrightarrow{n} \mathbb{Z} \to \mathbb{Z}/n \to 0$ è una risoluzione libera, disegnata per $n = 3$ nella @fig:coh-resolution.

Ogni gruppo abeliano ammette una risoluzione libera. Sia $F_0$ libero sugli elementi di $A$ e sia $q$ l'applicazione che manda ogni elemento della base nell'elemento di cui porta il nome (@prop:modh-quotient-of-free). Il suo nucleo $F_1$ è libero per la proposizione seguente, che estende il @thm:fab-subgroup-free ai gruppi abeliani liberi di rango qualsiasi.

::: proposition prop:coh-subgroup-free (I sottogruppi di un gruppo abeliano libero sono liberi) {lean="none: Mathlib has this result only for free abelian groups of finite rank"}
Ogni sottogruppo di un gruppo abeliano libero è libero.
:::

::: proof
Sia $F$ libero con base $(e_i)_{i \in I}$ e sia $H \subseteq F$ un sottogruppo. Per $J \subseteq I$ sia $F_J$ il sottogruppo generato dagli $e_i$ con $i \in J$ e sia $H_J = H \cap F_J$. Sia $P$ l'insieme delle coppie $(J, B)$ con $J \subseteq I$ e $B$ base di $H_J$. Ordina $P$ ponendo $(J, B) \le (J', B')$ quando $J \subseteq J'$ e $B \subseteq B'$. La coppia $(\emptyset, \emptyset)$ sta in $P$.

Sia $(J_k, B_k)$ una catena in $P$ e siano $J$ e $B$ le unioni. Un sottoinsieme finito di $B$ sta in un qualche $B_k$, quindi $B$ è indipendente. Un elemento di $H_J$ è una somma finita di vettori della base $e_i$, quindi sta in un qualche $F_{J_k}$ ed è una somma di elementi di $B_k$. Quindi $(J, B)$ sta in $P$ ed è un maggiorante della catena. Per il lemma di Zorn (@thm:fld-zorn), $P$ ha un elemento massimale $(J, B)$.

Supponi $J \ne I$ e scegli $i \notin J$. Sia $J' = J \cup \{ i \}$ e sia $c \colon F_{J'} \to \mathbb{Z}$ l'applicazione che dà il coefficiente di $e_i$. L'immagine $c(H_{J'})$ è un sottogruppo di $\mathbb{Z}$, quindi è $d \mathbb{Z}$ per un qualche $d \ge 0$. Se $d = 0$, allora $H_{J'} = H_J$ e $(J', B)$ sta in $P$ sopra $(J, B)$. Se $d > 0$, scegli $h \in H_{J'}$ con $c(h) = d$. Per $x \in H_{J'}$ ottieni $c(x) = m d$ per un intero $m$, e $x - m h$ sta in $H_J$. Quindi $B \cup \{ h \}$ genera $H_{J'}$. È indipendente, poiché $c$ annulla $B$ e $c(h) \ne 0$. Allora $(J', B \cup \{ h \})$ sta in $P$ sopra $(J, B)$. In tutti e due i casi $(J, B)$ non è massimale, una contraddizione. Quindi $J = I$ e $B$ è una base di $H_I = H$.
:::

::: figure fig:coh-resolution {fig=g5-coh-resolution width=0.85}
La risoluzione libera $0 \to \mathbb{Z} \xrightarrow{3} \mathbb{Z} \to \mathbb{Z}/3 \to 0$. La prima applicazione manda ogni intero della riga superiore nel suo triplo sulla riga centrale. La seconda applicazione manda i multipli di $3$ nella classe $\bar{0}$ di $\mathbb{Z}/3$ e colora gli altri interi secondo le loro classi $\bar{1}$ e $\bar{2}$.
:::

## Ext e Tor

Sia $0 \to F_1 \xrightarrow{r} F_0 \to A \to 0$ una risoluzione libera e sia $G$ un gruppo abeliano. Un'applicazione $f \colon F_1 \to F_0$ induce $f^*(\varphi) = \varphi \circ f$ sui gruppi $\operatorname{Hom}(\cdot, G)$ degli omomorfismi in $G$.

::: definition def:coh-ext (Il gruppo Ext)
Per una risoluzione libera $0 \to F_1 \xrightarrow{r} F_0 \to A \to 0$ e un gruppo abeliano $G$, il gruppo
$$ \operatorname{Ext}(A, G) = \operatorname{coker} \big( r^* \colon \operatorname{Hom}(F_0, G) \to \operatorname{Hom}(F_1, G) \big) $$ {#eq:coh-ext}
è il **gruppo Ext** di $A$ e $G$.
:::

::: definition def:coh-tor (Il gruppo Tor)
Per una risoluzione libera $0 \to F_1 \xrightarrow{r} F_0 \to A \to 0$ e un gruppo abeliano $G$, il gruppo
$$ \operatorname{Tor}(A, G) = \ker \big( r \otimes 1 \colon F_1 \otimes G \to F_0 \otimes G \big) $$ {#eq:coh-tor}
è il **gruppo Tor** di $A$ e $G$.
:::

La successione $0 \to \operatorname{Hom}(A, G) \to \operatorname{Hom}(F_0, G) \to \operatorname{Hom}(F_1, G)$ è esatta: un'applicazione su $F_0$ che annulla $r(F_1)$ è un'applicazione su $A$. L'applicazione $r^*$ non è sempre suriettiva, e $\operatorname{Ext}$ misura quanto le manca per esserlo. Allo stesso modo $F_1 \otimes G \to F_0 \otimes G \to A \otimes G \to 0$ è esatta per il @lem:coh-right-exact, e $\operatorname{Tor}$ misura quanto manca a $r \otimes 1$ per essere iniettiva.

::: theorem thm:coh-ext-well-defined (Ext e Tor non dipendono dalla risoluzione) {lean="none: this library has not stated it yet"}
Siano $0 \to F_1 \xrightarrow{r} F_0 \xrightarrow{q} A \to 0$ e $0 \to F'_1 \xrightarrow{r'} F'_0 \xrightarrow{q'} A' \to 0$ due risoluzioni libere e sia $\alpha \colon A \to A'$ un omomorfismo.

1. Esistono applicazioni $f_0 \colon F_0 \to F'_0$ e $f_1 \colon F_1 \to F'_1$ tali che $q' f_0 = \alpha q$ e $r' f_1 = f_0 r$.
2. Le applicazioni indotte da $f_1$ su $\operatorname{Ext}(\cdot, G)$ e su $\operatorname{Tor}(\cdot, G)$ non dipendono dalla scelta di $f_0$ e $f_1$.
3. Per $A = A'$ e $\alpha = 1$ queste applicazioni sono isomorfismi. Quindi $\operatorname{Ext}(A, G)$ e $\operatorname{Tor}(A, G)$ sono ben definiti a meno di un isomorfismo unico, e $\alpha$ induce le applicazioni $\alpha^* \colon \operatorname{Ext}(A', G) \to \operatorname{Ext}(A, G)$ e $\alpha_* \colon \operatorname{Tor}(A, G) \to \operatorname{Tor}(A', G)$.
:::

::: proof
1. Sia $(e_i)$ una base di $F_0$. Poiché $q'$ è suriettiva, scegli $x_i \in F'_0$ con $q'(x_i) = \alpha q(e_i)$ e poni $f_0(e_i) = x_i$ (@thm:modh-free-universal). Allora $q' f_0 = \alpha q$ sulla base, e quindi su tutto $F_0$. Per $y \in F_1$ ottieni $q' f_0 r(y) = \alpha q r(y) = 0$. Quindi $f_0 r(y)$ sta nel nucleo di $q'$, che è l'immagine dell'applicazione iniettiva $r'$. Sia $f_1(y)$ l'unico elemento tale che $r' f_1(y) = f_0 r(y)$. Questa $f_1$ è un omomorfismo.
2. Sia $(g_0, g_1)$ un'altra scelta. Allora $q'(f_0 - g_0) = 0$, quindi $f_0 - g_0$ assume valori in $r'(F'_1)$. Poiché $r'$ è iniettiva, esiste un'unica applicazione $s \colon F_0 \to F'_1$ con $r' s = f_0 - g_0$. Allora $r' s r = (f_0 - g_0) r = r' (f_1 - g_1)$, quindi $s r = f_1 - g_1$. Per $\varphi \in \operatorname{Hom}(F'_1, G)$ questo dà $f_1^* \varphi - g_1^* \varphi = \varphi s r = r^* (\varphi s)$, un elemento dell'immagine di $r^*$. Quindi $f_1^*$ e $g_1^*$ coincidono su $\operatorname{Ext}$. Per $x \in \operatorname{Tor}(A, G)$, cioè $x \in F_1 \otimes G$ con $(r \otimes 1)(x) = 0$, ottieni $(f_1 \otimes 1)(x) - (g_1 \otimes 1)(x) = (s \otimes 1)(r \otimes 1)(x) = 0$. Inoltre $f_1^*$ manda l'immagine di $r'^*$ nell'immagine di $r^*$, e $f_1 \otimes 1$ manda il nucleo di $r \otimes 1$ nel nucleo di $r' \otimes 1$, poiché $r' f_1 = f_0 r$. Così le applicazioni indotte esistono.
3. Prendi le applicazioni $(f_0, f_1)$ dalla prima risoluzione alla seconda sopra $1_A$ e le applicazioni $(g_0, g_1)$ in senso inverso. La composizione $(g_0 f_0, g_1 f_1)$ sta sopra $1_A$, come pure l'identità della prima risoluzione. Per la parte 2 inducono la stessa applicazione, che è l'identità. Lo stesso vale nell'altro ordine. Quindi le applicazioni indotte sono isomorfismi inversi. Per la parte 2 non dipendono dalle scelte.
:::

::: proposition prop:coh-ext-cyclic (Ext di gruppi ciclici) {lean="none: the proof needs the independence of Ext and Tor from the resolution, which this library has not stated yet"}
Siano $A$, $A'$ e $G$ gruppi abeliani e $n \ge 1$.

1. Se $A$ è libero, allora $\operatorname{Ext}(A, G) = 0$.
2. $\operatorname{Ext}(\mathbb{Z}/n, G) \cong G / n G$. In particolare $\operatorname{Ext}(\mathbb{Z}/n, \mathbb{Z}) \cong \mathbb{Z}/n$ e $\operatorname{Ext}(\mathbb{Z}/n, \mathbb{Z}/m) \cong \mathbb{Z}/\gcd(m, n)$.
3. $\operatorname{Ext}(A \oplus A', G) \cong \operatorname{Ext}(A, G) \oplus \operatorname{Ext}(A', G)$.
:::

::: proof
1. Usa la risoluzione $0 \to 0 \to A \to A \to 0$. Allora $\operatorname{Hom}(F_1, G) = 0$.
2. Usa la risoluzione $0 \to \mathbb{Z} \xrightarrow{n} \mathbb{Z} \to \mathbb{Z}/n \to 0$. Un'applicazione $\varphi \colon \mathbb{Z} \to G$ è determinata da $g = \varphi(1)$, quindi $\operatorname{Hom}(\mathbb{Z}, G) \cong G$. Con questa identificazione $r^*$ è la moltiplicazione per $n$ su $G$, poiché $(\varphi \circ n)(1) = n g$. Il suo conucleo è $G / n G$. Per $G = \mathbb{Z}/m$ il gruppo $G / n G$ è $\mathbb{Z}/m \otimes \mathbb{Z}/n \cong \mathbb{Z}/\gcd(m, n)$ per il @lem:coh-tensor-rules.
3. La somma diretta di due risoluzioni libere è una risoluzione libera di $A \oplus A'$. L'applicazione $r^*$ per la somma è la somma diretta delle due applicazioni $r^*$, e lo è anche il suo conucleo.
:::

::: proposition prop:coh-tor-cyclic (Tor di gruppi ciclici) {lean="none: the proof needs the independence of Ext and Tor from the resolution, which this library has not stated yet"}
Siano $A$, $A'$ e $G$ gruppi abeliani e $n \ge 1$.

1. Se $A$ è libero, allora $\operatorname{Tor}(A, G) = 0$.
2. $\operatorname{Tor}(\mathbb{Z}/n, G) \cong \{ g \in G : n g = 0 \}$. In particolare $\operatorname{Tor}(\mathbb{Z}/n, \mathbb{Z}) = 0$ e $\operatorname{Tor}(\mathbb{Z}/n, \mathbb{Z}/m) \cong \mathbb{Z}/\gcd(m, n)$.
3. $\operatorname{Tor}(A \oplus A', G) \cong \operatorname{Tor}(A, G) \oplus \operatorname{Tor}(A', G)$.
:::

::: proof
1. Usa la risoluzione con $F_1 = 0$.
2. Usa la risoluzione $0 \to \mathbb{Z} \xrightarrow{n} \mathbb{Z} \to \mathbb{Z}/n \to 0$. Per la regola 1 del @lem:coh-tensor-rules, $r \otimes 1$ è la moltiplicazione per $n$ su $G$. Il suo nucleo è l'insieme dei $g$ con $n g = 0$. In $\mathbb{Z}$ quell'insieme è $0$. In $\mathbb{Z}/m$ con $d = \gcd(m, n)$, la classe $[k]$ soddisfa $n k \equiv 0 \pmod m$ esattamente quando $(m/d) \mid k$. Queste classi formano il sottogruppo ciclico di ordine $d$ generato da $[m/d]$.
3. Come per $\operatorname{Ext}$, con i nuclei al posto dei conuclei.
:::

Un gruppo finitamente generato $A$ è $\mathbb{Z}^b \oplus \mathbb{Z}/t_1 \oplus \dots \oplus \mathbb{Z}/t_k$ (@thm:fab-structure). Quindi le due proposizioni danno
$$ \operatorname{Ext}(A, \mathbb{Z}) \cong \mathbb{Z}/t_1 \oplus \dots \oplus \mathbb{Z}/t_k , \qquad \operatorname{Tor}(A, \mathbb{Z}) = 0 . $$ {#eq:coh-ext-z}
Per due gruppi ciclici, $\operatorname{Hom}(\mathbb{Z}/m, \mathbb{Z}/n)$ (@prop:modh-hom-cyclic), $\mathbb{Z}/m \otimes \mathbb{Z}/n$, $\operatorname{Ext}(\mathbb{Z}/m, \mathbb{Z}/n)$ e $\operatorname{Tor}(\mathbb{Z}/m, \mathbb{Z}/n)$ sono tutti ciclici di ordine $\gcd(m, n)$ (@fig:coh-ext-table).

::: figure fig:coh-ext-table {fig=g5-coh-ext-table width=0.85}
I gruppi $\operatorname{Ext}(\mathbb{Z}/m, \mathbb{Z}/n)$ in (a) e $\operatorname{Tor}(\mathbb{Z}/m, \mathbb{Z}/n)$ in (b) per $1 \le m, n \le 6$. Ogni cella dà l'ordine del gruppo, e una cella più scura ha un ordine maggiore. Tutte e due le griglie sono la tabella di $\gcd(m, n)$.
:::

Il nome $\operatorname{Ext}$ viene dalle estensioni $0 \to G \to E \to A \to 0$, che $\operatorname{Ext}(A, G)$ classifica (@exr:coh-group-extensions). Il nome $\operatorname{Tor}$ viene dalla torsione: per un gruppo finitamente generato $A$, $\operatorname{Tor}(A, \mathbb{Q}/\mathbb{Z})$ è il sottogruppo di torsione di $A$ (@exr:coh-ext-tor-cyclic).

Sia $A = \mathbb{Z}^m / P \mathbb{Z}^k$ per una matrice a coefficienti interi $P$ con le colonne indipendenti (@def:modh-presentation). Allora $0 \to \mathbb{Z}^k \xrightarrow{P} \mathbb{Z}^m \to A \to 0$ è una risoluzione libera e $r^*$ è la trasposta $P^T$. Quindi $\operatorname{Ext}(A, \mathbb{Z}) \cong \mathbb{Z}^k / P^T \mathbb{Z}^m$, e $P^T$ ha gli stessi fattori invarianti di $P$.

::: check chk:coh-ext
1. Calcola $\operatorname{Ext}(\mathbb{Z}/6 \oplus \mathbb{Z}, \mathbb{Z}/4)$ e $\operatorname{Tor}(\mathbb{Z}/6 \oplus \mathbb{Z}, \mathbb{Z}/4)$.
2. Calcola $\operatorname{Ext}(\mathbb{Z}/n, \mathbb{Q})$ e $\operatorname{Tor}(\mathbb{Z}/n, \mathbb{Q})$.
3. Dai una risoluzione libera di $\mathbb{Z}/2 \oplus \mathbb{Z}/3$ con $F_0 = F_1 = \mathbb{Z}$.
:::
