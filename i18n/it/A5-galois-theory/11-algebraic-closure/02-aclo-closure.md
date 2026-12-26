---
title: Esistenza e unicità della chiusura algebrica
source: content/A5-galois-theory/11-algebraic-closure/02-aclo-closure.md
source_hash: "d1ae02dc"
translator: agent
reviewed_by: ""
---

Un campo come $\mathbb{F}_p$ o $\mathbb{F}_p(t)$ non è contenuto in nessun campo algebricamente chiuso noto, quindi dobbiamo costruirne uno. Questa sezione lo costruisce e mostra che è unico a meno di isomorfismi.

## Chiusure algebriche

::: definition def:aclo-closure (Chiusura algebrica)
Sia $K$ un campo. Una **chiusura algebrica** di $K$ è un'estensione $L/K$ tale che $L$ è algebrico su $K$ e $L$ è algebricamente chiusa. Scriviamo $\overline{K}$ per una chiusura algebrica di $K$.
:::

::: lean def:aclo-closure
:::

Per la @prop:aclo-qbar-closed, $\overline{\mathbb{Q}}$ è una chiusura algebrica di $\mathbb{Q}$. Il campo $\mathbb{C}$ è una chiusura algebrica di $\mathbb{R}$, poiché $[\mathbb{C} : \mathbb{R}] = 2$, ma non di $\mathbb{Q}$, poiché $\pi$ non è algebrico su $\mathbb{Q}$.

## Costruzione di Artin

Un campo di spezzamento fornisce una radice di un singolo polinomio (@cor:rquo-root-exists). Per ottenere una radice di ogni polinomio in una volta sola, Artin introdusse una variabile per ogni polinomio.

::: theorem thm:aclo-existence (Ogni campo ammette una chiusura algebrica)
Sia $K$ un campo. Allora $K$ ammette una chiusura algebrica.
:::

::: proof
**Passo 1: una radice per ogni polinomio.** Sia $S$ l'insieme dei polinomi monici in $K[x]$ di grado almeno 1. Sia $R = K[x_f : f \in S]$ l'anello dei polinomi con una variabile $x_f$ per ogni $f \in S$, e sia $I$ l'ideale di $R$ generato dagli elementi $f(x_f)$.

Affermiamo che $I \neq R$. Supponiamo che $1 \in I$. Allora
$$ 1 = g_1 f_1(x_{f_1}) + \dots + g_n f_n(x_{f_n}) $$
per opportuni $f_1, \dots, f_n \in S$ e $g_1, \dots, g_n \in R$. Nei $g_i$ compaiono solo un numero finito di variabili. Per il @thm:splf-existence esiste un'estensione finita $F/K$ in cui ogni $f_i$ ha una radice $\alpha_i$. Sostituiamo $\alpha_i$ a $x_{f_i}$ e 0 a ogni altra variabile. Si ottiene un omomorfismo di anelli $R \to F$, che manda ogni $f_i(x_{f_i})$ in $f_i(\alpha_i) = 0$, quindi manda il membro di destra in 0 e quello di sinistra in 1. Ciò è impossibile, dunque $I \neq R$.

Per la @prop:rquo-maximal-exists, $I$ è contenuto in un ideale massimale $\mathfrak{m}$ di $R$. Sia $E_1 = R/\mathfrak{m}$. È un campo, e l'applicazione $K \to E_1$ è iniettiva, poiché lo è ogni omomorfismo di campi. Dunque $E_1$ è un'estensione di $K$. Per ogni $f \in S$ la classe $\bar x_f$ di $x_f$ soddisfa $f(\bar x_f) = 0$, poiché $f(x_f) \in \mathfrak{m}$. Quindi ogni $f \in S$ ha una radice in $E_1$. Il campo $E_1$ è generato su $K$ dagli elementi $\bar x_f$, che sono algebrici, quindi $E_1$ è algebrico su $K$ per il @thm:fext-algebraic-subfield.

