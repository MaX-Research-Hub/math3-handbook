---
title: Soluzioni
source: content/F3-set-theory/05-ordinal-arithmetic/solutions.md
source_hash: "4fa8cec3"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:oar-addition
1. $2 + \omega = \omega$, $\omega + 2$ è già in forma normale, e $(\omega + 2) + \omega = \omega + (2 + \omega) = \omega \cdot 2$.
2. Per esempio $\alpha = \omega + 1$ e $\beta = \omega + 2$: sia $\alpha + \omega$ sia $\beta + \omega$ danno $\omega \cdot 2$. Due qualsiasi ordinali distinti $\omega \cdot n + k$ e $\omega \cdot n + k'$ con $n \ge 1$ funzionano allo stesso modo.
3. Disegna la prima copia di $\omega$ nei punti $\tfrac{1}{2} \bigl( 1 - \tfrac{1}{n + 1} \bigr)$ in $[0, \tfrac{1}{2})$ e la seconda in $[\tfrac{1}{2}, 1)$. Il punto $(1, 0)$, il primo punto della seconda copia, ha tutta la prima copia sotto di sé e nessun punto immediatamente sotto. Rappresenta l'ordinale $\omega$.
:::

::: answer chk:oar-multiplication
1. $3 \cdot \omega = \omega$, $\omega \cdot 3 = \omega + \omega + \omega$, e $(\omega \cdot 3) \cdot \omega = \omega \cdot (3 \cdot \omega) = \omega \cdot \omega = \omega^2$.
2. $\omega \cdot (\omega + 2) = \omega \cdot \omega + \omega \cdot 2 = \omega^2 + \omega \cdot 2$.
3. $(\omega + 2) \cdot 3 = (\omega + 2) + (\omega + 2) + (\omega + 2)$. Ogni $2 + \omega$ al centro è $\omega$, quindi il risultato è $\omega \cdot 3 + 2$.
:::

::: answer chk:oar-exponentiation
1. $3^\omega = \sup_n 3^n = \omega$, $3^{\omega + 1} = 3^\omega \cdot 3 = \omega \cdot 3$, e $\omega^{1 + \omega} = \omega^\omega$, poiché $1 + \omega = \omega$.
2. La funzione con $f(0) = 1$, $f(1) = 7$ e $f(2) = 4$, cioè $(k_0, k_1, k_2) = (1, 7, 4)$.
3. Per il punto 3 della @prop:oar-exp-laws, $(\omega^\omega)^\omega = \omega^{\omega \cdot \omega} = \omega^{\omega^2}$.
:::

::: answer chk:oar-division
1. $\omega \cdot 7 + 4 = \omega \cdot 2 \cdot 3 + (\omega + 4)$, quindi $q = 3$ e $r = \omega + 4 < \omega \cdot 2$. Inoltre $(\omega + 1) \cdot \omega^2 = (\omega + 1) \cdot \omega \cdot \omega = \omega^2 \cdot \omega = \omega^3$, quindi $q = \omega^2$ e $r = 0$.
2. $\omega^2 - \omega = \omega^2$, poiché $\omega + \omega^2 = \omega^2$. Inoltre $(\omega^2 + \omega) - \omega^2 = \omega$.
3. No: se $\xi < \omega^2$, allora $\xi + \omega < \omega^2$, e se $\xi \ge \omega^2$, allora $\xi + \omega > \omega^2$. Ancora no: $\xi + 1$ è un successore, e $\omega^2$ è un limite.
:::

::: answer chk:oar-cantor-normal-form
1. $\omega \cdot 2 + 3 + \omega = \omega \cdot 2 + \omega = \omega \cdot 3$. Inoltre $(\omega^2 + 1) \cdot \omega = \omega^{2 + 1} = \omega^3$, per il punto 3 del @lem:oar-normal-arith, oppure direttamente come $\sup_n (\omega^2 \cdot n + 1)$.
2. $100 = 81 + 18 + 1 = 3^4 + 3^2 \cdot 2 + 1$.
3. $\omega^\omega = (2^\omega)^\omega = 2^{\omega \cdot \omega} = 2^{\omega^2}$, un solo termine con cifra $1$.
:::

