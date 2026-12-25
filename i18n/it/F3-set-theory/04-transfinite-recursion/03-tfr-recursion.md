---
title: Il teorema di ricorsione transfinita
source: content/F3-set-theory/04-transfinite-recursion/03-tfr-recursion.md
source_hash: "532259dd"
translator: agent
reviewed_by: ""
---

Il teorema di ricorsione del Capitolo 2 definisce una funzione su $\omega$ a partire da un valore iniziale e da una regola per il valore successivo. Sugli ordinali vogliamo di più: il valore in $\alpha$ può dipendere da tutti i valori sotto $\alpha$. I valori possono anche essere insiemi arbitrari, quindi la funzione è una classe, e per prima cosa precisiamo questo punto.

## Funzioni di classe

::: definition def:tfr-class-function (Funzione di classe)
Una *funzione di classe* $F$ è data da una formula $\psi(x, y)$, eventualmente con parametri, tale che per ogni $x$ esiste al più un $y$ con $\psi(x, y)$. Il *dominio* di $F$ è la classe degli $x$ per i quali esiste un tale $y$, e $F(x)$ è questo $y$. Diciamo che $F$ è una funzione di classe su una classe $D$ quando il suo dominio è $D$.
:::

::: lean def:tfr-class-function
:::

Il Capitolo 1 ha usato le funzioni di classe nell'assioma di rimpiazzamento (@def:zfc-replacement): per un insieme $A$ nel dominio di $F$, l'immagine $F[A] = \{F(x) : x \in A\}$ è un insieme. Lo stesso assioma dà la restrizione $F \restriction A = \{(x, F(x)) : x \in A\}$, che è un insieme e una funzione nel senso della @def:zrel-function. Una funzione di classe come $x \mapsto \{x\}$ su tutti gli insiemi non è un insieme, poiché il suo dominio non è un insieme.

Per una funzione di classe $F$ sugli ordinali e un ordinale $\alpha$, l'insieme $F \restriction \alpha$ è la funzione che elenca i valori di $F$ sotto $\alpha$. Il teorema di ricorsione dice che possiamo dare $F(\alpha)$ come regola applicata a questo elenco.

## Il teorema

