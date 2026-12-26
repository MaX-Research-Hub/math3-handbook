---
title: Distanze sulla retta e nel piano
source: content/N3-real-analysis/01-metric-spaces/01-ms-distances.md
source_hash: "8b8e427b"
translator: agent
reviewed_by: ""
---

Sulla retta reale la distanza tra due numeri $x$ e $y$ è $|x - y|$, la lunghezza dell'intervallo che li separa. In N1 si è usata questa distanza in ogni definizione di limite: $a_n \to L$ significa che $|a_n - L|$ diventa e resta piccolo (@def:sequence-limit). Tre proprietà di essa hanno fatto la maggior parte del lavoro. Per tutti i reali $x$, $y$ e $z$:

1. $|x - y| \ge 0$, e $|x - y| = 0$ solo per $x = y$;
2. $|x - y| = |y - x|$;
3. $|x - z| \le |x - y| + |y - z|$.

Le prime due seguono dalle proprietà del valore assoluto (@prop:reals-abs-rules). La terza è la disuguaglianza triangolare di N1 (@thm:reals-triangle) applicata ai due numeri $x - y$ e $y - z$, la cui somma è $x - z$. A parole, la terza proprietà dice che una deviazione per un terzo punto $y$ non è mai più breve della via diretta da $x$ a $z$ (@fig:ms-triangle).

::: figure fig:ms-triangle {fig=n3-ms-triangle width=0.9}
La disuguaglianza triangolare $d(x, z) \le d(x, y) + d(y, z)$ vista come una deviazione. (a) La via da $x$ a $z$ passando per $y$ è più lunga della via diretta. (b) Quando $y$ appartiene al segmento da $x$ a $z$, la deviazione non costa nulla e i due lati sono uguali.
:::

## Tre distanze nel piano

Un punto del piano è una coppia $x = (x_1, x_2)$ di numeri reali. Ciascuna distanza qui sotto tra due punti $x$ e $y$ combina le due differenze $|x_1 - y_1|$ e $|x_2 - y_2|$ delle coordinate.

La [distanza euclidea]{.idx} è la lunghezza del segmento da $x$ a $y$, per il teorema di Pitagora:
$$ d_2(x, y) = \sqrt{(x_1 - y_1)^2 + (x_2 - y_2)^2} . $$
La [distanza del taxi]{.idx} è la lunghezza di un cammino minimo da $x$ a $y$ che si muove solo parallelamente agli assi, come un'automobile in una città a isolati quadrati:
$$ d_1(x, y) = |x_1 - y_1| + |x_2 - y_2| . $$
La [distanza del massimo]{.idx} è la maggiore delle due differenze:
$$ d_\infty(x, y) = \max \big( |x_1 - y_1|, |x_2 - y_2| \big) . $$
Un re sugli scacchi ha bisogno di $d_\infty(x, y)$ mosse per andare dalla casella $x$ alla casella $y$, poiché una mossa cambia ciascuna coordinata al più di 1.

::: example ex:ms-three-distances (Tre distanze tra due punti)
Sia $x = (1, 2)$ e $y = (4, 6)$. Le differenze delle coordinate sono $3$ e $4$. Quindi $d_2(x, y) = \sqrt{9 + 16} = 5$, $d_1(x, y) = 3 + 4 = 7$ e $d_\infty(x, y) = \max(3, 4) = 4$.
:::

