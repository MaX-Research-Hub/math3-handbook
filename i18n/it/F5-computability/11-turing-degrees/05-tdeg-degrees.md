---
title: I gradi di Turing
source: content/F5-computability/11-turing-degrees/05-tdeg-degrees.md
source_hash: "1e042cb3"
translator: agent
reviewed_by: ""
---

La Turing-riducibilità è un preordine (@prop:ahier-preorder), quindi raggruppa gli insiemi in gradi come faceva $\le_m$.

::: definition def:tdeg-turing-degree (Grado di Turing)
Il **grado di Turing** di un insieme $A$ è $\deg(A) = \{ B : B \equiv_T A \}$. Scriviamo $\deg(A) \le \deg(B)$ se $A \le_T B$, e $\deg(A) < \deg(B)$ se $A <_T B$. Siano $\mathbf{0} = \deg(\emptyset)$ e $\mathbf{0}' = \deg(\emptyset')$. Un grado è *r.e.* se contiene un insieme r.e.
:::

::: lean def:tdeg-turing-degree
:::

Le lettere in grassetto $\mathbf{a}, \mathbf{b}, \dots$ rappresentano gradi. L'ordine è ben definito ed è un ordine parziale, come per gli m-gradi. $\mathbf{0}$ è la classe degli insiemi decidibili, ed è il grado minimo, poiché un insieme decidibile è $\le_T$ di ogni insieme. $\mathbf{0}' = \deg(K)$ per la @prop:ahier-empty-jump. Il join $\deg(A) \vee \deg(B) = \deg(A \oplus B)$ è l'estremo superiore (@exr:tdeg-join-lub). Il salto $\deg(A)' = \deg(A')$ è ben definito per la @prop:ahier-jump-monotone, e $\mathbf{a} < \mathbf{a}'$ per il @thm:ahier-jump. Ogni insieme r.e. è $\le_1 \emptyset'$ per lo stesso teorema, quindi ogni grado r.e. appartiene all'intervallo da $\mathbf{0}$ a $\mathbf{0}'$. La @fig:tdeg-degrees rappresenta questi fatti.

::: figure fig:tdeg-degrees {fig=f5-tdeg-degrees width=0.9}
I gradi di Turing, con $\mathbf{0}$ in basso. Il salto solleva ogni grado: $\mathbf{0} < \mathbf{0}' < \mathbf{0}''$. Il rombo in basso contiene i gradi minori o uguali a $\mathbf{0}'$, tra cui tutti i gradi r.e., e il rombo tratteggiato contiene i gradi compresi tra $\mathbf{0}'$ e $\mathbf{0}''$. I gradi $\mathbf{a}$ e $\mathbf{b}$ del @thm:tdeg-kleene-post sono incomparabili, sotto $\mathbf{0}'$, e il loro join $\mathbf{a} \vee \mathbf{b}$ sta sopra entrambi.
:::

::: proposition prop:tdeg-uncountable (I gradi sono numerabili, e sono più che numerabili) {lean="none: this library has no numbering of the functions computable in an oracle yet"}
Ogni grado è un insieme numerabile, e sotto un dato grado c'è solo una quantità numerabile di gradi. I gradi in tutto sono più che numerabili.
:::

::: proof
Fissiamo $A$. Ogni $B \le_T A$ ha $\chi_B = \varphi^A_e$ per un certo $e$, e ogni $e$ fornisce al massimo un insieme $B$. Quindi gli insiemi $\le_T A$ sono solo una quantità numerabile, il che dimostra le prime due affermazioni. Se i gradi fossero solo una quantità numerabile, l'insieme di tutti i sottoinsiemi di $\mathbb{N}$ sarebbe un'unione numerabile di insiemi numerabili, quindi numerabile (@prop:card-countable-union). Questo contraddice il @thm:cantor-power-set.
:::

## Due gradi incomparabili

Due gradi qualsiasi sono confrontabili? Kleene e Post hanno mostrato che non è così, anche sotto $\mathbf{0}'$ [@kleenepost1954]. Costruiamo $A$ e $B$ mediante stringhe finite di $0$ e $1$, come nella @prop:ahier-use. Una stringa $\tau'$ *estende* $\tau$ se $\tau$ è una parte iniziale di $\tau'$. Scriviamo $\varphi^\tau_e(x) = y$ se l'esecuzione del programma con oracolo $e$ su $x$ termina con uscita $y$ e interroga solo numeri $z$ minori della lunghezza $|\tau|$ di $\tau$, rispondendo sì esattamente quando $\tau(z) = 1$.

::: theorem thm:tdeg-kleene-post (Kleene e Post) {lean="none: the proof is a finite extension construction, and it is long"}
Esistono insiemi $A, B \le_T \emptyset'$ con $A \not\le_T B$ e $B \not\le_T A$. Quindi $\deg(A)$ e $\deg(B)$ sono gradi incomparabili sotto $\mathbf{0}'$.
:::

Soddisfiamo i requisiti $R_{2e}$: $\chi_A \ne \varphi^B_e$, e $R_{2e + 1}$: $\chi_B \ne \varphi^A_e$, per ogni $e$. Insieme dicono $A \not\le_T B$ e $B \not\le_T A$.

::: algorithm alg:tdeg-kleene-post (Estensioni finite)
Ingresso: l'oracolo $\emptyset'$. All'inizio $\sigma$ e $\tau$ sono stringhe vuote.

1. Al passo $2e$, sia $x = |\sigma|$. Interroga $\emptyset'$ per sapere se qualche $\tau'$ che estende $\tau$ ha $\varphi^{\tau'}_e(x)$ definito.
2. Se sì, cerca le coppie $(\tau', t)$ in ordine crescente di codice. Prendi la prima coppia tale che $\tau'$ estende $\tau$ e $\varphi^{\tau'}_e(x)$ termina entro $t$ passi, e sia $y$ la sua uscita. Sostituisci $\tau$ con $\tau'$, e aggiungi a $\sigma$ il bit $1$ se $y = 0$ e il bit $0$ se $y \ne 0$. Se no, aggiungi $0$ a $\sigma$.
3. Al passo $2e + 1$, fai lo stesso con $\sigma$ e $\tau$ scambiati.
4. $A$ è l'insieme degli $z$ con $\sigma(z) = 1$ in qualche passo, e $B$ lo stesso per $\tau$.
:::

::: proof (del @thm:tdeg-kleene-post)
La domanda al passo 1 ha la forma $\exists \tau' \, \exists t \, D(\tau', t, e, x, \tau)$, dove $D$ afferma che $\tau'$ estende $\tau$ e che l'esecuzione di $e$ su $x$ con le risposte di $\tau'$ termina entro $t$ passi. $D$ è decidibile per la @prop:ahier-use. Una stringa binaria $\tau$ è codificata dal numero le cui cifre binarie sono $1\tau$, e la terna $(e, x, \tau)$ dalla funzione coppia (@alg:rgm-pair). Quindi l'insieme di queste domande è r.e., ed è $\le_1 \emptyset'$ per il @thm:ahier-jump. Se la risposta è sì, la ricerca del passo 2 tra i codici delle coppie $(\tau', t)$ termina. Ogni passo aggiunge un bit alla propria stringa, quindi entrambe le stringhe crescono indefinitamente, e $A$ e $B$ sono definiti. Per decidere $z \in A$ con l'oracolo $\emptyset'$, esegui i passi finché $|\sigma| > z$. Quindi $A \le_T \emptyset'$, e $B \le_T \emptyset'$ nello stesso modo.

Consideriamo il passo $2e$. Se la risposta è sì, allora $\tau'$ è una parte iniziale di $\chi_B$, poiché i passi successivi estendono solo $\tau'$. Quindi $\varphi^B_e(x) = y$ per la @prop:ahier-use, e $\chi_A(x) \ne y$ per la scelta del bit. Se la risposta è no, supponiamo che $\varphi^B_e(x)$ sia definito. La sua esecuzione pone un numero finito di domande, quindi la parte iniziale di $B$, presa abbastanza lunga da comprenderle tutte e da superare $|\tau|$, è una stringa $\tau'$ che estende $\tau$ con $\varphi^{\tau'}_e(x)$ definito. Questo contraddice la risposta. Quindi $\varphi^B_e(x)$ è indefinito, e di nuovo $\chi_A \ne \varphi^B_e$. Il passo $2e + 1$ è identico.
:::

La funzione Go `KleenePost` sostituisce la domanda a $\emptyset'$ con una ricerca di esecuzioni di al massimo $200$ passi. A ogni nuova domanda tenta prima la risposta no, e trova l'esecuzione più breve.

```go file=examples/F5/priority/priority.go region=extend
out, ext, ok := Extend(opp[i/2], str[other], x, limit)
bit := 0 // no run halts: φ(x) is undefined on every extension
if ok {
    str[other] = ext // keep the run of φ(x) on every later extension
    if out == 0 {
        bit = 1 // so that χ(x) = 1 ≠ 0 = φ(x)
    }
}
str[own] = append(str[own], bit)
```

Per l'esecuzione usiamo quattro programmi con oracolo di `Opponents` che rappresentano $\varphi_0, \dots, \varphi_3$. `Wait` interroga $x, x + 1, \dots$ finché l'oracolo risponde sì, poi termina con uscita $0$. `Zero` termina subito con uscita $0$. `NextIn` del Capitolo 10 restituisce il più piccolo $y \ge x$ nell'oracolo, e `Loop` non termina mai. La @fig:tdeg-finite-extension mostra gli otto passi. Al passo $0$, `Wait` su $0$ termina una volta che $\tau = 1$, con uscita $0$, quindi $\sigma = 1$. Al passo $4$, `NextIn` su $3$ termina con uscita $3$ una volta che $\tau = 1111$, quindi $\sigma$ riceve il bit $0$. `Loop` non ha esecuzioni che terminano. Le stringhe finali sono $\sigma = 111010$ e $\tau = 111100$.

::: figure fig:tdeg-finite-extension {fig=f5-tdeg-finite-extension width=1.0}
Le stringhe $\sigma$ (per $A$) e $\tau$ (per $B$) dopo ogni passo di `KleenePost` contro `Opponents`. Il nuovo bit della stringa di turno è racchiuso in un riquadro, e i bit che l'esecuzione di $\varphi(x)$ fissa nell'altra stringa sono colorati. L'ultima colonna dà l'uscita dell'esecuzione, oppure un trattino quando nessuna esecuzione termina.
:::

::: check chk:tdeg-degrees
1. Vale $\deg(K) = \deg(\overline{K})$? Vale $\deg_m(K) = \deg_m(\overline{K})$?
2. Nel passo 2 dell'@alg:tdeg-kleene-post, perché non aggiungere sempre $1 - y$?
3. Gli insiemi $A$ e $B$ del @thm:tdeg-kleene-post sono r.e.?
:::
