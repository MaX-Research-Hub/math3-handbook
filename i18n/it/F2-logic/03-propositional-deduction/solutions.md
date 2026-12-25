---
title: Soluzioni
source: content/F2-logic/03-propositional-deduction/solutions.md
source_hash: "4d0d8c95"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pnd-why
1. $2^{30}$ righe, più di $10^9$. Ragione: se la congiunzione è vera, allora ciascuna delle sue parti è vera, e $p_1$ è una di queste.
2. Solo $p \to q$. Le altre due sono affermazioni sulle formule, nel metalinguaggio.
3. La proprietà 3 non vale: il sistema dimostra $\bot$ senza ipotesi, e $\bot$ non è una conseguenza di $\emptyset$. Le proprietà 1, 2 e 4 possono valere, per esempio in un sistema con l'unica regola «derivare qualsiasi formula da nessuna premessa».
:::

::: answer chk:pnd-trees
1. Sì, per il passo 1 della @def:pnd-derivation. Mostra $p \vdash p$, e $\Gamma \vdash p$ per ogni $\Gamma$ che contiene $p$.
2. Mostra $\Gamma \vdash p \wedge q$ per ogni $\Gamma$ che contiene $p$ e $q$.
3. No. La regola ${\to}\mathrm{I}^1$ scarica $p$, e la sua premessa ha la coppia aperta $(q, 1)$ con $q \neq p$, quindi la condizione del passo 2 non è soddisfatta.
:::

::: answer chk:pnd-and-implies
1. Supponi $[\varphi]^1$ e $[\psi]^2$. ${\wedge}\mathrm{I}$ dà $\varphi \wedge \psi$, e ${\to}\mathrm{E}$ con $(\varphi \wedge \psi) \to \chi$ dà $\chi$. Poi ${\to}\mathrm{I}^2$ dà $\psi \to \chi$, e ${\to}\mathrm{I}^1$ dà $\varphi \to (\psi \to \chi)$.
2. Da $[\varphi \wedge \psi]^1$, ${\wedge}\mathrm{E}$ dà $\varphi$, e ${\to}\mathrm{I}^1$ dà la prima formula. Da due foglie $[\varphi]^1$, ${\wedge}\mathrm{I}$ dà $\varphi \wedge \varphi$, e ${\to}\mathrm{I}^1$ scarica entrambe le foglie.
3. ${\wedge}\mathrm{E}$ (entrambe le forme), con premessa maggiore $\varphi \wedge \psi$; ${\to}\mathrm{E}$, con premessa maggiore $\varphi \to \psi$ (la premessa minore è $\varphi$); ${\vee}\mathrm{E}$, con premessa maggiore $\varphi \vee \psi$; e ${\bot}\mathrm{E}$, con premessa maggiore $\bot$. RAA sta nella riga di $\bot$, ma non è una regola di eliminazione.
:::

::: answer chk:pnd-or-negation
1. Supponi $[\neg (p \vee q)]^1$. Da $p$, ${\vee}\mathrm{I}$ dà $p \vee q$, e ${\to}\mathrm{E}$ dà $\bot$. Allora ${\to}\mathrm{I}^1$ dà $\neg \neg (p \vee q)$.
2. Usa ${\vee}\mathrm{E}^{1, 2}$ su $\varphi \vee \psi$. Nel caso $[\varphi]^1$, ${\to}\mathrm{E}$ con $\neg \varphi$ dà $\bot$, e ${\bot}\mathrm{E}$ dà $\psi$. Il caso $[\psi]^2$ è la foglia $\psi$. La regola ${\bot}\mathrm{E}$ gestisce il caso $\varphi$.
3. Sì. La condizione del passo 2 è verificata in ciascuna premessa singolarmente: l'etichetta 1 scarica $\varphi$ nel primo caso e $\psi$ nel secondo.
:::

::: answer chk:pnd-classical
1. Supponi $[\neg \neg \neg \varphi]^1$ e $[\varphi]^2$. Da $[\neg \varphi]^3$ e $\varphi$ ottieni $\bot$, e ${\to}\mathrm{I}^3$ dà $\neg \neg \varphi$. Con $\neg \neg \neg \varphi$, ${\to}\mathrm{E}$ dà $\bot$. Allora ${\to}\mathrm{I}^2$ dà $\neg \varphi$, e ${\to}\mathrm{I}^1$ dà la formula.
2. Supponi $[\neg \psi]^1$ e $[\neg \varphi]^2$. ${\to}\mathrm{E}$ con $\neg \varphi \to \psi$ dà $\psi$, e con $\neg \psi$ dà $\bot$. $\mathrm{RAA}^2$ dà $\varphi$, e ${\to}\mathrm{I}^1$ dà $\neg \psi \to \varphi$. Il passo $\mathrm{RAA}^2$ richiede RAA; ${\to}\mathrm{I}^2$ al suo posto darebbe solo $\neg \neg \varphi$.
3. Sì. Per la @def:pnd-intuitionistic manca solo RAA, e ${\bot}\mathrm{E}$ è una delle nove regole della logica intuizionistica.
:::

