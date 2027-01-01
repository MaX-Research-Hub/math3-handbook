---
title: Sovrarilassamento successivo
source: content/C1-numerical-analysis/08-iterative-methods/04-itm-sor.md
source_hash: "e959c476"
translator: agent
reviewed_by: ""
---

In ogni punto il metodo di Gauss-Seidel porta $x_i$ verso il valore che soddisfa l'equazione $i$-esima. Poiché l'errore è liscio, i vicini sono sbagliati di circa la stessa quantità del punto stesso, e il passo risulta troppo corto. Il rimedio, trovato da Frankel e da Young intorno al 1950 [@frankel1950; @young1954], consiste nell'andare oltre quanto indicato da Gauss-Seidel.

## Il metodo

::: definition def:itm-sor (Sovrarilassamento successivo)
Sia $A$ una matrice con diagonale non nulla e sia $\omega$ un numero reale. Il metodo di **sovrarilassamento successivo** (SOR) con [parametro di rilassamento]{.idx} $\omega$ calcola, per $i = 1, \dots, n$ in successione,
$$ (x_{k + 1})_i = (x_k)_i + \omega \bigl( \tilde{x}_i - (x_k)_i \bigr) , \qquad \tilde{x}_i = \frac{1}{a_{ii}} \Bigl( b_i - \sum_{j < i} a_{ij} (x_{k + 1})_j - \sum_{j > i} a_{ij} (x_k)_j \Bigr) . $$ {#eq:itm-sor}
:::

::: lean def:itm-sor
:::

Qui $\tilde{x}_i$ è il valore di Gauss-Seidel, e SOR copre la frazione $\omega$ del percorso verso di esso. Per $\omega = 1$ si ritrova Gauss-Seidel, per $\omega > 1$ si va oltre, e per $\omega < 1$ si parla di sottorilassamento. Moltiplica l'@eq:itm-sor per $a_{ii}$ e raccogli i nuovi valori a sinistra:
$$ (D - \omega L) x_{k + 1} = \bigl( (1 - \omega) D + \omega U \bigr) x_k + \omega b . $$
Quindi SOR è lo splitting con $M = \frac{1}{\omega} D - L$, e la sua matrice di iterazione è
$$ G_\omega = (D - \omega L)^{-1} \bigl( (1 - \omega) D + \omega U \bigr) . $$ {#eq:itm-sor-matrix}
Il codice è una riga più lungo di Gauss-Seidel. Nell'ordine riga per riga, i vicini sotto e a sinistra contengono già valori nuovi quando si aggiorna un punto:

```go file=examples/C1/iterative/iterative.go region=sor
for i := 0; i < m; i++ {
    for j := 0; j < m; j++ {
        k := i*m + j
        s := h2 * b[k]
        if i > 0 {
            s += x[k-m] // already new
        }
        if i < m-1 {
            s += x[k+m] // still old
        }
        if j > 0 {
            s += x[k-1] // already new
        }
        if j < m-1 {
            s += x[k+1] // still old
        }
        x[k] += omega * (s/4 - x[k]) // omega = 1 is Gauss-Seidel
    }
}
```

Un passo costa circa $8n$ flop, contro $6n$ di Gauss-Seidel. Esempio: nel problema modello con $m = 16$, Gauss-Seidel richiede 533 passi per ridurre il residuo di un fattore $10^{8}$, mentre SOR con $\omega = 1.69$ ne richiede 64.

Un caso contrario: SOR con $\omega = 2$ non è un metodo convergente per alcuna matrice simmetrica definita positiva, e nemmeno SOR con $\omega \le 0$. Il risultato seguente spiega perché.

## Quali parametri funzionano

::: proposition prop:itm-kahan-bound (Disuguaglianza di Kahan) {lean="none: the proof needs the determinant of the SOR matrix as the product of its eigenvalues with multiplicity, and it is long"}
Per ogni $A$ con diagonale non nulla e ogni $\omega$, $\rho(G_\omega) \ge \lvert \omega - 1 \rvert$. Quindi SOR può convergere da qualsiasi punto di partenza solo se $0 < \omega < 2$.
:::

::: proof
Le matrici $D - \omega L$ e $(1 - \omega) D + \omega U$ sono triangolari, con diagonali $D$ e $(1 - \omega) D$. Quindi
$$ \det G_\omega = \frac{\det\bigl( (1 - \omega) D \bigr)}{\det D} = (1 - \omega)^{n} . $$
Il determinante è il prodotto degli $n$ autovalori, quindi almeno uno di essi soddisfa $\lvert \lambda \rvert \ge \lvert 1 - \omega \rvert$. Se $\omega \le 0$ oppure $\omega \ge 2$, allora $\rho(G_\omega) \ge 1$, e per il @thm:itm-splitting-converges esiste un punto di partenza per cui SOR non converge.
:::

Per le matrici simmetriche definite positive, la condizione è anche sufficiente. La dimostrazione è quella della @prop:itm-gauss-seidel-spd con un parametro in più.

::: theorem thm:itm-ostrowski-reich (Teorema di Ostrowski-Reich) {lean="none: the proof needs the energy norm of a positive definite matrix and the spectral radius of a matrix, and it is long"}
Se $A$ è reale simmetrica definita positiva e $0 < \omega < 2$, allora $\rho(G_\omega) < 1$ e SOR converge da qualsiasi punto di partenza.
:::

::: proof
Come prima $U = L^{\mathsf T}$. Sia $G_\omega v = \lambda v$ con $v \ne 0$, poni $\delta = v^{*} D v > 0$ e $\alpha = v^{*} L v = a + \mathrm{i} c$, cosicché $v^{*} L^{\mathsf T} v = \bar{\alpha}$ e $v^{*} A v = \delta - 2a > 0$. Moltiplica $\bigl( (1 - \omega) D + \omega L^{\mathsf T} \bigr) v = \lambda (D - \omega L) v$ a sinistra per $v^{*}$:
$$ (1 - \omega) \delta + \omega \bar{\alpha} = \lambda (\delta - \omega \alpha) . $$
Chiama $p$ il primo membro e $q$ il fattore a destra. Entrambi hanno parte immaginaria $-\omega c$, quindi
$$ \lvert q \rvert^{2} - \lvert p \rvert^{2} = (\delta - \omega a)^{2} - \bigl( (1 - \omega) \delta + \omega a \bigr)^{2} . $$
Questa è una differenza di due quadrati. I suoi fattori sono $\delta - \omega a - (1 - \omega)\delta - \omega a = \omega(\delta - 2a)$ e $\delta - \omega a + (1 - \omega)\delta + \omega a = (2 - \omega)\delta$. Quindi
$$ \lvert q \rvert^{2} - \lvert p \rvert^{2} = \omega (2 - \omega) \, \delta \, (\delta - 2a) > 0 . $$
In particolare $q \ne 0$, quindi $\lambda = p/q$ e $\lvert \lambda \rvert < 1$.
:::

Il teorema è dovuto a Reich per $\omega = 1$ e a Ostrowski per ogni $\omega$ in $(0, 2)$ [@reich1949; @ostrowski1954].

## Il parametro ottimale

Per il problema modello, l'argomento del livello della @prop:itm-model-rates fornisce una relazione esatta tra gli autovalori di SOR e quelli di Jacobi.

::: proposition prop:itm-optimal-omega (Relazione di Young e parametro ottimale) {lean="none: the proof needs all the eigenvalues of the model problem and Young's relation for consistently ordered matrices, and it is long"}
Considera il problema modello nell'ordine riga per riga, e sia $0 < \omega < 2$, $\omega \ne 1$.

1. Un numero $\lambda \ne 0$ è autovalore di $G_\omega$ esattamente quando $(\lambda + \omega - 1)^{2} = \lambda \omega^{2} \mu^{2}$ per un autovalore $\mu$ di $G_J$.
2. Posto $\bar{\mu} = \rho(G_J) = \cos \pi h$, il raggio spettrale $\rho(G_\omega)$ è minimo per
$$ \omega_{\mathrm{opt}} = \frac{2}{1 + \sqrt{1 - \bar{\mu}^{2}}} = \frac{2}{1 + \sin \pi h} , \qquad \rho(G_{\omega_{\mathrm{opt}}}) = \omega_{\mathrm{opt}} - 1 = \frac{1 - \sin \pi h}{1 + \sin \pi h} . $$ {#eq:itm-omega-opt}
:::

::: proof
1. Con $B_L = D^{-1} L$ e $B_U = D^{-1} U$, si ha $\lambda (D - \omega L) - (1 - \omega) D - \omega U = D \bigl( (\lambda + \omega - 1) I - \omega (\lambda B_L + B_U) \bigr)$. Scegli $t$ tale che $t^{2} = \lambda$. Nella dimostrazione della @prop:itm-model-rates abbiamo visto che $\lambda B_L + B_U$ è simile a $t\, G_J$. Quindi $\lambda$ è autovalore di $G_\omega$ esattamente quando $\lambda + \omega - 1 = \omega t \mu$ per un autovalore $\mu$ di $G_J$. Poiché $\pm\mu$ sono entrambi autovalori, questo equivale a $(\lambda + \omega - 1)^{2} = \omega^{2} \lambda \mu^{2}$.

2. Fissa un autovalore $\mu \in [0, \bar{\mu}]$ e scrivi la relazione della parte 1 come equazione quadratica in $t = \sqrt{\lambda}$:
$$ t^{2} - \omega \mu t + (\omega - 1) = 0 . $$
Il suo discriminante $\omega^{2} \mu^{2} - 4(\omega - 1)$ si annulla per $\omega_\mu = 2 / (1 + \sqrt{1 - \mu^{2}})$. Per $\omega \ge \omega_\mu$ le due radici sono coniugate complesse, con prodotto $\omega - 1$, quindi $\lvert \lambda \rvert = \lvert t \rvert^{2} = \omega - 1$. Per $\omega < \omega_\mu$ le radici sono reali, e la maggiore è $t = \frac{1}{2} \bigl( \omega\mu + \sqrt{\omega^{2}\mu^{2} - 4(\omega - 1)} \bigr)$. Questa radice cresce con $\mu$, quindi $\rho(G_\omega)$ è determinato da $\mu = \bar{\mu}$, e $\omega_{\bar{\mu}}$ è il più grande dei $\omega_\mu$. Su $[\omega_{\bar{\mu}}, 2)$ ogni autovalore soddisfa $\lvert \lambda \rvert \le \omega - 1$, con uguaglianza per $\mu = \bar{\mu}$, quindi $\rho(G_\omega) = \omega - 1$ cresce in quell'intervallo. Su $(0, \omega_{\bar{\mu}})$ la radice $t^{2}$ decresce al crescere di $\omega$, il che è un esercizio di analisi [@young1954, Sezione 4]. Quindi il valore minimo è in $\omega_{\bar{\mu}}$, che è @eq:itm-omega-opt con $\sqrt{1 - \cos^{2} \pi h} = \sin \pi h$.
:::

La relazione vale per ogni matrice ordinata in modo coerente i cui autovalori di Jacobi sono reali, e Young l'ha dimostrata in questa generalità nella sua tesi del 1950 [@young1954]. La @fig:itm-sor-omega mostra $\rho(G_\omega)$ per $h = 1/16$. La curva presenta un punto angoloso in $\omega_{\mathrm{opt}} \approx 1.67$.

::: figure fig:itm-sor-omega {fig=c1-itm-sor-omega width=0.8}
Il raggio spettrale di SOR in funzione di $\omega$ per il problema modello con $h = 1/16$. La curva è la formula di Young della @prop:itm-optimal-omega, e i punti sono gli autovalori di $G_\omega$ di modulo massimo, calcolati con numpy per $m = 15$. Per $\omega = 1$ (Gauss-Seidel) il raggio è $\cos^{2}(\pi/16) \approx 0.96$; per $\omega_{\mathrm{opt}} \approx 1.67$ (linea tratteggiata) è circa $0.67$.
:::

Poiché la curva è ripida a sinistra, è meglio scegliere $\omega$ un po' troppo grande che un po' troppo piccolo. Per $h = 1/16$, $\omega = 1.6$ dà $\rho \approx 0.83$, mentre $\omega = 1.75$ dà $0.75$.

Per $h$ piccolo, $\sin \pi h \approx \pi h$, e
$$ \rho(G_{\omega_{\mathrm{opt}}}) \approx 1 - 2\pi h . $$
Il divario $1 - \rho$ è dell'ordine di $h$ per SOR e dell'ordine di $h^{2}$ per Gauss-Seidel. La @fig:itm-spectral-radius mostra i tre divari in scala logaritmica sui due assi. Per $h = 1/1{,}000$ un passo di SOR ottimale equivale a circa $2/(\pi h) \approx 640$ passi di Gauss-Seidel.

::: figure fig:itm-spectral-radius {fig=c1-itm-spectral-radius width=0.8}
Il divario $1 - \rho$ in funzione di $h$, in scala logaritmica sui due assi, per Jacobi ($1 - \cos \pi h$), Gauss-Seidel ($1 - \cos^{2} \pi h$) e SOR con $\omega_{\mathrm{opt}}$ ($1 - \rho \approx 2\pi h$). I punti sono autovalori calcolati per $m = 3$, 7 e 15. Le pendenze sono 2, 2 e 1, quindi il numero di passi cresce come $h^{-2}$ per i primi due metodi e come $h^{-1}$ per SOR.
:::

Dimezzando $h$ ora raddoppia il numero di passi: per $m = 16, 32, 64, 128$ il codice Go richiede 64, 124, 248 e 501 passi di SOR. Il lavoro totale è dell'ordine di $n h^{-1} = n^{3/2}$, senza memoria aggiuntiva. Fuori dal problema modello è necessario stimare $\omega_{\mathrm{opt}}$.

::: pitfall pit:itm-sor-count
Il numero 64 per $m = 16$ è maggiore di quanto previsto dall'@eq:itm-steps: $\rho = 0.69$ suggerirebbe circa 50 passi per otto cifre. In $\omega_{\mathrm{opt}}$ le due radici dell'equazione quadratica coincidono, $G_\omega$ non è diagonalizzabile, e l'errore si comporta come $k \rho^{k}$ anziché come $\rho^{k}$. Il raggio spettrale è l'indicatore corretto nel lungo periodo, ma i primi passi possono essere più lenti (@pit:itm-transient).
:::

::: check chk:itm-sor
1. Quanto vale $\det G_\omega$ per $\omega = 1.5$ e $n = 4$? Cosa ci dice questo su $\rho(G_\omega)$?
2. Calcola $\omega_{\mathrm{opt}}$ e $\rho$ per $h = 1/100$. Quanti passi servono all'incirca per ottenere otto cifre?
3. Perché SOR con $\omega_{\mathrm{opt}}$ non è ancora sufficiente per una griglia con $m = 10^{4}$?
:::
