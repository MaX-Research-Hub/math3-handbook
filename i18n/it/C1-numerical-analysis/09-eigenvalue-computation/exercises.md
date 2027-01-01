---
title: Esercizi
source: content/C1-numerical-analysis/09-eigenvalue-computation/exercises.md
source_hash: "b957c6d0"
translator: agent
reviewed_by: ""
---

::: exercise exr:evc-power-steps {level=1}
Sia $A = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$, con autovalori 3 e 1, e $x_0 = (1, 0)^{\mathsf T}$.

1. Esegui tre passi del metodo delle potenze, riscalando ogni vettore in modo che la sua prima componente sia 1, e calcola il quoziente di Rayleigh di ogni vettore.
2. Calcola $\tan \angle(x_k, v_1)$ per $k = 0, 1, 2, 3$, dove $v_1 = (1, 1)^{\mathsf T}$, e confronta i rapporti con il @thm:evc-power-rate.
3. Confronta gli errori dei quozienti di Rayleigh con l'@eq:evc-rayleigh-error.
:::

::: exercise exr:evc-rayleigh-vector {level=1}
Sia $A$ la matrice tridiagonale $3 \times 3$ con 2 sulla diagonale e 1 nelle posizioni adiacenti, e $x = (1, 1, 1)^{\mathsf T}$. Gli autovalori sono $2 - \sqrt{2}$, $2$ e $2 + \sqrt{2}$, e $v = (1, \sqrt{2}, 1)^{\mathsf T}$ è un autovettore relativo a $2 + \sqrt{2}$.

1. Calcola $R(x)$ e il suo errore come stima di $2 + \sqrt{2}$.
2. Calcola $\sin^{2} \angle(x, v)$ e la stima del @thm:evc-rayleigh-symmetric.
3. La stima vale con uguaglianza in questo caso. Spiega perché.
:::

::: exercise exr:evc-sturm-3x3 {level=1}
Sia $T$ la matrice dell'@exr:evc-rayleigh-vector.

1. Calcola i pivot $d_1, d_2, d_3$ e il conteggio di Sturm in $x = 0, 1.5, 2.5$ e $4$.
2. Deduci un intervallo di lunghezza al più 2 che contiene ogni autovalore, e verificalo rispetto agli autovalori.
3. Perché $x = 1$ è una scelta poco adatta per questa matrice?
:::

::: exercise exr:evc-companion-cubic {level=1}
Sia $p(x) = x^{3} - 2x - 5$, il polinomio di terzo grado risolto da Newton.

1. Scrivi la sua matrice compagna $C$.
2. Sviluppa $\det(xI - C)$ e verifica che sia $p$.
3. Il metodo di Newton dà la radice reale $r \approx 2.0946$. Verifica con quattro cifre che $(1, r, r^{2}) C = r \, (1, r, r^{2})$.
:::

::: exercise exr:evc-condition-triangular {level=2}
Sia $A_\varepsilon = \begin{pmatrix} 1 & 1 \\ \varepsilon & 1 + \delta \end{pmatrix}$ con $\delta = 10^{-3}$.

1. Per $\varepsilon = 0$ trova gli autovettori destro e sinistro dell'autovalore 1 e il suo numero di condizionamento.
2. Trova gli autovalori esatti di $A_\varepsilon$, e la variazione del primo ordine dell'autovalore 1 dalla @prop:evc-condition-first-order.
3. Confronta i due valori per $\varepsilon = 10^{-8}$ e $\varepsilon = 10^{-5}$. Quando la stima del primo ordine non funziona, e perché?
:::

::: exercise exr:evc-inverse-exact {level=2}
Sia $A = \begin{pmatrix} 3 & 1 \\ 1 & 3 \end{pmatrix}$, con autovalori 2 e 4, e prendi lo shift esatto $\sigma = 2$.

