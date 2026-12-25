---
title: Correttezza
source: content/F2-logic/04-propositional-completeness/01-psc-soundness.md
source_hash: "3d070491"
translator: agent
reviewed_by: ""
---

Ogni regola della deduzione naturale è stata scelta in modo che coincida con le tavole di verità. In questa sezione trasformiamo tale osservazione in un teorema e usiamo il teorema per dimostrare che alcune formule non sono derivabili.

## Il teorema di correttezza

Come nel Capitolo 3, una derivazione legge $\neg \varphi$ come $\varphi \to \bot$ e $\varphi \leftrightarrow \psi$ come $(\varphi \to \psi) \wedge (\psi \to \varphi)$. Queste forme hanno gli stessi valori per ogni assegnazione, poiché $\max(1 - a, 0) = 1 - a$. Quindi la lettura non cambia alcun valore, e possiamo trattare solo i connettivi $\wedge$, $\vee$, $\to$ e la costante $\bot$.

::: theorem thm:psc-soundness (Correttezza)
Per ogni insieme $\Gamma$ di formule e ogni formula $\varphi$: se $\Gamma \vdash \varphi$, allora $\Gamma \models \varphi$.
:::

Il **teorema di correttezza** afferma che le derivazioni non conducono mai da ipotesi vere a una conclusione falsa. La sua dimostrazione richiede un enunciato più forte, relativa a ogni derivazione e alle sue ipotesi aperte. Le ipotesi aperte di una derivazione possono cambiare da una premessa alla conclusione, e l'induzione deve seguirle.

::: proof
Per una derivazione $D$ con conclusione $\varphi$ e insieme $A$ delle ipotesi aperte, sia $P(D)$ l'enunciato: ogni assegnazione di verità $v$ che soddisfa le formule di tutte le coppie in $A$ soddisfa $\varphi$. Dimostriamo $P(D)$ per ogni $D$ per induzione sulle derivazioni (@lem:pnd-induction-derivations). Allora il teorema segue: se $D$ deriva $\varphi$ da $\Gamma$, le formule di $A$ appartengono a $\Gamma$, quindi ogni $v$ che soddisfa $\Gamma$ le soddisfa, e così $\overline{v}(\varphi) = 1$.

Una derivazione con un solo nodo $\varphi$ ha $A = \{(\varphi, n)\}$, e $P$ vale. Ora sia $D$ una derivazione che termina con una regola, siano $D_1, \dots, D_k$ le derivazioni delle sue premesse con ipotesi aperte $A_1, \dots, A_k$, e supponiamo che $P$ valga per ogni $D_i$. Fissiamo un'assegnazione $v$ che soddisfa le formule di $A$. Per ogni premessa in cui la regola non scarica nulla, $A_i \subseteq A$, quindi $v$ soddisfa le formule di $A_i$ e la premessa è vera rispetto a $v$. Verifichiamo ogni regola.

1. ${\wedge}\mathrm{I}$, ${\wedge}\mathrm{E}$, ${\vee}\mathrm{I}$ e ${\to}\mathrm{E}$ non scaricano nulla. Le loro premesse sono vere rispetto a $v$, e le tavole di verità danno la conclusione: $\min(a, b) = 1$ quando $a = b = 1$; $a = 1$ quando $\min(a, b) = 1$; $\max(a, b) = 1$ quando $a = 1$; e $b = 1$ quando $a = 1$ e $\max(1 - a, b) = 1$.
2. ${\bot}\mathrm{E}$. La sua premessa $\bot$ sarebbe vera rispetto a $v$, il che è impossibile. Quindi nessuna $v$ soddisfa le formule di $A$, e $P(D)$ vale.
3. ${\to}\mathrm{I}^n$, con conclusione $\varphi \to \psi$. Se $\overline{v}(\varphi) = 0$, allora $\overline{v}(\varphi \to \psi) = 1$. Se $\overline{v}(\varphi) = 1$, allora $v$ soddisfa le formule di $A_1$, perché $A_1 \subseteq A \cup \{(\varphi, n)\}$. Per $P(D_1)$, $\overline{v}(\psi) = 1$, quindi $\overline{v}(\varphi \to \psi) = 1$.
4. ${\vee}\mathrm{E}^{m, n}$, con premesse $\varphi \vee \psi$, $\chi$ e $\chi$. La prima premessa non scarica nulla, quindi $\overline{v}(\varphi \vee \psi) = 1$. Supponiamo $\overline{v}(\varphi) = 1$. Allora $v$ soddisfa le formule di $A_2 \subseteq A \cup \{(\varphi, m)\}$, e $P(D_2)$ dà $\overline{v}(\chi) = 1$. Il caso $\overline{v}(\psi) = 1$ usa $D_3$ nello stesso modo.
5. $\mathrm{RAA}^n$, con conclusione $\varphi$. Se $\overline{v}(\varphi) = 0$, allora $\overline{v}(\neg \varphi) = 1$, e $v$ soddisfa le formule di $A_1 \subseteq A \cup \{(\neg \varphi, n)\}$. Per $P(D_1)$, $\overline{v}(\bot) = 1$, il che è impossibile. Quindi $\overline{v}(\varphi) = 1$.