::: answer chk:pnd-derived-rules
1. $$ \dfrac{\dfrac{\neg \psi \quad \dfrac{\varphi \to \psi \quad [\varphi]^1}{\psi}\ {\to}\mathrm{E}}{\bot}\ {\to}\mathrm{E}}{\neg \varphi}\ {\to}\mathrm{I}^1 $$
2. Applica due volte la direzione da sinistra a destra della @prop:pnd-move-assumption: da $\varphi, \psi \vdash \varphi \wedge \psi$ si ottiene $\varphi \vdash \psi \to \varphi \wedge \psi$, e da questo si ottiene $\vdash \varphi \to (\psi \to \varphi \wedge \psi)$.
3. No. Sia $\Gamma = \{p_1, p_2, \dots\}$ e $\varphi = p_1 \wedge \dots \wedge p_{11}$. Dieci passi di ${\wedge}\mathrm{I}$ danno $\Gamma \vdash \varphi$. Un sottoinsieme $\Gamma_0$ di dieci formule esclude qualche $p_i$ con $i \leq 11$. L'assegnazione che rende $p_i$ falsa e le altre variabili vere soddisfa $\Gamma_0$ ma non $\varphi$, quindi $\Gamma_0 \nvdash \varphi$ per il teorema di correttezza del Capitolo 4.
:::

::: answer chk:pnd-hilbert
1. H1, con $\varphi = p \to q$ e $\psi = r$.
2. Da $\varphi \to \psi$, $\psi \to \chi$ e $\varphi$, le righe $\varphi$, $\varphi \to \psi$, $\psi$, $\psi \to \chi$, $\chi$ costituiscono una derivazione di Hilbert, con modus ponens sulle righe 3 e 5. Il @thm:pnd-deduction sposta $\varphi$ a destra.
3. No. Nella dimostrazione del @thm:pnd-hilbert-equivalent, una derivazione di Hilbert con H1, H2 e modus ponens diventa una derivazione in deduzione naturale che usa l'@ex:pnd-h1, l'@ex:pnd-h2 e ${\to}\mathrm{E}$, senza RAA. Ne seguirebbe $\vdash_{\mathrm{i}} \neg \neg p \to p$, mentre la @sec:pnd-classical afferma che questo è falso.
:::

::: answer chk:pnd-checking
1. `(impI 1 {p → (q → p)} (impI 2 {q → p} (hyp 1 {p})))`, il testo della @sec:pnd-checking.
2. Un errore: l'ipotesi $q$ ha l'etichetta 1, che scarica $p$.
3. No. La riga 3 si trova nel riquadro delle righe 2 e 3, e quel riquadro finisce prima che la riga 4 ne apra uno nuovo. La riga 5 si trova fuori da essa, e una riga può citare solo righe del proprio riquadro o di un riquadro che lo contiene.
:::

## Esercizi

::: solution exr:pnd-derive-basic
1. Da $[p \wedge q]^1$, la regola ${\wedge}\mathrm{E}$ dà $p$, la regola ${\vee}\mathrm{I}$ dà $p \vee q$ e ${\to}\mathrm{I}^1$ dà la formula.
2. Supponi $[q]^1$ e $[p]^2$. Applicando ${\to}\mathrm{E}$ a $p \to (q \to r)$ e $p$ si ottiene $q \to r$, e con $q$ si ottiene $r$. Quindi ${\to}\mathrm{I}^2$ dà $p \to r$ e ${\to}\mathrm{I}^1$ dà $q \to (p \to r)$.
3. Supponi $[p \to q]^1$, $[q \to r]^2$ e $[p]^3$. Due passi di ${\to}\mathrm{E}$ danno $q$ e poi $r$. Quindi ${\to}\mathrm{I}^3$, ${\to}\mathrm{I}^2$ e ${\to}\mathrm{I}^1$ danno la formula.
4. ${\vee}\mathrm{E}^{1, 2}$ con premessa maggiore $p \vee p$ e i due casi $[p]^1$ e $[p]^2$, ciascuno una derivazione a un solo passo di $p$:
$$ \dfrac{p \vee p \quad [p]^1 \quad [p]^2}{p}\ {\vee}\mathrm{E}^{1, 2} $$
:::

::: solution exr:pnd-find-fault
1. ${\to}\mathrm{I}^1$ scarica $q$, ma la sua premessa ha la coppia aperta $(p, 1)$, quindi la condizione del passo 2 non è soddisfatta. L'albero non è una derivazione. Con l'etichetta 0 sulla foglia $p$, è una derivazione di $q \to (p \vee q)$ da $p$.
2. Non è un'istanza di ${\to}\mathrm{E}$, che da $p \to q$ e $p$ ricava $q$. Il passo è la fallacia dell'affermazione del conseguente, e l'albero non è una derivazione. L'assegnazione $p = 0$, $q = 1$ mostra che $p \to q, q \nvDash p$.
3. In ${\vee}\mathrm{E}$ entrambi i casi devono terminare con la conclusione della regola. Il caso $[q]^2$ termina con $p \vee q$, non con $p$, quindi l'albero non è un'istanza della regola e non è una derivazione.
4. La foglia destra $p$ si trova fuori dalla premessa di ${\to}\mathrm{I}^1$, quindi nessuna regola la scarica, e le parentesi quadre sono errate. Come albero con la foglia destra aperta, è una derivazione con le ipotesi aperte $\{(p, 1)\}$. Mostra $p \vdash (p \to p) \wedge p$, non $\vdash (p \to p) \wedge p$.
:::

