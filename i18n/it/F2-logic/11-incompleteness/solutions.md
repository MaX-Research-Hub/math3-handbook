---
title: Soluzioni
source: content/F2-logic/11-incompleteness/solutions.md
source_hash: "03406a9d"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:inc-numbering
1. La stringa $\neg \neg \bot$ dà $\langle 2, 2, 1 \rangle = 2^3 \cdot 3^3 \cdot 5^2$. La stringa $< 0 \, 0$ dà $\langle 16, 12, 12 \rangle = 2^{17} \cdot 3^{13} \cdot 5^{13}$.
2. No: $7$ lo divide e $5$ no. Sì: $2 \cdot 3 \cdot 5 = \langle 0, 0, 0 \rangle$.
3. Il verificatore deve rispondere anche «no» quando un'ipotesi aperta non appartiene a $T$. Un programma che elenca $T$ stampa ogni assioma dopo un tempo finito, ma non dice mai che un enunciato non è un assioma, quindi il verificatore potrebbe aspettare per sempre.
:::

::: answer chk:inc-beta
1. I moduli sono $3, 5, 7, 9$, e i resti di $100$ sono $1, 0, 2, 1$.
2. La dimostrazione mostra che un primo comune $p$ di $m_i$ e $m_j$ divide $j - i$, quindi $p \leq k$, e richiede che $p$ divida $d = s!$. Questo vale quando $k \leq s$. Con $s < k$ un primo fra $s$ e $k$ può dividere due moduli.
3. La formula è $\exists c \, \exists d \; \bigl( B(c, d, 0, \bar{1}) \wedge \forall i < x \; \exists w < S(c) \; ( B(c, d, i, w) \wedge B(c, d, S(i), w \cdot S(i)) ) \wedge B(c, d, x, y) \bigr)$.
:::

::: answer chk:inc-representable
1. Per il punto 1 della @prop:pa-numerals, $\mathsf{Q} \vdash \bar{n} \cdot \bar{n} = \overline{n^2}$. Con le regole dell'uguaglianza, $\mathsf{Q} \vdash \bar{n} \cdot \bar{n} = y \leftrightarrow y = \overline{n^2}$, e ${\forall}\mathrm{I}$ dà la chiusura universale in $y$.
2. $\mathrm{num}(2) = \langle 13, 13, 12 \rangle = 2^{14} \cdot 3^{14} \cdot 5^{13}$. La stringa $\neg = v_0 \, 0$ dà $m = \langle 2, 9, 17, 12 \rangle = 2^3 \cdot 3^{10} \cdot 5^{18} \cdot 7^{13}$. Il numero $\mathrm{diag}(m)$ appartiene all'enunciato $\neg (\bar{m} = 0)$, che contiene il numerale di questo $m$.
3. Non in generale. La rappresentazione richiede anche $\mathsf{Q} \vdash \neg \varphi(\bar{n})$ per ogni $n \notin R$, e la verità di $\neg \varphi(\bar{n})$ in $\mathfrak{N}$ non dà una dimostrazione in $\mathsf{Q}$.
:::

::: answer chk:inc-diagonal
1. Il punto fisso $\sigma$ soddisfa $\mathsf{Q} \vdash \sigma \leftrightarrow \overline{\ulcorner \sigma \urcorner} = \overline{\ulcorner \sigma \urcorner}$, quindi dice che il suo numero è uguale a sé stesso. $\mathsf{Q}$ lo dimostra, ed è vero in $\mathfrak{N}$.
2. Nella direzione del viceversa si sostituisce il numerale $\overline{\ulcorner \sigma \urcorner}$ a $y$ in $\mathrm{Diag}(\bar{m}, y) \wedge \psi(y)$.
3. Nel passo «$\mathrm{Diag}(\bar{m}, y)$, quindi $y = \overline{\ulcorner \sigma \urcorner}$», che è dentro $\mathsf{Q}$ e quindi deve valere in ogni modello di $\mathsf{Q}$. Se $\mathrm{Diag}$ definisse il grafo solo in $\mathfrak{N}$, il ragionamento darebbe $\mathfrak{N} \models \sigma \leftrightarrow \psi(\overline{\ulcorner \sigma \urcorner})$ e non una derivazione da $\mathsf{Q}$.
:::

