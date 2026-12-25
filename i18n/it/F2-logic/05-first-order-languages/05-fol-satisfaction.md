---
title: Soddisfazione
source: content/F2-logic/05-first-order-languages/05-fol-satisfaction.md
source_hash: "c591f8f7"
translator: agent
reviewed_by: ""
---

Una struttura dà un significato ai simboli di un linguaggio, ma non alle variabili. La formula $x < y$ è vera in $(\mathbb{N}, <)$ per alcuni valori di $x$ e $y$ e falsa per altri. Perciò fissiamo dapprima dei valori per le variabili. A quel punto il valore di ogni termine e la verità di ogni formula seguono per ricorsione, come il valore $\overline{v}(\varphi)$ di una formula proposizionale seguiva da un'assegnazione di verità $v$.

## Assegnazioni di variabili e valori dei termini

::: definition def:fol-assignment (Assegnazione di variabili)
Sia $\mathfrak{A}$ una struttura di universo $A$. Un'**assegnazione di variabili** per $\mathfrak{A}$ è una funzione $s$ dall'insieme delle variabili in $A$. Per una variabile $x$ e un elemento $a \in A$, l'assegnazione $s(x \mid a)$ è l'assegnazione che coincide con $s$ in ogni variabile diversa da $x$ e che prende il valore $a$ in $x$.
:::

::: lean def:fol-assignment
:::

Quindi $s(x \mid a)(x) = a$, e $s(x \mid a)(y) = s(y)$ per $y \neq x$. L'assegnazione $s(x \mid a)(y \mid b)$ cambia prima $x$ e poi $y$. Quando $x \neq y$, l'ordine dei due cambi non conta, e $s(x \mid a)(y \mid b) = s(y \mid b)(x \mid a)$. Quando $x = y$, vince il secondo cambio: $s(x \mid a)(x \mid b) = s(x \mid b)$.

::: proposition prop:fol-term-value (Il valore di un termine)
Sia $\mathfrak{A}$ una struttura e $s$ un'assegnazione per $\mathfrak{A}$. Esiste esattamente una funzione $t \mapsto t^{\mathfrak{A}}[s]$ dai termini in $A$ tale che:

1. $x^{\mathfrak{A}}[s] = s(x)$ per ogni variabile $x$;
2. $c^{\mathfrak{A}}[s] = c^{\mathfrak{A}}$ per ogni simbolo di costante $c$;
3. $(f t_1 \cdots t_n)^{\mathfrak{A}}[s] = f^{\mathfrak{A}}(t_1^{\mathfrak{A}}[s], \dots, t_n^{\mathfrak{A}}[s])$ per ogni simbolo di funzione $f$ di arità $n$ e termini $t_1, \dots, t_n$.
:::

::: proof
Le tre clausole definiscono il valore per ricorsione sui termini. Per il @thm:fol-unique-readability ogni termine ha esattamente una delle tre forme e le sue parti sono determinate, quindi la ricorsione dà esattamente una funzione, come nella dimostrazione del @thm:plf-recursion-formulas.
:::

::: lean prop:fol-term-value
:::

L'elemento $t^{\mathfrak{A}}[s]$ è il *valore* di $t$ in $\mathfrak{A}$ rispetto a $s$. Per il termine $(x + S(0)) \cdot y$ dell'@ex:fol-term in $\mathfrak{N}$, con $s(x) = 2$ e $s(y) = 3$, le clausole danno $0^{\mathfrak{N}}[s] = 0$, poi $S(0)^{\mathfrak{N}}[s] = 1$, poi $(x + S(0))^{\mathfrak{N}}[s] = 3$, e il valore è $3 \cdot 3 = 9$. Il calcolo segue l'albero di formazione della @fig:fol-term-tree dalle foglie alla radice. Nella struttura $\mathfrak{A}$ della @fig:fol-structure-tables il termine chiuso $f(f(c))$ ha valore $f^{\mathfrak{A}}(f^{\mathfrak{A}}(0)) = f^{\mathfrak{A}}(1) = 2$ per ogni assegnazione.

## La definizione di Tarski

::: definition def:fol-satisfaction (Soddisfazione)
Sia $\mathfrak{A}$ una $\mathcal{L}$-struttura. La **relazione di soddisfazione** $\mathfrak{A} \models \varphi[s]$, che si legge «$\mathfrak{A}$ soddisfa $\varphi$ rispetto a $s$», tra le formule $\varphi$ di $\mathcal{L}$ e le assegnazioni $s$ per $\mathfrak{A}$, è definita per ricorsione su $\varphi$:

