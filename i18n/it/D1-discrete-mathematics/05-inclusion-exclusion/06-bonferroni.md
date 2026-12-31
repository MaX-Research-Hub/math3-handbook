---
title: Disuguaglianze di Bonferroni
source: content/D1-discrete-mathematics/05-inclusion-exclusion/06-bonferroni.md
source_hash: "067e3a72"
translator: agent
reviewed_by: ""
---

La somma del @thm:inclusion-exclusion ha $2^n$ termini. Con venti proprietà si tratta di più di un milione di intersezioni da contare, e spesso la maggior parte di esse è difficile da contare. Questa sezione mostra che la somma può essere interrotta prima e comunque dare una risposta utile: ogni somma parziale è una stima dall'alto o una stima dal basso, e i segni indicano quale.

## Somme parziali

Mantieni la notazione della Sezione 2 e raggruppa i termini dell'@eq:ie-general per numero di indici. Per $0 \le j \le n$ sia
$$ S_j = \sum_{J \subseteq [n], \; \lvert J \rvert = j} \lvert A_J \rvert , $$
quindi $S_0 = \lvert U \rvert$, $S_1 = \lvert A_1 \rvert + \dots + \lvert A_n \rvert$ e $S_2$ è la somma dei numeri di elementi delle intersezioni a due a due. Sia $N_0$ il numero di elementi che non hanno nessuna delle proprietà. Allora il @thm:inclusion-exclusion si scrive
$$ N_0 = S_0 - S_1 + S_2 - \dots + (-1)^n S_n . $$
Che cosa succede se ci si ferma dopo il termine $(-1)^t S_t$? La risposta si basa su un'identità per i coefficienti binomiali.

::: lemma lem:ie-partial-binomial (Somme parziali alternate)
Siano $m \ge 1$ e $t \ge 0$ interi. Allora
$$ \sum_{j=0}^{t} (-1)^j \binom{m}{j} = (-1)^t \binom{m - 1}{t} . $$
:::

::: proof
Per induzione su $t$. Per $t = 0$ entrambi i membri valgono 1. Supponi che l'identità valga per $t$. La regola di Tartaglia dà $\binom{m}{t+1} = \binom{m-1}{t+1} + \binom{m-1}{t}$, quindi
$$ \sum_{j=0}^{t+1} (-1)^j \binom{m}{j} = (-1)^t \binom{m-1}{t} + (-1)^{t+1} \binom{m-1}{t+1} + (-1)^{t+1} \binom{m-1}{t} = (-1)^{t+1} \binom{m-1}{t+1} . $$
Per $t \ge m$ il secondo membro è 0, come deve essere per la somma completa $(1-1)^m$.
:::

::: lean lem:ie-partial-binomial
:::

::: theorem thm:bonferroni (Disuguaglianze di Bonferroni)
Siano $A_1, \dots, A_n$ sottoinsiemi di un insieme finito $U$ e sia $0 \le t \le n$. Allora
$$ N_0 \le \sum_{j=0}^{t} (-1)^j S_j \quad \text{se $t$ è pari,} \qquad N_0 \ge \sum_{j=0}^{t} (-1)^j S_j \quad \text{se $t$ è dispari.} $$
:::

::: proof
Come nella dimostrazione del @thm:inclusion-exclusion, conta quante volte la somma parziale conta ogni elemento $x$. Sia $m$ il numero di proprietà di $x$. Allora $x$ appartiene a $\binom{m}{j}$ degli insiemi $A_J$ con $\lvert J \rvert = j$, quindi aggiunge $\sum_{j=0}^{t} (-1)^j \binom{m}{j}$ alla somma parziale. Se $m = 0$, questo vale 1, come il suo contributo a $N_0$. Se $m \ge 1$, vale $(-1)^t \binom{m-1}{t}$ per il @lem:ie-partial-binomial, mentre $x$ aggiunge 0 a $N_0$. Quindi
$$ \sum_{j=0}^{t} (-1)^j S_j - N_0 = (-1)^t \sum_{x \,:\, m(x) \ge 1} \binom{m(x) - 1}{t} , $$
dove $m(x)$ è il numero di proprietà di $x$. La somma al secondo membro è almeno 0, quindi la differenza ha il segno di $(-1)^t$ oppure è 0.
:::

