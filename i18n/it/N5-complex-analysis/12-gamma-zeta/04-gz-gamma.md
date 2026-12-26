---
title: La funzione gamma
source: content/N5-complex-analysis/12-gamma-zeta/04-gz-gamma.md
source_hash: "d682aea7"
translator: agent
reviewed_by: ""
---

N1 ha definito la [[gamma-function|funzione gamma]] per $x > 0$ reale tramite l'integrale di Eulero (@def:gamma-function) e ha dimostrato che $\Gamma(n + 1) = n!$ (@prop:gamma-factorial). Questa sezione prende argomenti complessi e prolunga $\Gamma$ a tutto il piano tranne gli interi $n \le 0$.

## L'integrale di Eulero per argomenti complessi

Per $t > 0$ e $z \in \mathbb{C}$ sia $t^{z - 1} = e^{(z - 1) \ln t}$. Allora $|t^{z - 1}| = t^{x - 1}$ con $x = \operatorname{Re} z$. Perciò per $\operatorname{Re} z > 0$ l'[[improper-integral|integrale improprio]]
$$ \Gamma(z) = \int_0^\infty t^{z - 1} e^{-t} \, dt $$ {#eq:gz-euler-integral}
converge assolutamente, e coincide con la @def:gamma-function sull'asse reale.

::: proposition prop:gz-gamma-holomorphic (L'integrale di Eulero è olomorfo)
La funzione $\Gamma$ dell'@eq:gz-euler-integral è olomorfa nel semipiano $\operatorname{Re} z > 0$. Vi soddisfa $\Gamma(z + 1) = z \Gamma(z)$, e $\Gamma(\bar z) = \overline{\Gamma(z)}$.
:::

::: proof
Sia $\Gamma_n(z) = \int_{1/n}^{n} t^{z - 1} e^{-t} \, dt$. La funzione integranda è continua in $(t, z)$ e olomorfa in $z$, quindi $\Gamma_n$ è intera per la @prop:cif-integral-holomorphic. Fissiamo $0 < a < b$. Sulla striscia $a \le \operatorname{Re} z \le b$,
$$ |\Gamma(z) - \Gamma_n(z)| \le \int_0^{1/n} t^{a - 1} \, dt + \int_n^\infty t^{b - 1} e^{-t} \, dt , $$
ed entrambi gli integrali tendono a $0$. Perciò $\Gamma_n \to \Gamma$ uniformemente su ciascuna di queste strisce, e $\Gamma$ è olomorfa per il @thm:cif-weierstrass. L'integrazione per parti su $[\frac1n, n]$ dà
$$ \int_{1/n}^{n} t^{z} e^{-t} \, dt = \Big[ -t^{z} e^{-t} \Big]_{1/n}^{n} + z \int_{1/n}^{n} t^{z - 1} e^{-t} \, dt , $$
e i termini del bordo tendono a $0$ per $\operatorname{Re} z > 0$. Questa è l'identità $\Gamma(z + 1) = z \Gamma(z)$. Il coniugato di $t^{z - 1}$ è $t^{\bar z - 1}$, poiché $\ln t$ è reale, e questo dà l'ultima identità.
:::

::: lean prop:gz-gamma-holomorphic
:::

Il valore $\Gamma(\frac12)$ viene dall'integrale gaussiano (@thm:gaussian-integral). La sostituzione $t = u^2$ dà
$$ \Gamma\big( \tfrac12 \big) = \int_0^\infty t^{-1/2} e^{-t} \, dt = 2 \int_0^\infty e^{-u^2} \, du = \sqrt\pi . $$ {#eq:gz-gamma-half}

## Il prolungamento

::: theorem thm:gz-gamma-continuation (Prolungamento della funzione gamma)
La funzione $\Gamma$ ammette un unico prolungamento a funzione olomorfa su $\mathbb{C} \setminus \{0, -1, -2, \dots\}$. Il prolungamento soddisfa $\Gamma(z + 1) = z \Gamma(z)$ per ogni $z$ in questo insieme, e per ogni intero $n \ge 0$,
$$ \Gamma(z) = \frac{\Gamma(z + n + 1)}{z (z + 1) \cdots (z + n)} , \qquad \operatorname{Re} z > -n - 1 . $$ {#eq:gz-gamma-shift}
:::

::: proof
Per ogni $n \ge 0$ il secondo membro dell'@eq:gz-gamma-shift è olomorfo nel semipiano $\operatorname{Re} z > -n - 1$ privato dei punti $0, -1, \dots, -n$. Per l'identità $\Gamma(z + 1) = z \Gamma(z)$, applicata $n + 1$ volte, è uguale a $\Gamma$ su $\operatorname{Re} z > 0$. Le formule per $n$ e $n + 1$ coincidono sul dominio comune, per il teorema d'identità, poiché questo dominio è connesso e contiene il semipiano destro. Perciò insieme definiscono un'unica funzione olomorfa su $\mathbb{C} \setminus \{0, -1, -2, \dots\}$. L'identità $\Gamma(z + 1) = z \Gamma(z)$ vale nel semipiano destro, quindi vale su tutto il dominio connesso. Ogni altro prolungamento coincide con questo per il teorema d'identità.
:::

::: lean thm:gz-gamma-continuation
:::

Il teorema usa un'equazione funzionale per attraversare il bordo del semipiano. L'integrale stesso diverge per $\operatorname{Re} z \le 0$, quindi qui non dà informazioni, ma l'equazione sì.

::: proposition prop:gz-gamma-residues (Poli della funzione gamma)
Ogni punto $-n$, con $n \ge 0$ intero, è un polo semplice di $\Gamma$, con
$$ \operatorname{Res}(\Gamma, -n) = \frac{(-1)^n}{n!} . $$
Perciò $\Gamma$ è una [[meromorphic-function|funzione meromorfa]] su $\mathbb{C}$.
:::

::: proof
Per l'@eq:gz-gamma-shift, $(z + n) \Gamma(z) = \frac{\Gamma(z + n + 1)}{z (z + 1) \cdots (z + n - 1)}$ vicino a $-n$. Il secondo membro è olomorfo in $-n$, con valore $\frac{\Gamma(1)}{(-n)(-n + 1) \cdots (-1)} = \frac{(-1)^n}{n!}$. Questo non è $0$, quindi il polo è semplice, e il residuo segue dalla @prop:res-simple-pole.
:::

::: lean prop:gz-gamma-residues
:::

## Immagini della funzione gamma

La @fig:gz-gamma-real mostra $\Gamma$ sulla retta reale. Tra due poli il segno è costante, e si alterna da un intervallo al successivo, come mostra l'@eq:gz-gamma-shift. I valori stazionari diventano piccoli per $x \to -\infty$.

::: figure fig:gz-gamma-real {fig=n5-gz-gamma-real width=0.52}
La funzione gamma sulla retta reale, con i poli in $0, -1, -2, -3, -4$ (tratteggiati). Tra due poli il grafico ha un punto stazionario: $(-0.504, -3.545)$, $(-1.573, 2.302)$, $(-2.611, -0.888)$ e $(-3.635, 0.245)$. Sull'asse positivo il minimo è $(1.462, 0.886)$.
:::

Nel piano complesso $|\Gamma|$ è grande vicino ai poli e piccolo lontano dall'asse reale. Per l'@eq:gz-euler-integral, $|\Gamma(x + iy)| \le \Gamma(x)$ per $x > 0$. La @fig:gz-gamma-modulus mostra le curve di livello di $|\Gamma|$.

::: figure fig:gz-gamma-modulus {fig=n5-gz-gamma-modulus width=0.6}
Curve di livello $|\Gamma(z)| = c$ per $c = \frac12, 1, 2, 4$ nel rettangolo $-4.5 \le \operatorname{Re} z \le 3.5$, $|\operatorname{Im} z| \le 2$. La curva $|\Gamma| = 1$ (evidenziata) passa per $1$ e $2$. I punti vuoti sono i poli $0, -1, -2, -3, -4$, che i livelli grandi circondano con piccole curve chiuse.
:::

::: check chk:gz-gamma
1. Calcola $\Gamma(-\frac12)$ e $\Gamma(-\frac32)$ dall'@eq:gz-gamma-half.
2. Trova il residuo di $\Gamma$ in $-3$.
3. Dimostra che $\Gamma(x) > 0$ per $x > 0$, e trova il segno di $\Gamma$ su $(-3, -2)$.
:::