::: answer chk:inc-tarski
1. Nel passo da $\mathsf{Q} \vdash \lambda \leftrightarrow \neg \mathrm{True}(\overline{\ulcorner \lambda \urcorner})$ alla verità di questo bicondizionale in $\mathfrak{N}$, per la correttezza.
2. Gli enunciati limitati veri formano un sottoinsieme proprio di $\mathrm{Tr}$. Il teorema dice che l'insieme intero $\mathrm{Tr}$ non è definibile, e un suo sottoinsieme può esserlo.
3. No. L'insieme dei numeri di Gödel degli enunciati è decidibile, quindi una formula $\mathrm{Sent}(y)$ lo definisce. Se $\theta(y)$ definisse $X$, allora $\mathrm{Sent}(y) \wedge \neg \theta(y)$ definirebbe $\mathrm{Tr}$.
:::

::: answer chk:inc-statements
1. Ogni assioma di $\mathsf{PA}$ è vero in $\mathfrak{N}$, quindi $\mathsf{PA}$ è $\omega$-coerente, e il punto 2 si applica.
2. $T$ è vera in $\mathfrak{N}$, poiché $G_{\mathsf{Q}}$ è vero per il punto 1 applicato a $\mathsf{Q}$. Quindi $T$ è $\omega$-coerente, e non decide il proprio enunciato $G_T$, che è costruito da $\mathrm{Prf}_T$ e differisce da $G_{\mathsf{Q}}$.
3. Una teoria incoerente dimostra $\bot$, e da $\bot$ ogni enunciato segue per ${\bot}\mathrm{E}$. L'ipotesi che $T$ sia coerente esclude questo caso in entrambi i teoremi.
:::

::: answer chk:inc-road
1. Il suo linguaggio non ha moltiplicazione, quindi non contiene $\mathsf{Q}$.
2. $\mathfrak{M} \models \neg G_{\mathsf{PA}}$, quindi $\mathfrak{M} \models \mathrm{Prov}_{\mathsf{PA}}(\overline{\ulcorner G_{\mathsf{PA}} \urcorner})$, e un $c$ così esiste. Per il punto 1 del @thm:inc-first, $\mathsf{PA} \nvdash G_{\mathsf{PA}}$, quindi $\mathsf{Q} \vdash \neg \mathrm{Prf}_{\mathsf{PA}}(\bar{n}, \overline{\ulcorner G_{\mathsf{PA}} \urcorner})$ per ogni $n$. Questi enunciati valgono in $\mathfrak{M}$, quindi $c \neq \bar{n}^{\mathfrak{M}}$ per ogni $n$.
3. La dimostrazione del @cor:inc-church parte da un programma che decide $T \vdash \sigma$, e rappresenta direttamente l'insieme dei teoremi. La dimostrazione del @thm:inc-first richiede la formula $\mathrm{Prf}_T$, che rappresenta le derivazioni da $T$, e il verificatore delle derivazioni richiede un insieme di assiomi decidibile.
:::

## Esercizi

::: solution exr:inc-code
1. La stringa $\forall v_0 = v_0 \, v_0$ dà $\langle 7, 17, 9, 17, 17 \rangle = 2^8 \cdot 3^{18} \cdot 5^{10} \cdot 7^{18} \cdot 11^{18}$. La stringa $< 0 \, S \, 0$ dà $\langle 16, 12, 13, 12 \rangle = 2^{17} \cdot 3^{13} \cdot 5^{14} \cdot 7^{13}$. La stringa $(\bot \to \bot)$ dà $\langle 10, 1, 5, 1, 11 \rangle = 2^{11} \cdot 3^2 \cdot 5^6 \cdot 7^2 \cdot 11^{12}$.
2. Gli esponenti danno $\langle 2, 9, 12, 12 \rangle$, la stringa $\neg = 0 \, 0$, che è $\neg (0 = 0)$.
:::

