---
title: La trasformata di Fourier su $G$
source: content/N8-fourier-analysis/09-finite-abelian-groups/03-fagr-fourier.md
source_hash: "cadeb43f"
translator: agent
reviewed_by: ""
---

Il prodotto $\chi\psi$ di due caratteri di $G$ è un carattere, così come $\overline{\chi}$, con $\chi \overline{\chi} = \chi_0$. Quindi i caratteri formano un gruppo abeliano rispetto alla moltiplicazione, con $\chi_0$ come elemento neutro.

::: definition def:fagr-dual-group (Gruppo duale)
Il **duale di un gruppo abeliano finito** $G$, o suo gruppo duale, è l'insieme $\hat G$ dei caratteri di $G$, con la moltiplicazione $(\chi\psi)(x) = \chi(x)\psi(x)$.
:::

::: lean def:fagr-dual-group
:::

Per la @prop:fagr-cyclic-characters, $k \mapsto \chi_k$ è un omomorfismo biettivo da $\mathbb{Z}/N\mathbb{Z}$ al suo [[finite-dual-group|gruppo duale]]. Gli omomorfismi biettivi si chiamano isomorfismi, e $G \cong H$ vuol dire che ne esiste uno da $G$ a $H$. Quindi il duale di $\mathbb{Z}/N\mathbb{Z}$ è una copia di $\mathbb{Z}/N\mathbb{Z}$. Per un gruppo $G$ qualsiasi contiamo prima i caratteri. La dimostrazione li costruisce, un elemento alla volta.

::: theorem thm:fagr-dual-size (Numero di caratteri)
Sia $H$ un sottogruppo di $G$. Ogni carattere di $H$ è la restrizione di esattamente $|G| / |H|$ caratteri di $G$. In particolare,
$$ |\hat G| = |G| , $$ {#eq:fagr-dual-size}
e per ogni $x \ne 0$ in $G$ esiste un carattere $\chi$ di $G$ con $\chi(x) \ne 1$.
:::

::: proof
Se $H \ne G$, scegli $a \in G$ fuori da $H$, e sia $m$ il più piccolo intero positivo tale che $ma \in H$. Sia $K$ l'insieme di tutti gli $h + ja$ con $h \in H$ e $j \in \mathbb{Z}$. Questo è un sottogruppo. Ogni elemento di $K$ è $h + ja$ per una e una sola coppia con $h \in H$ e $0 \le j < m$. Per ottenere una coppia di questo tipo, sottrai multipli di $ma$. È l'unica: se $h + ja = h' + j'a$ con $0 \le j' \le j < m$, allora $(j - j')a \in H$, quindi $j = j'$ per la scelta di $m$, e $h = h'$. Quindi $|K| = m|H|$.

