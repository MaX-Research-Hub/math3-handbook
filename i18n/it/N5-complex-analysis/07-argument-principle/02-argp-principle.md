---
title: Il principio dell'argomento
source: content/N5-complex-analysis/07-argument-principle/02-argp-principle.md
source_hash: "8f28dc9e"
translator: agent
reviewed_by: ""
---

I residui di $f'/f$ sono gli ordini degli zeri meno gli ordini dei poli. Il teorema dei residui li somma. Il risultato conta gli zeri meno i poli all'interno di una curva chiusa, e l'@eq:argp-substitution trasforma il conteggio nel numero di giri della curva immagine attorno a $0$.

## Il teorema

::: theorem thm:argp-argument-principle (Principio dell'argomento) {lean="none: rests on thm:res-residue-theorem"}
Sia $U$ un insieme aperto e sia $f$ meromorfa su $U$, non identicamente nulla su nessuna componente di $U$. Sia $\Gamma$ un ciclo in $U$ che non passa per nessuno zero e nessun polo di $f$, con $n(\Gamma, w) = 0$ per ogni $w \notin U$. Allora solo un numero finito di zeri e poli $c$ di $f$ ha $n(\Gamma, c) \ne 0$, e
$$ \frac{1}{2\pi i} \oint_\Gamma \frac{f'(z)}{f(z)} \, dz = \sum_{a} n(\Gamma, a) \, m_a - \sum_{b} n(\Gamma, b) \, m_b , $$ {#eq:argp-principle}
dove $a$ varia sugli zeri di $f$, $b$ sui suoi poli, e $m_a$ e $m_b$ sono i loro ordini.
:::

::: proof
Sia $K$ l'unione della traccia $\Gamma^*$ e dell'insieme dei punti $w \notin \Gamma^*$ con $n(\Gamma, w) \ne 0$. L'indice è localmente costante fuori da $\Gamma^*$ (@thm:cint-index-integer), quindi il complementare di $K$ è aperto e $K$ è chiuso. È limitato, poiché l'indice vale $0$ sulla componente non limitata. Dunque $K$ è compatto, e $K \subseteq U$ per l'ipotesi su $\Gamma$.

Sia $Z$ l'insieme degli zeri e dei poli di $f$. Non ha punti di accumulazione in $U$, quindi la sua parte in $K$ è finita: una parte infinita avrebbe un punto di accumulazione in $K$ per il @thm:cpt-heine-borel. L'insieme $Z \setminus K$ è chiuso in $U$, quindi $U' = U \setminus (Z \setminus K)$ è aperto. Il ciclo $\Gamma$ sta in $U'$, e $n(\Gamma, w) = 0$ per ogni $w \notin U'$, poiché un tale $w$ sta fuori da $U$ o fuori da $K$.

Su $U'$ la funzione $f'/f$ è olomorfa tranne che nell'insieme finito $S = Z \cap K$. Per il teorema dei residui (@thm:res-residue-theorem),
$$ \frac{1}{2\pi i} \oint_\Gamma \frac{f'}{f} \, dz = \sum_{c \in S} n(\Gamma, c) \operatorname{Res}(f'/f, c) . $$
Per la @prop:argp-log-derivative-residues il residuo è $m_c$ in uno zero e $-m_c$ in un polo. I punti di $Z$ fuori da $K$ hanno indice $0$, quindi aggiungerli non cambia nulla, e la somma è l'@eq:argp-principle.
:::

Chiamiamo il @thm:argp-argument-principle **principio dell'argomento**. Nella maggior parte delle applicazioni $\Gamma$ è una curva chiusa $\gamma$ che percorre una volta in senso antiorario una regione limitata $D$ con $\bar D \subseteq U$. L'indice è $1$ su $D$ e $0$ fuori da $\bar D$, quindi
$$ \frac{1}{2\pi i} \oint_\gamma \frac{f'(z)}{f(z)} \, dz = Z_f - P_f , $$ {#eq:argp-inside}
dove $Z_f$ e $P_f$ sono il numero degli zeri e quello dei poli di $f$ in $D$, ciascuno contato con il proprio ordine. Per una funzione olomorfa $f$ l'integrale conta solo gli zeri.

## La variazione dell'argomento

Per l'@eq:argp-substitution, l'integrale di $f'/f$ lungo $\gamma$ è uguale all'integrale di $dw/w$ lungo la curva immagine $f \circ \gamma$. Questo vale $2\pi i$ volte l'indice di $f \circ \gamma$ attorno a $0$ (@def:cint-index). Quindi
$$ Z_f - P_f = n(f \circ \gamma, 0) = \frac{1}{2\pi} \Delta_\gamma \arg f . $$ {#eq:argp-winding}
Il numero degli zeri meno quello dei poli all'interno di $\gamma$ è il numero di volte che $f(\gamma(t))$ gira attorno a $0$ al variare di $t$ nell'intervallo dei parametri. Ciò spiega il nome. La @fig:argp-count mostra un polinomio di terzo grado con due zeri dentro la circonferenza unitaria e uno fuori, e l'immagine della circonferenza.

::: figure fig:argp-count {fig=n5-argp-count width=1}
(a) Gli zeri $1/2$, $-2i/5$ e $9/5$ di $f(z) = (z - 1/2)(z + 2i/5)(z - 9/5)$; due di essi stanno dentro la circonferenza unitaria. (b) L'immagine della circonferenza unitaria mediante $f$, percorsa in senso antiorario. Interseca il semiasse reale positivo due volte, ogni volta dal basso verso l'alto, quindi gira due volte attorno a $0$.
:::

L'indice si può leggere dal disegno come nel Capitolo 3. Prendi una semiretta con origine in $0$ che la curva immagine interseca in un numero finito di punti, mai lungo una tangente. Conta le intersezioni attraversate in senso antiorario come $+1$ e le altre come $-1$. La somma è l'indice. Nella @fig:argp-count entrambe le intersezioni con il semiasse reale positivo sono antiorarie, e il conteggio è $2$.

Lo stesso ragionamento si applica a $f - w$ per un valore $w$ che $f$ non assume su $\gamma^*$. Se $f$ è olomorfa su $U$, allora
$$ \frac{1}{2\pi i} \oint_\gamma \frac{f'(z)}{f(z) - w} \, dz = n(f \circ \gamma, w) $$ {#eq:argp-w-points}
è il numero delle soluzioni di $f(z) = w$ in $D$, contate con i loro ordini. Il conteggio è costante al variare di $w$ in una componente del complementare della curva immagine, per il @thm:cint-index-integer.

::: example ex:argp-opening-cubic (Un polinomio di terzo grado su una circonferenza grande)
Sia $p(z) = z^3 - z + 1/2$ e $\gamma = C(0, 3/2)$, come all'inizio del capitolo. Sulla circonferenza, $|z^3| = 27/8$ e $|-z + 1/2| \le 2$. Quindi $p(z) = z^3 (1 + u(z))$ con $|u(z)| \le 16/27 < 1$. L'argomento di $z^3$ cresce di $6\pi$, e l'argomento di $1 + u(z)$ torna al suo valore iniziale, poiché $1 + u(z)$ resta nel disco $D(1, 1)$, dove un argomento continuo sta in $(-\pi/2, \pi/2)$. Quindi $\Delta_\gamma \arg p = 6\pi$, e $p$ ha tre zeri in $D(0, 3/2)$.
:::

Il ragionamento di questo esempio è la dimostrazione del teorema di Rouché nella sezione successiva.

::: pitfall
Il principio dell'argomento conta gli zeri con i loro ordini. La funzione $z^2$ ha un solo zero in $0$, ma $\frac{1}{2\pi i} \oint_{C(0, 1)} \frac{2z}{z^2} \, dz = 2$. Richiede inoltre che $f$ non abbia zeri né poli sulla curva: per $f(z) = z - 1$ su $C(0, 1)$ l'integrale non esiste.
:::

::: check chk:argp-principle
1. Calcola $\frac{1}{2\pi i} \oint_{C(0, 4)} \frac{f'}{f} \, dz$ con $f(z) = \tan z$.
2. Sia $p$ un polinomio di grado $n$. Dimostra che $\frac{1}{2\pi i} \oint_{C(0, R)} \frac{p'}{p} \, dz = n$ per ogni $R$ sufficientemente grande.
3. Quante volte l'immagine di $C(0, 1)$ mediante $f(z) = z^5 + 1/10$ gira attorno a $0$?
:::