::: solution exr:pnd-open-assumptions
1. Nessuna regola scarica, quindi le ipotesi aperte sono $(p \wedge q, 0)$ e $(r, 1)$, e l'albero mostra $p \wedge q, r \vdash p \wedge (r \vee s)$.
2. ${\vee}\mathrm{E}^{1, 2}$ scarica l'etichetta 1 solo nel primo caso e l'etichetta 2 solo nel secondo. La premessa maggiore $p \vee q$ non compare in nessuno dei due, quindi $(p \vee q, 1)$ resta aperta, e l'albero mostra $p \vee q \vdash q \vee p$.
3. Senza ${\to}\mathrm{I}^1$ le due foglie $\varphi \wedge \psi$ sono aperte: le ipotesi aperte sono $(\varphi \to (\psi \to \chi), 0)$ e $(\varphi \wedge \psi, 1)$, e l'albero mostra $\varphi \to (\psi \to \chi), \varphi \wedge \psi \vdash \chi$.
:::

::: solution exr:pnd-negation
1. Supponi $[\neg \neg \varphi]^1$ e $[\neg \psi]^2$. Da $[\varphi]^3$ e $\varphi \to \psi$ ottieni $\psi$, e con $\neg \psi$ ottieni $\bot$; ${\to}\mathrm{I}^3$ dà $\neg \varphi$. Con $\neg \neg \varphi$, ${\to}\mathrm{E}$ dà $\bot$. Allora ${\to}\mathrm{I}^2$ dà $\neg \neg \psi$, e ${\to}\mathrm{I}^1$ dà la formula.
2. Supponi $[\varphi \leftrightarrow \neg \varphi]^1$, e ottieni $\varphi \to \neg \varphi$ e $\neg \varphi \to \varphi$ per ${\wedge}\mathrm{E}$. Da $[\varphi]^2$, $\varphi \to \neg \varphi$ dà $\neg \varphi$, e con $\varphi$ si ottiene $\bot$; ${\to}\mathrm{I}^2$ dà $\neg \varphi$. Allora $\neg \varphi \to \varphi$ dà $\varphi$, e una seconda copia della derivazione di $\neg \varphi$ dà $\bot$. ${\to}\mathrm{I}^1$ dà $\neg (\varphi \leftrightarrow \neg \varphi)$.
3. Supponi $[\neg \varphi \wedge \neg \psi]^1$. Usa ${\vee}\mathrm{E}^{2, 3}$ su $\varphi \vee \psi$: nel caso $[\varphi]^2$, ${\wedge}\mathrm{E}$ dà $\neg \varphi$ e ${\to}\mathrm{E}$ dà $\bot$; il caso $[\psi]^3$ è analogo con $\neg \psi$. Allora ${\to}\mathrm{I}^1$ dà $\neg (\neg \varphi \wedge \neg \psi)$.

Nessuna derivazione usa RAA.
:::

::: solution exr:pnd-distributive
1. Da $\varphi \wedge (\psi \vee \chi)$, ${\wedge}\mathrm{E}$ dà $\varphi$ e $\psi \vee \chi$. Usa ${\vee}\mathrm{E}^{1, 2}$ su $\psi \vee \chi$: da $[\psi]^1$, ${\wedge}\mathrm{I}$ con $\varphi$ dà $\varphi \wedge \psi$ e ${\vee}\mathrm{I}$ dà la disgiunzione; il caso $[\chi]^2$ è analogo. Viceversa, usa ${\vee}\mathrm{E}^{1, 2}$ su $(\varphi \wedge \psi) \vee (\varphi \wedge \chi)$: da $[\varphi \wedge \psi]^1$, ${\wedge}\mathrm{E}$ dà $\varphi$ e $\psi$, ${\vee}\mathrm{I}$ dà $\psi \vee \chi$, e ${\wedge}\mathrm{I}$ dà $\varphi \wedge (\psi \vee \chi)$; il caso $[\varphi \wedge \chi]^2$ è analogo.
2. Usa ${\vee}\mathrm{E}^{1, 2}$ su $\varphi \vee (\psi \wedge \chi)$. Da $[\varphi]^1$, ${\vee}\mathrm{I}$ dà $\varphi \vee \psi$ e $\varphi \vee \chi$, e ${\wedge}\mathrm{I}$ li unisce. Da $[\psi \wedge \chi]^2$, ${\wedge}\mathrm{E}$ e ${\vee}\mathrm{I}$ danno le stesse due formule. Viceversa, ${\wedge}\mathrm{E}$ dà $\varphi \vee \psi$ e $\varphi \vee \chi$. Usa ${\vee}\mathrm{E}^{1, 2}$ su $\varphi \vee \psi$. Nel caso $[\varphi]^1$, ${\vee}\mathrm{I}$ dà $\varphi \vee (\psi \wedge \chi)$. Nel caso $[\psi]^2$, usa ${\vee}\mathrm{E}^{3, 4}$ su $\varphi \vee \chi$: da $[\varphi]^3$, ${\vee}\mathrm{I}$; da $[\chi]^4$, ${\wedge}\mathrm{I}$ con $[\psi]^2$ dà $\psi \wedge \chi$, e ${\vee}\mathrm{I}$ dà l'obiettivo.
:::

::: solution exr:pnd-linear
Scrivi $\theta = (\varphi \to \psi) \vee (\psi \to \varphi)$.

