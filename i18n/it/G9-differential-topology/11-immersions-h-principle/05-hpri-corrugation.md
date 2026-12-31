---
title: Corrugazione
source: content/G9-differential-topology/11-immersions-h-principle/05-hpri-corrugation.md
source_hash: "0a724d67"
translator: agent
reviewed_by: ""
---

Un laccio ha la media giusta. Come facciamo a costruire un'applicazione la cui derivata percorre il laccio? Aggiungiamo un'onda piccola all'applicazione e la facciamo oscillare in fretta.

## Una funzione con due pendenze

::: example ex:hpri-zigzag (Pendenze $1$ e $-1$ vicino a una data funzione)
Sia $f \colon [0, 1] \to \mathbb{R}$ una funzione di classe $C^1$ con $|f'| < 1$. Cerchiamo una funzione lineare a tratti $f_N$ vicina a $f$ la cui pendenza sia sempre $1$ o $-1$. Per il teorema del valore medio, su ogni intervallo $[i/N, (i + 1)/N]$ la funzione $f$ cresce di $\sigma/N$ con $|\sigma| < 1$. $f_N$ parta da $f(i/N)$. Sale con pendenza $1$ nella prima parte dell'intervallo, di lunghezza $(1 + \sigma)/2N$, e scende nel resto, di lunghezza $(1 - \sigma)/2N$. In totale cresce di $\sigma/N$, quindi $f_N(i/N) = f(i/N)$ per ogni $i$.

Ogni $x$ ha un punto $i/N$ a distanza al più $1/2N$. Tutte e due le funzioni variano al più di questa distanza tra $x$ e $i/N$. Quindi $|f_N - f| \leq 1/N$. La funzione $f_N$ è vicina a $f$ quanto vogliamo, ma la sua derivata non è affatto vicina a $f'$. La *media* della sua derivata su un intervallo breve è vicina a $f'$.

Qui la derivata salta tra $1$ e $-1$. L'insieme $\{1, -1\}$ non è connesso, quindi una funzione liscia non può farlo. In $\mathbb{R}^2$ la circonferenza unitaria è connessa e le onde lisce sono possibili.
:::

## La formula

