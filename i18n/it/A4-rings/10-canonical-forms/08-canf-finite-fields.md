---
title: Su campi finiti
source: content/A4-rings/10-canonical-forms/08-canf-finite-fields.md
source_hash: "99e3f43f"
translator: agent
reviewed_by: ""
---

Su un campo finito c'è solo un numero finito di matrici di ogni dimensione, quindi c'è solo un numero finito di classi di similitudine, e possiamo contarle. Il @thm:canf-similarity trasforma il conteggio in un conteggio di elenchi di fattori invarianti. Jordan trovò la sua forma nel 1870 per matrici sui campi $\mathbb{Z}/p$, nel suo studio dei gruppi di matrici invertibili su di essi.

Sia $F$ un campo finito con $q$ elementi. Contiamo prima i polinomi monici di grado $2$. Ce ne sono $q^2$, del tipo $x^2 + bx + c$. Quelli riducibili sono $(x - a)^2$, che sono $q$, e $(x - a)(x - b)$ con $a \neq b$, che sono $q(q - 1)/2$. Quindi ci sono
$$ q^2 - q - \frac{q(q - 1)}{2} = \frac{q^2 - q}{2} $$
polinomi irriducibili monici di grado $2$ su $F$.

::: proposition prop:canf-classes-gl2 (Le classi di matrici 2 per 2 su un campo finito)
Sia $F$ un campo finito con $q$ elementi.

1. Ci sono $q^2 + q$ classi di similitudine di matrici $2 \times 2$ su $F$, di quattro tipi:

| Tipo | Fattori invarianti | Classi | Matrici in una classe |
| --- | --- | --- | --- |
| scalare $aI$ | $x - a,\ x - a$ | $q$ | $1$ |
| un blocco $J_2(a)$ | $(x - a)^2$ | $q$ | $q^2 - 1$ |
| due autovalori $a \neq b$ | $(x - a)(x - b)$ | $q(q - 1)/2$ | $q(q + 1)$ |
| nessun autovalore | $f$ irriducibile di grado $2$ | $(q^2 - q)/2$ | $q(q - 1)$ |

2. Il gruppo $\mathrm{GL}_2(F)$ ha $q^2 - 1$ classi di coniugio. Sono le classi del punto 1 senza autovalore $0$: $q - 1$ classi scalari, $q - 1$ classi del tipo $J_2(a)$, $(q - 1)(q - 2)/2$ con due autovalori e $(q^2 - q)/2$ senza autovalore.
:::

::: proof
1. Per il @thm:canf-similarity, le classi corrispondono agli elenchi $d_1 \mid \dots \mid d_s$ di polinomi monici di grado almeno $1$ con gradi la cui somma è $2$. Oppure $s = 2$, e allora $d_1 = x - a$ divide $d_2$ di grado $1$, quindi $d_2 = d_1$; oppure $s = 1$, e $d_1$ è un qualsiasi polinomio monico di grado $2$. Dividendo i polinomi di secondo grado come sopra si ottengono le quattro righe, e $q + q + q(q - 1)/2 + (q^2 - q)/2 = q^2 + q$.

Per le dimensioni, $\mathrm{GL}_2(F)$ agisce sulle matrici tramite $S \cdot A = SAS^{-1}$, e le classi sono le orbite. Per il teorema orbita-stabilizzatore (@thm:act-orbit-stabilizer), una classe ha $\lvert \mathrm{GL}_2(F) \rvert / \lvert Z(A) \rvert$ elementi, dove $Z(A) = \{ S : SA = AS \}$ è il [[centralizer|centralizzatore]] di $A$ in $\mathrm{GL}_2(F)$, e $\lvert \mathrm{GL}_2(F) \rvert = (q^2 - 1)(q^2 - q)$. Una matrice scalare commuta con ogni $S$, quindi la sua classe ha un solo elemento. Supponiamo che $A$ non sia scalare. Allora un certo $v$ non è un autovettore, e $v, Av$ è una base. Se $SA = AS$, scriviamo $Sv = sv + tAv$. Allora $S$ e $sI + tA$ coincidono su $v$, e su $Av$ poiché $S(Av) = A(Sv)$. Quindi $Z(A)$ è l'insieme delle matrici invertibili $sI + tA$.

