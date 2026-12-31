---
title: Applicazioni dispari
source: content/G9-differential-topology/03-intersection-mod-2/06-mint-borsuk-ulam.md
source_hash: "2497d57b"
translator: agent
reviewed_by: ""
---

Un'applicazione $f$ tra sfere è dispari se $f(-\mathbf{x}) = -f(\mathbf{x})$. Un'applicazione dispari $S^n \to S^n$ può essere deformata a un'applicazione costante? Il suo grado è sempre dispari, quindi la risposta è no. Questo fatto è il teorema di Borsuk e Ulam [@borsuk1933], e dimezza $n$ insiemi alla volta.

## Il grado di un'applicazione dispari

::: lemma lem:mint-odd-smooth (Le applicazioni dispari possono essere rese lisce) {lean="none: a step of the proof of the degree theorem for odd maps"}
Ogni applicazione dispari continua $f \colon S^m \to S^k$ è omotopa a un'applicazione dispari liscia.
:::

::: proof
Per il @lem:trnv-euclidean esiste un'applicazione liscia $g_0 \colon S^m \to \mathbb{R}^{k+1}$ con $|g_0 - f| < 1$. Sia $g_1(\mathbf{x}) = \frac12 (g_0(\mathbf{x}) - g_0(-\mathbf{x}))$. Questa applicazione è liscia e dispari. Poiché $f$ è dispari, $|g_1 - f| < 1$, quindi il segmento da $f(\mathbf{x})$ a $g_1(\mathbf{x})$ non contiene $\mathbf{0}$. Dividi i punti dei segmenti per le loro lunghezze. Questa è un'omotopia da $f$ a $g_1/|g_1|$.
:::

::: theorem thm:mint-odd-map (Le applicazioni dispari hanno grado 1) {lean="none: Mathlib has no degree of a smooth map"}
Sia $n \geq 1$ e sia $f \colon S^n \to S^n$ continua e dispari. Allora $\deg_2 f = 1$.
:::

La dimostrazione si basa su un emisfero e lo confronta con il suo bordo, che è una sfera con una dimensione in meno.

::: proof
Per il @lem:mint-odd-smooth possiamo supporre che $f$ sia liscia. Sia $H = \{\mathbf{x} \in S^n : x_0 \geq 0\}$, con bordo $E = \{x_0 = 0\} \cong S^{n-1}$. L'immagine $f(E)$ ha misura nulla. Quindi per il teorema di Sard esiste un valore regolare $\mathbf{a}$ di $f$ con $\mathbf{a} \notin f(E)$. Poiché $f$ è dispari, anche $-\mathbf{a}$ è un valore regolare, e $-\mathbf{a} \notin f(E)$.

Se $f(\mathbf{x}) = \mathbf{a}$ con $\mathbf{x} \notin H$, allora $-\mathbf{x} \in H$ e $f(-\mathbf{x}) = -\mathbf{a}$. Quindi
$$ \# f^{-1}(\mathbf{a}) = \# \{\mathbf{x} \in H : f(\mathbf{x}) = \mathbf{a} \text{ oppure } f(\mathbf{x}) = -\mathbf{a}\} . $$ {#eq:mint-half-count}
Sia $\varphi \colon H \to \mathbf{a}^\perp \cong \mathbb{R}^n$ l'applicazione $\varphi(\mathbf{x}) = f(\mathbf{x}) - (f(\mathbf{x}) \cdot \mathbf{a})\mathbf{a}$. I suoi zeri sono i punti nell'@eq:mint-half-count, e nessuno di essi sta in $E$. Lo spazio tangente di $S^n$ in $\pm\mathbf{a}$ è $\mathbf{a}^\perp$, quindi $d\varphi$ coincide con $df$ lì, e $\mathbf{0}$ è un valore regolare di $\varphi$. Dimostriamo per induzione su $n$ che il numero degli zeri è dispari.

*$n = 1$.* L'emisfero $H$ è un intervallo, e $\varphi$ è una funzione reale su di esso. Agli estremi assume valori opposti che non sono $0$, poiché $\varphi$ è dispari su $E$. In ogni zero cambia segno, poiché la derivata non è $0$. Quindi il numero degli zeri è dispari.

*$n \geq 2$.* Per la parte 3 della @prop:mint-winding il numero degli zeri è congruente a $W_2(\varphi|_E, \mathbf{0})$. Questo è il grado di $\varphi/|\varphi| \colon E \to S^{n-1}$, che è un'applicazione dispari tra sfere di dimensione $n - 1$. Per l'ipotesi induttiva è $1$.
:::

