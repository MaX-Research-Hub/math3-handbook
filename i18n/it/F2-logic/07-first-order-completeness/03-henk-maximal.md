---
title: Teorie di Henkin massimali
source: content/F2-logic/07-first-order-completeness/03-henk-maximal.md
source_hash: "40470f9c"
translator: agent
reviewed_by: ""
---

Il secondo passo del piano ripete il lemma di Lindenbaum del Capitolo 4 per gli enunciati di $\mathcal{L}^{+}$. Ci servono una lista degli enunciati, la nozione di massimalità al primo ordine e le proprietà che ne seguono, ora con due punti sui quantificatori.

## Gli enunciati del linguaggio dei testimoni sono numerabili

::: lemma lem:henk-formulas-countable (Il linguaggio dei testimoni è numerabile)
Sia $\mathcal{L}$ numerabile. Allora $\mathcal{L}^{+}$ è numerabile, e lo è anche l'insieme degli enunciati di $\mathcal{L}^{+}$. Esiste quindi una lista $\sigma_0, \sigma_1, \sigma_2, \dots$ in cui compare ogni enunciato di $\mathcal{L}^{+}$.
:::

::: proof
Poiché $\mathcal{L}$ è numerabile, esiste un'applicazione iniettiva $e$ dai simboli logici e dai simboli di $\mathcal{L}$ a $\mathbb{N}$. Definiamo un'applicazione $e^{+}$ sui simboli di $\mathcal{L}^{+}$ per ricorsione sugli stadi. Un simbolo vecchio $s$ riceve $e^{+}(s) = 2 e(s)$. Una stringa $s_1 \cdots s_k$ di simboli di $\mathcal{L}_n$ riceve il numero $\gamma(e^{+}(s_1), \dots, e^{+}(s_k))$, dove $\gamma$ è l'applicazione iniettiva della @prop:card-finite-sequences, e scriviamo $\langle \sigma \rangle$ per il numero della stringa $\sigma$. Il testimone $c_\sigma$ di un enunciato $\sigma$ di $\mathcal{L}_n$ riceve $e^{+}(c_\sigma) = 2 \langle \sigma \rangle + 1$. Per induzione su $n$, $e^{+}$ è iniettiva sui simboli di $\mathcal{L}_n$, quindi $\sigma \mapsto \langle \sigma \rangle$ è iniettiva sulle stringhe di $\mathcal{L}_n$. Allora $e^{+}$ è iniettiva su $\mathcal{L}_{n + 1}$, poiché i numeri pari e dispari non si sovrappongono. Quindi $e^{+}$ è iniettiva su $\mathcal{L}^{+}$ e $\mathcal{L}^{+}$ è numerabile. Anche l'applicazione $\sigma \mapsto \langle \sigma \rangle$ sugli enunciati di $\mathcal{L}^{+}$ è iniettiva, quindi l'insieme degli enunciati è numerabile. È infinito, perché contiene $c = c$ per ognuno degli infiniti testimoni $c$.
:::

La dimostrazione non fa scelte: il numero di ogni simbolo di $\mathcal{L}^{+}$ è dato da una formula. Questo è importante per la @sec:henk-consequences, dove un programma deve elencare gli enunciati.

## Teorie coerenti massimali con testimoni

::: definition def:henk-henkin-theory (Teoria coerente massimale e teoria di Henkin)
Sia $T$ una teoria in un linguaggio $\mathcal{L}'$. Allora $T$ è una *teoria coerente massimale* se $T$ è coerente e, per ogni enunciato $\sigma$ di $\mathcal{L}'$ con $\sigma \notin T$, la teoria $T \cup \{\sigma\}$ è incoerente. Una teoria $T$ in $\mathcal{L}'$ è una **teoria di Henkin** se, per ogni enunciato $\exists x \, \varphi$ di $\mathcal{L}'$, esiste un simbolo di costante $c$ di $\mathcal{L}'$ tale che $T \vdash \exists x \, \varphi \to \varphi[c/x]$.
:::

::: lean def:henk-henkin-theory
:::

Per ogni teoria $T$ in $\mathcal{L}$, la teoria $T \cup W$ in $\mathcal{L}^{+}$ è una teoria di Henkin, poiché ogni enunciato $\exists x \, \varphi$ di $\mathcal{L}^{+}$ ha il suo assioma del testimone in $W$. Ogni teoria più grande in $\mathcal{L}^{+}$ è pure una teoria di Henkin. La teoria $T$ in $\mathcal{L}$ di solito non lo è: in $\mathcal{L} = \{P\}$ non ci sono affatto costanti.

