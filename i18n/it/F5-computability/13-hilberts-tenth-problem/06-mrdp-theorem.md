---
title: Il teorema MRDP
source: content/F5-computability/13-hilberts-tenth-problem/06-mrdp-theorem.md
source_hash: "0296ed13"
translator: agent
reviewed_by: ""
---

Tutti i pezzi sono al loro posto. La prima dimostrazione parte dalle formule del Capitolo 9, la seconda dalle macchine del Capitolo 1.

## Dimostrazione dalle formule $\Sigma_1$

::: proof (Dimostrazione del @thm:mrdp-mrdp)
Sia $A \subseteq \mathbb{N}^k$ r.e. Per il @thm:ginc-ce-sigma-one, $A$ è definita da una formula $\exists y_1 \cdots \exists y_n \, \varphi$ con $\varphi$ limitata (@def:pa-delta-zero). Poiché la @prop:mrdp-closure ammette quantificatori esistenziali, basta mostrare che ogni formula limitata definisce una relazione diofantea.

Spingiamo ogni negazione verso l'interno con $\neg \forall z < t \, \psi \equiv \exists z < t \, \neg \psi$ e la sua duale, e con le leggi di De Morgan. Il risultato è una formula limitata in cui $\neg$ compare solo davanti a formule atomiche. Dimostriamo per induzione su tali formule che ciascuna definisce una relazione diofantea nelle sue variabili libere. Un termine di $\mathcal{L}_A$ (@def:pa-language) denota un polinomio a coefficienti in $\mathbb{N}$.

Formule atomiche e loro negazioni. $s = t$ è diofantea, e lo è anche $s < t$, come $\exists w \, (s + w + 1 = t)$. Allora $s \ne t$ è $s < t \vee t < s$, e $\neg (s < t)$ è $t < s \vee s = t$.

$\wedge$, $\vee$ ed $\exists z < t$. Le prime due sono la @prop:mrdp-closure, e $\exists z < t \, \psi$ è $\exists z \, (z < t \wedge \psi)$.

$\forall z < t \, \psi$. Sia $\psi$ una formula che definisce la relazione diofantea $R(z, b)$, dove $b$ elenca le altre variabili libere. Allora $\forall z < t \, \psi$ vale esattamente quando $t = 0$, oppure esiste $y$ tale che $y + 1 = t$ e $\forall z \le y \, R(z, b)$. Quest'ultima relazione è diofantea per il @cor:mrdp-bounded, e resta tale se si sostituisce il polinomio $t$.
:::

Con il @thm:mrdp-ce, gli insiemi r.e. sono esattamente gli insiemi diofantei. Questo teorema è il punto d'arrivo del volume. Il Capitolo 1 ha chiesto che cosa può fare un calcolatore, e il Capitolo 6 ha trovato il problema dell'arresto; la risposta ora rimanda a una questione sugli interi che Hilbert pose nel 1900. Per il @thm:mrdp-tenth, nessun programma decide se un'equazione polinomiale a coefficienti interi ammette una soluzione. La dimostrazione ha richiesto settant'anni e quattro passi (@fig:mrdp-history).

::: figure fig:mrdp-history {fig=f5-mrdp-history width=1.0}
Una linea del tempo dal problema di Hilbert del 1900 al teorema. La forma normale di Davis arrivò nel 1953 e l'ipotesi di Julia Robinson nel 1952. Davis, Putnam e Robinson dimostrarono nel 1961 che gli insiemi r.e. sono diofantei esponenziali, e Matiyasevich dimostrò l'ipotesi nel 1970. Articoli successivi diedero il polinomio per i primi nel 1976 e la dimostrazione con le macchine a registri nel 1984.
:::

## Dimostrazione dalle macchine a registri

Jones e Matiyasevich hanno scritto l'intera esecuzione di una macchina a registri come cifre di pochi numeri grandi [@jonesmatiyasevich1984]. La loro dimostrazione evita le formule e il teorema del quantificatore limitato.

