---
title: Approssimare funzioni
source: content/A1-linear-algebra/11-least-squares/05-approximation.md
source_hash: "576ef646"
translator: agent
reviewed_by: ""
---

Un sensore registra un segnale periodico 32 volte in ogni periodo. Vogliamo descrivere il segnale con poche onde, una costante più alcuni termini $\cos jt$ e $\sin jt$, e vogliamo la descrizione più vicina alle 32 letture. Questo è un problema di minimi quadrati con $2n + 1$ coefficienti incogniti. La sua matrice ha una proprietà speciale: le colonne sono ortogonali, quindi le equazioni normali sono diagonali e ogni coefficiente è un singolo prodotto scalare.

## Campioni come vettori

Fissiamo un numero intero $N \ge 3$ e gli $N$ istanti equispaziati $t_k = 2\pi k/N$ per $k = 0, 1, \dots, N - 1$ in un periodo $[0, 2\pi)$. Una funzione $f$ di periodo $2\pi$ dà il vettore dei suoi campioni
$$ \mathbf{f} = (f(t_0), f(t_1), \dots, f(t_{N-1})) \quad\text{in } \mathbb{R}^N . $$
Indichiamo con $\mathbf{c}_j$ e $\mathbf{s}_j$ i vettori dei campioni di $\cos jt$ e $\sin jt$. Allora $\mathbf{c}_0 = \mathbf{1}$ è il vettore di tutti 1. Un polinomio trigonometrico
$$ p(t) = A_0 + \sum_{j=1}^{n} (A_j \cos jt + B_j \sin jt) $$
ha vettore dei campioni $A_0\mathbf{c}_0 + \sum_j (A_j\mathbf{c}_j + B_j\mathbf{s}_j)$. Quindi il miglior $p$ nel senso dei minimi quadrati è dato dalla proiezione di $\mathbf{f}$ sul sottospazio generato da $\mathbf{c}_0, \mathbf{c}_1, \mathbf{s}_1, \dots, \mathbf{c}_n, \mathbf{s}_n$. Nel Capitolo 10 le funzioni $1, \cos x, \sin x, \dots$ erano ortogonali rispetto a un prodotto interno dato da un integrale (@ex:orth-orthonormal-lists). I loro campioni sono anch'essi ortogonali, rispetto al semplice prodotto scalare di $\mathbb{R}^N$.

La dimostrazione si basa su un fatto sui punti equispaziati lungo una circonferenza.

::: lemma lem:lsq-sum-zero (Somme su un giro completo)
Sia $m$ un numero intero con $0 < m < N$. Allora
$$ \sum_{k=0}^{N-1} \cos(m t_k) = 0 \qquad\text{e}\qquad \sum_{k=0}^{N-1} \sin(m t_k) = 0 . $$
:::

::: proof
Sia $\mathbf{z}_k = (\cos m t_k, \sin m t_k)$, un punto della circonferenza goniometrica all'angolo $m t_k = 2\pi mk/N$, e sia $\mathbf{S} = \mathbf{z}_0 + \dots + \mathbf{z}_{N-1}$. La rotazione $R$ di angolo $\theta = 2\pi m/N$ manda $\mathbf{z}_k$ in $\mathbf{z}_{k+1}$ e manda $\mathbf{z}_{N-1}$ nel punto di angolo $2\pi m$, che è $\mathbf{z}_0$. Quindi $R$ permuta i punti e $R\mathbf{S} = \mathbf{S}$, cioè $(R - I)\mathbf{S} = \mathbf{0}$. La matrice $R - I$ ha determinante $(\cos\theta - 1)^2 + \sin^2\theta = 2 - 2\cos\theta$. Non è 0, poiché $0 < \theta < 2\pi$. Quindi $R - I$ è invertibile e $\mathbf{S} = \mathbf{0}$. Le due componenti di $\mathbf{S}$ sono le due somme.
:::

La somma dei seni è 0 anche per $m = 0$ e, per $-N < m < 0$, poiché $\sin(-x) = -\sin x$ e $\cos(-x) = \cos x$, anche la somma dei coseni è 0.

::: proposition prop:discrete-fourier (Seni e coseni campionati sono ortogonali)
Sia $N \ge 3$ e siano $j$ e $l$ numeri interi con $0 \le j, l < N/2$. Allora i vettori $\mathbf{c}_0, \mathbf{c}_1, \mathbf{s}_1, \mathbf{c}_2, \mathbf{s}_2, \dots$ con indice inferiore a $N/2$ sono ortogonali e
$$ \mathbf{c}_0 \cdot \mathbf{c}_0 = N, \qquad \mathbf{c}_j \cdot \mathbf{c}_j = \mathbf{s}_j \cdot \mathbf{s}_j = \frac{N}{2} \quad (1 \le j < N/2) . $$
:::

