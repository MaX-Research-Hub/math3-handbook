---
title: Somme di serie
source: content/N5-complex-analysis/06-residues/07-res-sums.md
source_hash: "f58da880"
translator: agent
reviewed_by: ""
---

Per l'@ex:res-cot la funzione $\pi \cot \pi z$ ha un polo semplice con residuo $1$ in ogni intero. Se $f$ è olomorfa nell'intero $n$, il prodotto $\pi \cot(\pi z) f(z)$ ha residuo $f(n)$ lì, per la @prop:res-simple-pole. Quindi una somma $\sum f(n)$ è una somma di residui. Se gli integrali su grandi curve chiuse tendono a $0$, i residui negli interi e nei poli di $f$ hanno somma $0$.

## I quadrati

Sia $C_N$ il bordo del quadrato con vertici $(N + \frac12)(\pm 1 \pm i)$, percorso in senso antiorario, per $N = 1, 2, \dots$. I suoi lati passano a metà strada tra due interi, e restano lontani da tutti i poli di $\pi \cot \pi z$, come mostra la @fig:res-squares.

::: figure fig:res-squares {fig=n5-res-squares width=0.55}
I quadrati $C_1$, $C_2$ e $C_3$ con vertici $(N + \frac12)(\pm 1 \pm i)$, i poli di $\pi \cot \pi z$ negli interi, e i poli $\pm i$ di $\frac{1}{z^2 + 1}$. Su ogni quadrato $|\cot \pi z| \le \coth \frac{\pi}{2} \approx 1.090$.
:::

::: lemma lem:res-cot-bound (La cotangente sui quadrati)
Per ogni $N \ge 1$ e $z \in C_N^*$, $|\cot \pi z| \le \coth \frac{\pi}{2} < 2$.
:::

::: proof
Sui lati verticali $z = \pm (N + \frac12) + iy$. La cotangente ha periodo $\pi$ e $\cot(w + \frac{\pi}{2}) = -\tan w$, quindi $\cot \pi z = -\tan(i\pi y) = -i \tanh \pi y$, il cui modulo è minore di $1$. Sui lati orizzontali $z = x + iy$ con $|y| = N + \frac12 \ge \frac12$. Con $q = e^{2\pi i z}$ si ha $\cot \pi z = i \frac{q + 1}{q - 1}$ e $|q| = e^{-2\pi y}$. Per $y \ge \frac12$, $|q| \le e^{-\pi}$ e $|\cot \pi z| \le \frac{1 + e^{-\pi}}{1 - e^{-\pi}} = \coth \frac{\pi}{2}$. Per $y \le -\frac12$ la stessa stima si ottiene con $1/q$ al posto di $q$.
:::

::: lean lem:res-cot-bound
:::

## Somme di funzioni razionali

