---
title: Applicazioni
source: content/N2-multivariable-calculus/09-lagrange/04-lag-applications.md
source_hash: "cb33ff1f"
translator: agent
reviewed_by: ""
---

Questa sezione applica il metodo a quattro problemi classici. La parte difficile è spesso il passo 1, la dimostrazione che il valore estremo esiste, non le equazioni.

## La scatola di volume massimo in un ellissoide

Troviamo la scatola di volume massimo con facce parallele ai piani coordinati contenuta nell'ellissoide
$$ \frac{x^2}{a^2} + \frac{y^2}{b^2} + \frac{z^2}{c^2} = 1 , \qquad a, b, c > 0 . $$
Per simmetria la scatola ha centro nell'origine e il suo vertice $(x, y, z)$ con $x, y, z > 0$ sta sull'ellissoide, e il suo volume è $V = 8xyz$. Sulla parte $E_+$ dell'ellissoide con $x, y, z \ge 0$, che è compatta, $V$ ha un valore massimo. Sul bordo di $E_+$, dove una coordinata è 0, il volume è 0, quindi il valore massimo si trova in un punto con $x, y, z > 0$. Un tale punto è un massimo locale di $V$ sull'intero ellissoide, e il teorema vi si applica, poiché $\nabla g = (2x/a^2, 2y/b^2, 2z/c^2) \ne \mathbf{0}$.

Le equazioni sono
$$ 8yz = \frac{2\lambda x}{a^2} , \qquad 8xz = \frac{2\lambda y}{b^2} , \qquad 8xy = \frac{2\lambda z}{c^2} . $$
Moltiplichiamole per $x$, $y$ e $z$: ogni primo membro diventa $8xyz$, quindi
$$ \frac{x^2}{a^2} = \frac{y^2}{b^2} = \frac{z^2}{c^2} . $$
Questi tre numeri uguali hanno somma 1, quindi ciascuno è $\tfrac13$. Il vertice è $(a, b, c)/\sqrt3$, e il volume massimo è
$$ V = \frac{8abc}{3\sqrt3} . $$
L'ellissoide ha volume $\tfrac43 \pi abc$ (il Capitolo 11 lo dimostra), quindi la scatola di volume massimo ne riempie la frazione $2/(\sqrt3 \, \pi) \approx 0.368$, qualunque siano $a$, $b$ e $c$. La @fig:lag-box mostra il caso $a = 2$, $b = \tfrac32$, $c = 1$, con $V = 8/\sqrt3 \approx 4.619$.

::: figure fig:lag-box {fig=n2-box-in-ellipsoid width=0.55}
La scatola di volume massimo contenuta nell'ellissoide con semiassi $2$, $\tfrac32$ e $1$. Il suo vertice $(2, \tfrac32, 1)/\sqrt3$ sta sull'ellissoide e il suo volume è $8/\sqrt3 \approx 4.619$.
:::

## La distanza da un punto a una curva

Troviamo i punti della parabola $y = x^2$ più vicini a $\mathbf{p} = (0, 2)$, come nella @fig:lag-distance. Minimizziamo il quadrato della distanza $f(x, y) = x^2 + (y - 2)^2$, che ha gli stessi punti di minimo della distanza ma derivate più semplici, sotto il vincolo $g(x, y) = y - x^2 = 0$.

La parabola non è limitata, quindi il passo 1 richiede un ragionamento. L'origine appartiene alla parabola ed è a distanza 2 da $\mathbf{p}$. I punti della parabola a distanza al più 2 da $\mathbf{p}$ formano un insieme chiuso e limitato $K$, non vuoto. Quindi $f$ ha un valore minimo su $K$, e poiché $f > 4$ fuori da $K$, questo è il valore minimo sull'intera parabola.

Il gradiente $\nabla g = (-2x, 1)$ non è mai nullo. Le equazioni sono
$$ 2x = -2\lambda x , \qquad 2(y - 2) = \lambda , \qquad y = x^2 . $$
Se $x = 0$, allora $y = 0$ e $\lambda = -4$. Se $x \ne 0$, allora $\lambda = -1$, quindi $y = \tfrac32$ e $x = \pm \sqrt{3/2}$. I valori sono $f(0, 0) = 4$ e $f(\pm\sqrt{3/2}, \tfrac32) = \tfrac32 + \tfrac14 = \tfrac74$. Quindi i punti più vicini sono $(\pm \sqrt{3/2}, \tfrac32)$, alla distanza $\sqrt7/2 \approx 1.323$.