::: answer chk:oar-computing
1. $\omega^\omega \cdot 2 + 1 < \omega^{\omega + 1}$, poiché gli esponenti dominanti sono $\omega < \omega + 1$. Inoltre $\omega^3 \cdot 5 + \omega > \omega^3 \cdot 5 + 7$, poiché al secondo termine $1 > 0$.
2. Il termine $\omega \cdot 2 + 1$ viene assorbito: la somma è $\omega^3 + \omega^2 \cdot 4 + 3$. Per il prodotto, $(\omega + 1)^2 = (\omega + 1) \cdot \omega + (\omega + 1) = \omega^2 + \omega + 1$, e poi $(\omega^2 + \omega + 1) \cdot (\omega + 1) = \omega^3 + \omega^2 + \omega + 1$.
3. Sì: è un albero finito, quindi è minore di $\varepsilon_0$ per la @prop:oar-epsilon-zero. No: $\omega^{\varepsilon_0 + 1} = \varepsilon_0 \cdot \omega > \varepsilon_0 + 1$.
:::

::: answer chk:oar-goodstein
1. $100 = 3^4 + 3^2 \cdot 2 + 1$ e $4 = 3 + 1$, quindi $100 = 3^{3 + 1} + 3^2 \cdot 2 + 1$. Allora $o_3(100) = \omega^{\omega + 1} + \omega^2 \cdot 2 + 1$ e $B_3(100) = 4^{4 + 1} + 4^2 \cdot 2 + 1 = 1057$.
2. $2 = 2^1$ sale a $3$, quindi $g_1 = 2$, poi $g_2 = 1$ e $g_3 = 0$. Gli ordinali sono $\omega$, $2$, $1$, $0$.
3. $g_3 = 60 = 5^2 \cdot 2 + 5 \cdot 2$ sale a $6^2 \cdot 2 + 6 \cdot 2 = 84$, quindi $g_4 = 83 = 6^2 \cdot 2 + 6 + 5$. Una copia del termine $6$ è diventata la cifra $5 = 6 - 1$, e l'ordinale è passato da $\omega^2 \cdot 2 + \omega \cdot 2$ a $\omega^2 \cdot 2 + \omega + 5$.
:::

## Esercizi

::: solution exr:oar-compute-sums
1. $3 + \omega + 5 = \omega + 5$.
2. $\omega + 3 + \omega^2 = \omega^2$.
3. $(\omega + 1) + (\omega + 1) = \omega + (1 + \omega) + 1 = \omega \cdot 2 + 1$.
4. $2 \cdot \omega \cdot 3 = \omega \cdot 3$, poiché $2 \cdot \omega = \omega$.
5. $\omega \cdot 2 \cdot \omega = \omega \cdot (2 \cdot \omega) = \omega^2$.
6. $(\omega \cdot 2 + 1) \cdot 2 = \omega \cdot 2 + 1 + \omega \cdot 2 + 1 = \omega \cdot 4 + 1$.
7. $(\omega + 5) \cdot \omega = \omega^2$, per il punto 3 del @lem:oar-normal-arith.
8. $\omega \cdot (\omega + 5) = \omega^2 + \omega \cdot 5$, per la distributività a sinistra.
:::

::: solution exr:oar-normal-forms
1. $\omega \cdot 3 + \omega^2 \cdot 2 + \omega^3 + 4 = \omega^3 + 4$, poiché i primi due termini vengono assorbiti. $(\omega^2 + \omega + 1) \cdot 3 = \omega^2 \cdot 3 + \omega + 1$, per il punto 2 del @lem:oar-normal-arith. $(\omega + 2)^2 = (\omega + 2) \cdot \omega + (\omega + 2) \cdot 2 = \omega^2 + \omega \cdot 2 + 2$. Inoltre $\omega^{1 + \omega} = \omega^\omega$ viene assorbito da $\omega^{\omega + 1}$, quindi quest'ultimo è $\omega^{\omega + 1}$.
2. $2^{\omega + 3} = 2^\omega \cdot 2^3 = \omega \cdot 8$, e $2^{\omega \cdot 2 + 1} = (2^\omega)^2 \cdot 2 = \omega^2 \cdot 2$.
3. $\omega + 5 = 2^\omega + 2^2 + 2^0$.
:::

