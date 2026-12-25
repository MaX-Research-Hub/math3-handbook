---
title: Note
source: content/A1-linear-algebra/07-determinants/notes.md
source_hash: "a4df91f2"
translator: agent
reviewed_by: ""
---

## Storia

I determinanti sono più antichi delle matrici di oltre 150 anni. Nascono dalla soluzione di sistemi di equazioni, molto prima che qualcuno scrivesse i coefficienti come una tabella. In Giappone, Seki Takakazu descrisse i determinanti di piccole dimensioni nel 1683, come strumento per eliminare le incognite da sistemi di equazioni polinomiali [@oconnor1996]. In Europa, Gottfried Leibniz scrisse a Guillaume de l'Hôpital nel 1693 a proposito di tre equazioni lineari in due incognite. Numerò i coefficienti con due indici, come facciamo noi, e diede la condizione perché esistesse una soluzione, cioè un determinante $3 \times 3$ uguale a 0. La lettera fu pubblicata solo nel XIX secolo, quindi all'epoca non ebbe alcun effetto.

Gabriel Cramer pubblicò la sua regola nel 1750, in un libro sulle curve algebriche, per trovare la curva di un dato grado che passa per punti dati. Descrisse i termini dei numeratori e dei denominatori, e i loro segni, contando le inversioni, che è la @def:permutation-sign. Alexandre-Théophile Vandermonde fu il primo a studiare i determinanti come funzioni in sé, in un articolo del 1771. Pierre-Simon Laplace diede lo sviluppo per minori nel 1772, in una forma più generale della @prop:cofactor-expansion. Nel 1773 Joseph-Louis Lagrange calcolò il volume di un tetraedro con determinanti $3 \times 3$, il primo legame tra determinanti e volume.

Carl Friedrich Gauss usò la parola determinante nel 1801, per un numero che stabilisce le proprietà di una forma quadratica; non era il nostro determinante in generale. Augustin-Louis Cauchy diede alla parola il significato attuale nel 1812. Nella stessa memoria scrisse gli elementi in una tabella quadrata con due indici, studiò il segno di una permutazione e dimostrò la regola del prodotto, il @thm:det-product. Jacques Binet trovò la regola del prodotto nello stesso periodo. Carl Gustav Jacobi scrisse sui determinanti funzionali nel 1841: sono quelli che servono per cambiare variabile negli integrali. Nello stesso anno Arthur Cayley mise un determinante tra due barre verticali, la notazione a barre di questo capitolo. Charles Dodgson, più noto come scrittore con il nome di Lewis Carroll, pubblicò il suo metodo di condensazione nel 1867 [@dodgson1867], il metodo dell'@exr:dodgson-condensation.

Il XIX secolo produsse migliaia di articoli su determinanti speciali. Thomas Muir li raccolse in una storia in quattro volumi, dalle origini al 1900 [@muir1906]. Nel XX secolo l'ordine degli argomenti si capovolse. Prima vennero le matrici e le applicazioni lineari, e il determinante divenne una proprietà di una matrice quadrata, il numero del @thm:det-unique.

## Dove porta questo capitolo

Il @thm:change-of-basis mostra che le matrici $A$ e $S^{-1}AS$ descrivono la stessa applicazione lineare in due basi. Per la regola del prodotto hanno lo stesso determinante, quindi il determinante di un'applicazione lineare da uno spazio a sé stesso non dipende dalla base. Il Capitolo 8 cerca i numeri $\lambda$ per cui $A - \lambda I$ è singolare. Per il @thm:det-invertible questi sono le radici di $\det(A - \lambda I)$, un polinomio in $\lambda$ di grado $n$, e l'@eq:det-formula fa vedere che si tratta di un polinomio. Il Capitolo 11 misura un parallelogramma in $\mathbb{R}^3$ o un qualsiasi parallelepipedo di dimensione $k$ in $\mathbb{R}^n$ con $\sqrt{\det(A^{\mathsf T}A)}$, come dice il @pit:volume-not-dimension.

Nel calcolo in più variabili, il cambio di variabile in un integrale doppio o triplo moltiplica per il valore assoluto di un determinante, il determinante jacobiano del cambio. Il motivo è il @thm:det-volume applicato alla migliore approssimazione lineare del cambio su ogni piccola cella. Nel calcolo numerico un determinante è raramente lo strumento giusto. Una matrice con un determinante piccolo può essere lontana dall'essere singolare, e il Capitolo 13 misura la distanza dalle matrici singolari invece con il numero di condizione. In combinatoria, i determinanti contano famiglie di cammini che non si incontrano, come nell'@exr:lindstrom-gessel-viennot, e alberi ricoprenti di un grafo.

## Altri libri

[@axler2024, Capitolo 9] definisce il determinante di un operatore tramite forme multilineari alternanti, come fa il @thm:det-unique per le righe, e da tale definizione ricava la regola del prodotto; leggilo dopo il Capitolo 6 di questo volume. [@strang2023, Capitolo 5] parte dalle stesse tre regole e fornisce molti esempi della formula dei cofattori, della regola di Cramer e dei volumi. [@hoffmankunze1971, Capitolo 5] tratta i determinanti su un anello commutativo, con il teorema di unicità e la formula delle permutazioni in tutti i dettagli. [@higham2002, Capitolo 1] confronta la regola di Cramer con l'eliminazione gaussiana quando il computer arrotonda.
