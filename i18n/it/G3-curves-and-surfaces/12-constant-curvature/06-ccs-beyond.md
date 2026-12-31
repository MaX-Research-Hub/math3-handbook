---
title: Oltre il teorema di Hilbert
source: content/G3-curves-and-surfaces/12-constant-curvature/06-ccs-beyond.md
source_hash: "72fba38d"
translator: agent
reviewed_by: ""
---

Il teorema di Hilbert lascia due domande. Che cosa succede se la curvatura è negativa ma non costante? E se la superficie è meno liscia? Questa sezione enuncia i risultati di Efimov e di Nash e Kuiper, e cita un risultato recente sui dati che fissano una superficie compatta.

## Il teorema di Efimov

Il catenoide e l'elicoide sono completi, poiché sono sottoinsiemi chiusi di $\mathbb{R}^3$, e hanno $K < 0$ in ogni punto. Sul catenoide $\big( \cosh v\cos u, \ \cosh v\sin u, \ v \big)$ la curvatura è $K = -1/\cosh^4 v$, che tende a $0$ lontano dal collo. Efimov dimostrò nel 1964 che è sempre così [@efimov1964].

::: theorem thm:ccs-efimov (Efimov)
Non esiste una superficie regolare completa in $\mathbb{R}^3$ con $K \le -\delta$ in ogni punto, per una costante $\delta > 0$.
:::

La dimostrazione è lunga e non usa l'equazione di sine-Gordon, che vale solo per curvatura costante. Funziona per superfici di classe $C^2$. Quindi una superficie completa con curvatura negativa deve avere $\inf K = 0$ oppure in qualche punto non è una superficie regolare.

## Le immersioni isometriche

Il piano iperbolico esiste come superficie astratta, e il teorema di Hilbert dice che non esiste come superficie regolare nello spazio. Dietro tutti e due i teoremi c'è una domanda: quando una superficie astratta si può mettere nello spazio?

Sia $S$ una superficie astratta. Un'**immersione isometrica di una superficie** $S$ in $\mathbb{R}^3$ è un'applicazione $\mathbf{f} \colon S \to \mathbb{R}^3$ di classe $C^1$ che è un omeomorfismo sulla sua immagine e il cui differenziale conserva la prima forma fondamentale, cioè $\langle d\mathbf{f}_q\mathbf{a}, d\mathbf{f}_q\mathbf{b} \rangle = \langle \mathbf{a}, \mathbf{b} \rangle_q$ per tutti i vettori tangenti $\mathbf{a}$ e $\mathbf{b}$ in ogni punto $q$. Allora $\mathbf{f}$ conserva le lunghezze di tutte le curve. Un'applicazione è [breve]{.idx} quando non allunga nessuna curva. I teoremi di Hilbert ed Efimov riguardano applicazioni di classe $C^2$, che hanno una seconda forma fondamentale e una curvatura gaussiana. Per applicazioni di classe $C^1$ la risposta è diversa.

::: theorem thm:ccs-nash-kuiper (Nash e Kuiper)
Sia $S$ una superficie astratta compatta e sia $\mathbf{f}_0 \colon S \to \mathbb{R}^3$ un'immersione breve liscia. Allora per ogni $\varepsilon > 0$ esiste un'immersione isometrica $\mathbf{f} \colon S \to \mathbb{R}^3$ di classe $C^1$ con $\lVert \mathbf{f} - \mathbf{f}_0 \rVert < \varepsilon$ in ogni punto.
:::

Nash lo dimostrò nel 1954 con due dimensioni di spazio in più [@nash1954], e Kuiper lo ridusse a $\mathbb{R}^3$ nel 1955 [@kuiper1955]. Ogni superficie può diventare breve con un'omotetia di fattore piccolo. Quindi la sfera unitaria ha immersioni isometriche di classe $C^1$ in una palla di raggio $0.01$, e il toro piatto, cioè il quadrato $[0, 1]^2$ con i lati opposti incollati e $E = G = 1$, $F = 0$, ha un'immersione isometrica di classe $C^1$ nello spazio. Non ha invece un'immersione isometrica di classe $C^2$, poiché per il @thm:gcv-compact-elliptic ogni superficie compatta di classe $C^2$ nello spazio ha un punto con $K > 0$. Lo stesso metodo dà applicazioni di classe $C^1$ del piano iperbolico nello spazio che conservano la sua prima forma fondamentale.