Quindi $P(D)$ vale in ogni caso.
:::

::: lean thm:psc-soundness
:::

Il caso di ${\to}\mathrm{I}$ mostra perché l'enunciato deve parlare delle ipotesi aperte e non solo di $\Gamma$. All'interno della derivazione, la premessa $\psi$ dipende dall'ipotesi aggiuntiva $\varphi$, e non è necessariamente vera rispetto a $v$. L'induzione segue l'ipotesi dalla foglia fino alla regola che la scarica.

## Dimostrare che una formula non è derivabile

La correttezza trasforma una questione su tutte le derivazioni in una questione su una singola assegnazione. Per dimostrare $\Gamma \nvdash \varphi$, non possiamo elencare le derivazioni, poiché ce ne sono infinite. Ma se troviamo un'assegnazione $v$ che soddisfa $\Gamma$ e dà a $\varphi$ il valore $0$, allora $\Gamma \not\models \varphi$, e per la correttezza $\Gamma \nvdash \varphi$. Una tale $v$ è un *contromodello*.

::: example ex:psc-converse (Un viceversa non è derivabile)
La variabile $p$ è derivabile da $p \to q$ e $q$? A parole, il passo è «se piove, la strada è bagnata; la strada è bagnata; quindi piove», che non è valido. L'assegnazione $v(p) = 0$, $v(q) = 1$ dà a $p \to q$ e $q$ il valore $1$ e a $p$ il valore $0$. Quindi $p \to q, q \not\models p$, e per la correttezza $p \to q, q \nvdash p$. La @fig:psc-countermodel mostra la tavola, con il contromodello nella terza riga.
:::

::: figure fig:psc-countermodel {fig=f2-psc-countermodel width=0.7}
La tavola delle due ipotesi $p \to q$ e $q$ e della conclusione $p$. Nelle righe in cui entrambe le ipotesi hanno valore $1$, la conclusione deve avere valore $1$ perché si tratti di una conseguenza. La riga evidenziata $p = 0$, $q = 1$ lo contraddice. È un contromodello, e per la correttezza non esiste nessuna derivazione di $p$ da $p \to q$ e $q$.
:::

Lo stesso metodo dimostra che le regole del Capitolo 3 non possono derivare $\bot$ senza ipotesi: ogni assegnazione dà a $\bot$ il valore $0$. Un contromodello è un certificato breve di non derivabilità, come una derivazione è un certificato di derivabilità. Un programma trova un contromodello mediante ricerca. Verifica se $\Gamma \cup \{\neg \varphi\}$ è soddisfacibile (@prop:plf-consequence-unsat), con gli strumenti del Capitolo 2.

::: algorithm alg:psc-countermodel (Ricerca di un contromodello)
Ingresso: un insieme finito $\Gamma$ di formule e una formula $\varphi$. Uscita: un'assegnazione $v$ che soddisfa $\Gamma$ con $\overline{v}(\varphi) = 0$, oppure la risposta che $\Gamma \models \varphi$.

1. $C \gets$ le clausole della trasformazione di Tseitin di ogni formula di $\Gamma$ e di $\neg \varphi$, con variabili nuove, diverse da formula a formula
2. esegui DPLL su $C$; se segnala che $C$ è insoddisfacibile, restituisci «$\Gamma \models \varphi$»
3. altrimenti, restituisci i valori dell'assegnazione trovata sulle variabili di $\Gamma$ e $\varphi$
:::

