---
title: Operatori positivi e radici quadrate
source: content/A2-advanced-linear-algebra/09-spectral/06-spec-positive.md
source_hash: "337a931e"
translator: agent
reviewed_by: ""
---

Un numero complesso $z$ è reale e maggiore o uguale di 0 esattamente quando $z = \overline{w}w$ per un certo $w$, e in tal caso ha esattamente una radice quadrata maggiore o uguale di 0. Gli operatori della forma $R^*R$ hanno il ruolo di questi numeri. A1 li ha incontrati come matrici [[positive-semidefinite|semidefinite positive]].

## Operatori positivi

::: definition def:spec-positive-operator (Operatore positivo)
Un operatore $T$ su uno spazio con prodotto scalare di dimensione finita è **positivo** quando $T$ è autoaggiunto e $\langle v, Tv \rangle \ge 0$ per ogni vettore $v$. È [definito positivo]{.idx} quando inoltre $\langle v, Tv \rangle > 0$ per ogni $v \neq 0$.
:::

::: lean def:spec-positive-operator
:::

Su uno spazio complesso la condizione $T = T^*$ è automatica: se ogni $\langle v, Tv \rangle$ è reale, allora $T$ è autoaggiunto per il @thm:cip-self-adjoint-real. Su uno spazio reale è necessaria, poiché il quarto di giro $R$ ha $\langle v, Rv \rangle = 0$ per ogni $v$. Un operatore positivo corrisponde a ciò che A1 chiama matrice semidefinita positiva. Molti libri dicono «semidefinito positivo» anche qui, e riservano «positivo» a definito positivo.

::: definition def:spec-square-root (Radice quadrata)
Una **radice quadrata** di un operatore $T$ è un operatore $R$ tale che $R^2 = T$.
:::

::: lean def:spec-square-root
:::

::: theorem thm:spec-square-root (Operatori positivi e radici quadrate)
Sia $T$ un operatore autoaggiunto su uno spazio con prodotto scalare di dimensione finita $V$. Le seguenti condizioni sono equivalenti:

1. $T$ è positivo;
2. ogni autovalore di $T$ è maggiore o uguale di 0;
3. $T$ ha una radice quadrata positiva;
4. $T = R^*R$ per un certo operatore $R$ su $V$.

Un operatore positivo ha esattamente una radice quadrata positiva, indicata con $\sqrt{T}$.
:::

::: proof
(1) implica (2): se $Tv = \lambda v$ con $v \neq 0$, allora $\lambda\lVert v \rVert^2 = \langle v, Tv \rangle \ge 0$. (2) implica (3): scriviamo $T = \sum_k \lambda_kP_k$ come nell'@eq:spec-decomposition e poniamo $R = \sum_k \sqrt{\lambda_k}\,P_k$. Allora $R$ è autoaggiunto, $R^2 = \sum_k \lambda_kP_k = T$, e $\langle v, Rv \rangle = \sum_k \sqrt{\lambda_k}\,\lVert P_kv \rVert^2 \ge 0$. (3) implica (4): un $R$ positivo con $R^2 = T$ ha $R^* = R$, quindi $T = R^*R$. (4) implica (1): $(R^*R)^* = R^*R$ e $\langle v, R^*Rv \rangle = \lVert Rv \rVert^2 \ge 0$.

Per l'unicità, sia $R$ una qualsiasi radice quadrata positiva di $T$, con la decomposizione spettrale $R = \sum_j \mu_jQ_j$, dove i $\mu_j \ge 0$ sono distinti. Allora $T = R^2 = \sum_j \mu_j^2Q_j$. I numeri $\mu_j^2$ sono anch'essi distinti, quindi questa è la decomposizione spettrale di $T$. Quindi le $Q_j$ sono le proiezioni $P_k$ sugli autospazi di $T$, e $\mu_j$ è la radice quadrata dell'autovalore corrispondente. Perciò $R = \sum_k \sqrt{\lambda_k}\,P_k$, l'operatore della prima parte.
:::

::: lean thm:spec-square-root
:::