::: theorem thm:tfr-recursion (Ricorsione transfinita)
Sia $G$ una funzione di classe su tutti gli insiemi. Esiste una funzione di classe $F$ sugli ordinali tale che
$$ F(\alpha) = G(F \restriction \alpha) \quad \text{per ogni ordinale } \alpha . $$ {#eq:tfr-recursion}
:::

Il principio che il teorema dà è la **ricorsione transfinita**. Per esempio, sia $G(g)$ l'immagine di $g$ quando $g$ è una funzione, e $\emptyset$ altrimenti. Allora $F(\alpha) = \{F(\beta) : \beta < \alpha\}$, e per il @thm:tfr-induction $F(\alpha) = \alpha$ per ogni $\alpha$.

::: proof
Chiamiamo una funzione $g$ un'*$\alpha$-approssimazione* se il suo dominio è l'ordinale $\alpha$ e $g(\beta) = G(g \restriction \beta)$ per ogni $\beta < \alpha$. È un pezzo di $F$ sotto $\alpha$. Dimostriamo tre affermazioni.

*Affermazione 1: due approssimazioni coincidono dove entrambe sono definite.* Sia $g$ un'$\alpha$-approssimazione e $h$ una $\gamma$-approssimazione, con $\alpha \le \gamma$. Mostriamo che $g(\beta) = h(\beta)$ per $\beta < \alpha$ per induzione, con il @thm:tfr-induction, sul buon ordinamento $\alpha$. Se $g$ e $h$ coincidono sotto $\beta$, allora $g \restriction \beta = h \restriction \beta$, quindi $g(\beta) = G(g \restriction \beta) = G(h \restriction \beta) = h(\beta)$. In particolare, per ogni $\alpha$ esiste al più un'$\alpha$-approssimazione.

*Affermazione 2: per ogni ordinale $\alpha$ esiste un'$\alpha$-approssimazione.* Usiamo il punto 2 del @thm:tfr-induction. Supponiamo che per ogni $\beta < \alpha$ esista una $\beta$-approssimazione $g_\beta$, unica per l'Affermazione 1. La regola $\beta \mapsto g_\beta$ è una funzione di classe sull'insieme $\alpha$, quindi per rimpiazzamento
$$ g = \{(\beta, G(g_\beta)) : \beta < \alpha\} $$
è un insieme, e una funzione con dominio $\alpha$. Sia $\gamma < \beta < \alpha$. Allora $g_\beta \restriction \gamma$ è una $\gamma$-approssimazione, quindi è $g_\gamma$, e $g_\beta(\gamma) = G(g_\beta \restriction \gamma) = G(g_\gamma) = g(\gamma)$. Quindi $g \restriction \beta = g_\beta$, e $g(\beta) = G(g_\beta) = G(g \restriction \beta)$. Quindi $g$ è un'$\alpha$-approssimazione.

*Affermazione 3: la definizione di $F$.* Sia $\psi(\alpha, y)$ la formula: $\alpha$ è un ordinale, ed esiste un'$\alpha$-approssimazione $g$ con $y = G(g)$. Per le Affermazioni 1 e 2 questa definisce una funzione di classe $F$ sugli ordinali, con $F(\alpha) = G(g_\alpha)$. Per $\beta < \alpha$ la funzione $g_\alpha \restriction \beta$ è $g_\beta$, quindi $g_\alpha(\beta) = G(g_\beta) = F(\beta)$. Perciò $F \restriction \alpha = g_\alpha$, e $F(\alpha) = G(F \restriction \alpha)$.
:::

::: lean thm:tfr-recursion
:::

La @fig:tfr-approximations mostra le approssimazioni. Ognuna è una funzione su un ordinale, e una più lunga prolunga ogni altra più breve. Quindi la loro unione è una funzione su tutti gli ordinali, e questa unione è $F$. Ma l'unione di una classe di insiemi è in generale una classe e non un insieme, e la dimostrazione non la forma come insieme. Dà $F$ mediante la formula $\psi$.

::: figure fig:tfr-approximations {fig=f3-tfr-approximations width=0.9}
Le approssimazioni $g_3$, $g_\omega$ e $g_{\omega + 2}$ di una funzione $F$ definita per ricorsione transfinita. L'approssimazione $g_\alpha$ ha un valore in ogni $\beta < \alpha$. Le linee verticali chiare uniscono i valori con lo stesso $\beta$: due approssimazioni coincidono dove entrambe hanno un valore, quindi ogni riga continua le righe sopra di essa. La funzione $F$, a colori, è la loro unione.
:::

## Dove entra il rimpiazzamento

L'Affermazione 2 forma l'insieme $g$ dalle approssimazioni $g_\beta$ per $\beta < \alpha$. Per un successore $\alpha = \delta + 1$ potremmo invece aggiungere una coppia a $g_\delta$. In un limite $\lambda$, però, $g_\lambda$ è l'unione di infinite approssimazioni, e gli assiomi del sistema di Zermelo del 1908 in generale non dimostrano che un insieme le contenga tutte. Il rimpiazzamento dà l'insieme $\{g_\beta : \beta < \lambda\}$, ed è questo il passo senza il quale il teorema non si può ottenere. Il Capitolo 1 ha mostrato un insieme che richiede il rimpiazzamento (@ex:zfc-replacement-tower), e la sua dimostrazione è una ricorsione di questo tipo.

## Unicità

::: proposition prop:tfr-recursion-unique (La soluzione è unica)
Siano $F$ e $F'$ funzioni di classe sugli ordinali con $F(\alpha) = G(F \restriction \alpha)$ e $F'(\alpha) = G(F' \restriction \alpha)$ per ogni ordinale $\alpha$. Allora $F(\alpha) = F'(\alpha)$ per ogni $\alpha$.
:::

::: proof
Per il punto 2 del @thm:tfr-induction. Se $F(\beta) = F'(\beta)$ per ogni $\beta < \alpha$, allora $F \restriction \alpha = F' \restriction \alpha$, quindi $F(\alpha) = G(F \restriction \alpha) = G(F' \restriction \alpha) = F'(\alpha)$.
:::

::: lean prop:tfr-recursion-unique
:::

## Ricorsione su una relazione ben fondata

La stessa dimostrazione funziona su una relazione ben fondata $R$ su un insieme $A$. Un valore $F(x)$ può allora dipendere da $x$ e dai valori nei predecessori di $x$. La restrizione $F \restriction \operatorname{pred}_R(x)$ prende il posto di $F \restriction \alpha$, e la @prop:tfr-well-founded-induction prende il posto del @thm:tfr-induction.

::: theorem thm:tfr-recursion-wf (Ricorsione su una relazione ben fondata)
Sia $R$ una relazione ben fondata su un insieme $A$ e sia $G$ una funzione di classe di due variabili su tutte le coppie di insiemi. Esiste esattamente una funzione $F$ con dominio $A$ tale che
$$ F(x) = G(x, F \restriction \operatorname{pred}_R(x)) \quad \text{per ogni } x \in A . $$
:::

::: lean thm:tfr-recursion-wf
:::

Il rango della @sec:tfr-well-founded è un esempio: $G(x, g)$ è il valore massimo di $g$ più uno, oppure $0$ quando $g$ è vuota. Qui $F$ è un insieme, poiché il suo dominio è l'insieme $A$. Nell'@exr:tfr-recursion-proof scrivi tu la dimostrazione, con approssimazioni definite sui sottoinsiemi di $A$ chiusi verso il basso rispetto a $R$.

::: check chk:tfr-recursion
1. Sia $G(g) = \bigcup \operatorname{ran} g$ per una funzione $g$, e $G(x) = \emptyset$ per ogni altro insieme $x$. Qual è la funzione $F$ del @thm:tfr-recursion?
2. Sia $G(g) = \{\operatorname{ran} g\}$ per una funzione $g$. Calcola $F(0)$, $F(1)$ e $F(2)$.
3. Nell'Affermazione 2 della dimostrazione, quale assioma dà l'insieme $g$? Perché la dimostrazione non può formare l'unione di tutte le approssimazioni?
:::
