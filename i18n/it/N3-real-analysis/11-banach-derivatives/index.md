---
title: Derivate negli spazi normati e teorema della funzione inversa
source: content/N3-real-analysis/11-banach-derivatives/index.md
source_hash: "7bfdc4ed"
translator: agent
reviewed_by: ""
---

La derivata di una funzione in un punto è l'applicazione lineare che approssima la funzione intorno al punto. In N1 abbiamo usato questa idea per funzioni di una variabile, e le stesse parole hanno senso per applicazioni tra spazi normati. La @fig:bder-opening mostra il quadrato complesso $z \mapsto z^2$ come applicazione del piano. L'applicazione manda un quadratino in una figura curva, e la sua derivata manda il quadratino in un parallelogramma che ricopre quasi la figura curva. Le due figure differiscono per un resto di ordine $|h|^2$, piccolo rispetto alla grandezza $|h|$ del quadratino.

::: figure fig:bder-opening {fig=n3-bder-opening width=0.8}
L'applicazione $f(x, y) = (x^2 - y^2, 2xy)$ vicino ad $a = (1, 0.5)$. (a) Un quadrato di lato $0.5$ centrato in $a$, con una griglia. (b) La sua immagine tramite $f$, e il parallelogramma $f(a) + Df(a) h$, tratteggiato, dove $Df(a)$ ha matrice $\begin{pmatrix} 2 & -1 \\ 1 & 2 \end{pmatrix}$. In un vertice del quadrato le due immagini differiscono di $|h|^2 = 0.125$.
:::

In uno spazio di dimensione infinita un'applicazione lineare non è sempre continua, per cui la definizione richiede un'applicazione lineare limitata. Con questa condizione valgono le regole dell'analisi: la regola della catena, la regola del prodotto e una disuguaglianza del valor medio. Il teorema di Lagrange con l'uguaglianza non vale per applicazioni a valori in $\mathbb{R}^2$, e la disuguaglianza ne prende il posto in tutte le dimostrazioni.

Il risultato principale è il teorema della funzione inversa negli spazi di Banach. Un'applicazione di classe $C^1$ la cui derivata in un punto ha un'inversa limitata è una biiezione vicino a quel punto, e la sua inversa è di nuovo di classe $C^1$. La dimostrazione risolve $f(x) = y$ con il principio delle contrazioni del Capitolo 8. Da ciò segue il teorema delle funzioni implicite e, con esso, il moto regolare di una radice semplice di un polinomio al variare dei coefficienti. Il capitolo si chiude con il metodo di Newton, che converge quadraticamente anche negli spazi di Banach. Un programma risolve su una griglia il problema al contorno $-u'' = e^u$, $u(0) = u(1) = 0$, e trova le sue due soluzioni.

## Obiettivi

Dopo questo capitolo saprai:

- stabilire se un'applicazione tra spazi normati è differenziabile, e calcolare la sua derivata dal resto;
- derivare applicazioni lineari e bilineari limitate, integrali come $\int_0^1 f^2$, l'applicazione $f \mapsto g \circ f$ e l'inversa $A \mapsto A^{-1}$ di un operatore;
- distinguere le derivate di Gâteaux da quelle di Fréchet, e dare un esempio di applicazione con tutte le derivate direzionali in $0$ che non è continua in quel punto;
- applicare la regola della catena e la disuguaglianza del valor medio, e dimostrare che un'applicazione con derivata nulla su un insieme aperto connesso è costante;
- dimostrare il teorema della funzione inversa e quello delle funzioni implicite negli spazi di Banach con il principio delle contrazioni;
- dimostrare la convergenza quadratica del metodo di Newton e risolvere con esso su una griglia un problema al contorno.

## Prerequisiti

Dai Capitoli 7 e 8 servono gli spazi normati e di Banach, le applicazioni lineari limitate e la loro norma, lo spazio $C^1[a, b]$, il principio delle contrazioni e la serie di Neumann (@def:nsp-normed-space, @def:nsp-bounded-operator, @def:nsp-operator-norm, @thm:nsp-bounded-continuous, @prop:nsp-derivative-limit, @thm:cmap-banach, @prop:cmap-neumann). Dai Capitoli 5 e 6 servono la continuità uniforme sugli insiemi compatti e gli insiemi connessi (@thm:mcont-heine-cantor, @def:mcon-connected). Da N1 servono la derivata, il simbolo $o$, la regola della catena, il teorema di Lagrange e il metodo di Newton (@def:derivative, @def:little-o-at-point, @thm:chain-rule, @thm:mean-value, @thm:newton-quadratic).
