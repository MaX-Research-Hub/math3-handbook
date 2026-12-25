---
title: Il progetto FLT
source: content/F4-formal-mathematics/10-large-projects/05-blue-flt.md
source_hash: "aa7c4a31"
translator: agent
reviewed_by: ""
---

L'ultimo teorema di Fermat afferma che $a^n + b^n = c^n$ non ha soluzioni tra gli interi positivi quando $n \ge 3$. Andrew Wiles lo dimostrò nel 1995, con un passo che completò insieme a Richard Taylor [@wiles1995; @taylorwiles1995]. La dimostrazione utilizza gran parte della teoria dei numeri del Novecento. La sua formalizzazione è il progetto più grande di questo capitolo.

## Il piano

Kevin Buzzard ha annunciato il progetto nell'aprile 2024 [@buzzard2024]. L'EPSRC, l'ente britannico per la ricerca, lo finanzia per cinque anni, da ottobre 2024 a settembre 2029 [@flt2024]. Il suo primo obiettivo non è una dimostrazione completa. È ridurre il teorema a risultati già noti alla fine degli anni 1980. Il blueprint enuncia questi risultati e li dà per noti, e il progetto dimostra tutto ciò che è arrivato dopo [@buzzard2026]. La via non è quella di Wiles. È una via più recente, dovuta a Khare e modificata da Taylor.

La @fig:blue-flt-plan mostra la parte superiore del piano. Fermat dimostrò il caso $n = 4$ e Eulero il caso $n = 3$, quindi un controesempio ne dà uno con esponente primo $p \ge 5$. Un controesempio di questo tipo dà un pacchetto di Frey, e da esso la curva di Frey $Y^2 = X(X - a^p)(X + b^p)$. I punti d'ordine $p$ su questa curva danno una rappresentazione $\rho$ del gruppo di Galois dei numeri algebrici. Il teorema di Mazur mostra che $\rho$ è irriducibile. Il resto della dimostrazione mostra che $\rho$ è riducibile. Questa contraddizione dimostra il teorema.

::: figure fig:blue-flt-plan {fig=f4-blue-flt-plan width=1.0}
I livelli superiori del blueprint del progetto FLT, tratti dai Capitoli 2 e 3. Un arco va da ogni nodo al nodo che lo utilizza. I nodi grigi sono risultati noti prima del 1990. I nodi blu richiedono la matematica degli anni 1990 e successivi e contengono il lavoro principale del progetto. I nodi bianchi sono definizioni e passi brevi. I numeri sono quelli del blueprint e «s. r.» significa scarsamente ramificata.
:::

La nuova matematica sta nella seconda metà. Una rappresentazione come $\rho$ è *scarsamente ramificata*: è non ramificata in ogni primo diverso da 2 e $p$, e si comporta in modo speciale in questi due primi. Il Teorema 3.4 del blueprint afferma che ogni rappresentazione scarsamente ramificata modulo un primo $\ell \ge 3$ è riducibile. La sua dimostrazione usa i Teoremi 3.6, 3.7 e 3.9, i nodi blu in fondo alla figura. I Teoremi 3.6 e 3.7 richiedono forme moderne del metodo di Wiles e di Taylor e Wiles, e i capitoli successivi del blueprint le preparano. La maggior parte del lavoro del progetto è qui.

## La situazione a dicembre 2026

Il progetto ha costruito gran parte della teoria di cui il suo piano ha bisogno: adeli, algebre di quaternioni, operatori di Hecke, e altro ancora. Molte parti sono confluite in Mathlib. Nel blueprint queste appaiono come piccoli progetti a sé stanti.

Nel settembre 2026 è apparsa una diversa formalizzazione. Un modello di IA dell'azienda Anthropic ha prodotto una dimostrazione completa dell'ultimo teorema di Fermat in Lean in undici giorni [@buzzard2026b]. Segue la via più antica di Wiles e di Taylor e Wiles, come Darmon, Diamond e Taylor l'avevano spiegata nel 1995. Ha più di 13 milioni di righe e richiede quasi venti volte più tempo per compilare rispetto a Mathlib. Buzzard l'ha compilata e verificata.

Questa dimostrazione non chiude il progetto FLT. Il progetto ha ancora due obiettivi che una dimostrazione non raggiunge. Uno è aggiungere a Mathlib gli oggetti principali della teoria dei numeri moderna, in una forma utilizzabile da altri. L'altro è un documento in cui si può esplorare la dimostrazione moderna, nodo per nodo. Una dimostrazione di 13 milioni di righe che nessuno ha letto è verificata, ma non spiega. Il blueprint del progetto è scritto per le persone.

::: check chk:blue-flt
1. Perché il piano richiede solo esponenti primi $p \ge 5$?
2. Che cosa significa ridurre un teorema a risultati degli anni 1980? Quali nodi della @fig:blue-flt-plan sono dati per noti?
3. Indica un obiettivo del progetto FLT che una dimostrazione formale completa non raggiunge.
:::
