---
title: Condizionamento
source: content/A1-linear-algebra/11-least-squares/06-conditioning.md
source_hash: "e80666c2"
translator: agent
reviewed_by: ""
---

I dati misurati contengono errori, quindi il vettore $\mathbf{b}$ che usiamo non è quello esatto. Se $\mathbf{b}$ cambia un po', di quanto può cambiare la soluzione ai minimi quadrati $\hat{\mathbf{x}}$? Prendiamo le colonne $(1, 0, 0)$ e $(0, \varepsilon, 0)$ con un piccolo $\varepsilon > 0$. La soluzione ai minimi quadrati per $\mathbf{b} = (b_1, b_2, b_3)$ è $\hat{\mathbf{x}} = (b_1, b_2/\varepsilon)$. Una variazione di $b_2$ di $10^{-6}$ cambia $\hat x_2$ di $10^{-6}/\varepsilon$, che vale $1$ quando $\varepsilon = 10^{-6}$. La seconda colonna è corta, e la soluzione deve essere grande per raggiungere $\mathbf{b}$ con quella. Questa sezione misura l'effetto per una $A$ qualsiasi.

## Di quanto $A$ dilata

Per una matrice $A$ di dimensione $m \times n$ e un $\mathbf{x}$ non nullo di $\mathbb{R}^n$, il rapporto $\lVert A\mathbf{x} \rVert / \lVert \mathbf{x} \rVert$ dice di quanto $A$ dilata $\mathbf{x}$. Indichiamo con $\sigma_{\max}$ e $\sigma_{\min}$ il suo valore massimo e il suo valore minimo su tutti gli $\mathbf{x}$ non nulli. Questi valori esistono, e il Capitolo 13 li calcola come i valori singolari massimo e minimo di $A$. Se le colonne sono indipendenti, $A\mathbf{x} \neq \mathbf{0}$ per $\mathbf{x} \neq \mathbf{0}$, e $\sigma_{\min} > 0$. Il rapporto
$$ \kappa(A) = \frac{\sigma_{\max}}{\sigma_{\min}} \ge 1 $$
è il [numero di condizionamento]{.idx} di $A$. Il Capitolo 13 lo definisce con i valori singolari, e le due definizioni coincidono. Nell'esempio qui sopra, $\lVert A\mathbf{x} \rVert^2 = x_1^2 + \varepsilon^2 x_2^2$, quindi $\sigma_{\max} = 1$, $\sigma_{\min} = \varepsilon$ e $\kappa(A) = 1/\varepsilon$ quando $\varepsilon < 1$.

