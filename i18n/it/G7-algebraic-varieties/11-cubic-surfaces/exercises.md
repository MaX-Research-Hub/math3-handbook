---
title: Esercizi
source: content/G7-algebraic-varieties/11-cubic-surfaces/exercises.md
source_hash: "b8f3095b"
translator: agent
reviewed_by: ""
---

Come sempre in questo libro, $k$ è un campo algebricamente chiuso di qualsiasi caratteristica, se l'esercizio non dice altro.

::: exercise exr:cubs-triple-plane {level=1}
Trova tutti i punti singolari della superficie $xyz = w^3$ per $\operatorname{char} k \ne 3$. Quali piani $z = cw$ e $z = cx$ incontrano la superficie in una cubica con un fattore multiplo? Confronta con la @prop:cubs-plane-sections.
:::

::: exercise exr:cubs-clebsch-line {level=1}
Quali tre rette della superficie diagonale di Clebsch passano per il punto $[1 : -1 : 0 : 0 : 0]$? Perché non ce ne sono altre per quel punto?
:::

::: exercise exr:cubs-ten {level=1}
Elenca nella notazione di Schläfli le dieci rette che incontrano $a_1$, e suddividile nei cinque piani tritangenti per $a_1$. Fai lo stesso per $c_{12}$.
:::

::: exercise exr:cubs-fermat-tritangent {level=2}
Sia $\operatorname{char} k \ne 2, 3$. Elenca i $45$ piani tritangenti della superficie di Fermat. In quali di questi le tre rette passano per un punto?
:::

::: exercise exr:cubs-triple-cover {level=2}
Sia $\operatorname{char} k \ne 3$, e sia $f(x, y, z)$ una forma liscia di grado $3$.

1. Dimostra che $w^3 = f(x, y, z)$ è una superficie cubica liscia.
2. Una retta tangente $t$ alla curva $f = 0$ in un punto $p$ è una *tangente di flesso* se $f$ ristretta a $t$ ha uno zero di ordine $3$ in $p$. Dimostra che il piano per $t$ e $[0 : 0 : 0 : 1]$ incontra la superficie in tre rette per un punto.
3. La curva $f = 0$ ha esattamente nove tangenti di flesso. Dimostra che questo segue dal @thm:cubs-27.
:::

::: exercise exr:cubs-third-line {level=2}
Siano $l$ e $m$ due rette di una superficie cubica liscia $S$ che si incontrano. Dimostra che esiste esattamente una retta $n$ di $S$ tale che $l, m, n$ sono le rette di un piano tritangente. Trova $n$ per le coppie $a_1, b_2$ e $a_1, c_{12}$ e $c_{14}, c_{26}$. Dimostra che una retta di $S$ che non incontra né $l$ né $m$ incontra $n$.
:::

::: exercise exr:cubs-skew-pairs {level=2}
Conta ancora le $216$ coppie di rette sghembe per tipo nella notazione di Schläfli. Per quante coppie sghembe $c_{12}$ è una delle cinque trasversali?
:::

::: exercise exr:cubs-forty-five {level=2}
1. Elenca i $45$ piani tritangenti nella notazione di Schläfli, suddivisi in due tipi.
2. Siano $H$ e $H'$ due piani tritangenti senza una retta comune di $S$. Dimostra che ogni retta di $S$ in $H$ incontra esattamente una retta di $S$ in $H'$.
:::

::: exercise exr:cubs-cayley-lines {level=2}
Dimostra che la superficie di Cayley @eq:cubs-cayley contiene esattamente nove rette. Scrivi la sua equazione come $xy(z + w) = -zw(x + y)$ e osserva i fattori su una retta.
:::

::: exercise exr:cubs-three-lines {level=3}
Dimostra la parte 3 della @prop:cubs-three-lines. Cioè, un punto $p$ di una superficie cubica liscia $S$ appartiene a esattamente tre rette di $S$ se e solo se ha molteplicità $3$ nella sezione per il suo piano tangente.
:::

::: exercise exr:cubs-multiple-root {level=3}
Sia $F$ una forma di grado $3$ che è $0$ sulla retta $l$. Sia $p \notin l$ un punto singolare di $F$, cioè un punto dove $F$ e le sue derivate sono $0$.

1. Dimostra che $\Delta = 0$, oppure che il piano per $l$ e $p$ è uno zero multiplo di $\Delta$.
2. Calcola $\Delta$ per la superficie di Cayley e la retta $x + y = z + w = 0$.
3. Dimostra che $\Delta = 0$ si verifica per un cono su una curva cubica.
:::

::: exercise exr:cubs-seventy-two {level=3}
Trova tutte le sestuple nella notazione di Schläfli, e suddividile secondo il numero delle rette $a_i$. Poi elenca le $36$ bisestuple.
:::