::: solution exr:oar-which-equalities
1. Non vale: $1 + \omega = \omega \ne \omega + 1$.
2. Non vale: $(1 + 1) \cdot \omega = \omega$, ma $1 \cdot \omega + 1 \cdot \omega = \omega \cdot 2$.
3. Vale: punto 3 della @prop:oar-mul-laws.
4. Non vale: $(2 \cdot 2)^\omega = 4^\omega = \omega$, ma $2^\omega \cdot 2^\omega = \omega^2$.
5. Vale: punto 2 della @prop:oar-exp-laws.
6. Non vale: $1 + \omega = 2 + \omega$.
7. Non vale, con lo stesso esempio: $1 < 2$, ma $1 + \omega = 2 + \omega$.
8. Vale: $\alpha^2 = \alpha^{1 + 1} = \alpha^1 \cdot \alpha = \alpha \cdot \alpha$.
:::

::: solution exr:oar-order-pictures
1. $\omega + 3$.
2. $3 + \omega = \omega$.
3. Ordinato prima per la prima coordinata, l'insieme è $\omega$ blocchi di $3$, di tipo $3 \cdot \omega = \omega$. Ordinato prima per la seconda coordinata, è $3$ copie di $\mathbb{N}$, di tipo $\omega \cdot 3$.
4. Per ogni $m$ i punti $m - \tfrac{1}{n}$ riempiono $[m - 1, m)$ come una copia di $\omega$, e le copie si susseguono. Il tipo è $\omega \cdot \omega = \omega^2$.
5. $\omega^3$, applicando due volte la @prop:oar-mul-type, oppure per la @prop:oar-finite-support con $F(3, \omega)$.
6. Le funzioni indicatrici degli insiemi finiti formano l'insieme $F(\omega, 2)$, con l'ordine dell'@eq:oar-finite-support. Quindi il tipo è $2^\omega = \omega$ per la @prop:oar-finite-support. In altri termini, $A \mapsto \sum_{a \in A} 2^a$ è un isomorfismo su $\mathbb{N}$.
:::

::: solution exr:oar-left-cancellation
1. Se $\beta \ne \gamma$, diciamo $\beta < \gamma$, allora $\alpha + \beta < \alpha + \gamma$ per il punto 3, quindi $\alpha + \beta \ne \alpha + \gamma$. Per $\alpha > 0$, il punto 4 della @prop:oar-mul-laws dà $\alpha \cdot \beta < \alpha \cdot \gamma$ nello stesso modo.
2. $\xi + \omega = \omega$ esattamente quando $\xi < \omega$. Per $\xi = n$, la somma è $\sup_m (n + m) = \omega$. Per $\xi \ge \omega$, la somma è almeno $\omega + \omega > \omega$. Inoltre, $\xi \cdot \omega = \omega$ esattamente quando $1 \le \xi < \omega$: $0 \cdot \omega = 0$, $n \cdot \omega = \sup_m n \cdot m = \omega$ per $n \ge 1$, e $\xi \cdot \omega \ge \omega \cdot \omega > \omega$ per $\xi \ge \omega$.
3. $1 + \omega = 2 + \omega$ e $1 \cdot \omega = 2 \cdot \omega$, con $1 \ne 2$.
:::

::: solution exr:oar-omega-plus-one-squared
1. $(\omega + 1)^2 = (\omega + 1) \cdot \omega + (\omega + 1) = \omega^2 + \omega + 1$, per la distributività a sinistra e il punto 3 del @lem:oar-normal-arith. È minore di $\omega^2 + \omega \cdot 2 + 1$: i secondi termini sono $\omega < \omega \cdot 2$.
2. Allo stesso modo $(\omega + 1)^{n + 1} = (\omega + 1)^n \cdot \omega + (\omega + 1)^n = \omega^{n + 1} + (\omega + 1)^n$, quindi per induzione $(\omega + 1)^n = \omega^n + \omega^{n - 1} + \dots + \omega + 1$. Per il @lem:oar-normal-bound, $\omega^n \le (\omega + 1)^n < \omega^{n + 1}$. Poiché $\omega$ è un limite, $(\omega + 1)^\omega = \sup_n (\omega + 1)^n$, e questo sta tra $\sup_n \omega^n = \omega^\omega$ e $\sup_n \omega^{n + 1} = \omega^\omega$.
3. $(\omega + 1)^{\omega + 1} = (\omega + 1)^\omega \cdot (\omega + 1) = \omega^\omega \cdot \omega + \omega^\omega = \omega^{\omega + 1} + \omega^\omega$.
:::