::: proof
Le formule di Werner della trigonometria danno
$$ \begin{aligned} \mathbf{c}_j \cdot \mathbf{c}_l &= \tfrac12 \sum_k \bigl(\cos((j - l)t_k) + \cos((j + l)t_k)\bigr), \\ \mathbf{s}_j \cdot \mathbf{s}_l &= \tfrac12 \sum_k \bigl(\cos((j - l)t_k) - \cos((j + l)t_k)\bigr), \\ \mathbf{s}_j \cdot \mathbf{c}_l &= \tfrac12 \sum_k \bigl(\sin((j + l)t_k) + \sin((j - l)t_k)\bigr). \end{aligned} $$
Poiché $j$ e $l$ sono inferiori a $N/2$, i numeri $j + l$ e $j - l$ sono strettamente compresi tra $-N$ e $N$. Per il @lem:lsq-sum-zero e l'osservazione che lo segue, ogni somma di seni è 0, quindi $\mathbf{s}_j \cdot \mathbf{c}_l = 0$. Ogni somma di coseni è 0 a meno che il multiplo di $t_k$ che contiene sia 0, e in tal caso vale $N$. Per $j \neq l$ né $j - l$ né $j + l$ è 0, quindi $\mathbf{c}_j \cdot \mathbf{c}_l = \mathbf{s}_j \cdot \mathbf{s}_l = 0$. Per $j = l \ge 1$ solo $j - l$ è 0, il che dà $N/2$. Per $j = l = 0$ entrambi sono 0, e $\mathbf{c}_0 \cdot \mathbf{c}_0 = N$.
:::

## Coefficienti di Fourier

::: definition def:fourier-coefficient (Coefficiente di Fourier)
Sia $\mathbf{f}$ il vettore dei campioni di $f$ negli $N$ istanti $t_k$. I suoi **coefficienti di Fourier** discreti sono
$$ a_0 = \frac{1}{N}\,\mathbf{f} \cdot \mathbf{c}_0, \qquad a_j = \frac{2}{N}\,\mathbf{f} \cdot \mathbf{c}_j, \qquad b_j = \frac{2}{N}\,\mathbf{f} \cdot \mathbf{s}_j \qquad (1 \le j < N/2) . $$
:::

Quindi $a_0$ è la media dei campioni. Ogni coefficiente è il coefficiente $(\mathbf{f} \cdot \mathbf{v})/(\mathbf{v} \cdot \mathbf{v})$ della proiezione di $\mathbf{f}$ sulla retta per uno dei vettori ortogonali $\mathbf{v}$.

::: theorem thm:lsq-best-trigonometric (Il miglior polinomio trigonometrico)
Sia $1 \le n < N/2$. Tra tutti i polinomi trigonometrici $p$ di grado al massimo $n$, la somma dei quadrati $\sum_k (f(t_k) - p(t_k))^2$ è minima per
$$ p(t) = a_0 + \sum_{j=1}^{n} (a_j \cos jt + b_j \sin jt) , $$
con i coefficienti di Fourier di $\mathbf{f}$, e la somma minima è
$$ \lVert \mathbf{f} \rVert^2 - N a_0^2 - \frac{N}{2}\sum_{j=1}^{n} (a_j^2 + b_j^2) . $$
:::

::: proof
Il vettore dei campioni di $p$ varia nel sottospazio generato $W$ dai $2n + 1$ vettori $\mathbf{c}_0, \mathbf{c}_1, \mathbf{s}_1, \dots, \mathbf{c}_n, \mathbf{s}_n$, che sono ortogonali e non nulli per la @prop:discrete-fourier. Per la @prop:orth-projection-formula, applicata a questi vettori divisi per le loro lunghezze, la proiezione di $\mathbf{f}$ su $W$ è la somma dei termini $\frac{\mathbf{f} \cdot \mathbf{v}}{\mathbf{v} \cdot \mathbf{v}}\,\mathbf{v}$, e questi coefficienti sono $a_0$, $a_j$ e $b_j$. Per il @thm:best-approximation la proiezione $\mathbf{p}$ è il punto più vicino di $W$. Poiché $\mathbf{f} - \mathbf{p}$ è ortogonale a $\mathbf{p}$, $\lVert \mathbf{f} - \mathbf{p} \rVert^2 = \lVert \mathbf{f} \rVert^2 - \lVert \mathbf{p} \rVert^2$, e $\lVert \mathbf{p} \rVert^2$ è la somma dei quadrati delle lunghezze dei termini ortogonali, $N a_0^2 + \frac{N}{2}\sum (a_j^2 + b_j^2)$.
:::

::: lean thm:lsq-best-trigonometric
:::

Le colonne della matrice dei minimi quadrati sono ortogonali, quindi $A^{\mathsf T}A$ è diagonale e risolvere le equazioni normali richiede una sola divisione per incognita. C'è un secondo vantaggio. Quando aggiungiamo i termini di grado $n + 1$, i coefficienti di grado fino a $n$ restano gli stessi. Con colonne non ortogonali, come le potenze $1, t, t^2, \dots$ della @sec:fitting, ogni nuova colonna modifica tutti i coefficienti precedenti.