::: proposition prop:lsq-sensitivity (Sensibilità ai dati)
Sia $A$ una matrice $m \times n$ a colonne indipendenti e sia $\mathbf{b}$ un vettore con proiezione non nulla $\mathbf{p}$ su $C(A)$. Se $\mathbf{b}$ cambia in $\mathbf{b} + \delta\mathbf{b}$, la soluzione ai minimi quadrati passa da $\hat{\mathbf{x}}$ a $\hat{\mathbf{x}} + \delta\hat{\mathbf{x}}$ con
$$ \frac{\lVert \delta\hat{\mathbf{x}} \rVert}{\lVert \hat{\mathbf{x}} \rVert} \le \kappa(A)\,\frac{\lVert \delta\mathbf{b} \rVert}{\lVert \mathbf{p} \rVert} . $$ {#eq:lsq-sensitivity}
:::

::: proof
Per il @thm:least-squares-unique la soluzione è $(A^{\mathsf T}A)^{-1}A^{\mathsf T}\mathbf{b}$, una funzione lineare di $\mathbf{b}$, quindi $\delta\hat{\mathbf{x}}$ è la soluzione ai minimi quadrati per $\delta\mathbf{b}$ e $A\,\delta\hat{\mathbf{x}}$ è la proiezione di $\delta\mathbf{b}$ su $C(A)$. Una proiezione non è mai più lunga del vettore, poiché $\lVert \delta\mathbf{b} \rVert^2$ è la somma dei quadrati delle lunghezze della proiezione e del resto ortogonale. Quindi
$$ \sigma_{\min}\lVert \delta\hat{\mathbf{x}} \rVert \le \lVert A\,\delta\hat{\mathbf{x}} \rVert \le \lVert \delta\mathbf{b} \rVert, \qquad \lVert \mathbf{p} \rVert = \lVert A\hat{\mathbf{x}} \rVert \le \sigma_{\max}\lVert \hat{\mathbf{x}} \rVert . $$
La seconda disuguaglianza mostra che $\hat{\mathbf{x}} \neq \mathbf{0}$. Dividiamo la prima per $\sigma_{\min}$ e la seconda per $\sigma_{\max}$, e dividiamo i risultati tra loro.
:::

::: lean prop:lsq-sensitivity
:::

La stima ha due parti. Il fattore $\kappa(A)$ appartiene alla matrice: è grande quando le colonne sono quasi dipendenti, così che un $\mathbf{x}$ lungo dà un $A\mathbf{x}$ corto. Il rapporto $\lVert \delta\mathbf{b} \rVert / \lVert \mathbf{p} \rVert$ appartiene ai dati. Se $\mathbf{b}$ forma un angolo $\theta$ con $C(A)$, allora $\lVert \mathbf{p} \rVert = \lVert \mathbf{b} \rVert \cos\theta$, quindi un'approssimazione cattiva, con un residuo grande, peggiora la stima. Nell'esempio qui sopra vale l'uguaglianza: $\hat{\mathbf{x}} = (1, 0)$ per $\mathbf{b} = (1, 0, 0)$, e $\delta\mathbf{b} = (0, \delta, 0)$ dà $\lVert \delta\hat{\mathbf{x}} \rVert = \delta/\varepsilon = \kappa(A)\,\lVert \delta\mathbf{b} \rVert / \lVert \mathbf{p} \rVert$.

Anche gli errori in $A$ contano. La stima per una variazione di $A$ ha un termine $\kappa(A)$ e un termine di ordine $\kappa(A)^2\tan\theta$ [@trefethenbau1997, Lezione 18]. Quando il residuo è piccolo, $\tan\theta$ è piccolo e prevale il primo termine.

## Perché le equazioni normali perdono cifre

Un computer lavora con circa 16 cifre decimali. Un buon metodo, come la QR di Householder, calcola la soluzione esatta di un problema i cui dati differiscono dai tuoi nelle ultime cifre [@higham2002, Capitolo 20]. Per l'@eq:lsq-sensitivity, una variazione relativa di circa $10^{-16}$ nei dati può spostare la soluzione di $\kappa(A) \cdot 10^{-16}$, quando il residuo è piccolo. Quindi la QR perde circa $\log_{10}\kappa(A)$ cifre.

Le equazioni normali risolvono un sistema con matrice $A^{\mathsf T}A$, e l'arrotondamento nel formare e risolvere tale sistema agisce come una variazione di $A^{\mathsf T}A$. Il suo numero di condizionamento è il quadrato:
$$ \kappa(A^{\mathsf T}A) = \kappa(A)^2 . $$
Il Capitolo 13 lo dimostra con la decomposizione ai valori singolari. Quindi le equazioni normali perdono circa $2\log_{10}\kappa(A)$ cifre, il doppio della QR.

::: example ex:lsq-condition-lauchli (La matrice di Läuchli)
Per la matrice $A$ della @sec:least-squares-qr con colonne $(1, \varepsilon, 0)$ e $(1, 0, \varepsilon)$,
$$ \lVert A\mathbf{x} \rVert^2 = (x_1 + x_2)^2 + \varepsilon^2(x_1^2 + x_2^2) . $$
Per un versore $\mathbf{x}$, il primo termine varia da $0$ in $\mathbf{x} = (1, -1)/\sqrt2$ a $2$ in $\mathbf{x} = (1, 1)/\sqrt2$, poiché $(x_1 + x_2)^2 \le 2(x_1^2 + x_2^2)$. Quindi $\sigma_{\min} = \varepsilon$, $\sigma_{\max} = \sqrt{2 + \varepsilon^2}$ e $\kappa(A) \approx 1.4/\varepsilon$, che vale $1.4 \cdot 10^8$ per $\varepsilon = 10^{-8}$. La matrice $A^{\mathsf T}A$ manda $(1, 1)$ in $(2 + \varepsilon^2)(1, 1)$ e $(1, -1)$ in $\varepsilon^2(1, -1)$, quindi dilata queste direzioni ortogonali dei fattori $2 + \varepsilon^2$ e $\varepsilon^2$. Il suo numero di condizionamento è circa $2/\varepsilon^2 = 2 \cdot 10^{16}$, più di $10^{16}$, il massimo che 16 cifre possono contenere, ed è per questo che la $A^{\mathsf T}A$ calcolata risultò singolare.
:::

La @fig:normal-vs-qr mostra la regola all'opera. Adatta polinomi di grado da 1 a 13 a 21 punti su $[0, 1]$ con dati esatti, così che il residuo è 0. Al crescere del grado, le colonne $1, t, \dots, t^d$ diventano più vicine alla dipendenza e $\kappa(A)$ cresce da circa 4 a circa $10^{10}$. L'errore della QR cresce come $\kappa(A) \cdot 10^{-16}$ e resta sotto $10^{-7}$. L'errore delle equazioni normali sulla scala logaritmica cresce circa due volte più in fretta e, vicino a $\kappa(A) = 10^9$, la soluzione calcolata non ha nessuna cifra corretta.

::: figure fig:normal-vs-qr {fig=a1-normal-vs-qr width=0.75}
L'errore relativo della soluzione ai minimi quadrati in funzione del numero di condizionamento $\kappa(A)$, per adattamenti polinomiali di grado da 1 a 13 a 21 punti con dati esatti. La QR resta sotto $10^{-7}$. Le equazioni normali perdono circa il doppio delle cifre e falliscono vicino a $\kappa(A) = 10^9$.
:::

::: pitfall pit:lsq-small-residual
Un residuo piccolo non significa un $\hat{\mathbf{x}}$ accurato. Quando $\kappa(A)$ è grande, esiste un vettore $\mathbf{y}$ lungo con un $A\mathbf{y}$ corto, e $\hat{\mathbf{x}} + \mathbf{y}$ ha un residuo quasi uguale a quello di $\hat{\mathbf{x}}$. Quindi molti vettori molto lontani tra loro vanno bene per i dati quasi allo stesso modo, e i dati non possono scegliere tra loro. Un metodo di calcolo migliore non aiuta. Cambia il modello, per esempio con colonne ortogonali come nella @sec:approximation, oppure raccogli dati che separino le colonne.
:::

::: pitfall pit:lsq-units
Il numero di condizionamento dipende dalle unità. Se una colonna di $A$ contiene lunghezze in chilometri e un'altra in millimetri, $\kappa(A)$ può essere grande solo per via delle scale. Dividere ogni colonna per la sua lunghezza cambia $\hat{\mathbf{x}}$ soltanto degli stessi fattori e spesso riduce molto $\kappa(A)$.
:::

::: check chk:conditioning
1. Calcola $\kappa(A)$ per $A$ con colonne $(2, 0, 0)$ e $(0, 0.01, 0)$.
2. Per quali $\mathbf{b}$ si ha $\mathbf{p} = \mathbf{0}$ e quanto vale allora $\hat{\mathbf{x}}$?
3. Se $\kappa(A) = 10^6$, quante cifre corrette puoi aspettarti dalla QR e dalle equazioni normali in precisione doppia, con un residuo piccolo?
:::
