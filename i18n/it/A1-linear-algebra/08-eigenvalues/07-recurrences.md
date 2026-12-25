---
title: Ricorrenze lineari
source: content/A1-linear-algebra/08-eigenvalues/07-recurrences.md
source_hash: "37da8594"
translator: agent
reviewed_by: ""
---

I numeri di Fibonacci iniziano con $F_0 = 0$ e $F_1 = 1$, e ogni numero successivo è la somma dei due precedenti:
$$ F_{k+2} = F_{k+1} + F_k , \qquad 0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, \dots $$ {#eq:eig-fibonacci}
Per trovare $F_{100}$ con la regola devi calcolare tutti i numeri precedenti. Gli autovalori danno una formula per $F_k$ senza ciclo e spiegano perché il rapporto $F_{k+1}/F_k$ tende al numero $1.618\ldots$.

## Da una ricorrenza a una matrice

La regola usa due numeri a ogni passo, quindi mettiamo due numeri in un vettore. Sia $\mathbf{u}_k = (F_{k+1}, F_k)$. Allora
$$ \mathbf{u}_{k+1} = \begin{bmatrix} F_{k+2} \\ F_{k+1} \end{bmatrix} = \begin{bmatrix} F_{k+1} + F_k \\ F_{k+1} \end{bmatrix} = \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}\begin{bmatrix} F_{k+1} \\ F_k \end{bmatrix} = F\mathbf{u}_k , $$
con la matrice $F = \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}$ e condizione iniziale $\mathbf{u}_0 = (1, 0)$. Quindi $\mathbf{u}_k = F^k\mathbf{u}_0$, e la questione riguarda le potenze di $F$. Una regola della forma $\mathbf{u}_{k+1} = A\mathbf{u}_k$ è una [ricorrenza lineare]{.idx}, oppure un'[equazione alle differenze]{.idx}. La @sec:diagonalization l'ha risolta per $A$ diagonalizzabile. Riprendiamo il risultato nella forma che ci serve.