1. Usa ${\vee}\mathrm{E}^{1, 2}$ su $\varphi \vee \neg \varphi$. Nel caso $[\varphi]^1$, ${\to}\mathrm{I}^3$ dà $\psi \to \varphi$ senza scaricare nulla, e ${\vee}\mathrm{I}$ dà $\theta$. Nel caso $[\neg \varphi]^2$, da $[\varphi]^4$ si ottiene $\bot$, poi $\psi$ per ${\bot}\mathrm{E}$, poi $\varphi \to \psi$ per ${\to}\mathrm{I}^4$, e ${\vee}\mathrm{I}$ dà $\theta$. Ciò mostra $\varphi \vee \neg \varphi \vdash \theta$, e la @prop:pnd-cut insieme alla @prop:pnd-excluded-middle dà $\vdash \theta$.
2. Supponi $[\neg \theta]^1$. Da $[\varphi]^2$, ${\to}\mathrm{I}^3$ dà $\psi \to \varphi$, ${\vee}\mathrm{I}$ dà $\theta$, e con $\neg \theta$ si ottiene $\bot$; ${\to}\mathrm{I}^2$ dà $\neg \varphi$. Da $[\varphi]^4$ e $\neg \varphi$ si ottiene $\bot$, poi $\psi$ per ${\bot}\mathrm{E}$, e $\varphi \to \psi$ per ${\to}\mathrm{I}^4$. ${\vee}\mathrm{I}$ dà $\theta$, e con $\neg \theta$ si ottiene $\bot$. $\mathrm{RAA}^1$ dà $\theta$.
3. Afferma che tra due qualsiasi proposizioni una implica l'altra, anche tra due senza alcuna relazione, come «piove» e «7 è primo». In logica, $\varphi \to \psi$ è vera ogni volta che $\psi$ è vera, e $\psi \to \varphi$ ogni volta che $\psi$ è falsa. L'implicazione di questo capitolo non richiede una connessione tra le sue parti.
:::

::: solution exr:pnd-iff
1. Da $[\varphi \leftrightarrow \psi]^1$, ${\wedge}\mathrm{E}$ dà $\varphi \to \psi$ e $\psi \to \varphi$, ${\wedge}\mathrm{I}$ le unisce nell'altro ordine, e ${\to}\mathrm{I}^1$ dà la formula.
2. ${\wedge}\mathrm{E}$ dà le quattro implicazioni. Da $[\varphi]^1$, due passi di ${\to}\mathrm{E}$ danno $\psi$ e $\chi$, e ${\to}\mathrm{I}^1$ dà $\varphi \to \chi$. Allo stesso modo $\chi \to \varphi$, e ${\wedge}\mathrm{I}$ le unisce.
3. Per $\neg \varphi \to \neg \psi$: supponi $[\neg \varphi]^1$ e $[\psi]^2$; $\psi \to \varphi$ dà $\varphi$, e $\neg \varphi$ dà $\bot$; ${\to}\mathrm{I}^2$ dà $\neg \psi$ e ${\to}\mathrm{I}^1$ l'implicazione. Per $\neg \psi \to \neg \varphi$ usa $\varphi \to \psi$ nello stesso modo, e unisci con ${\wedge}\mathrm{I}$. Nessun passo usa RAA.
:::

::: solution exr:pnd-fitch-to-tree
1. L'albero mostra $\vdash ((p \to q) \wedge (p \to r)) \to (p \to (q \wedge r))$. Scrivi $\alpha = (p \to q) \wedge (p \to r)$. Al di sopra di ${\wedge}\mathrm{I}$ i due rami sono
$$ \dfrac{\dfrac{[\alpha]^1}{p \to q}\ {\wedge}\mathrm{E} \quad [p]^2}{q}\ {\to}\mathrm{E} \qquad \dfrac{\dfrac{[\alpha]^1}{p \to r}\ {\wedge}\mathrm{E} \quad [p]^2}{r}\ {\to}\mathrm{E} $$
e al di sotto $q \wedge r$ dà ${\to}\mathrm{I}^2$ e ${\to}\mathrm{I}^1$. L'albero ha 11 nodi per 9 righe, poiché le righe 1 e 2 sono ciascuna citate due volte e producono due foglie ciascuna.
2. Sette righe: 1 $\varphi \to (\psi \to \chi)$, ipotesi; 2 $\varphi \wedge \psi$, ipotesi; 3 $\varphi$, ${\wedge}\mathrm{E}$ 2; 4 $\psi \to \chi$, ${\to}\mathrm{E}$ 1, 3; 5 $\psi$, ${\wedge}\mathrm{E}$ 2; 6 $\chi$, ${\to}\mathrm{E}$ 4, 5; 7 $(\varphi \wedge \psi) \to \chi$, ${\to}\mathrm{I}$ [2, 6]. Il riquadro della riga 1 non si chiude mai, poiché la sua ipotesi resta aperta. L'albero ha 8 nodi, poiché la riga 2 è citata due volte.
:::

