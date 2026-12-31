---
title: "Amalgami"
source: content/G17-geometric-group-theory/06-bass-serre-theory/02-bsth-amalgam.md
source_hash: "d8eccbd5"
translator: agent
reviewed_by: ""
---

In $\mathbb{Z}/2 * \mathbb{Z}/3 = \langle s, u \mid s^2, u^3 \rangle$ la parola $ssuusuuu$ dà $u^2s$, e nessun passo ulteriore la accorcia. Quando i fattori di un prodotto hanno un sottogruppo comune, le lettere possono passare da un fattore all'altro, e serve una forma normale più attenta.

## La forma normale

Siano $A$ e $B$ gruppi e $C$ un gruppo con omomorfismi iniettivi $C \to A$ e $C \to B$. Trattiamo $C$ come un sottogruppo di tutti e due. Il prodotto amalgamato $A *_C B$ della @def:svk-amalgam è generato dalle immagini di $A$ e $B$, e identifica le due copie di $C$. Lo chiamiamo anche *amalgama*. Non è ancora chiaro che $A \to A *_C B$ sia iniettivo.

Scegli un insieme $P \subseteq A$ che contiene esattamente un elemento di ogni classe laterale $aC$, e $Q \subseteq B$ allo stesso modo, con $1 \in P$ e $1 \in Q$. Una *forma normale* è una successione $(x_1, \dots, x_n; c)$ con $n \geq 0$ e $c \in C$, in cui gli $x_i$ stanno alternativamente in $P \setminus \{ 1 \}$ e in $Q \setminus \{ 1 \}$. Rappresenta l'elemento $x_1x_2 \cdots x_nc$.

::: theorem thm:bsth-amalgam-normal (Forma normale in un amalgama) {lean="none: Mathlib has Monoid.PushoutI.NormalWord; the tie is not made yet"}
Ogni elemento di $A *_C B$ è il valore di esattamente una forma normale.
:::

::: proof
Sia $\Omega$ l'insieme di tutte le forme normali. Facciamo agire $G = A *_C B$ su $\Omega$ a destra.

*L'azione di $A$.* Considera le coppie $(w, \alpha)$ del tipo seguente. La successione $w = (x_1, \dots, x_m)$ alterna come sopra e non termina in $P$, e $\alpha \in A$. Scrivi $\alpha = xc$ con $x \in P$ e $c \in C$. Per $x \neq 1$ la coppia dà la forma normale $(x_1, \dots, x_m, x; c)$, e per $x = 1$ dà $(x_1, \dots, x_m; c)$. Ogni forma normale proviene da esattamente una coppia. Su queste coppie $A$ agisce con $(w, \alpha) \cdot a = (w, \alpha a)$. Questo cambia il valore di una forma normale da $g$ a $ga$. Allo stesso modo $B$ agisce su $\Omega$.

