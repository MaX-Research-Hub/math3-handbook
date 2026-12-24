---
title: Se, allora e l'enunciato inverso
source: content/S16-euclidean-geometry/01-what-is-a-proof/06-prf-converse.md
source_hash: "435509f1"
translator: agent
reviewed_by: ""
---

La maggior parte dei teoremi ha la forma «se $P$, allora $Q$». La parte $P$ è l'ipotesi: ciò che il teorema suppone. La parte $Q$ è la tesi: ciò che afferma. Il @thm:prf-vertical-angles ha per ipotesi «due angoli sono angoli opposti al vertice» e per tesi «sono uguali». Un teorema formulato in un altro modo spesso si può portare in questa forma. «Due rette distinte hanno al massimo un punto in comune» significa: se due rette distinte hanno in comune i punti $P$ e $Q$, allora $P = Q$.

## L'enunciato inverso

Scambia l'ipotesi e la tesi e ottieni l'enunciato inverso: «se $Q$, allora $P$». L'inverso è un enunciato nuovo. Può essere vero o falso, e una dimostrazione dell'enunciato non dimostra il suo inverso.

::: example ex:prf-vertical-converse (Un inverso falso)
L'inverso del @thm:prf-vertical-angles è: «se due angoli sono uguali, allora sono opposti al vertice». Questo è falso. Prendi un angolo $\angle AOC$ di $80^\circ$ e la semiretta $OB$ interna ad esso con $\angle AOB = 40^\circ$. Allora $\angle BOC = 40^\circ$ per l'Assioma 4 (c). I due angoli sono uguali, ma non sono opposti al vertice, perché hanno in comune il lato $OB$. Due angoli uguali in due triangoli diversi non hanno nemmeno lo stesso vertice. Basta un controesempio.
:::

::: example ex:prf-square-converse (Un enunciato e il suo inverso come insiemi)
«Se un quadrilatero è un quadrato, allora è un rettangolo» è vero: un quadrato ha quattro angoli retti. L'inverso, «se un quadrilatero è un rettangolo, allora è un quadrato», è falso: un rettangolo di 2 cm per 3 cm non è un quadrato. La @fig:prf-converse mostra l'enunciato come due insiemi. L'enunciato dice che l'insieme dei quadrati sta dentro l'insieme dei rettangoli. L'inverso direbbe il contrario.
:::

::: figure fig:prf-converse {fig=s16-prf-converse width=0.53}
Ogni quadrato è un rettangolo, quindi l'enunciato «se una figura è un quadrato, allora è un rettangolo» è vero. L'inverso è falso: il rettangolo $R$ non è un quadrato.
:::

Quando un enunciato e il suo inverso sono entrambi veri, li uniamo con «se e solo se»: $P$ se e solo se $Q$. Un enunciato di questo tipo richiede due dimostrazioni, una per ogni verso. Ogni definizione è di questo genere. La definizione di punto medio dice: $M$ è il punto medio di $AB$ se e solo se $M$ è compreso tra $A$ e $B$ e $AM = MB$. Quindi possiamo usare una definizione in entrambi i versi senza dimostrazione, come diceva la @sec:prf-terms.

::: example ex:prf-statements-table (Enunciati di questo capitolo e i loro inversi)
| Enunciato | Enunciato inverso | L'inverso è vero? |
| --- | --- | --- |
| Se due angoli sono opposti al vertice, allora sono uguali. | Se due angoli sono uguali, sono opposti al vertice. | No |
| Se due angoli sono adiacenti, allora la loro somma è $180^\circ$. | Se due angoli hanno somma $180^\circ$, sono adiacenti. | No |
| Se $M$ è il punto medio di $AB$, allora $AM = \frac{1}{2}AB$. | Se $AM = \frac{1}{2}AB$, allora $M$ è il punto medio di $AB$. | No |
| Se $B$ è compreso tra $A$ e $C$, allora $AB < AC$. | Se $AB < AC$, allora $B$ è compreso tra $A$ e $C$. | No |

Per la seconda riga, prendi un angolo di $100^\circ$ in un triangolo e un angolo di $80^\circ$ in un altro. Per la terza, un punto $M$ su una circonferenza di centro $A$ e raggio $\frac{1}{2}AB$ ma non sulla retta $AB$ soddisfa $AM = \frac{1}{2}AB$. Per l'ultima riga, $B$ non deve nemmeno stare sulla retta $AC$.
:::

La tabella mostra che l'inverso è spesso falso. Ma in geometria molti inversi importanti sono veri, e sono teoremi a loro volta. Il Capitolo 2 dimostra che se un triangolo ha due lati uguali, allora gli angoli opposti sono uguali. Il Capitolo 4 dimostra l'inverso: se due angoli di un triangolo sono uguali, allora i lati opposti sono uguali. Ognuno richiede la propria dimostrazione. D'ora in poi, dopo ogni teorema principale, chiediti qual è il suo inverso.

## Il contronominale

Da «se $P$, allora $Q$» possiamo formare altri due enunciati. Il contronominale è «se non $Q$, allora non $P$». È sempre vero quando l'enunciato è vero: se $Q$ non vale e $P$ valesse, allora $Q$ varrebbe per l'enunciato. Una dimostrazione per assurdo spesso dimostra il contronominale. Nel @thm:prf-lines-meet-once abbiamo mostrato: se due rette hanno in comune due punti distinti, allora sono la stessa retta. Questo è il contronominale del teorema.

::: pitfall pit:prf-converse-used (Usare per errore l'inverso)
«Gli angoli opposti al vertice sono uguali. Nella figura, $\angle 1 = \angle 3$. Quindi $\angle 1$ e $\angle 3$ sono opposti al vertice, e le rette $AB$ e $CD$ si incontrano in $O$.» Il passo «quindi sono opposti al vertice» usa l'inverso del @thm:prf-vertical-angles, che è falso. Prima di usare un teorema, controlla che la sua ipotesi valga nella tua figura e che lo usi nel verso giusto.
:::

::: check chk:prf-converse
1. $P$ è il punto medio di $AB$ su una retta $\ell$. Scrivi l'ipotesi e la tesi di: «Se un punto sta sulla perpendicolare a $\ell$ in $P$, allora equidista da $A$ e $B$».
2. Scrivi l'inverso di «Se due rette sono perpendicolari, allora si incontrano». È vero?
3. Scrivi il contronominale di «Se $n^2$ è pari, allora $n$ è pari».
:::