::: solution exr:pnd-labels
1. Sia $D'$ il risultato. Dimostriamo per induzione su $D$, contemporaneamente per tutte le coppie, che $D'$ è una derivazione con la conclusione di $D$ le cui ipotesi aperte sono quelle di $D$ con $(\varphi, n)$ sostituita da $(\varphi, 0)$. Per un albero con un solo nodo l'affermazione vale per il passo 1. Supponiamo che $D$ termini con una regola $R$ con premesse $D_i$. Se $R$ scarica $\varphi$ con l'etichetta $n$ nella premessa $i$, le foglie $(\varphi, n)$ di $D_i$ non sono aperte in $D$, e $D_i$ resta invariata. In ciascuna delle altre premesse le foglie $(\varphi, n)$ che sono aperte in $D$ sono aperte in $D_i$, e si applica l'ipotesi induttiva. La condizione del passo 2 vale ancora: nessuna regola ha l'etichetta $0$, quindi le nuove coppie $(\varphi, 0)$ non sono soggette ad alcuna condizione, e le altre coppie restano invariate.
2. La dimostrazione del punto 1 funziona per qualsiasi nuova etichetta $m$ al posto di $0$, purché $m$ non compaia da nessuna parte in $D$. Ora sia $L$ l'insieme delle etichette maggiori di tutte le etichette di $D$. Per induzione su $D$, rietichettiamo $D$ con etichette di regola prese da $L$, tutte diverse tra loro, e lasciamo le foglie aperte invariate. Per una regola $R$ con le premesse $D_i$, dividiamo $L$ in insiemi disgiunti infiniti $L_0, L_1, \dots, L_k$ e rietichettiamo ciascuna $D_i$ con etichette prese da $L_i$. Scegliamo poi nuove etichette da $L_0$ per $R$, due diverse per ${\vee}\mathrm{E}$. Se $R$ scarica $\psi$ con l'etichetta $n$ nella premessa $i$, cambiamo l'etichetta delle foglie aperte $(\psi, n)$ di $D_i$ nella nuova etichetta di $R$, per il punto 1 con quella etichetta. Il risultato è una derivazione con la stessa conclusione e le stesse ipotesi aperte.
3. Sia $R$ la regola con etichetta $n$, e sia una foglia $(\varphi, n)$ nella premessa che $R$ indica per $n$. Nessuna altra regola ha etichetta $n$, quindi nessuna regola compresa tra la foglia e $R$ elimina la coppia, ed è $R$ a eliminarla. Viceversa, solo una regola con etichetta $n$ elimina la coppia $(\varphi, n)$, e solo nella premessa che essa indica, quindi deve essere $R$.
:::

::: solution exr:pnd-compute
1. I testi delle tre derivazioni sono qui sotto. Il verificatore restituisce le ipotesi aperte $p \vee q$, nessuna e $p \to (q \to r)$.
2. Con l'etichetta 0 sulle foglie aperte e `orI2` per il passo da $q$ a $p \vee q$, il verificatore rifiuta gli alberi da 1 a 3. I suoi messaggi sono «l'ipotesi p ha etichetta 1, che scarica q», «la regola impE non dà p» e «la regola orE non dà p». Accetta l'albero 4, con l'ipotesi aperta $p$, e `Derives` con la lista vuota riporta «l'ipotesi aperta p non è nella lista».
3. 18 nodi. La riga 1 è un'istanza di H2 e diventa l'albero dell'@ex:pnd-h2 con 10 nodi. Le righe 2 e 4 sono istanze di H1 e diventano alberi di 3 nodi ciascuno. Le righe 3 e 5 aggiungono ciascuna un nodo di ${\to}\mathrm{E}$. La derivazione diretta, $[\varphi]^1$ e ${\to}\mathrm{I}^1$, ha 2 nodi.

```text
(orE 1 2 {q ∨ p} (hyp 0 {p ∨ q})
  (orI2 {q ∨ p} (hyp 1 {p})) (orI1 {q ∨ p} (hyp 2 {q})))

(impI 1 {((p → q) → p) → p} (raa 2 {p} (impE {⊥} (hyp 2 {¬p})
  (impE {p} (hyp 1 {(p → q) → p})
    (impI 3 {p → q} (botE {q} (impE {⊥} (hyp 2 {¬p}) (hyp 3 {p}))))))))

(impI 1 {(p ∧ q) → r} (impE {r}
  (impE {q → r} (hyp 0 {p → (q → r)}) (andE1 {p} (hyp 1 {p ∧ q})))
  (andE2 {q} (hyp 1 {p ∧ q}))))
```
:::

::: solution exr:pnd-deduce-bound
1. Il caso 2 e il caso 3 aggiungono tre righe per ogni riga della deduzione data. Il caso 1 aggiunge cinque righe la prima volta e nessuna dopo, poiché la riga $\varphi \to \varphi$ può essere citata di nuovo. Se $c$ righe sono l'ipotesi $\varphi$, il risultato ha $3(m - c) + 5 \leq 3m + 2$ righe quando $c \geq 1$, e $3m$ righe quando $c = 0$. Il limite è raggiunto quando esattamente una riga è l'ipotesi $\varphi$.
2. Diciassette righe, $3 \cdot 5 + 2$. Le righe da 1 a 5 sono la deduzione di $p \to p$ dell'@ex:pnd-hilbert-identity. Le righe da 6 a 8 sono $p \to q$, l'istanza H1 $(p \to q) \to (p \to (p \to q))$ e $p \to (p \to q)$. Le righe da 9 a 11 sono l'istanza H2 $(p \to (p \to q)) \to ((p \to p) \to (p \to q))$, $(p \to p) \to (p \to q)$ e $p \to q$. Le righe da 12 a 14 sono $q \to r$, $(q \to r) \to (p \to (q \to r))$ e $p \to (q \to r)$. Le righe da 15 a 17 sono $(p \to (q \to r)) \to ((p \to q) \to (p \to r))$, $(p \to q) \to (p \to r)$ e $p \to r$. Il programma `Deduce` produce le stesse righe.
3. Se $m_j$ è la lunghezza dopo $j$ passi, allora $m_j + 1 \leq 3 (m_{j-1} + 1)$, quindi $m_k \leq 3^k (m + 1) - 1$.
:::

