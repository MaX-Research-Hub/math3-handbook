---
title: Esercizi
source: content/F2-logic/06-first-order-deduction/exercises.md
source_hash: "cafd571f"
translator: agent
reviewed_by: ""
---

::: exercise exr:fnd-derive-basic {level=1}
Fornisci una derivazione di ciascun enunciato e verifica la condizione di ogni passo di ${\forall}\mathrm{I}$ e ${\exists}\mathrm{E}$.

1. $\forall x \, (P(x) \wedge Q(x)) \vdash \forall x \, P(x) \wedge \forall x \, Q(x)$
2. $\forall x \, P(x) \wedge \forall x \, Q(x) \vdash \forall x \, (P(x) \wedge Q(x))$
3. $\exists x \, P(x) \vee \exists x \, Q(x) \vdash \exists x \, (P(x) \vee Q(x))$
4. $\forall x \, (P(x) \to Q(c)) \vdash \exists x \, P(x) \to Q(c)$
:::

::: exercise exr:fnd-find-fault {level=1}
Ogni albero qui sotto viola una condizione. Trova il passo e la condizione, e dai una struttura e un'assegnazione che soddisfino le ipotesi aperte ma non la conclusione.

1. Da $\forall x \, \exists y \, R(x, y)$, la regola ${\forall}\mathrm{E}$ con il termine $y$ dà $\exists y \, R(y, y)$.
2. Dall'ipotesi $[x = c]^1$, la regola ${\forall}\mathrm{I}$ dà $\forall x \, (x = c)$, poi ${\to}\mathrm{I}^1$ dà $x = c \to \forall x \, (x = c)$, e ${\forall}\mathrm{I}$ dà $\forall x \, (x = c \to \forall x \, (x = c))$.
3. Da $\forall x \, (P(x) \vee Q(x))$, la regola ${\forall}\mathrm{E}$ dà $P(x) \vee Q(x)$. Nel caso $[P(x)]^1$, ${\forall}\mathrm{I}$ e ${\vee}\mathrm{I}$ danno $\forall x \, P(x) \vee \forall x \, Q(x)$, il caso $[Q(x)]^2$ è analogo, e ${\vee}\mathrm{E}^{1,2}$ conclude $\forall x \, P(x) \vee \forall x \, Q(x)$.
:::

::: exercise exr:fnd-exists-forall {level=1}
Deriva $\vdash \exists x \, (x = x)$ e $\forall x \, \forall y \, R(x, y) \vdash \exists x \, \exists y \, R(y, x)$. Per ciascun enunciato, indica il passo che usa il fatto che un universo non è vuoto, e spiega perché l'enunciato è falso per un universo vuoto.
:::

::: exercise exr:fnd-equality-basic {level=1}
Deriva ciascun enunciato e dai la formula $\varphi$ di ogni passo di ${=}\mathrm{E}$.

1. $\forall x \, (f(x) = x) \vdash f(f(c)) = c$
2. $P(c), \forall x \, (P(x) \to x = e) \vdash c = e$
3. $\vdash \forall x \, \forall y \, (x = y \to y = x)$
:::

::: exercise exr:fnd-negation-laws {level=2}
Deriva i punti 2 e 4 della @prop:fnd-quantifier-negation senza RAA. Poi deriva $\forall x \, \varphi \vdash \neg \exists x \, \neg \varphi$ senza RAA, e $\neg \exists x \, \neg \varphi \vdash \forall x \, \varphi$ con RAA.
:::

::: exercise exr:fnd-exists-monotone {level=2}
Deriva $\vdash \forall x \, (\varphi \to \psi) \to (\forall x \, \varphi \to \forall x \, \psi)$ e $\vdash \forall x \, (\varphi \to \psi) \to (\exists x \, \varphi \to \exists x \, \psi)$. Poi dai un contromodello di $(\exists x \, P(x) \to \exists x \, Q(x)) \to \forall x \, (P(x) \to Q(x))$.
:::

::: exercise exr:fnd-equality-rules {level=2}
Siano $t$ e $u$ sostituibili per $x$ in $\varphi$.

1. Deriva $t = u \vdash \varphi[t/x] \leftrightarrow \varphi[u/x]$.
2. Deriva $\exists x \, \forall y \, (y = x) \vdash \forall x \, \forall y \, (x = y)$.
3. Deriva $\forall x \, \forall y \, (f(x) = f(y) \to x = y), \ f(c) = f(e) \vdash c = e$.
:::

::: exercise exr:fnd-countermodel {level=2}
Mostra con un contromodello che non esiste alcuna derivazione.

