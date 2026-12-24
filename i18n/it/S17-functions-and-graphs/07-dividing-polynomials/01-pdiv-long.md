---
title: Divisione tra polinomi
source: content/S17-functions-and-graphs/07-dividing-polynomials/01-pdiv-long.md
source_hash: "41430318"
translator: agent
reviewed_by: ""
---

Per dividere 2857 per 13 con carta e penna, lavoriamo da sinistra. Per prima cosa, il 13 sta nel 28 due volte. Scriviamo la cifra 2, sottraiamo $2 \cdot 13 = 26$ da 28 e abbassiamo la cifra successiva: si ottiene 25. Poi, il 13 sta nel 25 una volta, e $25 - 13 = 12$; con la cifra successiva si ottiene 127. Infine, il 13 sta nel 127 nove volte, e $127 - 117 = 10$. Quindi
$$ 2857 = 13 \cdot 219 + 10. $$
Ogni passo trova una cifra del quoziente, moltiplica e sottrae. Il numero che ancora dobbiamo dividere diventa più piccolo a ogni passo, e ci fermiamo quando è minore di 13. In questa sezione facciamo lo stesso con i polinomi.

## Una prima divisione tra polinomi

Dividiamo $p(x) = 2x^3 + 3x^2 - x + 5$ per $d(x) = x + 2$. Per i polinomi, il termine di grado massimo prende il posto delle prime cifre.

Passo 1. Dividi il termine di grado massimo di $p$ per il termine di grado massimo di $d$: $2x^3 \div x = 2x^2$. Questo è il primo termine del quoziente. Moltiplicalo per il divisore, $2x^2(x + 2) = 2x^3 + 4x^2$, e sottrai il prodotto:
$$ \left(2x^3 + 3x^2 - x + 5\right) - \left(2x^3 + 4x^2\right) = -x^2 - x + 5. $$

Passo 2. Fai lo stesso con $-x^2 - x + 5$. Il suo termine di grado massimo diviso per $x$ è $-x$. Il prodotto è $-x(x + 2) = -x^2 - 2x$, e
$$ \left(-x^2 - x + 5\right) - \left(-x^2 - 2x\right) = x + 5. $$

Passo 3. Il termine di grado massimo $x$ diviso per $x$ è 1. Il prodotto è $1 \cdot (x + 2) = x + 2$, e $(x + 5) - (x + 2) = 3$.

Il numero 3 ha grado 0, minore del grado 1 di $x + 2$, quindi ci fermiamo. Il quoziente è la somma dei tre nuovi termini, $2x^2 - x + 1$, e 3 è il resto:
$$ 2x^3 + 3x^2 - x + 5 = (x + 2)\left(2x^2 - x + 1\right) + 3. $$
Controlliamo moltiplicando: $(x + 2)\left(2x^2 - x + 1\right) = 2x^3 - x^2 + x + 4x^2 - 2x + 2 = 2x^3 + 3x^2 - x + 2$, e $2 + 3 = 5$ dà il termine noto di $p$.

Sulla carta scriviamo i passi in colonne, una colonna per ogni potenza di $x$, come nella @fig:pdiv-opening. Ecco lo stesso lavoro senza il quoziente in cima. Ogni riga con un segno meno davanti è un prodotto che sottraiamo, e ogni riga sotto una linea è il risultato della sottrazione:
$$ \begin{array}{rrrrr} & 2x^3 & +\,3x^2 & -\,x & +\,5 \\ - & 2x^3 & +\,4x^2 & & \\ \hline & & -x^2 & -\,x & +\,5 \\ - & & -x^2 & -\,2x & \\ \hline & & & x & +\,5 \\ - & & & x & +\,2 \\ \hline & & & & 3 \end{array} $$

Il polinomio sotto ogni linea è la parte di $p$ che ancora dobbiamo dividere. Lo chiamiamo *resto parziale*. La @fig:pdiv-steps mostra i suoi coefficienti dopo ogni passo. A ogni passo, il coefficiente di grado massimo diventa 0 e il grado diminuisce.