Per l'uso nella sezione successiva ammettiamo parametri. Sia $U \subseteq \mathbb{R}^d \times \mathbb{R}^m$ aperto, con punti $q = (p, x)$, e sia $f \colon U \to \mathbb{R}^n$ liscia. Scrivi $\partial_i$ per la derivata nella direzione $x_i$. Fissa una direzione $j \in \{1, \dots, m\}$. Per ogni $q \in U$ sia $\gamma_q$ un laccio in $\mathbb{R}^n$ che dipende in modo liscio da $(q, s)$ e ha media
$$ \overline{\gamma_q} = \partial_j f(q) . $$ {#eq:hpri-mean}
Sia $\chi \colon U \to [0, 1]$ liscia. Per un numero naturale $N$ poni
$$ f_N(q) = f(q) + \frac{\chi(q)}{N} \, \Gamma(q, N x_j) , \qquad \Gamma(q, u) = \int_0^u \bigl( \gamma_q(s) - \partial_j f(q) \bigr) \, ds . $$ {#eq:hpri-corrugation}
Questa è la formula di Theillière [@theilliere2022]. Diciamo che $f_N$ si ottiene da $f$ per *corrugazione* nella direzione $j$.

::: proposition prop:hpri-corrugation (Corrugazione) {lean="none: Mathlib has the derivatives and the integrals that the proof uses, but no corrugation; the Lean project on the sphere eversion has it outside of Mathlib"}
Sia $K \subset U$ compatto. Poni $c_0 = \max |\chi(q) \Gamma(q, u)|$ e $c_i = \max |\partial_i (\chi \Gamma)(q, u)|$ per $1 \leq i \leq m$, dove i massimi sono presi su $q \in K$ e $u \in [0, 1]$. Allora per ogni $q \in K$ e ogni $N \geq 1$

1. $|f_N(q) - f(q)| \leq c_0 / N$;
2. $|\partial_i f_N(q) - \partial_i f(q)| \leq c_i / N$ per ogni $i \neq j$;
3. $\bigl| \partial_j f_N(q) - \bigl( (1 - \chi(q)) \, \partial_j f(q) + \chi(q) \, \gamma_q(N x_j) \bigr) \bigr| \leq c_j / N$.
:::

::: proof
La funzione integranda nell'@eq:hpri-corrugation ha periodo $1$ in $s$ e media $0$ per l'@eq:hpri-mean. Quindi $\Gamma(q, u + 1) = \Gamma(q, u)$ per ogni $q \in U$, e lo stesso vale per le derivate $\partial_i \Gamma$. Quindi i massimi su $[0, 1]$ sono limitazioni per ogni $u \in \mathbb{R}$. Questo dà la prima affermazione. La derivata di $\frac{1}{N} (\chi\Gamma)(q, N x_j)$ in una direzione $i \neq j$ è $\frac{1}{N} \partial_i(\chi\Gamma)(q, N x_j)$. Questo dà la seconda. Nella direzione $j$ la regola della catena produce un termine in più, in cui il fattore $N$ si cancella:
$$ \partial_j f_N = \partial_j f + \frac{1}{N} \partial_j(\chi\Gamma)(q, N x_j) + \chi(q) \bigl( \gamma_q(N x_j) - \partial_j f(q) \bigr) . $$
Questa è la terza affermazione.
:::

Quindi dove $\chi = 1$, la derivata nella direzione $j$ percorre il laccio $\gamma_q$, a meno di un errore dell'ordine di $1/N$. Le altre derivate e l'applicazione stessa cambiano quanto vogliamo poco. Dove $\chi = 0$, non cambia niente. Dove $\chi$ è compreso tra $0$ e $1$, la derivata è vicina a un punto del segmento tra $\partial_jf(q)$ e un punto del laccio. Questo punto può trovarsi fuori dall'insieme $\Omega$ delle derivate ammesse. Affrontiamo questo problema nella sezione successiva.

Al posto di $f_N$, la forma più antica del metodo prende il valore di $f$ in $x_j = 0$ più $\int_0^{x_j} \gamma_{(\dots, s, \dots)}(Ns) \, ds$. Allora gli errori non si cancellano su un periodo e si sommano. Nell'@eq:hpri-corrugation la funzione limitata $\Gamma$ è divisa per $N$ e non serve nessun integrale su un intervallo lungo.

## Una curva lunga in un tubo sottile

::: example ex:hpri-long-curve (Lunga tre volte)
Sia $c \colon S^1 \to \mathbb{R}^2$ una curva chiusa regolare con il versore tangente $T(s)$ e il versore normale $n(s)$, e sia $\ell > |c'(s)|$ per ogni $s$. Cerchiamo una curva vicina a $c$ con velocità costante $\ell$. La derivata deve restare sulla circonferenza di raggio $\ell$. Usiamo i lacci
$$ \gamma_s(u) = \ell \Bigl( \cos\bigl( \alpha(s) \cos 2\pi u \bigr) T(s) + \sin\bigl( \alpha(s) \cos 2\pi u \bigr) n(s) \Bigr) , $$ {#eq:hpri-bessel-loop}
che oscillano avanti e indietro su un arco della circonferenza. La componente della media lungo $n$ è $0$, poiché lo spostamento di $u$ di $1/2$ cambia il segno del seno. Quindi $\overline{\gamma_s} = \ell J(\alpha(s)) \, T(s)$ con
$$ J(\alpha) = \int_0^1 \cos(\alpha \cos 2\pi u) \, du . $$
Questa è la funzione di Bessel $J_0$. Vale $J(0) = 1$ e $J'(\alpha) < 0$ per $0 < \alpha < \pi$, poiché $y \sin(\alpha y) > 0$ per $0 < |y| \leq 1$. Il primo zero di $J$ è $\alpha \approx 2.4048$. Quindi esiste una funzione liscia $\alpha(s)$ con $J(\alpha(s)) = |c'(s)|/\ell$, e l'@eq:hpri-mean è soddisfatta.

Per la circonferenza unitaria $c(s) = e^{2\pi i s}$ prendiamo $\ell = 6\pi$. Allora $J(\alpha) = 1/3$ e $\alpha \approx 1.8114$. La curva corrugata $c_N$ ha lunghezza quasi $6\pi \approx 18.850$, tre volte la lunghezza della circonferenza. Un programma calcola la lunghezza e la distanza massima dalla circonferenza:

| $N$ | lunghezza di $c_N$ | distanza massima $\lvert c_N - c \rvert$ |
| --- | --- | --- |
| $10$ | 18.870 | 0.370 |
| $30$ | 18.852 | 0.123 |
| $100$ | 18.850 | 0.037 |

La distanza è circa $3.7/N$. Per la @prop:hpri-corrugation l'errore sulla lunghezza è al più dell'ordine di $1/N$, e qui è ancora minore. La @fig:hpri-corrugation mostra le curve.
:::

::: figure fig:hpri-corrugation {fig=g9-hpri-corrugation width=1.0}
Tre curve di lunghezza quasi uguale vicino alla circonferenza unitaria, tratteggiata. (a) $N = 10$. (b) $N = 30$. (c) $N = 100$. Le onde diventano più piccole, ma le loro pendenze no.
:::

Le curve $c_N$ convergono alla circonferenza, ma le loro lunghezze non convergono alla lunghezza della circonferenza. Quindi la lunghezza di una curva non dipende in modo continuo dalla curva, se misuriamo la distanza tra i punti. Dipende dalla derivata.

::: pitfall pit:hpri-c0 (Vicino in distanza non è vicino in derivata)
Nella @prop:hpri-corrugation le applicazioni $f_N$ convergono uniformemente a $f$. La derivata nella direzione $j$ non converge, a meno che i lacci non siano costanti. Un enunciato come «$f_N$ è vicino a $f$» deve specificare in quale topologia. In questo capitolo significa la distanza tra i valori.
:::

::: check chk:hpri-corrugation
1. Sia $f = 0$ su $\mathbb{R}$, $\chi = 1$ e $\gamma(s) = \cos 2\pi s$. Calcola $f_N$ e $c_0$.
2. Sia $n = 1$ e supponi che tutti i lacci $\gamma_q$ prendano valori in $(0, \infty)$. Che cosa dice l'@eq:hpri-mean su $f$?
3. La funzione $f_N$ dell'@ex:hpri-zigzag viene da lacci discontinui. Quali lacci, e qual è $\Gamma(q, u)$ per $0 \leq u \leq 1$?
:::
