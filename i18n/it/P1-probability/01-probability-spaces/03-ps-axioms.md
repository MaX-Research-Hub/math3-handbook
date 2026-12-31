---
title: Le σ-algebre e gli assiomi di Kolmogorov
source: content/P1-probability/01-probability-spaces/03-ps-axioms.md
source_hash: "05539d4d"
translator: agent
reviewed_by: ""
---

Supponi di conoscere la probabilità dell'evento $A$ «il dardo cade nella metà sinistra». Allora vogliamo anche la probabilità di «non cade nella metà sinistra», il complementare $A^c$. Se conosciamo le probabilità degli eventi «la prima testa esce al lancio $n$» per ogni $n$, allora vogliamo la probabilità della loro unione «prima o poi esce testa». Quindi la famiglia degli eventi deve contenere il complementare di ogni evento e l'unione di ogni successione di eventi. Questa è la definizione.

::: definition def:sigma-algebra (σ-algebra)
Sia $\Omega$ un insieme. Una famiglia $\mathcal{F}$ di sottoinsiemi di $\Omega$ è una **σ-algebra** su $\Omega$ se

1. $\Omega \in \mathcal{F}$;
2. se $A \in \mathcal{F}$, allora $A^c \in \mathcal{F}$;
3. se $A_1, A_2, A_3, \ldots \in \mathcal{F}$, allora $\bigcup_{n=1}^{\infty} A_n \in \mathcal{F}$.

La coppia $(\Omega, \mathcal{F})$ è allora uno **spazio misurabile**.
:::

::: lean def:sigma-algebra
:::

La lettera σ (sigma) sta per «somma», un nome antico dell'unione, e ricorda che la regola 3 riguarda una quantità numerabile di insiemi. Una σ-algebra è chiusa rispetto alle altre operazioni che ci servono, come mostra la prossima proposizione.

::: proposition prop:ps-sigma-closed (Che cosa contiene una σ-algebra)
Sia $\mathcal{F}$ una σ-algebra su $\Omega$, e siano $A, B, A_1, A_2, \ldots \in \mathcal{F}$. Allora

1. $\varnothing \in \mathcal{F}$;
2. $A \cup B \in \mathcal{F}$, e $A_1 \cup \cdots \cup A_n \in \mathcal{F}$ per ogni $n$;
3. $\bigcap_{n=1}^{\infty} A_n \in \mathcal{F}$, e $A \cap B \in \mathcal{F}$;
4. $A \setminus B \in \mathcal{F}$.
:::

::: proof
1. $\varnothing = \Omega^c$, e $\Omega \in \mathcal{F}$ per la regola 1, quindi $\varnothing \in \mathcal{F}$ per la regola 2.
2. Poni $A_1 = A$, $A_2 = B$ e $A_k = \varnothing$ per $k \ge 3$. Tutti questi insiemi stanno in $\mathcal{F}$, e la loro unione è $A \cup B$, quindi $A \cup B \in \mathcal{F}$ per la regola 3. Per $n$ insiemi, poni $A_k = \varnothing$ per $k > n$ nello stesso modo.
3. Per le leggi di De Morgan per famiglie (@prop:sets-de-morgan-families), $\bigcap_n A_n = \left(\bigcup_n A_n^c\right)^c$. Ogni $A_n^c$ sta in $\mathcal{F}$ per la regola 2, la loro unione per la regola 3, e il suo complementare per la regola 2. Per due insiemi, usa la successione $A, B, \Omega, \Omega, \ldots$.
4. $A \setminus B = A \cap B^c$, che sta in $\mathcal{F}$ per la regola 2 e la parte 3.
:::

::: lean prop:ps-sigma-closed
:::

Quindi dentro una σ-algebra possiamo prendere complementari, unioni finite e numerabili, intersezioni finite e numerabili e differenze, quante volte vogliamo, e non usciamo mai dalla famiglia.