Sia $\psi$ un carattere di $H$. Se un carattere $\chi$ di $K$ estende $\psi$, allora $z = \chi(a)$ soddisfa $z^m = \chi(ma) = \psi(ma)$, e $\chi(h + ja) = \psi(h) z^j$, quindi $z$ determina $\chi$. Viceversa, sia $z$ uno dei $m$ numeri con $z^m = \psi(ma)$; hanno modulo $1$. Poni $\chi(h + ja) = \psi(h) z^j$ per $h \in H$ e $0 \le j < m$. Somma $h + ja$ e $h' + j'a$. Se $j + j' < m$, allora il valore nella somma è $\psi(h + h') z^{j + j'}$, il prodotto dei due valori. Se $j + j' \ge m$, allora la somma è $(h + h' + ma) + (j + j' - m)a$, e il suo valore $\psi(h + h') \psi(ma) z^{j + j' - m} = \psi(h) \psi(h') z^{j + j'}$ è di nuovo il prodotto. Quindi $\chi$ è un carattere di $K$, e $\psi$ ha esattamente $m = |K|/|H|$ estensioni a $K$.

Se $K \ne G$, ripeti il passaggio con $K$ al posto di $H$. I sottogruppi crescono, quindi dopo un numero finito di passaggi raggiungono $G$. I numeri delle estensioni si moltiplicano, e il loro prodotto è $|G|/|H|$. Il sottogruppo $H = \{0\}$ ha un carattere, e questo dà l'@eq:fagr-dual-size.

Ora sia $x \ne 0$ di ordine $m \ge 2$, e sia $H = \{0, x, \dots, (m - 1)x\}$. La funzione $\psi(jx) = e^{2\pi i j/m}$ è un carattere di $H$ con $\psi(x) \ne 1$, e si estende a $G$.
:::

::: lean thm:fagr-dual-size
:::

Le funzioni $G \to \mathbb{C}$ formano uno spazio vettoriale di dimensione $|G|$. Per il @thm:fagr-orthogonality lì i caratteri sono ortonormali, e per l'@eq:fagr-dual-size il loro numero è la dimensione. Quindi i caratteri formano una base ortonormale delle funzioni su $G$.

## La trasformata e la sua inversa

::: definition def:fagr-fourier (Trasformata di Fourier su $G$)
La **trasformata di Fourier su gruppi abeliani finiti** è definita come segue. Manda una funzione $f : G \to \mathbb{C}$ alla funzione $\hat f : \hat G \to \mathbb{C}$ data da
$$ \hat f(\chi) = \langle \chi, f \rangle = \frac{1}{|G|} \sum_{x \in G} f(x) \, \overline{\chi(x)} . $$ {#eq:fagr-transform}
:::

::: lean def:fagr-fourier
:::

Su $G = \mathbb{Z}/N\mathbb{Z}$ scriviamo $\hat f(k)$ per $\hat f(\chi_k)$. Allora $\hat f(k) = \frac1N \sum_j f(j) e^{-2\pi i jk/N}$. Con la trasformata di A2 (@eq:fagr-unitary) applicata al vettore dei valori, $\hat f(k) = \frac{1}{\sqrt N} X_k$. Con le somme senza fattore $A_k$ degli algoritmi, $\hat f(k) = \frac1N A_k$.

::: theorem thm:fagr-inversion (Inversione di Fourier)
Per ogni funzione $f$ su $G$ e ogni $x \in G$
$$ f(x) = \sum_{\chi \in \hat G} \hat f(\chi) \, \chi(x) . $$ {#eq:fagr-inversion}
:::

::: proof
I caratteri formano una base, quindi $f = \sum_\psi c_\psi \psi$ con numeri $c_\psi$. Fai il prodotto scalare con $\chi$: per l'ortogonalità $\hat f(\chi) = \langle \chi, f \rangle = \sum_\psi c_\psi \langle \chi, \psi \rangle = c_\chi$.
:::

::: lean thm:fagr-inversion
:::

::: theorem thm:fagr-plancherel (Identità di Plancherel)
Per tutte le funzioni $f, g$ su $G$
$$ \frac{1}{|G|} \sum_{x \in G} \overline{f(x)} \, g(x) = \sum_{\chi \in \hat G} \overline{\hat f(\chi)} \, \hat g(\chi) , \qquad \frac{1}{|G|} \sum_{x \in G} |f(x)|^2 = \sum_{\chi \in \hat G} |\hat f(\chi)|^2 . $$ {#eq:fagr-plancherel}
:::

::: proof
Sviluppa $f$ e $g$ con l'@eq:fagr-inversion. Il primo membro è $\langle f, g \rangle = \sum_{\chi, \psi} \overline{\hat f(\chi)} \hat g(\psi) \langle \chi, \psi \rangle$, e per l'ortogonalità restano solo i termini con $\psi = \chi$. La seconda formula è il caso $g = f$.
:::

::: lean thm:fagr-plancherel
:::

::: example ex:fagr-four (Quattro punti)
Sia $f(j) = j + 1$ per $j = 0, 1, 2, 3$ su $\mathbb{Z}/4\mathbb{Z}$. Allora $\hat f = \big( \frac52, \frac{-1 + i}{2}, -\frac12, \frac{-1 - i}{2} \big)$, la metà del vettore $X$ della Sezione 9.1. La media di $|f|^2$ è $\frac{1 + 4 + 9 + 16}{4} = \frac{15}{2}$, e $\sum_k |\hat f(k)|^2 = \frac{25}{4} + \frac12 + \frac14 + \frac12 = \frac{15}{2}$. L'inversione in $j = 1$ dà $\frac52 + \frac{-1 + i}{2} i + \frac12 + \frac{-1 - i}{2}(-i) = 3 - \frac12 - \frac12 = 2$.
:::

Una massa puntiforme mostra i due aspetti della trasformata. Sia $\delta_a$ la funzione uguale a $1$ in $a$ e a $0$ altrove. Allora $\hat \delta_a(\chi) = \frac{1}{|G|} \overline{\chi(a)}$ ha lo stesso modulo per ogni $\chi$, e l'inversione dà la seconda forma dell'ortogonalità,
$$ \frac{1}{|G|} \sum_{\chi \in \hat G} \overline{\chi(a)} \, \chi(x) = \begin{cases} 1 & \text{se }  x = a , \\ 0 & \text{altrimenti.} \end{cases} $$ {#eq:fagr-dual-orthogonality}

## Convoluzione

::: definition def:fagr-convolution (Convoluzione su $G$)
La convoluzione di due funzioni $f, g$ su $G$ è
$$ (f * g)(x) = \frac{1}{|G|} \sum_{y \in G} f(x - y) \, g(y) . $$ {#eq:fagr-convolution}
:::

::: lean def:fagr-convolution
:::

Come sulla circonferenza (@thm:fser-convolution), è una media delle traslate di $f$, pesate con $g(y)$.

::: proposition prop:fagr-convolution (La convoluzione diventa un prodotto)
Siano $f, g$ funzioni su $G$, sia $a \in G$, e sia $\chi \in \hat G$.

1. La trasformata di $x \mapsto f(x - a)$ in $\chi$ è $\overline{\chi(a)} \hat f(\chi)$.
2. $\widehat{f * g}(\chi) = \hat f(\chi) \, \hat g(\chi)$. Quindi $f * g = g * f$.
3. $\widehat{fg}(\chi) = \sum_{\psi \in \hat G} \hat f(\psi) \, \hat g(\chi \overline{\psi})$.
:::

::: proof
1. Poni $x = u + a$ in $\frac{1}{|G|} \sum_x f(x - a) \overline{\chi(x)}$. Poiché $\overline{\chi(u + a)} = \overline{\chi(u)} \, \overline{\chi(a)}$, la somma è $\overline{\chi(a)} \hat f(\chi)$.
2. La funzione $f * g$ è la media su $y$ delle traslate $f(\,\cdot - y)$ moltiplicate per $g(y)$. La trasformata è lineare, quindi la parte 1 dà $\widehat{f * g}(\chi) = \frac{1}{|G|} \sum_y g(y) \overline{\chi(y)} \hat f(\chi) = \hat f(\chi) \hat g(\chi)$. Il secondo membro non cambia quando si scambiano $f$ e $g$, e per l'inversione la trasformata determina la funzione.
3. Per l'inversione $fg = \sum_\psi \hat f(\psi) \, \psi g$. La trasformata di $\psi g$ in $\chi$ è $\langle \chi, \psi g \rangle = \langle \chi \overline{\psi}, g \rangle = \hat g(\chi \overline{\psi})$.
:::

::: lean prop:fagr-convolution
:::

## Il duale del duale

Un elemento $x \in G$ definisce una funzione su $\hat G$, la valutazione $e_x(\chi) = \chi(x)$. Ha modulo $1$, e $e_x(\chi\psi) = \chi(x)\psi(x) = e_x(\chi) e_x(\psi)$. Quindi $e_x$ è un carattere di $\hat G$.

::: theorem thm:fagr-double-dual (Il duale del duale)
L'applicazione $x \mapsto e_x$ è un isomorfismo da $G$ al gruppo duale di $\hat G$.
:::

::: proof
È un omomorfismo, poiché $e_{x + y}(\chi) = \chi(x + y) = \chi(x)\chi(y) = e_x(\chi) e_y(\chi)$. Se $e_x = e_y$, allora $\chi(x - y) = 1$ per ogni $\chi$, e l'ultima parte del @thm:fagr-dual-size dà $x = y$. Quindi l'applicazione è iniettiva. Per l'@eq:fagr-dual-size, applicata a $G$ e a $\hat G$, entrambi i gruppi hanno $|G|$ elementi, quindi l'applicazione è biettiva.
:::

::: lean thm:fagr-double-dual
:::

Se applichi la trasformata due volte e leggi il risultato su $G$, ottieni
$$ \hat{\hat f}(e_x) = \frac{1}{|\hat G|} \sum_{\chi \in \hat G} \hat f(\chi) \, \overline{\chi(x)} = \frac{1}{|G|} f(-x) , $$ {#eq:fagr-twice}
perché $\overline{\chi(x)} = \chi(-x)$ e l'inversione vale in $-x$. Per le somme senza fattore su $\mathbb{Z}/N\mathbb{Z}$, ciascuna delle due trasformate è $N$ volte più grande, quindi la doppia trasformata di $f$ è $N f(-j)$.

L'isomorfismo del @thm:fagr-double-dual dipende solo da $G$, senza nessuna scelta. Anche i gruppi $G$ e $\hat G$ sono isomorfi, ma in modo meno diretto. Il teorema di struttura dice che ogni gruppo abeliano finito è isomorfo a un prodotto di gruppi ciclici $\mathbb{Z}/N_1\mathbb{Z} \times \dots \times \mathbb{Z}/N_r\mathbb{Z}$. Qui è solo enunciato; lo dimostra A3, *Gruppi*. Con la @prop:fagr-cyclic-characters e la @prop:fagr-product ottieni $\hat G \cong G$. L'isomorfismo dipende da come si scrive $G$ come prodotto. Nessuna delle dimostrazioni precedenti usa il teorema di struttura.

::: check chk:fagr-fourier
1. Un sottogruppo $H$ di $G$ ha $4$ elementi e $|G| = 24$. Quanti caratteri di $G$ hanno valore $1$ su tutto $H$?
2. Quanto vale $\hat \chi$ per un carattere $\chi$ di $G$?
3. Quale funzione $g$ soddisfa $f * g = f$ per ogni $f$?
:::
