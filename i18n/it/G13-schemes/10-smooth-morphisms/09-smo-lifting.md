---
title: Sollevamenti
source: content/G13-schemes/10-smooth-morphisms/09-smo-lifting.md
source_hash: "9f13519d"
translator: agent
reviewed_by: ""
---

## Il numero di sollevamenti

L'equazione $x^2 = 2$ ha la soluzione $3$ modulo $7$, la soluzione $10$ modulo $49$ e la soluzione $108$ modulo $343$. Ognuna solleva la soluzione precedente. Per la circonferenza $x^2 + y^2 = 1$ nella @sec:fpr-opening abbiamo trovato che ogni soluzione modulo un primo dispari $p$ si solleva a $p$ soluzioni modulo $p^2$. Ora vediamo da dove proviene il numero $p$.

Siano $A \to B$ e $A \to R$ omomorfismi di anelli, sia $I \subseteq R$ un ideale con $I^2 = 0$ e sia $\varphi : B \to R/I$ un omomorfismo di $A$-algebre. Un *sollevamento* di $\varphi$ è un omomorfismo di $A$-algebre $\psi : B \to R$ che induce $\varphi$ modulo $I$. L'ideale $I$ è un modulo su $R/I$ e su $B$ con $\varphi$.

::: lemma lem:smo-lifts (Due sollevamenti differiscono per una derivazione) {lean="none: the proof is long and is left to a later pass"}
Se $\psi$ è un sollevamento di $\varphi$, allora $\psi' \mapsto \psi' - \psi$ è una biiezione dall'insieme di tutti i sollevamenti di $\varphi$ a $\operatorname{Der}_A(B, I) = \operatorname{Hom}_B(\Omega_{B/A}, I)$.
:::

::: proof
Sia $\psi'$ un'applicazione $B \to R$ con $D = \psi' - \psi$ a valori in $I$. Allora
$$ \psi'(b)\psi'(b') - \psi(b)\psi(b') = \psi(b)D(b') + \psi(b')D(b) + D(b)D(b') = b\,D(b') + b'D(b) , $$
poiché $I^2 = 0$. Quindi $\psi'$ è moltiplicativa esattamente quando $D$ soddisfa la regola del prodotto. Allo stesso modo $\psi'$ è additiva esattamente quando lo è $D$, ed è un omomorfismo di $A$-algebre esattamente quando anche $D = 0$ su $A$.
:::

Per la circonferenza su $A = \mathbb{Z}$ prendi $R = \mathbb{Z}/p^2$ e $I = (p) \cong \mathbb{F}_p$. Per $p$ dispari il modulo $\Omega_{B/A} \otimes \mathbb{F}_p$ in un punto ha dimensione $1$. Quindi ci sono $p$ sollevamenti se ce n'è uno, e uno esiste per il teorema seguente. Per $p = 2$ la dimensione è $2$, poiché le derivate $2x$ e $2y$ sono tutte e due $0$. Quindi un punto ha $4$ sollevamenti oppure nessuno. Qui ognuno dei due punti modulo $2$ ha $4$ sollevamenti, e questo dà le $8$ soluzioni modulo $4$.

## Il criterio

Nel linguaggio degli schemi, $T = \operatorname{Spec} R$ è un ispessimento del primo ordine di $T_0 = \operatorname{Spec} R/I$. Un *quadrato di prova* per un morfismo $f : X \to S$ è formato da una coppia di questo tipo $T_0 \subseteq T$ e di morfismi $u : T_0 \to X$ e $T \to S$ che coincidono su $T_0$. Un *sollevamento* è un $S$-morfismo $T \to X$ la cui restrizione a $T_0$ è $u$ (@fig:smo-lifting). Il teorema seguente è il **criterio di sollevamento infinitesimale**.

::: figure fig:smo-lifting {fig=g13-smo-lifting width=0.75}
Un quadrato di prova. Il punto $T_0$ va in $X$ e il suo ispessimento $T$ va in $S$. Un sollevamento è la freccia diagonale: dice al piccolo vettore su $T$ dove andare in $X$.
:::

::: theorem thm:smo-lifting (Criterio di sollevamento infinitesimale) {lean="none: the proof is long and is left to a later pass"}
Sia $f : X \to S$ localmente di presentazione finita.

1. Il morfismo $f$ è liscio esattamente quando, per ogni quadrato di prova, ogni punto di $T$ ha un intorno aperto $T'$ in $T$ tale che $u|_{T_0 \cap T'}$ ammetta un sollevamento $T' \to X$.
2. Il morfismo $f$ è non ramificato esattamente quando ogni quadrato di prova ha al più un sollevamento.
3. Il morfismo $f$ è étale esattamente quando ogni quadrato di prova ha esattamente un sollevamento.
:::

