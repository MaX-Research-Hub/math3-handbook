---
title: Centralizzatori e classi di coniugio
source: content/G12-lie-groups/08-maximal-tori/05-mtor-centralizers.md
source_hash: "5aea28a7"
translator: agent
reviewed_by: ""
---

Quali elementi commutano con un dato toro $S \subseteq G$? Formano il centralizzatore $Z_G(S)$, un sottogruppo chiuso. Nella dimostrazione seguente un toro e un altro elemento vengono riuniti in un toro massimale.

::: theorem thm:mtor-centralizer (Centralizzatori di tori) {lean="none: the proof needs the conjugacy of maximal tori, which this library has not stated yet"}
Sia $G$ un gruppo di Lie compatto e connesso, e sia $S \subseteq G$ un toro.

1. Se $x \in G$ commuta con ogni elemento di $S$, allora un toro massimale di $G$ contiene $S$ e $x$.
2. $Z_G(S)$ è connesso. È l'unione dei tori massimali di $G$ che contengono $S$.
3. Se $T$ è un toro massimale, allora $Z_G(T) = T$. Quindi solo l'elemento neutro di $W$ fissa ogni elemento di $T$.
:::

::: proof
*Parte 1.* Sia $A$ la chiusura del gruppo generato da $S$ e $x$. È un gruppo di Lie abeliano compatto, ma non per forza connesso. La sua componente dell'identità $A_0$ è un toro e contiene $S$. Il quoziente $A/A_0$ è finito, perché le classi laterali di $A_0$ sono aperte. L'unione delle classi laterali $x^kA_0$ è un'unione finita di insiemi chiusi, quindi è chiusa. Contiene $S$ e $x$, quindi coincide con $A$. Quindi $A/A_0$ è ciclico e la classe di $x$ lo genera. Sia $m$ il suo ordine. Allora $x^m \in A_0$.

Sia $t_0$ un generatore topologico di $A_0$. L'elemento $t_0x^{-m}$ sta nel toro $A_0$. Poiché $\exp$ manda l'algebra di Lie di $A_0$ su tutto $A_0$, esiste $a \in A_0$ con $a^m = t_0x^{-m}$. Poni $y = xa$. Allora $y^m = x^ma^m = t_0$. Sia $B$ la chiusura dell'insieme delle potenze di $y$. Contiene le potenze di $t_0$, quindi contiene $A_0$. In particolare $a \in B$, e quindi $x = ya^{-1} \in B$. Per il @thm:mtor-conjugacy l'elemento $y$ sta in un toro massimale di $G$. Questo toro è chiuso, quindi contiene $B$ e con esso $S$ e $x$.

*Parte 2.* Per la parte 1 ogni $x \in Z_G(S)$ sta in un toro massimale che contiene $S$. Un toro massimale che contiene $S$ è abeliano, quindi sta in $Z_G(S)$. È connesso e contiene $e$. L'unione di insiemi connessi con un punto in comune è connessa.

*Parte 3.* L'unico toro massimale che contiene $T$ è $T$. Se $nT \in W$ fissa ogni elemento di $T$, allora $n \in Z_G(T) = T$.
:::

Per un solo elemento di $G$ il centralizzatore può avere più di una componente.

::: example ex:mtor-centralizer-so3 (Un centralizzatore non connesso)
Sia $s = \operatorname{diag}(-1, -1, 1) \in SO(3)$, la rotazione di $180^\circ$ attorno all'asse $z$. Una rotazione commuta con $s$ esattamente quando lascia invarianti gli autospazi di $s$, il piano $z = 0$ e l'asse $z$. Quindi $Z_G(s)$ è il gruppo $N(T)$ dell'@ex:mtor-weyl-su2. È isomorfo a $O(2)$ e ha due componenti. Nel teorema $S$ è un toro, e il gruppo $\{I, s\}$ non lo è.
:::

## Elementi coniugati del toro

::: proposition prop:mtor-conjugate-in-t (Coniugio dentro un toro massimale) {lean="none: the proof needs the conjugacy of maximal tori, which this library has not stated yet"}
Siano $s, t \in T$ coniugati in $G$. Allora esiste $w \in W$ con $t = ws$.
:::

