---
title: Convergenza puntuale
source: content/G1-topology/12-function-spaces/01-fsp-pointwise.md
source_hash: "e77a7bbc"
translator: agent
reviewed_by: ""
---

Sia $X$ un insieme e $Y$ uno spazio topologico. L'insieme $Y^X$ di tutte le applicazioni $X \to Y$ è il prodotto di copie di $Y$, una per ogni punto di $X$, e la proiezione sul fattore in $x$ è l'applicazione $f \mapsto f(x)$. Quindi $Y^X$ ha la topologia prodotto della @def:spq-product.

::: definition def:fsp-pointwise (Topologia della convergenza puntuale)
La **topologia della convergenza puntuale** su $Y^X$ è la topologia prodotto. Gli aperti della sua sottobase sono gli insiemi $\{ f : f(x) \in U \}$ con $x \in X$ e $U$ aperto in $Y$. Quando $X$ e $Y$ sono spazi, l'insieme $C(X, Y)$ delle applicazioni continue ha la topologia di sottospazio.
:::

::: lean def:fsp-pointwise
:::

Un intorno della base di $f$ fissa un numero finito di punti $x_1, \dots, x_k$ e insiemi aperti $U_i \ni f(x_i)$, e contiene le applicazioni $g$ con $g(x_i) \in U_i$ per ogni $i$. Il grafico di $g$ deve passare per $k$ finestre, e altrove è libero (@fig:fsp-pointwise).

::: figure fig:fsp-pointwise {fig=g1-fsp-pointwise width=0.7}
Un intorno della base di $f$ nella topologia della convergenza puntuale su $\mathbb{R}^{[0, 1]}$. Fissa tre punti $x_1, x_2, x_3$ e un intervallo aperto attorno a ogni valore $f(x_i)$. L'applicazione $g$ passa per le tre finestre, quindi appartiene all'intorno, anche se tra una finestra e l'altra è lontana da $f$.
:::

Il nome viene dalla prossima proposizione, che è il @lem:tych-projection con le reti al posto dei filtri.

::: proposition prop:fsp-pointwise-product (Convergenza nel prodotto)
Una rete $(f_i)$ in $Y^X$ converge a $f$ nella topologia della convergenza puntuale se e solo se $f_i(x) \to f(x)$ in $Y$ per ogni $x \in X$.
:::

::: lean prop:fsp-pointwise-product
:::

L'@exr:fsp-pointwise-product chiede la dimostrazione. I limiti puntuali di applicazioni continue possono non essere continui, quindi in generale $C(X, Y)$ non è un sottoinsieme chiuso di $Y^X$. Le applicazioni $f_n(x) = x^n$ su $[0, 1]$ sono un esempio che conosci già (@ex:nsp-two-failures). Convergono puntualmente all'applicazione che vale $0$ su $[0, 1)$ e $1$ in $1$ (@fig:fsp-power).

::: figure fig:fsp-power {fig=g1-fsp-power width=0.55}
Le applicazioni $x^n$ su $[0, 1]$ per $n = 1, 2, 4, 8, 16$. In ogni punto $x < 1$ i valori tendono a $0$, e in $x = 1$ sono tutti uguali a $1$. Il limite puntuale ha un salto in $1$. Nessun grafico della successione resta entro $1/4$ dal limite su tutto l'intervallo.
:::

Lo spazio $\mathbb{R}^{[0, 1]}$ non è primo numerabile quando ha questa topologia, e le successioni non bastano a trovare i suoi insiemi chiusi. Baire dimostrò nella sua tesi che un limite puntuale di una successione di funzioni continue su $[0, 1]$ è continuo nei punti di un insieme denso [@baire1899]. La funzione che vale $1$ su $\mathbb{Q}$ e $0$ altrove non è continua in nessun punto, quindi nessuna successione in $C([0, 1], \mathbb{R})$ converge puntualmente a questa funzione. Eppure la funzione appartiene alla chiusura di $C([0, 1], \mathbb{R})$, poiché questa chiusura è tutto $\mathbb{R}^{[0, 1]}$ (@exr:fsp-closure-dense). C'è una rete di funzioni continue che converge alla funzione, per il @thm:fil-closure-nets. Quindi negli spazi di funzioni servono le reti del Capitolo 8.

::: check chk:fsp-pointwise
1. In $\mathbb{R}^{\mathbb{R}}$ con la topologia della convergenza puntuale, la successione $f_n(x) = x/n$ converge? A che cosa?
2. La successione $f_n = n \cdot \mathbf{1}_{\{ 1/n \}}$, che vale $n$ in $1/n$ e $0$ altrove, converge puntualmente su $[0, 1]$?
3. L'insieme $\{ f \in \mathbb{R}^{[0, 1]} : f(0) \le f(1) \}$ è chiuso nella topologia della convergenza puntuale?
:::