::: solution exr:pnd-hilbert-all
1. La dimostrazione del @thm:pnd-deduction usa solo H1, H2 e il modus ponens, e tratta ogni assioma nel caso 2. I nuovi assiomi sono assiomi, quindi la stessa dimostrazione funziona.
2. Se $\Gamma \vdash_{\mathrm{H}} \varphi$, sostituisci ogni assioma con una derivazione in deduzione naturale di esso e ogni passo di modus ponens con ${\to}\mathrm{E}$, come nel @thm:pnd-hilbert-equivalent. I nuovi assiomi hanno brevi derivazioni intuizionistiche; per l'ultimo, supponi $[\varphi \to \chi]^1$, $[\psi \to \chi]^2$, $[\varphi \vee \psi]^3$, usa ${\vee}\mathrm{E}$ su $\varphi \vee \psi$ con ${\to}\mathrm{E}$ in ciascun caso, e scarica le tre ipotesi. Viceversa, estendi l'induzione della dimostrazione del @thm:pnd-hilbert-equivalent con quattro casi. ${\wedge}\mathrm{I}$: da $\Delta \vdash_{\mathrm{H}} \varphi$ e $\Delta \vdash_{\mathrm{H}} \psi$, l'assioma $\varphi \to (\psi \to \varphi \wedge \psi)$ e due passi di modus ponens. ${\wedge}\mathrm{E}$ e ${\vee}\mathrm{I}$: un assioma e un passo. ${\vee}\mathrm{E}$: si ha $\Delta \vdash_{\mathrm{H}} \varphi \vee \psi$, $\Delta \cup \{\varphi\} \vdash_{\mathrm{H}} \chi$ e $\Delta \cup \{\psi\} \vdash_{\mathrm{H}} \chi$. La Parte 1 dà $\varphi \to \chi$ e $\psi \to \chi$ da $\Delta$, e l'ultimo assioma con tre passi dà $\chi$.
:::

::: solution exr:pnd-cut-size
1. Ciascuna delle $k$ foglie diventa una copia di $D$, quindi il risultato ha $e - k + k d$ nodi.
2. $E_i$ è ${\to}\mathrm{E}$ su $\alpha_i$ e $p_{i-1}$, e questo dà $p_{i-1} \to p_i$, poi ${\to}\mathrm{E}$ con una seconda foglia $p_{i-1}$; ha 5 nodi e due foglie $p_{i-1}$. Sia $N_i$ la dimensione della derivazione di $p_i$. Allora $N_1 = 5$ e $N_i = 5 - 2 + 2 N_{i-1} = 2 N_{i-1} + 3$, quindi $N_n + 3 = 2 (N_{n-1} + 3)$ e $N_n = 2^{n+2} - 3$.
3. Deriva prima $p_{i-1} \to p_i$ da $\alpha_i$ senza altra ipotesi aperta: da $\alpha_i$ e $[p_{i-1}]^1$ ottieni $p_{i-1} \to p_i$, con una seconda $[p_{i-1}]^1$ ottieni $p_i$, e ${\to}\mathrm{I}^1$ dà $p_{i-1} \to p_i$, in 6 nodi. Poi un passo di ${\to}\mathrm{E}$ con la derivazione di $p_{i-1}$ dà $p_i$. Ogni passo aggiunge 7 nodi, e la derivazione di $p_n$ ha $7n + 1$ nodi. Mettendo la formula usata due volte dietro un'implicazione si mantiene una sola copia della derivazione di $p_{i-1}$.
:::

::: solution exr:pnd-peirce-em
1. Supponi $[(\varphi \to \psi) \to \varphi]^1$ e usa ${\vee}\mathrm{E}^{2, 3}$ su $\varphi \vee \neg \varphi$. Il caso $[\varphi]^2$ è la foglia $\varphi$. Nel caso $[\neg \varphi]^3$, da $[\varphi]^4$ si ottiene $\bot$, poi $\psi$ per ${\bot}\mathrm{E}$ e $\varphi \to \psi$ per ${\to}\mathrm{I}^4$, e l'assunzione 1 dà $\varphi$. Poi ${\to}\mathrm{I}^1$.
2. Supponi $[\neg \neg \varphi]^1$ e usa ${\vee}\mathrm{E}^{2, 3}$ su $\varphi \vee \neg \varphi$. Il caso $[\varphi]^2$ è la foglia. Nel caso $[\neg \varphi]^3$, ${\to}\mathrm{E}$ dà $\bot$ e ${\bot}\mathrm{E}$ dà $\varphi$. Poi ${\to}\mathrm{I}^1$.
3. Se $\Gamma \cup \mathrm{EM} \vdash_{\mathrm{i}} \varphi$, allora $\Gamma \cup \mathrm{EM} \vdash \varphi$, e la @prop:pnd-excluded-middle insieme alla @prop:pnd-cut elimina i membri finiti di $\mathrm{EM}$ che la derivazione usa. Viceversa, sostituisci ogni passo $\mathrm{RAA}^n$ di una derivazione, da una derivazione $D$ di $\bot$ a $\psi$, con ${\vee}\mathrm{E}$ etichettato con $m$ e $n$, dove $m$ è nuovo:
$$ \dfrac{\psi \vee \neg \psi \qquad [\psi]^m \qquad \dfrac{D}{\psi}\ {\bot}\mathrm{E}}{\psi}\ {\vee}\mathrm{E}^{m, n} $$
La regola scarica in $D$ le stesse foglie $\neg \psi$ di $\mathrm{RAA}^n$, e la foglia $\psi \vee \neg \psi$ resta libera. Per induzione sulle derivazioni, il risultato è una derivazione intuizionistica di $\varphi$ da $\Gamma \cup \mathrm{EM}$.
:::