La trasformazione di Tseitin preserva la soddisfacibilità (@prop:bool-tseitin), e le clausole di formule diverse condividono solo le variabili delle formule stesse. Quindi $C$ è soddisfacibile esattamente quando lo è $\Gamma \cup \{\neg \varphi\}$. Il pacchetto examples/F2/sat realizza l'algoritmo con le funzioni `Tseitin` e `DPLL` del Capitolo 2:

```go file=examples/F2/sat/countermodel.go region=countermodel
var vs Vars
var c CNF
for _, g := range gamma {
    c = append(c, Tseitin(g, &vs)...)
}
c = append(c, Tseitin(formula.Neg(phi), &vs)...)
v, ok := DPLL(c, len(vs.Names), &Stats{})
if !ok {
    return nil, false // Γ ∪ {¬φ} is unsatisfiable, so Γ ⊨ φ
}
a := formula.Assignment{}
for k, name := range vs.Names {
    if name[0] != '_' { // skip the new variables of the Tseitin transformation
        a[name] = v[k+1]
    }
}
return a, true
```

I test del pacchetto eseguono `Countermodel` sulle tautologie del Capitolo 1 di F1, dove non trova contromodello, e su coppie casuali $\Gamma$, $\varphi$, dove coincide con la tavola di verità. Quando restituisce «$\Gamma \models \varphi$», la @sec:psc-completeness garantisce che esiste una derivazione. Il programma non la costruisce.

## Una tavola di tre valori

Il Capitolo 3 ha affermato che ogni derivazione della legge di Peirce usa RAA (@prop:pnd-peirce), e che $p \vee \neg p$ non ha una derivazione intuizionistica. La correttezza con i valori $0$ e $1$ non può dimostrarlo, poiché queste formule sono tautologie. Cambiamo i valori. Prendiamo i tre valori $0 < \tfrac{1}{2} < 1$ e definiamo funzioni su di essi:
$$ a \wedge b = \min(a, b), \qquad a \vee b = \max(a, b), \qquad a \to b = \begin{cases} 1 & \text{se } a \leq b, \\ b & \text{se } a > b, \end{cases} \qquad \bot = 0. $$
Su $0$ e $1$ queste sono le tavole di verità del Capitolo 1. Con $\neg a = a \to 0$ si ottiene $\neg 0 = 1$ e $\neg \tfrac{1}{2} = \neg 1 = 0$. Un'assegnazione a tre valori $w$ assegna a ogni variabile uno dei tre valori, e si estende a tutte le formule mediante queste funzioni, come nel @thm:plf-valuation-extension. Scriviamo $\overline{w}(\varphi)$ per il valore di $\varphi$.

::: proposition prop:psc-peirce-not-intuitionistic (Tre valori e logica intuizionistica)
Sia $D$ una derivazione intuizionistica con conclusione $\varphi$ e ipotesi aperte $A$. Per ogni assegnazione a tre valori $w$, $\overline{w}(\varphi) \geq \min \{\overline{w}(\chi) : (\chi, n) \in A\}$, dove il minimo dell'insieme vuoto è $1$. In particolare, se $\vdash_{\mathrm{i}} \varphi$, allora $\overline{w}(\varphi) = 1$ per ogni $w$. Quindi nessuna delle
$$ p \vee \neg p, \qquad \neg \neg p \to p, \qquad ((p \to q) \to p) \to p $$
è derivabile senza RAA.
:::

::: proof
Due fatti sui tre valori sorreggono la dimostrazione. Primo, per ogni $a$, $b$, $c$: $\min(c, a) \leq b$ se e solo se $c \leq (a \to b)$. Se $a \leq b$, valgono entrambi i membri. Se $a > b$, il secondo membro dice $c \leq b$, e $\min(c, a) \leq b$ vale esattamente quando $c \leq b$, poiché $a > b$. Secondo, $\min(c, \max(a, b)) = \max(\min(c, a), \min(c, b))$, come per numeri qualsiasi.