::: proposition prop:henk-maximal-properties (Proprietà delle teorie di Henkin coerenti massimali)
Sia $T^{*}$ una teoria di Henkin coerente massimale in $\mathcal{L}'$. Per tutti gli enunciati $\sigma$ e $\tau$ di $\mathcal{L}'$, e per ogni formula $\varphi$ di $\mathcal{L}'$ senza variabili libere diverse da $x$:

1. se $T^{*} \vdash \sigma$, allora $\sigma \in T^{*}$;
2. $\bot \notin T^{*}$;
3. esattamente uno tra $\sigma$ e $\neg \sigma$ sta in $T^{*}$;
4. $\sigma \wedge \tau \in T^{*}$ se e solo se $\sigma \in T^{*}$ e $\tau \in T^{*}$;
5. $\sigma \vee \tau \in T^{*}$ se e solo se $\sigma \in T^{*}$ oppure $\tau \in T^{*}$;
6. $\sigma \to \tau \in T^{*}$ se e solo se $\sigma \notin T^{*}$ oppure $\tau \in T^{*}$;
7. $\exists x \, \varphi \in T^{*}$ se e solo se $\varphi[t/x] \in T^{*}$ per qualche termine chiuso $t$;
8. $\forall x \, \varphi \in T^{*}$ se e solo se $\varphi[t/x] \in T^{*}$ per ogni termine chiuso $t$.
:::

::: proof
I punti da 1 a 6 hanno le dimostrazioni della @prop:psc-maximal-properties, con gli enunciati al posto delle formule. Quelle dimostrazioni usano le regole del Capitolo 3, il taglio e i fatti della @prop:psc-consistent-iff, e questi valgono per le teorie (@sec:fnd-theories).

7. Sia $\exists x \, \varphi \in T^{*}$. Poiché $T^{*}$ è una teoria di Henkin, $T^{*} \vdash \exists x \, \varphi \to \varphi[c/x]$ per una costante $c$, quindi ${\to}\mathrm{E}$ dà $T^{*} \vdash \varphi[c/x]$. Per il punto 1, $\varphi[c/x] \in T^{*}$, e $c$ è un termine chiuso. Viceversa, sia $\varphi[t/x] \in T^{*}$ per un termine chiuso $t$. Un termine chiuso è sostituibile per $x$, quindi ${\exists}\mathrm{I}$ dà $T^{*} \vdash \exists x \, \varphi$, e il punto 1 dà $\exists x \, \varphi \in T^{*}$.
8. Se $\forall x \, \varphi \in T^{*}$, allora ${\forall}\mathrm{E}$ con il termine $t$ dà $T^{*} \vdash \varphi[t/x]$, e si applica il punto 1. Viceversa, supponiamo che $\forall x \, \varphi \notin T^{*}$. Per il punto 3, $\neg \forall x \, \varphi \in T^{*}$. Per il punto 1 della @prop:fnd-quantifier-negation e per il punto 1, $\exists x \, \neg \varphi \in T^{*}$. Per il punto 7, $\neg \varphi[t/x] \in T^{*}$ per qualche termine chiuso $t$, poiché $(\neg \varphi)[t/x] = \neg \varphi[t/x]$. Per il punto 3, $\varphi[t/x] \notin T^{*}$.
:::

::: lean prop:henk-maximal-properties
:::

I punti 7 e 8 hanno la forma delle clausole per $\exists$ e $\forall$ nella definizione di soddisfazione, con i termini chiusi al posto degli elementi. I testimoni servono per il punto 7 nel verso da sinistra a destra. Il punto 8 segue allora dal punto 7. Senza testimoni, il punto 7 non vale: in $\mathcal{L} = \{c, P\}$, la teoria $\{\exists x \, P(x), \neg P(c)\}$ è coerente, e ammette un'estensione coerente massimale che contiene $\exists x \, P(x)$ e nessun enunciato $P(t)$ (@exr:henk-no-witness).

## Il lemma di Lindenbaum con testimoni

::: theorem thm:henk-lindenbaum (Lemma di Lindenbaum per le teorie di Henkin)
Sia $\mathcal{L}$ numerabile, e sia $T$ una teoria coerente in $\mathcal{L}$. Esiste allora una teoria di Henkin coerente massimale $T^{*}$ in $\mathcal{L}^{+}$ con $T \cup W \subseteq T^{*}$.
:::