::: figure fig:pdiv-steps {fig=s17-pdiv-steps width=1}
I coefficienti del resto parziale nella divisione di $2x^3 + 3x^2 - x + 5$ per $x + 2$, disegnati come barre in corrispondenza delle potenze $x^3$, $x^2$, $x$ e 1. La barra evidenziata è il coefficiente di grado massimo. Ogni passo la porta a 0.
:::

## Il metodo

::: definition def:pdiv-long (Divisione tra polinomi)
Siano $p$ e $d$ polinomi, con $d \ne 0$. La **divisione tra polinomi** di $p$ per $d$ è questo metodo. Si parte dal quoziente $q = 0$ e dal resto parziale $r = p$. Finché $r \ne 0$ e il grado di $r$ è maggiore o uguale al grado di $d$, si eseguono questi tre passi:

1. Dividi il termine di grado massimo di $r$ per il termine di grado massimo di $d$. Chiama il risultato $m$.
2. Aggiungi $m$ al quoziente: sostituisci $q$ con $q + m$.
3. Sottrai $m$ volte il divisore: sostituisci $r$ con $r - m\,d$.

Quando il metodo si ferma, $q$ è il risultato della divisione e $r$ è il resto.
:::

Nel passo 1, siano $ax^k$ e $bx^n$ i termini di grado massimo di $r$ e $d$. Poiché $k \ge n$, il risultato $m = \frac{a}{b}x^{k - n}$ è un monomio.

::: example ex:pdiv-long-examples
(a) Dividi $x^3 - 1$ per $x - 1$. Scriviamo $x^3 - 1 = x^3 + 0x^2 + 0x - 1$, così ogni potenza ha la sua colonna. Per prima cosa $x^3 \div x = x^2$, e $\left(x^3 + 0x^2 + 0x - 1\right) - \left(x^3 - x^2\right) = x^2 + 0x - 1$. Poi $x^2 \div x = x$, e $\left(x^2 + 0x - 1\right) - \left(x^2 - x\right) = x - 1$. Infine, $x \div x = 1$, e $(x - 1) - (x - 1) = 0$. Quindi $x^3 - 1 = (x - 1)\left(x^2 + x + 1\right)$.

(b) Dividi $2x^3 - 3x^2 + 4$ per $x^2 + 1$. Per prima cosa $2x^3 \div x^2 = 2x$, e $\left(2x^3 - 3x^2 + 0x + 4\right) - \left(2x^3 + 2x\right) = -3x^2 - 2x + 4$. Poi $-3x^2 \div x^2 = -3$, e $\left(-3x^2 - 2x + 4\right) - \left(-3x^2 - 3\right) = -2x + 7$. Il grado di $-2x + 7$ è 1, minore di 2, quindi ci fermiamo:
$$ 2x^3 - 3x^2 + 4 = \left(x^2 + 1\right)(2x - 3) + (7 - 2x). $$
Qui la parte che resta non è un numero. È un polinomio di grado 1.

(c) Dividi $x^2 + 1$ per $2x + 1$. Per prima cosa $x^2 \div 2x = \frac{1}{2}x$, e $\left(x^2 + 0x + 1\right) - \left(x^2 + \frac{1}{2}x\right) = -\frac{1}{2}x + 1$. Poi $-\frac{1}{2}x \div 2x = -\frac{1}{4}$, e $\left(-\frac{1}{2}x + 1\right) - \left(-\frac{1}{2}x - \frac{1}{4}\right) = \frac{5}{4}$. Quindi
$$ x^2 + 1 = (2x + 1)\left(\tfrac{1}{2}x - \tfrac{1}{4}\right) + \tfrac{5}{4}. $$
I coefficienti del quoziente sono frazioni, anche se $x^2 + 1$ e $2x + 1$ hanno coefficienti interi. La Sezione 2 mostra quando questo non può succedere.
:::

Non tutte le uguaglianze vere della forma «dividendo = divisore per qualcosa, più qualcosa» sono il risultato di una divisione tra polinomi.