1. $\nvdash \forall y \, \exists x \, R(x, y) \to \exists x \, \forall y \, R(x, y)$, con i numeri naturali come universo e una struttura diversa da quella della @fig:fnd-exchange.
2. $\nvdash \forall x \, (P(x) \vee Q(x)) \to \forall x \, P(x) \vee \forall x \, Q(x)$
3. $\nvdash \exists x \, P(x) \to \forall x \, P(x)$
4. $\nvdash \forall x \, \exists y \, (f(y) = x) \to \forall x \, \forall y \, (f(x) = f(y) \to x = y)$
:::

::: exercise exr:fnd-inverse-unique {level=2}
Deriva $\mathrm{G1}, \mathrm{G2} \vdash \forall x \, \forall y \, \forall z \, ((y \cdot x = e \wedge x \cdot z = e) \to y = z)$, seguendo la catena $y = y \cdot e = y \cdot (x \cdot z) = (y \cdot x) \cdot z = e \cdot z = z$. Fornisci la formula $\varphi$ di ogni passo di ${=}\mathrm{E}$. Quale tra G1, G2 e G3 la derivazione non usa?
:::

::: exercise exr:fnd-prenex-derive {level=2}
Sia $x$ una variabile che non è libera in $\psi$. Deriva gli enunciati in entrambe le direzioni e indica quali direzioni richiedono RAA.

1. $\forall x \, \varphi \wedge \psi \vdash \forall x \, (\varphi \wedge \psi)$
2. $\exists x \, \varphi \to \psi \vdash \forall x \, (\varphi \to \psi)$
3. $\psi \to \exists x \, \varphi \vdash \exists x \, (\psi \to \varphi)$

Confronta con i passi del @lem:fol-prenex-rules.
:::

::: exercise exr:fnd-compute {level=2 compute=true}
Scrivi le derivazioni del punto 3 della @prop:fnd-quantifier-negation, della @prop:fnd-exchange e della @prop:fnd-group-identity nel formato di testo della @sec:fnd-checking, e verificale con `CheckFO` di examples/F2/nd. Poi scrivi una funzione che calcoli il numero $q$ della @prop:fnd-check per una derivazione. Cambia una variabile in ciascuna derivazione in modo che una condizione sia violata, e leggi il messaggio del verificatore.
:::

::: exercise exr:fnd-soundness-rules {level=3}
Decidi quali regole preservano la verità, nel senso della dimostrazione del @thm:fnd-soundness. Dimostralo o dai un controesempio.

1. Da $\forall x \, \varphi$ derivare $\forall y \, \varphi[y/x]$, con $y$ che non compare in $\varphi$.
2. ${\exists}\mathrm{E}$ con una variabile nuova: da $\exists x \, \varphi$ e una derivazione di $\psi$ da $[\varphi[y/x]]$, derivare $\psi$. Qui $y$ è sostituibile per $x$ in $\varphi$ e non è libera in $\psi$, in $\exists x \, \varphi$ o in un'altra ipotesi aperta della seconda premessa.
3. ${\exists}\mathrm{E}$ senza la condizione su $\psi$: $x$ non è libera in un'altra ipotesi aperta della seconda premessa, ma può essere libera in $\psi$.
:::

::: exercise exr:fnd-deduction-free {level=3}
Per un insieme $\Gamma$ di formule, sia $\Gamma^{\forall}$ l'insieme delle chiusure universali dei suoi elementi, e scrivi $\Gamma \vdash_{\mathrm{G}} \varphi$ quando $\Gamma^{\forall} \vdash \varphi$. Questo interpreta ogni ipotesi come la sua chiusura universale.

1. Mostra che $P(x) \vdash_{\mathrm{G}} \forall x \, P(x)$ e $\nvdash_{\mathrm{G}} P(x) \to \forall x \, P(x)$. Quindi il teorema di deduzione non vale per $\vdash_{\mathrm{G}}$.
2. Dimostra che $\Gamma \cup \{\sigma\} \vdash_{\mathrm{G}} \varphi$ se e solo se $\Gamma \vdash_{\mathrm{G}} \sigma \to \varphi$, per ogni enunciato $\sigma$.
3. Dimostra: se $\Gamma \vdash_{\mathrm{G}} \varphi$, allora ogni struttura che soddisfa ogni elemento di $\Gamma$ per tutte le assegnazioni soddisfa $\varphi$ per tutte le assegnazioni.
:::

::: exercise exr:fnd-renaming {level=3}
1. Dimostra la @prop:fnd-renaming.
2. Dimostra: se $\vdash \varphi \leftrightarrow \psi$, allora $\vdash \forall x \, \varphi \leftrightarrow \forall x \, \psi$ e $\vdash \exists x \, \varphi \leftrightarrow \exists x \, \psi$.
3. Concludi, per induzione sulle formule, che la rinomina di una variabile legata all'interno di una formula, come nella @prop:fol-renaming, produce una formula $\varphi'$ con $\vdash \varphi \leftrightarrow \varphi'$.
:::