::: example ex:mint-odd-cube (Il cubo sulla circonferenza)
Sia $f(z) = z^3$ su $S^1$ e $\mathbf{a} = i$, e sia $H$ il semipiano superiore. Questo è $\{x_0 \geq 0\}$ se $x_0$ è la parte immaginaria. Su $H$ i valori $\pm i$ si assumono agli angoli $30^\circ$, $90^\circ$ e $150^\circ$, con $f = i, -i, i$. Il punto a $90^\circ$ sta per il suo opposto a $270^\circ$. Quindi $f^{-1}(i)$ è costituito dai punti a $30^\circ$, $150^\circ$ e $270^\circ$. La @fig:mint-odd-map lo mostra, insieme alla funzione $\varphi$, la parte reale di $z^3$, che è $\cos 3\theta$. Passa da $1$ a $-1$ con tre zeri.
:::

::: figure fig:mint-odd-map {fig=g9-mint-odd-map width=0.9}
(a) I tre punti dell'emisfero superiore dove $z^3 = \pm i$. Il punto vuoto è l'opposto del punto a $90^\circ$, e lì $z^3 = i$. (b) La funzione $\varphi(\theta) = \cos 3\theta$ sull'emisfero. I suoi valori agli estremi sono opposti, quindi il numero dei suoi zeri semplici è dispari.
:::

## Zeri comuni

::: corollary cor:mint-common-zero (Teorema di Borsuk e Ulam) {lean="none: Mathlib has no theorem of Borsuk and Ulam"}
Sia $n \geq 1$.

1. Non esiste un'applicazione dispari continua $S^n \to S^{n-1}$.
2. $n$ funzioni dispari continue $S^n \to \mathbb{R}$ hanno uno zero comune.
3. Per ogni $f \colon S^n \to \mathbb{R}^n$ continua esiste un $\mathbf{x}$ tale che $f(\mathbf{x}) = f(-\mathbf{x})$.
:::

::: proof
1. Componi un'applicazione del genere con l'inclusione di $S^{n-1}$ come equatore di $S^n$. Il risultato è un'applicazione dispari $S^n \to S^n$ che non è suriettiva, quindi il suo grado è $0$, in contraddizione con il @thm:mint-odd-map.
2. Se $f = (f_1, \dots, f_n)$ non avesse uno zero, $f/|f|$ sarebbe un'applicazione come nella parte 1.
3. Usa la parte 2 per le componenti di $f(\mathbf{x}) - f(-\mathbf{x})$.
:::

G5 dimostra la parte 3 con l'anello di coomologia di $\mathbb{R}P^n$ (@thm:cup-borsuk-ulam). Qui due teoremi sulla parità sono sufficienti.

::: corollary cor:mint-ham-sandwich (Un iperpiano dimezza $n$ insiemi) {lean="none: Mathlib has no theorem of Borsuk and Ulam"}
Siano $A_1, \dots, A_n \subset \mathbb{R}^n$ insiemi limitati e misurabili, con $n \geq 1$. Esiste un iperpiano tale che per ogni $i$ tutti e due i suoi semispazi contengono metà del volume di $A_i$.
:::

::: proof
Per $\mathbf{x} = (x_0, \mathbf{x}') \in S^n$ con $\mathbf{x}' \in \mathbb{R}^n$ sia $D_{\mathbf{x}} = \{\mathbf{y} \in \mathbb{R}^n : \mathbf{x}' \cdot \mathbf{y} + x_0 > 0\}$, e
$$ f_i(\mathbf{x}) = \operatorname{vol}(A_i \cap D_{\mathbf{x}}) - \operatorname{vol}(A_i \cap D_{-\mathbf{x}}) . $$
Ogni $f_i$ è dispari. È continua nei punti con $\mathbf{x}' \neq \mathbf{0}$ per il teorema della convergenza dominata, poiché l'iperpiano $\mathbf{x}' \cdot \mathbf{y} + x_0 = 0$ ha volume $0$. Nei due punti con $\mathbf{x}' = \mathbf{0}$ è costante, poiché gli insiemi sono limitati e stanno da una sola parte. Per il @cor:mint-common-zero esiste uno zero comune $\mathbf{x}$. Se $\mathbf{x}' \neq \mathbf{0}$, l'iperpiano di $\mathbf{x}$ dimezza tutti gli insiemi. Se $\mathbf{x}' = \mathbf{0}$, allora $f_i(\mathbf{x}) = \pm \operatorname{vol}(A_i) = 0$ per ogni $i$, e ogni iperpiano lo fa.
:::

Per $n = 2$ il corollario dimezza due insiemi limitati del piano con una retta, e per $n = 3$ tre corpi con un piano. Per tre insiemi nel piano la proposizione non vale: tre dischi i cui centri non sono allineati non hanno una retta che li dimezzi tutti.

::: check chk:mint-borsuk-ulam
1. Esiste un'applicazione dispari $S^2 \to S^2$ di grado $0$ modulo 2? Esiste un'applicazione dispari $S^1 \to S^2$?
2. In questo momento esistono due punti antipodali sulla Terra con la stessa temperatura e la stessa pressione atmosferica. Quale ipotesi fai?
3. Nella dimostrazione del @thm:mint-odd-map per $n = 1$, dove usiamo che $\mathbf{a}$ è un valore regolare?
:::