La dimostrazione fornisce il metodo: si trova la decomposizione spettrale e si prendono le radici quadrate degli autovalori. Un operatore positivo $R^*R$ è definito positivo esattamente quando $R$ è iniettivo, perché $\langle v, R^*Rv \rangle = \lVert Rv \rVert^2$.

::: example ex:spec-square-root (Le radici quadrate di una matrice di ordine 2)
Sia $P = \begin{pmatrix} 5 & 4 \\ 4 & 5 \end{pmatrix}$. I suoi autovalori sono 9 su $(1, 1)$ e 1 su $(1, -1)$, quindi $P = 9P_1 + P_2$ con $P_1 = \frac12\begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}$ e $P_2 = \frac12\begin{pmatrix} 1 & -1 \\ -1 & 1 \end{pmatrix}$. Dunque
$$ \sqrt{P} = 3P_1 + P_2 = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix} . $$
Esistono altre radici quadrate. Le scelte $\pm3P_1 \pm P_2$ danno quattro radici quadrate autoaggiunte, tra cui $3P_1 - P_2 = \begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix}$, che ha l'autovalore $-1$. Solo una delle quattro è positiva.
:::

La @fig:spec-square-root disegna l'azione di $P$ e $\sqrt{P}$ sulla circonferenza goniometrica.

::: figure fig:spec-square-root {fig=a2-spec-square-root width=0.6}
La circonferenza goniometrica (in grigio), la sua immagine tramite $R = \sqrt{P} = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ (a colori) e la sua immagine tramite $P = R^2 = \begin{pmatrix} 5 & 4 \\ 4 & 5 \end{pmatrix}$ (in nero). Lungo l'autovettore $(1, 1)$ le tre curve arrivano alle distanze 1, 3 e 9. Lungo l'altro autovettore tutte e tre arrivano a 1.
:::

La matrice $I$ di ordine 2 mostra che senza la positività la radice quadrata può essere ben lontana dall'essere unica. Ogni riflessione $R$ rispetto a una retta per 0 ha $R^2 = I$, quindi $I$ ha infinite radici quadrate autoaggiunte. La sua unica radice quadrata positiva è $I$.

## Calcolo della radice quadrata

La funzione Go `Sqrt` del pacchetto `normal` segue la dimostrazione. Trova gli autovalori e una base ortonormale di autovettori con il metodo di Jacobi, e poi somma i termini $\sqrt{\lambda_k}\,u_ku_k^*$.

```go file=examples/A2/normal/normal.go region=sqrt
r := cmat.Zero(n, n) // r = V diag(sqrt(lambda_k)) V^*
for k, x := range vals {
    if x < -tol*scale {
        return nil, ErrNotPositive
    }
    s := complex(math.Sqrt(math.Max(x, 0)), 0)
    for i := 0; i < n; i++ {
        for j := 0; j < n; j++ {
            r[i][j] += s * v[i][k] * cmplx.Conj(v[j][k])
        }
    }
}
```

Una matrice hermitiana con un autovalore negativo genera un errore. I test verificano l'@ex:spec-square-root e una matrice positiva casuale non invertibile.

In probabilità, la matrice di covarianza $\Sigma$ di un vettore casuale è positiva (P1, Capitolo 7). Se $Z$ ha componenti normali standard indipendenti, allora $X = \sqrt{\Sigma}\,Z$ ha matrice di covarianza $\sqrt{\Sigma}\,I\,\sqrt{\Sigma} = \Sigma$. Ciascun fattore $\Sigma = LL^*$ funziona nello stesso modo con $X = LZ$, e il fattore di Cholesky di A1 è il più economico da calcolare.

::: check chk:spec-positive
Quali di queste matrici sono positive? $\begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix}$, $\begin{pmatrix} 2 & -1 \\ -1 & 2 \end{pmatrix}$, $\begin{pmatrix} 1 & i \\ -i & 1 \end{pmatrix}$, $\begin{pmatrix} 0 & 0 \\ 0 & -1 \end{pmatrix}$.
:::