Sia $m(A)$ il minimo dei valori delle formule di $A$. Dimostriamo $\overline{w}(\varphi) \geq m(A)$ per induzione su $D$, come nella dimostrazione del @thm:psc-soundness. Per una derivazione con un solo nodo è chiaro. Per ${\wedge}\mathrm{I}$, ${\wedge}\mathrm{E}$ e ${\vee}\mathrm{I}$ l'affermazione segue dalle proprietà di $\min$ e $\max$. Per ${\to}\mathrm{E}$, il primo fatto con $c = (a \to b)$ dà $\min(a \to b, a) \leq b$. Per ${\bot}\mathrm{E}$, $m(A) \leq \overline{w}(\bot) = 0$, quindi $m(A) = 0$. Per ${\to}\mathrm{I}^n$ con conclusione $\varphi \to \psi$: $A_1 \subseteq A \cup \{(\varphi, n)\}$, quindi $\min(m(A), \overline{w}(\varphi)) \leq m(A_1) \leq \overline{w}(\psi)$, e il primo fatto dà $m(A) \leq \overline{w}(\varphi \to \psi)$. Per ${\vee}\mathrm{E}$, sia $m = m(A)$. Allora $m \leq \max(\overline{w}(\varphi), \overline{w}(\psi))$, e $\min(m, \overline{w}(\varphi)) \leq \overline{w}(\chi)$ e $\min(m, \overline{w}(\psi)) \leq \overline{w}(\chi)$ per le altre due premesse. Il secondo fatto dà $m = \min(m, \max(\overline{w}(\varphi), \overline{w}(\psi))) \leq \overline{w}(\chi)$.

Ora sia $w(p) = \tfrac{1}{2}$ e $w(q) = 0$. Allora $\overline{w}(p \vee \neg p) = \max(\tfrac{1}{2}, 0) = \tfrac{1}{2}$ e $\overline{w}(\neg \neg p \to p) = (1 \to \tfrac{1}{2}) = \tfrac{1}{2}$. Per la legge di Peirce, $p \to q = 0$, quindi $(p \to q) \to p = 1$, e la formula intera ha valore $1 \to \tfrac{1}{2} = \tfrac{1}{2}$. Nessuna delle tre ha valore $1$.
:::

::: lean prop:psc-peirce-not-intuitionistic
:::

La regola RAA è il punto in cui la dimostrazione si interrompe, e deve interrompersi, poiché RAA deriva tutte e tre le formule. Nella derivazione di $\neg \neg p \to p$, RAA deriva $p$ da una derivazione di $\bot$ da $\neg \neg p$ e $\neg p$. Sotto $w(p) = \tfrac{1}{2}$, l'ipotesi $\neg p$ ha valore $0$, quindi l'enunciato sulla premessa dice solo $0 \geq 0$. Ma la conclusione $p$ ha l'unica ipotesi aperta $\neg \neg p$, di valore $1$, e $p$ ha valore $\tfrac{1}{2}$. La @fig:psc-three-valued dà i calcoli. I tre valori formano una piccola algebra di Heyting, e la dimostrazione funziona per ogni algebra di Heyting al posto di questi tre valori. I modelli di Kripke svolgono lo stesso lavoro per tutte le formule che la logica intuizionistica non deriva [@vandalen2013].

::: figure fig:psc-three-valued {fig=f2-psc-three-valued width=0.95}
A sinistra: la tavola di $a \to b$ sui valori $0$, $\tfrac{1}{2}$ e $1$. I quattro valori agli angoli sono la tavola classica. A destra: i valori delle tre formule della @prop:psc-peirce-not-intuitionistic rispetto a $w(p) = \tfrac{1}{2}$, $w(q) = 0$, calcolati dall'interno verso l'esterno. Ogni formula termina con il valore $\tfrac{1}{2}$, non $1$.
:::

::: check chk:psc-soundness
1. Trova un contromodello che mostri che $p \vee q \nvdash p \wedge q$.
2. Nella dimostrazione del @thm:psc-soundness, quale caso usa che $\bot$ è falso rispetto a ogni assegnazione?
3. Calcola il valore di $\neg \neg (p \vee \neg p)$ rispetto a $w(p) = \tfrac{1}{2}$. Il risultato si accorda con $\vdash_{\mathrm{i}} \neg \neg (p \vee \neg p)$ del Capitolo 3?
:::
