---
title: Partizioni e tableaux in D1 e D2
source: content/A8-representations-of-finite-groups/09-young-tableaux/08-ytab-link-d2.md
source_hash: "5957584f"
translator: agent
reviewed_by: ""
---

## Partizioni e tableaux in D1 e D2 {#sec:ytab-d2-link link=D2}

Questa sezione collega il capitolo a D2, e il resto del libro non dipende da essa.

I caratteri irriducibili di $S_n$ sono indicizzati dalle partizioni di $n$. D1, nella Sezione 7.5, conta queste partizioni con il prodotto di Eulero $\sum_n p(n)x^n = \prod_{k \ge 1}(1 - x^k)^{-1}$. Quindi $S_n$ ha $p(n)$ caratteri irriducibili, e $p(4) = 5$, $p(5) = 7$, $p(6) = 11$ danno le dimensioni delle tabelle del Capitolo 8.

I riempimenti della @def:ytab-kostka sono i tableaux semistandard della @def:lgv-semistandard-tableau con contenuto $\mu$. D2 conta tutti i tableaux semistandard di forma $\lambda$ con elementi al più $m$ tramite il determinante del @thm:lgv-tableau-count. Ordinandoli per contenuto si affina questo conteggio, e i contenuti che sono partizioni danno i numeri di Kostka. Per $\lambda = (2, 1)$ e $m = 2$, i due tableaux di D2 hanno contenuti $(2, 1)$ e $(1, 2)$, e $K_{(2, 1)(2, 1)} = 1$.

La corrispondenza di Robinson-Schensted trasforma la @prop:ytab-sum-squares in una biiezione [@sagan2001, Capitolo 3]. Leggiamo una permutazione $\sigma$ come la parola $\sigma(1)\sigma(2)\cdots\sigma(n)$ e inseriamo le sue lettere una alla volta in un tableau $P$. Per inserire $x$ in una riga, mettiamo $x$ al posto del più piccolo elemento maggiore di $x$, e inseriamo quell'elemento nella riga successiva. Se nessun elemento è maggiore, mettiamo $x$ in fondo alla riga. Un secondo tableau $Q$ registra in quale casella termina ogni passo. Allora $\sigma \mapsto (P, Q)$ è una biiezione da $S_n$ alle coppie di tableaux standard della stessa forma. Schensted dimostrò che la prima riga di $P$ è lunga quanto la più lunga successione crescente di $\sigma$. Knuth estese l'applicazione alle matrici di interi non negativi e alle coppie di tableaux semistandard [@sagan2001, Capitolo 4]. Per la regola di Young, $\langle \xi^\mu, \xi^\nu \rangle = \sum_\lambda K_{\lambda\mu}K_{\lambda\nu}$, e per la @prop:symr-gram è il numero di matrici con somme di riga $\mu$ e somme di colonna $\nu$. L'applicazione di Knuth dimostra questa uguaglianza tramite una biiezione.

Per la @prop:ytab-sum-squares, i numeri $(f^\lambda)^2/n!$ per $\lambda \vdash n$ sono le probabilità di una misura sulle partizioni di $n$, la **misura di Plancherel**. È la legge della forma di $P$ per una permutazione casuale $\sigma$ scelta uniformemente. Vershik e Kerov [@vershik1977], e contemporaneamente Logan e Shepp [@logan1977], determinarono la forma di un grande diagramma casuale. Disegniamo il diagramma con caselle di lato $\sqrt{2}$ e ruotiamolo di $45$ gradi in modo che l'angolo esterno della casella $(1, 1)$ sia nell'origine e il diagramma stia sopra le semirette $v = |u|$. Riduciamolo di un fattore $\sqrt{n}$. Allora il bordo superiore tende alla curva
$$ \Omega(u) = \frac{2}{\pi}\Big(u\arcsin\frac{u}{2} + \sqrt{4 - u^2}\Big) \quad (|u| \le 2), \qquad \Omega(u) = |u| \quad (|u| > 2) . $$
La @fig:ytab-limit-shape confronta un diagramma casuale di dimensione $1000$ con questa curva. La prima riga ha lunghezza vicina a $2\sqrt{n}$, e tanto è lunga la più lunga successione crescente di una permutazione casuale.

::: figure fig:ytab-limit-shape {fig=a8-ytab-limit-shape width=0.95}
La forma di $P$ per una permutazione casuale di $1000$ numeri, ruotata e ridotta come nel testo, a confronto con la curva limite $\Omega$ di Vershik, Kerov, Logan e Shepp. Il bordo del diagramma resta vicino alla curva.
:::