::: proof
Sia $t = gsg^{-1}$. Il toro $T$ contiene $s$, quindi $T \subseteq Z_G(s)$. Per $u \in T$ l'elemento $g^{-1}ug$ commuta con $g^{-1}tg = s$. Quindi anche $g^{-1}Tg \subseteq Z_G(s)$. Sia $K$ la componente dell'identità di $Z_G(s)$. È un gruppo di Lie compatto e connesso. Tutti e due i tori sono connessi, quindi stanno tutti e due in $K$. Sono massimali in $G$, quindi lo sono anche in $K$. Per il @thm:mtor-conjugacy, per il gruppo $K$ esiste $h \in K$ con
$$ h(g^{-1}Tg)h^{-1} = T . $$ {#eq:mtor-two-tori}
Poni $n = gh^{-1}$. Dall'@eq:mtor-two-tori ricaviamo $nTn^{-1} = g(h^{-1}Th)g^{-1} = g(g^{-1}Tg)g^{-1} = T$, quindi $n \in N(T)$. Poiché $h$ commuta con $s$, si ha $nsn^{-1} = gsg^{-1} = t$.
:::

La dimostrazione funziona per un insieme $M \subseteq T$ al posto di $s$: se $gMg^{-1} \subseteq T$, allora qualche $n \in N(T)$ soddisfa $nmn^{-1} = gmg^{-1}$ per ogni $m \in M$. Qui $K$ è la componente dell'identità di $Z_G(M)$.

::: corollary cor:mtor-classes (Lo spazio delle classi di coniugio) {lean="none: the proof needs the conjugacy of maximal tori, which this library has not stated yet"}
Ogni classe di coniugio di $G$ incontra $T$ in un'orbita di $W$. L'applicazione che manda l'orbita $Wt$ nella classe di $t$ è un omeomorfismo da $T/W$ sullo spazio delle [[conjugacy-class|classi di coniugio]] di $G$.
:::

::: proof
Il primo enunciato è il @thm:mtor-conjugacy insieme alla @prop:mtor-conjugate-in-t. Quindi l'applicazione è una biiezione. Tutti e due gli spazi hanno la topologia quoziente. L'inclusione di $T$ in $G$ è continua, quindi l'applicazione è continua. Sia $F \subseteq T$ chiuso e invariante per $W$. L'unione delle classi che incontrano $F$ è l'immagine dell'insieme compatto $G \times F$ con $(g, t) \mapsto gtg^{-1}$. Quindi è compatta e chiusa in $G$. Quindi l'applicazione manda insiemi chiusi in insiemi chiusi e la sua inversa è continua.
:::

Quindi una funzione su $G$ costante sulle classi di coniugio equivale a una funzione su $T$ invariante per $W$. Per $SO(3)$ lo spazio $T/W$ è il segmento $0 \le \theta \le \pi$ degli angoli. Il suo estremo sinistro è l'elemento centrale $e$. Il suo estremo destro è la classe delle rotazioni di $180^\circ$, che non sono centrali.

::: example ex:mtor-su3-triangle (Il triangolo di $SU(3)$)
Sia $t = \operatorname{diag}(e^{i\theta_1}, e^{i\theta_2}, e^{i\theta_3}) \in SU(3)$. Il gruppo di Weyl permuta i tre elementi. Affermazione: ogni classe ha esattamente una descrizione con angoli con
$$ \theta_1 \ge \theta_2 \ge \theta_3 \ge \theta_1 - 2\pi , \qquad \theta_1 + \theta_2 + \theta_3 = 0 . $$ {#eq:mtor-alcove}
Scrivi tutti i numeri reali $\theta$ per cui $e^{i\theta}$ è un elemento di $t$ in una successione non crescente $(\theta_i)_{i \in \mathbb{Z}}$, ognuno tante volte quanti sono gli elementi uguali a $e^{i\theta}$. Allora $\theta_{i+3} = \theta_i - 2\pi$. Le terne che soddisfano le disuguaglianze sono fatte di tre termini consecutivi di questa successione. Se ti sposti di una posizione verso destra, $\theta_i - 2\pi$ prende il posto di $\theta_i$, quindi la somma diminuisce di $2\pi$. La somma è un multiplo di $2\pi$, perché $\det t = 1$. Quindi esattamente una di queste terne ha somma $0$.

Le condizioni dell'@eq:mtor-alcove descrivono un triangolo nel piano $\theta_1 + \theta_2 + \theta_3 = 0$. In un vertice due delle tre disuguaglianze diventano uguaglianze. I vertici sono
$$ (0, 0, 0) , \qquad \big( \tfrac{2\pi}3, \tfrac{2\pi}3, -\tfrac{4\pi}3 \big) , \qquad \big( \tfrac{4\pi}3, -\tfrac{2\pi}3, -\tfrac{2\pi}3 \big) . $$ {#eq:mtor-corners}
Con $\omega = e^{2\pi i/3}$ questi vertici corrispondono a $I$, $\omega I$ e $\omega^2I$. Quindi per $SU(3)$ i vertici sono gli elementi del centro (@fig:mtor-su3). L'esempio di $SO(3)$ mostra che questa non è una regola per tutti i gruppi.
:::

::: figure fig:mtor-su3 {fig=g12-mtor-su3 width=0.95}
Lo spazio $T/W$ di $SU(3)$ nel piano degli angoli con somma $0$. A meno del bordo, l'esagono ha un punto per ogni elemento di $T$. È formato da sei immagini del triangolo ombreggiato, una per ogni elemento di $W$. A destra c'è il triangolo con i suoi tre vertici. Il punto al centro è la classe di $\operatorname{diag}(\omega, 1, \omega^2)$, e sui bordi due autovalori sono uguali.
:::

::: check chk:mtor-centralizers
1. Trova il centralizzatore del toro $S = \{ \operatorname{diag}(z, z, 1) \}$ in $U(3)$.
2. Quale punto del triangolo dell'@eq:mtor-alcove è la classe degli elementi di $SU(3)$ con traccia $0$?
3. Sono $\operatorname{diag}(i, 1)$ e $\operatorname{diag}(1, i)$ coniugati in $U(2)$? In un gruppo $G = T$ che è un toro, quando due elementi sono coniugati?
:::