**Passo 2: ripetere.** Applichiamo il passo 1 a $E_1$ per ottenere $E_2$, poi a $E_2$ per ottenere $E_3$, e così via. Si ottiene una catena $K \subseteq E_1 \subseteq E_2 \subseteq \cdots$ in cui ogni polinomio di grado almeno 1 su $E_n$ ha una radice in $E_{n+1}$. Sia $E$ l'unione della catena. È un campo, poiché due elementi qualsiasi appartengono a un medesimo $E_n$.

**Passo 3: $E$ è una chiusura algebrica.** Ogni $E_{n+1}$ è algebrico su $E_n$, quindi ogni $E_n$ è algebrico su $K$, per il @thm:fext-algebraic-tower e per induzione. Dunque $E$ è algebrico su $K$. Sia $f \in E[x]$ di grado almeno 1. I suoi coefficienti, essendo in numero finito, appartengono a un opportuno $E_n$, quindi $f$ ha una radice in $E_{n+1} \subseteq E$. Dunque $E$ è algebricamente chiuso.
:::

::: lean thm:aclo-existence
:::

La @fig:aclo-artin illustra il passo 1 per $K = \mathbb{Q}$.

::: figure fig:aclo-artin {fig=a5-aclo-artin width=0.95}
Costruzione di Artin per $K = \mathbb{Q}$. A sinistra: l'anello $R$ ha una variabile $x_f$ per ogni polinomio monico $f$, come $x^2 - 2$, $x^2 + 1$ e $x^3 - x - 1$, e l'ideale $I$ è generato dagli elementi $f(x_f)$. A destra: nel campo $E_1 = R/\mathfrak{m}$ la classe $\bar x_f$ è una radice di $f$, quindi ogni polinomio a coefficienti razionali ha una radice in $E_1$.
:::

L'ideale massimale $\mathfrak{m}$ proviene dal lemma di Zorn, quindi la dimostrazione non descrive $\overline{K}$ in modo concreto. Si può mostrare che $E_1$ è già algebricamente chiuso, ma la dimostrazione è più lunga.

::: pitfall pit:aclo-one-polynomial (Prendere le radici di un polinomio alla volta non basta)
Prendere un campo di spezzamento di un polinomio dopo l'altro funziona per un campo numerabile, i cui polinomi si possono elencare (@exr:aclo-countable-construction). Per un campo come $\mathbb{Q}(t_r : r \in \mathbb{R})$ i polinomi non si possono elencare in una successione, e una catena di campi di spezzamento indicizzata da $\mathbb{N}$ non li raggiunge mai tutti. L'anello $R$ li tratta tutti in una volta sola.
:::

## Estensione delle immersioni

L'unicità deriva da un teorema sulle immersioni. Nel Capitolo 2 abbiamo esteso un isomorfismo da $K$ a $K(\alpha)$ (@thm:splf-extension). Il lemma di Zorn lo estende a ogni estensione algebrica, purché il campo d'arrivo sia algebricamente chiuso.

::: theorem thm:aclo-uniqueness (Estensione delle immersioni e unicità)
Sia $L/K$ un'estensione algebrica, sia $C$ un campo algebricamente chiuso e sia $\sigma \colon K \to C$ un omomorfismo di campi.

1. Esiste un omomorfismo $\tau \colon L \to C$ tale che $\tau(c) = \sigma(c)$ per ogni $c \in K$.
2. Inoltre, se $L$ è algebricamente chiuso e $C$ è algebrico su $\sigma(K)$, allora ogni $\tau$ di questo tipo è un isomorfismo.

In particolare, se $L$ e $L'$ sono due chiusure algebriche di $K$, esiste un isomorfismo $L \to L'$ che è l'identità su $K$.
:::