::: solution exr:oar-absorption
1. Poiché $\omega^\gamma \le \beta$, il punto 1 del @thm:oar-division dà $\beta = \omega^\gamma + \delta$. Allora $\alpha + \beta = (\alpha + \omega^\gamma) + \delta = \omega^\gamma + \delta = \beta$, per l'associatività e il @lem:oar-absorb.
2. Supponi $\alpha \cdot \omega \le \beta$, e scrivi $\beta = \alpha \cdot \omega + \delta$. Allora $\alpha + \alpha \cdot \omega = \alpha \cdot (1 + \omega) = \alpha \cdot \omega$, quindi $\alpha + \beta = \beta$. Viceversa, supponi $\alpha + \beta = \beta$. Allora $\alpha \cdot n + \beta = \beta$ per ogni $n$, per induzione: $\alpha \cdot (n + 1) + \beta = \alpha \cdot n + (\alpha + \beta) = \alpha \cdot n + \beta$. Quindi $\alpha \cdot n \le \beta$ per il punto 6 della @prop:oar-add-laws, e $\alpha \cdot \omega = \sup_n \alpha \cdot n \le \beta$.
:::

::: solution exr:oar-two-to-omega
1. Poiché $\omega$ è un limite, $2^\omega = \sup_n 2^n$. Ogni $2^n$ è un numero naturale, e $2^n \ge n$, quindi l'estremo superiore è $\omega$. Lo stesso ragionamento vale per $n^\omega = \sup_m n^m$.
2. $2^{\omega + 1} = 2^\omega \cdot 2 = \omega \cdot 2$. $2^{\omega \cdot 2} = 2^{\omega + \omega} = 2^\omega \cdot 2^\omega = \omega^2$. $4^\omega = \omega$.
3. $(2^2)^\omega = 4^\omega = \omega$ e $2^{2 \cdot \omega} = 2^\omega = \omega$ coincidono, mentre $2^{\omega \cdot 2} = \omega^2$ è diverso. Il punto 3 della @prop:oar-exp-laws dà $(2^2)^\omega = 2^{2 \cdot \omega}$, con i fattori nell'ordine degli esponenti.
:::

::: solution exr:oar-no-right-division
1. Se $\xi < \omega$, allora $\xi + \omega = \omega$. Se $\xi \ge \omega \cdot 2$, allora $\xi + \omega > \omega \cdot 2$. Gli ordinali $\xi$ con $\omega \le \xi < \omega \cdot 2$ sono $\omega + n$, per la sottrazione a sinistra, e $(\omega + n) + \omega = \omega + (n + \omega) = \omega \cdot 2$.
2. Per $\xi \ge 1$ con esponente principale $\beta_1$, il punto 3 del @lem:oar-normal-arith dà $\xi \cdot \omega = \omega^{\beta_1 + 1}$. Ma $\omega^1 < \omega \cdot 2 < \omega^2$, e $\beta \mapsto \omega^\beta$ è strettamente crescente, quindi $\omega \cdot 2$ non è una potenza di $\omega$.
3. Se $q$ è un numero naturale, anche $q \cdot 2 + r$ lo è. Se $q \ge \omega$, allora $q \cdot 2 + r \ge \omega \cdot 2 > \omega$, per il punto 6 della @prop:oar-mul-laws.
:::