::: proof
Per il @thm:henk-witness-conservative, $T \cup W$ è coerente. Sia $\sigma_0, \sigma_1, \dots$ la lista del @lem:henk-formulas-countable e definiamo per ricorsione le teorie $T_n$ in $\mathcal{L}^{+}$:
$$ T_0 = T \cup W, \qquad T_{n + 1} = \begin{cases} T_n \cup \{\sigma_n\} & \text{se } T_n \cup \{\sigma_n\} \text{ è coerente}, \\ T_n & \text{altrimenti}. \end{cases} $$
Sia $T^{*}$ l'unione di tutte le $T_n$. La dimostrazione del @thm:psc-lindenbaum mostra, parola per parola, che $T^{*}$ è coerente e massimale. Una derivazione di $\bot$ da $T^{*}$ ha un numero finito di ipotesi aperte, quindi stanno tutte in una sola $T_N$. Inoltre un enunciato $\sigma_n \notin T^{*}$ non è stato aggiunto al passo $n$, dunque $T_n \cup \{\sigma_n\} \subseteq T^{*} \cup \{\sigma_n\}$ è incoerente. Poiché $W \subseteq T^{*}$, la teoria $T^{*}$ è una teoria di Henkin.
:::

I testimoni sono tutti presenti fin dall'inizio, quindi la ricorsione è quella del Capitolo 4 senza modifiche. La @fig:henk-enumeration ne segue i primi passi per una teoria piccola.

::: example ex:henk-enumeration (I primi passi della ricorsione)
Sia $\mathcal{L} = \{P\}$ con un simbolo di relazione unario $P$, e sia $T = \{\exists x \, P(x), \exists x \, \neg P(x)\}$. Scriviamo $a$ e $b$ per i testimoni di $\exists x \, P(x)$ e $\exists x \, \neg P(x)$. Da $T \cup W$, ${\to}\mathrm{E}$ dà $P(a)$ e $\neg P(b)$. Supponiamo che la lista degli enunciati di $\mathcal{L}^{+}$ cominci con $a = b$, $P(a)$, $P(b)$, $\forall x \, P(x)$ ed $\exists x \, (x = a)$.

- $a = b$ non viene aggiunto: da $a = b$ e $P(a)$, ${=}\mathrm{E}$ dà $P(b)$, e con $\neg P(b)$ questo dà $\bot$.
- $P(a)$ viene aggiunto, poiché già $T_1 \vdash P(a)$.
- $P(b)$ non viene aggiunto, poiché $T_2 \vdash \neg P(b)$.
- $\forall x \, P(x)$ non viene aggiunto: ${\forall}\mathrm{E}$ con il termine $b$ dà $P(b)$.
- $\exists x \, (x = a)$ viene aggiunto, per ${=}\mathrm{I}$ e ${\exists}\mathrm{I}$. Il suo testimone $d$ è una costante di $\mathcal{L}_2$, e l'assioma del testimone dà $d = a$.

Anche gli enunciati che non vengono aggiunti sono decisi: le loro negazioni arrivano più avanti nella lista, e allora si aggiungono. Nel modello dei termini della sezione successiva, $a$ e $d$ designeranno lo stesso elemento, e $b$ un altro.
:::

::: figure fig:henk-enumeration {fig=f2-henk-enumeration width=0.95}
I primi cinque passi della dimostrazione del @thm:henk-lindenbaum per $T = \{\exists x \, P(x), \exists x \, \neg P(x)\}$. Si parte da $T \cup W$. Ogni enunciato della lista viene aggiunto (segno pieno) o saltato (segno vuoto). Il motivo sta alla sua destra: un enunciato viene saltato quando la teoria costruita finora deriva la sua negazione. Quando entra $\exists x \, (x = a)$, il suo testimone $d$ e l'assioma di $W$ danno $d = a$.
:::

La ricorsione è una definizione, e non è un programma. Per decidere se $T_n \cup \{\sigma_n\}$ è coerente, dovremmo sapere che non esiste alcuna derivazione di $\bot$, e una ricerca tra le derivazioni non può mostrarlo in generale. Quindi $T^{*}$ esiste, ma non possiamo calcolarla in generale. La @sec:henk-consequences torna su questo punto.

::: check chk:henk-maximal
1. Sia $T^{*}$ come nell'@ex:henk-enumeration. È vero che $\exists x \, \neg (x = a) \in T^{*}$? Indica un termine chiuso $t$ con $\neg (t = a) \in T^{*}$.
2. Dimostra che una teoria coerente massimale contiene $\sigma \vee \neg \sigma$ per ogni enunciato $\sigma$, usando il punto 5 della @prop:henk-maximal-properties e il punto 3.
3. Nella dimostrazione del punto 8, quale verso ha usato il fatto che $T^{*}$ è una teoria di Henkin?
:::
