---
title: Radici dell'unità
source: content/S23-vectors-and-complex-numbers/10-roots-of-unity/01-unity-equation.md
source_hash: "3eba03bf"
translator: agent
reviewed_by: ""
---

L'equazione $z^2 = 1$ ha le due soluzioni $1$ e $-1$. L'equazione $z^4 = 1$ ne ha quattro: $1$, $i$, $-1$ e $-i$. Per esempio $i^4 = (i^2)^2 = (-1)^2 = 1$. Quante soluzioni ha $z^n = 1$, e dove si trovano nel piano?

## Risolvere con la forma trigonometrica

Una soluzione non è $0$, perché $0^n = 0$. Possiamo quindi scriverla in [[polar-form|forma trigonometrica]], $z = r(\cos\theta + i\sin\theta)$ con $r > 0$. Per la [[de-moivre-formula|formula di De Moivre]],
$$ z^n = r^n(\cos n\theta + i\sin n\theta). $$
Il numero $1$ ha modulo $1$ e argomento $0$. Due numeri in forma trigonometrica sono uguali esattamente quando hanno lo stesso modulo e i loro angoli differiscono di un multiplo intero di $2\pi$ (Capitolo 8). Quindi $z^n = 1$ esattamente quando
$$ r^n = 1 \quad\text{e}\quad n\theta = 2\pi k \text{ per un intero } k. $$
Il modulo $r$ è un numero reale positivo, e l'unico numero reale positivo con $r^n = 1$ è $r = 1$. L'angolo è $\theta = \frac{2\pi k}{n}$.

Quindi tutte le soluzioni stanno sulla circonferenza goniometrica, agli angoli $0, \frac{2\pi}{n}, \frac{4\pi}{n}, \dots$. Da un valore di $k$ al successivo l'angolo aumenta di $\frac{2\pi}{n}$. Per $k = n$ l'angolo è $2\pi$ e si torna al punto $1$ di $k = 0$. Quindi i valori $k = 0, 1, \dots, n - 1$ danno tutte le soluzioni. Danno $n$ punti distinti, perché i loro angoli stanno nell'intervallo $[0, 2\pi)$ e sono tutti diversi.

