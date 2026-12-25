---
title: Esercizi
source: content/F2-logic/03-propositional-deduction/exercises.md
source_hash: "45540da9"
translator: agent
reviewed_by: ""
---

::: exercise exr:pnd-derive-basic {level=1}
Fornisci una derivazione per ciascuna affermazione.

1. $\vdash (p \wedge q) \to (p \vee q)$
2. $p \to (q \to r) \vdash q \to (p \to r)$
3. $\vdash (p \to q) \to ((q \to r) \to (p \to r))$
4. $p \vee p \vdash p$
:::

::: exercise exr:pnd-find-fault {level=1}
Nessuno di questi alberi è una derivazione della sua ultima formula senza ipotesi. Trova l'errore in ciascuno e di' se l'albero è una derivazione da qualche insieme di ipotesi.

1. $\dfrac{\dfrac{[p]^1}{p \vee q}\ {\vee}\mathrm{I}}{q \to (p \vee q)}\ {\to}\mathrm{I}^1$
2. $\dfrac{p \to q \quad q}{p}\ {\to}\mathrm{E}$
3. $\dfrac{p \vee q \quad [p]^1 \quad \dfrac{[q]^2}{p \vee q}\ {\vee}\mathrm{I}}{p}\ {\vee}\mathrm{E}^{1, 2}$
4. $\dfrac{\dfrac{[p]^1}{p \to p}\ {\to}\mathrm{I}^1 \qquad [p]^1}{(p \to p) \wedge p}\ {\wedge}\mathrm{I}$
:::

::: exercise exr:pnd-open-assumptions {level=1}
Trova le ipotesi aperte di ciascuna derivazione e l'affermazione $\Gamma \vdash \varphi$ che essa dimostra con il più piccolo $\Gamma$.

1. $\dfrac{\dfrac{p \wedge q}{p}\ {\wedge}\mathrm{E} \qquad \dfrac{r}{r \vee s}\ {\vee}\mathrm{I}}{p \wedge (r \vee s)}\ {\wedge}\mathrm{I}$, con l'etichetta 1 sulla foglia $r$.
2. $\dfrac{p \vee q \quad \dfrac{p}{q \vee p}\ {\vee}\mathrm{I} \quad \dfrac{q}{q \vee p}\ {\vee}\mathrm{I}}{q \vee p}\ {\vee}\mathrm{E}^{1, 2}$, con l'etichetta 1 sulle foglie $p \vee q$ e $p$, e l'etichetta 2 sulla foglia $q$.
3. L'albero dell'@ex:pnd-curry senza il suo ultimo passo.
:::

::: exercise exr:pnd-negation {level=1}
Fornisci derivazioni intuizionistiche.

1. $\varphi \to \psi \vdash_{\mathrm{i}} \neg \neg \varphi \to \neg \neg \psi$
2. $\vdash_{\mathrm{i}} \neg (\varphi \leftrightarrow \neg \varphi)$
3. $\varphi \vee \psi \vdash_{\mathrm{i}} \neg (\neg \varphi \wedge \neg \psi)$
:::

::: exercise exr:pnd-distributive {level=2}
Fornisci derivazioni intuizionistiche delle quattro affermazioni.

1. $\varphi \wedge (\psi \vee \chi) \vdash_{\mathrm{i}} (\varphi \wedge \psi) \vee (\varphi \wedge \chi)$, e il viceversa.
2. $\varphi \vee (\psi \wedge \chi) \vdash_{\mathrm{i}} (\varphi \vee \psi) \wedge (\varphi \vee \chi)$, e il viceversa.
:::

::: exercise exr:pnd-linear {level=2}
1. Dimostra $\vdash (\varphi \to \psi) \vee (\psi \to \varphi)$. Usa la @prop:pnd-excluded-middle per $\varphi$ e la @prop:pnd-cut.
2. Fornisci una seconda derivazione che parte dall'ipotesi $\neg ((\varphi \to \psi) \vee (\psi \to \varphi))$ e termina con RAA.
3. Leggi la formula come un enunciato su due proposizioni. Perché è sorprendente a prima vista?
:::

