---
title: Partizioni, somme inferiori e superiori
source: content/N1-calculus/10-riemann-integral/02-ri-darboux.md
source_hash: "685bca9f"
translator: agent
reviewed_by: ""
---

Questa sezione rende precise le scale a gradini della @sec:ri-area. In tutto ciò che segue, $a < b$ e $f$ è una funzione limitata su $[a, b]$: esiste un numero $B$ tale che $|f(x)| \le B$ per ogni $x \in [a, b]$.

::: definition def:ri-partition (Partizione di un intervallo)
Una **partizione di un intervallo** $[a, b]$ è un insieme finito $P = \{x_0, x_1, \dots, x_n\}$ di punti tale che
$$ a = x_0 < x_1 < x_2 < \dots < x_n = b . $$
Gli intervalli $[x_{k-1}, x_k]$ per $k = 1, \dots, n$ sono i pezzi di $P$, e $\Delta x_k = x_k - x_{k-1}$ è l'ampiezza del $k$-esimo pezzo.
:::

Le ampiezze sono positive e la loro somma è la lunghezza dell'intervallo: $\Delta x_1 + \dots + \Delta x_n = b - a$, perché la somma è telescopica. I pezzi coprono $[a, b]$ e due pezzi contigui hanno un estremo in comune.

Su ogni pezzo l'insieme dei valori $\{f(x) : x_{k-1} \le x \le x_k\}$ è limitato, poiché $f$ è limitata. Per la completezza (@def:reals-supremum) esso ha un estremo inferiore e un estremo superiore. Poniamo
$$ m_k = \inf \{ f(x) : x \in [x_{k-1}, x_k] \} , \qquad M_k = \sup \{ f(x) : x \in [x_{k-1}, x_k] \} . $$
Allora $-B \le m_k \le M_k \le B$.

::: definition def:lower-sum (Somma inferiore)
La **somma inferiore** di $f$ rispetto alla partizione $P$ è
$$ L(f, P) = \sum_{k=1}^{n} m_k \, \Delta x_k . $$
:::

::: definition def:upper-sum (Somma superiore)
La **somma superiore** di $f$ rispetto alla partizione $P$ è
$$ U(f, P) = \sum_{k=1}^{n} M_k \, \Delta x_k . $$
:::

Per una funzione positiva, $m_k \Delta x_k$ è l'area di un rettangolo sotto il grafico sul $k$-esimo pezzo, e $M_k \Delta x_k$ è l'area di un rettangolo che contiene la regione sul pezzo. La @fig:ri-lower-upper-sums mostra entrambe le scale a gradini per una stessa partizione.

::: figure fig:ri-lower-upper-sums {fig=n1-lower-upper-sums width=1}
La funzione $f(x) = 1 + 1.6x - 1.05x^2 + 0.18x^3$ su $[0, 4]$ con la partizione $\{0, 0.7, 1.6, 2.3, 3.3, 4\}$. (a) Ogni rettangolo ha altezza $m_k$, l'estremo inferiore di $f$ sul suo pezzo, e i rettangoli danno la somma inferiore $L(f, P) \approx 5.19$. (b) Ogni rettangolo ha altezza $M_k$, l'estremo superiore, e i rettangoli danno la somma superiore $U(f, P) \approx 6.65$. Su $[x_1, x_2]$ l'estremo superiore è assunto all'interno del pezzo, e su $[x_3, x_4]$ lo è l'estremo inferiore.
:::

::: example ex:ri-sums-parabola (Somme con gli estremi interni)
Sia $f(x) = x^2$ su $[-1, 2]$ e $P = \{-1, 0, 1, 2\}$. Su $[-1, 0]$ i valori di $x^2$ riempiono $[0, 1]$, quindi $m_1 = 0$ e $M_1 = 1$. Su $[0, 1]$ ancora $m_2 = 0$ e $M_2 = 1$, e su $[1, 2]$ si ha $m_3 = 1$ e $M_3 = 4$. Tutte le ampiezze valgono 1, quindi
$$ L(f, P) = 0 + 0 + 1 = 1 , \qquad U(f, P) = 1 + 1 + 4 = 6 . $$
Il valore atteso, $\tfrac83 - (-\tfrac13) = 3$, è compreso tra le due. I pezzi sono larghi, quindi le due somme sono lontane tra loro.
:::

