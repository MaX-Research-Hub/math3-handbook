---
title: Il teorema di Rice
source: content/F5-computability/07-reductions/03-rice-theorem.md
source_hash: "a1955fdb"
translator: agent
reviewed_by: ""
---

Gli insiemi della @sec:rice-programs riguardano la funzione calcolata da un programma, non il suo testo. Questi insiemi hanno un nome, e il **teorema di Rice** afferma che nessuno di essi è decidibile, a parte due casi banali.

::: definition def:rice-index-set (Insieme di indici)
Un insieme $A \subseteq \mathbb{N}$ è un **insieme di indici** se per ogni $a$ e $b$, $a \in A$ e $\varphi_a = \varphi_b$ implicano $b \in A$. Equivalentemente, $A = \{ e : \varphi_e \in \mathcal{C} \}$ per un insieme $\mathcal{C}$ di funzioni parziali calcolabili di un argomento. L'insieme di indici è *banale* se è $\emptyset$ o $\mathbb{N}$.
:::

::: lean def:rice-index-set
:::

$\mathrm{Tot}$, $E$ e $\{ e : \varphi_e(0) \downarrow \}$ sono insiemi di indici. L'insieme dei programmi con al massimo $10$ istruzioni non lo è: per il lemma di riempimento (@prop:halt-padding), un programma con $10$ istruzioni calcola la stessa funzione di uno con $11$.

::: theorem thm:rice-rice (Teorema di Rice)
Un insieme di indici è decidibile solo se è banale. Più precisamente, se $A$ è un insieme di indici con $\emptyset \ne A \ne \mathbb{N}$, allora $K \le_1 A$ oppure $K \le_1 \mathbb{N} \setminus A$.
:::

::: proof
Sia $u$ un indice della funzione che non è definita in nessun punto, per esempio il programma $\mathrm{dec}(0, 1)$, quindi $u = 22$. Supponiamo dapprima che $u \notin A$. Poiché $A \neq \emptyset$, esiste un $a \in A$. Sia $P_c$ il programma con due argomenti che, su $(x, y)$, esegue $\Phi(x, x)$ e poi restituisce $\Phi(a, y)$, e sia $h(x) = s^1_1(c, x)$. Per ogni $y$,
$$ \varphi_{h(x)}(y) \simeq \begin{cases} \varphi_a(y) & \text{se } x \in K, \\ \text{non definito} & \text{se } x \notin K. \end{cases} $$
Quindi $\varphi_{h(x)} = \varphi_a$ se $x \in K$, e $\varphi_{h(x)} = \varphi_u$ se $x \notin K$. Poiché $A$ è un insieme di indici con $a \in A$ e $u \notin A$, ciò dà $x \in K \iff h(x) \in A$. La funzione $h$ è totale, calcolabile e iniettiva, come era $g$, quindi $K \le_1 A$.

Se $u \in A$, allora $u \notin \mathbb{N} \setminus A$. Il complementare è anch'esso un insieme di indici, e non è vuoto poiché $A \neq \mathbb{N}$. Il primo caso applicato a esso dà $K \le_1 \mathbb{N} \setminus A$.

In entrambi i casi la @prop:rice-transitive e la @prop:rice-down mostrano che $A$ non è decidibile, poiché $K$ non lo è.
:::

::: lean thm:rice-rice
:::

La @fig:rice-rice disegna i due programmi. La dimostrazione non usa nulla riguardo a $A$ se non un indice dentro e uno fuori, così risolve ogni domanda sulla funzione in una volta sola. Che $\varphi_e$ sia totale, sia costante, abbia un dominio finito, assuma il valore $7$, sia un polinomio o sia uguale a una data funzione: nessuna di queste proprietà è decidibile a partire da $e$.

::: figure fig:rice-rice {fig=f5-rice-rice width=0.9}
Il programma $P_{h(x)}$ nella dimostrazione del teorema di Rice, con $u \notin A$ e $a \in A$. Il programma esegue dapprima $P_x$ su $x$. Se quell'esecuzione termina, $P_{h(x)}$ prosegue calcolando $\varphi_a$, dove $a \in A$; se non termina, non calcola nulla, come $P_u$. Una procedura di decisione per $A$ distinguerebbe i due casi.
:::

## Che cosa il teorema non afferma

Il teorema di Rice riguarda solo gli insiemi di indici. Le domande sul testo di un programma o sul suo tempo di esecuzione sono spesso decidibili. Che $P_e$ abbia al massimo $10$ istruzioni, che usi il registro $R_5$ e che si fermi su $0$ entro $100$ passi sono tutti problemi decidibili. I primi due leggono il programma, e il terzo lo esegue per $100$ passi.

Il teorema non afferma neppure che ogni insieme di indici non banale sia difficile quanto $K$ e non di più. $\mathrm{Tot}$ è più difficile, come mostra il Capitolo 8, e il Capitolo 10 colloca tali insiemi in una gerarchia. E non si applica nemmeno a un singolo programma alla volta: per ogni $e$ fisso, la domanda se $e \in A$ ha una risposta, e l'insieme $\{ e \}$ è decidibile. L'indecidibilità è un fatto che riguarda una famiglia di domande.

Mathlib dimostra il teorema per i suoi codici come `ComputablePred.rice`. La sua forma `ComputablePred.rice₂` recita: un insieme decidibile $C$ di codici che rispetta l'uguaglianza delle funzioni calcolate contiene ogni codice oppure nessuno. L'@exr:rice-lean lo usa in Lean.

::: check chk:rice-theorem
1. È decidibile $\{ e : \varphi_e(3) = 3 \}$? È decidibile $\{ e : P_e \text{ si ferma su } 3 \text{ entro } 3 \text{ passi} \}$?
2. Nella dimostrazione, che cosa calcola $P_{h(x)}$ quando $x \in K$ e $a = 0$?
3. Sia $A = \{ e : W_e \text{ è finito} \}$. Quale dei due casi della dimostrazione si applica?
:::