::: proof
La dimostrazione ha quattro passi. L'algebra lineare su $R$ dà i sollevamenti per un'algebra liscia standard. Poi basta incollare. Nella direzione opposta servono quadrati di prova speciali: l'anello $B \oplus \Omega_{B/A}$ per l'unicità e $P/J^2$ per l'esistenza.

*Passo 1. Algebre lisce standard.* Sia $B$ come nell'@eq:smo-standard e sia dato $\varphi : B \to R/I$. Scegli $c \in R^n$ che solleva $(\varphi(x_1), \dots, \varphi(x_n))$. Allora $f_i(c) \in I$ per ogni $i$. Cerchiamo $h \in I^n$ con $f_i(c + h) = 0$. Poiché $I^2 = 0$, la formula di Taylor dà
$$ f_i(c + h) = f_i(c) + \sum_{j = 1}^{n} \frac{\partial f_i}{\partial x_j}(c)\,h_j . $$ {#eq:smo-newton}
Poni $h_{r + 1} = \dots = h_n = 0$. Ottieni $r$ equazioni lineari per $h_1, \dots, h_r$. Il loro determinante è un'unità modulo $I$, quindi è un'unità in $R$, poiché $I$ è nilpotente. Quindi esiste una soluzione in $R^r$, e sta in $I^r$, perché ci stanno gli $f_i(c)$. Quindi $\varphi$ ha un sollevamento. Se $r = n$, allora $\Omega_{B/A} = 0$ e il sollevamento è unico per il @lem:smo-lifts.

*Passo 2. Da liscio, non ramificato ed étale ai sollevamenti.* Dato un quadrato di prova, sia $t \in T$. Gli spazi sottostanti di $T$ e $T_0$ sono gli stessi. Scegli aperti affini $U = \operatorname{Spec} B \ni u(t)$ e $V = \operatorname{Spec} A$ con $f(U) \subseteq V$, e $T' = D(g) \ni t$ in $T$ che è mandato in $U$ e in $V$. Un morfismo $T' \to X$ che solleva $u$ ha immagine in $U$. Quindi i sollevamenti su $T'$ sono i sollevamenti di $B \to R_g/IR_g$ nel senso del @lem:smo-lifts.

Se $f$ è liscio, puoi prendere $B$ liscia standard e per il Passo 1 esiste un sollevamento su $T'$. Se $f$ è non ramificato, allora $\Omega_{B/A} = 0$ e c'è al più un sollevamento su ognuno di questi $T'$. Due sollevamenti su $T$ coincidono allora su un ricoprimento di $T$, quindi sono uguali. Se $f$ è étale, allora c'è esattamente un sollevamento su ognuno di questi $T'$. Per l'unicità questi sollevamenti coincidono sulle intersezioni e si incollano in un sollevamento su $T$ (@prop:lrs-glue-morphisms).

*Passo 3. L'unicità dà non ramificato.* Sia $U = \operatorname{Spec} B \subseteq X$ e $V = \operatorname{Spec} A \subseteq S$ con $f(U) \subseteq V$. Sia $R = B \oplus \Omega_{B/A}$ e $I = \Omega_{B/A}$, con l'inclusione $u : \operatorname{Spec} B = U \to X$. Le applicazioni $b \mapsto (b, 0)$ e $b \mapsto (b, db)$ danno due sollevamenti. Se ce n'è solo uno, allora $d = 0$ e $\Omega_{B/A} = 0$.

*Passo 4. L'esistenza dà liscio.* Sia $x \in X$ e prendi $U = \operatorname{Spec} B \ni x$ e $V = \operatorname{Spec} A$ con $f(U) \subseteq V$. Scrivi $B = P/J$ con $P = A[x_1, \dots, x_n]$, dove $J$ è finitamente generato (@prop:mph-presentation). Prendi $R = P/J^2$, $I = J/J^2$ e $u : \operatorname{Spec} B \to X$ l'inclusione. Per ipotesi esistono $g \in P$ con $g(x) \neq 0$ e un sollevamento su $D(g) \subseteq \operatorname{Spec} P/J^2$. È un omomorfismo di $A$-algebre $B \to (P/J^2)_g$. L'immagine di $g \in B$ differisce da $g$ per un elemento di quadrato nullo, quindi è un'unità. Quindi ottieni
$$ s : B_g \to P_g/J_g^2 $$
la cui composizione con $P_g/J_g^2 \to B_g$ è l'identità. Per il @thm:smo-sequences e la @prop:smo-base-change l'applicazione
$$ \beta : J_g/J_g^2 \to B_g \otimes_P \Omega_{P/A} = \bigoplus_{i = 1}^{n} B_g\,dx_i $$
ha un'applicazione lineare $\rho$ con $\rho\beta = 1$. Questo resta vero dopo il prodotto tensoriale con $\kappa(x)$. Quindi $J/J^2 \otimes \kappa(x) \to \kappa(x)^n$ è iniettiva. Qui abbiamo bisogno dello spezzamento: senza di essa un'applicazione iniettiva può perdere questa proprietà nel prodotto tensoriale.

Scegli $f_1, \dots, f_r \in J$ le cui classi formano una base di $J/J^2 \otimes \kappa(x) = J \otimes_P \kappa(x)$. Per la @prop:qcoh-nakayama gli $f_i$ generano $J$ dopo aver invertito un $h \in P$ con $h(x) \neq 0$. Quindi $B_h = P_h/(f_1, \dots, f_r)$. I vettori $(\partial f_i/\partial x_j)_j$ in $\kappa(x)^n$ sono linearmente indipendenti, quindi un minore $r \times r$ non è $0$ in $x$. Per il @lem:smo-minor il morfismo $f$ è liscio in $x$.

*Conclusione.* I passi 1, 2 e 4 dimostrano la parte 1, e i passi 2 e 3 dimostrano la parte 2. Se ogni quadrato di prova ha esattamente un sollevamento, allora $f$ è liscio per il Passo 4 e non ramificato per il Passo 3. Quindi la sua dimensione relativa è $0$ e $f$ è étale.
:::

Per un morfismo liscio esiste anche un sollevamento globale $T \to X$, poiché $T$ è affine. La dimostrazione richiede la coomologia dei fasci quasicoerenti, e noi non la usiamo [@grothendieck1967].

Il criterio riguarda solo i morfismi e non le equazioni. Quindi è utile per argomenti formali, come nell'@exr:smo-etale-maps.

## Il lemma di Hensel

::: corollary cor:smo-hensel (Lemma di Hensel per schemi lisci) {lean="none: the proof is long and is left to a later pass"}
Sia $R$ un anello locale completo con ideale massimale $\mathfrak{m}$ e campo residuo $\kappa$ (@def:acmp-complete-local). Sia $X \to \operatorname{Spec} R$ liscio. Allora ogni $R$-morfismo $x_0 : \operatorname{Spec}\kappa \to X$ si estende a un $R$-morfismo $\operatorname{Spec} R \to X$. Se $X$ è étale su $R$, l'estensione è unica.
:::

::: proof
Scegli $U = \operatorname{Spec} B$ che contiene l'immagine di $x_0$ ed è liscia standard su un aperto affine $V$ di $\operatorname{Spec} R$. Poiché $V$ contiene il punto chiuso, $V = \operatorname{Spec} R$. Un morfismo da $\operatorname{Spec} R$ che manda il punto chiuso in $U$ ha immagine in $U$. Quindi cerca omomorfismi $B \to R$. Il nucleo $I$ di $R/\mathfrak{m}^{i + 1} \to R/\mathfrak{m}^i$ soddisfa $I^2 = 0$ per $i \ge 1$. Per il Passo 1 di prima puoi sollevare $B \to R/\mathfrak{m}$ a $B \to R/\mathfrak{m}^2$, poi a $B \to R/\mathfrak{m}^3$, e così via. Poiché $R$ è il limite degli $R/\mathfrak{m}^i$, i sollevamenti danno $B \to R$. Nel caso étale ogni sollevamento è unico.
:::

Per $B = R[x]/(f)$ questa è la @prop:acmp-hensel: la condizione $f'(a) \notin \mathfrak{m}$ dice che $B$ è étale su $R$ nel punto $x = a$ della fibra chiusa.

::: example ex:smo-root-two (Una radice quadrata di $2$)
Sia $R = \mathbb{Z}_7$ e $f = x^2 - 2$. Per $x = 3$ in $\mathbb{F}_7$ la derivata è $6 \neq 0$. Quindi $\operatorname{Spec} R[x]/(f)$ lì è étale su $R$, e $3$ ha esattamente un sollevamento modulo ogni $7^n$. Per l'@eq:smo-newton la soluzione successiva è $c + h$ con $2ch = -(c^2 - 2)$. Da $c = 3$ ottieni $6h \equiv -7$ modulo $49$, quindi $h = 7$ e la soluzione è $10$. Allo stesso modo ottieni $108$ modulo $343$ e $2166$ modulo $2401$. Infatti $2166^2 - 2 = 1954 \cdot 2401$.
:::

::: check chk:smo-lifting
1. Quante soluzioni modulo $27$ ha $x^2 + y^2 = 1$? Usa le $4$ soluzioni modulo $3$.
2. L'equazione $x^2 = 5$ ha una soluzione modulo $2$ e modulo $4$. Ne ha una modulo $8$? Perché il @cor:smo-hensel non si applica?
3. Sia $X \to S$ un'immersione aperta. Verifica la parte 3 del teorema.
4. Trova un quadrato di prova che mostra che $\operatorname{Spec} k[x, y]/(xy)$ non è liscio su $k$ nell'origine. Prova con $R = k[t]/(t^3)$.
:::