Anche l'origine soddisfa le equazioni, ma non è un minimo. Lungo la parabola, $f(x, x^2) = x^4 - 3x^2 + 4$, che ha un massimo locale in $x = 0$. Le equazioni di Lagrange trovano tutti i punti in cui $f$ è stazionaria lungo la curva, e solo un confronto dei valori li distingue.

::: figure fig:lag-distance {fig=n2-distance-to-curve width=0.5}
La parabola $y = x^2$ e il punto $\mathbf{p} = (0, 2)$. La circonferenza di raggio $\sqrt7/2$ centrata in $\mathbf{p}$ tocca la parabola nei due punti più vicini, e i segmenti da $\mathbf{p}$ a essi sono normali alla parabola. Anche l'origine soddisfa le equazioni, ma lì vicino la parabola passa all'interno della circonferenza tratteggiata di raggio 2: è un massimo locale della distanza.
:::

La figura mostra la geometria. In un punto più vicino $\mathbf{q}$ l'equazione $\nabla f = \lambda \nabla g$ dice che $\mathbf{q} - \mathbf{p}$ è normale alla curva. Questo vale per ogni curva liscia e ogni punto $\mathbf{p}$ non su di essa. È il motivo per cui il percorso più breve da un punto a una strada incontra la strada ad angolo retto.

## La disuguaglianza tra le medie

La media aritmetica di numeri positivi $x_1, \dots, x_n$ è $(x_1 + \dots + x_n)/n$, e la loro media geometrica è $(x_1 x_2 \cdots x_n)^{1/n}$.

::: proposition prop:lag-am-gm (Disuguaglianza tra le medie)
Per tutti i numeri positivi $x_1, \dots, x_n$,
$$ (x_1 x_2 \cdots x_n)^{1/n} \le \frac{x_1 + \dots + x_n}{n} , $$
con uguaglianza solo quando $x_1 = x_2 = \dots = x_n$.
:::

::: proof
Fissiamo $s > 0$ e consideriamo $P(\mathbf{x}) = x_1 x_2 \cdots x_n$ sull'insieme $T$ dei punti con tutti gli $x_i \ge 0$ e $x_1 + \dots + x_n = s$. L'insieme $T$ è chiuso e limitato, quindi $P$ ha un valore massimo su $T$. Tale valore è positivo, poiché $P(s/n, \dots, s/n) > 0$, ed è raggiunto in un punto $\mathbf{a}$ con tutti gli $a_i > 0$, altrimenti $P$ sarebbe 0. Allora $\mathbf{a}$ è un massimo locale di $P$ sull'insieme $x_1 + \dots + x_n = s$ nell'insieme aperto $U = (0, \infty)^n$.

Il vincolo $g(\mathbf{x}) = x_1 + \dots + x_n$ ha $\nabla g = (1, \dots, 1) \ne \mathbf{0}$. Poiché $\partial_i P(\mathbf{x}) = P(\mathbf{x})/x_i$ su $U$, il teorema di Lagrange dà $P(\mathbf{a})/a_i = \lambda$ per ogni $i$. Quindi tutti gli $a_i$ sono uguali a $P(\mathbf{a})/\lambda$, e dunque a $s/n$, e $\mathbf{a}$ è l'unico punto di $T$ in cui $P$ è massimo. Ciò dà $x_1 \cdots x_n \le (s/n)^n$ su $T$, con uguaglianza solo in $\mathbf{a}$. Prendiamo $s = x_1 + \dots + x_n$ ed estraiamo la radice $n$-esima.
:::

::: lean prop:lag-am-gm
:::

La dimostrazione mostra lo schema di molte disuguaglianze: per dimostrare $F \le G$, si fissa $G$ e si mostra con i moltiplicatori che il valore massimo di $F$ è al più $G$. L'@exr:lag-weighted-am-gm dimostra in questo modo una versione pesata.

## Autovalori come valori estremi