::: solution exr:pnd-glivenko-one
1. Supponi $[\neg (\neg \neg \varphi \to \varphi)]^1$. Da $[\varphi]^2$, ${\to}\mathrm{I}^3$ dà $\neg \neg \varphi \to \varphi$ senza discarichi e con l'ipotesi 1 si ottiene $\bot$; ${\to}\mathrm{I}^2$ dà $\neg \varphi$. Da $[\neg \neg \varphi]^4$ e $\neg \varphi$ si ottiene $\bot$, poi $\varphi$ per ${\bot}\mathrm{E}$, e $\neg \neg \varphi \to \varphi$ per ${\to}\mathrm{I}^4$. Con l'ipotesi 1 si ottiene $\bot$ e ${\to}\mathrm{I}^1$ dà la formula.
2. Sia $P$ la formula di Peirce e supponi $[\neg P]^1$. Da $[\varphi]^2$, ${\to}\mathrm{I}^3$ dà $P$ senza discarichi, quindi si ottiene $\bot$, e ${\to}\mathrm{I}^2$ dà $\neg \varphi$. Ora ricava $P$ come nella dimostrazione della @prop:pnd-peirce, con questa $\neg \varphi$ al posto dell'ipotesi $[\neg \varphi]^2$: da $[(\varphi \to \psi) \to \varphi]^4$ e $\varphi \to \psi$, che si ottiene da $\neg \varphi$ per ${\bot}\mathrm{E}$ e ${\to}\mathrm{I}$, ricava $\varphi$; ${\to}\mathrm{I}^4$ dà $P$. Con $\neg P$ si ottiene $\bot$ e ${\to}\mathrm{I}^1$ dà $\neg \neg P$.
3. Prendi la derivazione della punto 2 dell'@exr:pnd-linear e sostituisci il suo ultimo passo $\mathrm{RAA}^1$ con ${\to}\mathrm{I}^1$.

In ogni parte il trucco è lo stesso: deriva $\neg \varphi$ dall'obiettivo negato, poi usa $\neg \varphi$ dove la derivazione classica usava l'assurdo.
:::

::: solution exr:pnd-gentzen
1. In NJ con $\neg$ come connettivo: da $[\neg \varphi]^1$ e $[\varphi]^2$, ${\neg}\mathrm{E}$ dà $\bot$, e ${\to}\mathrm{I}^2$, ${\to}\mathrm{I}^1$ danno $\neg \varphi \to (\varphi \to \bot)$. Da $[\varphi \to \bot]^1$ e $[\varphi]^2$, ${\to}\mathrm{E}$ dà $\bot$, ${\neg}\mathrm{I}^2$ dà $\neg \varphi$, e ${\to}\mathrm{I}^1$ dà $(\varphi \to \bot) \to \neg \varphi$. Quindi $\neg \varphi$ e $\varphi \to \bot$ possono sostituirsi a vicenda, e ${\neg}\mathrm{I}$ e ${\neg}\mathrm{E}$ diventano ${\to}\mathrm{I}$ e ${\to}\mathrm{E}$ per $\varphi \to \bot$. Le altre regole di NJ sono quelle di questo capitolo senza RAA.
2. Per la parte 1, NK deriva $\varphi$ da $\Gamma$ esattamente quando $\Gamma \cup \mathrm{EM} \vdash_{\mathrm{i}} \varphi$. Per la punto 3 dell'@exr:pnd-peirce-em, ciò vale esattamente quando $\Gamma \vdash \varphi$.
3. Dall'assioma $p \Rightarrow p$, la regola per $\neg$ dà $\Rightarrow p, \neg p$. La regola per $\vee$ su $\neg p$ dà $\Rightarrow p, p \vee \neg p$, e su $p$ dà $\Rightarrow p \vee \neg p, p \vee \neg p$. La contrazione dà $\Rightarrow p \vee \neg p$. Il passo per $\neg$ sposta $p$ a destra, dove deve restare accanto a $\neg p$ finché la regola per $\vee$ non le unisce. Con al massimo una formula a destra, che è il calcolo intuizionista di Gentzen LJ, la derivazione fallisce al suo secondo passo.
:::

::: solution exr:pnd-frege
1. Da $d \to (b \to a)$, $b$ e $d$, le righe $d$, $d \to (b \to a)$, $b \to a$, $b$, $a$ costituiscono una derivazione di Hilbert con due passi di modus ponens. Il @thm:pnd-deduction, applicato tre volte, dà $\vdash_{\mathrm{H}} (d \to (b \to a)) \to (b \to (d \to a))$. La sua dimostrazione usa solo H1, H2 e il modus ponens.
2. Da $b \to a$, $a \to \bot$ e $b$, due passi di modus ponens danno $a$ e poi $\bot$. Tre usi del @thm:pnd-deduction danno $(b \to a) \to ((a \to \bot) \to (b \to \bot))$, che è il quarto assioma con $\neg$ letto come $\cdot \to \bot$. Da $a$ e $a \to \bot$, un passo dà $\bot$, e due usi danno $a \to ((a \to \bot) \to \bot)$, che è $a \to \neg \neg a$.
3. Ognuno dei sei assiomi è derivabile nel sistema di Hilbert: il primo, il secondo e il quinto sono istanze di H1, H2 e H3, e gli altri tre sono i punti 1 e 2. In una derivazione con gli assiomi di Frege, sostituisci ogni riga che è un assioma con la sua derivazione di Hilbert, e mantieni i passi di modus ponens.
:::

