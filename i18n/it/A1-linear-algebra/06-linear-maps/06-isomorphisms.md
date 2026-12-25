---
title: Isomorfismi
source: content/A1-linear-algebra/06-linear-maps/06-isomorphisms.md
source_hash: "6f2b6a97"
translator: agent
reviewed_by: ""
---

Il polinomio $3 - x + 2x^2$ e il vettore $(3, -1, 2)$ sono oggetti diversi. Ma ogni calcolo con somme e multipli in $\mathcal{P}_2$ ha un calcolo gemello in $\mathbb{R}^3$, fatto sui coefficienti. Il Capitolo 5 ha usato questo fatto per verificare l'indipendenza di polinomi con l'eliminazione. Questa sezione dà un nome a questa corrispondenza e mostra che essa esiste fra due spazi qualsiasi con la stessa dimensione finita.

::: definition def:isomorphism (Isomorfismo)
Un **isomorfismo** è un'applicazione lineare $T \colon V \to W$ iniettiva e suriettiva. Due spazi vettoriali $V$ e $W$ sono isomorfi se esiste un isomorfismo di $V$ in $W$, e allora scriviamo $V \cong W$.
:::

Un isomorfismo accoppia ogni vettore di $V$ con esattamente un vettore di $W$, e rispetta somme e multipli. Quindi i due spazi hanno la stessa struttura: ogni enunciato su somme e multipli in $V$ diventa un enunciato vero in $W$, con i vettori accoppiati. La parola viene dal greco e significa «forma uguale».

Una biiezione ha un'applicazione inversa $T^{-1} \colon W \to V$ che la annulla, con $T^{-1}(T\mathbf{v}) = \mathbf{v}$ e $T(T^{-1}\mathbf{w}) = \mathbf{w}$. Per un isomorfismo l'inversa è di nuovo lineare, quindi la corrispondenza funziona in entrambe le direzioni.