::: example ex:ps-sigma-examples (σ-algebre)
1. La famiglia $\{\varnothing, \Omega\}$ è una σ-algebra, la più piccola su $\Omega$. Conosce solo il fatto che «succede qualcosa».
2. L'[[power-set|insieme delle parti]] $\mathcal{P}(\Omega)$, la famiglia di tutti i sottoinsiemi, è una σ-algebra, la più grande su $\Omega$.
3. Per ogni $A \subseteq \Omega$, la famiglia $\{\varnothing, A, A^c, \Omega\}$ è una σ-algebra. Il complementare di ogni elemento è un elemento, e ogni unione di elementi è uno dei quattro insiemi.
4. Su $\Omega = \mathbb{N}$, la famiglia degli insiemi $A$ tali che $A$ o $A^c$ è finito è chiusa rispetto ai complementari e alle unioni finite. Non è una σ-algebra: contiene ogni $\{2n\}$, ma non l'unione $\{0, 2, 4, \ldots\}$ di questi insiemi, poiché quest'insieme e il suo complementare sono tutti e due infiniti.
:::

Un controesempio su un insieme piccolo: su $\Omega = \{1, 2, 3\}$, la famiglia $\{\varnothing, \{1\}, \{2\}, \Omega\}$ non è una σ-algebra. Il complementare di $\{1\}$ è $\{2, 3\}$, che manca. Se aggiungiamo i complementari e le unioni mancanti, otteniamo $\{\varnothing, \{1\}, \{2\}, \{3\}, \{1, 2\}, \{1, 3\}, \{2, 3\}, \Omega\}$, che è tutto $\mathcal{P}(\Omega)$.

## La σ-algebra generata da una famiglia

L'ultimo esempio mostra un metodo. Partiamo da alcuni insiemi che vogliamo siano eventi, e aggiungiamo tutti gli insiemi che le regole impongono. Il risultato è la più piccola σ-algebra che contiene gli insiemi dati.

::: proposition prop:ps-generated (La σ-algebra generata)
Sia $\mathcal{C}$ una famiglia di sottoinsiemi di $\Omega$. L'intersezione di tutte le σ-algebre su $\Omega$ che contengono $\mathcal{C}$ è una σ-algebra. La scriviamo $\sigma(\mathcal{C})$ e la chiamiamo la σ-algebra generata da $\mathcal{C}$. Contiene $\mathcal{C}$, e sta dentro ogni σ-algebra che contiene $\mathcal{C}$.
:::

::: proof
Esiste almeno una σ-algebra che contiene $\mathcal{C}$, cioè $\mathcal{P}(\Omega)$, quindi l'intersezione riguarda una famiglia non vuota. Chiamiamo l'intersezione $\mathcal{G}$: un insieme sta in $\mathcal{G}$ quando sta in ogni σ-algebra $\mathcal{F}$ con $\mathcal{C} \subseteq \mathcal{F}$. Ogni di queste $\mathcal{F}$ contiene $\Omega$, quindi $\Omega \in \mathcal{G}$. Se $A \in \mathcal{G}$, allora $A$ sta in ogni $\mathcal{F}$ di questo tipo, quindi anche $A^c$ sta in ognuna, e $A^c \in \mathcal{G}$. Per le unioni numerabili si ragiona nello stesso modo. Quindi $\mathcal{G}$ è una σ-algebra. Ogni di queste $\mathcal{F}$ contiene $\mathcal{C}$, quindi $\mathcal{G}$ contiene $\mathcal{C}$. E $\mathcal{G} \subseteq \mathcal{F}$ per ogni $\mathcal{F}$ di questo tipo, per la definizione di intersezione.
:::

::: lean prop:ps-generated
:::

::: example ex:ps-generated-two (La σ-algebra di due eventi)
Siano $A$ e $B$ due sottoinsiemi di $\Omega$ in posizione generale. Dividono $\Omega$ in quattro pezzi, gli atomi $A \cap B$, $A \cap B^c$, $A^c \cap B$ e $A^c \cap B^c$, come nella @fig:ps-sigma-algebra (a). Ogni atomo sta in $\sigma(\{A, B\})$, per la @prop:ps-sigma-closed. Ci sta anche ogni unione di atomi. Queste unioni sono $2^4 = 16$, una per ogni scelta di atomi, e il riquadro (b) le mostra tutte. Questi 16 insiemi sono chiusi rispetto ai complementari e alle unioni: il complementare di un'unione di atomi è l'unione degli atomi rimasti. Quindi $\sigma(\{A, B\})$ ha esattamente 16 elementi. L'@exr:ps-generated-partition tratta il caso di $k$ atomi nello stesso modo.
:::

::: figure fig:ps-sigma-algebra {fig=p1-sigma-algebra width=1.0}
La σ-algebra generata da due eventi. (a) Gli eventi $A$ (sinistra) e $B$ (destra) dividono $\Omega$ in quattro atomi. (b) I 16 elementi di $\sigma(\{A, B\})$: ognuno è un'unione di atomi, colorata in grigio. Il primo è $\varnothing$ e l'ultimo è $\Omega$.
:::