Un programma $I_1, \dots, I_n$ (@def:rgm-program) è in *forma normale* se non contiene $\mathrm{halt}$ e se ogni salto $k$ di un $\mathrm{dec}(r, k)$ è tra $1, \dots, n + 1$. Ogni programma può essere portato in forma normale senza cambiare gli ingressi su cui si ferma. Sostituisci $\mathrm{halt}$ con $\mathrm{dec}(z, n + 1)$ per un registro $z$ che il programma non usa mai, e ogni salto fuori da $1, \dots, n$ con un salto a $n + 1$. Allora l'esecuzione si ferma (@def:rgm-configuration) esattamente quando raggiunge la riga $n + 1$.

Fissiamo un'esecuzione di $s$ passi con configurazioni $(\ell_t; r_{0, t}, \dots, r_{m, t})$, e una base $B = 2^K$. Mettiamo ogni passo $t$ nella posizione $B^t$: siano $I = \sum_{t \le s} B^t$ e $R_j = \sum_t r_{j, t} B^t$, sia $Z_j$ il numero con cifra $1$ dove $r_{j, t} > 0$, e sia $L_i$ quello con cifra $1$ dove $\ell_t = i$. Per una riga $i$ che contiene $\mathrm{dec}(r, k)$, sia $M_i$ il numero con cifra $1$ dove $\ell_t = i$ e $r_{r, t} > 0$, e sia $X_i = L_i + Z_r - 2 M_i$.