::: solution exr:oar-compute-goodstein
1. La successione di $2$ è $2, 2, 1, 0$, con ordinali $\omega, 2, 1, 0$. La successione di $3$ è $3, 3, 3, 2, 1, 0$, con ordinali $\omega + 1, \omega, 3, 2, 1, 0$.
2. I termini sono $4, 26, 41, 60, 83, 109, 139, 173, 211, 253, 299, 348$. In base $11$, $g_9 = 253 = 11^2 \cdot 2 + 11$, con ordinale $\omega^2 \cdot 2 + \omega$. In base $12$, $g_{10} = 299 = 12^2 \cdot 2 + 11$, con ordinale $\omega^2 \cdot 2 + 11$. L'ultima cifra è $0$ in $g_0 = 2^2$, $g_3 = 60$ e $g_9 = 253$. Dopo ciascuno di questi, il termine successivo prende una copia della base da un termine superiore, e l'ultima cifra riparte dalla base meno uno.
3. I termini sono $5, 27, 255, 467, 775$. I loro ordinali sono $\omega^\omega + 1$, $\omega^\omega$, $\omega^3 \cdot 3 + \omega^2 \cdot 3 + \omega \cdot 3 + 3$, $\omega^3 \cdot 3 + \omega^2 \cdot 3 + \omega \cdot 3 + 2$ e $\omega^3 \cdot 3 + \omega^2 \cdot 3 + \omega \cdot 3 + 1$. Per esempio $255 = 4^4 - 1 = 4^3 \cdot 3 + 4^2 \cdot 3 + 4 \cdot 3 + 3$.
:::

::: solution exr:oar-division-least
1. Poiché $\beta \ge 1$, il punto 6 della @prop:oar-mul-laws dà $\beta \cdot (\alpha + 1) \ge 1 \cdot (\alpha + 1) > \alpha$. Quindi l'insieme degli $\xi \le \alpha + 1$ con $\alpha < \beta \cdot \xi$ è non vuoto, e ha un elemento minimo $\xi_0$, che è il più piccolo di tutti gli $\xi$ di questo tipo.
2. $\beta \cdot 0 = 0 \le \alpha$, quindi $\xi_0 \ne 0$. Se $\xi_0$ fosse un limite, il punto 8 della @prop:oar-mul-laws darebbe $\beta \cdot \xi_0 = \sup_{\xi < \xi_0} \beta \cdot \xi \le \alpha$, poiché ogni $\xi < \xi_0$ ha $\beta \cdot \xi \le \alpha$.
3. Per la scelta di $\xi_0$, $\beta \cdot q \le \alpha < \beta \cdot (q + 1) = \beta \cdot q + \beta$. Per il punto 1 del @thm:oar-division, $\alpha = \beta \cdot q + r$ per un certo $r$. Se $r \ge \beta$, allora $\alpha \ge \beta \cdot q + \beta$, per il punto 3 della @prop:oar-add-laws. Quindi $r < \beta$.
:::

::: solution exr:oar-change-of-base
1. Per i punti 2 e 3 della @prop:oar-exp-laws, $2^{\omega \cdot \eta + n} = (2^\omega)^\eta \cdot 2^n = \omega^\eta \cdot 2^n$.
2. Poiché i $\delta_i$ decrescono, i quozienti $\eta_i$ non crescono, quindi gli $\eta_i$ uguali stanno uno accanto all'altro. La distributività a sinistra trasforma un gruppo $\omega^\eta \cdot 2^{n_1} + \dots + \omega^\eta \cdot 2^{n_j}$ in $\omega^\eta \cdot (2^{n_1} + \dots + 2^{n_j})$. Il coefficiente è un numero naturale maggiore di $0$, e gli $\eta$ di gruppi diversi decrescono strettamente, quindi il risultato è una forma normale.
3. Gli esponenti si dividono come $\omega \cdot (\omega + 3) + 1$, $\omega \cdot \omega + 4$, $\omega \cdot 1 + 2$ e $\omega \cdot 1 + 0$. I termini sono $\omega^{\omega + 3} \cdot 2$, $\omega^\omega \cdot 16$, $\omega \cdot 4$ e $\omega$. Quindi la forma normale è $\omega^{\omega + 3} \cdot 2 + \omega^\omega \cdot 16 + \omega \cdot 5$.
4. Supponiamo che due forme normali siano diverse. Allora una è una parte iniziale propria dell'altra, oppure differiscono per la prima volta a un certo indice. In ogni caso la @prop:oar-normal-compare afferma che un ordinale è minore dell'altro, quindi non sono uguali.
:::