::: proof
1. Sia $P$ l'insieme delle coppie $(M, \rho)$ con $K \subseteq M \subseteq L$ campo intermedio e $\rho \colon M \to C$ un omomorfismo che estende $\sigma$. Ordiniamo $P$ ponendo $(M, \rho) \leq (M', \rho')$ quando $M \subseteq M'$ e $\rho'$ estende $\rho$. L'insieme $P$ non è vuoto, poiché contiene $(K, \sigma)$. Una catena $(M_i, \rho_i)$ ha una limitazione superiore: l'unione $M$ degli $M_i$ è un campo, e $\rho(a) = \rho_i(a)$ per $a \in M_i$ è un omomorfismo ben definito su di esso. Per il lemma di Zorn (@thm:fld-zorn), $P$ ha un elemento massimale $(M, \rho)$.

Supponiamo che $M \neq L$ e sia $\alpha \in L \setminus M$. Questo elemento è algebrico su $M$, con polinomio minimo $m$. Il polinomio $m^\rho$, ottenuto applicando $\rho$ ai coefficienti di $m$ come nel Capitolo 2, ha una radice $\beta$ in $C$, poiché $C$ è algebricamente chiuso. Per il @thm:splf-extension, $\rho$ si estende a un omomorfismo $M(\alpha) \to C$ con $\alpha \mapsto \beta$. Ciò contraddice la massimalità di $(M, \rho)$. Dunque $M = L$, e $\tau = \rho$.

2. L'immagine $\tau(L)$ è un campo isomorfo a $L$, quindi è algebricamente chiuso. Sia $c \in C$. L'elemento è algebrico su $\sigma(K) \subseteq \tau(L)$, quindi il suo polinomio minimo su $\tau(L)$ ha grado 1 per il @thm:aclo-closed-equiv. Dunque $c \in \tau(L)$ e $\tau$ è suriettiva. Un omomorfismo di campi è iniettivo, quindi $\tau$ è un isomorfismo.

Per l'enunciato finale prendiamo $C = L'$ e sia $\sigma$ l'inclusione $K \to L'$. Il campo $L'$ è algebrico su $K$, quindi si applica il punto 2.
:::

::: lean thm:aclo-uniqueness
:::

L'isomorfismo nel teorema non è unico. Per $K = \mathbb{R}$ e $L = L' = \mathbb{C}$, sia l'identità sia il coniugio complesso sono isomorfismi su $\mathbb{R}$, e $\overline{\mathbb{Q}}$ ha una quantità non numerabile di automorfismi su $\mathbb{Q}$ (@exr:aclo-galois-qbar). Quindi $\overline{K}$ indica una chiusura algebrica solo a meno di un isomorfismo che non fissiamo.

Per il punto 1, ogni estensione algebrica di $K$ si immerge in $\overline{K}$ su $K$, quindi possiamo trattarle tutte come sottocampi di un unico campo.

## La chiusura algebrica di un campo finito

Per $K = \mathbb{F}_p$ la chiusura è descritta dai suoi sottocampi finiti, e lo strumento principale è il @thm:ffld-subfields.

::: proposition prop:aclo-fpbar (La chiusura algebrica di $\mathbb{F}_p$)
Sia $\Omega$ una chiusura algebrica di $\mathbb{F}_p$.

1. Per ogni $m \geq 1$, $\Omega$ ha esattamente un sottocampo con $p^m$ elementi, l'insieme delle radici di $x^{p^m} - x$. Chiamiamolo $\mathbb{F}_{p^m}$.
2. $\mathbb{F}_{p^m} \subseteq \mathbb{F}_{p^n}$ esattamente quando $m \mid n$.
3. $\Omega$ è l'unione della catena $\mathbb{F}_{p^{1!}} \subset \mathbb{F}_{p^{2!}} \subset \mathbb{F}_{p^{3!}} \subset \cdots$.
:::