::: proposition prop:mrdp-register (Aritmetizzazione di un'esecuzione) {lean="none: the proof codes a run of a register machine in digits, and it is long"}
Sia $I_1, \dots, I_n$ un programma in forma normale con registri $R_0, \dots, R_m$, e sia $x \in \mathbb{N}^k$, con $x_j = 0$ per $j = 0$ e $j > k$. L'esecuzione su $x$ raggiunge la riga $n + 1$ esattamente quando esistono $s$, $K$, $B$, $I$, $R_j$, $Z_j$, $L_i$, $M_i$ e $X_i$ tali che

1. $B = 2^K$, $B / 2 > n + 1$ e $B / 2 > x_j$ per ogni $j$;
2. $1 + (B - 1) I = B^{s + 1}$;
3. $R_j \preceq (B/2 - 1) I$;
4. $L_i, Z_j, M_i, X_i \preceq I$;
5. $L_1 + \cdots + L_{n + 1} = I$ e $L_{n + 1} = B^s$;
6. $L_i + Z_r = 2 M_i + X_i$ per ogni riga $i$ con $\mathrm{dec}(r, k)$;
7. $(B/2) Z_j \preceq R_j + (B/2 - 1) I \preceq (B/2) Z_j + (B/2 - 1) I$;
8. $L_j = [j = 1] + B S_j$, dove $S_j$ somma $L_i$ per $\mathrm{inc}$ in $i = j - 1$, $M_i$ per $\mathrm{dec}$ in $i = j - 1$, e $L_i - M_i$ per ogni $\mathrm{dec}(r, j)$ in $i$;
9. $R_j + B \sum M_i \equiv x_j + B R_j + B \sum L_i \pmod{B^{s + 1}}$, dove le somme sono sulle righe $i$ con un $\mathrm{dec}$ di $R_j$ a sinistra, e con $\mathrm{inc}(j)$ a destra.
:::

::: proof
Se l'esecuzione raggiunge la riga $n + 1$ dopo $s$ passi, prendiamo i numeri sopra con $B / 2 > n + 1$ e $B / 2 > x_j + s$ per ogni $j$, così che ogni cifra di $R_j$ sia inferiore a $B/2$. Allora ogni condizione vale cifra per cifra. La (2) è la somma di una serie geometrica. La (6) è $[\ell] + [r > 0] = 2 [\ell \wedge r > 0] + [\text{esattamente uno}]$. La (7) dice che il bit $K - 1$ della cifra $r_{j, t} + B/2 - 1$ vale $1$ esattamente quando $r_{j, t} > 0$. La (8) dice da dove proviene il passo $t + 1$, e la (9) dice che $r_{j, t + 1} + [\text{dec}] = r_{j, t} + [\text{inc}]$ e $r_{j, 0} = x_j$.

Dell'altra direzione diamo solo lo schema; i dettagli sono in [@jonesmatiyasevich1984]. Per (2) i numeri hanno cifre nelle posizioni $0, \dots, s$. Per (4) e (5), ogni posizione $t$ ha esattamente un $i$ con cifra $1$ in $L_i$; chiamiamolo $\ell_t$. Per (3) le cifre di $R_j$ sono inferiori a $B/2$, e per (1) lo è anche ogni $x_j$. Quindi le somme in (7) e (9) non hanno riporti, e (1) fa lo stesso per (8). Allora (7) rende $Z_j$ l'indicatore di $r_{j, t} > 0$, e (6) rende $M_i$ l'indicatore di $\ell_t = i$ e $r_{r, t} > 0$. Per induzione su $t$, con l'invariante che $(\ell_t; r_{0, t}, \dots)$ è la configurazione dell'esecuzione al passo $t$, (8) e (9) danno il passo $t + 1$. Per (5), la riga $n + 1$ è raggiunta al passo $s$.
:::

::: proof (Seconda dimostrazione del @thm:mrdp-mrdp)
Sia $A \subseteq \mathbb{N}^k$ r.e. Per la @def:cenum-ce è il dominio di una funzione calcolabile parziale, quindi un programma si ferma esattamente sugli ingressi in $A$ (@def:rgm-computable). Portiamolo in forma normale. Nella @prop:mrdp-register, $\preceq$ è diofantea per la @prop:mrdp-binomial, e $2^K$ e $B^{s + 1}$ sono diofantei per il @thm:mrdp-exponential. Le altre condizioni sono equazioni polinomiali e congruenze, e il numero di incognite dipende solo dal programma. Quindi $A$ è la proiezione di una relazione diofantea, e la @prop:mrdp-closure conclude la dimostrazione.
:::

::: algorithm alg:mrdp-arithmetize (I numeri di un'esecuzione)
Ingressi: un programma in forma normale, un ingresso $x$ e un limite di passi.

1. Esegui il programma. Se non raggiunge la riga $n + 1$ entro il limite, fermati.
2. Scegli il più piccolo $K$ tale che $B/2 > n + 1$ e $B/2 > x_j + s$, e costruisci ogni numero dalle sue cifre, partendo dal passo $s$.
3. Verifica le condizioni da (1) a (9) della @prop:mrdp-register.
:::

`Arithmetize` nel pacchetto Go esegue questi passi. `EvenNormal` è il programma $\mathrm{dec}(1, 4)$, $\mathrm{dec}(1, 2)$, $\mathrm{dec}(2, 1)$, che raggiunge la riga $4$ esattamente sugli ingressi pari. Sull'ingresso $4$ richiede $s = 7$ passi, quindi $K = 5$ e $B = 32$ (@fig:mrdp-register). Cambiare una cifra di $R_1$ viola la condizione (9), e `Check` lo segnala.

::: figure fig:mrdp-register {fig=f5-mrdp-register width=1.0}
L'esecuzione di `EvenNormal` sull'ingresso $4$, una colonna per ogni passo $t = 0, \dots, 7$, in base $B = 32$. La riga $R_1$ ha le cifre $4, 3, 2, 2, 1, 0, 0, 0$, quindi $R_1 = 1116260$. Le righe $L_1, L_2, L_3, L_4$ contrassegnano la riga di ogni passo, e $Z_1$, $M_1$, $X_1$ seguono le condizioni (6) e (7).
:::

::: check chk:mrdp-theorem
1. Nella prima dimostrazione, quale passo usa il teorema del quantificatore limitato?
2. Nella @fig:mrdp-register, leggi le cifre di $L_1$ e $M_1$.
3. Perché la forma normale usa un registro che il programma non usa mai?
:::
