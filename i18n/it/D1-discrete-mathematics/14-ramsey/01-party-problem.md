---
title: Il problema della festa
source: content/D1-discrete-mathematics/14-ramsey/01-party-problem.md
source_hash: "f8371e88"
translator: agent
reviewed_by: ""
---

Metti le sei persone della festa sui vertici del grafo completo $K_6$. Disegna l'arco tra due persone in rosso se si sono già conosciute, e in blu se non si conoscono. Tre persone che si conoscono tutte a vicenda formano un triangolo rosso, e tre che non si conoscono affatto formano un triangolo blu. Così il problema della festa è una questione sulle colorazioni degli archi di $K_6$.

## Colorazioni degli archi

::: definition def:monochromatic (Colorazione degli archi, insieme monocromatico)
Sia $n \ge 1$ e $r \ge 1$. Una colorazione degli archi di $K_n$ con $r$ colori è una funzione $c$ dall'insieme degli archi di $K_n$ a $\{1, \dots, r\}$. Un insieme $S$ di vertici è **monocromatico** nel colore $i$ se ogni arco con entrambi gli estremi in $S$ ha colore $i$. Se $|S| = s$, chiamiamo $S$ un $K_s$ nel colore $i$. Un triangolo monocromatico è un insieme monocromatico di 3 vertici.
:::

::: lean def:monochromatic
:::

Con due colori li chiamiamo rosso e blu. Un insieme di un vertice non ha archi, quindi è monocromatico in ogni colore.

::: pitfall pit:ram-not-proper (Non è una colorazione propria degli archi)
Le colorazioni di questo capitolo non devono rispettare alcuna condizione. Due archi con un estremo comune possono avere lo stesso colore, e di solito succede. Le colorazioni degli archi della @def:edge-coloring nel Capitolo 13 sono diverse: lì, archi con un estremo comune devono avere colori diversi.
:::

Una colorazione degli archi di $K_n$ in rosso e blu equivale a un grafo $G$ su $n$ vertici. Gli archi rossi sono gli archi di $G$, e gli archi blu sono gli archi del suo complementare $\overline{G}$ (@def:complement-graph). Un $K_s$ rosso è una clique di dimensione $s$ in $G$, e un $K_t$ blu è un insieme indipendente di dimensione $t$ in $G$ (@def:col-clique-independent). Usiamo entrambi i linguaggi. I colori rendono visibile la simmetria tra i due casi, e i grafi collegano i risultati al Capitolo 13.

## Sei persone bastano

::: theorem thm:r33 (Il problema della festa)
Ogni colorazione degli archi di $K_6$ in rosso e blu ha un triangolo monocromatico.
:::

::: proof
Fissa un vertice $v$. Ha 5 archi, e ciascuno è rosso o blu. Per il principio dei cassetti generale (@thm:pigeonhole-general), almeno $\lceil 5/2 \rceil = 3$ di essi hanno lo stesso colore. Supponi che gli archi da $v$ ad $a$, $b$ e $c$ siano rossi; l'altro caso è analogo con i colori scambiati. Considera i tre archi $ab$, $bc$ e $ac$. Se uno di essi è rosso, diciamo $ab$, allora $v$, $a$ e $b$ formano un triangolo rosso. Se nessuno di essi è rosso, allora $a$, $b$ e $c$ formano un triangolo blu.
:::

::: lean thm:r33
:::

La @fig:k6-coloring mostra la dimostrazione su una colorazione. Il ragionamento non va a cercare il triangolo: guarda un vertice, e il principio dei cassetti indica tre suoi vicini.

Nel linguaggio dei grafi, @thm:r33 dice: ogni grafo su 6 vertici ha un triangolo, oppure il suo complementare ha un triangolo. Per esempio, il ciclo $C_6$ non ha triangoli, e il suo complementare contiene i triangoli $\{1, 3, 5\}$ e $\{2, 4, 6\}$.

## Cinque persone non bastano

Il teorema non vale per $K_5$. La @fig:k5-no-triangle mostra una colorazione degli archi di $K_5$ senza triangoli monocromatici.

::: figure fig:k5-no-triangle {fig=d1-k5-no-triangle width=0.85}
Una colorazione degli archi di $K_5$ senza triangoli monocromatici. (a) Gli archi rossi formano il pentagono, un ciclo $C_5$. (b) Gli archi blu formano il pentagramma, un altro ciclo $C_5$. (c) Entrambi insieme. Un ciclo di lunghezza 5 non ha triangoli, quindi nessun colore ne ha uno.
:::

::: example ex:ram-k5 (Il pentagono e il pentagramma)
Metti i vertici $0, 1, 2, 3, 4$ su una circonferenza. Colora l'arco $\{i, j\}$ di rosso se $j - i \equiv \pm 1 \pmod 5$, e di blu se $j - i \equiv \pm 2 \pmod 5$. Gli archi rossi formano il ciclo $0, 1, 2, 3, 4$, e gli archi blu formano il ciclo $0, 2, 4, 1, 3$. Un triangolo $\{i, j, k\}$ in un ciclo di lunghezza 5 richiederebbe tre vertici che sono vicini a due a due nel ciclo, e un ciclo di lunghezza 5 non ne ha tre così. Quindi nessun colore ha un triangolo.
:::

Quindi 6 è il numero minimo di persone per cui l'enunciato del problema della festa vale. Nel linguaggio della Sezione 2, questo è $R(3, 3) = 6$.

La colorazione dell'@ex:ram-k5 è l'unica del suo genere, a meno dei nomi dei vertici. Prendi qualsiasi colorazione di $K_5$ senza triangoli monocromatici. Se un vertice avesse tre archi rossi, la dimostrazione del @thm:r33 troverebbe un triangolo monocromatico tra i suoi vicini e sé stesso. Quindi ogni vertice ha al massimo due archi rossi e al massimo due archi blu. Ha quattro archi, quindi ne ha esattamente due di ciascun colore. Allora il grafo rosso è 2-regolare su 5 vertici, quindi è unione di cicli disgiunti. Ogni ciclo ha almeno 3 vertici, e 5 non è la somma di due o più numeri tutti almeno 3. Quindi il grafo rosso è un singolo ciclo di lunghezza 5, e lo stesso vale per il grafo blu.

## Più triangoli

Il @thm:r33 garantisce un triangolo monocromatico. Una colorazione di $K_6$ ne ha in realtà almeno due (@exr:ram-goodman). Per grafi completi più grandi il numero cresce. In ogni colorazione degli archi di $K_n$, i triangoli monocromatici sono almeno circa un quarto del totale. A. W. Goodman trovò il minimo esatto nel 1959 [@goodman1959].

::: check chk:ram-party
1. Colora gli archi di $K_6$ sui vertici $1, \dots, 6$: l'arco $\{i, j\}$ è rosso se $i + j$ è pari. Trova un triangolo monocromatico.
2. Sette persone si incontrano. Dimostra che tre di loro si conoscono tutte a vicenda oppure tre di loro non si conoscono affatto, usando il @thm:r33.
3. Nella colorazione dell'@ex:ram-k5, quanti archi rossi e quanti archi blu incontrano ogni vertice?
:::
