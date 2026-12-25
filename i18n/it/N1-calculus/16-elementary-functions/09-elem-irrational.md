---
title: Stime di $e$ e $\pi$, e perché sono irrazionali
source: content/N1-calculus/16-elementary-functions/09-elem-irrational.md
source_hash: "da4e4161"
translator: agent
reviewed_by: ""
---

Ora abbiamo definizioni esatte di $e$ e $\pi$. Questa sezione dà stime che chiudono ciascuno dei due in un intervallo breve, e poi dimostra che nessuno dei due è un quoziente di interi.

## Stime di $e$

Per la @prop:elem-exp-one, $e = \sum_{k \ge 0} 1/k!$. La coda dopo il termine $1/n!$ è minore di una serie geometrica:
$$ 0 < \sum_{k=n+1}^\infty \frac{1}{k!} = \frac{1}{(n+1)!} \Bigl(1 + \frac{1}{n+2} + \frac{1}{(n+2)(n+3)} + \cdots\Bigr) < \frac{1}{(n+1)!} \sum_{j=0}^\infty \frac{1}{(n+1)^j} = \frac{1}{n! \, n} . $$ {#eq:elem-e-tail}
Quindi $s_n < e < s_n + 1/(n!\,n)$ con $s_n = \sum_{k=0}^n 1/k!$. Per $n = 6$ si ottiene $2.7180556 < e < 2.7182870$, ed $e = 2.7182818$. La stima è buona: per $n = 2$ è $0.25$, mentre la coda vera è $0.218$.

::: proposition prop:e-irrational (e è irrazionale)
Il numero $e$ è irrazionale.
:::

::: proof
Supponiamo che $e = p/q$ con $p$ e $q$ interi positivi. Moltiplichiamo l'@eq:elem-e-tail, con $n = q$, per $q!$:
$$ 0 < q!\,e - q!\,s_q < \frac{1}{q} \le 1 . $$
Qui $q!\,e = (q - 1)!\,p$ è un intero, e $q!\,s_q = \sum_{k=0}^q q!/k!$ è un intero, poiché $k!$ divide $q!$ per $k \le q$. Quindi la loro differenza è un intero strettamente compreso tra 0 e 1. Un intero così non esiste.
:::

::: lean prop:e-irrational
:::

La dimostrazione funziona perché la serie di $e$ converge così velocemente che $q!$ volte la coda è ancora minore di 1. La maggior parte delle serie converge troppo lentamente per questo ragionamento.

## Stime di $\pi$

Le stime di $\pi$ vengono da una disuguaglianza.

::: proposition prop:elem-sin-x-tan
Per $0 < x < \pi/2$, $\sin x < x < \tan x$.
:::

::: proof
Sia $g(x) = x - \sin x$ e $h(x) = \tan x - x$. Allora $g(0) = h(0) = 0$, $g'(x) = 1 - \cos x > 0$ e $h'(x) = \tan^2 x > 0$ su $(0, \pi/2)$, per l'@eq:elem-tan-derivative. Il coseno è strettamente decrescente su $[0, \pi]$, quindi lì $\cos x < 1$, e $\tan x > 0$. Per la @prop:derivative-sign-monotone, $g$ e $h$ sono strettamente crescenti su $[0, \pi/2)$, quindi sono positive su $(0, \pi/2)$.
:::

Poni $x = \pi/n$ con $n \ge 3$ e moltiplica per $n$:
$$ n \sin\frac\pi n < \pi < n \tan\frac\pi n . $$ {#eq:elem-pi-bounds}
La @fig:elem-pi-bounds ne dà il significato. L'$n$-agono regolare con i vertici sulla circonferenza goniometrica ha $2n$ mezzi lati di lunghezza $\sin(\pi/n)$, quindi il suo semiperimetro è $n \sin(\pi/n)$. L'$n$-agono regolare con i lati tangenti alla circonferenza ha semiperimetro $n \tan(\pi/n)$. La circonferenza ha semiperimetro $\pi$, e si trova tra i due; ma non possiamo usare la lunghezza di una curva prima di N2, e la proposizione sostituisce quel passo.

::: figure fig:elem-pi-bounds {fig=n1-pi-bounds width=1}
I poligoni regolari interni ed esterni alla circonferenza goniometrica, per (a) $n = 6$ e (b) $n = 12$. Il semiperimetro del poligono interno è $n \sin(\pi/n)$, il semiperimetro del poligono esterno è $n \tan(\pi/n)$, e $\pi$ è compreso tra i due.
:::

Per usare l'@eq:elem-pi-bounds abbiamo bisogno di $\sin(\pi/n)$ senza conoscere $\pi$. Partiamo da $n = 6$. Dall'@eq:elem-addition, $\sin 3x = 3 \sin x - 4 \sin^3 x$. Con $x = \pi/6$ e $\sin(\pi/2) = 1$, il numero $s = \sin(\pi/6)$ è una radice di $4s^3 - 3s + 1 = (2s - 1)^2 (s + 1)$, e $s > 0$, quindi $s = 1/2$. Allora $\cos(\pi/6) = \sqrt3/2$ e $\tan(\pi/6) = 1/\sqrt3$. Per passare da $n$ a $2n$, le formule di bisezione
$$ \cos\frac x2 = \sqrt{\frac{1 + \cos x}{2}} , \qquad \sin\frac x2 = \frac{\sin x}{2 \cos(x/2)} , $$ {#eq:elem-half-angle}
valide per $0 < x < \pi$, danno la riga successiva. Si ricavano da $\cos x = 2\cos^2(x/2) - 1$ e $\sin x = 2 \sin(x/2) \cos(x/2)$, le formule di addizione con $y = x$. Archimede fece questo calcolo a mano, con radici quadrate, fino a $n = 96$:

| $n$ | 6 | 12 | 24 | 48 | 96 |
| --- | --- | --- | --- | --- | --- |
| $n \sin(\pi/n)$ | 3.0000000 | 3.1058285 | 3.1326286 | 3.1393502 | 3.1410320 |
| $n \tan(\pi/n)$ | 3.4641016 | 3.2153903 | 3.1596599 | 3.1460862 | 3.1427146 |

Per $n = 96$ l'intervallo è $3.14103 < \pi < 3.14271$. Archimede lo espresse con semplici frazioni: $3\tfrac{10}{71} = 3.1408451 < \pi < 3\tfrac17 = 3.1428571$. Ogni volta che $n$ raddoppia l'intervallo si divide per circa 4, quindi questo metodo guadagna circa 0.6 cifre per passo. La formula di Machin nell'@alg:machin è molto più veloce.

## π è irrazionale

La dimostrazione che $\pi$ è irrazionale è più difficile di quella per $e$, perché nessuna serie per $\pi$ converge abbastanza velocemente. La dimostrazione seguente è di Niven [@niven1947]. Usa l'integrale di un polinomio per $\sin$, che è un numero positivo minore di 1 e anche un intero.

::: theorem thm:pi-irrational (π è irrazionale)
Il numero $\pi$ è irrazionale.
:::

::: proof
Supponiamo che $\pi = a/b$ con $a$ e $b$ interi positivi. Per ogni $n \ge 1$ poniamo
$$ f(x) = \frac{x^n (a - bx)^n}{n!} , \qquad F(x) = f(x) - f''(x) + f^{(4)}(x) - \cdots + (-1)^n f^{(2n)}(x) . $$
Dimostriamo quattro fatti.

1. *Le derivate di $f$ in 0 e in $\pi$ sono numeri interi.* Sviluppiamo: $f(x) = \frac{1}{n!} \sum_{k=n}^{2n} c_k x^k$ con $c_k$ interi. Quindi $f^{(k)}(0) = 0$ per $k < n$ e per $k > 2n$, e $f^{(k)}(0) = k!\,c_k / n!$ per $n \le k \le 2n$, un intero poiché $n!$ divide $k!$. Inoltre $a - b(\pi - x) = bx$, quindi $f(\pi - x) = (\pi - x)^n (bx)^n / n! = x^n (a - bx)^n / n! = f(x)$. Per la regola della catena $f^{(k)}(\pi - x) (-1)^k = f^{(k)}(x)$, e in $x = 0$ ciò dà $f^{(k)}(\pi) = (-1)^k f^{(k)}(0)$, un intero. Quindi $F(0)$ e $F(\pi)$ sono interi.
2. *$F'' + F = f$.* La somma $F'' + F$ è telescopica e dà $f + (-1)^n f^{(2n+2)}$, e $f^{(2n+2)} = 0$ poiché $f$ è un polinomio di grado $2n$.
3. *$\int_0^\pi f(x) \sin x \, dx = F(\pi) + F(0)$.* per il punto 2 e il @thm:sin-cos-derivatives, $(F' \sin - F \cos)' = F'' \sin + F' \cos - F' \cos + F \sin = f \sin$. Quindi per il @thm:ftc-second l'integrale è $\big[F'(x)\sin x - F(x)\cos x\big]_0^\pi = F(\pi) + F(0)$.
4. *$0 < \int_0^\pi f(x) \sin x \, dx < 1$ per $n$ grande.* Su $(0, \pi)$, $x > 0$ e $a - bx = b(\pi - x) > 0$, quindi la funzione integranda è continua e positiva, e l'integrale è positivo. Inoltre $x(a - bx) = b\,x(\pi - x) \le b\pi^2/4 = a\pi/4$, quindi $0 \le f(x)\sin x \le (a\pi/4)^n / n!$, e per il @thm:integral-properties l'integrale è al massimo $\pi (a\pi/4)^n / n!$. Questa quantità tende a 0 per $n \to \infty$, poiché $c^n/n! \to 0$ per ogni $c$, come nell'@ex:ser-ratio.

Scegliamo $n$ abbastanza grande perché la stima del punto 4 sia minore di 1. Per i punti 1 e 3 l'integrale è un intero, e per il punto 4 è strettamente compreso tra 0 e 1. Questa è una contraddizione.
:::

La @fig:elem-niven-integrand mostra la funzione integranda del punto 4, con $a = \pi$ e $b = 1$ (non esistono interi $a$ e $b$, ma la forma è la stessa). La vetta è in $\pi/2$, e ha altezza $(\pi^2/4)^n/n!$: 2.467, 3.044, 1.544 e 0.313 per $n = 1, 2, 4, 6$. Il fattoriale alla fine vince, come nella @prop:exp-dominates-polynomials.

::: figure fig:elem-niven-integrand {fig=n1-niven-integrand width=0.8}
La funzione integranda $f(x) \sin x$ della dimostrazione di Niven, disegnata con $a = \pi$ e $b = 1$, per $n = 1, 2, 4, 6$. È positivo su $(0, \pi)$ e simmetrico rispetto a $\pi/2$. La sua altezza cresce dapprima e poi decade a 0 come $(\pi^2/4)^n / n!$.
:::

La positività nel punto 4 usa questo fatto: una funzione continua che è almeno 0 su $[c, d]$ e positiva in un punto ha integrale positivo. La funzione è maggiore della metà del suo valore in quel punto su un intervallo breve, per continuità, e il @thm:integral-properties dà una stima dal basso dell'integrale con l'integrale su quell'intervallo.

::: check chk:elem-irrational
1. Quanti termini della serie di $e$ servono nell'@eq:elem-e-tail per un errore inferiore a $10^{-10}$?
2. Calcola $\cos(\pi/12)$ e $\sin(\pi/12)$ con l'@eq:elem-half-angle, e verifica che $12 \sin(\pi/12) = 3.1058285$.
3. Nella dimostrazione di Niven con $n = 1$, trova $f$, $F$, e verifica che $F(0) + F(\pi) = \int_0^\pi f(x) \sin x \, dx$ per $a = \pi$, $b = 1$.
:::