::: proof
1. Il polinomio $x^{p^m} - x$ si spezza su $\Omega$ e ha derivata $-1$, quindi ha $p^m$ radici distinte, che formano un campo per il @thm:ffld-existence. Ogni sottocampo $F$ con $p^m$ elementi soddisfa $a^{p^m} = a$ per ogni $a \in F$, poiché $F^\times$ ha ordine $p^m - 1$. Dunque $F$ è contenuto nell'insieme delle radici, e i due insiemi hanno la stessa cardinalità.
2. È il @thm:ffld-subfields applicato a $\mathbb{F}_{p^n}$, poiché entrambi i campi sono contenuti in $\Omega$ e ciascuno è l'unico sottocampo con quel numero di elementi.
3. Per il punto 2 i campi formano una catena, poiché $n! \mid (n + 1)!$. Sia $\alpha \in \Omega$. L'elemento è algebrico su $\mathbb{F}_p$, di un certo grado $m$, quindi $\mathbb{F}_p(\alpha)$ ha $p^m$ elementi e coincide con $\mathbb{F}_{p^m}$ per il punto 1. Poiché $m \mid m!$, il punto 2 dà $\alpha \in \mathbb{F}_{p^{m!}}$.
:::

::: lean prop:aclo-fpbar
:::

La @fig:aclo-fpbar mostra la catena del punto 3 e i sottocampi $\mathbb{F}_{p^m}$ per $m \mid 12$.

::: figure fig:aclo-fpbar {fig=a5-aclo-fpbar width=0.95}
A sinistra: la catena $\mathbb{F}_p \subset \mathbb{F}_{p^2} \subset \mathbb{F}_{p^6} \subset \mathbb{F}_{p^{24}} \subset \mathbb{F}_{p^{120}}$ dei campi $\mathbb{F}_{p^{n!}}$, la cui unione è $\overline{\mathbb{F}}_p$. A destra: i sottocampi $\mathbb{F}_{p^m}$ per $m \mid 12$, ordinati per divisibilità. Ciascuno di essi è contenuto in $\mathbb{F}_{p^{24}}$, e quindi nella catena.
:::

La proposizione conta anche gli elementi. Un elemento di $\Omega$ ha grado esattamente 6 su $\mathbb{F}_2$ quando appartiene a $\mathbb{F}_{64}$ ma a nessuno dei sottocampi propri $\mathbb{F}_8$, $\mathbb{F}_4$ e $\mathbb{F}_2$. Poiché $\mathbb{F}_8 \cap \mathbb{F}_4 = \mathbb{F}_2$, ci sono $64 - 8 - 4 + 2 = 54$ elementi di questo tipo. Ogni polinomio irriducibile di grado 6 su $\mathbb{F}_2$ ne ha 6 come radici, quindi ci sono $54/6 = 9$ polinomi irriducibili di grado 6.

Il campo $\Omega$ è numerabile, come unione numerabile di insiemi finiti (@prop:card-countable-union), e i suoi elementi non nulli sono tutti radici dell'unità, poiché ogni $a \in \mathbb{F}_{p^m}$ non nullo soddisfa $a^{p^m - 1} = 1$.

## Verso la teoria di Galois infinita

Il Capitolo 12 studia gli automorfismi di una chiusura algebrica. Per $\Omega = \overline{\mathbb{F}}_p$ l'applicazione di Frobenius $\operatorname{Fr}(a) = a^p$ è un automorfismo di $\Omega$ su $\mathbb{F}_p$, e la sua restrizione a ogni $\mathbb{F}_{p^n}$ genera $\operatorname{Gal}(\mathbb{F}_{p^n}/\mathbb{F}_p)$ (@thm:ffld-galois-cyclic). Ma le potenze di $\operatorname{Fr}$ non sono tutti gli automorfismi di $\Omega$, come mostra il Capitolo 12.

::: check chk:aclo-closure
1. $\mathbb{C}$ è una chiusura algebrica di $\mathbb{Q}(i)$? E $\overline{\mathbb{Q}}$?
2. Nella costruzione di Artin per $K = \mathbb{F}_2$, elenca le variabili dei polinomi monici di grado 1 e 2. Quali classi $\bar x_f$ appartengono a $\mathbb{F}_2$?
3. Trova il più piccolo $n$ tale che $\mathbb{F}_{p^{n!}}$ contenga $\mathbb{F}_{p^{5}}$, $\mathbb{F}_{p^8}$ e $\mathbb{F}_{p^9}$.
:::
