---
title: Domande sui programmi
source: content/F5-computability/07-reductions/02-rice-programs.md
source_hash: "39bef584"
translator: agent
reviewed_by: ""
---

Un compilatore trarrebbe vantaggio da un test per sapere se un programma si ferma su ogni ingresso, oppure se due programmi calcolano la stessa funzione. Questa sezione mostra che nessuno di questi test esiste. Entrambe le dimostrazioni usano una stessa famiglia di programmi.

Sia $P_c$ il programma a due ingressi che, su $(e, y)$, esegue $\Phi(e, e)$ e poi restituisce $0$. Sia $g(e) = s^1_1(c, e)$. Allora $P_{g(e)}$ su $y$ esegue $P_e$ su $e$, ignora ciò che restituisce e restituisce $0$. Quindi
$$ \varphi_{g(e)}(y) \simeq \begin{cases} 0 & \text{se } e \in K, \\ \text{non definito} & \text{se } e \notin K, \end{cases} $$ {#eq:rice-g}
per ogni $y$. La funzione $g$ è ricorsiva primitiva e iniettiva (@thm:halt-smn, @exr:halt-smn-length). Trasforma la domanda se $P_e$ si ferma su un ingresso nella domanda se $P_{g(e)}$ si ferma su tutti gli ingressi, o su qualche ingresso.

::: proposition prop:rice-totality (La totalità è indecidibile)
L'insieme $\mathrm{Tot} = \{ e : \varphi_e \text{ è totale} \}$ soddisfa $K \le_1 \mathrm{Tot}$. Quindi $\mathrm{Tot}$ non è decidibile.
:::

::: proof
Per l'@eq:rice-g, $\varphi_{g(e)}$ è totale se $e \in K$ e non è definita in nessun punto se $e \notin K$. Quindi $e \in K \iff g(e) \in \mathrm{Tot}$, e $g$ è una riduzione iniettiva. La @prop:rice-down e il @thm:halt-halting concludono la dimostrazione.
:::

::: lean prop:rice-totality
:::

Questo risponde all'@exr:halt-total-set. Il Capitolo 8 mostra che $\mathrm{Tot}$ è più difficile di $K$: nessuna riduzione va da $\mathrm{Tot}$ a $K$.

::: proposition prop:rice-equivalence (L'equivalenza è indecidibile)
L'insieme $\mathrm{Eq} = \{ \pi(a, b) : \varphi_a = \varphi_b \}$ delle coppie di programmi che calcolano la stessa funzione di un argomento soddisfa $K \le_1 \mathrm{Eq}$. Quindi $\mathrm{Eq}$ non è decidibile.
:::

::: proof
Il programma vuoto $P_0$ si ferma subito con $R_0 = 0$, quindi $\varphi_0$ è la costante $0$. Per l'@eq:rice-g, $\varphi_{g(e)} = \varphi_0$ esattamente quando $e \in K$. Quindi l'applicazione $e \mapsto \pi(g(e), 0)$ riduce $K$ a $\mathrm{Eq}$, ed è iniettiva poiché lo sono $g$ e $\pi$.
:::

::: lean prop:rice-equivalence
:::

Il programma $P_0$ in questa dimostrazione è banale, quindi nemmeno un test «questo programma calcola la costante $0$?» può esistere. Un test di equivalenza risponderebbe a questa domanda con un argomento fissato a $0$.

La stessa $g$ risponde ad altre domande. Per l'@eq:rice-g, $e \in K$ esattamente quando $P_{g(e)}$ si ferma su $0$, esattamente quando $W_{g(e)}$ non è vuoto, ed esattamente quando $\varphi_{g(e)}$ è la costante $0$. Quindi $g$ è una riduzione iniettiva da $K$ a ciascuno degli insiemi
$$ \{ e : \varphi_e(0) \downarrow \}, \qquad \{ e : W_e \neq \emptyset \}, \qquad \{ e : \varphi_e = \varphi_0 \} $$
e nessuno di essi è decidibile. Il primo è l'@exr:halt-zero-input. Per l'insieme $E = \{ e : W_e = \emptyset \}$ dei programmi che non si fermano su nessun ingresso, $g$ dà $e \in K \iff g(e) \notin E$, quindi $K \le_1 \mathbb{N} \setminus E$ e nemmeno $E$ è decidibile.

Ogni dimostrazione aveva la stessa forma: un programma che attende $P_e$ su $e$, e poi si comporta in uno di due modi che differiscono nella proprietà richiesta. La sezione successiva trasforma questo schema in un unico teorema.

::: check chk:rice-programs
1. Usando $g$, scrivi una riduzione iniettiva di $K$ a $\{ e : \varphi_e(7) = 0 \}$.
2. L'insieme $\{ e : P_e \text{ ha al massimo } 10 \text{ istruzioni} \}$ è decidibile?
3. La dimostrazione della @prop:rice-equivalence mostra anche che $\{ \pi(a, b) : W_a = W_b \}$ non è decidibile?
:::