::: exercise exr:cubs-four-parameters {level=3}
1. Sia $S$ una superficie cubica liscia. Dimostra che solo un numero finito di applicazioni proiettive di $\mathbb{P}^3$ manda $S$ in sé.
2. Le superfici cubiche sono i punti di un $\mathbb{P}^{19}$, e quelle lisce formano un sottoinsieme aperto $U$. Dimostra che le superfici che si ottengono da un dato $S$ con applicazioni proiettive formano un insieme la cui chiusura ha dimensione $15$. In questo senso le superfici cubiche lisce dipendono da $19 - 15 = 4$ parametri.
3. Trova di nuovo il numero $4$ a partire da sei punti del piano.
:::

::: exercise exr:cubs-fermat-group {level=3}
Supponi $\operatorname{char} k \ne 3$. Dimostra che le permutazioni delle coordinate e le moltiplicazioni delle coordinate per le radici cubiche di $1$ formano un gruppo di $648$ applicazioni proiettive che mandano la superficie di Fermat in se stessa. Dimostra che porta ogni retta in ogni altra delle $27$. Quanti suoi elementi fissano una retta data?
:::

::: exercise exr:cubs-real-lines {level=4 source=segre1942}
Sia $S$ una superficie cubica liscia a coefficienti reali. La coniugazione complessa dà una simmetria $\tau$ della configurazione con $\tau^2 = 1$.

1. Dimostra che $S$ ha una retta reale $l$.
2. La coniugazione permuta i cinque piani tritangenti per $l$. Sia $t$ il numero delle coppie di piani che scambia. Sia $n$ il numero dei piani reali le cui due altre rette sono scambiate. Esprimi il numero delle rette reali che incontrano $l$ con $t$ e $n$.
3. Ognuna delle $16$ rette che non incontrano $l$ incontra esattamente una delle altre due rette in ognuno dei cinque piani. Dimostra che due di queste scelte di cinque rette differiscono sempre per un numero pari di piani, e che tutte le $16$ scelte che differiscono da una di queste per un numero pari di piani si ottengono.
4. Concludi che $S$ ha $27$, $15$, $7$ oppure $3$ rette reali.
:::

::: exercise exr:cubs-monodromy {level=4 source=harris1979}
Considera l'insieme $M$ di tutte le coppie formate da una superficie cubica liscia $S$ e una sestupla ordinata $(l_1, \dots, l_6)$ di sue rette.

1. Dimostra che ogni sestupla ordinata è formata dalle rette $a_1, \dots, a_6$ per un'opportuna applicazione $S \to \mathbb{P}^2$ come nel @thm:cubs-six-points.
2. Sia $V$ l'insieme aperto delle sestuple di punti in posizione generale per le cubiche in $(\mathbb{P}^2)^6$. Dimostra che $V$ è ricoperto da aperti $V'$ sui quali le cubiche per i sei punti hanno una base data da polinomi. Concludi che $M$ è unione di immagini delle varietà irriducibili $V' \times \mathrm{GL}_4(k)$.
3. Un cammino chiuso nello spazio delle superfici cubiche complesse lisce sposta le $27$ rette e dà una simmetria. Usa il fatto che una varietà complessa irriducibile è connessa, anche senza un sottoinsieme chiuso proprio. Concludi che tutte le $51840$ simmetrie vengono da cammini di questo tipo.
:::

::: exercise exr:cubs-random {level=2 compute=true}
Scegli $1000$ forme casuali di grado $3$ su $\mathbb{F}_7$ che sono lisce sulla chiusura algebrica. Conta le rette su $\mathbb{F}_7$ di ogni superficie. Quali numeri compaiono, e qual è il loro valore medio? Per verificare la liscezza, mostra prima che $F$ è liscia se i prodotti delle sue quattro derivate per tutti i monomi di grado $3$ generano lo spazio delle forme di grado $5$.
:::

::: exercise exr:cubs-lean {level=1 lean=true}
I punti $[-\zeta y : y : -\eta w : w]$ con $\zeta^3 = \eta^3 = 1$ formano una delle rette dell'@eq:cubs-fermat-lines. Dimostra in Lean che appartengono alla superficie di Fermat.

```lean
import Mathlib.Tactic.LinearCombination
import Mathlib.Algebra.Field.Basic

example {K : Type*} [Field K] (ζ η y w : K) (h : ζ ^ 3 = 1) (h' : η ^ 3 = 1) :
    (-(ζ * y)) ^ 3 + y ^ 3 + (-(η * w)) ^ 3 + w ^ 3 = 0 := by
  sorry
```
:::

## Approfondimenti

- Spiega a un amico perché un triangolo piano di rette basta per trovare il numero $27$.
- Discuti con il tuo gruppo: perché il teorema richiede superfici lisce, un campo algebricamente chiuso e lo spazio proiettivo? Dai un esempio per ognuno.
- Spiega l'idea principale con parole tue: come sei punti del piano danno una superficie nello spazio con $27$ rette?
- Progetto: costruisci un modello della superficie diagonale di Clebsch con le sue $27$ rette, su carta, su uno schermo o con una stampante 3D. Segna i dieci punti di Eckardt.