::: solution exr:inc-decode
1. $72 = \langle 2, 1 \rangle$, la formula $\neg \bot$.
2. $100$ non è un codice: $5$ lo divide e $3$ no.
3. $108 = \langle 1, 2 \rangle$ è la stringa $\bot \neg$, che non è una formula.
4. $6 = \langle 0, 0 \rangle$ è un codice, ma nessun simbolo ha numero $0$, quindi non è il numero di una stringa.
5. Il numero è $\langle 9, 17, 12 \rangle$, la stringa $= v_0 \, 0$, che è la formula $x = 0$.
:::

::: solution exr:inc-beta-values
1. I moduli sono $4, 7, 10, 13$, e i resti di $1000$ sono $0, 6, 0, 12$.
2. $763\,101 = 7 \cdot 109\,014 + 3 = 13 \cdot 58\,700 + 1 = 19 \cdot 40\,163 + 4 = 25 \cdot 30\,524 + 1 = 31 \cdot 24\,616 + 5$.
3. Con $d = 0$ ogni modulo è $1$, e ogni resto modulo $1$ è $0$.
:::

::: solution exr:inc-injective
1. Entrambi i codici sono $2^1 = 2^1 \cdot 3^0$.
2. Se ogni elemento è almeno $1$, allora ciascuno di $p_1, \dots, p_k$ divide il codice, quindi $k$ è l'indice del più grande primo che lo divide, e gli elementi sono dati dagli esponenti. Il numero di ogni simbolo è almeno $1$.
3. Se l'ultimo elemento non è $0$, allora $p_k$ divide il codice ed è il più grande primo che lo divide. Quindi $k$ è determinato, e gli elementi sono dati dagli esponenti. L'ultimo elemento di un codice di derivazione è il numero di una formula o di una premessa, quindi è almeno $2$. Per induzione sull'albero, i codici determinano ancora le derivazioni.
:::

::: solution exr:inc-find-beta
1. $s = 2$, $d = 2! = 2$, e i moduli sono $3, 5, 7$. Passo $i = 0$: $t = 2$, quindi $c = 2$ e $M = 3$. Passo $i = 1$: $2 + 3t \equiv 0 \pmod 5$ dà $t = 1$, quindi $c = 5$ e $M = 15$. Passo $i = 2$: $5 + 15 t \equiv 1 \pmod 7$, e $15 \equiv 1$, quindi $t = 3$, $c = 50$ e $M = 105$.
2. Sì. Per il teorema cinese dei resti, i numeri con questi tre resti formano una classe modulo $105$, e $50$ è il più piccolo.
:::

::: solution exr:inc-double
1. Per il punto 1 della @prop:pa-numerals, $\mathsf{Q} \vdash \bar{n} + \bar{n} = \overline{2n}$. Con le regole dell'uguaglianza, $\mathsf{Q} \vdash y = \bar{n} + \bar{n} \leftrightarrow y = \overline{2n}$ per una variabile $y$, e ${\forall}\mathrm{I}$ dà la tesi.
2. È il punto 4 della @prop:pa-numerals.
3. Usa una successione $a_0, \dots, a_{x + 1}$ con $a_i = F_i$:
$$ \begin{aligned} \exists c \, \exists d \; \Bigl( &B(c, d, 0, 0) \wedge B(c, d, \bar{1}, \bar{1}) \\ &\wedge \forall i < x \; \exists u < S(c) \; \exists w < S(c) \; \bigl( B(c, d, i, u) \wedge B(c, d, S(i), w) \wedge B(c, d, S(S(i)), u + w) \bigr) \\ &\wedge B(c, d, x, y) \Bigr) . \end{aligned} $$
:::

