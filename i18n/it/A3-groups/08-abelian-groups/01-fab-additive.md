---
title: Gruppi abeliani scritti additivamente
source: content/A3-groups/08-abelian-groups/01-fab-additive.md
source_hash: "f1baca9c"
translator: agent
reviewed_by: ""
---

In questo capitolo ogni gruppo è abeliano e lo scriviamo additivamente. L'operazione è $g + h$, l'elemento neutro è $0$ e l'inverso di $g$ è $-g$. Per un intero $n$, l'elemento $ng$ è la somma di $n$ copie di $g$ quando $n > 0$, è $0$ quando $n = 0$ ed è $(-n)(-g)$ quando $n < 0$. Questa è la potenza $g^n$ del Capitolo 1 nella nuova notazione. Valgono le regole abituali:
$$ (m + n) g = mg + ng, \qquad m(ng) = (mn) g, \qquad n(g + h) = ng + nh . $$
L'ultima regola usa il fatto che il gruppo sia abeliano.

## Combinazioni a coefficienti interi

Il gruppo $\mathbb{Z}^2$ è l'insieme delle coppie $(x, y)$ di interi, con somma coordinata per coordinata. Ogni coppia è una combinazione a coefficienti interi di $e_1 = (1, 0)$ ed $e_2 = (0, 1)$, poiché $(x, y) = x e_1 + y e_2$. Il gruppo $\mathbb{Z}/2 \times \mathbb{Z}/3$ è anch'esso generato da due elementi, $(1, 0)$ ed $(0, 1)$. In entrambi i gruppi ogni elemento è una combinazione di pochi elementi fissi a coefficienti interi. In un gruppo abeliano, il sottogruppo generato da $g_1, \dots, g_n$ (@def:cos-generated) è l'insieme di queste combinazioni:
$$ \langle g_1, \dots, g_n \rangle = \{ a_1 g_1 + \dots + a_n g_n : a_1, \dots, a_n \in \mathbb{Z} \} . $$
L'insieme a destra contiene ogni $g_i$ ed è chiuso rispetto alle somme e agli opposti, quindi è un sottogruppo. Ogni sottogruppo che contiene i $g_i$ contiene tutte le loro combinazioni. Quindi è il più piccolo sottogruppo che contiene i $g_i$.

::: definition def:fab-finitely-generated (Gruppo abeliano finitamente generato)
Un gruppo abeliano $G$ è **finitamente generato** quando esiste un numero finito di elementi $g_1, \dots, g_n$ di $G$ tali che $G = \langle g_1, \dots, g_n \rangle$. Gli elementi $g_i$ sono allora dei *generatori* di $G$.
:::

::: example ex:fab-fg (Gruppi finitamente generati)
1. Il gruppo $\mathbb{Z}^n$ è generato dagli $n$ vettori $e_1, \dots, e_n$, dove $e_i$ ha $1$ nella posizione $i$ e $0$ altrove.
2. Un gruppo ciclico è generato da un elemento. Quindi $\mathbb{Z}$ e ogni $\mathbb{Z}/n$ sono finitamente generati.
3. Un gruppo abeliano finito è generato dall'elenco di tutti i suoi elementi.
4. Se $G$ ed $H$ sono generati rispettivamente da $g_1, \dots, g_m$ e $h_1, \dots, h_n$, allora $G \times H$ è generato dagli $m + n$ elementi $(g_i, 0)$ ed $(0, h_j)$.
5. Il gruppo $\mathbb{Q}$ dei numeri razionali rispetto all'addizione non è finitamente generato (@exr:fab-q-not-fg). Né lo è $\mathbb{R}$, poiché un gruppo finitamente generato è numerabile.
:::

## Ogni gruppo finitamente generato è un quoziente di un reticolo

Sia $G$ generato da $g_1, \dots, g_n$. Definiamo
$$ \varphi \colon \mathbb{Z}^n \to G, \qquad \varphi(a_1, \dots, a_n) = a_1 g_1 + \dots + a_n g_n . $$
Le regole sopra mostrano che $\varphi$ è un omomorfismo ed è suriettivo, poiché i $g_i$ generano $G$. Il suo nucleo $K$ è l'insieme dei vettori $(a_1, \dots, a_n)$ con $a_1 g_1 + \dots + a_n g_n = 0$. Chiamiamo questi vettori le *relazioni* tra i generatori. Il @thm:hom-first-isomorphism dà il risultato seguente.

::: proposition prop:fab-quotient-of-zn (Quozienti di $\mathbb{Z}^n$)
Un gruppo abeliano $G$ è generato da $n$ elementi esattamente quando $G \cong \mathbb{Z}^n / K$ per un opportuno sottogruppo $K$ di $\mathbb{Z}^n$.
:::

::: proof
Se $G$ è generato da $g_1, \dots, g_n$, l'applicazione $\varphi$ sopra dà $\mathbb{Z}^n / K \cong G$. Viceversa, $\mathbb{Z}^n / K$ è generato dalle $n$ classi laterali $e_i + K$ e un isomorfismo trasforma generatori in generatori.
:::