::: solution exr:oar-weak-goodstein
1. Sia $b = k + 2$. Sostituire $b$ con $b + 1$ non cambia le cifre, quindi l'ordinale resta $\sigma = \sum_i \omega^{e_i} \cdot d_i$. Sottrarre $1$ cambia l'ultimo termine $(b + 1)^{e} \cdot d$. Se $e = 0$, la cifra $d$ diminuisce di uno, e così pure l'ordinale. Se $e > 0$, il termine diventa $(b + 1)^e \cdot (d - 1) + b \cdot (b + 1)^{e - 1} + \dots + b \cdot (b + 1) + b$, con ordinale $\omega^e \cdot (d - 1) + \omega^{e - 1} \cdot b + \dots + b < \omega^e \cdot d$. In entrambi i casi l'ordinale diminuisce, e tutti sono minori di $\omega^\omega$. Una successione discendente di ordinali è finita, quindi qualche $h_k$ è $0$.
2. La successione è $4, 8, 9, 10, 11, 11, 11, 11, 11, 11, 11, 10, 9, \dots, 1, 0$, con ordinali $\omega^2$, $\omega \cdot 2 + 2$, $\omega \cdot 2 + 1$, $\omega \cdot 2$, poi $\omega + 5$ fino a $\omega$ in $h_9 = 11$ in base $11$, poi $11, 10, \dots, 0$. Quindi $h_{21} = 0$.
3. Nella successione debole gli esponenti $e_i$ non cambiano mai, quindi gli ordinali hanno per esponenti numeri naturali e sono minori di $\omega^\omega$. Nella successione ereditaria vengono rialzati anche gli esponenti, che diventano ordinali. Si hanno torri di altezza qualsiasi, come l'ordinale $e_n$ del numero $2^{2^{\cdot^{\cdot^{2}}}}$, quindi serve tutto $\varepsilon_0$.
:::

::: solution exr:oar-epsilon-countable
1. L'insieme $\alpha \oplus \beta$ è l'unione di due insiemi numerabili, e $\alpha \otimes \beta$ è il prodotto di due insiemi numerabili. Entrambi sono numerabili, per F1.
2. Una funzione in $F(\beta, \alpha)$ è data dall'insieme finito di coppie $(x, f(x))$ con $f(x) \ne 0$, un sottoinsieme finito dell'insieme numerabile $\beta \times \alpha$. I sottoinsiemi finiti di un insieme numerabile formano un insieme numerabile. Quindi $\alpha^\beta$ è numerabile per la @prop:oar-finite-support.
3. $e_0 = \omega$ è numerabile, e $e_{n + 1} = \omega^{e_n}$ è numerabile per il punto 2 e per induzione.
4. Definisci una stringa $s(\alpha)$ per $\alpha < \varepsilon_0$ per ricorsione: $s(0)$ è il simbolo $0$, e per $\alpha$ in forma normale, $s(\alpha)$ è la stringa $(s(\beta_1), c_1; \dots; s(\beta_k), c_k)$, con ogni $c_i$ in base 10. La ricorsione ha senso, poiché $\beta_i < \alpha$ per la @prop:oar-epsilon-zero. Per l'unicità nel @thm:oar-cantor-normal-form e per induzione, $s$ è iniettiva. Le stringhe su un alfabeto finito si possono elencare per lunghezza e poi in ordine lessicografico, quindi formano un insieme numerabile, senza fare alcuna scelta. Il punto 3 da solo non basta, poiché un'unione numerabile di insiemi numerabili richiede in generale la scelta numerabile (Capitolo 7).
:::