::: proposition prop:inverse-linear (L'inversa è lineare)
Se $T \colon V \to W$ è un isomorfismo, allora la sua inversa $T^{-1} \colon W \to V$ è lineare, ed è un isomorfismo. Quindi $S = T^{-1}$ è un'applicazione lineare con $S \circ T = I$ su $V$ e $T \circ S = I$ su $W$.
:::

::: proof
Siano $\mathbf{w}_1$, $\mathbf{w}_2$ in $W$, e poniamo $\mathbf{v}_i = T^{-1}\mathbf{w}_i$. Allora $T(\mathbf{v}_1 + \mathbf{v}_2) = \mathbf{w}_1 + \mathbf{w}_2$ per la linearità di $T$. Quindi $\mathbf{v}_1 + \mathbf{v}_2$ è il vettore che $T$ manda in $\mathbf{w}_1 + \mathbf{w}_2$, cioè $T^{-1}(\mathbf{w}_1 + \mathbf{w}_2) = T^{-1}\mathbf{w}_1 + T^{-1}\mathbf{w}_2$. Allo stesso modo $T(c\mathbf{v}_1) = c\mathbf{w}_1$ dà $T^{-1}(c\mathbf{w}_1) = c\,T^{-1}\mathbf{w}_1$. L'inversa di una biiezione è una biiezione, quindi $T^{-1}$ è un isomorfismo.
:::

::: example ex:isomorphisms (Isomorfismi)
1. Sia $\mathcal{B}$ una base di $V$ con $n$ vettori. L'applicazione delle coordinate $\mathbf{v} \mapsto [\mathbf{v}]_{\mathcal{B}}$ da $V$ a $\mathbb{R}^n$ è lineare e biiettiva per la @prop:coordinates-linear, quindi è un isomorfismo. La sua inversa manda $(c_1, \dots, c_n)$ in $c_1\mathbf{v}_1 + \dots + c_n\mathbf{v}_n$.
2. L'applicazione dei coefficienti $a_0 + a_1x + \dots + a_nx^n \mapsto (a_0, a_1, \dots, a_n)$ mostra che $\mathcal{P}_n \cong \mathbb{R}^{n+1}$. Scrivere gli elementi di una matrice su una riga, una riga dopo l'altra, mostra che $\mathbb{R}^{m \times n} \cong \mathbb{R}^{mn}$.
3. Il piano $x + y + z = 0$ in $\mathbb{R}^3$ è isomorfo a $\mathbb{R}^2$: l'applicazione $(s, t) \mapsto (s, t, -s - t)$ è lineare, iniettiva e arriva a ogni punto del piano.
4. Ogni matrice $A$ invertibile $n \times n$ dà un isomorfismo di $\mathbb{R}^n$ in sé stesso, con applicazione inversa data da $A^{-1}$.
:::

Un isomorfismo conserva tutto ciò che somme e multipli possono esprimere. Manda una lista indipendente in una lista indipendente, una lista generatrice in una lista generatrice, e una base in una base. Manda ogni sottospazio in un sottospazio della stessa dimensione. L'@exr:isomorphism-basis chiede le dimostrazioni. È per questo che l'applicazione delle coordinate trasforma domande su $V$ in domande su $\mathbb{R}^n$ senza cambiare le risposte.

## Classificazione per dimensione

Quando due spazi sono isomorfi? Per spazi di dimensione finita decide un solo numero.

::: theorem thm:isomorphic-iff-dimension (Spazi isomorfi)
Due spazi vettoriali $V$ e $W$ di dimensione finita sono isomorfi esattamente quando $\dim V = \dim W$.
:::

::: proof
Sia $T \colon V \to W$ un isomorfismo. Il suo nucleo è $\{\mathbf{0}\}$ e la sua immagine è $W$, quindi l'@eq:rank-nullity-maps dà $\dim V = 0 + \dim W$. Viceversa, sia $\dim V = \dim W = n$, con basi $\mathbf{v}_1, \dots, \mathbf{v}_n$ di $V$ e $\mathbf{w}_1, \dots, \mathbf{w}_n$ di $W$. Per la @prop:map-from-basis esiste un'applicazione lineare $T$ con $T\mathbf{v}_i = \mathbf{w}_i$. La sua immagine è un sottospazio che contiene tutti i $\mathbf{w}_i$, quindi è $W$. Quindi $T$ è suriettiva, e per il @cor:injective-iff-surjective è anche iniettiva.
:::

Quindi, a meno di isomorfismo, esiste un solo spazio vettoriale reale di ogni dimensione finita $n$, e $\mathbb{R}^n$ ne è un modello. Gli spazi $\mathcal{P}_5$, $\mathbb{R}^{2 \times 3}$ e $\mathbb{R}^6$ sono tre facce di uno stesso spazio. È questo il motivo per cui i calcoli con matrici dei Capitoli 2 e 3 si applicano a tutti gli spazi di dimensione finita.

L'isomorfismo della dimostrazione dipende dalla scelta delle due basi. In generale non esiste una scelta migliore, e scelte diverse danno isomorfismi diversi. Uno spazio $V$ di dimensione $n$ non è uguale a $\mathbb{R}^n$: diventa $\mathbb{R}^n$ solo dopo aver scelto una base.

::: pitfall pit:isomorphic-not-equal
Spazi isomorfi non sono lo stesso spazio. Il piano $z = 0$ in $\mathbb{R}^3$ è isomorfo a $\mathbb{R}^2$, ma i suoi vettori hanno tre componenti e non è $\mathbb{R}^2$. Inoltre $\mathbb{R}^2$ non è un sottospazio di $\mathbb{R}^3$, benché $\mathbb{R}^3$ abbia molti sottospazi isomorfi a esso.
:::

::: pitfall pit:bijection-not-isomorphism
Una biiezione è un isomorfismo solo se è lineare. L'applicazione $x \mapsto x^3$ da $\mathbb{R}$ a sé stesso è biiettiva, ma non è lineare, quindi non è un isomorfismo. I teoremi di questa sezione non dicono nulla di questa applicazione.
:::

Senza la condizione di dimensione finita, uno spazio può essere isomorfo a un sottospazio proprio di sé stesso. Lo spostamento a destra $R$ sullo spazio di tutte le successioni è iniettivo, quindi è un isomorfismo di quello spazio sulla sua immagine, le successioni che iniziano con 0. Nessuno spazio di dimensione finita ha questa proprietà, per la @prop:subspace-dimension.

## Il teorema della matrice invertibile

Una matrice $A$ di dimensioni $n \times n$ definisce un operatore su $\mathbb{R}^n$. È un isomorfismo esattamente quando l'applicazione ha un'inversa, e l'applicazione inversa è allora lineare per la @prop:inverse-linear, con matrice data dal @thm:matrix-of-map. Quindi $A$ è invertibile esattamente quando la sua applicazione è un isomorfismo. I risultati di questo capitolo e del Capitolo 5 danno molte altre forme di questa proprietà. Le raccogliamo in un teorema, che estende il @thm:invertible-elementary del Capitolo 3.

::: theorem thm:invertible-matrix (Teorema della matrice invertibile)
Per una matrice $A$ di dimensioni $n \times n$, questi enunciati sono equivalenti:

1. $A$ è invertibile;
2. il sistema $A\mathbf{x} = \mathbf{0}$ ha solo la soluzione $\mathbf{x} = \mathbf{0}$;
3. le colonne di $A$ sono linearmente indipendenti;
4. le colonne di $A$ generano $\mathbb{R}^n$;
5. il rango di $A$ è $n$;
6. la forma a scala ridotta di $A$ è $I$;
7. $A$ è un prodotto di matrici elementari.
:::

::: proof
Gli enunciati 1, 2, 6 e 7 sono equivalenti per il @thm:invertible-elementary. L'enunciato 2 dice che l'unica combinazione $x_1\mathbf{a}_1 + \dots + x_n\mathbf{a}_n$ delle colonne che dà $\mathbf{0}$ è quella con tutti gli $x_j = 0$, che è l'enunciato 3. L'enunciato 2 dice anche che l'applicazione di $A$ ha nucleo $\{\mathbf{0}\}$, cioè è iniettiva. L'enunciato 4 dice che lo spazio delle colonne è $\mathbb{R}^n$, cioè l'applicazione è suriettiva. Per il @cor:injective-iff-surjective questi due sono equivalenti. Infine, il rango è la dimensione dello spazio delle colonne, e per la @prop:subspace-dimension un sottospazio di $\mathbb{R}^n$ ha dimensione $n$ esattamente quando è $\mathbb{R}^n$. Quindi gli enunciati 4 e 5 sono equivalenti.
:::

Per mostrare che una matrice è invertibile basta verificare uno qualsiasi dei sette enunciati, e allora valgono tutti gli altri. L'elenco si allunga nei capitoli successivi. Il Capitolo 7 aggiunge l'enunciato $\det A \neq 0$, e il Capitolo 8 aggiunge l'enunciato che 0 non è un autovalore di $A$. Anche le righe di $A$ possono entrare nell'elenco, poiché $A$ è invertibile esattamente quando lo è $A^{\mathsf T}$: le righe di $A$ sono indipendenti e generano $\mathbb{R}^n$.

::: example ex:invertible-matrix (Usare il teorema)
Le colonne $(1, 2, 3)$, $(0, 1, 4)$ e $(5, 6, 0)$ generano $\mathbb{R}^3$ esattamente quando sono indipendenti. L'eliminazione sulla matrice con queste colonne dà tre pivot, quindi il rango è 3, e per il @thm:invertible-matrix le colonne sono una base di $\mathbb{R}^3$. Non abbiamo bisogno di mostrare separatamente che generano $\mathbb{R}^3$.
:::

Nella libreria Lean di questo libro il teorema della matrice invertibile è un enunciato nella forma `TFAE` di Mathlib, un elenco di sette proposizioni tutte equivalenti. La sua dimostrazione usa i quattro enunciati del Capitolo 3 che la libreria ha già dimostrato, insieme ai risultati di Mathlib sul rango e sulle colonne di una matrice.

::: lean thm:invertible-matrix
:::

::: check chk:isomorphisms
1. Quali di questi spazi sono isomorfi: $\mathbb{R}^6$, $\mathcal{P}_5$, $\mathcal{P}_6$, $\mathbb{R}^{2 \times 3}$, $\mathbb{R}^{3 \times 3}$?
2. Dimostra che $(x, y) \mapsto (x + y,\ x - y)$ è un isomorfismo di $\mathbb{R}^2$, e trova la sua inversa.
3. Le colonne di $\begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$ generano $\mathbb{R}^2$? Usa il @thm:invertible-matrix.
:::