::: theorem thm:res-series-sum (Somme tramite residui) {lean="none: rests on thm:res-residue-theorem"}
Sia $f = P/Q$ una funzione razionale con $\deg Q \ge \deg P + 2$, e siano $a_1, \dots, a_k$ i suoi poli. Allora
$$ \sum_{n \in \mathbb{Z}, \, n \ne a_j} f(n) = -\sum_{j=1}^{k} \operatorname{Res}\big( \pi \cot(\pi z) f(z), a_j \big) , $$ {#eq:res-series-sum}
dove la somma a sinistra è estesa agli interi che non sono poli di $f$, e converge assolutamente.
:::

::: proof
Per $|z|$ grande, $|f(z)| \le K/|z|^2$, quindi la somma converge assolutamente per confronto con $\sum 1/n^2$. Sia $g(z) = \pi \cot(\pi z) f(z)$. I suoi poli sono gli interi e gli $a_j$. Scegli $N$ così grande che $|a_j| < N$ per ogni $j$. La curva $C_N$ ha indice $1$ rispetto agli interi $n$ con $|n| \le N$ e rispetto a ciascun $a_j$. Per il @thm:res-residue-theorem,
$$ \oint_{C_N} g(z) \, dz = 2\pi i \Big( \sum_{|n| \le N, \, n \ne a_j} f(n) + \sum_{j=1}^{k} \operatorname{Res}(g, a_j) \Big) . $$
Su $C_N$, $|z| \ge N + \frac12$, quindi $|g| \le 2\pi K/N^2$ per il @lem:res-cot-bound. La lunghezza di $C_N$ è $4(2N + 1)$, e l'integrale è al più $\frac{8\pi K (2N + 1)}{N^2} \to 0$. Fai tendere $N$ a $\infty$.
:::

::: example ex:res-sum-squares-plus (La somma di $1/(n^2 + b^2)$)
Sia $b > 0$ e $f(z) = \frac{1}{z^2 + b^2}$, con poli $\pm ib$. Per l'@eq:res-simple-pole e $\cot(iw) = -i \coth w$,
$$ \operatorname{Res}(g, ib) = \frac{\pi \cot(i\pi b)}{2ib} = -\frac{\pi \coth \pi b}{2b} , $$
e il residuo in $-ib$ è lo stesso. Quindi
$$ \sum_{n \in \mathbb{Z}} \frac{1}{n^2 + b^2} = \frac{\pi}{b} \coth \pi b . $$ {#eq:res-sum-b}
Per $b = 1$ il valore è $\pi \coth \pi \approx 3.1533$.
:::

::: proposition prop:res-basel (La somma dei reciproci dei quadrati)
$$ \sum_{n=1}^{\infty} \frac{1}{n^2} = \frac{\pi^2}{6} . $$
:::

::: proof
Applica il @thm:res-series-sum a $f(z) = \frac{1}{z^2}$, il cui unico polo è $0$. Per la @sec:res-residues il residuo di $\frac{\pi \cot \pi z}{z^2}$ in $0$ è $-\frac{\pi^2}{3}$, dall'@eq:res-cot-series. Quindi $\sum_{n \ne 0} \frac{1}{n^2} = \frac{\pi^2}{3}$, e i termini con $n$ e $-n$ sono uguali.
:::

::: lean prop:res-basel
:::

La @fig:res-basel mostra quanto lentamente la serie converge. L'errore dopo $N$ termini è $\sum_{n > N} \frac{1}{n^2}$, che sta tra $\frac{1}{N + 1}$ e $\frac{1}{N}$ per il criterio dell'integrale di N1. Il calcolo del residuo dà subito il limite.

::: figure fig:res-basel {fig=n5-res-basel width=0.6}
Le somme parziali $s_N = \sum_{n=1}^{N} \frac{1}{n^2}$ per $N = 1, \dots, 30$, e il limite $\frac{\pi^2}{6} \approx 1.6449$. L'errore $\frac{\pi^2}{6} - s_N$ è circa $\frac1N$: è $0.0952$ per $N = 10$ e $0.0328$ per $N = 30$.
:::

Lo stesso metodo somma serie con un polo doppio in un punto che non è un intero.

::: example ex:res-shifted-squares (La somma di $1/(n + a)^2$)
Sia $a$ un numero reale che non è intero, e sia $f(z) = \frac{1}{(z + a)^2}$, con un polo doppio in $-a$. Per l'@eq:res-higher-pole il residuo di $\frac{\pi \cot \pi z}{(z + a)^2}$ in $-a$ è la derivata di $\pi \cot \pi z$ in $-a$, che è $-\frac{\pi^2}{\sin^2 \pi a}$. Quindi il @thm:res-series-sum dà
$$ \sum_{n \in \mathbb{Z}} \frac{1}{(n + a)^2} = \frac{\pi^2}{\sin^2 \pi a} . $$ {#eq:res-shifted-squares}
Per $a = \frac12$ il primo membro è $4 \sum_{n \in \mathbb{Z}} \frac{1}{(2n + 1)^2} = 8 \sum_{n \ge 0} \frac{1}{(2n + 1)^2}$, e il secondo è $\pi^2$. Quindi i reciproci dei quadrati dispari danno $\frac{\pi^2}{8}$, il che è coerente con la @prop:res-basel: i termini pari sono $\frac14$ della somma totale, e $\frac34 \cdot \frac{\pi^2}{6} = \frac{\pi^2}{8}$.
:::

Le somme alternate usano $\frac{\pi}{\sin \pi z}$ al posto di $\pi \cot \pi z$. Per l'@ex:res-cot ha residuo $(-1)^n$ nell'intero $n$, ed è limitata sui quadrati $C_N$ nello stesso modo. Quindi $\sum (-1)^n f(n)$ è meno la somma dei residui di $\frac{\pi f(z)}{\sin \pi z}$ nei poli di $f$. I dettagli sono nell'@exr:res-mitrinovic.

Il coefficiente di $z^3$ nell'@eq:res-cot-series dà $\sum 1/n^4 = \pi^4/90$ (@exr:res-zeta-four). Il Capitolo 12 riprende questi valori come valori della funzione zeta.

::: check chk:res-sums
1. Calcola $\operatorname{Res}\big( \frac{\pi \cot \pi z}{z^2 + 4}, 2i \big)$.
2. Perché la somma nella @prop:res-basel esclude $n = 0$?
3. Quale coefficiente dell'@eq:res-cot-series dà $\sum_{n=1}^\infty \frac{1}{n^4}$?
:::
