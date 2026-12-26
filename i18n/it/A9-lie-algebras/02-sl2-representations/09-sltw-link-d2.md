---
title: "Collegamento: successioni unimodali"
source: content/A9-lie-algebras/02-sl2-representations/09-sltw-link-d2.md
source_hash: "731c2a7f"
translator: agent
reviewed_by: ""
---

Se una successione di numeri interi è l'elenco delle molteplicità dei pesi di una parità in un modulo, essa deve crescere e poi decrescere. Questa sezione applica l'idea alle partizioni dentro una scatola.

## Partizioni dentro una scatola {#sec:sltw-link-d2-box link=D2}

Per il @thm:qan-partitions-in-box, il coefficiente di $q^s$ nel [[gaussian-binomial|coefficiente binomiale gaussiano]] $\binom{a + b}{a}_q$ è il numero $p(s)$ di partizioni di $s$ che entrano nella scatola $a \times b$: al più $a$ parti, ciascuna al più $b$. Per la scatola $3 \times 3$,
$$ \binom{6}{3}_q = 1 + q + 2q^2 + 3q^3 + 3q^4 + 3q^5 + 3q^6 + 2q^7 + q^8 + q^9 , $$ {#eq:sltw-box-three}
con la somma $20 = \binom{6}{3}$ per $q = 1$ (@fig:sltw-gaussian).

::: figure fig:sltw-gaussian {fig=a9-sltw-gaussian width=0.95}
Le $20$ partizioni nella scatola $3 \times 3$, in colonne per grandezza. Le colonne contengono $1, 1, 2, 3, 3, 3, 3, 2, 1, 1$ partizioni. Una partizione di $s$ ha peso $9 - 2s$ nel modulo $S^3V(3)$.
:::

La simmetria $p(s) = p(ab - s)$ è la @prop:qan-symmetry. Deriva dal complementare di una partizione nella scatola. Che $p$ cresca fino al centro è più difficile. È il teorema di Sylvester, il @thm:qan-unimodal, che quel volume enuncia senza dimostrazione.

## Un'azione sulle partizioni {#sec:sltw-link-d2-action link=D2}

Stanley [@stanley1980] e Proctor [@proctor1982] dimostrano il teorema con un'azione di $\mathfrak{sl}_2$. Il passo principale è costruire un modulo che ha le partizioni nella scatola come base, con la grandezza come peso.

Prendiamo il modulo $S^aV(b)$, con l'azione dell'@eq:sltw-symmetric-action. Siano $v_0, \dots, v_b$ la base standard di $V(b)$. Per il @thm:wedge-symmetric-basis i prodotti $v_{i_1}v_{i_2} \cdots v_{i_a}$ con $b \ge i_1 \ge i_2 \ge \dots \ge i_a \ge 0$ formano una base di $S^aV(b)$. Un tale elenco di indici è una partizione con al più $a$ parti, ciascuna al più $b$, dove gli indici $0$ vengono omessi. Scriviamo quindi $v_\pi$ per il prodotto che corrisponde alla partizione $\pi$ nella scatola. Poiché $v_i$ ha peso $b - 2i$,
$$ hv_\pi = \sum_{j=1}^{a} (b - 2i_j)\, v_\pi = (ab - 2\lvert \pi \rvert)\, v_\pi . $$ {#eq:sltw-box-weight}

Quindi $h$ è diagonale su questa base e la molteplicità del peso $ab - 2s$ è $p(s)$. Ora la @prop:sltw-symmetric conclude la dimostrazione. Afferma $n_{\lambda + 2} \le n_\lambda$ per $\lambda \ge 0$. Con $\lambda = ab - 2s$ si ottiene
$$ p(s - 1) \le p(s) \qquad \text{per } 1 \le s \le ab/2 , $$
e $n_{-\lambda} = n_\lambda$ è $p(ab - s) = p(s)$. Dunque $p$ cresce fino al punto medio e poi decresce. Ciò dimostra il @thm:qan-unimodal, con $n = a + b$ e $k = a$.

Per l'@eq:sltw-symmetric-action e l'@eq:sltw-action l'operatore $f$ agisce su una partizione aggiungendo una casella in tutti i modi possibili:
$$ fv_\pi = \sum_{\pi'} (\text{un intero positivo}) \cdot v_{\pi'} , $$
sulle partizioni $\pi'$ nella scatola che si ottengono da $\pi$ con una casella in più. Per esempio, nella scatola $3 \times 3$, $f$ manda $v_2v_0v_0$ in $3v_3v_0v_0 + 2v_2v_1v_0$, e $v_1v_1v_0$ in $4v_2v_1v_0 + v_1v_1v_1$. L'@exr:sltw-partitions-in-a-box calcola i coefficienti e arriva a una conclusione più forte.

::: example ex:sltw-cubic-power (Il modulo per la scatola 3 per 3)
Per $a = b = 3$ i pesi $9, 7, 5, 3, 1$ hanno molteplicità $1, 1, 2, 3, 3$. Per l'@eq:sltw-multiplicity, $a_9 = 1$, $a_7 = 0$, $a_5 = 1$, $a_3 = 1$ e $a_1 = 0$. Quindi
$$ S^3V(3) \cong V(9) \oplus V(5) \oplus V(3), \qquad 20 = 10 + 6 + 4 . $$
In termini dell'@eq:sltw-box-three, i tre addendi sono le tre somme $1 + q + \dots + q^9$, $q^2 + \dots + q^7$ e $q^3 + \dots + q^6$.
:::

## Più di unimodale {#sec:sltw-link-d2-sperner link=D2}

Riflettere un diagramma rispetto alla sua diagonale trasforma la scatola $a \times b$ nella scatola $b \times a$. Quindi $S^aV(b)$ e $S^bV(a)$ hanno le stesse molteplicità, e per la @prop:sltw-complete-reducibility sono isomorfi. Questo isomorfismo è detto reciprocità di Hermite. Per $a = 2$ e $b = 3$ afferma che $S^2V(3) \cong S^3V(2) \cong V(6) \oplus V(2)$, di dimensione $10$.

Stanley usò l'azione per un enunciato più forte. Ordiniamo le partizioni nella scatola per inclusione dei diagrammi. Un insieme di partizioni in cui nessuna contiene un'altra è detto anticatena. Tutte le partizioni di una stessa grandezza $s$ formano un'anticatena, con $p(s)$ elementi.

Il teorema di Stanley afferma che nessuna anticatena nella scatola $a \times b$ ha più di $p(\lfloor ab/2 \rfloor)$ elementi [@stanley1980].

L'@exr:sltw-partitions-in-a-box lo dimostra con l'operatore $f$.

::: check chk:sltw-link-d2
1. Elenca le partizioni nella scatola $2 \times 2$ per grandezza e scomponi $S^2V(2)$.
2. Quale peso ha la partizione vuota in $S^aV(b)$, e qual è il vettore primitivo?
3. Quali addendi ha $S^2V(b)$ per $b = 4$?
:::
