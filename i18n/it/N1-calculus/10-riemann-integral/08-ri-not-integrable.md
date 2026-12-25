---
title: Una funzione senza integrale
source: content/N1-calculus/10-riemann-integral/08-ri-not-integrable.md
source_hash: "f0347414"
translator: agent
reviewed_by: ""
---

Le funzioni monotone e le funzioni continue sono integrabili, e lo sono anche le funzioni costruite a partire da queste mediante le regole della @sec:ri-properties. Questa sezione mostra che non tutte le funzioni limitate sono integrabili, ed enuncia senza dimostrazione la condizione esatta, dimostrata nel volume dell'opera sulla misura e l'integrazione.

Ricorda la funzione di Dirichlet $D$ del Capitolo 5 (@prop:cont-dirichlet): $D(x) = 1$ quando $x$ è razionale e $D(x) = 0$ quando $x$ è irrazionale. È limitata e discontinua in ogni punto.

::: proposition prop:ri-dirichlet (La funzione di Dirichlet non è integrabile)
Su ogni intervallo $[a, b]$ con $a < b$, la funzione di Dirichlet ha $L(D, P) = 0$ e $U(D, P) = b - a$ per ogni partizione $P$. Quindi $L(D) = 0 < b - a = U(D)$ e $D$ non è integrabile su $[a, b]$.
:::

::: proof
Ogni pezzo $[x_{k-1}, x_k]$ di $P$ ha ampiezza positiva. Per il @thm:reals-rationals-dense contiene un numero razionale, quindi $M_k = 1$. Contiene anche un numero irrazionale: per densità esiste un razionale $r$ con $x_{k-1} < r < x_k - \tfrac{\sqrt2}{n}$ per $n$ abbastanza grande, e allora $r + \sqrt2/n$ è irrazionale e appartiene al pezzo. Quindi $m_k = 0$. Quindi $L(D, P) = 0$ e $U(D, P) = \sum \Delta x_k = b - a$ per ogni $P$, e l'estremo superiore e l'estremo inferiore su tutte le $P$ sono gli stessi numeri.
:::

::: lean prop:ri-dirichlet
:::

La @fig:ri-dirichlet-not-integrable mostra la situazione. Nessun raffinamento aiuta, poiché ogni pezzo, per quanto corto, contiene punti di entrambi i tipi. Le somme di Riemann mostrano la stessa cosa: con punti scelti razionali la somma è $b - a$, con punti irrazionali è 0, e per ogni partizione si possono scegliere punti di entrambi i tipi.

::: figure fig:ri-dirichlet-not-integrable {fig=n1-dirichlet-not-integrable width=1}
(a) La funzione di Dirichlet su $[0, 1]$, disegnata come due linee tratteggiate: il valore 1 nei punti razionali e 0 nei punti irrazionali. (b) Per ogni partizione, qui una con cinque pezzi, ogni pezzo contiene punti di entrambi i tipi. I rettangoli superiori riempiono il quadrato di lato 1, mentre quelli inferiori sono piatti, quindi $U(f, P) = 1$ e $L(f, P) = 0$.
:::

Un secondo tipo di funzione senza integrale è quella non limitata. Sia $f(x) = 1/x$ per $0 < x \le 1$ e $f(0) = 0$. Non ha somme superiori, poiché $f$ non è limitata sul primo pezzo di ogni partizione, quindi non è integrabile secondo Riemann su $[0, 1]$. Lo mostrano anche le somme di Riemann: sul primo pezzo $[0, x_1]$ il punto scelto $t_1 = x_1/K$ dà il termine $f(t_1) x_1 = K$, grande quanto si vuole. Eppure la funzione $1/\sqrt x$, anch'essa non limitata vicino a 0, racchiude una regione di area finita, come mostra il Capitolo 12. Il Capitolo 12 tratta queste funzioni con gli integrali impropri, come limiti di integrali su $[c, 1]$ per $c \to 0^+$.

## Criterio di Lebesgue

La funzione di Dirichlet non è integrabile perché è discontinua ovunque. Una funzione monotona può avere infinite discontinuità ed è integrabile. La funzione di Thomae del Capitolo 5 è discontinua in ogni punto razionale ed è integrabile (@exr:ri-thomae). La domanda è quindi quanto può essere grande l'insieme delle discontinuità. La risposta richiede una nozione nuova.

Un insieme $A \subseteq \mathbb{R}$ ha misura zero quando, per ogni $\varepsilon > 0$, esiste un'infinità numerabile di intervalli aperti che coprono $A$ e le cui lunghezze hanno somma minore di $\varepsilon$. Un singolo punto ha misura zero, così come un insieme finito. Un insieme numerabile $\{a_1, a_2, a_3, \dots\}$ ha misura zero: copri $a_n$ con un intervallo di lunghezza $\varepsilon/2^{n+1}$ e la somma delle lunghezze è al massimo $\varepsilon/2$. Gli insiemi numerabili sono quelli di F1, Capitolo 10. Quindi i numeri razionali hanno misura zero, benché siano densi. Un intervallo $[a, b]$ con $a < b$ non ha misura zero; la dimostrazione di questo fatto richiede strumenti più potenti, che il volume sulla misura e l'integrazione fornisce.

::: remark rem:ri-lebesgue (Criterio di Lebesgue)
Henri Lebesgue dimostrò nel 1902 che una funzione limitata $f$ su $[a, b]$ è integrabile secondo Riemann se e solo se l'insieme dei punti in cui $f$ è discontinua ha misura zero. La dimostrazione appartiene al volume sulla misura e l'integrazione, che è il suo posto naturale; l'@exr:ri-lebesgue-criterion ne traccia i passi. Il criterio spiega subito gli esempi di questo capitolo. Una funzione continua non ha discontinuità. Una funzione monotona ne ha al massimo un'infinità numerabile (@prop:monotone-discontinuities-countable). La funzione di Thomae è discontinua esattamente nei punti razionali, un insieme numerabile. La funzione di Dirichlet è discontinua in tutti i punti di $[a, b]$, un insieme che non ha misura zero.
:::

L'integrale di Riemann ha una seconda debolezza, che condusse Lebesgue a un nuovo integrale. Siano $q_1, q_2, q_3, \dots$ i numeri razionali in $[0, 1]$ e sia $f_n$ la funzione che vale 1 in $q_1, \dots, q_n$ e 0 altrove. Ciascuna $f_n$ differisce da 0 solo in un numero finito di punti, quindi è integrabile con $\int_0^1 f_n = 0$ (@exr:ri-change-one-point). Per ogni $x$ i valori $f_n(x)$ crescono e tendono a $D(x)$. Quindi un limite di funzioni integrabili, ciascuna con integrale 0, crescente e limitata da 1, non ha integrale di Riemann. Il Capitolo 14 mostra che i limiti uniformi di funzioni integrabili sono integrabili, e l'integrale di Lebesgue elimina il problema per limiti come questo.

::: check chk:ri-not-integrable
1. Sia $f(x) = x$ per $x$ razionale e $f(x) = 0$ per $x$ irrazionale, su $[0, 1]$. Calcola $U(f, P_n)$ e $L(f, P_n)$ per $n$ pezzi uguali. La funzione $f$ è integrabile?
2. Dimostra che l'insieme $\{1, \tfrac12, \tfrac13, \dots\}$ ha misura zero costruendo una copertura.
3. Usa il @rem:ri-lebesgue per stabilire se la funzione che vale 1 su $\{1, \tfrac12, \tfrac13, \dots\}$ e 0 altrove su $[0, 1]$ è integrabile.
:::