::: solution exr:oar-normal-product
1. I termini $\omega^{\beta_1 + \beta'_i} \cdot c'_i$ per $\beta'_i > 0$ hanno esponenti che decrescono strettamente, per il punto 3 della @prop:oar-add-laws, e tutti sono maggiori di $\beta_1 = \beta_1 + 0$. Un ultimo termine $\alpha \cdot c'_m$ è $\omega^{\beta_1} \cdot (c_1 c'_m) + \rho$, i cui esponenti sono al più $\beta_1$. Quindi i termini sono in forma normale come scritti, e l'esponente principale è $\beta_1 + \beta'_1$. Quando $\alpha'$ è un numero naturale questo è $\beta_1 + 0$.
2. Per induzione: $\alpha^{n + 1} = \alpha^n \cdot \alpha$ ha esponente principale $\beta_1 \cdot n + \beta_1 = \beta_1 \cdot (n + 1)$.
3. Se $\alpha \ge \omega$, allora $\beta_1 \ge 1$. Per il punto 2 e il @lem:oar-normal-bound, $\omega^{\beta_1 \cdot n} \le \alpha^n < \omega^{\beta_1 \cdot n + 1} \le \omega^{\beta_1 \cdot (n + 1)}$. Prendendo gli estremi superiori, $\alpha^\omega = \sup_n \omega^{\beta_1 \cdot n} = \omega^{\beta_1 \cdot \omega}$, per il punto 7 della @prop:oar-exp-laws e il punto 8 della @prop:oar-mul-laws. Quindi $(\omega^2 + 1)^\omega = \omega^{2 \cdot \omega} = \omega^\omega$ e $(\omega^\omega + \omega)^\omega = \omega^{\omega \cdot \omega} = \omega^{\omega^2}$.
:::

::: solution exr:oar-cantor-paper
Una traccia. Cantor definisce la somma e il prodotto dei numeri ordinali attraverso la somma e il prodotto di insiemi ben ordinati [@cantor1897], che aveva definito per i tipi d'ordine nel 1895 [@cantor1895]. La somma è il primo insieme seguito dal secondo, come nella @def:oar-ordered-sum. In questo articolo scrive il moltiplicando a sinistra e il moltiplicatore a destra, come facciamo noi, quindi $\omega \cdot 2$ è $\omega$ preso due volte. Il suo lavoro precedente del 1883 usava l'ordine inverso. Le sue sezioni sulle potenze e sulla forma normale trattano i numeri della seconda classe di numeri, gli ordinali numerabili, e il paragrafo 19 scrive ciascuno di essi in base $\omega$, come nel @thm:oar-cantor-normal-form. Il paragrafo 20 tratta i numeri epsilon, le soluzioni di $\omega^\xi = \xi$, e il più piccolo di essi, $\varepsilon_0$. La nostra teoria copre tutti gli ordinali, non solo quelli numerabili, perché la ricorsione transfinita (Capitolo 4) definisce le operazioni per tutti in una volta.
:::

::: solution exr:oar-goodstein-paper
Una traccia, seguendo Rathjen [@rathjen2015]. Il teorema ristretto sugli ordinali afferma che ogni successione strettamente decrescente di ordinali minori di $\varepsilon_0$ è finita. Goodstein ha dimostrato che è equivalente a un enunciato sui numeri naturali [@goodstein1944]: che le successioni costruite con cambi di base in notazione ereditaria e con sottrazioni raggiungano $0$. Le successioni della @def:oar-goodstein sono di questo tipo. La dimostrazione del @thm:oar-goodstein è la direzione dagli ordinali ai numeri: una successione che non raggiunge $0$ darebbe una successione infinita decrescente sotto $\varepsilon_0$. Gentzen aveva dimostrato la coerenza dell'aritmetica di Peano mediante induzione transfinita fino a $\varepsilon_0$ [@gentzen1936], quindi una forma di questa induzione che parla solo di numeri era di interesse. In un primo momento Goodstein aveva intitolato l'articolo al teorema di Gentzen.
:::

::: solution exr:oar-kirby-paris
Una traccia. Kirby e Paris hanno dimostrato che l'enunciato «ogni successione di Goodstein raggiunge 0» può essere formulato nell'aritmetica di Peano ma non vi è dimostrabile [@kirby1982]. La loro dimostrazione usa modelli non standard dell'aritmetica. Nel gioco dell'idra, un giocatore taglia le teste di un albero finito, e l'albero fa crescere nuove teste dopo ogni taglio. Ogni albero rappresenta un ordinale minore di $\varepsilon_0$, e ogni taglio lo abbassa, quindi ogni gioco finisce. Kirby e Paris mostrano che nemmeno questo fatto è dimostrabile nell'aritmetica di Peano. Non c'è contraddizione con il @thm:oar-goodstein: la nostra dimostrazione funziona in ZF, che può dimostrare il buon ordinamento di $\varepsilon_0$ e quindi dimostra più dell'aritmetica di Peano.
:::