::: exercise exr:fnd-drinker-intuitionistic {level=3}
Una derivazione intuizionistica del primo ordine non usa RAA. Un *modello di Kripke* per il linguaggio $\{D\}$ ha mondi $w_0 \leq w_1$, il dominio $\{a\}$ in $w_0$ e $\{a, b\}$ in $w_1$, e i fatti atomici $D(a)$ in $w_0$ e in $w_1$ e nessun altro. La relazione «forza» è definita come segue. Un mondo $w$ forza $D(d)$, scritto $w \Vdash D(d)$, quando $D(d)$ è un fatto in $w$. Forza $\varphi \to \psi$ quando ogni $w' \geq w$ che forza $\varphi$ forza $\psi$. Forza $\forall y \, \varphi$ quando ogni $w' \geq w$ forza $\varphi(d)$ per ogni $d$ nel dominio di $w'$. Forza $\exists x \, \varphi$ quando forza $\varphi(d)$ per un certo $d$ nel proprio dominio. I libri di logica intuizionistica dimostrano che un enunciato con una derivazione intuizionistica è forzato in ogni mondo di ogni modello di Kripke; prendi per buono questo fatto. Mostra che $w_0$ non forza la formula del bevitore, e che quindi non ha una derivazione intuizionistica. $w_0$ forza $\neg \neg \exists x \, (D(x) \to \forall y \, D(y))$?
:::

::: exercise exr:fnd-hilbert {level=3}
Un sistema di Hilbert per la logica del primo ordine ha le formule costruite con $\to$, $\bot$, $\forall$ e $=$. I suoi assiomi sono H1, H2 e H3 della @def:pnd-hilbert-system per queste formule, più altri quattro. (Q1) è $\forall x \, \varphi \to \varphi[t/x]$ per $t$ sostituibile per $x$ in $\varphi$. (Q2) è $\forall x \, (\psi \to \varphi) \to (\psi \to \forall x \, \varphi)$ per $x$ non libera in $\psi$. (E1) è $x = x$, e (E2) è $x = y \to (\varphi[x/z] \to \varphi[y/z])$ per $x$ e $y$ sostituibili per $z$ in $\varphi$. Le sue due regole sono il modus ponens e la generalizzazione, che deriva $\forall x \, \varphi$ da $\varphi$ senza alcuna condizione.

1. Deriva ciascun assioma in deduzione naturale.
2. Dimostra: se $\vdash_{\mathrm{H}} \varphi$, allora $\vdash \varphi$.
3. Mostra che $P(x) \vdash_{\mathrm{H}} \forall x \, P(x)$ e $P(x) \nvdash \forall x \, P(x)$.
4. Dimostra il teorema di deduzione per $\vdash_{\mathrm{H}}$ nella forma: se $\Gamma \cup \{\sigma\} \vdash_{\mathrm{H}} \varphi$ per un enunciato $\sigma$, allora $\Gamma \vdash_{\mathrm{H}} \sigma \to \varphi$.
:::

::: exercise exr:fnd-gentzen {level=4 source=gentzen1935}
Nel calcolo di [@gentzen1935], le variabili libere e quelle legate provengono da due liste disgiunte, scritte $a, b, \dots$ e $x, y, \dots$. Prendi questa variante del nostro calcolo: ${\forall}\mathrm{I}$ deriva $\forall x \, \varphi[x/a]$ da $\varphi$, dove la variabile propria $a$ non compare in $\forall x \, \varphi[x/a]$ né in un'ipotesi aperta della premessa, e ${\exists}\mathrm{E}$ cambia nello stesso modo.

1. Mostra che ogni passo di ${\forall}\mathrm{I}$ e ${\exists}\mathrm{E}$ della variante può essere sostituito da alcuni passi del nostro calcolo, con la @prop:fnd-renaming.
2. Mostra che $\Gamma \vdash \sigma$ nel nostro calcolo per gli enunciati implica la stessa cosa nella variante.
3. Una derivazione ha la proprietà dei sottoformule quando ogni formula in essa è un'istanza $\chi[t_1/x_1, \dots]$ di una sottoformula $\chi$ della conclusione o di un'ipotesi aperta. Verifica che la derivazione della @prop:fnd-exchange ha la proprietà e che la derivazione della @fig:fnd-drinker non ce l'ha.
:::

::: exercise exr:fnd-vandalen {level=4 source=vandalen2013}
Confronta le regole per l'uguaglianza con quelle di [@vandalen2013]. Sia ${=}\mathrm{E}_{\mathrm{at}}$ la ${=}\mathrm{E}$ ristretta alle sole formule atomiche $\varphi$. Dimostra che ${=}\mathrm{I}$ e ${=}\mathrm{E}_{\mathrm{at}}$, insieme alle altre regole di questo capitolo, derivano ogni istanza di ${=}\mathrm{E}$. Usa l'induzione su $\varphi$ e, a un quantificatore, usa la @prop:fnd-renaming per evitare la cattura delle variabili di $t$ e $u$.
:::