::: exercise exr:pnd-iff {level=2}
Ricorda che $\varphi \leftrightarrow \psi$ sta per $(\varphi \to \psi) \wedge (\psi \to \varphi)$. Deriva:

1. $\vdash (\varphi \leftrightarrow \psi) \to (\psi \leftrightarrow \varphi)$;
2. $\varphi \leftrightarrow \psi, \psi \leftrightarrow \chi \vdash \varphi \leftrightarrow \chi$;
3. $\varphi \leftrightarrow \psi \vdash \neg \varphi \leftrightarrow \neg \psi$, senza RAA.
:::

::: exercise exr:pnd-fitch-to-tree {level=2}
Ecco una derivazione come righe con riquadri. Il riquadro della riga 1 arriva alla riga 8, e il riquadro della riga 2 arriva alla riga 7.

| Riga | Formula | Motivo |
| --- | --- | --- |
| 1 | $(p \to q) \wedge (p \to r)$ | ipotesi |
| 2 | $p$ | ipotesi |
| 3 | $p \to q$ | ${\wedge}\mathrm{E}\ 1$ |
| 4 | $q$ | ${\to}\mathrm{E}\ 3, 2$ |
| 5 | $p \to r$ | ${\wedge}\mathrm{E}\ 1$ |
| 6 | $r$ | ${\to}\mathrm{E}\ 5, 2$ |
| 7 | $q \wedge r$ | ${\wedge}\mathrm{I}\ 4, 6$ |
| 8 | $p \to (q \wedge r)$ | ${\to}\mathrm{I}\ [2, 7]$ |
| 9 | $((p \to q) \wedge (p \to r)) \to (p \to (q \wedge r))$ | ${\to}\mathrm{I}\ [1, 8]$ |

1. Trasforma le righe in un albero. Quanti nodi ha l'albero, e perché è più grande dell'elenco di righe?
2. Scrivi la derivazione dell'@ex:pnd-curry come righe con riquadri. Quante righe ha, e quanti nodi ha l'albero?
:::

::: exercise exr:pnd-labels {level=2}
1. Dimostra l'osservazione della @sec:pnd-derived-rules per induzione sulle derivazioni. Sia $(\varphi, n)$ un'ipotesi aperta di $D$. Se ogni foglia di $D$ che porta questa coppia ed è aperta riceve l'etichetta $0$, il risultato è una derivazione con la stessa conclusione.
2. Dimostra che ogni derivazione può essere rietichettata in modo che nessuna regola che scarica ipotesi abbia la stessa etichetta di un'altra e che le due etichette di ogni ${\vee}\mathrm{E}$ siano diverse, con la stessa conclusione e le stesse ipotesi aperte.
3. Dopo la rietichettatura del punto 2, mostra che un'ipotesi con etichetta $n \geq 1$ viene scaricata esattamente quando la regola con etichetta $n$ si trova sotto di essa, nella premessa che la regola indica.
:::

::: exercise exr:pnd-compute {level=2 compute=true}
Usa il pacchetto examples/F2/nd, oppure scrivi il tuo verificatore seguendo l'@alg:pnd-check.

1. Scrivi le derivazioni dell'@ex:pnd-or-commute, della @prop:pnd-peirce e dell'@ex:pnd-curry, con $p$, $q$ e $r$ come lettere, nel formato di testo, e verificale.
2. Scrivi gli alberi dell'@exr:pnd-find-fault nel formato di testo, e confronta i messaggi del verificatore con le tue risposte.
3. Trasforma le cinque righe dell'@ex:pnd-hilbert-identity in un albero con `ToND`. Quanti nodi ha l'albero, e perché?
:::