Su $\mathbb{R}$ la σ-algebra più usata è quella generata dagli intervalli. È la σ-algebra dei boreliani, $\mathcal{B}(\mathbb{R})$, e su un intervallo $[a, b]$ è generata dai sottointervalli di $[a, b]$. Contiene ogni intervallo, ogni insieme aperto, ogni insieme chiuso e ogni insieme numerabile, e tutti gli insiemi che incontrerai in questo libro. La @sec:ps-vitali mostra che non contiene tutti i sottoinsiemi.

## Eventi e probabilità

::: definition def:event-general (Evento)
Sia $(\Omega, \mathcal{F})$ uno spazio misurabile. Un **evento** è un elemento di $\mathcal{F}$.
:::

::: lean def:event-general
:::

Quindi un evento non è un sottoinsieme arbitrario di $\Omega$. È un sottoinsieme che il modello è in grado di misurare. In un modello finito prendiamo $\mathcal{F} = \mathcal{P}(\Omega)$ e ogni sottoinsieme è un evento, come nel corso di matematica discreta.

::: definition def:probability-space (Spazio di probabilità)
Sia $(\Omega, \mathcal{F})$ uno spazio misurabile. Una **misura di probabilità** su $(\Omega, \mathcal{F})$ è una funzione $\mathbb{P} : \mathcal{F} \to [0, 1]$ tale che

1. $\mathbb{P}(\Omega) = 1$;
2. (additività numerabile) se $A_1, A_2, A_3, \ldots \in \mathcal{F}$ sono a due a due disgiunti, allora
$$ \mathbb{P}\left(\bigcup_{n=1}^{\infty} A_n\right) = \sum_{n=1}^{\infty} \mathbb{P}(A_n) . $$

La terna $(\Omega, \mathcal{F}, \mathbb{P})$ è allora uno **spazio di probabilità**.
:::

::: lean def:probability-space
:::

A due a due disgiunti significa $A_i \cap A_j = \varnothing$ per ogni $i \ne j$. I valori di $\mathbb{P}$ appartengono a $[0, 1]$, quindi la [[series|serie]] a destra ha termini non negativi. Le sue somme parziali sono limitate superiormente da 1, come vedremo tra poco, quindi converge per la @prop:ser-nonneg-bounded. La sua somma non dipende dall'ordine degli insiemi, per la @prop:ser-rearrange-absolute, ed è giusto così, perché nemmeno un'unione dipende dall'ordine.

Questi sono gli assiomi di Kolmogorov, del 1933 [@kolmogorov1933]. Non dicono niente su che cosa la probabilità «sia»: una frequenza in molte prove, un grado di fiducia o una simmetria dell'esperimento. Fissano solo le regole. Ogni interpretazione deve rispettarli, e tutti i teoremi di questo libro ne sono conseguenze.

::: proposition prop:ps-finite-additivity (L'insieme vuoto e l'additività finita)
Sia $(\Omega, \mathcal{F}, \mathbb{P})$ uno spazio di probabilità. Allora $\mathbb{P}(\varnothing) = 0$. Se $A_1, \ldots, A_n \in \mathcal{F}$ sono a due a due disgiunti, allora $\mathbb{P}(A_1 \cup \cdots \cup A_n) = \mathbb{P}(A_1) + \cdots + \mathbb{P}(A_n)$.
:::

::: proof
Sia $c = \mathbb{P}(\varnothing)$. Gli insiemi $\varnothing, \varnothing, \varnothing, \ldots$ sono a due a due disgiunti, poiché $\varnothing \cap \varnothing = \varnothing$, e la loro unione è $\varnothing$. L'additività numerabile dà $c = c + c + c + \cdots$. Le somme parziali $nc$ del secondo membro convergono a $c$. Convergono solo quando $c = 0$, quindi $\mathbb{P}(\varnothing) = 0$.

Per un numero finito di insiemi, poni $A_k = \varnothing$ per $k > n$. La successione $A_1, A_2, \ldots$ è a due a due disgiunta, e la sua unione è $A_1 \cup \cdots \cup A_n$. L'additività numerabile dà la somma $\mathbb{P}(A_1) + \cdots + \mathbb{P}(A_n) + 0 + 0 + \cdots$, che è la somma finita.
:::

