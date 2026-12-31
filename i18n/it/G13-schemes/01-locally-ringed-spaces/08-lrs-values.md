---
title: Valori di una funzione
source: content/G13-schemes/01-locally-ringed-spaces/08-lrs-values.md
source_hash: "e9aa2dc5"
translator: agent
reviewed_by: ""
---

## Dove una funzione è invertibile

In questa sezione $f$ e $g$ sono funzioni su uno spazio localmente anellato $X$, e $\varphi$ è un morfismo di spazi. I campi $\kappa(x)$ possono variare da punto a punto, quindi $f$ non è un'applicazione verso un unico campo. Tuttavia la domanda se $f(x) = 0$ ha senso in ogni punto.

::: proposition prop:lrs-invertible (L'insieme dove una funzione è invertibile)
Sia $X$ uno spazio localmente anellato e $f \in \Gamma(X, \mathcal{O}_X)$. Poni $X_f = \{ x \in X : f(x) \ne 0 \}$.

1. $x \in X_f$ esattamente quando il germe $f_x$ è invertibile di $\mathcal{O}_{X,x}$.
2. $X_f$ è aperto, e $f|_{X_f}$ è invertibile di $\mathcal{O}_X(X_f)$. Un aperto $U$ è contenuto in $X_f$ esattamente quando $f|_U$ è invertibile di $\mathcal{O}_X(U)$.
3. $X_{fg} = X_f \cap X_g$ per $f, g \in \Gamma(X, \mathcal{O}_X)$.
4. Per un morfismo $\varphi : Y \to X$ di spazi localmente anellati, $\varphi^{-1}(X_f) = Y_{\varphi^\flat(f)}$.
:::

::: proof
1. In un anello locale gli elementi fuori dall'ideale massimale sono invertibili.
2. Sia $x \in X_f$. Esiste un intorno aperto $W$ di $x$ e $g \in \mathcal{O}_X(W)$ con $f_x g_x = 1$, e restringendo $W$ si ha $f|_W \, g = 1$ su $W$. Allora $f_y$ è invertibile per ogni $y \in W$, quindi $W \subseteq X_f$ e $X_f$ è aperto. L'inverso di $f$ su un aperto è unico. Gli inversi su questi intorni $W$ si incollano in un inverso di $f$ su $X_f$. Se $U \subseteq X_f$, la restrizione a $U$ è invertibile. Se $f|_U$ è invertibile, allora tutti i suoi germi sono invertibili e $U \subseteq X_f$.
3. Un prodotto in $\kappa(x)$ è non nullo esattamente quando entrambi i fattori sono non nulli.
4. Per la @prop:lrs-vanish, $f(\varphi(y)) \ne 0$ esattamente quando $\varphi^\flat(f)(y) \ne 0$.
:::

::: lean prop:lrs-invertible
:::

Quindi una funzione senza zeri è invertibile.

Se $f(x) \ne 0$ allora $f_x \ne 0$, quindi $X_f \subseteq \operatorname{supp} f$. I due insiemi possono essere diversi. Per la funzione $\max(0, x)$ su $\mathbb{R}$ l'insieme $X_f$ è il semiasse aperto $x > 0$, mentre il supporto è il §semiorto chiuso $x \ge 0$. Confronta le due funzioni nella @fig:lrs-value.

::: figure fig:lrs-value {fig=g13-lrs-value width=0.95}
A sinistra: una funzione continua $f$ su una retta con tre zeri, il suo valore in due punti, e l'aperto $X_f$ su cui esiste $1/f$. I punti vuoti non appartengono a $X_f$. A destra: la funzione $\varepsilon$ nel punto doppio. Il suo valore è $0$, quindi $X_\varepsilon$ è vuoto, ma il suo supporto è il punto. La freccia rappresenta la derivata, che il valore non vede.
:::

::: example ex:lrs-values (Valori in campi diversi)
1. *Due punti con campi diversi.* Sia $X = \{s, \eta\}$ con $R = \mathbb{Z}_{(3)}$ e $K = \mathbb{Q}$. La funzione $5/2$ ha valore $5/2 \in \mathbb{Q}$ in $\eta$ e valore $1 \in \mathbb{F}_3$ in $s$, poiché $5 = 2$ in $\mathbb{F}_3$. La funzione $f = 6$ ha valore $6 \ne 0$ in $\eta$ e $0$ in $s$. Quindi $X_f = \{\eta\}$, e l'inverso $1/6$ è una funzione su $\{\eta\}$.
2. *Funzioni nilpotenti.* Se $f^n = 0$ per un certo $n$, allora $f(x)^n = 0$ in ogni campo $\kappa(x)$, quindi tutti i valori di $f$ sono $0$ e $X_f = \varnothing$.
3. *Una funzione con tutti i valori uguali a $0$ che non è nilpotente.* Nello spazio con un punto e anello $\mathbb{Z}_{(3)}$, la funzione $3$ ha valore $0$, e nessuna sua potenza è $0$. Per gli schemi affini, il Capitolo 2 mostra che le funzioni con tutti i valori uguali a $0$ sono proprio quelle nilpotenti.
:::

## Idempotenti e spazi connessi

L'insieme finito con due punti ha anello $k \times k$ con l'[[idempotent-element|idempotente]] $e = (1, 0)$, che soddisfa $e^2 = e$. È $1$ su un pezzo aperto e $0$ sull'altro. Su uno spazio localmente anellato ogni idempotente ha questa forma.

::: proposition prop:lrs-idempotents (Gli idempotenti sono aperti e chiusi) {lean="none: the proof is long and is left to a later pass"}
Sia $X$ uno spazio localmente anellato. L'applicazione $e \mapsto X_e$ è una biiezione dagli idempotenti di $\Gamma(X, \mathcal{O}_X)$ ai sottoinsiemi di $X$ che sono aperti e chiusi insieme. L'applicazione inversa manda $U$ nella funzione che vale $1$ su $U$ e $0$ su $X \setminus U$.

Quindi $X$ è connesso e non vuoto esattamente quando $\Gamma(X, \mathcal{O}_X)$ ha esattamente due idempotenti, $0$ e $1$, con $0 \ne 1$.
:::

::: proof
*Idempotenti di un anello locale.* Sia $A$ un anello locale e $e \in A$ con $e^2 = e$. Allora $e(1 - e) = 0$. La somma $e + (1 - e) = 1$ è invertibile, quindi $e$ e $1 - e$ non possono stare entrambi in $\mathfrak{m}_A$. Se $e$ è invertibile, allora $1 - e = 0$. Se $1 - e$ è invertibile, allora $e = 0$. Quindi $0$ e $1$ sono i soli idempotenti di $A$, e sono distinti.

*Dall'idempotente $e$ a un aperto e chiuso.* Sia $e \in \Gamma(X, \mathcal{O}_X)$ un idempotente. Ogni germe $e_x$ è un idempotente di un anello locale, quindi vale $0$ o $1$. Allora $X_e = \{ x : e_x = 1 \}$ e $X_{1 - e} = \{ x : e_x = 0 \}$. Questi insiemi sono disgiunti, la loro unione è $X$, ed entrambi sono aperti per la @prop:lrs-invertible. Quindi $X_e$ è aperto e chiuso. Tutti i germi di $e$ su $X_e$ valgono $1$, quindi $e = 1$ lì, e nello stesso modo $e = 0$ sul complementare. Quindi $X_e$ determina $e$.

*Dall'aperto e chiuso all'idempotente $e$.* Se $U$ è aperto e chiuso, allora $U$ e $X \setminus U$ formano un ricoprimento aperto di $X$ con intersezione vuota. Esiste quindi esattamente una funzione $e$ che vale $1$ su $U$ e $0$ su $X \setminus U$. È idempotente e $X_e = U$, poiché $1 \ne 0$ in ogni spiga.

*Spazi connessi.* Gli idempotenti $0$ e $1$ corrispondono a $\varnothing$ e $X$. Uno spazio è connesso esattamente quando questi sono i suoi unici sottoinsiemi aperti e chiusi (@prop:tcon-clopen), e sono distinti esattamente quando $X$ non è vuoto.
:::

::: example ex:lrs-idempotents (Di nuovo la parabola)
Esaminiamo gli anelli dell'@ex:lrs-parabola.

1. In $k[x]/(x^2 - 1)$ con $1 + 1 \ne 0$, la classe di $(1 + x)/2$ è un idempotente, poiché il suo quadrato è $(1 + 2x + x^2)/4 = (2 + 2x)/4$. Ha valore $1$ in $x = 1$ e $0$ in $x = -1$.
2. L'anello $k[\varepsilon]$ è locale, quindi i suoi soli idempotenti sono $0$ e $1$.
3. L'anello $\mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$ è un campo, quindi è l'anello di un punto, con $\kappa(x) = \mathbb{C}$. Gli idempotenti di un campo sono $0$ e $1$.
:::

Gli anelli locali ti servono nella @prop:lrs-idempotents: lo spazio anellato con un punto e anello $k \times k$ è connesso, e il suo anello ha quattro idempotenti.

::: check chk:lrs-values
1. Su $X = \{s, \eta\}$ con $R = \mathbb{Z}_{(5)}$ e $K = \mathbb{Q}$, trova i valori di $f = 7/4$ e $g = 10$ in entrambi i punti, e gli insiemi $X_f$ e $X_g$.
2. Sia $X$ uno spazio localmente anellato con un punto. Quali sottoinsiemi $X_f$ possono comparire, e per quali $f$?
3. Quanti idempotenti ha $\Gamma(X, \mathcal{C}_X)$ per $X = \mathbb{R} \setminus \{0, 1\}$?
4. Perché $\operatorname{supp} e = X_e$ per un idempotente $e$?
:::