Sia $A$ una matrice reale simmetrica $n \times n$ e sia $Q(\mathbf{x}) = \mathbf{x} \cdot A\mathbf{x} = \sum_{j,k} a_{jk} x_j x_k$ la sua forma quadratica (@def:quadratic-form). L'algebra lineare ha dimostrato che $A$ ha autovalori reali e una base ortonormale di autovettori (@thm:spectral-real), e che il quoziente di Rayleigh $Q(\mathbf{x})/\mathbf{x} \cdot \mathbf{x}$ è compreso tra il più piccolo e il più grande autovalore (@thm:rayleigh). I moltiplicatori danno, con l'analisi, il secondo fatto e una parte del primo.

::: proposition prop:rayleigh-quotient-extremum (Valori estremi del quoziente di Rayleigh)
Sia $A$ una matrice reale simmetrica $n \times n$ e sia $Q(\mathbf{x}) = \mathbf{x} \cdot A\mathbf{x}$. Sulla sfera unitaria $\lVert \mathbf{x} \rVert = 1$, la forma $Q$ ha un valore massimo $\lambda_{\max}$ e un valore minimo $\lambda_{\min}$. Ciascun punto in cui uno di essi è raggiunto è un autovettore di $A$, con autovalore $\lambda_{\max}$ o $\lambda_{\min}$. Ogni autovalore reale di $A$ è compreso tra $\lambda_{\min}$ e $\lambda_{\max}$.
:::

::: proof
La sfera unitaria è chiusa e limitata, e $Q$ è continua, quindi i due valori estremi esistono. Prendiamo il vincolo $g(\mathbf{x}) = \mathbf{x} \cdot \mathbf{x} = 1$, con $\nabla g = 2\mathbf{x}$, che non è nullo sulla sfera. Le derivate parziali di $Q$ sono
$$ \partial_i Q(\mathbf{x}) = \sum_k a_{ik} x_k + \sum_j a_{ji} x_j = 2 (A\mathbf{x})_i , $$
poiché $a_{ji} = a_{ij}$, quindi $\nabla Q = 2A\mathbf{x}$. In un punto $\mathbf{u}$ della sfera in cui $Q$ ha un estremo, il teorema di Lagrange dà $2A\mathbf{u} = 2\lambda \mathbf{u}$. Quindi $\mathbf{u}$ è un autovettore, e il suo autovalore è $\lambda = \lambda \, \mathbf{u} \cdot \mathbf{u} = \mathbf{u} \cdot A\mathbf{u} = Q(\mathbf{u})$, il valore estremo. Se $\mu$ è un autovalore reale con un autovettore unitario $\mathbf{w}$, allora $\mu = Q(\mathbf{w})$ è compreso tra $\lambda_{\min}$ e $\lambda_{\max}$.
:::

::: lean prop:rayleigh-quotient-extremum
:::

Quindi una matrice reale simmetrica ha un autovalore reale e un autovettore reale, e non ci sono serviti numeri complessi per vederlo. L'autovettore dell'autovalore più grande è la direzione in cui la forma è massima. La @fig:lag-rayleigh lo mostra per
$$ A = \begin{pmatrix} 5 & 2 \\ 2 & 2 \end{pmatrix} , \qquad Q(\cos t, \sin t) = \tfrac72 + \tfrac32 \cos 2t + 2 \sin 2t . $$
L'ampiezza dell'espressione finale è $\sqrt{9/4 + 4} = \tfrac52$, quindi $Q$ varia tra $\tfrac72 - \tfrac52 = 1$ e $\tfrac72 + \tfrac52 = 6$ sulla circonferenza, e 1 e 6 sono gli autovalori di $A$. L'@exr:lag-second-eigenvalue trova gli altri autovalori aggiungendo vincoli.

::: figure fig:lag-rayleigh {fig=n2-rayleigh-sphere width=0.85}
(a) La circonferenza unitaria e le curve di livello $Q = 6$ e $Q = 1$ di $Q(\mathbf{x}) = \mathbf{x} \cdot A\mathbf{x}$. Esse toccano la circonferenza negli autovettori $\pm \mathbf{v}_1 = \pm(2, 1)/\sqrt5$ e $\pm \mathbf{v}_2 = \pm(1, -2)/\sqrt5$. (b) I valori di $Q$ lungo la circonferenza, tra gli autovalori 1 e 6.
:::

::: check chk:lag-applications
1. Trova il valore massimo di $xyz$ per $x, y, z \ge 0$ con $x + y + z = 6$.
2. Trova il valore massimo e il valore minimo di $2x^2 + 2xy + 2y^2$ sulla circonferenza unitaria, e i punti in cui sono raggiunti.
:::