::: solution exr:inc-formula-codes
1. Esegui l'@alg:inc-decode. Il passo 1 usa il punto 2 della @prop:inc-coding-injective per verificare se il numero è un codice. Ogni passo termina, quindi l'algoritmo decide.
2. Decodifica il numero, poi calcola le variabili libere della formula per ricorsione sulla sua costruzione, e rispondi sì se non ce ne sono.
3. Calcola una volta per tutte gli otto numeri di Gödel degli assiomi, e confronta. Per il punto 3 della @prop:inc-coding-injective, un numero è quello di un assioma se e solo se è uno degli otto numeri.
:::

::: solution exr:inc-con-pa
1. Se $T \vdash \bot$, allora $\mathsf{PA} \vdash \neg \neg \mathrm{Con}_{\mathsf{PA}}$ per ${\neg}\mathrm{I}$, e quindi $\mathsf{PA} \vdash \mathrm{Con}_{\mathsf{PA}}$. Questo contraddice il @thm:inc-second, poiché $\mathsf{PA}$ è coerente.
2. Sia $\varphi(x) = \mathrm{Prf}_{\mathsf{PA}}(x, \bar{4})$. Poiché $\neg \mathrm{Con}_{\mathsf{PA}}$ è $\neg \neg \exists x \, \varphi(x)$, $T \vdash \exists x \, \varphi(x)$. Nessun $n$ codifica una derivazione di $\bot$ da $\mathsf{PA}$, quindi $\mathsf{Q} \vdash \neg \varphi(\bar{n})$ per ogni $n$.
3. No: $\mathsf{PA}$ è coerente, quindi $\neg \mathrm{Con}_{\mathsf{PA}}$ è falso in $\mathfrak{N}$. Quindi $T$ è coerente, contiene $\mathsf{Q}$, ha un insieme di assiomi decidibile, e non è $\omega$-coerente. La coerenza non dà l'$\omega$-coerenza, e il punto 2 del @thm:inc-first non si applica a $T$.
:::

::: solution exr:inc-compute
1. La stringa ufficiale è $\forall v_0 \, \neg = S v_0 \, 0$, con numero $\langle 7, 17, 2, 9, 13, 17, 12 \rangle = 2^8 \cdot 3^{18} \cdot 5^3 \cdot 7^{10} \cdot 11^{14} \cdot 13^{18} \cdot 17^{13}$. Ha $73$ cifre e inizia con $148\,124\,492\,391$. `Decode` restituisce l'assioma.
2. $\mathrm{num}(0) = 2^{13} = 8192$ e $\mathrm{num}(1) = 2^{14} \cdot 3^{13}$. Il numero di cifre per $n = 0, \dots, 5$ è $4, 11, 20, 32, 47, 62$.
3. L'algoritmo restituisce $d = 120$ e $c = 1\,041\,664\,367\,186$. Entrambe le coppie codificano la successione. La dimostrazione prende $d = s!$, che è qui molto più grande del necessario.
:::

::: solution exr:inc-beta-lcm
1. Sia $d$ il minimo comune multiplo di $1, \dots, s$. Se un primo $p$ divide $m_i$ e $m_j$ con $i < j$, allora $p$ divide $j - i$ come prima, quindi $p \leq s$ e $p$ divide $d$. Allora $p$ divide $m_i - (i + 1) d = 1$, che è falso. Inoltre $a_i \leq s \leq d < m_i$. Il resto della dimostrazione non cambia.
2. I moduli sono $4, 7, 10, 13$. La condizione $\beta(c, 3, 0) = 1$ richiede che $c$ sia dispari, e $\beta(c, 3, 2) = 0$ richiede che $10$ divida $c$. Nessun $c$ ha entrambe le proprietà.
:::