::: exercise exr:pnd-deduce-bound {level=3}
1. Dimostra che la dimostrazione del @thm:pnd-deduction trasforma una derivazione di Hilbert di $m$ righe in una di al massimo $3m + 2$ righe, se le cinque righe del caso 1 sono scritte una sola volta. Quando si raggiunge il limite?
2. Applica la dimostrazione a mano alla derivazione $p$, $p \to q$, $q$, $q \to r$, $r$ da $\{p, p \to q, q \to r\}$, con $\varphi = p$. Quante righe ha il risultato?
3. Applica il @thm:pnd-deduction $k$ volte a una derivazione di $m$ righe da $\{\varphi_1, \dots, \varphi_k\}$. Dai un limite superiore per il numero di righe del risultato.
:::

::: exercise exr:pnd-hilbert-all {level=3}
Estendi il sistema di Hilbert della @def:pnd-hilbert-system a tutte le formule in $\wedge$, $\vee$, $\to$ e $\bot$ mediante gli schemi di assioma $\varphi \wedge \psi \to \varphi$, $\varphi \wedge \psi \to \psi$, $\varphi \to (\psi \to \varphi \wedge \psi)$, $\varphi \to \varphi \vee \psi$, $\psi \to \varphi \vee \psi$ e $(\varphi \to \chi) \to ((\psi \to \chi) \to (\varphi \vee \psi \to \chi))$.

1. Mostra che il @thm:pnd-deduction vale per il sistema esteso.
2. Mostra che $\Gamma \vdash_{\mathrm{H}} \varphi$ nel sistema esteso se e solo se $\Gamma \vdash \varphi$, per tutte le formule.
:::

::: exercise exr:pnd-cut-size {level=3}
1. Sia $D$ un albero con $d$ nodi e sia $E$ un albero con $e$ nodi, di cui $k$ sono foglie aperte $\varphi$. Quanti nodi ha la derivazione della @prop:pnd-cut?
2. Sia $\alpha_i = p_{i-1} \to (p_{i-1} \to p_i)$. Dai una derivazione $E_i$ di $p_i$ da $\alpha_i$ e $p_{i-1}$ con due foglie $p_{i-1}$. Taglia $E_1$ in $E_2$, il risultato in $E_3$, e così via. Quanti nodi ha la derivazione di $p_n$ da $\alpha_1, \dots, \alpha_n, p_0$ che ottieni?
3. Trova una derivazione di $p_n$ dalle stesse ipotesi il cui numero di nodi sia lineare in $n$.
:::

::: exercise exr:pnd-peirce-em {level=3}
Sia $\mathrm{EM}$ l'insieme di tutte le formule $\alpha \vee \neg \alpha$.

1. Mostra $\varphi \vee \neg \varphi \vdash_{\mathrm{i}} ((\varphi \to \psi) \to \varphi) \to \varphi$.
2. Mostra $\varphi \vee \neg \varphi \vdash_{\mathrm{i}} \neg \neg \varphi \to \varphi$.
3. Dimostra che $\Gamma \vdash \varphi$ se e solo se $\Gamma \cup \mathrm{EM} \vdash_{\mathrm{i}} \varphi$. Sostituisci ogni passo di RAA con un passo di ${\vee}\mathrm{E}$.
:::

::: exercise exr:pnd-glivenko-one {level=3}
Fornisci derivazioni intuizionistiche della doppia negazione di tre leggi classiche:

1. $\vdash_{\mathrm{i}} \neg \neg (\neg \neg \varphi \to \varphi)$;
2. $\vdash_{\mathrm{i}} \neg \neg (((\varphi \to \psi) \to \varphi) \to \varphi)$;
3. $\vdash_{\mathrm{i}} \neg \neg ((\varphi \to \psi) \vee (\psi \to \varphi))$.
:::