1. $\mathfrak{A} \models \bot[s]$ non vale per nessuna $s$;
2. $\mathfrak{A} \models (t_1 = t_2)[s]$ quando $t_1^{\mathfrak{A}}[s] = t_2^{\mathfrak{A}}[s]$;
3. $\mathfrak{A} \models R(t_1, \dots, t_n)[s]$ quando $(t_1^{\mathfrak{A}}[s], \dots, t_n^{\mathfrak{A}}[s]) \in R^{\mathfrak{A}}$;
4. $\mathfrak{A} \models \neg \psi[s]$ quando non vale $\mathfrak{A} \models \psi[s]$;
5. $\mathfrak{A} \models (\psi \wedge \chi)[s]$ quando $\mathfrak{A} \models \psi[s]$ e $\mathfrak{A} \models \chi[s]$, e analogamente per le tavole di verità di $\vee$, $\to$ e $\leftrightarrow$;
6. $\mathfrak{A} \models \forall x \, \psi[s]$ quando $\mathfrak{A} \models \psi[s(x \mid a)]$ per ogni $a \in A$;
7. $\mathfrak{A} \models \exists x \, \psi[s]$ quando $\mathfrak{A} \models \psi[s(x \mid a)]$ per un certo $a \in A$.
:::

::: lean def:fol-satisfaction
:::

Le clausole da 1 a 5 sono le regole proposizionali del @thm:plf-valuation-extension, con le formule atomiche al posto delle variabili. Le clausole 6 e 7 sono nuove. Cambiano l'assegnazione: per decidere $\forall x \, \psi$ rispetto a $s$, decidiamo $\psi$ rispetto a molte altre assegnazioni, una per ogni elemento di $A$. Perciò la ricorsione definisce, per ogni formula $\psi$, l'insieme di tutte le assegnazioni che soddisfano $\psi$, e lo fa per tutte le assegnazioni in una volta sola. La definizione è una ricorsione sulle formule nel senso del @thm:plf-recursion-formulas, con valori negli insiemi delle assegnazioni, e la @prop:fol-formula-readability la rende ben definita.

La definizione spiega i quantificatori con le parole «per ogni» e «per qualche» del metalinguaggio, che F1 usava. Non li riduce a qualcosa di più semplice. Il suo scopo è un altro: fissa, una volta per tutte le formule, che cosa sia la verità in una struttura, così che possiamo dimostrare teoremi su tutte le formule per induzione.

::: example ex:fol-satisfaction (Enunciati in due strutture finite)
Nella struttura $\mathfrak{A}$ della @fig:fol-structure-tables:

1. $\mathfrak{A} \models \forall x \, R(x, f(x))$, poiché le coppie $(a, f^{\mathfrak{A}}(a))$ sono $(0, 1)$, $(1, 2)$, $(2, 3)$ e $(3, 1)$, e ciascuna appartiene a $R^{\mathfrak{A}}$.
2. $\mathfrak{A} \models \exists x \, \forall y \, \neg R(y, x)$, con testimone $x = 0$: la colonna $0$ della tabella di $R^{\mathfrak{A}}$ non contiene alcun $1$.
3. $\mathfrak{A} \models \forall x \, \neg (f(x) = c)$, poiché $f^{\mathfrak{A}}$ assume i valori $1$, $2$, $3$ e $1$, mai $0$. Quindi $\mathfrak{A} \models \forall x \, \exists y \, (f(y) = x)$ non vale per $x = 0$: la funzione $f^{\mathfrak{A}}$ non è suriettiva.
4. $\mathfrak{A} \models \forall x \, \forall y \, (R(x, y) \to R(y, x))$ non vale per $x = 0$ e $y = 1$.

Nel grafo $\mathfrak{G}$ della @fig:fol-digraph-structure ogni vertice ha un arco uscente, quindi $\mathfrak{G} \models \forall x \, \exists y \, E(x, y)$. Il vertice $d$ non ha archi entranti, quindi $\forall y \, \exists x \, E(x, y)$ non vale in $\mathfrak{G}$. L'ordine dei quantificatori conta.
:::

La @fig:fol-satisfaction-recursion mostra la ricorsione all'opera su $\forall x \, \exists y \, (x < y)$ nell'ordine su quattro elementi. Ogni $\forall$ e ogni $\exists$ si dirama sull'universo, e le foglie sono formule atomiche rispetto ad assegnazioni complete.