::: solution exr:inc-diagonal-parameters
Rinominiamo le variabili in modo che $x$ e $y$ siano diverse da $z_1, \dots, z_j$ e che $x$ non compaia in $\psi$. Per il numero $m$ di una formula le cui variabili libere sono fra $x, z_1, \dots, z_j$, sia $\mathrm{diag}(m)$ il numero della formula con $\bar{m}$ al posto delle occorrenze libere di $x$, e sia $\mathrm{diag}(m) = 0$ altrimenti. Un programma calcola questa funzione, quindi una formula $\mathrm{Diag}$ la rappresenta. Sia $\chi_0(x, z_1, \dots, z_j) = \exists y \, (\mathrm{Diag}(x, y) \wedge \psi(y, z_1, \dots, z_j))$, $m = \ulcorner \chi_0 \urcorner$ e $\chi = \chi_0(\bar{m}, z_1, \dots, z_j)$. Allora $\mathrm{diag}(m) = \ulcorner \chi \urcorner$ e $\mathsf{Q} \vdash \forall y \, (\mathrm{Diag}(\bar{m}, y) \leftrightarrow y = \overline{\ulcorner \chi \urcorner})$. Le due derivazioni della dimostrazione del @thm:inc-diagonal funzionano con $z_1, \dots, z_j$ come variabili libere, poiché nessuna regola al loro interno le lega.
:::

::: solution exr:inc-tarski-models
1. Sia $\lambda$ un punto fisso di $\neg \mathrm{True}(y)$. Poiché $\mathfrak{M} \models \mathsf{Q}$, per la correttezza si ha $\mathfrak{M} \models \lambda \leftrightarrow \neg \mathrm{True}(\overline{\ulcorner \lambda \urcorner})$. Con la proprietà di $\mathrm{True}$, $\mathfrak{M} \models \lambda$ se e solo se $\mathfrak{M} \not\models \lambda$.
2. Una formula così avrebbe la proprietà del punto 1 in $\mathfrak{N}$, che è un modello di $\mathsf{Q}$.
:::

::: solution exr:inc-th-not-listable
1. Supponiamo che un programma elenchi $\operatorname{Th}(\mathfrak{N})$. Dato un numero $n$, decodificalo. Se non è un enunciato, rispondi no. Se è un enunciato $\sigma$, esegui l'elenco finché non appare $\sigma$ o $\neg \sigma$, cosa che accade perché uno dei due è vero, e rispondi sì se appare $\sigma$. Questo decide $\mathrm{Tr}$. Per il punto 2 della @prop:inc-representability una formula $\theta$ rappresenta $\mathrm{Tr}$ in $\mathsf{Q}$, e poiché $\mathfrak{N} \models \mathsf{Q}$, $\theta$ definisce $\mathrm{Tr}$ in $\mathfrak{N}$. Questo contraddice il @thm:inc-tarski.
2. Esamina tutte le coppie $(n, k)$ in un ordine fissato. Per ogni coppia, decodifica $n$ e verifica se è un enunciato $\exists x \, \varphi(x)$ con $\varphi$ limitata. In tal caso, decidi $\mathfrak{N} \models \varphi(\bar{k})$ con l'@alg:pa-delta-zero, e stampa $n$ quando la risposta è sì. Un enunciato $\Sigma_1$ vero ha un testimone $k$, quindi il suo numero viene stampato, e nessun altro numero viene stampato.
:::