::: lean prop:ps-finite-additivity
:::

Ora possiamo verificare che il modello finito del corso di matematica discreta rientra nel nuovo schema.

::: proposition prop:finite-space-is-probability-space (Gli spazi finiti sono spazi di probabilità)
Sia $\Omega$ un insieme finito e sia $p : \Omega \to [0, \infty)$ un sistema di pesi con $\sum_{\omega \in \Omega} p(\omega) = 1$. Per $A \subseteq \Omega$ poni $\mathbb{P}(A) = \sum_{\omega \in A} p(\omega)$. Allora $(\Omega, \mathcal{P}(\Omega), \mathbb{P})$ è uno spazio di probabilità.
:::

::: proof
$\mathcal{P}(\Omega)$ è una σ-algebra per l'@ex:ps-sigma-examples. Per ogni $A$, $0 \le \mathbb{P}(A) \le \sum_{\omega \in \Omega} p(\omega) = 1$, poiché i pesi sono non negativi. Inoltre $\mathbb{P}(\Omega) = 1$.

Per l'additività numerabile, siano $A_1, A_2, \ldots$ sottoinsiemi di $\Omega$ a due a due disgiunti, con unione $A$. Poiché $\Omega$ è finito e gli insiemi sono disgiunti, solo un numero finito di essi è non vuoto. Supponiamo che siano tra $A_1, \ldots, A_m$. Allora $A = A_1 \cup \cdots \cup A_m$, e ogni esito di $A$ sta in esattamente un $A_k$. Quindi la somma su $A$ si spezza:
$$ \mathbb{P}(A) = \sum_{\omega \in A} p(\omega) = \sum_{k=1}^{m} \sum_{\omega \in A_k} p(\omega) = \sum_{k=1}^{m} \mathbb{P}(A_k) . $$
I termini con $k > m$ sono $\mathbb{P}(\varnothing) = 0$, quindi la somma numerabile è la stessa somma finita.
:::

::: lean prop:finite-space-is-probability-space
:::

::: example ex:ps-two-dice-space (Due dadi come spazio di probabilità)
Per i due dadi, $\Omega = \{1, \ldots, 6\}^2$, $\mathcal{F} = \mathcal{P}(\Omega)$, che ha $2^{36}$ elementi, e $p(\omega) = \frac{1}{36}$ per ogni $\omega$. Per la @prop:finite-space-is-probability-space questo è uno spazio di probabilità. Se ci interessa solo se la somma è 7, possiamo anche usare la σ-algebra $\{\varnothing, A, A^c, \Omega\}$ con $\mathbb{P}(A) = \frac16$ e $\mathbb{P}(A^c) = \frac56$. Questo è uno spazio di probabilità più piccolo sullo stesso $\Omega$: non può rispondere alla domanda «il dado rosso è un 6?», poiché $B$ non è uno dei suoi eventi.
:::

::: pitfall pit:ps-finite-additivity-not-enough (Due insiemi non bastano)
Una funzione con $\mathbb{P}(\Omega) = 1$ e $\mathbb{P}(A \cup B) = \mathbb{P}(A) + \mathbb{P}(B)$ per $A$ e $B$ disgiunti non è sempre una misura di probabilità. Su $\mathbb{N}$ con la famiglia dell'@ex:ps-sigma-examples (4), poni $\mathbb{P}(A) = 0$ quando $A$ è finito e $\mathbb{P}(A) = 1$ quando $A^c$ è finito. Questa funzione è finitamente additiva. Ma $\mathbb{N}$ è l'unione degli insiemi disgiunti $\{n\}$, quindi l'additività numerabile darebbe $1 = 0 + 0 + \cdots = 0$. La regola per una quantità numerabile di insiemi è davvero una condizione in più.
:::

::: check chk:ps-axioms
1. Su $\Omega = \{1, 2, 3, 4\}$, trova la più piccola σ-algebra che contiene $\{1\}$ e $\{2\}$. Quanti elementi ha?
2. La famiglia dei sottoinsiemi finiti di $\mathbb{N}$ è una σ-algebra su $\mathbb{N}$? Perché?
3. Su $\Omega = \{a, b, c\}$, la funzione con $\mathbb{P}(\{a\}) = 0.5$, $\mathbb{P}(\{b\}) = 0.3$ e $\mathbb{P}(\{c\}) = 0.3$, estesa per additività, è una misura di probabilità?
:::