::: lean thm:bonferroni
:::

La dimostrazione dà qualcosa di più delle disuguaglianze: dà l'errore. L'errore è piccolo quando pochi elementi hanno più di $t$ proprietà, poiché $\binom{m-1}{t} = 0$ per $m \le t$.

## Esempi

Per $t = 1$ il teorema dice $N_0 \ge \lvert U \rvert - \sum_i \lvert A_i \rvert$. Nella forma dell'unione, ciò diventa
$$ \lvert A_1 \cup \dots \cup A_n \rvert \le \lvert A_1 \rvert + \dots + \lvert A_n \rvert , $$
la stima dell’unione. È la prima stima da provare quando un'unione è difficile da contare, e P1 la usa per le probabilità. Per $t = 2$ si ottiene una stima dal basso per l'unione: $\lvert A_1 \cup \dots \cup A_n \rvert \ge S_1 - S_2$.

::: example ex:ie-bonferroni-primes (Nessuno dei numeri 2, 3, 5, 7)
Conta i numeri in $[1000]$ non divisibili per nessuno tra 2, 3, 5 e 7. I quattro primi danno
$$ S_0 = 1000, \quad S_1 = 500 + 333 + 200 + 142 = 1175, \quad S_2 = 166 + 100 + 71 + 66 + 47 + 28 = 478 , $$
$$ S_3 = 33 + 23 + 14 + 9 = 79, \quad S_4 = 4 . $$
Le somme parziali sono $1000$, $-175$, $303$, $224$ e $228$, e l'ultima è il conteggio esatto. La @fig:ie-bonferroni le mostra: stanno alternativamente sopra e sotto il valore esatto, come afferma il @thm:bonferroni.
:::

::: figure fig:ie-bonferroni {fig=d1-bonferroni-bounds width=0.8}
Le somme parziali $\sum_{j \le t} (-1)^j S_j$ per i numeri in $[1000]$ che non sono divisibili per nessuno tra 2, 3, 5, 7. Le somme per $t$ pari (punti pieni) sono stime dall'alto e quelle per $t$ dispari (punti vuoti) sono stime dal basso del conteggio esatto 228, indicato dalla linea tratteggiata.
:::

Le prime stime dell'esempio sono scadenti: $-175$ è una stima dal basso valida, ma non dice niente. Le somme parziali sono utili quando i termini $S_j$ diventano piccoli, come accade per le dismutazioni. Lì $S_j = \binom{n}{j} (n - j)! = n!/j!$, quindi le stime dicono che $D_n / n!$ è compreso tra due somme parziali consecutive di $\sum_k (-1)^k / k!$. Fermarsi a $t = 2$ mostra che al massimo la metà di tutte le permutazioni di $[n]$ sono dismutazioni, e fermarsi a $t = 3$ mostra che almeno un terzo lo è, per ogni $n \ge 3$.

::: example ex:ie-birthdays (Compleanni condivisi, una stima grossolana)
Ognuna di 23 persone scrive una tra 365 date. Quante delle $365^{23}$ liste hanno almeno una coppia di persone con la stessa data? Sia $B_{ab}$ l'insieme delle liste in cui le persone $a$ e $b$ scrivono la stessa data, per ciascuna delle $\binom{23}{2} = 253$ coppie. Ogni $B_{ab}$ ha $365^{22}$ liste, quindi la stima dell’unione dà al massimo $253 \cdot 365^{22}$ liste, cioè $253/365 \approx 0.69$ di tutte le liste. La proporzione esatta, che P1 calcola, è circa $0.51$.
:::

::: check chk:ie-bonferroni
1. Calcola le stime per $t = 1$ e $t = 2$ nell'@ex:ie-none-of-three, e verifica che stiano dalla parte giusta di 26.
2. Usa il @thm:bonferroni con $t = 2$ e $t = 3$ per stimare $D_5 / 5!$, e confronta con $44/120$.
3. Per quali valori di $t$ la somma parziale è uguale a $N_0$ quando nessun elemento ha più di due proprietà?
:::