- Per $A = J_2(a)$, $sI + tA$ è triangolare con diagonale $s + ta$, quindi è invertibile per $q^2 - q$ coppie $(s, t)$. La classe ha $q^2 - 1$ elementi.
- Per $A = \operatorname{diag}(a, b)$ con $a \neq b$, $sI + tA = \operatorname{diag}(s + ta, s + tb)$. L'applicazione $(s, t) \mapsto (s + ta, s + tb)$ è una biiezione di $F^2$, quindi $(q - 1)^2$ coppie danno una matrice invertibile. La classe ha $q(q + 1)$ elementi.
- Per $A$ con $\chi_A = f$ irriducibile, $sI + tA$ è singolare solo se ha un autovalore $0$. Allora $s + t\mu = 0$ per una radice $\mu$ di $f$, il che richiede $s = t = 0$, poiché $\mu \notin F$. Quindi $q^2 - 1$ coppie danno una matrice invertibile, e la classe ha $q(q - 1)$ elementi.

2. Due matrici invertibili sono coniugate in $\mathrm{GL}_2(F)$ esattamente quando sono simili. Una matrice è invertibile esattamente quando $0$ non è radice di $\chi_A$. Questo elimina $a = 0$ dalle prime due righe, e le coppie con $0 \in \{a, b\}$ dalla terza. Nessun $f$ irriducibile di grado $2$ ha radice $0$. Quindi il conteggio è $2(q - 1) + (q - 1)(q - 2)/2 + (q^2 - q)/2 = q^2 - 1$.
:::

Le dimensioni confermano il conteggio. In $M_2(F)$ le classi hanno in totale $q + q(q^2 - 1) + \frac{q(q-1)}{2} q(q + 1) + \frac{q^2 - q}{2} q(q - 1) = q^4$ elementi, il numero di tutte le matrici $2 \times 2$.

::: example ex:canf-classes-f3 (Il campo con tre elementi)
Per $q = 3$ ci sono $12$ classi di similitudine di matrici $2 \times 2$. Le $3$ classi scalari hanno $1$ elemento ciascuna. Le $3$ classi $J_2(a)$ ne hanno $8$ ciascuna. Le $3$ classi con due autovalori ne hanno $12$ ciascuna. Le $3$ classi senza autovalore, per $x^2 + 1$, $x^2 + x + 2$ e $x^2 + 2x + 2$, ne hanno $6$ ciascuna. In totale $3 + 24 + 36 + 18 = 81 = 3^4$. Il gruppo $\mathrm{GL}_2(\mathbb{Z}/3)$ ha $48$ elementi in $8$ classi, di dimensioni $1, 1, 8, 8, 12, 6, 6, 6$. La @fig:canf-gl2-classes disegna le classi.
:::

::: figure fig:canf-gl2-classes {fig=a4-canf-gl2-classes width=0.95}
Le $12$ classi di similitudine di matrici $2 \times 2$ sul campo con $3$ elementi, una riga per ogni tipo. Ogni riquadro è una classe, con i suoi fattori invarianti, e la sua larghezza è il numero di matrici nella classe. Le classi delle matrici singolari, con autovalore $0$, sono ombreggiate. Le altre sono le $8$ classi di coniugio di $\mathrm{GL}_2$.
:::

Lo stesso metodo conta le classi di matrici di dimensione maggiore. Fornisce anche le classi di coniugio di $\mathrm{GL}_n(F)$, che sono il punto di partenza per i caratteri di questi gruppi in A8.

::: check chk:canf-finite-fields
1. Quante classi di similitudine di matrici $2 \times 2$ ci sono sul campo con $5$ elementi? Quante classi di coniugio ha $\mathrm{GL}_2$ su di esso?
2. Quali classi di matrici $2 \times 2$ sul campo con $2$ elementi contengono una matrice $A$ con $A^2 = I$?
3. Verifica le dimensioni per $\mathrm{GL}_2$ sul campo con $3$ elementi: danno $48$?
:::