Per ogni $k$ vale $m \le m_k \le M_k \le M$, dove $m$ e $M$ sono l'estremo inferiore e l'estremo superiore di $f$ su tutto $[a, b]$. Moltiplicando per $\Delta x_k > 0$ e sommando si ottiene
$$ m(b - a) \le L(f, P) \le U(f, P) \le M(b - a) . $$ {#eq:ri-sum-bounds}
Quindi le somme inferiori e le somme superiori di una funzione limitata sono limitate, contemporaneamente per tutte le partizioni.

## Raffinamenti

Le somme dell'@ex:ri-sums-parabola sono lontane tra loro. Più punti dovrebbero avvicinarle, e la definizione e il lemma seguenti lo precisano.

::: definition def:refinement (Raffinamento)
Una partizione $P'$ di $[a, b]$ è un **raffinamento** della partizione $P$ quando $P \subseteq P'$: ogni punto di $P$ è un punto di $P'$. Per due partizioni qualsiasi $P$ e $Q$, l'unione $P \cup Q$ è un raffinamento di entrambe. Lo chiamiamo raffinamento comune.
:::

::: lemma lem:ri-refinement (Il raffinamento avvicina le somme)
Se $P'$ è un raffinamento di $P$, allora
$$ L(f, P) \le L(f, P') \le U(f, P') \le U(f, P) . $$
:::

::: proof
La disuguaglianza centrale fa parte dell'@eq:ri-sum-bounds per $P'$. Per le due esterne, supponiamo dapprima che $P'$ abbia un punto in più rispetto a $P$: un punto $y$ con $x_{k-1} < y < x_k$. Tutti i pezzi di $P$ tranne il $k$-esimo sono pezzi di $P'$, e danno gli stessi termini in entrambe le somme. Il $k$-esimo pezzo di $P$ diventa i due pezzi $[x_{k-1}, y]$ e $[y, x_k]$ di $P'$. Siano $M'$ e $M''$ gli estremi superiori di $f$ su questi due pezzi. Ognuno dei due pezzi è un sottoinsieme di $[x_{k-1}, x_k]$, e l'estremo superiore di un sottoinsieme è al massimo l'estremo superiore dell'insieme, quindi $M' \le M_k$ e $M'' \le M_k$. Dunque
$$ M'(y - x_{k-1}) + M''(x_k - y) \le M_k (y - x_{k-1}) + M_k (x_k - y) = M_k \Delta x_k , $$
e $U(f, P') \le U(f, P)$. Per gli estremi inferiori, $m' \ge m_k$ e $m'' \ge m_k$ nello stesso modo, e $L(f, P') \ge L(f, P)$.

Un raffinamento generale aggiunge un numero finito di punti, uno alla volta. Ogni passo mantiene entrambe le disuguaglianze, quindi per induzione sul numero di punti aggiunti esse valgono per $P'$.
:::

::: lean lem:ri-refinement
:::

La @fig:ri-refinement mostra un passo della dimostrazione. Sul pezzo $[1, 3]$ l'estremo superiore è assunto in $1.5$ e l'estremo inferiore nell'estremo 3. Il nuovo punto $2.2$ separa la parte del pezzo dove i valori sono bassi, e innalza il rettangolo inferiore nella parte sinistra. Nella parte destra abbassa il rettangolo superiore.

::: figure fig:ri-refinement {fig=n1-refinement width=1}
La funzione $f(x) = 0.8 + 0.9x - 0.3x^2$ su $[0, 3]$. I rettangoli scuri danno la somma inferiore e i rettangoli chiari salgono fino alla somma superiore. (a) La partizione $\{0, 1, 3\}$. (b) Il raffinamento $\{0, 1, 2.2, 3\}$; le linee tratteggiate mostrano i vecchi rettangoli su $[1, 3]$. La somma superiore cala di $0.1176$ e la somma inferiore cresce di $0.6336$.
:::

Il lemma confronta una partizione con i suoi raffinamenti. Il lemma successivo confronta due partizioni qualsiasi, ed è il motivo per cui la definizione di integrale della sezione seguente funziona.

::: lemma lem:ri-lower-upper (Ogni somma inferiore è minore di ogni somma superiore)
Per due partizioni qualsiasi $P$ e $Q$ di $[a, b]$,
$$ L(f, P) \le U(f, Q) . $$
:::

::: proof
Sia $R = P \cup Q$ il raffinamento comune. Per il @lem:ri-refinement, applicato a $P$ e $R$ e poi a $Q$ e $R$,
$$ L(f, P) \le L(f, R) \le U(f, R) \le U(f, Q) . $$
:::

Il lemma non è evidente dalle definizioni. Per una funzione positiva afferma che ogni scala a gradini interna ha area minore di ogni scala a gradini esterna, anche quando le due scale provengono da suddivisioni di $[a, b]$ senza alcun legame. La dimostrazione passa per una terza scala a gradini più fine di entrambe.

::: pitfall pit:ri-infimum-not-value
L'estremo inferiore $m_k$ può non essere un valore assunto da $f$ sul pezzo. Per $f(x) = x$ con $0 < x \le 1$ e $f(0) = 1$, l'estremo inferiore su $[0, \tfrac12]$ è 0, e $f$ non assume mai il valore 0. La definizione di somma inferiore usa l'estremo inferiore, non il minimo, e così funziona per ogni funzione limitata. Per una funzione continua il teorema di Weierstrass (@thm:extreme-value) fa di $m_k$ e $M_k$ valori assunti da $f$.
:::

::: check chk:ri-darboux
1. Calcola $L(f, P)$ e $U(f, P)$ per $f(x) = 3 - x$ su $[0, 2]$ e $P = \{0, \tfrac12, 2\}$.
2. Aggiungi il punto 1 alla partizione della prima domanda e verifica le disuguaglianze del @lem:ri-refinement.
3. Per $P = \{0, \tfrac12, 1\}$ e $Q = \{0, \tfrac13, 1\}$, scrivi il raffinamento comune.
:::
