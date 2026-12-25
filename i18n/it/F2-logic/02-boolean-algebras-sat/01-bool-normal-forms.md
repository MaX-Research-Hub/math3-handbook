---
title: Forme normali
source: content/F2-logic/02-boolean-algebras-sat/01-bool-normal-forms.md
source_hash: "26fecb8c"
translator: agent
reviewed_by: ""
---

In F1 hai letto una formula da una tavola di verità, un termine per ogni riga di valore V (@exr:stmt-dnf). Questa sezione dimostra che il metodo funziona sempre e fornisce un secondo metodo che riscrive una formula mediante le leggi logiche. Mostra anche che una delle due forme normali può essere esponenzialmente più lunga della formula.

## Letterali e clausole

Una disgiunzione lunga $\psi_1 \vee \psi_2 \vee \psi_3$ sta per $((\psi_1 \vee \psi_2) \vee \psi_3)$, e lo stesso vale per $\wedge$. Per le leggi associativa e commutativa della @prop:stmt-laws, il valore non dipende dal raggruppamento né dall'ordine delle parti. La disgiunzione di nessuna formula è $\bot$, e la congiunzione di nessuna formula è $\neg \bot$, così che le regole seguenti valgono anche per $k = 0$.

::: definition def:bool-literal (Letterale e clausola)
Un **letterale** è una variabile $p$ oppure la negazione $\neg p$ di una variabile. I letterali $p$ e $\neg p$ sono complementari, e scriviamo $\overline{\ell}$ per il letterale complementare di $\ell$. Una **clausola** è una disgiunzione $\ell_1 \vee \dots \vee \ell_k$ di letterali. La clausola con $k = 0$ è la clausola vuota $\bot$.
:::

::: lean def:bool-literal
:::