::: solution exr:inc-rosser
1. Prima affermazione, induzione su $n$. Sia $v + z = 0$. Se $z \neq 0$, allora $z = S(w)$ per Q3, e $v + S(w) = S(v + w) \neq 0$ per Q5 e Q1, una contraddizione. Per $n + 1$, sia $v + z = S(\bar{n})$. Se $z \neq 0$, allora $z = S(w)$, $S(v + w) = S(\bar{n})$, e $v + w = \bar{n}$ per Q2. Per l'affermazione relativa a $n$, $w$ è uno fra $\bar{0}, \dots, \bar{n}$, quindi $z$ è uno fra $\bar{1}, \dots, \overline{n + 1}$. Seconda affermazione: per $n = 0$, $x + 0 = x$ per Q4, quindi $\bar{0} \leq x$. Per $n + 1$, se $x \neq 0$, allora $x = S(y)$. Per l'affermazione relativa a $n$, $y$ è uno fra $\bar{0}, \dots, \bar{n}$, oppure $v + \bar{n} = y$ per un certo $v$, e allora $x = S(v + \bar{n}) = v + S(\bar{n})$ per Q5.
2. Poiché $\mathrm{Neg}$ rappresenta la negazione, $\mathsf{Q} \vdash R_T \leftrightarrow \forall x \, (\mathrm{Prf}_T(x, \overline{\ulcorner R_T \urcorner}) \to \exists z \, (z \leq x \wedge \mathrm{Prf}_T(z, \overline{\ulcorner \neg R_T \urcorner})))$. Supponiamo $T \vdash R_T$ con una derivazione di codice $n$. Poiché $T$ è coerente, $T \nvdash \neg R_T$, quindi $\mathsf{Q} \vdash \neg \mathrm{Prf}_T(\bar{k}, \overline{\ulcorner \neg R_T \urcorner})$ per ogni $k$. Poniamo $x = \bar{n}$: un testimone $z \leq \bar{n}$ è uno fra $\bar{0}, \dots, \bar{n}$ per il punto 1, e ciascuno è confutato. Quindi $T \vdash \neg R_T$, e $T$ è incoerente. Supponiamo $T \vdash \neg R_T$ con una derivazione di codice $n$. Allora $T \nvdash R_T$, quindi $\mathsf{Q}$ confuta $\mathrm{Prf}_T(\bar{k}, \overline{\ulcorner R_T \urcorner})$ per ogni $k$, e $\mathsf{Q} \vdash \mathrm{Prf}_T(\bar{n}, \overline{\ulcorner \neg R_T \urcorner})$. Prendiamo $x$ con $\mathrm{Prf}_T(x, \overline{\ulcorner R_T \urcorner})$. Per il punto 1, $x$ è uno fra $\bar{0}, \dots, \bar{n}$, e questo è confutato, oppure $\bar{n} \leq x$, e allora $z = \bar{n}$ è un testimone. Quindi $\mathsf{Q} \vdash R_T$, e $T$ è incoerente.
:::

::: solution exr:inc-godel-paper
L'articolo lavora in un sistema di tipi costruito sui numeri naturali, non in $\mathcal{L}_A$. Assegna ai segni di base i numeri dispari da $1$ a $13$, e alle variabili potenze dei primi maggiori di $13$. Una successione $n_1, \dots, n_k$ riceve il numero $2^{n_1} \cdot 3^{n_2} \cdots p_k^{n_k}$, con l'esponente $n_i$: ogni segno ha un numero almeno uguale a $1$, quindi non si perde nulla. Una dimostrazione è una successione di formule, codificata come una successione di codici. Poi una catena di definizioni, ciascuna dalle precedenti per ricorsione e quantificatori limitati, arriva a divisibilità, primi e operazioni sulle successioni. Prosegue con variabili, formule, sostituzione, assiomi, conseguenza immediata e la relazione «$x$ è una dimostrazione di $y$». L'ultima definizione, «$y$ è dimostrabile», aggiunge un quantificatore non limitato su $x$.
:::

::: solution exr:inc-smith
D1 è il primo punto della @sec:inc-statements. Usa solo che $\mathrm{Prf}_T$ rappresenta le derivazioni da $T$ in $\mathsf{Q}$, quindi vale per ogni $T$ che contiene $\mathsf{Q}$. D3 è D1 svolta dentro $T$: chiede a $T$ di dimostrare che ogni enunciato $\Sigma_1$ vero è dimostrabile. La dimostrazione di questo fatto è un'induzione sulla costruzione della formula, e dentro $T$ diventa un uso dello schema di induzione. La teoria $\mathsf{Q}$ non ha assiomi di induzione, ed è per questo che la @prop:inc-derivability-conditions chiede che $T$ contenga $\mathsf{PA}$.
:::