::: example ex:lsq-square-wave (Un'onda quadra)
Sia $f$ l'onda quadra di valore $1$ su $(0, \pi)$, $-1$ su $(\pi, 2\pi)$ e $0$ in $0$ e $\pi$, e prendiamo $N = 32$. Allora $\lVert \mathbf{f} \rVert^2 = 30$, poiché due campioni sono 0. La funzione è dispari, $f(-t) = -f(t)$, e i campioni si accoppiano in modo che ogni $a_j$ sia 0. Soddisfa inoltre $f(t + \pi) = -f(t)$, il che rende nullo ogni $b_j$ con $j$ pari. Gli altri sono
$$ b_1 = 1.269, \qquad b_3 = 0.412, \qquad b_5 = 0.234, \qquad b_7 = 0.152 . $$
Per il @thm:lsq-best-trigonometric le somme dei quadrati degli errori con i termini fino a $\sin t$, fino a $\sin 3t$ e fino a $\sin 7t$ sono $30 - 16 b_1^2 = 4.23$, poi $1.51$, poi $0.27$. La @fig:fourier-square-wave disegna i tre polinomi trigonometrici.
:::

::: figure fig:fourier-square-wave {fig=a1-fourier-square-wave width=1}
I migliori polinomi trigonometrici per 32 campioni di un'onda quadra, con i termini fino a $\sin t$, fino a $\sin 3t$ e fino a $\sin 7t$. I punti sono i campioni. Le somme dei quadrati degli errori nei campioni sono $4.23$, $1.51$ e $0.27$.
:::

La figura che sta dietro al calcolo è quella all'inizio di questo capitolo, in $\mathbb{R}^{32}$ al posto di $\mathbb{R}^3$. I vettori $\mathbf{s}_1/4$ e $\mathbf{s}_3/4$ sono ortonormali e generano un piano. La proiezione di $\mathbf{f}$ su di esso ha coordinate $\mathbf{f} \cdot \mathbf{s}_1/4 = 4b_1 = 5.08$ e $4b_3 = 1.65$, e il residuo ha lunghezza $\sqrt{1.51} \approx 1.23$. Questi tre numeri collocano $\mathbf{f}$ in uno spazio di dimensione 3, come mostra la @fig:fourier-projection.

::: figure fig:fourier-projection {fig=a1-fourier-projection width=0.7}
L'onda quadra campionata $\mathbf{f}$ in $\mathbb{R}^{32}$, disegnata nelle tre direzioni $\mathbf{s}_1/4$, $\mathbf{s}_3/4$ e quella del residuo. La sua proiezione sul piano del $\sin t$ e del $\sin 3t$ campionati è $5.08\,\mathbf{s}_1/4 + 1.65\,\mathbf{s}_3/4$, e il residuo è ortogonale al piano.
:::

Al crescere di $N$, le somme nei coefficienti diventano integrali. La somma $\frac{2}{N}\sum_k f(t_k)\sin(j t_k)$ è $\frac{1}{\pi}$ volte una somma di Riemann di $f(t)\sin jt$ con passo $2\pi/N$, quindi per una funzione con pochi salti tende a $\frac{1}{\pi}\int_0^{2\pi} f(t)\sin jt\,dt$. Per l'onda quadra questo limite è $4/(\pi j)$, cioè $1.273$, $0.424$, $0.255$ e $0.182$ per $j = 1, 3, 5, 7$. I coefficienti dell'esempio sono un po' più piccoli. Questi limiti sono i coefficienti di Fourier classici, cioè i coefficienti della proiezione nello spazio delle funzioni con il prodotto interno dell'@ex:orth-orthonormal-lists. Le somme infinite si studiano nei volumi successivi di analisi.

::: pitfall pit:lsq-aliasing
I campioni non riescono a distinguere un'onda veloce da una lenta. Per $N = 4$ i campioni di $\sin 3t$ in $0, \tfrac{\pi}{2}, \pi, \tfrac{3\pi}{2}$ sono $(0, -1, 0, 1)$, cioè i campioni di $-\sin t$. In generale $\cos((N - j)t)$ e $\cos jt$ hanno gli stessi campioni. È per questo che la @prop:discrete-fourier si ferma a $j = N/2$. Per $j = N/2$ con $N$ pari il vettore $\mathbf{s}_{N/2}$ è $\mathbf{0}$, mentre $\mathbf{c}_{N/2} = (1, -1, 1, \dots)$ ha quadrato della lunghezza $N$, non $N/2$.
:::

::: check chk:approximation
1. Per $N = 4$, scrivi i vettori $\mathbf{c}_0$, $\mathbf{c}_1$ e $\mathbf{s}_1$ e verifica che sono ortogonali.
2. Calcola i coefficienti di Fourier discreti $a_0$, $a_1$ e $b_1$ dei campioni $\mathbf{f} = (1, 2, 3, 2)$ con $N = 4$.
3. Perché i coefficienti precedenti restano gli stessi quando aggiungi un termine $\cos(n + 1)t$?
:::