::: definition def:bool-cnf (Forma normale congiuntiva)
Una formula è in **forma normale congiuntiva**, o CNF (dall'inglese *conjunctive normal form*), quando è una congiunzione $C_1 \wedge \dots \wedge C_m$ di clausole.
:::

::: lean def:bool-cnf
:::

::: definition def:bool-dnf (Forma normale disgiuntiva)
Una formula è in **forma normale disgiuntiva**, o DNF (*disjunctive normal form*), quando è una disgiunzione $D_1 \vee \dots \vee D_m$ in cui ogni $D_i$ è una congiunzione di letterali.
:::

::: lean def:bool-dnf
:::

Per esempio, $(p \vee \neg q) \wedge \neg r$ è in CNF con due clausole, e $(p \wedge \neg q) \vee (\neg p \wedge q)$ è in DNF. Un singolo letterale è in entrambe le forme.

Una assegnazione soddisfa una clausola quando assegna il valore 1 ad almeno uno dei suoi letterali, e soddisfa una CNF quando soddisfa ogni clausola. Quindi l'ordine dei letterali in una clausola e le ripetizioni non contano, e lo stesso vale per le clausole di una CNF. I programmi memorizzano una clausola come insieme di letterali e una CNF come insieme di clausole. Con questa visione la clausola vuota non ha letterali e nessuna assegnazione la soddisfa, e la CNF senza clausole è soddisfatta da ogni assegnazione.

## Ogni formula ha entrambe le forme normali

::: theorem thm:bool-normal-form (Forme normali)
Ogni formula $\varphi$ è logicamente equivalente a una formula in DNF e a una formula in CNF, entrambe con variabili in $\operatorname{var}(\varphi)$.
:::

::: proof
Sia $\operatorname{var}(\varphi) = \{p_1, \dots, p_n\}$. Per un'assegnazione $v$ su queste variabili, sia $\mu_v = \ell_1 \wedge \dots \wedge \ell_n$, dove $\ell_i = p_i$ se $v(p_i) = 1$ e $\ell_i = \neg p_i$ se $v(p_i) = 0$. Una assegnazione $w$ soddisfa $\mu_v$ esattamente quando $w$ coincide con $v$ su $p_1, \dots, p_n$. Sia $\delta$ la disgiunzione dei $\mu_v$ sulle assegnazioni $v$ con $\overline{v}(\varphi) = 1$. Allora $w$ soddisfa $\delta$ esattamente quando $w$ coincide su $\operatorname{var}(\varphi)$ con un'assegnazione che soddisfa $\varphi$, e per la @prop:plf-coincidence ciò accade esattamente quando $w$ soddisfa $\varphi$. Quindi $\delta$ è una DNF equivalente a $\varphi$. Se nessuna $v$ soddisfa $\varphi$, allora $\delta = \bot$; per mantenere le variabili di $\varphi$ si può usare $p_1 \wedge \neg p_1$.

Per la CNF, applichiamo la prima parte a $\neg \varphi$: essa fornisce una DNF $\mu_1 \vee \dots \vee \mu_m$ equivalente a $\neg \varphi$. Allora $\varphi$ è equivalente a $\neg(\mu_1 \vee \dots \vee \mu_m)$, e per le leggi di De Morgan (@prop:de-morgan-logic) e la sostituzione (@prop:plf-replacement) a $\neg \mu_1 \wedge \dots \wedge \neg \mu_m$. Per le leggi di De Morgan ancora, $\neg(\ell_1 \wedge \dots \wedge \ell_n)$ è equivalente alla clausola $\overline{\ell_1} \vee \dots \vee \overline{\ell_n}$, poiché $\neg \neg p$ è equivalente a $p$.
:::

::: lean thm:bool-normal-form
:::

La dimostrazione legge la DNF dalla tavola, come in F1: una congiunzione per ogni riga di valore 1 (@fig:bool-dnf-from-table). La CNF ha una clausola per ogni riga di valore 0, e quella clausola esclude la riga.

::: figure fig:bool-dnf-from-table {fig=f2-bool-dnf-from-table width=0.8}
La tavola della funzione di maggioranza di tre variabili, con valore 1 quando almeno due variabili sono 1. Ogni riga di valore 1 fornisce una congiunzione di letterali, e la disgiunzione delle quattro congiunzioni è una DNF della tavola. Ogni riga di valore 0 fornisce una clausola di una CNF.
:::

## Forme normali mediante riscrittura

Una tavola ha $2^n$ righe, quindi la prima dimostrazione è lenta per una formula con molte variabili. Un secondo metodo modifica la formula passo per passo, e ogni passo sostituisce una sottoformula con una equivalente, così per la @prop:plf-replacement il risultato è equivalente a $\varphi$.

::: algorithm alg:bool-cnf (CNF mediante riscrittura)
1. sostituisci ogni $\psi \leftrightarrow \chi$ con $(\neg \psi \vee \chi) \wedge (\psi \vee \neg \chi)$, e ogni $\psi \to \chi$ con $\neg \psi \vee \chi$
2. spingi ogni $\neg$ verso l'interno con $\neg(\psi \wedge \chi) \equiv \neg \psi \vee \neg \chi$, $\neg(\psi \vee \chi) \equiv \neg \psi \wedge \neg \chi$ e $\neg \neg \psi \equiv \psi$, finché $\neg$ compare solo davanti a variabili e $\bot$
3. sostituisci $\neg \bot$ e $\bot$ con la CNF vuota e la clausola vuota
4. distribuisci: sostituisci $\psi \vee (\chi_1 \wedge \chi_2)$ con $(\psi \vee \chi_1) \wedge (\psi \vee \chi_2)$, e il caso speculare, finché nessun $\wedge$ è dentro un $\vee$
:::

Il programma examples/F2/sat esegue i quattro passi in una singola ricorsione. La funzione `cnf(f, pos, vs)` restituisce una CNF di $f$ quando `pos` è vero e una CNF di $\neg f$ quando è falso, così il passo 2 avviene durante la discesa. Il passo 4 è la funzione `product`. Essa trasforma la disgiunzione di due CNF in una CNF, le cui clausole sono le unioni $C \cup D$ di una clausola $C$ della prima e di una clausola $D$ della seconda.

```go file=examples/F2/sat/cnf.go region=cnf
switch f.Kind {
case formula.Var:
    return CNF{{vs.Lit(f.Name, !pos)}}
case formula.Bot:
    if pos {
        return CNF{{}} // the empty clause: value 0
    }
    return CNF{} // no clause: value 1
case formula.Not:
    return cnf(f.A, !pos, vs)
}
A := func(p bool) CNF { return cnf(f.A, p, vs) } // A(true) is a CNF of A, A(false) of ¬A
B := func(p bool) CNF { return cnf(f.B, p, vs) }
switch {
case f.Kind == formula.And && pos: // A ∧ B
    return append(A(true), B(true)...)
case f.Kind == formula.And: // ¬A ∨ ¬B
    return product(A(false), B(false))
case f.Kind == formula.Or && pos: // A ∨ B
    return product(A(true), B(true))
case f.Kind == formula.Or: // ¬A ∧ ¬B
    return append(A(false), B(false)...)
case f.Kind == formula.Imp && pos: // ¬A ∨ B
    return product(A(false), B(true))
case f.Kind == formula.Imp: // A ∧ ¬B
    return append(A(true), B(false)...)
case pos: // (¬A ∨ B) ∧ (A ∨ ¬B)
    return append(product(A(false), B(true)), product(A(true), B(false))...)
}
// ¬(A ↔ B) is (A ∨ B) ∧ (¬A ∨ ¬B)
return append(product(A(true), B(true)), product(A(false), B(false))...)
```

## Il costo della distribuzione

Il passo 4 può moltiplicare la dimensione. Il prodotto di una CNF con $a$ clausole e una CNF con $b$ clausole ha $ab$ clausole. La proposizione seguente mostra che su alcune formule nessun altro metodo fa meglio.

::: proposition prop:bool-cnf-blowup (La CNF può essere esponenzialmente lunga)
Sia $\varphi_n = (p_1 \wedge q_1) \vee \dots \vee (p_n \wedge q_n)$, una DNF con $2n$ letterali. Ogni CNF equivalente a $\varphi_n$ ha almeno $2^n$ clausole.
:::

::: proof
Sia $\psi$ una CNF equivalente a $\varphi_n$. Per ogni scelta $x = (x_1, \dots, x_n)$ con $x_i \in \{p_i, q_i\}$, sia $v_x$ l'assegnazione che assegna 0 a $x_1, \dots, x_n$ e 1 alle altre $n$ variabili. Allora $v_x$ rende falsa ogni $p_i \wedge q_i$, quindi $\overline{v_x}(\psi) = 0$, e qualche clausola $C_x$ di $\psi$ ha valore 0 rispetto a $v_x$.

Affermiamo che $C_x$ contiene il letterale $x_i$ per ogni $i$. Se non fosse così, sia $w$ l'assegnazione $v_x$ con $x_i$ cambiato in 1. Allora $w$ rende vera $p_i \wedge q_i$, quindi $w$ soddisfa $\psi$ e $C_x$. Ma $w$ e $v_x$ differiscono solo in $x_i$, e $C_x$ non contiene né $x_i$ (per ipotesi) né $\neg x_i$ (che ha valore 1 rispetto a $v_x$). Quindi $C_x$ ha lo stesso valore 0 rispetto a $w$, una contraddizione. Inoltre $C_x$ non contiene alcun letterale $y$ con $v_x(y) = 1$, poiché $C_x$ è falsa rispetto a $v_x$. Quindi le variabili che compaiono in $C_x$ come letterali positivi sono esattamente $x_1, \dots, x_n$. Scelte diverse $x$ danno clausole diverse $C_x$, e le scelte sono $2^n$.
:::

Il metodo di `product` fornisce esattamente $2^n$ clausole per $\varphi_n$, quindi il limite è stretto. La @fig:bool-cnf-blowup confronta le due dimensioni. La CNF è la forma di cui hanno bisogno gli algoritmi di soddisfacibilità della @sec:bool-sat e della @sec:bool-dpll, e la @sec:bool-sat mostra come evitare l'esplosione se si richiede meno dell'equivalenza.

::: figure fig:bool-cnf-blowup {fig=f2-bool-cnf-blowup width=0.5}
La dimensione di $\varphi_n = (p_1 \wedge q_1) \vee \dots \vee (p_n \wedge q_n)$ a confronto con il numero di clausole della sua CNF più corta, per $n$ da 1 a 10, su scala logaritmica. La formula ha $2n$ letterali, e la CNF ha $2^n$ clausole.
:::

::: check chk:bool-normal-forms
1. Quali di queste sono in CNF e quali in DNF: $p \wedge \neg q$, $(p \vee q) \wedge \neg r$, $\neg(p \vee q)$, $(p \wedge q) \vee r$?
2. Leggi una DNF e una CNF di $p \leftrightarrow q$ dalla sua tavola.
3. Quante clausole fornisce la funzione `product` per la disgiunzione di una CNF con 3 clausole e una CNF con 4 clausole?
:::