1. Dimostra che l'eliminazione su $A - \sigma I$ dà $U = \begin{pmatrix} 1 & 1 \\ 0 & 0 \end{pmatrix}$.
2. Un codice sostituisce il pivot nullo con un piccolo $\eta$. Risolvi $(A - \sigma I) y = (1, 0)^{\mathsf T}$ con questi fattori, e trova l'angolo tra $y$ e l'autovettore $(1, -1)^{\mathsf T}$.
3. Spiega con la Sezione 3 perché un passo è sufficiente, per quanto piccolo sia $\eta$.
:::

::: exercise exr:evc-power-opposite {level=2}
Sia $A = \operatorname{diag}(1, -1, \frac{1}{2})$ e $x_0 = (1, 1, 1)^{\mathsf T}$.

1. Trova $x_k$ per il metodo delle potenze, e i limiti dei vettori di indice pari e dispari. Qualcuno dei due è un autovettore?
2. Dimostra che $R(x_k) \to 0$, che non è un autovalore.
3. Esegui invece il metodo delle potenze su $A + I$. Che cosa trova, e a quale velocità?
:::

::: exercise exr:evc-jacobi-rotation {level=2}
Sia $A$ la matrice dell'@exr:evc-rayleigh-vector.

1. Esegui la rotazione di Jacobi nel piano $(1, 2)$ con l'@eq:jacobi-angle, e scrivi $A' = J^{\mathsf T} A J$.
2. Verifica che $\operatorname{off}(A')^{2} = \operatorname{off}(A)^{2} - 2 a_{12}^{2}$.
3. Spiega perché la rotazione successiva, nel piano $(1, 3)$, rende di nuovo non nullo l'elemento $(1, 2)$.
:::

::: exercise exr:evc-qr-by-hand {level=2}
Sia $A = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$.

1. Esegui a mano un passo QR senza shift, con $Q = \frac{1}{\sqrt{5}} \begin{pmatrix} 2 & -1 \\ 1 & 2 \end{pmatrix}$, e calcola $A_1$.
2. Trova lo shift di Rayleigh e lo shift di Wilkinson di $A$. Che cosa dà un passo QR con ciascuno di essi?
3. Esegui un passo con lo shift $s = 1.1$. Di quale fattore diminuisce l'elemento $(2, 1)$, e come si confronta con la @prop:evc-inverse-rate?
:::

::: exercise exr:evc-jordan-3 {level=2}
Sia $J = J_3(0)$, con degli 1 sopra la diagonale.

1. Metti $\varepsilon$ nel posto $(3, 1)$. Trova il polinomio caratteristico e gli autovalori.
2. Per $\varepsilon = 10^{-9}$ confronta la loro grandezza con la stima della @prop:evc-jordan-perturbation.
3. Metti invece $\varepsilon$ nel posto $(2, 1)$. Di quanto si spostano ora gli autovalori?
:::

::: exercise exr:evc-rqi-quadratic {level=3}
Sia $A$ una matrice reale $n \times n$ con un autovalore reale semplice $\lambda$, autovettore destro unitario $v$ e autovettore sinistro $w$.

1. Dimostra che $R(v + e) - \lambda = O(\lVert e \rVert)$, e dai un esempio $2 \times 2$ in cui l'errore non è $O(\lVert e \rVert^{2})$.
2. Dimostra che il quoziente bilatero $(w + f)^{\mathsf T} A (v + e) / (w + f)^{\mathsf T} (v + e)$ ha errore $O(\lVert e \rVert \lVert f \rVert)$.
3. Deduci dalla parte 1 e dalla dimostrazione del @thm:evc-rqi-cubic che l'iterazione del quoziente di Rayleigh converge almeno quadraticamente vicino a $v$, quando $A$ è diagonalizzabile.
:::

::: exercise exr:evc-qr-two {level=3}
Sia $A$ reale simmetrica $2 \times 2$ con autovalori $\lambda_1 > \lambda_2 > 0$, ed esegui il QR senza shift con diagonali positive in ogni $R_k$.

1. Sia $\theta_k$ l'angolo tra la prima colonna di $\bar Q_k$ e l'autovettore unitario $v_1$. Dimostra che l'elemento $(2, 1)$ di $A_k$ ha grandezza $(\lambda_1 - \lambda_2) \sin \theta_k \cos \theta_k$.
2. Deduci che nel limite diminuisce del fattore $\lambda_2 / \lambda_1$ per passo.
3. Verifica la formula con l'@exr:evc-qr-by-hand per $k = 1$ e $2$.
:::

::: exercise exr:evc-sturm-interlacing {level=3}
Sia $T$ tridiagonale simmetrica con ogni $b_i \ne 0$.

1. Dimostra che $q_{i - 1}$ e $q_i$ dell'@eq:evc-sturm non hanno uno zero comune.
2. Deduci che gli zeri di $q_{i - 1}$ separano strettamente quelli di $q_i$.
3. Deduci che gli autovalori di $T$ sono distinti.
:::

::: exercise exr:evc-gershgorin-sturm {level=3}
Sia $T$ la matrice della @fig:evc-sturm, con diagonale $(2, -1, 3, 0, 1, 4)$ e fuori diagonale 1.

1. Trova gli intervalli di Gershgorin e la loro unione.
2. Calcola $\nu(0)$ e $\nu(2.1)$ con i pivot, e deduci quanti autovalori cadono in $[0, 2.1]$.
3. Con al massimo quanti passi di bisezione dall'unione si ottengono tutti e sei gli autovalori con precisione $10^{-12}$? Spiega come i primi passi possono essere condivisi tra gli autovalori.
:::

::: exercise exr:evc-francis {level=4 source=francis1961}
Leggi gli articoli di Francis sulla trasformazione QR. Descrivi come applica due shift $s$ e $\bar s$ in aritmetica reale senza formare $H - sI$, ed enuncia il risultato che rende questo passo implicito equivalente a quello esplicito. Spiega perché riduce prima la matrice a forma di Hessenberg, e confronta il suo criterio di convergenza con quello in `Eig`.
:::

::: exercise exr:evc-mises {level=4 source=misespollaczek1929}
Leggi l'articolo di von Mises e Pollaczek-Geiringer. Quali problemi li portarono al metodo delle potenze, che cosa supposero sulla matrice, e che cosa dimostrarono sulla sua convergenza? Confronta il loro enunciato con il @thm:evc-power-rate.
:::

::: exercise exr:evc-roots-compute {level=2 compute=true}
Usa `Roots` dal pacchetto Go di questo capitolo.

1. Calcola le radici di $x^{20} - 1$ e le loro distanze dalla circonferenza unitaria.
2. Calcola le radici del polinomio di Wilkinson dall'@eq:flp-wilkinson a partire dai suoi coefficienti in virgola mobile, e indica l'errore massimo.
3. Spiega la differenza tra i due risultati con i numeri di condizionamento delle radici dal Capitolo 1, e stabilisci se la colpa è di `Roots`.
:::

## Approfondimenti

- L'algoritmo QR trova tutti gli autovalori in $O(n^{3})$ operazioni in virgola mobile ed è presente in ogni libreria. Quando useresti ancora il metodo delle potenze o l'iterazione inversa?
- Un collega calcola gli autovalori di una matrice non simmetrica $1000 \times 1000$ e trova una nube di punti invece del cerchio che si aspettava. Il programma è sbagliato? Che cosa controlleresti?
- Il metodo di Jacobi fu superato dall'algoritmo QR negli anni Sessanta e tornò in uso sulle macchine parallele. Quali altri metodi numerici hanno cambiato classifica con l'hardware?
- Piccolo progetto: scrivi un programma Go che trova tutti gli autovalori di una matrice tridiagonale simmetrica per bisezione e poi gli autovettori per iterazione inversa. Confronta il suo tempo e la sua precisione con `Eig` per $n = 100, 200, 400$.
