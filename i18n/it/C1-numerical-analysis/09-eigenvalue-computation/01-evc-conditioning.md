---
title: Il condizionamento di un autovalore
source: content/C1-numerical-analysis/09-eigenvalue-computation/01-evc-conditioning.md
source_hash: "7fdc55af"
translator: agent
reviewed_by: ""
---

Ogni metodo di questo capitolo calcola gli autovalori di una matrice vicina $A + E$, con $\lVert E \rVert$ un multiplo modesto di $u \lVert A \rVert$. Quindi la prima domanda è: quanto possono essere lontani gli autovalori di $A + E$ da quelli di $A$? Il volume A2 ha dato una risposta. Per il teorema di Bauer e Fike (@prop:man-bauer-fike), se $A = V \Lambda V^{-1}$, ogni autovalore di $A + E$ si trova entro $\kappa_2(V) \lVert E \rVert_2$ da un autovalore di $A$. Questa stima tratta tutti gli autovalori allo stesso modo e richiede un insieme completo di autovettori. Ora esaminiamo un autovalore alla volta.

## Il numero di condizionamento

Un [autovettore sinistro]{.idx} di $A$ per l'autovalore $\lambda$ è un vettore non nullo $y$ tale che $y^{*} A = \lambda y^{*}$, cioè un autovettore di $A^{*}$ per $\bar\lambda$. Un autovalore è [semplice]{.idx} se è una radice semplice del polinomio caratteristico.