::: definition def:uni-root-of-unity (Radice dell'unità)
Sia $n \ge 1$ un numero intero. Un numero complesso $z$ con $z^n = 1$ è una **radice $n$-esima dell'unità**.
:::

::: lean def:uni-root-of-unity
:::

La parola «unità» è un nome antico del numero uno. La prima delle radici $n$-esime dell'unità dopo $1$ ha una sua lettera:
$$ \omega = \cos\frac{2\pi}{n} + i\sin\frac{2\pi}{n}. $$ {#eq:uni-omega}
Per la formula di De Moivre, le potenze di $\omega$ sono $\omega^k = \cos\frac{2\pi k}{n} + i\sin\frac{2\pi k}{n}$. Sono esattamente le soluzioni che abbiamo trovato. Ogni moltiplicazione per $\omega$ ruota il piano attorno a $0$ dell'angolo $\frac{2\pi}{n}$ (@fig:unity-powers).

::: figure fig:unity-powers {fig=s23-unity-powers width=0.55}
Le radici ottave dell'unità sono le potenze di $\omega = \cos\frac{2\pi}{8} + i\sin\frac{2\pi}{8}$. Ogni moltiplicazione per $\omega$ ruota di $\frac{2\pi}{8} = 45^\circ$, e dopo otto rotazioni $\omega^8 = 1$.
:::

::: theorem thm:uni-roots-of-unity (Le radici n-esime dell'unità)
Sia $n \ge 1$ un numero intero e sia $\omega$ come nell'@eq:uni-omega. L'equazione $z^n = 1$ ha esattamente $n$ soluzioni,
$$ \omega^k = \cos\frac{2\pi k}{n} + i\sin\frac{2\pi k}{n}, \qquad k = 0, 1, \dots, n - 1. $$ {#eq:uni-roots}
Stanno tutte sulla circonferenza goniometrica. Per $n \ge 3$ sono i vertici di un poligono regolare di $n$ lati con un vertice in $1$.
:::

::: proof
Il calcolo che precede la Definizione mostra che $z^n = 1$ esattamente quando $z = \cos\frac{2\pi k}{n} + i\sin\frac{2\pi k}{n}$ per un intero $k$. Mostra anche che $k = 0, 1, \dots, n - 1$ danno $n$ numeri distinti, e che non ce ne sono altri. Per la formula di De Moivre questi numeri sono $\omega^k$.

Per il poligono, la moltiplicazione per $\omega$ ruota il piano attorno a $0$ di $\frac{2\pi}{n}$ (Capitolo 8). Questa rotazione porta $\omega^k$ in $\omega^{k + 1}$ per ogni $k$, e porta $\omega^{n - 1}$ in $\omega^n = 1$. Quindi porta ogni lato del poligono $1, \omega, \dots, \omega^{n - 1}$ nel lato successivo, e ogni angolo nell'angolo successivo. Una rotazione conserva lunghezze e angoli. Quindi tutti i lati sono uguali, tutti gli angoli sono uguali, e il poligono è regolare (@fig:unity-polygons).
:::

::: lean thm:uni-roots-of-unity
:::

::: figure fig:unity-polygons {fig=s23-unity-polygons width=1.0}
Le radici $n$-esime dell'unità per $n = 3, 4, 5, 6$. In ogni pannello sono i vertici di un poligono regolare nella circonferenza goniometrica, con un vertice in $1$, e il vertice successivo è $\omega$.
:::

Nella forma esponenziale del Capitolo 9, $\omega = e^{2\pi i/n}$ e $\omega^k = e^{2\pi i k/n}$. Entrambe le forme dicono la stessa cosa: modulo $1$, angolo $\frac{2\pi k}{n}$.

::: example ex:uni-cube
Per $n = 3$, l'@eq:uni-roots dà
$$ 1, \qquad \omega = \cos\frac{2\pi}{3} + i\sin\frac{2\pi}{3} = -\frac{1}{2} + \frac{\sqrt{3}}{2}\,i, \qquad \omega^2 = -\frac{1}{2} - \frac{\sqrt{3}}{2}\,i. $$
Possiamo verificarlo senza angoli. Poiché $z^3 - 1 = (z - 1)(z^2 + z + 1)$, le soluzioni sono $1$ e le radici di $z^2 + z + 1 = 0$. Il discriminante è $-3$, e $i\sqrt{3}$ è una sua radice quadrata. Quindi la formula risolutiva dà $z = \frac{-1 \pm i\sqrt{3}}{2}$, gli stessi due numeri. Sono i vertici di un triangolo equilatero, come nel primo pannello della @fig:unity-polygons.
:::

::: example ex:uni-sixth
Per $n = 6$, $\omega = \cos 60^\circ + i\sin 60^\circ = \frac{1}{2} + \frac{\sqrt{3}}{2}\,i$. Le sei radici seste dell'unità sono
$$ \pm 1, \qquad \pm\left(\frac{1}{2} + \frac{\sqrt{3}}{2}\,i\right), \qquad \pm\left(\frac{1}{2} - \frac{\sqrt{3}}{2}\,i\right). $$
Qui $\omega^3 = \cos 180^\circ + i\sin 180^\circ = -1$, e $\omega^{k + 3} = -\omega^k$. I sei punti sono i vertici dell'esagono della @fig:unity-opening.
:::

## Potenze e coniugati

Le potenze di $\omega$ si ripetono: $\omega^n = 1$, quindi $\omega^{k + n} = \omega^k\,\omega^n = \omega^k$. Quindi $\omega^k$ dipende solo dal resto di $k$ nella divisione per $n$. Per $n = 6$, $\omega^{20} = \omega^{18}\,\omega^2 = \omega^2$, perché $18 = 3 \cdot 6$.

::: proposition prop:uni-powers (Regole per le radici dell'unità)
Sia $n \ge 1$ e sia $\omega$ come nell'@eq:uni-omega.

1. $\omega^j = 1$ esattamente quando $n$ divide $j$.
2. Il prodotto di due radici $n$-esime dell'unità è una radice $n$-esima dell'unità.
3. Per ogni radice $n$-esima dell'unità $z$ si ha $\frac{1}{z} = \overline{z}$, e anche questo numero è una radice $n$-esima dell'unità. In particolare $\overline{\omega^k} = \omega^{n - k}$.
:::

::: proof
1. Per l'@eq:uni-roots, $\omega^j = \cos\frac{2\pi j}{n} + i\sin\frac{2\pi j}{n}$, e questo è $1$ esattamente quando $\frac{2\pi j}{n}$ è un multiplo intero di $2\pi$, cioè quando $\frac{j}{n}$ è un intero.

2. Se $z^n = 1$ e $w^n = 1$, allora $(zw)^n = z^n w^n = 1$.

3. Una radice dell'unità ha modulo $1$, quindi $z\overline{z} = |z|^2 = 1$ e $\frac{1}{z} = \overline{z}$. Inoltre $\overline{z}^{\,n} = \overline{z^n} = \overline{1} = 1$. Infine $\omega^k\,\omega^{n - k} = \omega^n = 1$, quindi $\omega^{n - k} = \frac{1}{\omega^k} = \overline{\omega^k}$.
:::

::: lean prop:uni-powers
:::

La parte 3 dice che le radici $n$-esime dell'unità vengono a coppie di coniugati, immagini simmetriche rispetto all'asse reale. Una radice dell'unità che è uguale al proprio coniugato è reale. Le radici reali sono $1$, e $-1$ quando $n$ è pari.

::: pitfall pit:uni-real-root (Non estrarre la radice reale da entrambi i membri)
Da $z^4 = 1$ non segue che $z = 1$ oppure $z = -1$. Queste sono solo le soluzioni reali. La regola «estrai la radice quarta da entrambi i membri» viene dai numeri reali, dove $x^4 = 1$ ha due soluzioni. Nei numeri complessi $z^4 = 1$ ha quattro soluzioni, e $i$ e $-i$ si perdono con quella regola.
:::

::: pitfall pit:uni-count (Contare le radici una volta)
Gli angoli $\frac{2\pi k}{n}$ per $k = 0, 1, \dots, n$ sono $n + 1$ valori, ma $k = n$ dà lo stesso punto di $k = 0$. Le radici sono $n$, non $n + 1$. Un disegno aiuta: il poligono ha $n$ vertici.
:::

::: check chk:uni-roots
1. Scrivi le radici ottave dell'unità nella forma $a + bi$.
2. Per $n = 5$, scrivi $\omega^{12}$, $\omega^{-1}$ e $\overline{\omega^2}$ come $\omega^k$ con $0 \le k \le 4$.
3. $-i$ è una radice sesta dell'unità? È una radice dodicesima dell'unità?
:::