*Le due azioni coincidono su $C$.* Per $c' \in C$ si ha $\alpha c' = x(cc')$. Quindi in tutte e due le azioni $c'$ cambia solo l'ultimo elemento, da $c$ a $cc'$. Per la proprietà universale dell'amalgama, $G$ agisce su $\Omega$.

*Conclusione.* I valori delle forme normali contengono $1$ e sono chiusi per moltiplicazione a destra per elementi di $A$ e di $B$. Quindi ogni elemento di $G$ è un valore. Ora applica $x_1x_2 \cdots x_nc$, lettera per lettera da sinistra, alla forma normale $(\,; 1)$. Ogni $x_i$ viene aggiunto in fondo, e $c$ diventa l'ultimo elemento. Il risultato è $(x_1, \dots, x_n; c)$. Quindi l'elemento determina la forma normale.
:::

::: corollary cor:bsth-amalgam-reduced (Prodotti ridotti) {lean="none: Mathlib has Monoid.PushoutI.Reduced.eq_empty_of_mem_range; the tie is not made yet"}
Le applicazioni da $A$ e $B$ in $A *_C B$ sono iniettive, e in $A *_C B$ si ha $A \cap B = C$. Sia $n \geq 1$ e siano $g_1, \dots, g_n$ elementi che stanno alternativamente in $A \setminus C$ e in $B \setminus C$. Allora $g_1g_2 \cdots g_n$ non sta in $C$. Il numero $n$ e il fattore di $g_1$ dipendono solo dal prodotto.
:::

::: proof
Un elemento $xc$ di $A$ ha la forma normale $(x; c)$ oppure, per $x = 1$, la forma $(\,; c)$. Quindi elementi diversi di $A$ restano distinti, e un elemento di $A \cap B$ sta in $C$. Per il prodotto scrivi $g_1 = x_1c_1$, poi $c_1g_2 = x_2c_2$, e così via. Poiché $g_i \notin C$, tutti gli $x_i$ sono diversi da $1$. Ottieni la forma normale $(x_1, \dots, x_n; c_n)$ con $n$ lettere.
:::

Chiamiamo $g_1 \cdots g_n$ un *prodotto ridotto* di lunghezza $n$.

::: example ex:bsth-normal-forms (Tre forme normali)
**$\mathbb{Z}/2 * \mathbb{Z}/3$.** Qui $C = 1$, $P = \{ 1, s \}$ e $Q = \{ 1, u, u^2 \}$. La parola $s u^{-1} s^2 u^{-1} s u^4$ diventa $s u^{-2} s u = susu$.

**Il gruppo trifoglio.** Il gruppo $\langle a, b \mid a^2 = b^3 \rangle$ della @prop:svk-trefoil è un amalgama di due copie di $\mathbb{Z}$ sul sottogruppo generato da $z = a^2 = b^3$. Poni $P = \{ 1, a \}$ e $Q = \{ 1, b, b^2 \}$. L'elemento $z$ commuta con $a$ e $b$, quindi le sue potenze si spostano in fondo. Per esempio, $a^3b^{-1}ab^4a^{-1} = (az)(b^2z^{-1})(a)(bz)(az^{-1}) = ab^2aba$. Le forme $(a, b; 1)$ e $(b, a; 1)$ sono diverse, quindi $a$ e $b$ non commutano.

**Non ridotto.** In $\mathbb{Z}/4 *_{\mathbb{Z}/2} \mathbb{Z}/6 = \langle s, u \mid s^4, u^6, s^2 = u^3 \rangle$ la parola $su^3s$ alterna, ma $u^3 \in C$, e $su^3s = s^4 = 1$.
:::

::: pitfall
Le applicazioni da $C$ devono essere iniettive. Per $A = \mathbb{Z}/2$, $B = \mathbb{Z}/3$ e $C = \mathbb{Z}$ con applicazioni suriettive, un generatore di $C$ avrebbe ordine $2$ e ordine $3$. Quindi il gruppo della @def:svk-amalgam è banale, e non contiene né $A$ né $B$.
:::

## L'albero di un amalgama

La forma normale è un cammino in un albero, in cui ogni lettera sceglie il lato successivo.

::: theorem thm:bsth-amalgam-tree (L'albero di un amalgama) {lean="none: Mathlib has no Bass-Serre trees"}
Sia $G = A *_C B$. Sia $T$ il grafo i cui vertici sono le classi laterali $gA$ e le classi laterali $gB$, e i cui lati sono le classi laterali $gC$, dove $gC$ parte da $gA$ e arriva a $gB$. Allora $T$ è un albero. $G$ agisce su di esso a sinistra senza inversioni, con un'orbita di lati e due orbite di vertici. I vertici $A$ e $B$ e il lato che li unisce hanno gli stabilizzatori $A$, $B$ e $C$.
:::

::: proof
Trattiamo $gA$ e $gB$ come distinti anche se gli insiemi coincidono. L'azione conserva i due tipi, quindi non ha inversioni. Le orbite e gli stabilizzatori seguono dalla definizione.

*Connesso.* Il lato $gC$ unisce $gA$ e $gB$, e $gaC$ unisce $gaA = gA$ e $gaB$ per $a \in A$. Quindi $gB$ e $gaB$ stanno nella stessa componente, e così pure $gA$ e $gbA$ per $b \in B$. Poiché $A$ e $B$ generano $G$, c'è una sola componente.

*Nessun ciclo.* Supponi che un cammino chiuso di lunghezza positiva abbia lati distinti. Il cammino alterna i due tipi di vertici, quindi la sua lunghezza è $2n$, e possiamo farlo partire da un vertice $gA$. Siano $h_1C, \dots, h_{2n}C$ i suoi lati. Due lati consecutivi si incontrano in una classe laterale di $B$ o di $A$, e sono diversi. Quindi $h_{i+1} = h_ig_i$ con $g_i \in B \setminus C$ per $i$ dispari e $g_i \in A \setminus C$ per $i$ pari. Il primo e l'ultimo lato si incontrano in $gA = h_1A$, quindi $h_{2n} \in h_1A$. Allora il prodotto $g_1g_2 \cdots g_{2n-1}$ sta in $A$. È un prodotto ridotto che inizia in $B \setminus C$, quindi per il @cor:bsth-amalgam-reduced non sta né in $C$ né in $A \setminus C$, una contraddizione.
:::

La valenza del vertice $gA$ è l'indice $[A : C]$, e la valenza di $gB$ è $[B : C]$. La @fig:bsth-amalgam mostra l'albero per $\mathbb{Z}/4 *_{\mathbb{Z}/2} \mathbb{Z}/6$.

::: figure fig:bsth-amalgam {fig=g17-bsth-amalgam width=0.95}
L'albero di $\langle s \rangle *_C \langle u \rangle$ con $s^4 = u^6 = 1$ e $s^2 = u^3$, vicino al lato $C$ (spesso). I quadrati sono classi laterali di $A = \langle s \rangle$ con valenza $2$, e i punti sono classi laterali di $B = \langle u \rangle$ con valenza $3$. Il nome $g$ su un quadrato sta per $gA$, e su un punto per $gB$.
:::

In topologia gli amalgami vengono da spazi incollati.

::: example ex:bsth-surface-separating (Una curva che separa una superficie)
Sia $M_2$ la superficie chiusa di genere $2$, con $\pi_1(M_2) = \langle a, b, c, d \mid [a, b][c, d] \rangle$ (@prop:svk-surfaces). La curva $\gamma$ nella @fig:bsth-surface la taglia in due superfici di genere $1$ ognuna con un bordo. I loro gruppi sono i gruppi liberi $F(a, b)$ e $F(c, d)$, e $\gamma$ è $[a, b]$ nel primo e $[c, d]^{-1}$ nel secondo. Per il teorema di van Kampen (@thm:svk-van-kampen), $\pi_1(M_2) = F(a, b) *_{\mathbb{Z}} F(c, d)$ con $[a, b] = [d, c]$. Tutte e due le applicazioni da $\mathbb{Z}$ sono iniettive, poiché un commutatore $\neq 1$ in un gruppo libero ha ordine infinito. Per il @cor:bsth-amalgam-reduced, $a$ e $b$ generano un gruppo libero in $\pi_1(M_2)$.
:::

::: figure fig:bsth-surface {fig=g17-bsth-surface width=0.9}
La superficie di genere $2$ e due curve. A sinistra: $\gamma$ la separa in due pezzi. A destra: la curva $a$ non la separa, e la superficie tagliata è un pezzo con due bordi.
:::

::: check chk:bsth-amalgam
1. Che che che che che che cos'è $A *_C B$ se $C = A$? Descrivi il suo albero.
2. Quali elementi di $\mathbb{Z}/2 * \mathbb{Z}/3$ fissano il vertice $s\langle u \rangle$ dell'albero?
3. Trova la forma normale di $bab^{-1}a^{-1}$ nel gruppo trifoglio.
:::
