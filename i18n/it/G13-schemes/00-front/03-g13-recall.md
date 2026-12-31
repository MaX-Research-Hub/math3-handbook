---
title: Cosa G13 riprende da A7, F6 e G7
source: content/G13-schemes/00-front/03-g13-recall.md
source_hash: "fac7ca80"
translator: agent
reviewed_by: ""
---

Questo libro non dimostra di nuovo ciò che A7, F6, G7 e gli altri prerequisiti hanno dimostrato. Questa pagina elenca ciò che i suoi primi quattro capitoli riprendono, un breve capoverso per ogni gruppo di idee, nell'ordine in cui i capitoli le usano per la prima volta. Ogni capoverso indica le etichette dei volumi precedenti, così puoi aprire la definizione o il teorema stesso. Dal Capitolo 5 in poi, ogni capitolo riprende ciò che gli serve nel punto in cui gli serve. Gli schemi che tornano in molti capitoli sono nella @sec:g13-how-to-use.

## Usati dal Capitolo 1 in poi

**Fasci.** Un prefascio su uno spazio $X$ assegna un insieme $F(U)$ per ogni aperto $U$, e un'applicazione di restrizione per ogni inclusione (@def:shv-presheaf). È un fascio quando ogni famiglia compatibile di sezioni si incolla in esattamente una sezione (@def:shv-sheaf). Questa condizione afferma che un certo diagramma è un equalizzatore (@thm:shv-equalizer). Il Capitolo 1 prende i fasci di anelli e di moduli, e verifica la condizione su una base di aperti.

**Spighe.** La spiga $F_x$ è il colimite filtrato degli insiemi $F(U)$ sugli aperti $U$ che contengono $x$, e l'immagine di una sezione in essa è il suo germe (@def:shv-stalk). Ogni elemento di un colimite filtrato proviene da un solo stadio, e due elementi sono uguali quando diventano uguali in uno stadio successivo (@prop:lim-filtered-set). Due sezioni di un fascio con gli stessi germi sono uguali (@prop:shv-germs-equal). Un morfismo di fasci è un isomorfismo esattamente quando è una biiezione su ogni spiga (@thm:shv-stalks-iso).