::: solution exr:pnd-glivenko
1. Per la prima affermazione, supponi $[\neg \beta]^1$. Da $[\alpha \to \beta]^2$ e $[\alpha]^3$ ottieni $\beta$ e poi $\bot$; ${\to}\mathrm{I}^3$ dà $\neg \alpha$, e $\neg \neg \alpha$ dà $\bot$. ${\to}\mathrm{I}^2$ dà $\neg (\alpha \to \beta)$, e $\neg \neg (\alpha \to \beta)$ dà $\bot$. Poi ${\to}\mathrm{I}^1$. Per la seconda, supponi $[\neg (\alpha \wedge \beta)]^1$; da $[\alpha]^2$ e $[\beta]^3$ ottieni $\alpha \wedge \beta$ e $\bot$; ${\to}\mathrm{I}^3$ e $\neg \neg \beta$ danno $\bot$; ${\to}\mathrm{I}^2$ e $\neg \neg \alpha$ danno $\bot$; poi ${\to}\mathrm{I}^1$. Per la terza, ${\to}\mathrm{I}^1$ su $[\bot]^1$ dà $\bot \to \bot$, che è $\neg \bot$, e $\neg \neg \bot$ dà $\bot$.
2. Scrivi $\Gamma^{*} = \{\neg \neg \gamma : \gamma \in \Gamma\}$ e dimostra l'affermazione per l'insieme delle formule aperte di $D$, per induzione su $D$. Una foglia $\psi$ dà $\neg \neg \psi \vdash_{\mathrm{i}} \neg \neg \psi$. Per ${\to}\mathrm{E}$ e ${\wedge}\mathrm{I}$ usa la parte 1. Per ${\wedge}\mathrm{E}$ e ${\vee}\mathrm{I}$, lo stesso metodo dà $\neg \neg (\alpha \wedge \beta) \vdash_{\mathrm{i}} \neg \neg \alpha$ e $\neg \neg \alpha \vdash_{\mathrm{i}} \neg \neg (\alpha \vee \beta)$. Per ${\bot}\mathrm{E}$, la terza affermazione della parte 1 dà $\bot$, e ${\bot}\mathrm{E}$ dà $\neg \neg \psi$. Per ${\to}\mathrm{I}$ con la premessa $\beta$ e l'ipotesi scaricata $\alpha$, l'ipotesi dà $\Gamma^{*}, \neg \neg \alpha \vdash_{\mathrm{i}} \neg \neg \beta$, quindi $\Gamma^{*} \vdash_{\mathrm{i}} \neg \neg \alpha \to \neg \neg \beta$. Per ottenere $\neg \neg (\alpha \to \beta)$, supponi $[\neg (\alpha \to \beta)]^1$. Da $[\beta]^2$, ${\to}\mathrm{I}$ dà $\alpha \to \beta$ e quindi $\bot$, e ${\to}\mathrm{I}^2$ dà $\neg \beta$. Da $[\neg \alpha]^4$ e $[\alpha]^5$ ottieni $\bot$, poi $\beta$, poi $\alpha \to \beta$ per ${\to}\mathrm{I}^5$, e $\bot$; ${\to}\mathrm{I}^4$ dà $\neg \neg \alpha$. Poi $\neg \neg \beta$, e con $\neg \beta$ si ottiene $\bot$; ${\to}\mathrm{I}^1$ conclude. Per ${\vee}\mathrm{E}$ su $\alpha \vee \beta$ con la conclusione $\chi$, l'ipotesi dà $\neg \neg (\alpha \vee \beta)$, $\neg \neg \alpha \to \neg \neg \chi$ e $\neg \neg \beta \to \neg \neg \chi$. Supponi $[\neg \chi]^1$; in ogni caso di $[\alpha \vee \beta]^2$, $\alpha$ dà $\neg \neg \alpha$ per l'@ex:pnd-negation, poi $\neg \neg \chi$ e $\bot$; quindi $\neg (\alpha \vee \beta)$, e $\bot$, e ${\to}\mathrm{I}^1$ dà $\neg \neg \chi$. Per $\mathrm{RAA}$ con $\neg \psi$ scaricata, l'ipotesi e la parte 1 danno $\Gamma^{*}, \neg \neg \neg \psi \vdash_{\mathrm{i}} \bot$, quindi $\Gamma^{*} \vdash_{\mathrm{i}} \neg \neg \neg \neg \psi$. La punto 1 del @chk:pnd-classical, per la formula $\neg \psi$, dà $\neg \neg \psi$.
3. Con $\Gamma = \emptyset$, la parte 2 dà: se $\vdash \varphi$, allora $\vdash_{\mathrm{i}} \neg \neg \varphi$. Per $p \vee \neg p$ dà $\vdash_{\mathrm{i}} \neg \neg (p \vee \neg p)$, l'albero a destra della @fig:pnd-raa. La @sec:pnd-classical afferma che $p \vee \neg p$ stessa non è derivabile senza RAA, quindi le due negazioni non possono essere rimosse in generale.
:::