::: example ex:pdiv-not-finished
L'equazione
$$ 2x^3 + 3x^2 - x + 5 = (x + 2) \cdot 2x^2 + \left(-x^2 - x + 5\right) $$
è vera per ogni $x$. Ma non è il risultato della divisione tra polinomi di $2x^3 + 3x^2 - x + 5$ per $x + 2$. La parte $-x^2 - x + 5$ ha grado 2, che non è minore del grado 1 di $x + 2$, quindi il metodo non si ferma qui. È la situazione dopo il passo 1.
:::

## Perché il metodo si ferma

Ogni passo mantiene vera un'uguaglianza e abbassa il grado del resto parziale. Quindi il metodo si ferma sempre con una risposta della forma giusta.

::: proposition prop:pdiv-stops (La divisione tra polinomi si ferma)
Siano $p$ e $d$ polinomi, con $d \ne 0$. Applica la divisione tra polinomi di $p$ per $d$.

1. Prima e dopo ogni passo, $p = d\,q + r$.
2. Ogni passo rende $r$ uguale a 0, oppure rende il grado di $r$ più piccolo.
3. Il metodo si ferma. Alla fine, $p = d\,q + r$, e $r = 0$ oppure il grado di $r$ è minore del grado di $d$.
:::

::: proof
1. All'inizio, $q = 0$ e $r = p$, quindi $d\,q + r = 0 + p = p$. Ora supponiamo che $p = d\,q + r$ prima di un passo. Il passo sostituisce $q$ con $q + m$ e $r$ con $r - m\,d$. Dopo il passo,
$$ d\,(q + m) + (r - m\,d) = d\,q + d\,m + r - m\,d = d\,q + r = p. $$
Quindi l'uguaglianza è vera anche dopo il passo. Poiché è vera all'inizio e ogni passo la mantiene vera, è vera dopo ogni passo.

2. Prima di un passo, sia $r$ di grado $k$ e con termine di grado massimo $ax^k$. Sia $d$ di grado $n$ e con termine di grado massimo $bx^n$. Qui $k \ge n$, e $m = \frac{a}{b}x^{k - n}$. Per la @prop:poly-degree-product, il prodotto $m\,d$ ha grado $(k - n) + n = k$ e termine di grado massimo $\frac{a}{b} \cdot b\,x^k = ax^k$. Quindi $r$ e $m\,d$ hanno lo stesso grado $k$ e lo stesso termine di grado massimo, e tutti gli altri loro termini hanno grado minore di $k$. Nella differenza $r - m\,d$, i due termini $ax^k$ si annullano. Quindi $r - m\,d$ non ha termini di grado $k$ o superiore. È 0, oppure il suo grado è minore di $k$.

3. Finché il metodo prosegue, il grado di $r$ è un numero intero maggiore o uguale a $n$. Per il punto 2, ogni passo rende $r$ uguale a 0 oppure abbassa questo grado di 1 o più. Quindi dopo al più $(\text{grado di } p) - n + 1$ passi, $r = 0$ oppure il grado di $r$ è minore di $n$, e il metodo si ferma. Per il punto 1, alla fine $p = d\,q + r$.
:::

::: pitfall pit:pdiv-zero-terms
Prima di dividere, scrivi il dividendo con uno 0 per ogni potenza mancante. Per $x^3 - 8$, scrivi $x^3 + 0x^2 + 0x - 8$. Senza gli zeri, il $-8$ finisce facilmente nella colonna di $x$ o di $x^2$. La seconda insidia è il segno. Sottrai tutto il prodotto: $\left(-x^2 - x + 5\right) - \left(-x^2 - 2x\right) = -x + 2x + 5 = x + 5$, non $-3x + 5$.
:::

::: check chk:pdiv-long
1. Dividi $x^2 + 7x + 10$ per $x + 5$.
2. Dividi $x^3 + 2x^2 - x + 3$ per $x - 1$. Controlla il risultato moltiplicando.
3. Prima di dividere $x^3 - 8$ per $x - 2$, perché scriviamo $x^3 + 0x^2 + 0x - 8$?
4. Uno studente scrive $x^3 + 2x^2 = (x + 1) \cdot x^2 + x^2$ e dice che la divisione tra polinomi è finita. È così?
:::