::: exercise exr:pnd-gentzen {level=4 source=gentzen1935}
Il calcolo NJ di G. Gentzen ha le regole di questo capitolo senza RAA, ma tratta $\neg$ come un connettivo proprio. Le sue regole per $\neg$ sono ${\neg}\mathrm{I}$ (da una derivazione di $\bot$ da $[\varphi]$, concludi $\neg \varphi$) e ${\neg}\mathrm{E}$ (da $\varphi$ e $\neg \varphi$, concludi $\bot$). Il suo calcolo classico NK aggiunge le formule $\varphi \vee \neg \varphi$ come ipotesi che non occorre scaricare.

1. Mostra che con $\neg$ come connettivo, NJ deriva $\neg \varphi \to (\varphi \to \bot)$ e $(\varphi \to \bot) \to \neg \varphi$. Quindi NJ concorda con il sistema di questo capitolo senza RAA.
2. Usa l'@exr:pnd-peirce-em per mostrare che NJ e la nostra deduzione naturale derivano le stesse formule.
3. Nel calcolo dei sequenti, l'ordine delle formule su ciascun lato di un sequente non conta. Un sequente $\Gamma \Rightarrow \Delta$ è derivabile dagli assiomi $\varphi \Rightarrow \varphi$ mediante regole che includono queste tre. Da $\varphi, \Gamma \Rightarrow \Delta$ concludi $\Gamma \Rightarrow \Delta, \neg \varphi$. Da $\Gamma \Rightarrow \Delta, \varphi$ concludi $\Gamma \Rightarrow \Delta, \varphi \vee \psi$, e lo stesso con $\psi \vee \varphi$. Da $\Gamma \Rightarrow \Delta, \chi, \chi$ concludi $\Gamma \Rightarrow \Delta, \chi$. Deriva $\Rightarrow p \vee \neg p$. Perché la derivazione ha bisogno di due formule a destra?
:::

::: exercise exr:pnd-frege {level=4 source=frege1879}
L'@exr:plf-frege elenca i sei assiomi proposizionali del *Begriffsschrift* di Frege, nelle lettere $a$, $b$, $c$, $d$. Leggi $\neg$ come $\cdot \to \bot$.

1. I primi due assiomi di Frege sono H1 e H2 salvo i nomi delle lettere. Mostra che il suo terzo assioma, $(d \to (b \to a)) \to (b \to (d \to a))$, è derivabile nel sistema di Hilbert da H1 e H2, senza H3. Usa il @thm:pnd-deduction.
2. Mostra che il suo quarto e sesto assioma, $(b \to a) \to (\neg a \to \neg b)$ e $a \to \neg \neg a$, sono derivabili da H1 e H2.
3. Il suo quinto assioma è H3. Concludi che ogni formula che gli assiomi di Frege derivano per modus ponens è derivabile nel sistema di Hilbert della @def:pnd-hilbert-system.
:::

::: exercise exr:pnd-glivenko {level=4 source=vandalen2013}
Dimostra il teorema di Glivenko: se $\vdash \varphi$, allora $\vdash_{\mathrm{i}} \neg \neg \varphi$.

1. Mostra $\neg \neg (\alpha \to \beta), \neg \neg \alpha \vdash_{\mathrm{i}} \neg \neg \beta$, e $\neg \neg \alpha, \neg \neg \beta \vdash_{\mathrm{i}} \neg \neg (\alpha \wedge \beta)$, e $\neg \neg \bot \vdash_{\mathrm{i}} \bot$.
2. Mostra per induzione sulle derivazioni: se $D$ deriva $\psi$ da $\Gamma$, allora $\{\neg \neg \gamma : \gamma \in \Gamma\} \vdash_{\mathrm{i}} \neg \neg \psi$. Per ${\to}\mathrm{I}$, mostra prima che $\neg \neg \alpha \to \neg \neg \beta \vdash_{\mathrm{i}} \neg \neg (\alpha \to \beta)$. Per RAA, usa il punto 1 del @chk:pnd-classical.
3. Concludi il teorema. Che cosa dà per $p \vee \neg p$, e come si confronta con la @sec:pnd-classical?
:::
