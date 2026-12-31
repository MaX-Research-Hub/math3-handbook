---
title: Forme quadratiche e quozienti compatti
source: content/G12-lie-groups/12-lattices/07-mahl-cocompact.md
source_hash: "ce4aa8b7"
translator: agent
reviewed_by: ""
---

Il reticolo $SL(n, \mathbb{Z})$ non è cocompatto. L'aritmetica dà anche reticoli cocompatti, e il criterio di Mahler dimostra la compattezza in poche righe. Il dato di partenza è un'equazione senza soluzioni.

::: lemma lem:mahl-no-zero (Un'equazione senza soluzioni)
Se $x, y, z$ sono interi con $x^2 + y^2 = 3z^2$, allora $x = y = z = 0$.
:::

::: proof
Supponi che esista una soluzione diversa da $(0, 0, 0)$ e prendine una con $\max(|x|, |y|, |z|)$ il più piccolo possibile. Un quadrato dà resto $0$ o $1$ nella divisione per $3$. Quindi $3 \mid x^2 + y^2$ è possibile solo se $3 \mid x$ e $3 \mid y$. Allora $9 \mid 3z^2$, quindi $3 \mid z$. Ora $(x/3, y/3, z/3)$ è una soluzione più piccola, e questa è una contraddizione.
:::

::: lean lem:mahl-no-zero
:::

Sia $Q$ una forma quadratica in $n$ variabili a coefficienti interi, e sia
$$ H = \{ h \in SL(n, \mathbb{R}) : Q(hx) = Q(x) \text{ per ogni } x \} . $$ {#eq:mahl-form-group}
Questo è un sottogruppo chiuso, quindi è un gruppo di Lie (@thm:gsub-closed-subgroup). Agisce su $X_n$, e lo stabilizzatore di $\mathbb{Z}^n$ è $H_{\mathbb{Z}} = H \cap SL(n, \mathbb{Z})$, i *punti interi* di $H$. Se $Q$ è indefinita e non degenere, la maggior parte delle orbite di $H$ in $X_n$ è complicata, ma questa no.

::: lemma lem:mahl-closed-orbit (Un'orbita chiusa) {lean="none: not in Mathlib"}
L'orbita $H\mathbb{Z}^n = \{ h\mathbb{Z}^n : h \in H \}$ è un sottoinsieme chiuso di $X_n$.
:::

::: proof
Sia $h_k \in H$ con $h_k\mathbb{Z}^n \to g\mathbb{Z}^n$ in $X_n$. Allora esistono $\gamma_k \in SL(n, \mathbb{Z})$ con $h_k\gamma_k \to g$. Poiché $Q \circ h_k = Q$,
$$ Q \circ \gamma_k = Q \circ (h_k\gamma_k) \to Q \circ g . $$ {#eq:mahl-integral-forms}
Le forme $Q \circ \gamma_k$ hanno coefficienti interi. Una successione di interi convergente da un certo punto in poi è costante, quindi $Q \circ \gamma_k = Q \circ g$ per qualche $k$. Sia $h = g\gamma_k^{-1}$. Allora $\det h = 1$ e $Q \circ h = Q$, quindi $h \in H$ e $g\mathbb{Z}^n = h\mathbb{Z}^n$ sta nell'orbita.
:::

::: theorem thm:mahl-anisotropic (Forme senza zeri danno reticoli cocompatti) {lean="none: not in Mathlib"}
Sia $Q$ una forma quadratica a coefficienti interi e $Q(v) \ne 0$ per ogni $v \in \mathbb{Z}^n$ con $v \ne 0$. Allora $H/H_{\mathbb{Z}}$ è compatto, e $H_{\mathbb{Z}}$ è un reticolo cocompatto in $H$.
:::

::: proof
Esiste un numero $C > 0$ con $|Q(w)| \le C|w|^2$ per ogni $w \in \mathbb{R}^n$. Sia $h \in H$ e $v \in \mathbb{Z}^n \setminus \{0\}$. L'intero $Q(v)$ non è $0$, quindi
$$ 1 \le |Q(v)| = |Q(hv)| \le C|hv|^2 . $$ {#eq:mahl-gap}
Quindi $\ell(h\mathbb{Z}^n) \ge C^{-1/2}$ su tutta l'orbita. Per il @thm:mahl-mahler l'orbita ha chiusura compatta. È chiusa per il @lem:mahl-closed-orbit, quindi è compatta. Per la parte 2 della @prop:gsub-orbit l'applicazione $hH_{\mathbb{Z}} \mapsto h\mathbb{Z}^n$ è un omeomorfismo da $H/H_{\mathbb{Z}}$ all'orbita. Quindi $H/H_{\mathbb{Z}}$ è compatto. Per l'@exr:mahl-cocompact il sottogruppo discreto $H_{\mathbb{Z}}$ è un reticolo in $H$.
:::

::: example ex:mahl-anisotropic (La forma $x^2 + y^2 - 3z^2$)
Per il @lem:mahl-no-zero il teorema vale per $Q = x^2 + y^2 - 3z^2$. Possiamo prendere $C = 3$, quindi ogni reticolo $h\mathbb{Z}^3$ ha $\ell \ge 1/\sqrt3$. Il gruppo $H = SO(Q)$ è coniugato a $SO(2, 1)$ e non è compatto, ma $H/H_{\mathbb{Z}}$ è compatto.

Possiamo vedere questo quoziente. Le rette per $0$ su cui $Q$ è negativa sono i punti $(x, y, 1)$ con $x^2 + y^2 < 3$. Questo disco è un modello del piano iperbolico, e $H$ ci agisce con isometrie. Per un vettore $e$ con $Q(e) > 0$ la riflessione
$$ s_e(v) = v - \frac{2B(v, e)}{Q(e)}e , \qquad B(v, w) = v_1w_1 + v_2w_2 - 3v_3w_3 , $$ {#eq:mahl-reflection}
conserva $Q$, e $-s_e$ sta in $H$. Per $e = (1, -1, 0)$, $(0, 1, 0)$ e $(3, 0, 1)$ la matrice di $s_e$ ha elementi interi. I tre specchi sono le rette $x = y$, $y = 0$ e $x = 1$ nel disco. Racchiudono un triangolo con angoli $\frac\pi4$, $\frac\pi6$ e $\frac\pi2$ (@fig:mahl-anisotropic). Le sue immagini con $H_{\mathbb{Z}}$ ricoprono il disco senza sovrapposizioni, e ora lo dimostriamo. Il triangolo sta lontano dal bordo del disco, ed è questa la compattezza del teorema.

Sia $o = (0, 0, 1)$, e sia $V$ l'insieme dei vettori $\pm ho$ con $h \in H_{\mathbb{Z}}$ la cui ultima coordinata è positiva. Per $p = (x, y, 1)$ nel disco e $v = (a, b, c)$ in $V$ si ha $-B(p, v) = 3c - ax - by$. Poiché $a^2 + b^2 = 3c^2 - 3$ e $x^2 + y^2 < 3$, questa quantità è positiva, e solo un numero finito di $v \in V$ danno un valore sotto un dato limite. Quindi un $v \in V$ dà il valore minimo.

*Le immagini ricoprono il disco.* Un elemento di $H_{\mathbb{Z}}$ porta questo $v$ in $\pm o$. Quindi possiamo prendere $p$ nella sua orbita tale che $o$ dia il valore minimo, che è $3$. Le simmetrie del quadrato con vertici $(\pm1, \pm1)$ fissano $o$ e $V$, quindi possiamo anche supporre $0 \le y \le x$. Il vettore $s_e(o) = (3, 0, 2)$ per $e = (3, 0, 1)$ sta in $V$. Quindi $6 - 3x \ge 3$, cioè $x \le 1$, e $p$ sta nel triangolo.

*Le immagini non si sovrappongono.* Sia $v = (a, b, c) \in V$ con $v \ne o$. Allora $c \ge 2$ e $|a| + |b| \le 3c - 3$. Per $c \ge 5$ questo viene da $(|a| + |b|)^2 \le 2(a^2 + b^2) = 6(c^2 - 1) \le 9(c - 1)^2$. Per $c = 2$ e $c = 4$ la somma $a^2 + b^2$ è $9 = 3^2 + 0^2$ e $45 = 6^2 + 3^2$, senza altri quadrati, e per $c = 3$ è $24$, che non è somma di due quadrati. Per $p$ interno al triangolo si ha $0 < y < x < 1$, quindi $ax + by < |a| + |b| \le 3c - 3$. Quindi $o$ è l'unico vettore di $V$ con il valore minimo $3$. Se $h \in H_{\mathbb{Z}}$ porta $p$ in un altro punto interno al triangolo, allora $ho = \pm o$. Quindi $h$ agisce sul disco come una simmetria del quadrato, e solo l'identità porta un punto con $0 < y < x$ in un punto di questo tipo.
:::

::: figure fig:mahl-anisotropic {fig=g12-mahl-anisotropic width=0.62}
Il disco $x^2 + y^2 < 3$ come modello del piano iperbolico, con le immagini di un triangolo con i punti interi di $SO(Q)$, $Q = x^2 + y^2 - 3z^2$. Gli specchi sono rette in questo modello. Il triangolo scuro ha vertici $(0, 0)$, $(1, 0)$ e $(1, 1)$.
:::

Confronta con $\mathcal{F}$, che ha una cuspide. Per la forma $x^2 + y^2 - z^2$ il teorema non dice niente, perché $3^2 + 4^2 = 5^2$. In quel caso i punti interi formano un reticolo non cocompatto, e le terne di interi non nulli $(x, y, z)$ con $x^2 + y^2 = z^2$ sono le direzioni delle sue cuspidi.

Il teorema è un caso particolare di un risultato generale. Sia $G$ un gruppo semisemplice di matrici definito da polinomi a coefficienti razionali. Allora il gruppo $G_{\mathbb{Z}}$ delle sue matrici a elementi interi con inversa a elementi interi è un reticolo in $G_{\mathbb{R}}$ [@borelharishchandra1962]. È cocompatto esattamente quando tutte le matrici razionali in $G$ sono semisemplici, cioè diagonalizzabili su $\mathbb{C}$. Godement congetturò questo *criterio di compattezza*, ed esistono due dimostrazioni, in [@borelharishchandra1962] e [@mostowtamagawa1962]. Per $SO(Q)$ la condizione dice che $Q$ non ha uno zero razionale diverso da $0$, se $n \ge 3$.

::: check chk:mahl-cocompact
1. Verifica che $s_e$ ha elementi interi per $e = (3, 0, 1)$.
2. In quale punto della dimostrazione del @lem:mahl-closed-orbit usiamo che i coefficienti di $Q$ sono interi? Il lemma è vero per $Q = x^2 - \sqrt2y^2$ con la stessa dimostrazione?
3. Che cosa dice il @thm:mahl-anisotropic per $Q = x_1^2 + \dots + x_n^2$?
:::
