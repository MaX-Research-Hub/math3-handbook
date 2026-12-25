---
title: Note
source: content/S23-vectors-and-complex-numbers/08-polar-form/notes.md
source_hash: "d12db7db"
translator: agent
reviewed_by: ""
---

## Storia

La prima rappresentazione geometrica dei numeri complessi venne dal topografo norvegese Caspar Wessel. Wessel presentò il suo articolo alla Reale Accademia Danese nel 1797, e l'articolo uscì nel 1799 [@oconnor2000w]. Wessel lavorava con segmenti orientati nel piano. Li sommava mettendoli uno in coda all'altro, come nel Capitolo 1, e li moltiplicava moltiplicando i moduli e sommando gli angoli [@nahin2010]. È proprio il @thm:polar-product.

Wessel scriveva in danese, e il suo articolo ebbe pochi lettori. Jean-Robert Argand trovò la stessa rappresentazione nel 1806, e Carl Friedrich Gauss la pubblicò nel 1831 [@oconnor2000w]. Il lavoro di Wessel divenne noto solo nel 1895, quasi un secolo dopo, e una traduzione francese apparve nel 1897 [@oconnor2000w]. Per questo motivo molti libri chiamano il piano complesso il piano di Argand.

## Dove porta questo capitolo

Il Capitolo 9 moltiplica un numero per sé stesso più volte. Con il @thm:polar-product le potenze hanno una semplice forma trigonometrica, e questo porta alla formula di De Moivre e alla forma esponenziale $e^{i\theta}$. Il Capitolo 10 risolve $z^n = 1$ e trova i vertici dei poligoni regolari come potenze di un numero. Il Capitolo 11 segue l'argomento di un polinomio lungo una circonferenza per dimostrare che ogni polinomio ha una radice.

In A1, *Algebra lineare*, una rotazione del piano attorno a $0$ è un'applicazione lineare, con matrice
$$ \begin{bmatrix} \cos\alpha & -\sin\alpha \\ \sin\alpha & \cos\alpha \end{bmatrix}. $$
La moltiplicazione per $\cos\alpha + i\sin\alpha$ è la stessa applicazione, scritta con un numero complesso.

Nella libreria Lean di questo libro l'argomento principale è `Complex.arg` di Mathlib. Mathlib dimostra che appartiene a $(-\pi, \pi]$, e scrive il modulo come $\lVert z \rVert$. Mathlib enuncia la regola per l'argomento di un prodotto con angoli presi modulo $2\pi$, come nell'@rem:polar-arg-product.

## Altri libri

Needham [@needham2023, Capitolo 1] spiega la moltiplicazione come una rotazione e una dilatazione con molte figure, e la usa in tutta l'analisi complessa. Andreescu e Andrica [@andreescu2005] hanno un capitolo sulla forma trigonometrica, con molti problemi su rotazioni e poligoni regolari. Nahin [@nahin2010] racconta in dettaglio la storia di Wessel e Argand. Stillwell [@stillwell2010] colloca la rappresentazione geometrica nella storia dell'algebra. Coxeter e Greitzer [@coxeter1967] dimostrano il teorema di Napoleone dell'@exr:polar-napoleon con la geometria del piano.