Quindi lo studio dei gruppi abeliani finitamente generati è lo studio dei sottogruppi $K$ di $\mathbb{Z}^n$. Per esempio, $\mathbb{Z}/2 \times \mathbb{Z}/3$ con generatori $(1, 0)$ ed $(0, 1)$ ha come relazioni $(2, 0)$ ed $(0, 3)$ e tutte le loro combinazioni, quindi $K = 2\mathbb{Z} \times 3\mathbb{Z}$.

Rappresentiamo $\mathbb{Z}^n$ come l'insieme dei punti a coordinate intere in $\mathbb{R}^n$. Un sottogruppo di $\mathbb{Z}^2$ generato da due vettori non paralleli è una griglia di punti all'interno della griglia $\mathbb{Z}^2$; lo chiamiamo un *sottoreticolo*. Nella @fig:fab-opening, all'inizio del capitolo, il sottoreticolo $L$ è generato da $(3, 1)$ e $(1, 2)$. L'applicazione $(x, y) \mapsto x + 2y \bmod 5$ è un omomorfismo da $\mathbb{Z}^2$ su $\mathbb{Z}/5$ che manda entrambi i vettori in $0$, e il suo nucleo è $L$, come mostra la @sec:fab-structure. Quindi $\mathbb{Z}^2 / L \cong \mathbb{Z}/5$. Le etichette nella figura sono le classi laterali di $L$.

## Torsione

In $\mathbb{Z} \times \mathbb{Z}/4$ l'elemento $(0, 1)$ ha ordine 4, mentre $(1, 0)$ ha ordine infinito. Gli elementi di ordine finito formano la copia $\{0\} \times \mathbb{Z}/4$ di $\mathbb{Z}/4$. In un gruppo abeliano, gli elementi di ordine finito formano sempre un sottogruppo.

::: definition def:fab-torsion (Sottogruppo di torsione)
Un elemento di un gruppo abeliano $G$ è un *elemento di torsione* quando ha ordine finito. Il **sottogruppo di torsione** di $G$ è l'insieme
$$ T(G) = \{ g \in G : ng = 0 \text{ per qualche intero } n \geq 1 \} $$
degli elementi di torsione. Il gruppo $G$ è *privo di torsione* quando $T(G) = \{0\}$.
:::

L'insieme $T(G)$ è un sottogruppo. Contiene $0$. Se $mg = 0$ e $nh = 0$ con $m, n \geq 1$, allora
$$ mn(g - h) = n(mg) - m(nh) = 0 , $$
quindi $g - h \in T(G)$. Questo passo usa la regola $n(g + h) = ng + nh$, quindi richiede che $G$ sia abeliano. In un gruppo non abeliano, due elementi di ordine finito possono avere un prodotto di ordine infinito. Le applicazioni $s(x) = -x$ e $t(x) = 1 - x$ da $\mathbb{R}$ in sé hanno ordine 2, ma $t s (x) = 1 + x$ è una traslazione di ordine infinito.

::: example ex:fab-torsion (Sottogruppi di torsione)
1. $T(\mathbb{Z}^n) = \{0\}$, quindi $\mathbb{Z}^n$ è privo di torsione. Lo sono anche $\mathbb{Q}$ e $\mathbb{R}$.
2. Un gruppo finito è tutto di torsione: $T(G) = G$, per la @prop:grp-order-divides.
3. Nel gruppo $\mathbb{R}/\mathbb{Z}$ dei numeri reali modulo 1, la classe laterale $x + \mathbb{Z}$ ha ordine finito esattamente quando $nx$ è un intero per un certo $n \geq 1$, cioè quando $x$ è razionale. Quindi $T(\mathbb{R}/\mathbb{Z}) = \mathbb{Q}/\mathbb{Z}$, un gruppo di torsione infinito.
4. Nel gruppo $\mathbb{C}^\times$ dei numeri complessi non nulli rispetto alla moltiplicazione, gli elementi di torsione sono le radici dell'unità.
:::

::: proposition prop:fab-torsion-quotient (Il quoziente per la torsione è privo di torsione)
Per ogni gruppo abeliano $G$, il quoziente $G / T(G)$ è privo di torsione.
:::

::: proof
Sia $g + T(G)$ di ordine finito $n$ in $G / T(G)$. Allora $ng \in T(G)$, quindi $m(ng) = 0$ per un certo $m \geq 1$. Quindi $(mn) g = 0$ e $g \in T(G)$. Quindi $g + T(G)$ è l'elemento neutro del quoziente.
:::

Il teorema di struttura della @sec:fab-structure mostra che un gruppo abeliano finitamente generato è il prodotto del suo sottogruppo di torsione, che è finito, e di un gruppo $\mathbb{Z}^s$. Il sottogruppo di torsione è la parte che possiamo contare, e $\mathbb{Z}^s$ è la parte che possiamo disegnare.

::: check chk:fab-additive
1. Scrivi $\mathbb{Z}/4 \times \mathbb{Z}/6$ come quoziente di $\mathbb{Z}^2$ e scrivi due relazioni che generano il nucleo.
2. Trova il sottogruppo di torsione di $\mathbb{Z}^2 \times \mathbb{Z}/6$ e di $\mathbb{R}^\times$, i numeri reali non nulli rispetto alla moltiplicazione.
3. Dimostra che l'elemento $(1, 1)$ di $\mathbb{Z} \times \mathbb{Z}/2$ ha ordine infinito e che nemmeno $2 (1, 1)$ è di torsione.
:::