::: definition def:evc-eigenvalue-condition (Numero di condizionamento di un autovalore)
Sia $\lambda$ un autovalore semplice di $A$, con un autovettore destro $x$ e un autovettore sinistro $y$. Il **numero di condizionamento dell'autovalore** $\lambda$ è
$$ \kappa(\lambda) = \frac{\lVert y \rVert_2 \, \lVert x \rVert_2}{\lvert y^{*} x \rvert} . $$ {#eq:evc-condition}
:::

::: lean def:evc-eigenvalue-condition
:::

Il numero non cambia quando si moltiplica $x$ o $y$ per un numero, e $\kappa(\lambda) \ge 1$ per la disuguaglianza di Cauchy-Schwarz. Il denominatore non è nullo. Poiché $\lambda$ è semplice, $\mathbb{C}^{n}$ è la somma diretta della retta generata da $x$ e dell'immagine di $A - \lambda I$. La riga $y^{*}$ è nulla su quell'immagine, perché $y^{*}(A - \lambda I) = 0$. Se inoltre $y^{*} x = 0$, allora $y^{*}$ è nulla su tutto $\mathbb{C}^{n}$, e $y = 0$.

Esempio: per $A = \begin{pmatrix} 1 & a \\ 0 & 2 \end{pmatrix}$ e $\lambda = 1$, si ha $x = (1, 0)$ e $y = (1, -a)$, quindi $y^{*} x = 1$ e $\kappa(1) = \sqrt{1 + a^{2}}$. Per $a = 50$ l'autovalore 1 è circa 50 volte più sensibile degli elementi della matrice.

::: proposition prop:evc-condition-first-order (Variazione di primo ordine di un autovalore) {lean="none: the proof needs the implicit function theorem for a simple root of the characteristic polynomial, and it is long"}
Sia $\lambda$ un autovalore semplice di $A$, con autovettori destro e sinistro $x$ e $y$, e sia $E$ una matrice. Per $\lvert t \rvert$ piccolo, $A + tE$ ha un autovalore $\lambda(t)$ che dipende in modo liscio da $t$, con $\lambda(0) = \lambda$ e
$$ \lambda'(0) = \frac{y^{*} E x}{y^{*} x} , \qquad \lvert \lambda(t) - \lambda \rvert \le \kappa(\lambda) \, \lVert E \rVert_2 \, \lvert t \rvert + O(t^{2}) . $$ {#eq:evc-first-order}
:::

::: proof
Il polinomio caratteristico $p(t, z) = \det(A + tE - zI)$ è un polinomio in $t$ e $z$, e $\partial p / \partial z \ne 0$ in $(0, \lambda)$ perché $\lambda$ è una radice semplice. Per il teorema delle funzioni implicite esiste una funzione liscia $\lambda(t)$ con $p(t, \lambda(t)) = 0$ e $\lambda(0) = \lambda$. La matrice $A + tE - \lambda(t) I$ ha rango $n - 1$ vicino a $t = 0$, quindi una colonna della sua aggiunta è un autovettore liscio $x(t)$ con $x(0) = x$ dopo un'opportuna normalizzazione. Deriva $(A + tE) x(t) = \lambda(t) x(t)$ in $t = 0$:
$$ E x + A x'(0) = \lambda'(0) x + \lambda x'(0) . $$
Moltiplica a sinistra per $y^{*}$. I termini $y^{*} A x'(0)$ e $\lambda y^{*} x'(0)$ sono uguali, quindi $y^{*} E x = \lambda'(0) \, y^{*} x$. Infine $\lvert y^{*} E x \rvert \le \lVert y \rVert_2 \lVert E \rVert_2 \lVert x \rVert_2$, e la formula di Taylor fornisce la stima.
:::

La stima è raggiunta al primo ordine: per $E = y x^{*} / (\lVert y \rVert_2 \lVert x \rVert_2)$ ottieni $\lVert E \rVert_2 = 1$ e $\lvert y^{*} E x \rvert = \lVert y \rVert_2 \lVert x \rVert_2$. In virgola mobile $\lVert E \rVert_2 \approx u \lVert A \rVert_2$, quindi un metodo stabile all'indietro calcola $\lambda$ con un errore di circa $\kappa(\lambda) \, u \lVert A \rVert_2$. Per la matrice triangolare della @fig:evc-opening i numeri di condizionamento variano da $2 \cdot 10^{6}$ a $2.7 \cdot 10^{7}$, e gli spostamenti osservati sono circa $0.6$ della stima.

## Matrici normali

Per una matrice [[normal-operator|normale]] gli autovettori possono essere scelti ortonormali, e allora l'autovettore sinistro di $\lambda$ coincide con quello destro: $A^{*} x = \bar\lambda x$. Quindi $y = x$ e $\kappa(\lambda) = 1$ per ogni autovalore semplice. Questo è coerente con Bauer e Fike, poiché $V$ è unitaria. Per le matrici hermitiane esiste un enunciato esatto, non solo al primo ordine: per Weyl (@cor:man-weyl), $\lvert \lambda_k(A + E) - \lambda_k(A) \rvert \le \lVert E \rVert_2$ per ogni $k$, e gli autovalori multipli non sono peggiori. Gli autovalori delle matrici simmetriche sono sempre ben condizionati, e gran parte del capitolo usa questo fatto.

## Blocchi di Jordan

Un autovalore multiplo privo di un insieme completo di autovettori si comporta molto peggio. Il volume A2 ha mostrato (@prop:jor-perturbation) che $\varepsilon$ nell'angolo $(n, 1)$ del [[jordan-block|blocco di Jordan]] $J_n(0)$ sposta il suo autovalore negli $n$ punti $\varepsilon^{1/n} e^{2\pi i k/n}$. Per $n = 6$ e $\varepsilon = 10^{-6}$ questo è uno spostamento di $0.1$. Il risultato successivo mostra che nessuna piccola perturbazione fa peggio.

::: proposition prop:evc-jordan-perturbation (Un blocco di Jordan sotto una qualsiasi piccola perturbazione) {lean="none: the proof needs a bound of the determinant of a perturbed Jordan block, and it is long"}
Sia $J = J_n(\lambda)$ un blocco di Jordan, e sia $\lVert E \rVert_2 = \varepsilon \le 1/n$. Allora ogni autovalore $\mu$ di $J + E$ soddisfa $\lvert \mu - \lambda \rvert \le (n \varepsilon)^{1/n}$.
:::

::: proof
Scrivi $J = \lambda I + N$, con $N$ la matrice che ha degli 1 sopra la diagonale, quindi $N^{n} = 0$ e $\lVert N^{k} \rVert_2 = 1$ per $k < n$. Sia $\delta = \lvert \mu - \lambda \rvert > 0$. Allora $J - \mu I = -(\mu - \lambda)(I - N/(\mu - \lambda))$, e la serie geometrica finita dà
$$ (J - \mu I)^{-1} = -\sum_{k = 0}^{n - 1} \frac{N^{k}}{(\mu - \lambda)^{k + 1}} , \qquad \lVert (J - \mu I)^{-1} \rVert_2 \le \sum_{k = 1}^{n} \delta^{-k} . $$
Poiché $J + E - \mu I = (J - \mu I)(I + (J - \mu I)^{-1} E)$ è singolare, $\lVert (J - \mu I)^{-1} E \rVert_2 \ge 1$. Se $\delta > 1$, la somma è al più $n/\delta$, quindi $1 \le n\varepsilon/\delta < n \varepsilon \le 1$, una contraddizione. Quindi $\delta \le 1$, la somma è al più $n \delta^{-n}$, e $1 \le n \delta^{-n} \varepsilon$.
:::

La @fig:evc-jordan confronta la perturbazione nell'angolo con perturbazioni casuali della stessa grandezza. Quelle casuali mettono meno peso nell'angolo e spostano gli autovalori un po' meno, ma la grandezza $\varepsilon^{1/n}$ è la stessa.

::: figure fig:evc-jordan {fig=c1-evc-jordan width=0.5}
Autovalori di $J_6(0) + E$ con $\lVert E \rVert_2 = 10^{-6}$. In colore: $E = 10^{-6} e_6 e_1^{\mathsf T}$, i sei punti sulla circonferenza di raggio $\varepsilon^{1/6} = 0.1$. In grigio: 30 matrici $E$ casuali.
:::

Una matrice vicina a un blocco di Jordan, come la matrice triangolare della @fig:evc-opening, ha autovalori semplici con numeri di condizionamento enormi. La stima al primo ordine vale allora solo per perturbazioni molto piccole, e oltre prevale il comportamento della @prop:evc-jordan-perturbation.

::: pitfall pit:evc-small-residual
Un residuo piccolo non significa un autovalore accurato. Se $\lVert A x - \mu x \rVert_2 = r$ con $\lVert x \rVert_2 = 1$, allora $\mu$ è un autovalore esatto di $A - r_{\mathrm{vec}} x^{*}$, una perturbazione di norma $r$, con $r_{\mathrm{vec}} = A x - \mu x$. L'errore in $\mu$ può comunque essere $\kappa(\lambda) r$. Solo per le matrici normali il residuo limita l'errore.
:::

::: check chk:evc-conditioning
1. Calcola $\kappa(\lambda)$ per entrambi gli autovalori di $\begin{pmatrix} 1 & 10 \\ 0 & 1.1 \end{pmatrix}$.
2. Perché $\kappa(\lambda) = 1$ per ogni autovalore semplice di una matrice reale simmetrica?
3. Modifica $J_4(0)$ con una perturbazione di grandezza $10^{-12}$. Di quanto può spostarsi il suo autovalore?
:::