::: proposition prop:eig-recurrence (Risolvere $\mathbf{u}_{k+1} = A\mathbf{u}_k$)
Sia $A$ una matrice $n \times n$ con una base di autovettori $\mathbf{v}_1, \dots, \mathbf{v}_n$ e autovalori $\lambda_1, \dots, \lambda_n$. Scriviamo la condizione iniziale come $\mathbf{u}_0 = c_1\mathbf{v}_1 + \dots + c_n\mathbf{v}_n$. Allora la soluzione di $\mathbf{u}_{k+1} = A\mathbf{u}_k$ è
$$ \mathbf{u}_k = A^k\mathbf{u}_0 = c_1\lambda_1^k\mathbf{v}_1 + c_2\lambda_2^k\mathbf{v}_2 + \dots + c_n\lambda_n^k\mathbf{v}_n . $$ {#eq:eig-recurrence}
:::

::: proof
Per la @prop:eig-powers, $A^k\mathbf{v}_i = \lambda_i^k\mathbf{v}_i$. Applichiamo $A^k$ alla somma che dà $\mathbf{u}_0$ e usiamo la linearità. Per induzione, la successione $A^k\mathbf{u}_0$ è l'unica successione con condizione iniziale $\mathbf{u}_0$ che soddisfa la regola.
:::

::: lean prop:eig-recurrence
:::

I coefficienti $c_i$ sono le coordinate di $\mathbf{u}_0$ nella base di autovettori, $\mathbf{c} = P^{-1}\mathbf{u}_0$, dove $P = [\mathbf{v}_1 \cdots \mathbf{v}_n]$. In pratica li trovi risolvendo $P\mathbf{c} = \mathbf{u}_0$.

## I numeri di Fibonacci

::: example ex:eig-fibonacci (Una formula per $F_k$)
La matrice $F$ ha traccia 1 e determinante $-1$, quindi $p_F(\lambda) = \lambda^2 - \lambda - 1$. Le radici sono
$$ \varphi = \frac{1 + \sqrt{5}}{2} \approx 1.618 \qquad\text{e}\qquad \psi = \frac{1 - \sqrt{5}}{2} \approx -0.618 . $$
Per una radice $r$ di $p_F$, il vettore $(r, 1)$ è un autovettore, poiché $F(r, 1) = (r + 1, r)$ e $r + 1 = r^2$. Quindi $\mathbf{v}_1 = (\varphi, 1)$ e $\mathbf{v}_2 = (\psi, 1)$. Poiché $\varphi - \psi = \sqrt{5}$,
$$ \mathbf{u}_0 = \begin{bmatrix} 1 \\ 0 \end{bmatrix} = \frac{1}{\sqrt{5}}\left( \begin{bmatrix} \varphi \\ 1 \end{bmatrix} - \begin{bmatrix} \psi \\ 1 \end{bmatrix} \right) . $$
Per la @prop:eig-recurrence, $\mathbf{u}_k = \frac{1}{\sqrt{5}}(\varphi^k\mathbf{v}_1 - \psi^k\mathbf{v}_2)$. La seconda componente di $\mathbf{u}_k$ è $F_k$:
$$ F_k = \frac{\varphi^k - \psi^k}{\sqrt{5}} . $$ {#eq:eig-binet}
Per $k = 10$: $\varphi^{10} \approx 122.992$ e $\psi^{10} \approx 0.008$, quindi $F_{10} = (122.992 - 0.008)/2.236 \approx 55.000$.
:::

L'@eq:eig-binet è la [formula di Binet]{.idx}. Tutti i numeri $F_k$ sono numeri interi, ma la formula li esprime con $\sqrt{5}$. Poiché $|\psi| < 1$, il termine $\psi^k/\sqrt{5}$ ha modulo minore di $1/2$ per ogni $k \ge 0$, e quindi $F_k$ è il numero intero più vicino a $\varphi^k/\sqrt{5}$.

La formula spiega anche la crescita. L'autovalore $\varphi$ è maggiore di $|\psi|$, quindi il termine con $\varphi^k$ prevale. I vettori $\mathbf{u}_k$ ruotano verso la retta passante per $\mathbf{v}_1 = (\varphi, 1)$, e il rapporto
$$ \frac{F_{k+1}}{F_k} = \frac{\varphi^{k+1} - \psi^{k+1}}{\varphi^k - \psi^k} \longrightarrow \varphi $$
quando $k \to \infty$. Il segno di $\psi$ è negativo, quindi il rapporto sta alternativamente sopra e sotto $\varphi$. La @fig:fibonacci-growth mostra entrambi i fatti.

::: figure fig:fibonacci-growth {fig=a1-fibonacci-growth}
(a) I vettori $\mathbf{u}_k = (F_{k+1}, F_k)$ per $k = 0, \dots, 7$, con la retta degli autovettori di $\varphi$ in colore. I punti si avvicinano alla retta degli autovettori da una parte e dall'altra. (b) I rapporti $F_{k+1}/F_k$ per $k = 1, \dots, 12$. Si alternano attorno a $\varphi \approx 1.618$ e la distanza si riduce del fattore $|\psi/\varphi| \approx 0.38$ a ogni passo.
:::

## Ricorrenze del secondo ordine

Lo stesso metodo risolve ogni ricorrenza $a_{k+2} = p\,a_{k+1} + q\,a_k$ con numeri costanti $p$ e $q$. Il vettore $\mathbf{u}_k = (a_{k+1}, a_k)$ soddisfa $\mathbf{u}_{k+1} = A\mathbf{u}_k$ con la [matrice compagna]{.idx}
$$ A = \begin{bmatrix} p & q \\ 1 & 0 \end{bmatrix} , \qquad p_A(\lambda) = \lambda^2 - p\lambda - q . $$ {#eq:eig-companion}
L'equazione caratteristica $\lambda^2 = p\lambda + q$ si ottiene dalla ricorrenza sostituendo $a_k$ con $\lambda^k$ e dividendo per $\lambda^k$. Per una radice $r$, il vettore $(r, 1)$ è un autovettore, perché $A(r, 1) = (pr + q, r) = (r^2, r)$.

::: corollary cor:eig-two-term (Due radici distinte)
Se $\lambda^2 - p\lambda - q$ ha due radici distinte $r_1$ e $r_2$, allora ogni soluzione di $a_{k+2} = p\,a_{k+1} + q\,a_k$ ha la forma
$$ a_k = c_1 r_1^k + c_2 r_2^k , $$
dove i numeri $c_1, c_2$ sono determinati da $a_0$ e $a_1$.
:::

::: proof
Gli autovalori $r_1 \neq r_2$ sono distinti, quindi $(r_1, 1)$ e $(r_2, 1)$ formano una base di autovettori per il @cor:distinct-eigenvalues. Per la @prop:eig-recurrence, $\mathbf{u}_k = c_1 r_1^k(r_1, 1) + c_2 r_2^k(r_2, 1)$ per opportuni $c_1, c_2$. La seconda componente è $a_k$. Per $k = 0$ e $k = 1$ la formula dà $c_1 + c_2 = a_0$ e $c_1 r_1 + c_2 r_2 = a_1$, un sistema con soluzione unica poiché $r_1 \neq r_2$.
:::

Se le radici sono complesse, la formula vale con $c_1, c_2$ complessi, e la @sec:complex-eigenvalues la trasforma in una formula reale con seni e coseni.

::: example ex:eig-two-term (Un'altra ricorrenza)
Risolviamo $a_{k+2} = a_{k+1} + 2a_k$ con $a_0 = 0$ e $a_1 = 1$. L'equazione $\lambda^2 - \lambda - 2 = (\lambda - 2)(\lambda + 1) = 0$ ha radici 2 e $-1$. Quindi $a_k = c_1 2^k + c_2(-1)^k$. La condizione iniziale dà $c_1 + c_2 = 0$ e $2c_1 - c_2 = 1$, quindi $c_1 = 1/3$ e $c_2 = -1/3$:
$$ a_k = \frac{2^k - (-1)^k}{3} : \quad 0, 1, 1, 3, 5, 11, 21, 43, \dots $$
Verifica con la regola: $a_4 = a_3 + 2a_2 = 3 + 2 = 5$, e la formula dà $(16 - 1)/3 = 5$.
:::

::: example ex:eig-repeated-root (Un controesempio)
La ricorrenza $a_{k+2} = 4a_{k+1} - 4a_k$ ha $\lambda^2 - 4\lambda + 4 = (\lambda - 2)^2$, con la radice doppia 2. La sua matrice compagna $\begin{bmatrix} 4 & -4 \\ 1 & 0 \end{bmatrix}$ non è diagonalizzabile: $A - 2I = \begin{bmatrix} 2 & -4 \\ 1 & -2 \end{bmatrix}$ ha rango 1. Il corollario non si applica, e la forma $c_1 2^k + c_2 2^k$ è troppo ristretta, perché non può dare insieme $a_0 = 0$ e $a_1 = 1$. Puoi verificare che $a_k = k\,2^{k-1}$ è la soluzione con questa condizione iniziale. In generale una radice doppia $r$ dà le soluzioni $(c_1 + c_2 k)r^k$, come mostra l'@exr:eig-double-root.
:::

::: pitfall pit:eig-recurrence-index
Il vettore è $\mathbf{u}_k = (a_{k+1}, a_k)$, quindi $a_k$ è la sua seconda componente, non la prima. Molti errori nella formula di Binet nascono dal leggere la componente sbagliata o dal partire da $\mathbf{u}_1$ invece che da $\mathbf{u}_0$.
:::

::: pitfall pit:eig-floating-binet
Su un computer, l'@eq:eig-binet dà cifre sbagliate per $k$ grande. Un numero in doppia precisione ha circa 16 cifre significative, e l'errore di arrotondamento di $\varphi^k$ cresce con $k$. In precisione doppia la formula arrotondata coincide con il calcolo esatto della ricorrenza fino a $k = 70$. Dopo, il primo valore sbagliato dipende da come la libreria calcola $\varphi^k$: con la funzione di potenza di Python è a $k = 71$, con quella di Go a $k = 76$. Per valori esatti usa la ricorrenza oppure le potenze di $F$ con numeri interi.
:::

::: check chk:eig-recurrences
1. Scrivi $a_{k+2} = 3a_{k+1} - 2a_k$ nella forma $\mathbf{u}_{k+1} = A\mathbf{u}_k$ e trova gli autovalori di $A$.
2. Risolvi la ricorrenza della domanda 1 con $a_0 = 1$ e $a_1 = 3$.
3. Quale autovalore decide la crescita dei numeri di Lucas $L_{k+2} = L_{k+1} + L_k$, $L_0 = 2$, $L_1 = 1$?
:::