**Il fascio associato a un prefascio.** Ogni prefascio $F$ ha una fascificazione $F^{\#}$ con le stesse spighe, e ogni morfismo da $F$ a un fascio si fattorizza attraverso di essa in un unico modo (@def:shv-sheafification, @thm:shv-sheafification). Il fascio costante si ottiene da un prefascio costante in questo modo (@def:shv-constant, @prop:shv-constant). Il fascio a grattacielo in un punto $x$ ha lo stesso valore su ogni aperto che contiene $x$ (@def:shv-skyscraper).

**Successioni esatte di fasci.** I fasci di gruppi abeliani su uno spazio formano una categoria abeliana, e una successione di essi è esatta esattamente quando è esatta su ogni spiga (@thm:shv-abelian). Un morfismo suriettivo di fasci non è per forza suriettiva sulle sezioni globali (@prop:shv-exponential). Il Capitolo 1 e il Capitolo 8 usano entrambi questi fatti.

**Immagine diretta e controimmagine.** Per un'applicazione continua $f : X \to Y$ il fascio $f_\ast F$ ha le sezioni $F(f^{-1}(V))$ su $V$, e $f^{-1}G$ è costruito dalle sezioni di $G$ vicino all'immagine (@def:shv-images). Il funtore $f^{-1}$ è aggiunto sinistro a $f_\ast$ (@thm:shv-image-adjunction). Il Capitolo 1 usa questo per scrivere un'applicazione di fasci di anelli in due modi.

## Usati dal Capitolo 2 in poi

**Lo spettro di un anello.** $\operatorname{Spec} A$ è l'insieme degli ideali primi di $A$ (@def:prsp-spectrum). I suoi chiusi sono gli insiemi $V(I)$ dei primi che contengono un ideale $I$ (@def:prsp-zariski, @prop:prsp-closed-sets). Gli ideali radicali corrispondono ai chiusi (@thm:prsp-correspondence). Un'applicazione di anelli $A \to B$ dà un'applicazione continua $\operatorname{Spec} B \to \operatorname{Spec} A$ (@prop:prsp-functorial). Ogni ricoprimento aperto di $\operatorname{Spec} A$ ha una sottoricoprimento finita (@prop:prsp-quasi-compact). I sottoinsiemi che sono sia aperti sia chiusi corrispondono agli idempotenti di $A$ (@prop:prsp-idempotents). I primi di $\mathbb{Z}[x]$ sono di quattro tipi: $(0)$, $(p)$, $(f)$ e $(p, g)$ (@exr:prsp-dim-zx). Qui $p$ è un numero primo, $f$ è primitivo e irriducibile di grado positivo, e $g$ è monico e irriducibile modulo $p$.

**Punti generici e componenti.** I chiusi irriducibili sono gli insiemi $V(\mathfrak{p})$, e $\mathfrak{p}$ è l'unico punto generico di $V(\mathfrak{p})$ (@def:prsp-generic-point, @thm:prsp-irreducible). Ogni primo contiene un primo minimale (@prop:prsp-minimal-exist), e i primi minimali corrispondono alle componenti irriducibili (@cor:prsp-minimal-components). Lo spettro di un anello noetheriano ha un numero finito di componenti (@prop:prsp-noetherian-space, @thm:prsp-components).

**Localizzazione.** $A_f$ è l'anello delle frazioni $a/f^n$ (@def:lclz-away), ed è isomorfo ad $A[x]/(fx - 1)$ (@prop:lclz-away-quotient). Per un primo $\mathfrak{p}$, $A_{\mathfrak{p}}$ è l'anello locale delle frazioni $a/s$ con $s \notin \mathfrak{p}$ (@def:lclz-at-prime, @prop:lclz-local). Un'applicazione da $A$ che manda i denominatori in unità si estende in un unico modo alle frazioni (@thm:lclz-universal). I primi di $S^{-1}A$ sono i primi di $A$ che non incontrano $S$ (@thm:lclz-prime-correspondence). Il Capitolo 2 interpreta $A_f$ come l'anello delle funzioni su $D(f)$, e $A_{\mathfrak{p}}$ come una spiga.

**Questioni locali.** La localizzazione è esatta (@prop:injf-localization-exact). Commuta con i quozienti, e con la somma e l'intersezione di due sottomoduli (@prop:lclz-operations). Un modulo è $0$, un'applicazione è iniettiva o suriettiva, e una successione è esatta appena questo vale in ogni ideale massimale (@prop:lclz-exact-local). Un anello è ridotto esattamente quando tutti i suoi anelli locali lo sono (@prop:lclz-reduced-local).

**Campi residui e fibre.** Il campo residuo di un primo è $k(\mathfrak{p}) = A_{\mathfrak{p}}/\mathfrak{p}A_{\mathfrak{p}}$ (@def:lclz-residue-field). Per un'applicazione di anelli $A \to B$ i primi di $B$ sopra $\mathfrak{p}$ sono i primi di $B \otimes_A k(\mathfrak{p})$ (@thm:lclz-fibre). Il Capitolo 2 chiama questo campo $\kappa(x)$, e il Capitolo 4 fa della fibra uno schema.

**Anelli con pochi primi.** Un'algebra di dimensione finita su un campo è artiniana (@prop:nart-finite-algebra), e un anello artiniano è un prodotto di anelli locali artiniani (@thm:nart-structure). Per ideali a due a due coprimi il teorema cinese dei resti scrive un anello quoziente come un prodotto (@thm:rcrt-crt). Il Capitolo 2 trova con essi gli spettri di anelli finiti.

**Equivalenze e funtori aggiunti.** Un funtore è un'equivalenza di categorie esattamente quando è pienamente fedele e ogni oggetto è isomorfo a uno nella sua immagine (@thm:eqv-criterion). Conserva isomorfismi, monomorfismi, oggetti iniziali e oggetti terminali (@prop:eqv-preserves). Un'equivalenza duale inverte le frecce (@def:eqv-dual). Due aggiunti sinistri di un funtore sono isomorfi in un unico modo che rispetta le unità (@def:adj-adjunction, @thm:adj-unique). Per funtori additivi tra categorie abeliane, un aggiunto sinistro è esatto a destra e un aggiunto destro è esatto a sinistra (@prop:abc-adjoint-exact). Il Capitolo 2 dimostra che la categoria degli anelli e quella degli schemi affini sono dualmente equivalenti.

**Il dizionario di una varietà affine.** Su un campo algebricamente chiuso, i punti di una varietà affine $X$ sono gli ideali massimali di $k[X]$ (@thm:avar-dictionary). Quindi $X$ è lo spazio dei punti chiusi di $\operatorname{Spec} k[X]$ (@prop:avar-closed-points). Le applicazioni polinomiali $X \to Y$ corrispondono agli omomorfismi $k[Y] \to k[X]$ di $k$-algebre (@thm:avar-pullback). Per una varietà quasiproiettiva $X$, l'anello delle funzioni regolari su $X$ prende il posto di $k[X]$ (@prop:mrat-to-affine). Il Capitolo 2 dimostra questo per le applicazioni da uno spazio localmente anellato a uno schema affine.

## Usati dal Capitolo 3 in poi

**Spazio proiettivo su un campo.** I punti di $\mathbb{P}^n$ sono le rette per l'origine di $k^{n + 1}$ (@def:pvar-space), e $\mathbb{P}^n$ è ricoperto da $n + 1$ pezzi affini standard (@def:pvar-piece). Su un campo con $q$ elementi esso ha $1 + q + \dots + q^n$ punti (@prop:pvar-count-space). Il Capitolo 3 incolla gli stessi pezzi su un anello qualsiasi.

**Varietà come spazi incollati.** Uno spazio con funzioni ha un anello di funzioni verso $k$ su ogni aperto (@def:vspc-space). Le varietà affini vengono incollate in prevarietà (@def:vspc-prevariety, @thm:vspc-gluing). Una varietà è una prevarietà con diagonale chiusa (@def:vspc-variety). Il Capitolo 3 trasforma una varietà in uno schema, e il Capitolo 6 riprende la condizione sulla diagonale.

**Punti chiusi di algebre di tipo finito.** Un campo che è generato come algebra su $k$ da un numero finito di elementi è un'estensione finita di $k$ (@thm:nlst-zariski). Quindi ogni ideale massimale di un'algebra affine su $k$ ha un campo residuo finito su $k$ (@prop:nlst-residue-fields). In tale algebra, e in un'algebra di tipo finito su $\mathbb{Z}$, ogni primo è un'intersezione di ideali massimali (@prop:nlst-jacobson). Nel secondo caso i campi residui degli ideali massimali sono finiti (@prop:nlst-z-residue).

## Usati dal Capitolo 4 in poi

**Pullback.** Un pullback di $X \to Z$ e $Y \to Z$ è un oggetto $P$ sopra entrambi, attraverso cui ogni altro oggetto di questo tipo si fattorizza in un unico modo (@def:lim-pullback). Due quadrati pullback affiancati formano un rettangolo pullback (@prop:lim-pasting). Quando $Z$ è un oggetto terminale, che riceve esattamente un morfismo da ogni oggetto (@def:lim-terminal), il pullback è il prodotto. Un prodotto fibrato di schemi è un pullback nella categoria degli schemi.

**Prodotti tensori di algebre.** Il prodotto tensoriale di due $R$-algebre è un'$R$-algebra. Per $A$, $B$ e $C$ commutativi, due applicazioni $A \to C$ e $B \to C$ di $R$-algebre provengono da esattamente un'applicazione $A \otimes_R B \to C$ (@thm:tnsm-algebra). L'anello $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}$ è $\mathbb{C} \times \mathbb{C}$ (@prop:tnsm-cc), quindi un prodotto di due punti può avere due punti. Il funtore $M \otimes_R -$ è esatto a destra (@thm:tnsm-right-exact).

**Funtori rappresentabili.** Un funtore è rappresentabile quando è isomorfo a $\operatorname{Hom}(-, A)$ o a $\operatorname{Hom}(A, -)$ per un oggetto $A$ (@def:yon-representable). Per il lemma di Yoneda le trasformazioni naturali da $\operatorname{Hom}(-, X)$ a $F$ sono gli elementi di $F(X)$ (@thm:yon-lemma). Quindi un oggetto è noto quando sono note tutte le applicazioni verso di esso (@cor:yon-iso). Una rappresentazione coincide con un elemento universale (@def:yon-universal-element, @prop:yon-universal). Il Capitolo 4 usa questo per le applicazioni verso un prodotto fibrato, e il Capitolo 12 costruisce una teoria su di esso.

**Prodotti di spazi proiettivi.** L'embedding di Segre rende $\mathbb{P}^n \times \mathbb{P}^m$ una varietà proiettiva (@prop:mrat-segre). Il Capitolo 7 dimostra questo su una base qualsiasi.