::: figure fig:fol-satisfaction-recursion {fig=f2-fol-satisfaction-recursion width=0.95}
La soddisfazione di $\forall x \, \exists y \, (x < y)$ in $(\{0, 1, 2, 3\}, <)$. La radice si dirama sul valore $a$ di $x$, e ogni nodo $\exists y$ si dirama sul valore $b$ di $y$. Una foglia è la formula atomica $x < y$ rispetto a $s(x \mid a)(y \mid b)$, vera o falsa. Il nodo $\exists y$ è vero quando una delle sue foglie è vera. Per $a = 3$ nessuna foglia è vera, quindi la radice è falsa.
:::

## Contano solo le variabili libere

La verità di $\exists y \, (x < y)$ rispetto a $s$ dipende da $s(x)$ e da nient'altro: il valore $s(y)$ viene rimpiazzato nella clausola 7, e le altre variabili non compaiono. Questo vale in generale.

::: theorem thm:fol-coincidence (Lemma di coincidenza)
Sia $\mathfrak{A}$ una struttura, $\varphi$ una formula e $s_1$, $s_2$ assegnazioni che coincidono su $\operatorname{FV}(\varphi)$. Allora $\mathfrak{A} \models \varphi[s_1]$ se e solo se $\mathfrak{A} \models \varphi[s_2]$.
:::

::: proof
Prima di tutto ci serve lo stesso fatto per i termini: se $s_1$ e $s_2$ coincidono su $\operatorname{var}(t)$, allora $t^{\mathfrak{A}}[s_1] = t^{\mathfrak{A}}[s_2]$. Lo si dimostra per induzione sui termini (@exr:fol-coincidence-terms). Ora dimostriamo l'affermazione per induzione su $\varphi$, per tutte le coppie $s_1$, $s_2$ in una volta.

Per una formula atomica $R(t_1, \dots, t_n)$, l'insieme $\operatorname{FV}(\varphi)$ contiene $\operatorname{var}(t_i)$ per ogni $i$, per il @lem:fol-free-variables. Quindi $t_i^{\mathfrak{A}}[s_1] = t_i^{\mathfrak{A}}[s_2]$ per ogni $i$, e i due membri della clausola 3 coincidono. Analogamente per le formule $t_1 = t_2$ e $\bot$. I connettivi seguono dall'ipotesi induttiva, poiché $\operatorname{FV}(\psi)$ e $\operatorname{FV}(\chi)$ sono sottoinsiemi di $\operatorname{FV}((\psi \circ \chi))$.

Sia $\varphi = \forall x \, \psi$, così che $\operatorname{FV}(\varphi) = \operatorname{FV}(\psi) \setminus \{x\}$. Per ogni $a \in A$, le assegnazioni $s_1(x \mid a)$ e $s_2(x \mid a)$ coincidono su $\operatorname{FV}(\psi)$: in $x$ entrambe hanno valore $a$, e in ogni altra variabile di $\operatorname{FV}(\psi)$ coincidono con $s_1$ e $s_2$, che lì coincidono. Per l'ipotesi induttiva $\mathfrak{A} \models \psi[s_1(x \mid a)]$ se e solo se $\mathfrak{A} \models \psi[s_2(x \mid a)]$, per ogni $a$. Quindi le due condizioni della clausola 6 coincidono. Il caso $\exists x \, \psi$ è analogo con la clausola 7.
:::

::: lean thm:fol-coincidence
:::

Per un enunciato $\sigma$ l'insieme $\operatorname{FV}(\sigma)$ è vuoto, quindi tutte le assegnazioni vi coincidono. Allora o ogni assegnazione soddisfa $\sigma$ o nessuna lo soddisfa. Scriviamo $\mathfrak{A} \models \sigma$, e diciamo che $\sigma$ è *vero* in $\mathfrak{A}$, quando ogni assegnazione soddisfa $\sigma$, e che $\sigma$ è falso in $\mathfrak{A}$ negli altri casi. Quindi un enunciato è vero o falso in una struttura, come una proposizione di F1 è vera o falsa.

Per una formula $\varphi(x_1, \dots, x_n)$ ed elementi $a_1, \dots, a_n \in A$, scriviamo $\mathfrak{A} \models \varphi[a_1, \dots, a_n]$ quando $\mathfrak{A} \models \varphi[s]$ per un'assegnazione $s$ con $s(x_i) = a_i$ per ogni $i$. Per il @thm:fol-coincidence la scelta di $s$ sulle altre variabili non conta. Per esempio, $\mathfrak{N} \models \exists z \, (x + S(z) = y)[2, 5]$ con testimone $z = 2$, e in generale $\mathfrak{N} \models \exists z \, (x + S(z) = y)[a, b]$ esattamente quando $a < b$. La formula definisce l'ordine usando solo $+$ e $S$. Il Capitolo 9 studia gli insiemi che le formule definiscono in questo modo.