Nell'esempio $d_\infty \le d_2 \le d_1$, e ciò vale per tutte le coppie di punti. Scriviamo $a = |x_1 - y_1|$ e $b = |x_2 - y_2|$. Allora $\max(a, b)^2 \le a^2 + b^2 \le (a + b)^2$, e le radici quadrate conservano l'ordine dei numeri non negativi. Inoltre $a + b \le 2 \max(a, b)$. Quindi
$$ d_\infty(x, y) \le d_2(x, y) \le d_1(x, y) \le 2\, d_\infty(x, y) . $$ {#eq:ms-plane-comparison}
Queste disuguaglianze spiegano la @fig:ms-opening. L'insieme dei punti a distanza $d_1$ al più 1 dall'origine è contenuto nel disco, e il disco è contenuto nel quadrato dei punti a distanza $d_\infty$ al più 1.

La distanza del taxi ha molti cammini minimi tra due punti, come mostra la @fig:ms-taxicab-paths, mentre la distanza euclidea ne ha uno, il segmento.

::: figure fig:ms-taxicab-paths {fig=n3-ms-taxicab-paths width=0.6}
Quattro dei percorsi più brevi lungo le strade da $p = (0, 0)$ a $q = (4, 3)$. Ognuno percorre 4 isolati verso destra e 3 isolati verso l'alto, in qualche ordine, quindi ha lunghezza $7 = d_1(p, q)$. Esistono $\binom{7}{3} = 35$ percorsi di questo tipo. Il segmento tratteggiato ha lunghezza $5 = d_2(p, q)$, ma attraversa gli isolati.
:::

## La disuguaglianza triangolare nel piano

Ciascuna delle tre distanze soddisfa le tre proprietà della distanza sulla retta. Le prime due proprietà sono chiare dalle formule per tutte e tre. Per la disuguaglianza triangolare, $d_1$ e $d_\infty$ seguono dalla retta. Prendiamo tre punti $x$, $y$ e $z$ del piano, e applichiamo la disuguaglianza triangolare della retta a ciascuna coordinata:
$$ |x_i - z_i| \le |x_i - y_i| + |y_i - z_i| \qquad (i = 1, 2) . $$
Sommando le due disuguaglianze si ottiene $d_1(x, z) \le d_1(x, y) + d_1(y, z)$. Per $d_\infty$, ciascun secondo membro è al più $d_\infty(x, y) + d_\infty(y, z)$, quindi il maggiore dei due primi membri è anch'esso al più questa somma.

Per $d_2$ le coordinate si mescolano sotto la radice quadrata, e serve una disuguaglianza in più. La enunciamo per elenchi di lunghezza $n$ qualsiasi, poiché la @sec:ms-function-spaces ne ha bisogno in quella forma.

::: lemma lem:ms-cauchy-schwarz-sums (Disuguaglianza di Cauchy-Schwarz per somme)
Per numeri reali $a_1, \dots, a_n$ e $b_1, \dots, b_n$,
$$ \Big| \sum_{k=1}^n a_k b_k \Big| \le \Big( \sum_{k=1}^n a_k^2 \Big)^{1/2} \Big( \sum_{k=1}^n b_k^2 \Big)^{1/2} . $$
:::

::: proof
Poniamo $A = \sum a_k^2$, $B = \sum b_k^2$ e $C = \sum a_k b_k$. Se $A = 0$, allora ogni $a_k$ è 0 ed entrambi i membri sono 0. Sia $A > 0$. Per ogni reale $t$ la somma dei quadrati
$$ q(t) = \sum_{k=1}^n (t a_k + b_k)^2 = A t^2 + 2 C t + B $$
è almeno 0. Prendiamo $t = -C/A$, dove la quadratica $q$ raggiunge il suo valore minimo. Allora $q(-C/A) = B - C^2/A \ge 0$, quindi $C^2 \le AB$. Prendendo le radici quadrate si ottiene $|C| \le \sqrt{A}\sqrt{B}$.
:::

::: lean lem:ms-cauchy-schwarz-sums
:::

::: proposition prop:ms-euclidean-triangle (Disuguaglianza triangolare per la distanza euclidea)
Per tutti i punti $x$, $y$ e $z$ di $\mathbb{R}^n$, con $d_2(x, y) = \big( \sum_{k=1}^n (x_k - y_k)^2 \big)^{1/2}$,
$$ d_2(x, z) \le d_2(x, y) + d_2(y, z) . $$
:::

::: proof
Poniamo $a_k = x_k - y_k$ e $b_k = y_k - z_k$, così che $a_k + b_k = x_k - z_k$. Per il @lem:ms-cauchy-schwarz-sums,
$$ \sum (a_k + b_k)^2 = \sum a_k^2 + 2 \sum a_k b_k + \sum b_k^2 \le \sum a_k^2 + 2 \Big(\sum a_k^2\Big)^{1/2} \Big(\sum b_k^2\Big)^{1/2} + \sum b_k^2 . $$
Il secondo membro è il quadrato di $(\sum a_k^2)^{1/2} + (\sum b_k^2)^{1/2}$. Quindi $d_2(x, z)^2 \le \big(d_2(x, y) + d_2(y, z)\big)^2$, e la radice quadrata di entrambi i membri dà la tesi.
:::

::: lean prop:ms-euclidean-triangle
:::

Le stesse formule definiscono $d_1$, $d_2$ e $d_\infty$ su $\mathbb{R}^n$ per ogni $n$, con somme e massimi su $n$ coordinate. Le dimostrazioni qui sopra valgono per ogni $n$ senza modifiche. Al posto dell'@eq:ms-plane-comparison si ottiene $d_\infty \le d_2 \le d_1 \le n\, d_\infty$, poiché una somma di $n$ termini è al più $n$ volte il maggiore.

## Le tre proprietà

Tutte le distanze viste fin qui rispettano le stesse tre proprietà. Le dimostrazioni di N1 sull'unicità del limite, o sul fatto che una successione convergente è limitata, non hanno usato nient'altro della retta. Quindi la sezione seguente prende le tre proprietà come definizione di distanza su un insieme qualsiasi.

::: check chk:ms-distances
1. Calcola $d_1$, $d_2$ e $d_\infty$ per i punti $(-1, 3)$ e $(2, -1)$ del piano.
2. Trova tutti i punti $x$ del piano con $d_1(x, 0) = d_\infty(x, 0)$.
3. Verifica l'@eq:ms-plane-comparison per i punti $(0, 0)$ e $(1, 1)$, e stabilisci quando $d_1(x, y) = 2\, d_\infty(x, y)$.
:::

## Norme su $\mathbb{R}^n$ {#sec:ms-norms-link link=N2}

In N2 le tre distanze si incontrano nella forma di norme. La [[norm|norma]] di un vettore ne misura la lunghezza, e la distanza tra due punti è la norma della loro differenza. La [[euclidean-norm|norma euclidea]] dà $d_2$, la [[one-norm|norma 1]] dà $d_1$, e la [[max-norm|norma del massimo]] dà $d_\infty$. In N2 queste sono [[equivalent-norms|norme equivalenti]]: ciascuna è al più un multiplo costante dell'altra, come nell'@eq:ms-plane-comparison. Il Capitolo 7 studia le norme su spazi di dimensione qualsiasi, e mostra che negli spazi di funzioni due norme non sono sempre equivalenti.