Il metodo aggiunge lunghezza con piccole onde, dette corrugazioni. In una dimensione funziona come nella @fig:ccs-beyond. Una circonferenza di raggio $r < 1$ è breve rispetto alla circonferenza di lunghezza $2\pi$. Aggiungiamo $N$ onde nella direzione normale, con ampiezza scelta in modo che la lunghezza diventi $2\pi$. Al crescere di $N$ le onde diventano più piccole, le curve convergono uniformemente alla circonferenza di raggio $r$, e le loro lunghezze restano $2\pi$. Su una superficie, un'onda aggiunge lunghezza in una sola direzione. Nash e Kuiper aggiungono a turno onde in tre direzioni, con frequenze che crescono da un passo all'altro, e dimostrano che il limite ha un piano tangente continuo ma nessuna curvatura.

::: figure fig:ccs-beyond {fig=g3-ccs-beyond width=0.9}
La circonferenza di raggio $r = 0.7$ (tratteggiata) e due curve ondulate di lunghezza $2\pi$ vicine alla circonferenza, con $N = 12$ e $N = 40$ onde. La seconda è più vicina alla circonferenza e ha la stessa lunghezza.
:::

Nel 2012 Borrelli, Jabrane, Lazarus e Thibert calcolarono un'immersione di questo tipo del toro piatto e la disegnarono [@borrelli2012]. La loro superficie ha corrugazioni su più scale, ognuna molto più fine della precedente, e la sua normale ruota secondo un motivo che si ripete da una scala all'altra, simile a un frattale. Le immagini mostrano un toro coperto di onde dentro onde.

## Le coppie di Bonnet

Il teorema di Bonnet (@thm:egr-bonnet) dice che le sei funzioni $E$, $F$, $G$, $e$, $f$, $g$ fissano una superficie a meno di un moto rigido. In generale meno dati non bastano. Una [coppia di Bonnet]{.idx} è una coppia di superfici isometriche, con la stessa curvatura media nei punti corrispondenti, che non sono congruenti. Bonnet trovò esempi locali nel 1867. Per lungo tempo non si sapeva se esistesse una coppia di Bonnet compatta. Nel 2025 Bobenko, Hoffmann e Sageman-Furnas costruirono due tori nello spazio che ne formano una [@bobenko2025]. I loro tori incontrano se stessi, e la domanda per le superfici compatte senza autointersezioni è ancora aperta.

## Dove vive il piano iperbolico

Poiché nessuna superficie completa con $K = -1$ sta nello spazio, il piano iperbolico si studia come superficie astratta. Con il @thm:ccs-minding, il @thm:ccs-hopf-rinow e il @thm:ccs-hadamard si può dimostrare che ogni superficie completa, semplicemente connessa, con $K = -1$ è isometrica a $\mathbb{H}$. Insieme alla sfera e al piano, è uno dei tre modelli di curvatura costante. Esistono altre rappresentazioni, come il disco di Poincaré, che è l'immagine di $\mathbb{H}$ con un'applicazione conforme del semipiano sul disco unitario.

::: check chk:ccs-beyond
1. L'elicoide ha $K = -1/(1 + v^2)^2$ nella carta $(v\cos u, \ v\sin u, \ u)$. Perché il teorema di Efimov non vale per l'elicoide?
2. Perché il toro piatto non ha un'immersione isometrica di classe $C^2$ nello spazio?
3. Le curve corrugate della @fig:ccs-beyond convergono uniformemente alla circonferenza di raggio $r$. Le loro lunghezze convergono alla lunghezza della circonferenza?
:::