## La soddisfazione con un programma

Per una struttura finita la definizione è un algoritmo. Ogni clausola pone un numero finito di domande su formule più piccole, e le clausole 6 e 7 provano gli elementi uno dopo l'altro.

::: algorithm alg:fol-eval (Soddisfazione in una struttura finita)
Ingresso: una struttura finita $\mathfrak{A}$ di universo $\{0, 1, \dots, n - 1\}$, una formula $\varphi$ e un'assegnazione $s$ sulle variabili di $\varphi$. Uscita: la risposta alla domanda se vale $\mathfrak{A} \models \varphi[s]$.

1. se $\varphi$ è atomica, calcola i valori dei suoi termini con la @prop:fol-term-value e verifica la clausola 2 o la 3; $\bot$ dà falso
2. se $\varphi$ è $\neg \psi$ o $(\psi \circ \chi)$, valuta $\psi$ e $\chi$ rispetto a $s$ e applica la tavola di verità del connettivo
3. se $\varphi$ è $\exists x \, \psi$: per $a = 0, 1, \dots, n - 1$, valuta $\psi$ rispetto a $s(x \mid a)$ e restituisci vero al primo $a$ che dà vero; restituisci falso se nessuno lo dà
4. se $\varphi$ è $\forall x \, \psi$: per $a = 0, 1, \dots, n - 1$, valuta $\psi$ rispetto a $s(x \mid a)$ e restituisci falso al primo $a$ che dà falso; restituisci vero se nessuno lo dà
:::

Una sottoformula di $\varphi$ che sta sotto $k$ quantificatori viene valutata al massimo $n^k$ volte, una per ogni scelta dei valori di quelle $k$ variabili. Quindi l'algoritmo valuta al massimo $|\varphi| \cdot n^{\operatorname{qd}(\varphi)}$ sottoformule, dove $|\varphi|$ è la lunghezza di $\varphi$. Il costo cresce in fretta con la profondità dei quantificatori: un enunciato con quattro quantificatori annidati su una struttura con $100$ elementi richiede fino a $10^8$ passi. La funzione `Sat` di examples/F2/fol realizza l'algoritmo. La sua parte relativa ai quantificatori modifica direttamente l'applicazione `s`, e alla fine ripristina il vecchio valore:

```go file=examples/F2/fol/eval.go region=eval
want := f.Kind == Ex // ∃ looks for an element that satisfies the body, ∀ for one that does not
old, had := s[f.Var]
found := false
for a := 0; a < m.N && !found; a++ {
    s[f.Var] = a // the assignment s(x | a)
    found = m.Sat(f.A, s) == want
}
if had {
    s[f.Var] = old
} else {
    delete(s, f.Var)
}
return found == want
```

I test verificano gli enunciati dell'@ex:fol-satisfaction. In $\mathbb{Z}_5$ confermano che $\forall x \, (\neg (x = 0) \to \exists y \, (x \cdot y = 1))$ e $\forall x \, \forall y \, (x \cdot y = 0 \to (x = 0 \vee y = 0))$ sono veri, e che $\forall x \, \exists y \, (y \cdot y = x)$ è falso, poiché $2$ non è un quadrato modulo $5$.

Per una struttura infinita, le clausole 6 e 7 variano su infiniti elementi, e la definizione non dà alcun algoritmo. Questo non è un difetto della definizione. Il Capitolo 11 mostra che l'insieme degli enunciati veri in $\mathfrak{N}$ non può nemmeno essere definito da una formula aritmetica.

::: check chk:fol-satisfaction
1. In $\mathfrak{A}$, stabilisci se valgono $\exists x \, R(x, x)$ e $\forall x \, (\neg (x = c) \to \exists y \, R(y, x))$.
2. In $\mathfrak{G}$, stabilisci se valgono $\forall x \, \forall y \, (E(x, y) \to \neg E(y, x))$ e $\exists x \, \forall y \, \neg E(y, x)$.
3. Sia $s(x) = 1$ e $s(y) = 0$ in $(\{0, 1, 2, 3\}, <)$. Stabilisci se valgono $\exists y \, (x < y)[s]$ e $(x < y)[s]$, e spiega perché le due risposte differiscono nel modo di usare $s(y)$.
:::
