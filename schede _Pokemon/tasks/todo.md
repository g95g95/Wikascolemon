# ▶ A CHE PUNTO SIAMO (18/12/2026)

## ▶ TASK LIST A BREVE E MEDIO TERMINE (18/12 sera, chiesta da Jacopo; proposta mia, da confermare)

Sostituisce quella del 6/12 più sotto. Jacopo sulla Salita: «Molto meglio, anche se non sono ancora soddisfatto».

**Breve termine: chiudere la montagna fino a Remigio**
1. [ ] **Salita, terzo giro.** Serve che Jacopo dica che cosa non lo convince ancora. Proposte mie: pareti che girano e fanno angoli come nel Percorso 119 (ora sono fasce dritte: mancano i blocchi d'angolo nello strumento), strada meno regolare, dislivelli anche di lato, una grotta o un belvedere.
2. [ ] **La stessa cura al resto della montagna:** Le Piagge (sei tornanti nel bosco, senza roccia), le Tre Caciare e la parete di San Giacomo (una fascia dritta sola).
3. [ ] **Jacopo gioca dalla quarta medaglia a Remigio** sulla ROM `ba4b48b199`: il punto del riquadro rosa nel Bosco, se nel labirinto ci si perde troppo o troppo poco, la difficoltà di stagionali, moglie e Remigio (le prove vincono truccando: non la misurano).
4. [ ] **Le scelte mie del 18/12 da confermare o cambiare:** nomi, mestieri e squadre degli stagionali; la moglie senza nome; che cosa non va nel bando; selvatici e disposizione delle Tre Caciare; arredo delle tre stanze dell'albergo.
5. [ ] **Figure proprie per stagionali e moglie** (ora sono di Smeraldo): prompt per i fogli di Jacopo.
6. [ ] **Guida e presentazione rigenerate** (sono del 16/12) e **bibbia della trama allineata** (Remigio, la moglie, il bando, le Tre Caciare).
7. [ ] **Numeri d'allenatore:** finiti. Liberarne altri (gli otto mai usati sono nel manuale) prima di aggiungere allenatori.

**Medio termine**
8. [ ] **Demo per gli amici fino alla quinta medaglia:** una partita intera di Jacopo dal treno a Remigio, poi decidere come consegnarla (ROM, istruzioni per l'emulatore, cosa chiedere).
9. [ ] **Che cosa viene dopo Remigio** (decisione di Jacopo): la sesta palestra e la zona che serve. Agganci già nel gioco: l'Hotel Panorama chiuso con l'ombra dietro i vetri, la seggiovia ferma per Monte Piselli, la Salaria chiusa dalla frana a Porta Romana.
10. [ ] **Pokédex nel salvataggio pieno:** decidere come fare spazio prima della prossima specie (cambia la struttura dei salvataggi).
11. [ ] **Sprite dei Pokémon, revisione a gruppi:** pezzetti staccati (sette fronti), retro di Cavedòne, retro di Cianghetta, quelli dell'inizio «un po' confusi».
12. [ ] **Testi:** le 220 descrizioni di mosse tagliate, le 62 abilità «ancora senza effetto», il dialetto riletto da un ascolano.
13. [ ] **Città:** bordi (mura, case, recinzioni al posto degli alberi), interni da riguardare, nomi ai personaggi generici.
14. [ ] **Più avanti:** la Lega collegata a Borgo Chiaro, giorno e notte, i versi dei Pokémon, le 15 evoluzioni rimaste.

## ▶ 18/12: SALITA RIFATTA, ALBERGO IN TRE STANZE, TRE CACIARE

Chiesto da Jacopo il 18/12. ROM del commit `ba4b48b199` di `pokemon-piceno` (compilazione 50360670997), **18 prove su 18** (`prova_salita.py` riscritta sul giro nuovo), `controlli.py` e `raggiungibili.py` puliti; installata in `pokemon-piceno.gba` e `rom-nuova.gba`; la precedente e il salvataggio delle 16:12 sono in `_scarico/rom_prima_del_18_12/`. Il dettaglio tecnico è nel manuale («La salita rifatta (18/12)»).

**Il salvataggio di Jacopo** (San Giacomo 38, 11) si apre e Oliver si muove, ma San Giacomo è cambiata sotto di lui: finché non entra in una porta vede la mappa di prima. Ora è sul prato accanto all'Hotel Panorama.

- [x] **Riquadro rosa nel Bosco dell'Impero.** Era un masso a sei righe dal confine con Colle San Marco: arrivando a piedi quelle righe restano disegnate col set di tessere della zona di prima. Massi e abeti ora stanno più in basso. Nell'emulatore non l'ho potuto rivedere (compare solo arrivando a piedi da nord con quel masso in vista): **da guardare giocando**.
- [x] **Bosco dell'Impero come il Bosco Petalo, di montagna:** sentieri stretti fra gli alberi, due rami, il torrente con due ponti di pietra, vicoli ciechi con gli strumenti; si entra da nord e si esce **a est, in fondo**. **Miei:** il disegno del labirinto, i posti dei quattro allenatori, un Elisir in più in un vicolo cieco.
- [x] **Colle San Marco più piccolo** (radura 32×20 invece di tutta la zona): rifugio, Eremo e due case attorno al bivio. **Mia** la disposizione.
- [x] **Scale che sembrano in discesa** (Jacopo ha scelto «ingresso di lato»): dal Bosco si esce a est e la Salita si percorre dal basso verso l'alto. San Giacomo sta sopra. (I sei gradoni dritti della prima versione sono stati rifatti la sera: voce qui sotto.)
- [x] **Salita più varia, con la roccia di Smeraldo** (Jacopo, 18/12 sera: «rimane davvero ancora troppo monotona… anche le salite e il marrone, non puoi usare quello già presente in Smeraldo?»): le pareti sono quelle del Percorso 119 di Hoenn, alte da due a quattro celle, due spezzate da uno sperone d'alberi; un torrente scende da una sorgente in cima e fa una cascata a ogni parete, la strada lo passa su quattro ponti di pietra; spuntoni di roccia, fiori, una conca senza uscita col laghetto. La stessa roccia fa la parete di San Giacomo e quella delle Tre Caciare. Viste nel gioco, con altre quattro zone per controllo (il set di tessere comune è cambiato). **Mia** tutta la disposizione. Lo strumento delle mappe ora sa fare pareti, cascate e spuntoni di Hoenn (manuale).
- [x] **San Giacomo girata di mezzo giro** (si arriva dal basso; **scelta mia**, obbligata dal verso della salita): in alto una parete di roccia con la scala per le Tre Caciare.
- [x] **Albergo Remigio in tre stanze**, sulle foto vere trovate in rete (sala rivestita di legno con le tovaglie bianche e il camino, bancone lungo con gli sgabelli, reception): hall, bar, sala ristorante, una dietro l'altra. **Mio** l'arredo.
- [x] **Gli stagionali si affrontano dentro l'albergo:** Sara (portiera, nella hall), Mirko (barista), Loris (cameriere) e Ezio (cuoco) in sala; classe STAGIONALE. **Miei:** nomi, mestieri, squadre (livelli 33-34), battute, figure in lotta e sprite presi da Smeraldo.
- [x] **La moglie di Remigio** in fondo alla sala: lotta (Camusci 34, Paguremo 35, Travertorre 35) e dice che Remigio è al Rifugio Tre Caciare. **Miei:** resta senza nome (in lotta «MOGLIE DI REMIGIO»), la squadra, le battute, la figura (la signora anziana di Smeraldo).
- [x] **Tre Caciare** (Jacopo ha scelto «zona + interno»): zona nuova sopra San Giacomo, con le tre caciare di pietra, e il Rifugio Tre Caciare col bar. Finché la moglie non è battuta due stagionali chiudono la strada. Remigio, la Medaglia Vetta e il saluto di fine demo sono nel rifugio. **Miei:** la disposizione, i selvatici (Caciara 30%, Camusci 20, Trecaciare 15, Peto 15, Pito 10, Geotrito 10), un PS-Su, il pastore e l'escursionista, che cosa non va nel bando (Jacopo: «banl = bando»; è il bando per la gestione del rifugio, scade oggi e manca un foglio), il disegno della caciara.
- [x] Sulla cartina del gioco le Tre Caciare sono una casella a est di San Giacomo. `tasks/mappa_intera.png` rifatta.

**Aperte**
- [ ] **Guida e presentazione non rigenerate** (`documenta.py` è già aggiornato: basta rilanciarle). I PDF nella radice della wiki sono quelli del 16/12.
- [ ] **La bibbia della trama** mette Remigio nell'albergo: da allineare se la storia della moglie e del rifugio resta.
- [ ] **Numeri d'allenatore finiti:** i cinque liberi li ha presi l'albergo. Nel manuale gli altri otto mai usati.
- [ ] Bosco e Salita nell'emulatore li ho visti in qualche schermata e percorsi con la prova, non passo per passo: da guardare giocando (anche il punto del riquadro rosa).

---

## ▶ Prima del 18/12

## ▶ 17/12: RITOCCHI DALLA PARTITA DI JACOPO, FATTI

Segnalati il 16/12 sera giocando; «Vai avanti con le modifiche che ho chiesto» (17/12). ROM del commit `868b8356d4` di `pokemon-piceno` (compilazione 50058169011), **18 prove su 18** (la nuova è `prova_ritocchi.py`), installata in `pokemon-piceno.gba` e `rom-nuova.gba`; la precedente e i salvataggi sono in `_scarico/rom_prima_del_17_12/` (quella senza le ombre in `rom_prima_delle_ombre/`). Il salvataggio di Jacopo delle 11:43 si apre nello stesso punto. `prova_palestre.py` è fallita una volta sulla prima compilazione (dopo la lotta con Nando non entrava a Castel di Lama) e poi è passata cinque volte su cinque: causa non trovata.

- [x] **Confine Borgo Solestà / Centro Storico.** Causa: venendo dalla Piazzarola vicino alla siepe, il gioco copiava nella mappa nuova anche le celle vuote di quella di prima e le disegnava come alberi sul fiume. Corretto in `src/fieldmap.c`. In più Borgo Solestà e Piazzarola ora confinano, così il fiume continua (con uno scalino: non cade sulle stesse colonne). **Mio** il confine nuovo. Il taglio netto fra prato e selciato è rimasto.
- [x] **Il Moro:** Oliver ci passa dietro, Russell appare davanti in (18, 14). **Mio:** Oliver scende da solo di fronte a lui prima che appaia.
- [x] **Panchine** e altri arredi sul terreno vero, in tutte le zone: `edifici.py` fa una copia del pezzo per ogni terreno chiesto in `fondi_arredi.json`. Se `porta_mappa.py` dice «terreno sbagliato», rilanciare `edifici.py` e poi la zona.
- [x] **Tronchi del Ventidio Basso** ridisegnati (`catasta()` in `mobili.py`): in Smeraldo non ce n'erano di pronti.
- [x] **Amicizia in lotta:** voce AMICIZIA nelle OPZIONI, spenta di partenza anche nei salvataggi di prima. Accesa valgono le regole di serie (da 180 resiste a 1 PS, da 220 guarisce dagli status e prende più esperienza, a 255 più brutti colpi). Le evoluzioni non cambiano. Le righe del menu sono alte 14 invece di 16.
- [x] **Scena della Baracchetta:** con chiunque dei due si parli, dialogo fra Tintorini e Renato, test e crollo, lotta, discorso di Renato. **Mie** le battute del dialogo.
- [x] **Perché i boscaioli abbattono gli alberi:** solo la prova; tolte le foglie dal discorso di Renato. Il rumore resta per Barbara d'Urso e Ossini.
- [x] **Confine nord di Borgo Chiaro:** siepe continua, la strada si ferma prima. Tolto il cartello «Borgo Solestà», che indicava una zona che di là non c'è. **Scelte mie.**
- [x] **Sprite del Moro:** tolto il pezzetto staccato (era la palla del mazzafrusto del retro, entrata nel ritaglio).

- [x] **Ombra in lotta** (Jacopo: «abbassa l'ombra»): mancava a tutti i nostri Pokémon e cadeva a metà dello sprite. Ora altezza, centro e larghezza si ricavano da ogni sprite con `tools/piceno/ombre.py` (da rilanciare quando cambia un fronte; `porta_pokedex.py` lo usa da sé). Viste in lotta Moro, Lupa, Cavedòne e Zanzi.

**Aperte**
- [ ] **Pezzetti staccati al bordo** in altri fronti, trovati da un conto: Bovfint, Cometella, Dehor, Favalanciata, Felignoto, Lupitte, Tuffito; in lotta se ne vede uno accanto a Lupa. Alcuni possono essere voluti. Con la revisione a gruppi.
- [ ] **Retro di Cavedòne:** guarda dalla parte opposta all'avversario. Con la revisione a gruppi.

**16/12, Cianghetta #137 nella wiki e nella ROM (Jacopo: «Mettila nella rom»).** ROM del commit `e2c3963c07` di `pokemon-piceno` (compilazione 49833837780), **17 prove su 17** (la nuova è `prova_cianghetta.py`), installata in `pokemon-piceno.gba` e `rom-nuova.gba`; la precedente e il salvataggio sono in `_scarico/rom_prima_del_16_12/`. Il salvataggio di Jacopo si apre uguale (squadra, mosse, posizione).
- Nell'erba di Maltignano al 7-10, 20% degli incontri (Cignalò dal 35 al 30, Pef'na dal 30 al 20, Sorcì dal 20 al 15). **Mie** le percentuali, il verso (Sneasel) e Sgambetto (60/100/20, solo danno), che era «Da decidere».
- Zampa in Mezzo e Ruzzolone hanno il loro effetto nel motore.
- [ ] Retro provvisorio, ridipinto da me dal fronte: manca il foglio fronte e retro di Jacopo.
- [ ] **Il Pokédex nel salvataggio è pieno:** un'altra specie sposterebbe la struttura dei salvataggi (vedi il manuale).
- [x] **16/12 sera, «Aggiorna tutto» (Jacopo):** guida e presentazione rigenerate (cinque medaglie, 23 zone, Cianghetta), PDF nella radice della wiki con le copie del 28/11 accanto; le cinque zone della salita sulla cartina del gioco, vista a schermo da San Giacomo e dalle Piagge. ROM del commit `4a870a352e` (compilazione 49842641409), **17 prove su 17**, installata in `pokemon-piceno.gba` e `rom-nuova.gba`; quella di prima e il salvataggio in `_scarico/rom_prima_del_16_12_sera/`.

ROM: **`rom-nuova.gba`** del commit `9e323a5a88` di `pokemon-piceno` (compilazione 49059191947); `pokemon-piceno.gba` è al commit `79102f010e` (San Giacomo ancora nella prima versione: da sostituire a mGBA chiuso; la vecchia ROM e il salvataggio sono in `_scarico/rom_prima_del_13_12/`); 16 prove su 16 (la sedicesima è `prova_salita.py`): **quindici prove su quindici**, `controlli.py` e `raggiungibili.py` puliti. **Non è ancora al posto di `pokemon-piceno.gba`**, che Jacopo aveva aperta in mGBA (è ferma a `8176521407`): chiuso mGBA, copiare `rom-nuova.gba` e `rom-nuova.sym` su `pokemon-piceno.gba` e `.sym`.

**Interni nuovi e salita per San Giacomo (12/12, Jacopo: «iniziare a mettere nuovi interni (tipo il forte malatesta) e iniziare a disegnare, senza accedere, la lunga e difficile strada in salita verso san Giacomo»; ha scelto: Forte Malatesta, Fortezza Pia, Cartiera Papale; partenza da Porta Cartara; quattro mappe o più):**
- Tre interni aperti, con personaggi che parlano e basta: Forte Malatesta (custode, turista, ragazzina), Fortezza Pia (guardia, anziano), Cartiera Papale (cartaio, ragazzo). Visti in gioco. **Miei:** arredo, personaggi, battute.
- Quattro zone a sud di Porta Cartara, una sotto l'altra: **Le Piagge** (sei tornanti), **Colle San Marco** (rifugio chiuso, Eremo, due case, fontana), **Bosco dell'Impero** (strada a serpente, quattro radure d'erba alta), **Salita di San Giacomo** (tre tratti dritti; la strada finisce contro gli alberi, lì verrà San Giacomo). Percorse a piedi in gioco da cima a fondo. Il varco a Porta Cartara è chiuso da due vigili. **Miei:** nomi, tracciati, personaggi, battute, musiche. Le piante le scrive `tools/piceno/salita.py`.
- **13/12, Jacopo ha detto sì a tutto e ha aggiunto: «prova a farla più variegata la salita, creando un ambiente più montano tra san marco e san giacomo»; per San Giacomo «puoi prendere la mappa del paese. È importante che ci sia anche l'hotel ristorante panorama che è chiuso ed in stato di abbandono».** Fatto e provato in gioco:
  - **Ambiente di montagna** (set nuovo `piceno_monte`): il Bosco ha un torrente col ponte, un laghetto, massi e abeti; l'ultima salita è rifatta a cinque gradoni di roccia con le scale, prati, massi, abeti, un laghetto.
  - **San Giacomo** (quinta zona): Albergo Remigio (la quinta palestra), Bar dello Sciatore (cura, punto di ripartenza), chiesa, due case, seggiovia ferma (solo il cartello), **Hotel Ristorante Panorama abbandonato** (chiuso, con un anziano che ne parla), la parete della montagna dietro. **13/12, Jacopo: «consulta la piantina e la salita di san giacomo così ti rendi conto meglio» → paese ridisegnato sulla pianta di OpenStreetMap** (provinciale da nord, Piazzale Luigi Ferri a est, bivio coi cippi di confine, strada per San Vito a ovest, Hotel Remigio a sud-est del bivio, strada per le Tre Caciare a est, villette a sud-ovest; la chiesa che avevo inventato è tolta). **Sulla mappa l'Hotel Panorama non c'è: il suo posto è mio, chiedere a Jacopo dov'è davvero.** Lungo la salita, cartelli del Rifugio Paci (903 m) e di Monte Giammatura (1029 m). Dalla strada vera: l'Eremo di San Marco sta sotto il pianoro, non sopra; a metà bosco c'è il Rifugio Paci; prima di San Giacomo caciare e una neviera: spunti non ancora usati.
  - **Remigio**: tipo Roccia, Travertorre 34, Paguremo 35, Trecaciare 35, Ornata 36; dà la quinta medaglia («MEDAGLIA VETTA»); dopo accenna alla luce nel Panorama. Figura e sprite provvisori (l'escursionista di Hoenn). **Miei:** squadra, nome della medaglia, battute.
  - **Dodici allenatori** (3 alle Piagge, 4 nel Bosco, 5 sull'ultima salita, livelli 31-35), **Pokémon dell'erba alta** per zona (30-36: Favette, Camusci, Peccio, Lupitte, Tramonto, Sparpagghjo, Paguremo, Pulcidoro, Cucu, Totera, Geotrito, Caciara, Pito, Peto, Trecaciare), **sei strumenti**. Tutto mio: la tabella è `SELVATICI` in `tools/piceno/salita.py`.
  - **Il rifugio di Colle San Marco cura** ed è punto di ripartenza.
  - **I vigili di Porta Cartara spariscono con la quarta medaglia.**
- **15/12, «Continua» su schermo nero.** Jacopo: «faccio continua e mi ritrovo oliver su uno schermo nero». Causa: rigenerando le mappe (stazione di San Benedetto) l'ordine in `layouts.json` cambia, e il salvataggio tiene il numero del layout (il suo: 806, Porta Maggiore, diventato un interno). Corretto nel motore (`LoadSaveblockMapHeader` in `src/overworld.c`): nelle zone del Piceno vale il layout della mappa. Commit `681be2ed6e`, compilazione 49535150542; provato col suo salvataggio (riparte a Porta Maggiore), **16 prove su 16**; installata in `pokemon-piceno.gba` e `rom-nuova.gba`. Nello stesso commit la `tasks/mappa_intera.png` ridisegnata.
- **14/12, correzioni dalla partita di Jacopo (dall'inizio fino a Campo Squarcia).** Sue parole: «Rivedere gli sprite di un po di pokemon / anche gli sprite piccoli (schermata cambia pokemon) / A castel di lama sotto la ferrovia si intravedono le cime degli alberi / Nice-dice parlano come se fossero una coppia ma è solo un personaggio nell'overworld / Porto un po più grande e meno "grossolano" nei disegni a san benedetto / I saluti di fine demo vanno messi più avanti ora / fare interni stazione sbt». Commit `9944b7f865` di `pokemon-piceno`; **16 prove su 16**, e visti in gioco porto, stazione, gemelle e muretto. ROM installata in `pokemon-piceno.gba` e `rom-nuova.gba`. Lo spazio degli Artifacts di GitHub era pieno: col sì di Jacopo cancellate 36 compilazioni vecchie (tenute `9e323a5a88`, `79102f010e`, `6995d9ee81`) e cambiato il workflow: **la ROM ora si scarica dalla release `ultima-build`** (`gh release download ultima-build -p "pokeemerald.*" --clobber`), gli Artifacts durano 3 giorni.
  - **Sprite (grandi e piccoli): in corso, «guardiamoli gruppo per gruppo» (Jacopo).** Sette fogli da 24 in `tasks/sprite/gruppo_NN.png` del gioco (`tools/piceno/fogli_sprite.py`); aperto il gruppo 1, in attesa dei suoi giudizi. Cinque voci «Quintanaro» in più nell'elenco (le forme) non trovano la cartella degli sprite: da guardare.
  - **Castel di Lama:** muretto lungo la ferrovia (riga 4). Mia la soluzione. Lo stesso difetto c'è a Maltignano, Marino, Monticelli, Oasi, Porta Maggiore, Spinetoli: non toccati.
  - **Nice e Dice, Lia e Mia:** due figure sulla mappa.
  - **Porto di San Benedetto:** banchina, due moli, pontile, faro, scogliera, cinque pescherecci ridisegnati (rossi e blu), tre barche, bitte, cassette e reti. Disposizione e disegni miei.
  - **Saluto di fine demo:** dopo Remigio (quinta medaglia), con «Cinque medaglie». Mio il punto scelto.
  - **Stazione di San Benedetto:** interno con bigliettaio e tre viaggiatori. Battute mie.
- **Mancano:** l'Ombra di San Giacomo (Parolisi) e l'interno del Panorama; allievi nella palestra di Remigio; una MT da Remigio; i fogli di Remigio; la neve.
- La mappa intera ridisegnata: `pokemon-piceno/tasks/mappa_intera.png` (23 zone).

**Confini sistemati il 12/12 (Jacopo: «un po' di problemi ai confini tra il centro e i due nuovi quartieri, tipo alberi tagliati»):** Porta Romana ora è alta come la Piazzarola (la siepe di fondo faceva uno scalino); le siepi di sopra e di sotto continuano da un quartiere all'altro senza tacca; chiusi l'angolo in alto a destra della Piazzarola e quello in basso a sinistra del Centro Storico, dove un albero di cornice restava senza tronco o senza punta. **Il fiume di Borgo Solestà ora continua nella Piazzarola** (Jacopo: «sistema il difetto del fiume e della siepe»): scende lungo il lato est, con un ponte di pietra sulla via alta; a est resta una striscia di prato con la Super Pozione. **Miei:** il tracciato, il ponte, due alberi tolti, due macchie d'erba più strette, la via bassa che si ferma prima del fiume.

**Corretto il 12/12 dopo che Jacopo ci è passato giocando:** la transenna dello Squarcia stava una riga sopra il varco e dal prato di fianco si aggirava (a inizio gioco si arrivava fra i selvatici al 23). Ora le soglie sono dentro il varco; `prova_comitato.py` prova anche dai due lati. Nella partita vera di Jacopo (`pokemon-piceno.sav`) lo Squarcia è già stato visitato: niente da sistemare, la transenna vale da adesso.

**Fatto il 12/12 su richiesta di Jacopo** (le sue parole e le decisioni stanno in `Trama/bibbia.md` §1 ter):
- [x] **Sfida dei sestieri**, lanciata da Gigi Morganti dopo la terza medaglia: sei cavalieri in giro per Ascoli,
  ognuno col Quintanaro del suo sestiere (sei forme: stessa figura, altri colori, secondo tipo diverso).
- [x] **Due zone nuove: Piazzarola e Porta Romana**, a ovest del Centro Storico, con erba alta, strumenti, una casa
  aperta ciascuna.
- [x] **De Vitis alla Piazzarola**, sulla via bassa: secondo incontro, squadra cresciuta.
- [x] **Quarta palestra**: i boscaioli nel Teatro Ventidio Basso (quattro, più Tintorini sul palco che scappa); alla
  Baracchetta delle Galline il «test» (la baracchetta viene giù), la lotta con Tintorini, il discorso di Renato;
  Ossini a Sant'Emidio alle Grotte dà la quarta medaglia e manda da Remigio a San Giacomo.
- [x] **Il viaggio in treno si vede** fra San Benedetto e Ascoli, nei due versi (il Jazz di fianco che corre nella valle).

**Da rivedere con Jacopo: tutto questo è mio, lui ha dato solo l'ossatura.**
- *Sestieri:* i nomi dei cavalieri (Polidoro, Corrado, Ottavio, Tullio, Vanni, Fabrizio), le squadre (liv. 28-30),
  le battute, quale zona è di quale sestiere, il premio (Metalcoperta), le frasi di Morganti in ascolano (da far
  rileggere a un parlante). **Il Quintanaro di base ora è Acciaio/Folletto** (forma Sant'Emidio): vale anche per
  quello di Russell e del gladiatore Massimo, che prima era Acciaio puro.
- *Piazzarola e Porta Romana:* le piante, le tabelle dell'erba (liv. 26-30), i personaggi, il vigile che dice che la
  Salaria verso la montagna è chiusa da una frana.
- *De Vitis:* squadra (Bracignale, Sciarpone, Ciclabile, 29-30) e battute: «Strappo della Piazzarola, 12 per cento /
  SIGNORI! / IL CICLISMO», battuto «Z4 Z5....», dopo «Stasera Liegi-Bastogne-Liegi. / IL GRANDISSIMO CICLISMO».
- *Boscaioli:* quanti sono, i nomi (Tarcisio, Nazzareno, Quinto, Settimio), le squadre Erba e Acciaio (31-33), le
  battute; il teatro pieno di cataste di tronchi; la squadra di Tintorini (33-35, asso Segaccio).
- *Renato:* **il discorso su Barbara d'Urso l'ho inventato io, come chiesto.** Gli ho dato un movente: odia il
  rumore (lei ne è il simbolo, «pure le foglie fanno rumore», per questo via gli alberi). Se non torna con l'idea
  di Jacopo si cambia solo il testo, in `tools/piceno/mappe/borgo_chiaro.inc`.
- *Ossini:* tipo Normale (era la proposta della bibbia), squadra (Sorcione, Caita, Bovfint, Banconio, 33-36), le
  battute da presentatore, il nome «MEDAGLIA RIBALTA»; non dà ancora una MT. Davanti alle Grotte, finché la scena
  della baracchetta non è finita, sta un sacrestano (mio).
- *Treno:* i disegni della scena (Jazz bianco e blu, colline, binario) sono miei; dura circa sei secondi.

**Grafica provvisoria (figure e sprite di Hoenn, in attesa dei fogli di Jacopo):** i sei cavalieri (Domadraghi),
i boscaioli e Tintorini (Montanaro), Renato (Gentiluomo), Ossini (Giornalista), il sacrestano (il nostro anziano).
Porta Gemina, Fortezza Pia e chiesa dell'Annunziata riusano disegni di altre zone. Fogli che servirebbero: un
cavaliere della Quintana (magari sei colori), un boscaiolo, Tintorini, Renato, Ossini.

**Aperto:** il posto di Offida nell'ordine delle palestre; la quinta (Remigio, San Giacomo) e la strada per
arrivarci; i fogli per la grafica provvisoria; il dialetto di Morganti da far rileggere.

**Salvataggi di prova, rifatti il 12/12 su questa ROM:** `prova-sestieri.gba` (nuovo: Oliver sul piazzale dello
Squarcia davanti a Morganti, tre medaglie, squadra al 29-31; da qui si giocano sestieri, De Vitis, teatro,
baracchetta, Grotte), `prova-squarcia.gba` (inizio del terzo capitolo), `prova-lega.gba`. **Attenzione: rifacendoli
ho sovrascritto `prova-squarcia.sav` e `prova-lega.sav` senza copiarli prima** (le altre volte finivano in
`_scarico/salvataggi_prima*`): se Jacopo ci aveva giocato dopo il 6/12 sera, quei progressi sono persi; l'ultima
copia è `_scarico/salvataggi_prima_3` (6/12, 21:46). `pokemon-piceno.sav`, la partita vera, non è stata toccata.

# ▶ Il punto di prima (6/12/2026)

ROM: `pokemon-piceno.gba` del commit `7a70f76dbf` di `pokemon-piceno` (compilazione 47698239432): **tredici prove su
tredici**, `controlli.py` e `raggiungibili.py` puliti. `prova-lega.gba` rifatta su questa ROM; **`prova-squarcia.gba` è rimasta a `ca060639e4`** (il file era aperto,
Jacopo ci stava giocando: da rifare con `partita_squarcia.py` quando la chiude)
il 6/12 sera (i salvataggi di prima in `_scarico/salvataggi_prima*`). **Agli amici il 29/11 è andata
`ed8b3b5a29`** (cartella e zip «Pokemon Piceno - demo 29-11» sul Desktop).

**6/12 sera, Jacopo dopo aver giocato il terzo capitolo:** «niente di importante da segnalare», ma lo vuole più
pieno; **al seguito (passo F) per ora non si pensa: «rendiamo più solido quello che c'è già»**.
- [x] Strada dello Squarcia: erba alta a macchie (Tamburino, Soldatino, Cignalo, Zanzarax, Sbandiera, liv. 21-24),
  tre allenatori (Sestilia, Emidio, Bruce, liv. 23-25), due strumenti. **Miei:** specie, pesi, livelli, nomi, battute.
- [x] Festa abitata: soccorso che cura, bancarella che vende, cinque persone dei sestieri. **Miei:** tutto.
- [x] Russell è tornato perché i suoi antenati erano di Ascoli (**di Jacopo**): lo dicono Morganti alla stazione, un
  anziano alla festa e Russell prima della lotta. Le frasi sono mie.
- [x] Gigi Morganti sulla mappa dal foglio di Jacopo (32 punti di larghezza: in 16 veniva minuscolo).
- [ ] Idee mie non ancora scelte: Forte Malatesta apribile con Morganti dentro; un secondo incontro col comitato ad Ascoli.
- [x] Montati il 6/12 sera: Ascolana, Sbandiera, Ciucione, Mixaro, Sorcione, i gladiatori in lotta e sulla mappa.
  Restano rimandati da Jacopo: Chioccidoro, Capultra, Morganti in lotta.

## ▶ TASK LIST A BREVE E MEDIO TERMINE (proposta mia del 6/12 sera, da far confermare a Jacopo)

**Superata da quella del 18/12, in cima.**

**Breve termine: rendere solido quello che c'è (Jacopo: «al seguito per ora non ci pensiamo»)**
1. [ ] Jacopo rigioca il terzo capitolo su `prova-squarcia.gba` (ROM `ca060639e4`): difficoltà, battute, nomi.
2. [ ] Sistemare livelli e squadre del capitolo secondo quello che dice (le prove non misurano la difficoltà).
3. [x] Sprite mancanti montati (Ascolana, Sbandiera, Ciucione, Mixaro, Sorcione, gladiatori);
   Chioccidoro, Capultra e Morganti in lotta rimandati da lui.
4. [ ] Confronto prima/dopo dei 39 sprite vecchi e delle figure in lotta vecchie col metodo a media; Jacopo sceglie.
5. [ ] Dialetto: le battute in ascolano (Morganti, Emidio, l'anziano del Forte) rilette da un parlante.
6. [ ] Testi che mancano: descrizioni delle mosse nostre e delle 62 abilità.
7. [ ] MT di Russell Crowe e nome della terza medaglia («MEDAGLIA GLADIO» è mio).

**Medio termine**
8. [ ] Seconda demo per gli amici: dall'inizio alla terza medaglia (quella del 29/11 si fermava prima).
9. [ ] Terzo capitolo, altre idee: Forte Malatesta apribile con Morganti, secondo incontro col comitato ad Ascoli.
10. [ ] Passo F: cosa succede dopo Russell (Morganti torna capopalestra? Ossini al Ventidio Basso quarta?) e la
    zona nuova di Ascoli che serve; l'accenno a Renato.
11. [ ] Collegare la Lega a Borgo Chiaro (oggi staccata; con otto medaglie).
12. [ ] Aggiornare `Trama/bibbia.md`, indietro rispetto al gioco.

## ▶ PROSSIMI LAVORI (lista concordata con Jacopo il 6/12)

**Fatto il 5-6/12**
- [x] Figure in lotta dei cinque della Lega rifatte dal ritaglio (Jacopo: «meglio direi!»).
- [x] Iban e Teo in lotta rifatti; volto di Teo ridisegnato a mano, occhi «un filo più piccoli» (Jacopo: «vanno bene!»).
- [x] **Baracchetta delle Galline** a Borgo Chiaro, in alto a sinistra, chiusa (Jacopo: «è una casetta di galline»).
  **Mio il disegno** (baracca di legno, tetto rosso, rete da pollaio, una gallina davanti): da far vedere a Jacopo.

**1. Grafica (Jacopo: «tutto ok»)**
- [ ] Confronto prima/dopo, col metodo nuovo, delle altre figure in lotta dai fogli (Hills, Riccio, Bro, DJ, le otto
  classi, Oliver): un'immagine sola, Jacopo sceglie quali rifare.
- [ ] La turista donna (usa una figura di Hoenn): prompt per un foglio di Jacopo.
- [ ] Gli sprite dei cinque sulla mappa, se a Jacopo rigiocando sembrano stretti.

**2. La Lega (Jacopo: «per adesso va bene»): resta staccata.** Come la collegherei (proposta mia, non decisa): il
cancello dello stadio di Borgo Chiaro porta sotto i Distinti e il piazzale a parte sparisce; lo steward davanti al
cancello fa passare con otto medaglie; il barista che cura va sul piazzale di Borgo Chiaro.

**3. La trama dopo la seconda medaglia (Jacopo, 6/12; scritta in `Trama/bibbia.md` §1 bis)**
Treno San Benedetto-Ascoli sabotato dal comitato «Quanto Ci Costa» (in combutta con Renato, si scopre dopo); Oliver li
batte, il treno riparte; ad Ascoli edizione straordinaria della Quintana per Russell Crowe, corrotto, che la fa come
una giostra di gladiatori; lo rivela Gigi Morganti, amico di Bobby; Russell Crowe terzo capopalestra allo Squarcia,
tipo Acciaio. Di sicuro più avanti: Ossini al Ventidio Basso, Remigio a San Giacomo, Santa Polisia a Polesio.
Risposte di Jacopo (6/12): a piedi si torna lo stesso; la stazione a mare è a San Benedetto; il capopalestra di
prima era Gigi Morganti, spodestato da Russell Crowe (Morganti non si affronta mai); Ossini forse quarta; per tenere
tutto insieme si aprono zone nuove ad Ascoli. I cavalieri dei sestieri: «bella idea, ma terrei gli allenatori».

- [x] **La zona del Campo Squarcia** (6/12, Jacopo: «molto meglio!» dopo il secondo giro): a sud di Porta Maggiore, a
  piedi. Campo (21×14 celle: tribune, stendardi, palco, pista a otto, Moro) e Forte Malatesta (12×11, dalle foto di
  Wikimedia Commons), chiusi tutti e due. **Miei:** disposizione, strade, i tre personaggi e le loro battute, il
  portone del Forte, i colori degli stendardi.

**I passi dell'arco dello Squarcia, nell'ordine (proposta mia del 6/12, da confermare con Jacopo)**
- [x] **A, B, C fatti il 6/12 (Jacopo: «il comitato sono 5, l'aspetto inventalo tu, gente da comitato con tendenze a
  destra, colori rossoblù come gli ultras della Samb»).** La stazione di San Benedetto c'era già, col Jazz fermo.
  Dopo la seconda medaglia, uscendo dal Jonathan si sentono i cori e i cinque compaiono davanti alla stazione:
  Loredana, Fausto, Ivana, Elvio e il presidente Capriotti, che si fa sfidare solo dopo gli altri quattro. Battuto
  lui spariscono, il capostazione fa salire sul Jazz (si arriva dentro la stazione di Porta Maggiore) e il
  bigliettaio di Ascoli vende il ritorno. Fino ad allora la strada dello Squarcia a Porta Maggiore è transennata.
  **Miei, da far vedere a Jacopo:** nomi, squadre (livelli 22-25, glieli avevo proposti senza risposta), battute,
  l'aspetto nei prompt. **Provvisorio:** in lotta e sulla mappa hanno figure di Hoenn (classe COMITATO).
- [ ] **Fogli di Jacopo** (cartella «Prompt Squarcia» sul Desktop): il comitato in lotta (un foglio da cinque),
  Russell Crowe, Gigi Morganti (foto in Downloads: `Luigi-morganti--e1741199712666.jpg`). Gli sprite sulla mappa
  di comitato e Morganti ho proposto di farli io da quelli di Smeraldo: aspetto risposta.
- [ ] **Sprite dei Pokémon** (Jacopo, 6/12: «in parallelo sistemare gli sprite di altri Pokémon»): cartella «Prompt
  sprite Pokemon» sul Desktop con l'artwork di 25 specie in ordine di priorità (Quintanaro, Moro, Carpentrap, poi le
  squadre della Lega). 39 specie su ~150 hanno già il foglio. I PNG arrivano in Downloads col nome della specie.
- [x] **Sprite dai fogli del 6/12 montati:** il comitato sulla mappa (Loredana, Fausto, Ivana, Elvio, Capriotti),
  Russell Crowe (figura e sprite), e i Pokémon Moro, Anisetta, Cerqua, Superiore, Umito. Tutti rimpiccioliti a media.
  Secondo giro del 6/12: Felignoto, Travertorre, Pontecurvo, Accumoli, Arquata, Lupa, Amatrice, Picchio, Sandrago,
  Spettornado, Salvatorre, Bracignale, Gionata, Sibillupo (la squadra di prova della Lega ora è tutta dai fogli).
  Terzo giro del 6/12 (`7f2f9e44e5`): Carpentrap, Quintanaro, Bovfint, Gradinata, Canala, Dehor e **il comitato in
  lotta** (visti a schermo). Jacopo: «ignora Gigi Morganti in lotta, Chioccidoro e Capultra per ora».
  Mancano: lo sprite di Gigi Morganti sulla mappa; Ascolana (l'artwork non era finito in cartella, rimesso come
  «19»); Chioccidoro e Capultra (rimandati da Jacopo); e (aggiunti in cartella il 6/12, Jacopo: «se vuoi
  aggiungere altre specie mettimele pure») Sbandiera e le evoluzioni ottenibili senza foglio (Ciucione, Coperto,
  Mixaro, Sciarpone, Sorcione). I selvatici delle nostre zone hanno già tutti il foglio.
- [x] **Arena rifinita (6/12 sera, Jacopo: «fai 1»), `cfd354564c`:** pubblico sparso, siepi col bordo, Moro alto due
  celle, balaustra a nord con gli stendardi dei sei sestieri e il palco. Vista a schermo. Più Coperto e Sciarpone
  dai fogli. Disegni miei.
- [x] **Salvataggio per giocare il terzo capitolo senza trucchi (Jacopo, 6/12: «dai preparamelo!»):**
  `pokemon-piceno/prova-squarcia.gba` + `.sav`, da `python tools/piceno/partita_squarcia.py` (da rilanciare a ogni
  ROM nuova). Oliver è dentro il Jonathan davanti all'uscita, con due medaglie; uscendo si sentono i cori. Squadra
  **mia**: Turibasil 24, Scoglierax 23, Zanzarax 22, Totera 22, Cignalo 22, Maranzino 22. Lo zaino è quello di
  inizio partita (niente Pozioni in più). **In attesa di quello che dice Jacopo giocandolo**: fino ad allora
  niente altra trama.
- [ ] **POSSIBILITÀ SEGNATA (Jacopo, 6/12: «per ora ok così, ma segnamoci questa possibilità»): rifare col metodo a
  media gli sprite delle 39 specie montate prima del 6/12** (e le altre figure in lotta dai fogli: Hills, Riccio,
  Bro, DJ, le otto classi, Oliver). I fogli ci sono già in `tools/piceno/fogli/sorgenti/`: non serve rigenerarli.
  Prima un confronto prima/dopo in un'immagine sola, poi sceglie Jacopo.
- [x] **D. L'arrivo ad Ascoli (6/12, Jacopo: «vai col passo D», «Morganti parla in ascolano»).** Fuori dalla
  stazione di Porta Maggiore Morganti viene incontro e racconta; poi sul piazzale dello Squarcia c'è la gente della
  festa con lui e il custode cambia battuta. **Provato:** funziona. **Miei:** le battute (l'ascolano di Morganti da
  far rileggere), le tre persone della festa. **Provvisorio:** lo sprite di Morganti (un vecchio di Hoenn).
- [x] **E. La palestra dentro il campo (6/12, Jacopo: «si fa un percorso a 8 e poi appare Russell»).** Scritta:
  arena vista da dentro (`SquarciaArena`), due siepi che fanno l'otto, il Moro all'incrocio, quattro gladiatori,
  toccati i due capi dell'otto e tornati al Moro appare Russell Crowe (Quintanaro 27, Moro 27, Carpentrap 28) e dà
  la terza medaglia. **Provato il 6/12 (`4d5cd0a45d`): funziona**, dal cancello alla medaglia (le lotte vinte
  truccate: la difficoltà vera non è provata). **Miei:** «MEDAGLIA GLADIO», i nomi e le squadre dei gladiatori (25-26), tutte
  le battute, l'accenno a Renato («un signore distinto, in villeggiatura») dopo la sconfitta, il disegno
  essenziale dell'arena. **Provvisorio:** i gladiatori hanno figura e sprite del Cintura Nera di Hoenn; niente MT.
- [ ] **F. Dopo.** Morganti torna capopalestra? Ossini apre il Ventidio Basso (forse la quarta)?
- I numeri d'allenatore in prestito: finite le 52 reclute di Hoenn, ora si prendono i capi dei due team (5 liberi).

**4. Testi**
- [ ] Descrizioni delle mosse tagliate, le 62 abilità «ancora senza effetto», il dialetto (serve un ascolano).

**5. I pareri degli amici sulla demo:** quando arrivano passano davanti a tutto.

## ▶ LA LEGA ALLO STADIO: I CINQUE HANNO FACCIA, TITOLO E BATTUTE; IN ATTESA CHE JACOPO LA RIGIOCHI

ROM della Lega: quella in cima. `prova-lega.gba` e `.sav` rifatti sul commit `b1f1fa2f4f`.

Decisioni e proposte in `Trama/moodboard_lega_stadio.html` e `Trama/bibbia.md` (**la pianta della moodboard, coi
settori attorno al campo, è superata**: il percorso è dentro lo stadio).

**Per giocarla:** aprire `pokemon-piceno/prova-lega.gba` con mGBA (salvataggio `prova-lega.sav` accanto). Oliver è
sul piazzale dello stadio con sei Pokémon al 52. Si rifà con `python tools/piceno/partita_lega.py` a ogni ROM nuova.

**Com'è fatta (29-30/11).** Sette mappe non collegate al resto: `Stadio` (piazzale, cancello, barista che cura),
quattro sottotribuna in fila (`Stadio_Distinti`, `Stadio_TribunaEst`, `Stadio_CurvaSud`, `Stadio_TribunaOvest`: in
ognuna uno steward chiude la porta di fondo finché il capo della stanza non è battuto; si può tornare indietro),
`StadioCampo` (dal tunnel, gradinate vuote) e `StadioAnni70` (dal dischetto: gente sugli spalti, Rozzi a
centrocampo, che apre col Picchio e battuto lo dà al livello 55).

**Jacopo, 30/11 («molto bene, bello»; poi «fai 1 e 4», cioè campo e anni 70, e battute, figure, musica dei cinque).**
- [x] **Titoli (Jacopo):** Fioravanti SINDACO con la fascia tricolore, Celani SINDACO senza fascia, Castelli
  SENATORE, Curti DEPUTATO, Rozzi PRESIDENTE. In lotta: «DEPUTATO CURTI ti sfida!».
- [x] **Celani in bicicletta e Curti in monopattino (Jacopo)**, sulla mappa e in lotta.
- [x] **Figure in lotta e sprite sulla mappa dei cinque**, dalle cinque foto che Jacopo ha scaricato (in Downloads:
  `Rozzicalz_rossi.jpg`, `Sindaco-Marco-Fioravanti.jpg`, `castelli.jpg`, `curti.jpeg`, `P1040868.jpeg` che ho preso
  per Celani). **Mio:** non sono ritratti ma figure di Smeraldo ricolorate, dalle foto ho preso capelli e vestiti.
  Rozzi è il professor Oak con l'impermeabile chiaro e i calzini rossi; Fioravanti è Steven con la fascia; Castelli
  è Giovanni rasato con occhiali e cravatta; Celani è il triatleta in bici coi capelli grigi al posto del casco;
  Curti è Norman in camicia nera col monopattino disegnato da me.
- [x] **Battute dei cinque: mie**, da far leggere a Jacopo (il carattere dei quattro doveva scriverlo lui). Giocano
  sul mezzo, sul titolo e sul tipo: Curti «una sconfitta onorevole», Celani «ho fatto il sindaco pedalando»,
  Castelli «quello che cade lo rimetto in piedi», Fioravanti «un'oliva che sfida il sindaco? Qui le olive le
  friggiamo!». Rozzi in dialetto: «li cazzette rusce porta bbuone» è una forma derivata, da far leggere a un parlante.
- [x] **Campo:** due porte, quattro panchine ai piedi della gradinata ovest, tabellone in cima a quella nord
  (oggi luminoso e spento, negli anni 70 dipinto a mano: bianconeri 2, ospiti 0).
- [x] **Anni 70:** colori da pellicola (campo e spalti meno saturi, virati all'ocra; Oliver e Rozzi restano coi
  loro colori, così i calzini rossi sono l'unico rosso acceso). All'arrivo parte l'applauso e «Tutto lo stadio
  grida: PRE-SI-DEN-TE!». Si arriva una cella sotto il dischetto; tornare sul dischetto riporta a oggi.
- [x] **Musica:** restano brani di Hoenn scelti da me (stanze: Via Vittoria; campo: Iridopoli; anni 70: Sala
  d'Onore; in lotta i quattro hanno il brano dei Superquattro e Rozzi quello del Campione). Musica nostra non c'è.
- Viste a schermo: le cinque sfide coi titoli e le figure, i quattro nelle loro stanze, Rozzi sul campo degli anni
  70, il campo di oggi. Porte e tabellone visti solo nel disegno della mappa (dal dischetto non entrano nello
  schermo). **Non viste:** le lotte con le squadre vere (le conduce la prova, truccate).

**Jacopo, 1/12.**
- [x] **«Lo stadio va cambiato come inclinazione, le curve sono a nord e a sud»; «solo nella Lega e a Borgo
  Chiaro, ma lascia tutto staccato».** Lo stadio visto da fuori (piazzale della Lega e Borgo Chiaro) ora è 11×11
  celle col campo in verticale; dentro, il campo era già in verticale. Lo stadio resta non collegato al gioco.
  Il cancello sta sul lato sud ma la prima stanza resta «Distinti»: **Jacopo, 1/12: «l'ingresso è ai distinti»**.
- [x] **«Fai cura tra i settori».** Battuto ognuno dei quattro la squadra viene curata da sola. **Mio:** chi cura
  e la battuta («Il massaggiatore passa la spugna: la squadra è di nuovo in forze!»). Il barista sul piazzale resta.
- [x] **«Mi fai i prompt»** per i ritratti dei cinque: in `tasks/prompt_grafica.md`, punti 8 (figure in lotta) e
  9 (sprite sulla mappa).
- [x] **2/12: i dieci fogli sono arrivati («sono stupendi») e sono montati**: figure in lotta e sprite sulla
  mappa dei cinque, al posto delle figure di Smeraldo ricolorate (quanto scritto sopra sulle basi è superato).
  Sorgenti in `tools/piceno/fogli/sorgenti/` (`<nome>.png`, `<nome>_mappa.png`). Visti a schermo in lotta e nelle stanze.
- [x] **5/12, Jacopo: «non mi piace come risultano in lotta, sembrano disegnati male», soprattutto Curti e
  Celani.** Era il mio ritaglio (colore più frequente: linee sottili spezzate, facce sparite, tinte cambiate).
  Ora i cinque si rimpiccioliscono a media. **Da far rivedere a Jacopo nel gioco**; se non basta, fogli nuovi
  con figure più «grosse». Gli sprite sulla mappa non li ho toccati.
- **Dopo Rozzi «per ora va bene così»; la musica di Smeraldo resta («la adoro»).** Chiuse.

**Squadre (Jacopo, 29/11: «sì alla proposta della moodboard e ai livelli»)**
- Curti Segaccio 46, Anisetta 46, Cerqua 47, Superiore 47, Umito 48; Celani Bree 48, Banconio 48, Bovfint 49,
  Chioccidoro 49, Felignoto 50; Castelli Travertorre 50, Pontecurvo 50, Accumoli 51, Arquata 51, Gradinata 52;
  Fioravanti Lu Pà 52, Carpentrap 52, Amatrice 53, Canala 53, Ascolana 54; Rozzi Picchio 55, Sandrago 56,
  Spettornado 56, Salvatorre 57, Dehor 57, Capultrà 58. **Come i livelli si dividono dentro ogni squadra è mio.**
- Squadra di prova di Oliver (mia; a Jacopo «per la prova vanno bene»): Vescovasil, Scoglierax, Maranzino,
  Bracignale, Sibillupo, Gionata, tutti al 52, con le ultime quattro mosse di livello.

**Ancora provvisorio e mio, da guardare**
- Steward = il vigile; barista e tifoso del piazzale con battute mie in dialetto; disegni e disposizione delle
  quattro stanze.
- Il barista sul piazzale che cura e fissa la ripartenza.
- Dopo Rozzi non succede altro (niente albo d'oro né titoli): a Jacopo per ora va bene così.

**Da qui**
1. Quello che dice Jacopo rigiocandola (facce, battute, campo, difficoltà).
2. Collegare lo stadio al gioco (a Borgo Chiaro c'è l'edificio, chiuso): Jacopo ha detto di lasciarlo staccato
   per ora; manca la condizione d'ingresso. Domanda 7 della moodboard. I pareri degli amici sulla demo, quando arrivano, hanno la precedenza.

## ▶ GIRO DEL 29/11 (chiesto da Jacopo: «un altro giro, il più approfondito possibile, poi un bel rilascio»)

**Fatto e compilato (commit da `9e544995e0` all'ultimo del 29/11)**
- [x] **Mimmo** (Jacopo: in costume, molto abbronzato, capelli neri fino al collo, sulla sessantina, petto peloso,
  non molto alto, molto muscoloso). Sulla mappa: tozzo come gli altri di Smeraldo, due punti più basso (base il
  nuotatore a terra di RossoFuoco, testa ridisegnata in `personaggi.py`). In lotta: il marinaio di Smeraldo che
  mostra il bicipite, a torso nudo (`figure.py`, ora con `zone` e `ritocchi`). **Disegni miei: da guardare.**
  L'età non si legge, a quella misura.
- [x] **Iban e Teo sulla mappa** rifatti su sprite di Smeraldo (Iban pelato, occhiali da sole, barba, costume
  bianco; Teo capelli castani e polo rosa). Senza microfono e telefono. In lotta restano quelli del foglio.
- [x] **Riccio** era già rifatto dal 28/11 sera (`41b9b56966`): se Jacopo lo ha visto dopo e non va ancora, dirlo.
- [x] **Bagnini a terra**: erano la testa nell'acqua di Smeraldo, ora stanno in piedi (personaggio nostro
  `Bagnino`). **Incidente:** il primo tentativo usava `OBJ_EVENT_GFX_SWIMMER_M_LAND`, che in Smeraldo è una voce
  vuota (sta dentro `#if IS_FRLG`): compila, e la spiaggia va in crash. Preso da `prova_regali.py` e
  `prova_iban_teo.py`. Gli sprite di RossoFuoco si usano solo passando da `personaggi.py`.
- [x] **Inglese** (lettura a tappeto di tutte le stringhe raggiungibili, `traduzione/giro_2911.txt`): in italiano
  il messaggio dopo la sconfitta («corre al bar più vicino…»), l'uso di una MT dallo zaino, la fine del
  Repellente, la Targhetta e le descrizioni delle 15 cocchie. **Parole mie, non viste a schermo.**
- [x] **Dialoghi** (riletti tutti: 79 mappe, 834 righe): «è pericoloso», «sai!», «torna con due!», Ossidio →
  Ossini, e il Bro che parlava di una MT «non ancora arrivata» (Riccio la dà): ora «Riccio a chi lo batte dà la
  medaglia e pure una MT. A noi della security, manco un caffè!» (**mia**).
- Viste in gioco: Mimmo sulla mappa e in lotta, Iban, Teo e i tre bagnini sulla spiaggia.

**Risposte di Jacopo (29/11), fatte nel commit `ed8b3b5a29`:** 1 «è vinte isse!»; 2 e 4 vanno bene così; 3 «è chiude
duope la rissa»; livelli: Spinetoli e Centobuchi due in meno (13-15), Hills due in più (11-12-13), Riccio due in più
(20-20-22). Scelte mie: quanto (due livelli), e non toccare Porto d'Ascoli né gli allenatori delle palestre.
Restano aperti i punti 5 e 6 e Bobby «che diede il primo Basilino» a Campo Parignano e Porta Cartara.

**Erano da decidere prima di mandarla**
1. Spinetoli, allenatore sconfitto: «Nen ce se pò crede, è vinte isse/essa!» ha la barra a vista. Come si dice?
2. Nando al Jonathan parla italiano, a Porta Maggiore e Maltignano ascolano.
3. Porta Maggiore: «Lu bar de Bobby è chiuse dapuó la rissa» ma il bar è aperto. Campo Parignano e Porta
   Cartara: «qui Bobby diede il primo Basilino / Tuffito» (lo starter lo dà a Porta Maggiore).
4. Costa: «Sulla spiaggia libera se se sfida tutti» e «Ehi tu, ddó passa 'ccima a la sabbia»: refusi o dialetto?
5. BIRDWATCHER come classe (un allenatore): resta?
6. Maiuscole: «Pokémon» 20 volte e «POKéMON» 23; BOBBY/Bobby, HILLS/Hills.

**Livelli (tabella fatta il 29/11, niente toccato)**
- Hills (9-10-11) è più debole degli allenatori di Maltignano appena prima (10-11).
- Dopo la prima medaglia salto di cinque livelli: Castel di Lama selvatici 9-12, Spinetoli allenatori 15-17.
- Riccio (18-18-20) è più debole di Mimmo (20-20-21) e di Nando subito prima (17-17-19).
- Ripatransone, dove si arriva tardi in corriera, ha selvatici 5-7 e un allenatore a 7-8.

**Resta in inglese, noto:** SEEN e OWN e il menu di ricerca del Pokédex, «PKMN DATA» nel deposito, pesca e mosse
da campo (non raggiungibili), la schermata d'errore se l'emulatore ha il salvataggio sbagliato (Flash 128K).
**Altro dal giro:** 12 case con la stessa battuta («Oh, un allenatore!…»), 10 e 8 con le altre due, 9 bar
identici, 5 chalet; le 62 abilità «ancora senza effetto» si leggono nella scheda; l'ospedale di Monticelli cura.
**Demo nel browser:** `Wikascolemon/gioco/` è indietro di 33 file rispetto alla sorgente e `dex.test.mjs` non
passa (species.js da rigenerare): c'era già, non toccato. Nella sorgente ho corretto solo «sai!» e Ossini.

## ▶ PROSSIMI PASSI (riscritti il 28/11 sera dopo i giri di prova miei, chiesti da Jacopo)

**Lo stato, detto chiaro.** La demo va dal treno alla seconda medaglia e si chiude con un saluto. Oggi sono
entrati: il vagone rifatto, la ferrovia fino a Porto d'Ascoli, i confini aperti fra i quartieri, il porto a San
Benedetto, la cartina dipinta, Mimmo col minigioco e l'Integratore, Hills col dialogo dal vocale, il Teatro
chiuso che manda a Castel di Lama, il blocco all'uscita di Ascoli, le descrizioni corte delle mosse. Jacopo l'ha
giocata tutta. I punti deboli rimasti: (1) **l'inglese che resta** in tre schermate che un amico apre di
sicuro (deposito, Pokédex, scheda allenatore); (2) **gli sprite sulla mappa** fatti dai fogli, che vengono
alti e sottili; (3) sotto la superficie le lotte sono ancora povere (62 abilità e una sessantina di mosse senza
effetto); (4) molte frasi e scelte di oggi sono mie e nessun ascolano ha riletto il dialetto.

**Cosa ho provato io il 28/11 sera (giri con l'emulatore) e cosa no**
- `controlli.py` (nuovo, a tavolino): 79 mappe, 373 testi, 127 porte, 205 personaggi: nessuna riga fuori dal
  riquadro, nessuna porta che porta nel vuoto, nessun personaggio sovrapposto.
- `raggiungibili.py` (nuovo): in tutte le zone ogni personaggio e cartello si raggiunge a piedi.
- `prova_palestre.py` (nuova): **l'Integratore funziona in lotta** (sotto un terzo dei PS si consuma, li porta
  da 8 a 16 su 20 e toglie il veleno); Hills e Riccio si raggiungono, si battono e danno le medaglie; le
  battute nuove di Hills viste a schermo, stanno nel riquadro.
- Giro dei menu con le schermate (`emulatore/foto/giro_menu.png`): squadra, scheda del Pokémon, zaino,
  salvataggio, opzioni e scheda allenatore (i testi) sono in italiano.
- **Trovato in inglese:** il **deposito** del bar per intero (MOVE / DEPOSIT / WITHDRAW POKéMON, MOVE ITEMS,
  SEE YA!, «Organize the POKéMON in BOXES and in your party.», PKMN DATA, PARTY POKéMON, CLOSE BOX); nel
  **Pokédex** SEEN, OWN, MENU, SEARCH, le linguette AREA / CRY / SIZE / CANCEL e **altezza e peso in piedi e
  libbre** (1'00", 4.6 lbs.); nella **scheda allenatore** le scritte disegnate TRAINER CARD e BADGES.
- **Non guardati:** negozio (tabacchi), lotta in doppio, schermate di evoluzione e di mossa nuova, messaggi
  di cattura, tasche e deposito appena tradotti (compilati, mai visti a schermo), il titolo senza «SEL New Game».
  Il saluto di fine demo e il nuovo Riccio li ho visti a schermo (`emulatore/foto/palestre_riccio_dopo.png`). La ferrovia, il ponte, gli scogli e le punte degli alberi li ho visti solo
  nei disegni delle mappe.
- Prove: undici (`prova_uscita.py`, `prova_palestre.py` nuove), tutte passate sulla ROM finale. **`prova_abilita.py` cade una volta su tre**
  (dopo la lotta Oliver resta fermo): non so ancora se è la prova o il gioco. `prova_lotta.py` una su cinque.

**Breve termine: chiudere la demo (le prossime una o due sessioni)**
1. **L'inglese trovato**: tradurre il deposito (è testo, in `src/pokemon_storage_system.c`), mettere metri e
   chili nel Pokédex, ridisegnare le scritte del Pokédex e della scheda allenatore come si è fatto per le
   etichette (`etichette.py`). Poi guardare negozio, cattura, evoluzione, mossa nuova.
2. **Sprite sulla mappa** (Jacopo: «un po' da lavorare ancora sugli sprite, ma ci pensiamo»): Riccio è rifatto
   su uno sprite di Smeraldo; **i Bro Security restano come sono** (Jacopo); DJ Piceno, Iban e Teo hanno lo
   stesso difetto di Riccio e aspettano una decisione.
3. **Capire `prova_abilita.py`**: se dopo una lotta Oliver può restare fermo, è un difetto che un amico trova.
4. **Rileggere quello che ho scritto io oggi**: le 156 descrizioni delle mosse, le battute di Mimmo, della
   maschera e della soglia di Monticelli, i messaggi del deposito, il saluto di fine demo e gli altri testi in
   dialetto (serve un ascolano), il nome «Ossini».
5. **Le 62 abilità** con «ancora senza effetto» come descrizione.
6. **Personaggi**: nomi e battute a «Passante», «Residente», «Abitante»; i nomi ripetuti; De Vitis che ricorre
   (servono le battute di Jacopo).
7. **Interni** da riguardare uno per uno, come il treno: bar, stazione, chiese, le due palestre.
8. **Otto alberi con la punta tagliata** (sotto una panchina o un edificio: Monticelli in basso, le siepi del
   Jonathan, uno a Borgo Solestà): spostare l'albero o l'arredo.
9. **Per la consegna**: rigenerare guida e presentazione dopo gli ultimi cambi (ferrovia fino alla costa,
   uscita da Ascoli, scogli: quelle del pomeriggio non li hanno), un'icona sua per l'Integratore, il foglio di
   tre o quattro domande per gli amici, come si consegna (ROM, istruzioni per l'emulatore).

**Medio termine: dopo i pareri**
- Sistemare quello che dicono gli amici, prima di tutto.
- **La palestra di Ascoli**: il Teatro Ventidio Basso oggi è chiuso e manda a Castel di Lama. Aprirlo vuol
  dire: Ossini (nome e figura), l'interno, la squadra, e decidere se diventa la prima o la terza medaglia.
- **La ferrovia come mezzo**: i binari ora arrivano a Porto d'Ascoli ma finiscono con un respingente. Una
  stazione là, e il treno per tornare ad Ascoli (come la corriera per Ripatransone), è un'idea mia: da decidere.
- **Le lotte**: effetti alle 62 abilità e alle mosse nostre che fanno solo danno, a blocchi, partendo dai
  Pokémon della demo; a ogni effetto nuovo va aggiornata la descrizione (`DESCRIZIONI_NOSTRE`).
- **Le 15 evoluzioni rimaste**: i sei strumenti (Grattaevinci, Acquasanta, Botte, Granaglie, Ciottolo, Occhiali
  Finti) e chi li dà; le altre aspettano i luoghi.
- **Sprite a giri**: 39 Pokémon su 149 hanno lo sprite vero; i personaggi dai fogli (punto 2 del breve).
- **La cartina**: nelle colline si vede l'effetto a quadretti (232 tessere su 600) e nel Pokédex i colori sono
  approssimati. Serve un secondo giro dell'immagine o una tavolozza nostra anche per il Pokédex.
- **Altri minigiochi** come quello di Mimmo, se quello piace.
- **Verso monte**: Castel Trosino, Acquasanta Terme, la Montagna dei Fiori (roadmap della montagna): sono anche
  i luoghi di quattro evoluzioni.
- Giorno e notte (la tinta è spenta), versi dei Pokémon, la rilettura del dialetto da parte di un ascolano.

**Lungo termine: il gioco intero**
- Tutte le zone del Piceno e le otto palestre, con una trama dall'inizio alla fine.
- I 149 sprite, i versi dei Pokémon, le musiche (oggi sono quelle di Hoenn).
- Bilanciamento: livelli, squadre, dove si trova cosa, giocato da più persone.
- Togliere Hoenn dalla ROM (decisione aperta dal 23/11) e integrare il piano di Giulio col nostro.
- La pubblicazione.

## ▶ GIRO DEL 28/11 NOTTE (chiesto da Jacopo: «trovare tutto quello che si può correggere, idee, soprattutto la grafica»)

ROM `41b9b56966`. Niente è stato cambiato nel gioco: è solo l'elenco. **Visto:** le 15 zone all'aperto per
intero (vedute cucite dalle schermate vere, una per mappa), i 64 interni, filmato d'apertura e titolo, una
lotta con un allenatore, un selvatico con la cattura e il soprannome, il negozio, lo zaino. **Non visto:**
salita di livello con mossa nuova ed evoluzione (solo la foto vecchia), il deposito dopo la traduzione dei
messaggi, i dialoghi uno per uno, niente audio.

**Risposte di Jacopo (28/11 notte) e cosa è stato fatto: commit `01e130e20d` di `pokemon-piceno`**
«Va bene i punti da 1 a 6. 7 per me è ok così. 8 anche io riempirei di più il centro storico, però non c'era il
problema del numero di tessere? 9 anche io svilupperei interni personalizzati. 10 ci sta. Sul Ventidio Basso
non scrivere palestra, scrivi proprio Ventidio Basso, mantenendo la sfera poké. Tutto il resto lo guardiamo dopo.»
- [x] **1-6 fatti.** Soprannome («Tifotto: soprannome?»); PS, stati (AVV, PAR, SON, CNG, SCT, GEL, KO), SOLDI, e
  nella schermata del nome CANC / TASTO B / ALTRI / MAIUS / MINUS (`etichette.py`, alfabeti miei); Pokédex in
  metri e chili con la virgola e «POKéMON Mazzetto»; via il filmato di Smeraldo (dal «powered by» si va al
  titolo); il Tronto a Borgo Solestà arriva ai bordi e si unisce al fiume di Campo Parignano; pescherecci
  staccati dalla riva; via l'albero nel campo arato di Marino.
- [x] **7 resta com'è** (Sbadiglio di Tifotto al primo allenatore): deciso da Jacopo.
- [x] **Insegna «VENTIDIO BASSO»** con la sfera (lettere strette di un punto: a passo intero il set sforava).
- [x] **8, primo passo.** Sì, il problema delle tessere c'è: il set del Centro è a **509 su 512** e i blocchi a
  0x3F9 su 0x3FF, e il set primario comune è pieno (329 posti su 329). Quindi per ora solo pezzi che il set ha
  già: sette case senza interno (tre a schiera a nord del corso, una accanto al Teatro, tre a sud-ovest) e un
  giro di vie tutto attorno. Posti miei. **Per Meletti, San Francesco, portici e torri serve posto: la via che
  vedo è dividere il Centro in due mappe** (Piazza del Popolo a ovest, Piazza Arringo a est), ognuna col suo
  set da 512. **Jacopo (28/11 notte): «bella idea, teniamocela da parte, magari poi servirà».** Altro limite: a meno di 7 celle dai bordi collegati non possono stare edifici, e
  il Centro è collegato su quattro lati.
- [x] **9, primo passo.** Varianti specchiate (`_varianti` in `mappe/stanze.json`): le case passano da tre
  stanze a sei, i bar da una a tre (Porta Maggiore tiene la prima), gli chalet da una a due; assegnate a
  turno, così due case vicine non sono uguali. **La Cattedrale ha una stanza sua** (15×16, tre navate di
  banchi, due confessionali; Sacrestano e Fedele con battute mie). Pavimento di pietra chiara nelle chiese
  al posto degli scacchi rosa. **Non fatto:** personaggi e battute diversi casa per casa (le varianti hanno
  ancora lo stesso personaggio), ospedale e tabacchi tengono gli scacchi.
- [x] **10. Il Jonathan dentro.** Cercato in rete: è ristorante e bar che la sera diventa discoteca, sala più
  giardino estivo; foto dell'interno non ne ho trovate. Ora: pista scura a quadri di luce, parete scura,
  consolle del DJ con le casse e la palla a specchi dietro Riccio, e i tre sbarramenti sono transenne col
  cordone, divanetti e bancone; due tavoli da ristorante all'ingresso. I posti di Riccio e dei Bro non sono
  cambiati. **Disegni miei, visti solo in anteprima.**
- **ROM finale: commit `a0c421c0b3` (compilazione 46185217170), undici prove su undici**, `controlli.py` e
  `raggiungibili.py` puliti. Visti in gioco: il titolo senza filmato, SOLDI, PS in lotta e in squadra, SCT,
  il Pokédex («POKéMON Tamburo», 0,4 m, 6,0 kg), «Tamburino: soprannome?» coi tasti in italiano, il Jonathan,
  la Cattedrale, la confluenza a Borgo Solestà. **Non visti in gioco:** il Centro Storico nuovo e le varianti
  di case e bar (solo nei disegni), i pescherecci, gli stati diversi da SCT.
- Per strada: le case nuove del Centro vanno **in fondo** all'elenco degli edifici (in testa spostavano di una
  cella il Teatro e la maschera: se n'è accorta `prova_uscita.py`); il titolo del soprannome non può superare
  14 byte (il motore ne copia 15 senza chiusura); una compilazione è fallita da sola su `heal_locations.h`
  ed è passata rilanciandola.
- **Chiuso il punto 3 dei prossimi passi (`prova_abilita.py`): era la prova, non il gioco.** L'emulatore è
  deterministico: a seconda della ROM il Pokémon di Nando reggeva le venti Scocciatura di Capultra (non fa
  danno) e la lotta non finiva mai. Ora la prova usa Azione. Oliver non resta fermo dopo le lotte.
- Aperti, «lo guardiamo dopo»: 11, 12, 15 qui sotto.

**Secondo blocco (29/11; Jacopo: «facciamo 2 e 3, 13 e 14», poi «la stazione dei treni deve essere a San
Benedetto non a Porto d'Ascoli»): commit da `a6767ad1c3` a `e6fabf271f` di `pokemon-piceno`**
- [x] **Inglese (2).** Deposito tradotto per intero: 79 testi (`traduzione/deposito.txt`) e le scritte disegnate
  SQUADRA, ESCI, CHIUDI BOX. Pokédex: AREA / VERSO / TAGLIA, ESCI, CERCA, il menu di START (ALLA LISTA, INIZIO
  LISTA, FINE LISTA, AL POKEDEX, CHIUDI POKEDEX). Scheda allenatore: SCHEDA ALLENATORE, MEDAGLIE. **Restano
  in inglese:** SEEN e OWN nel Pokédex (sono sprite ruotati, non ci sono arrivato), il menu di ricerca del
  Pokédex (MODE, ORDER...), «PKMN DATA» nel deposito. Le parole le ho scelte io: da rileggere.
- [x] **Schermate mai viste (3).** Viste sulla ROM: salita di livello, «Basilino impara Sonnifero!»,
  evoluzione in Turibasil, premio in denaro, il Pokédex (elenco, voce, menu), il deposito (menu, box,
  «Vuoi continuare col BOX?»): tutto in italiano tranne quanto detto sopra.
- [x] **Case in tre tipi (14).** Pietra col tetto dritto; intonaco liscio col tetto a capanna e il comignolo;
  mattoni col tetto a padiglione e la tenda. Si alternano nell'ordine dell'elenco degli edifici (prima erano
  scelte dal posto, e in una via a passo regolare uscivano tutte uguali). Il Centro Storico tiene le vecchie.
- [x] **Tessere: il set primario ora serve prima chi non ci starebbe.** Il Centro Storico scende da 509 a
  **471 su 512** (`SOGLIA_PIENO` in `edifici.py`): ci sono una quarantina di tessere libere, ma i blocchi
  restano a 0x3F9 su 0x3FF, quindi per edifici nuovi nel Centro il limite adesso sono i blocchi.
- [x] **Prati vuoti (13).** San Benedetto a nord-ovest: una via asfaltata, due case, il lungomare che sale fino
  in cima, cinque palme in fila, due aiuole. Campo Parignano: la rupe continua ai lati di Sant'Emidio alle
  Grotte (a est si ferma a 7 celle dal bordo). Maltignano: un campo di grano a sud-est. Posti miei.
- [x] **Stazione a San Benedetto.** Da Porto d'Ascoli i binari salgono dritti a nord (via il tratto col
  respingente); a San Benedetto corrono lungo il bordo ovest, girano in cima e finiscono col respingente.
  Sotto c'è la stazione (lo stesso edificio di Ascoli), col Jazz fermo accanto e un Capostazione («Il Jazz
  per Ascoli oggi non parte: stanno a rifare i binari», battuta mia). **Per ora è chiusa, senza interno:**
  per farci partire il treno servono l'interno e lo script del bigliettaio, come per la corriera.
- `piante.html` rigenerato (`pokemon-piceno/tasks/piante/piante.html`).
- **ROM finale: commit `e6fabf271f` (compilazione 46189725035), undici prove su undici**, `controlli.py` e
  `raggiungibili.py` puliti. Viste in gioco, oltre al punto 3: la scheda allenatore, il Pokédex con CERCA, la
  stazione di San Benedetto col Jazz e il Capostazione, il quartierino, la rupe. Le vedute cucite stanno in
  `pokemon-piceno/tools/piceno/emulatore/foto/giro_notte/`.

**Difetti (si correggono senza decisioni)**
1. **Schermata del soprannome**: il titolo esce «TifottoSoprannome di ÈÀ». Il motore scrive prima il nome
   della specie e poi il titolo (`DrawMonTextEntryBox` in `src/naming_screen.c`), quindi il titolo dev'essere
   una coda (per esempio «: soprannome?») e va cambiato anche in `traduzione/varie.txt`.
2. **Inglese nuovo trovato** (oltre a deposito, Pokédex e scheda allenatore): nel soprannome i tasti
   «others», «BACK / B BUTTON», «OK / START»; in negozio la targhetta «MONEY»; in lotta e in squadra «HP»
   (in italiano PS) e lo stato «SLP»; nella registrazione del Pokédex piedi e libbre e la categoria al
   contrario («Occasionale POKéMON»); «PREMIER BALL» in maiuscolo nella frase del tabaccaio.
3. **Filmato d'apertura**: è quello di Smeraldo (logo Game Freak, Brendan in bici, Flygon, Rayquaza) prima
   del nostro titolo. Va saltato o rifatto.
4. **Fiumi che finiscono nel nulla**: a Borgo Solestà il Tronto nasce in mezzo al prato sotto gli alberi a
   nord; il fiume di Campo Parignano non arriva ai bordi (da Borgo Solestà si vede un rettangolo d'acqua
   staccato a destra del ponte).
5. **Pescherecci di San Benedetto**: attorno alle barche c'è un riquadro d'acqua piatta diverso dal mare a onde.
6. **Marino del Tronto**: l'albero in mezzo al campo arato ha il suo quadrato d'erba.

**Da decidere (gioco)**
7. **Il primo allenatore addormenta lo starter**: Tifotto ha Sbadiglio al livello 1, e Tobia (primo Zaotto,
   Tifotto al 4) lo usa al primo turno; nella prova lo starter ha dormito tre turni ed è sceso da 21 a 9 PS.
   Anche il Tifotto selvatico lì accanto. Per una demo agli amici è una prima lotta antipatica.

**Idee per la grafica (mie)**
8. **Centro Storico vuoto**: nove edifici su una spianata grigia. È il posto più bello di Ascoli: file di
   case di travertino lungo le vie (le rue), i portici e il Caffè Meletti su Piazza del Popolo, San
   Francesco, una o due torri. Ci sono anche strisce d'erba rimaste ai bordi.
9. **Interni tutti uguali**: tre stanze per una trentina di case (stessi mobili, stesso personaggio nello
   stesso punto), nove bar identici, i cinque Bagni uguali ai bar, la Cattedrale uguale alla chiesa di paese.
   Basterebbero due o tre varianti in più e una Cattedrale più grande.
10. **Il Jonathan dentro non è una discoteca**: pavimento a scacchi rosa (lo stesso di chiesa, tabacchi e
    ospedale) e banconi da bar. Pista a quadri colorati, pareti scure, consolle. Anche chiesa e ospedale
    meritano un pavimento loro.
11. **Fiumi piatti**: Tronto e Castellano sono una tinta azzurra unita, il mare ha le onde. Un'acqua di
    fiume con un po' di movimento.
12. **Ferrovia**: a Maltignano e Castel di Lama fa due curve a gomito per seguire i confini sfalsati.
13. **Zone con grandi prati vuoti**: metà nord-ovest di San Benedetto, sud-est di Maltignano. Sant'Emidio
    alle Grotte è un rettangolo di roccia in mezzo al prato: starebbe meglio contro una parete di tufo.
14. **Case**: nei quartieri le tre varianti quasi non si distinguono (Borgo Solestà sembra un solo timbro).
15. Il faro di San Benedetto è alto due celle: più alto. Nel negozio il simbolo dei soldi potrebbe essere l'euro.


## ✅ DA FARE (lista unica, al 21/11)

Il gioco si gioca dal treno alla seconda medaglia (Jonathan), fino alla Costa, e in corriera a Ripatransone.
ROM: `pokemon-piceno.gba` del 27/11 sera (commit `1462924ff2` di `pokemon-piceno`), con accanto
`pokemon-piceno.sym` della stessa compilazione. Giulio lavora in parallelo e ha un suo piano in
`pokemon-piceno/tasks/todo.md`: **i due piani restano separati per ora** (deciso da Jacopo), si integrano dopo.

**Da dove si riparte (lasciato il 21/11 pomeriggio)**
1. **Fatto il 21/11: terzo giro di sprite** (commit `302cfdff63` di `pokemon-piceno`). I 18 fogli di Jacopo
   (Costa, evoluzioni degli starter) sono ritagliati e montati: Alghetta, Mucillax, Bagnetto, Cozzetta,
   Scoglieràx, Lettino, Maranzino, Cignalo, Peto, Caita, Turibasil, Vescovasil, Cavalbrace, Fuocavallo,
   Brasero, Compadrone, Cavedone, Batterino. Con i primi due giri sono 34 su 149. Nella stessa ROM gli
   strumenti in italiano (794 più le cocchie). Le tre prove passano; sprite e strumenti **non visti in
   gioco**, solo in anteprima: da guardare da Jacopo. L'anteprima di `ritaglia_fogli.py` esce nera in
   fondo (il foglio è alto 2000 e i pezzi ora sono 102): da allungare.
2. **ROM del 21/11 provata da Jacopo (detto il 23/11): tutto ok.** Gli sprite nuovi in lotta, gli strumenti
   in italiano, le sette mosse con l'effetto ufficiale, le MT da Hills e Riccio, la Mappa Città dal
   bigliettaio, la scheda allenatore con Oliver, le otto figure in lotta, Riccio sulla mappa.
3. **Risposte di Jacopo del 23/11:** gli sprite «confusi» sono solo quelli di Iban e Teo; Elettroraggio e
   Marchiafuoco restano solo danno; il Battipiedi di Fatella e Ancella prende un nome nuovo inventato da
   me: **Saltarello** (montato, vedi punto 5). Ancora aperte: le 16 righe di mosse da MT «da decidere»
   (le altre 16 chiuse il 25/11, punto 6), la proposta di Giulio sulle abilità (riassunta il 23/11),
   togliere Hoenn.

4. **Fatto il 23/11: le abilità «identiche»** (commit `48b20da887` di `pokemon-piceno`, sì di Jacopo).
   57 abilità della wiki ricondotte a quella uguale del motore (tipo A della proposta di Giulio, tabella
   `ABILITA_DEL_MOTORE` in `porta_pokedex.py`): le abilità senza effetto scendono da 119 a 62. Resta fuori
   Robustezza (decisione aperta n. 3 della proposta). Le 121 abilità del motore usate dalle nostre specie
   ora hanno il nome italiano della wiki; dove due nomi della wiki finiscono sulla stessa abilità vale
   l'ufficiale (Minaccia e Occhioni = Prepotenza, Sangue Finto e Corazza = Lottascudo, Fuga e Fuganatura =
   Fugafacile, Fuocaiuto e Assorbifuoco = Fuocardore, Solidoroccia e Solidità = Solidroccia; e così
   Illuminazione = Risplendi, Spessospesso = Grassospesso e simili).
   Le tre prove passano; **nessuna abilità vista agire in lotta**: da provare da Jacopo. Nel piano di
   Giulio la riga «I 59 alias» è ancora aperta: da dirgli che è fatta.

5. **Fatto il 23/11 sera** (commit `5ec5048c09` di `pokemon-piceno`): le descrizioni in italiano delle 97
   abilità del motore usate dalle nostre specie (`tools/piceno/abilita_descrizioni.py`, una riga di 33
   lettere al massimo; non viste in gioco) e **Saltarello**, il nome nuovo del Battipiedi di Fatella e
   Ancella (sì di Jacopo): corretto nelle due schede, pubblicate e bozze, `species.js`/`moves.js`
   rigenerati. Il Battipiedi rimasto (Tifotto e Sciarpone) ora coincide da solo con l'ufficiale.

6. **Rilascio del 25/11** (commit `7e1497d699` e `d9d214fae3` di `pokemon-piceno`; chiesto da Jacopo: «un bel
   rilascio» con verifiche e rifiniture, strumenti e regali in mappa, i nomi delle mosse da MT).
   - **Strumenti a terra: 15 nuovi, uno per zona, ai bordi** (con quelli di prima sono 32). Fra questi
     due MT: **MT39 Rocciotomba** a Maltignano (in basso a destra, dopo la scena di Nando) e **MT13
     Geloraggio** al Jonathan (in basso a sinistra). Gli altri: Pozione a Porta Maggiore, Mega Ball al
     Centro Storico, Antidoto a Monticelli, Attacco X a Borgo Chiaro, Poké Ball a Campo Parignano, Etere a
     Borgo Solestà, Superpozione a Porta Cartara, Repellente a Marino, Minor Ball all'Oasi,
     Revitalizzante a Castel di Lama, Cura Totale a Spinetoli, Squama Cuore sulla Costa, Iperpozione a
     Ripatransone. Scelti da me, come i posti.
   - **Personaggi che regalano: 13** (prima erano solo i tre dei capannoni e il custode dell'Oasi).
     Dicono la battuta di sempre, poi quella del regalo, una volta sola. Viaggiatore di Porta Maggiore
     (Acqua Fresca), Ambulante del Centro (Miele), Infermiere di Monticelli (Cura Totale), Elena a Campo
     Parignano (Sveglia, «fà come lu caffè»), Contadino di Marino (Miracolseme), Birdwatcher dell'Oasi
     (Beccaffilato), Ragazza del bar a Maltignano (Gassosa), Contadino di Spinetoli (2 Repellenti);
     sulla Costa la Ragazza col gelato (**MT53 Gelodenti**), il Bagnino (**MT11 Giornodisole**) e il
     Pescatore del porto (3 Rete Ball); a Ripatransone l'Anziano del borgo (**MT54 Rogodenti**) e la
     Massaia (**MT19 Gigassorbimento**). **Le 13 battute dei regali sono mie**, in dialetto dove il
     personaggio parla dialetto: da rileggere (stanno in `tools/piceno/mappe/*_pianta.json`, «regala»).
     Nella pianta si scrive `"regala": {"item", "quanti", "battuta"}` (aggiunto a `porta_mappa.py`).
   - **Mosse da MT, i nomi** (sì di Jacopo il 25/11 alle righe sicure): nelle schede Raggioscuro è
     Geloraggio, Assorbenergia è Gigassorbimento, Sole Cocente è Giornodisole (tipo Fuoco), Roccia
     Massiccia è Rocciotomba (60/95/15), Zanna di ghiaccio è Gelodenti, Fuocodenti è Rogodenti.
     Gelodenti e Rogodenti sono MT nostre (53 e 54). Tolte dalle tabelle MT cinque mosse ufficiali che
     nel gioco non sono MT: Bomba Acida, Eco Voce, Chiacchiera, Facciabuffa, Roccia tagliente. Le righe
     senza riscontro scendono **da 32 a 16**: restano le «da decidere» (Stoccata, Palla Ferro, Sfuriata,
     Sgambetto, Coraggio, Ognimossa, Facilotto, Girospada). Nella scheda di Bracignale c'è ancora
     «Zanna di fuoco», che è Rogodenti scritta in un terzo modo: non toccata.
   - **Verifiche.** Un'abilità ricondotta vista agire: Capultra (Minaccia) entra e l'Attacco
     dell'avversario cala; nella scheda si legge «Prepotenza / Entrando cala l'Attacco nemico.»
     (`prova_abilita.py`). Il riquadro in lotta diceva «Capultra's»: tolto il genitivo inglese. Delle
     18 righe tradotte più lunghe dell'originale ho guardato menu, zaino e salvataggio: ci stanno; quelle
     dei messaggi di lotta non le ho viste. Anteprima di `ritaglia_fogli.py` allungata.
   - **Prove:** le tre solite passano; `prova_regali.py` (nuova) raccoglie i 32 strumenti e i 13 regali;
     `prova_lotta.py` legge dalla ROM le mosse da MT nuove. `prova_lotta.py` è fallita una volta su sei
     sulla ROM del 23/11 (esperienza dopo il veleno): è il caso sporadico già segnato il 21/11.
   - **Da guardare da Jacopo:** le battute dei regali; se le MT sono troppo generose per il punto in cui
     si trovano (Geloraggio ha potenza 90); l'uso di una MT nuova su un Pokémon (non provato: ho letto
     solo le tabelle dalla ROM).
   - **Visto per caso, non toccato:** le mosse del motore hanno il nome inglese in gioco («Tackle», «Ice
     Fang»), anche quelle delle MT nuove: per questo le battute non nominano la mossa. Si possono
     mettere in italiano come le abilità (i nomi sono in `nomi_ufficiali.json`): aspetta il sì di
     Jacopo. Nella scheda del Pokémon restano in inglese le etichette disegnate (PROFILE, ABILITY,
     TRAINER MEMO) e le targhette dei tipi (DARK, FIGHT).

7. **Rilascio del 27/11** (commit da `b9e7ee5647` a `4ff6cfc081` di `pokemon-piceno`; scelto da
   Jacopo: mosse in italiano, evoluzioni, effetti delle mosse).
   - **Mosse in italiano.** 866 mosse del motore col nome italiano ufficiale (`traduzione/mosse.txt`, da
     PokeAPI; fuori solo mosse Z e Gigamax). Le 217 che le nostre specie usano, per livello o da MT,
     hanno anche la descrizione in italiano (`mosse_descrizioni.py`, **scritte da me**: due righe di 27
     lettere). Restano in inglese le descrizioni delle mosse che non usiamo e tre scritte in altro
     modo nel motore (Rapigiro, Frana, Cascata: elenco nel rapporto). Visto in lotta: «Azione, Fulmine, Stappata, Gelodenti».
     Ora due mosse diverse possono avere lo stesso nome: il nostro Fulmine (95) e quello della MT24
     (90), e così le altre 25 «nome ufficiale ma numeri diversi» del rapporto.
   - **Effetti delle mosse: 22.** Dieci prendono l'effetto della mossa ufficiale che la scheda descrive
     (`EFFETTI_DEL_MOTORE`): Aiuto (Assistente), Contatore (Contrattacco), Corredo (Raggiro), Guardia
     Ampia (Bodyguard), Malocchio (Malosguardo), Stordiscappo (Boato), Ponteggio (Riflesso), Scavare
     (Fossa), Stappata (Bruciapelo), Fedeltà (Vendetta). Dodici ricevono il dato che la scheda dice a
     parole (`DATI_DALLA_SCHEDA`): Due Lampi e Doppio Colpo colpiscono due volte, Coro di Pietra tre,
     Sberletese, Pulcinata e Sparpaglio da 2 a 5; Vendemmia assorbe metà, Pietra d'Altare un quarto;
     Fava Lanciata confonde sempre, Storiella al 30%, Fischiabuchi al 20%; Salice Piangente colpisce
     tutti e cala la Velocità; Linguafionda ha priorità +1. **Scelte mie:** Guardia Ampia e
     Stordiscappo tengono la priorità dell'ufficiale (+3 e −6), che la scheda non dice; Fedeltà resta
     a priorità 0 (Vendetta ufficiale è −4). Le mosse il cui effetto richiede codice scendono da 75 a 68.
   - **Evoluzioni: 14 delle 29 in sospeso** (`EVOLUZIONI_DALLA_SCHEDA`). Turibasil → Vescovasil al 36
     **solo a Campo Parignano** (prima bastava il livello: è lo starter d'Erba); Sbandiera → Quintanaro
     e Svedde → 'Ngenò salendo di livello in una delle sette zone di Ascoli; Sciarpone → Capultrà e
     Bagnetto → Coperto di sera o di notte conoscendo una mossa sonora (Rimbombo, Ipervoce, Fischio);
     Ombrellone → Salvatorre al 36 con un Bagnetto in squadra; Coperto → Mixaro a fine lotta se ha
     messo KO un Maranzino; Alghetta → Mucillax al 18 sulla Costa o al Jonathan; Liva → Ascolana con
     la Pietrafocaia, Calancolo → Tufone con la Pietraidrica (**nel gioco le due pietre non si
     trovano ancora**); Traguardo → Gionata con l'affetto alto; Ndandalusə → Sarchiapà fra il 28 e
     il 40, deciso dalla personalità dell'esemplare; Ciclabile → Pontecurvo a Marino del Tronto;
     Retrabbiə → Sammarò quando è solo in squadra (condizione nuova, `IF_ONLY_MON_IN_PARTY` in
     `src/pokemon.c`). **Scelte mie:** «sestiere» = le sette zone della città; «E. coli» = il mare;
     «il Pokémon bagnino» = Bagnetto (lo dice la sua scheda).
   - **Restano 15, servono decisioni di Jacopo.** Sei chiedono uno strumento che non esiste:
     Grattaevinci (Soldatino, Batterino), Acquasanta (Pozza, con scambio), Botte (Rossopiceno), Sacco
     di Granaglie (Pəcciò), Ciottolo del Chiaro (Pulcidoro, sul Monte dell'Ascensione), Occhiali Finti
     (Sciapezza): si creano? chi li dà? Quattro chiedono un luogo che non c'è: Tre Caciare (Caciara),
     Acquasanta Terme (Tufone), Castel Trosino (Sparpagghjò), lo stadio di domenica (Seggiola). Poi:
     Bree (quattro avvistamenti in paesi che non ci sono), Frizzantina (scambiata e restituita: nel
     gioco non si scambia), Pef'na («fusione»: di quanti?), Pito («luogo umido»: quali zone?).
   - **MT: un difetto corretto.** `porta_pokedex.py` saltava le righe in grassetto delle tabelle
     «Tramite MT/DT» (le mosse col bonus di tipo): 103 righe su 662. Ora le legge: chi ha Surf,
     Terremoto, Solarraggio, Riposo... in grassetto adesso la impara. Tre nomi nuovi che il gioco non
     conosce (Sputoveleno di Mucillax, Semitrappola di Totera, Fangopalla di Pozza): le righe senza
     riscontro salgono da 16 a 19. Nella scheda di Bracignale «Zanna di fuoco» è ora Rogodenti
     (pubblicata e bozza).
   - **Prove sulla ROM finale:** sei su sette passano sempre. `prova_abilita.py` passa due volte su
     tre: quando Capultra sale di livello a fine lotta e vuole imparare una mossa, i tasti della
     prova finiscono nella schermata delle mosse. È la prova che è fragile, non il gioco: da
     sistemare. Vista in lotta la descrizione italiana («Frana di massi. Può far tentennare.»); nel
     riquadro restano in inglese CAT, PWR, ACC. `prova_novita.py` (nuova): Vendemmia cura, Salice Piangente
     cala la Velocità, Contatore restituisce il doppio (subiti 3, resi 6), Retrabbiə solo in squadra
     diventa Sammarò, Turibasil al 36 a Porta Maggiore resta Turibasil. **Non provate in gioco** le
     altre 19 mosse e le altre 12 evoluzioni (sono righe di tabella dello stesso tipo).
   - **Incidente:** due compilazioni fallite, tutte e due sulle descrizioni: dove il motore ha un
     `#if` dentro la descrizione di una mossa la sostituzione lasciava prima `#else` e `#endif`
     orfani, poi (Baraonda) una riga di testo dopo l'`#endif`. Ora si sostituisce la descrizione
     intera e il generatore si ferma se sta togliendo righe che non sono testo. Lezione: un
     controllo di struttura in locale prima del push, perché non si compila qui. `porta_pokedex.py` non può più essere seguito da
     `git restore` di `piceno_families.h` (butterebbe le evoluzioni): c'è `icone_come_prima.py`.
   - **Proposta, aspetta il sì di Jacopo: 43 mosse nostre sono mosse ufficiali scritte con un altro
     nome**, coi numeri identici. Col nome giusto nelle schede diventano quelle del motore, con
     effetto e animazione: Assorbi (Assorbimento), Assorbicorno (Legnicorno), Attaccatesta e Testata
     (Bottintesta), Bacio Drenante e Bacioassorbente (Assorbibacio), Bordata e Pietrabordo
     (Pietrataglio), Braccio Martello e Martelcolpo (Martelpugno), Colpo Rapido (Pugnorapido),
     Cornata e Cornoattacco (Incornata), Corpolento (Corposcontro), Demolizione (Breccia),
     Dragofuria (Tornado), Dragosoffio (Dragospiro), Elettroshock (Tuonoshock), Fanghiglia
     (Fangosberla), Fangobomba (Pantanobomba), Fendente (Taglio), Forzaluna (Forza Lunare),
     Fuococarica (Nitrocarica), Gelo Nevoso (Bora), Geyser (Zampillo), Ghiacciolo (Scagliagelo),
     Ipervoce (Granvoce), Lecca (Leccata), Metalartiglio (Ferrartigli), Nevischio (Polneve),
     Ombraferoce (Ombrartigli), Rip. temerario (Sdoppiatore), Salamurra (Acquadisale), Scavare
     (Fossa), Spruzzo (Pistolacqua), Superpotere (Troppoforte), Tempesta (Tifone), Terrforza
     (Geoforza), Testataferro (Metaltestata), Vento Argenteo (Ventargenteo), Vento Ghiacciato
     (Ventogelato), Ventofatato (Vento di Fata), Vocedincanto (Incantavoce). Per alcune la scheda
     descrive un effetto diverso dall'ufficiale (Fanghiglia, Fangobomba, Fuococarica): da guardare.
   - **Visto, non toccato:** le descrizioni delle mosse nuove sono il testo della scheda tagliato a
     due righe («ha priorità +3 ma riesce solo nel primo turno in cu…»): andrebbero riscritte corte
     come quelle del motore. In lotta l'etichetta «L MOVE INFO» è disegnata, in inglese come PROFILE
     e le targhette dei tipi: non ci sono arrivato. Otto mosse di stato hanno la scheda vuota
     (Buonumore, Cuorestrofinio, Rifugio, Riscaldamento, Sabotaggio, Sberleffo, Schermo, Seduzione).

8. **Secondo rilascio del 27/11** (commit `9f49c5f493` e `1462924ff2` di `pokemon-piceno`; chiesto da
   Jacopo: via le mosse diverse con lo stesso nome, i nomi ufficiali «anche nella wiki», le etichette
   disegnate tradotte; le evoluzioni rimaste «andando avanti, con calma»).
   - **Nomi delle mosse nelle schede: 680 righe in 280 file** (pubblicate e bozze), con
     `tools/piceno/rinomina_mosse.py` del repo del gioco (fatto una volta: non si rilancia). Regola
     scelta da Jacopo: caso per caso.
     - *Erano mosse ufficiali scritte con un altro nome:* prendono nome e numeri ufficiali. Le 43
       della proposta del punto 7, più Doppio Colpo e Doppiocolpo (Doppiosmash), Lacerazione
       (Graffio), Urlo (Ruggito), Turbine che fa danno (Raffica), Finta di Bovfint (Fintoattacco),
       Dragofuria (Tornado; due righe erano Ira di Drago), **Schizzo (Splash**: 40 PP, «non serve a
       niente»; il 20/11 aveva preso per nome l'effetto di Sketch, che non c'entrava).
     - *Stessa mossa, numeri vecchi o quasi uguali:* ora hanno i numeri ufficiali. Fulmine 95 → 90,
       Granvoce 100 → 90, Riposo 10 → 5 PP, Riduttore (tutte le sue righe, anche quelle scritte come
       mossa di stato) 90/85/20, Martellata 90 → 95%, Sberletese 100%/20 PP, Baratto (tipo Psico),
       Cuordileone 30 PP, Fangata, Fortuncanto 30 PP, Precedenza 20 PP, Rancore 5 PP.
     - *Mosse nostre col nome di un'ufficiale:* **undici nomi nuovi, inventati da me, da rileggere.**
       Assillo → Scocciatura, Attaccalite (quella che fa danno) → Battibecco, Coro → Coro da Stadio,
       Elettroraggio → Raggiolampo, Fintoattacco (Normale, 40) → Colpo Finto, Furtivombra → Passo
       d'Ombra, Incanto → Canto Ammaliante, Marchiafuoco → Marchio Rovente, Nottesferza →
       Scudisciata, Terrempesta (quella che fa danno) → Polverone, Ultimascelta → Cedo il Posto.
     - *Lo stesso nome copriva due mosse:* decide la riga. Fuococarica 120 resta, quella da 50 è
       Nitrocarica; Fangobomba Veleno 90 resta, quella Terra 65/85 è Pantanobomba; Fanghiglia Acqua
       90 resta, quella Terra 20 è Fangosberla; Turbine di stato resta; Attaccalite e Terrempesta
       di stato restano (le ufficiali); lo Spruzzo da 40 PP è Splash, l'altro Pistolacqua.
     - **Restano omonime Flagello** (esclusiva di Moro) **e Velenospina** (la nostra MT51, 20 PP
       contro 35): le ufficiali di quel nome nel gioco non le impara nessuno e non sono MT.
     - **Cambia l'effetto rispetto a quel che diceva la scheda**, da guardare: Pantanobomba cala la
       precisione (la scheda diceva «può avvelenare»), Nitrocarica alza la Velocità (la scheda di
       Cavalbrace parla di contraccolpo), Fangosberla cala sempre la precisione, Pugnorapido e
       Fintoattacco vanno per primi. Le frasi delle schede non le ho riscritte.
     - Nel gioco: le mosse uguali a una del motore salgono da 197 a 237, quelle create nuove
       scendono da 282 a 220. `EFFETTI_DEL_MOTORE` si svuota quasi (resta Flagello e le dieci del
       punto 7 meno Scavare). Nella demo `tools/moves-catalog.json` ha ancora gli effetti sotto i
       nomi vecchi: i test passano, ma le mosse rinominate lì fanno solo danno. Non toccato.
   - **Etichette disegnate** (`tools/piceno/etichette.py`, si può rilanciare): le 24 targhette dei
     tipi (COLEOT, BUIO, DRAGO, ELETTR, FOLLET, LOTTA, FUOCO, VOLANT, SPETTR, ERBA, TERRA, GHIACC,
     NORMAL, VELENO, PSICO, ROCCIA, ACCIAI, ACQUA, ASTRAL; gare: BELLEZ, CLASSE, GRAZIA, ACUME,
     GRINTA), le intestazioni della scheda del Pokémon (PROFILO, ABILITA', STATO, MEMO ALLENATORE,
     STRUMENTO, FIOCCO, STATISTICHE, ESP., MOSSE, EFFETTO, DESCRIZIONE), il riquadro «INFO MOSSA»
     in lotta; nel riquadro della mossa POT e PRE al posto di PWR e ACC. L'alfabeto è mio (4 punti
     per 7): più sottile dell'originale nella scheda. Anteprima in `emulatore/foto/etichette.png`.

9. **Caratterizzazione (dal 27/11 sera; Jacopo: «lo scheletro è di ottima qualità, adesso dobbiamo solo
   caratterizzarlo di più, anche a livello di personaggi»; le zone gli tornano, le evoluzioni rimaste
   si fanno «andando avanti, con calma»).**
   - [x] **Ciclista De Vitis**, all'inizio della salita record di Maltignano (era Renzo), con le
     battute di Jacopo: «Prima da Brian's e ora GPM Maltignano / SIGNORI! / IL CICLISMO»; battuto:
     «Z2 Z3....»; a riparlarci: «Stasera giro dei paesi baschi. / IL GRANDISSIMO CICLISMO». ROM del
     commit `1cacf9cef4` di `pokemon-piceno`; `prova_ciclista.py` lo fa parlare (viste la sfida e
     la battuta di dopo; «Z2 Z3....» sta nello script, non l'ho vista a schermo).
     Per farlo: un «\n» in una battuta è un a capo voluto; nella pianta `"dopo": "..."` sulla voce di
     un allenatore è quello che dice a riparlarci (senza, ripete la battuta della sconfitta).
   - Jacopo: De Vitis «potrebbe essere un personaggio che ricorre». Proposte mie, **aspettano il suo
     sì**: gli altri due ciclisti che oggi si chiamano Renzo (Borgo Chiaro, Spinetoli) diventano
     De Vitis, con squadra che cresce e una battuta di ciclismo per tappa; i quattro «Renzo» e i due
     «Learco» e «Osvaldo» ripetuti prendono nomi diversi; i personaggi senza nome («Residente»,
     «Passante», «Abitante») prendono un nome e una fissazione.

10. **Geografia (27/11 notte; Jacopo ha scelto: ritocchi alle zone esistenti e la cartina).**
   - [x] **La Costa si chiama Porto d'Ascoli, il Jonathan San Benedetto del Tronto** (Jacopo). Cambiati
     i nomi sulla cartina («PORTO D'ASCOLI», «SAN BENEDETTO»: il nome intero supera i 16 caratteri del
     motore), i cartelli, due battute (lo chalet, il contadino del capannone) e la guida. La discoteca
     resta «Jonathan». Scelta mia: il cartello «Lungomare di San Benedetto» che stava a Porto
     d'Ascoli ora dice «Lungomare di Porto d'Ascoli». I nomi interni (cartelle, `MAP_COSTA`,
     `MAP_JONATHAN`, i file `costa*`, `jonathan*`) non sono cambiati.
   - [x] **Cartina ridisegnata** (`cartina.py`, `anteprima` scrive `emulatore/foto/cartina.png`):
     monti con la neve a ovest, colline a nord e a sud, pianura lungo la valle, il Tronto che gira
     attorno al Centro Storico e va al mare, il Castellano che sale da sud fra il Centro e Porta
     Maggiore, le strade fra le zone, Maltignano a sud del fiume, Ripatransone in collina, San
     Benedetto più a nord sulla costa. Le zone restano una casella l'una. **Vista solo in anteprima,
     non dentro il gioco.** Le posizioni e il corso dei fiumi sono miei: da guardare.
   - [x] **Ferrovia a Porta Maggiore** (Jacopo, ispirazione la ferrovia di Fiordoropoli): dal
     respingente accanto alla stazione i binari salgono lungo il lato ovest, curvano e corrono verso
     est su tutto il bordo nord al posto degli alberi; dove passa la strada per Borgo Chiaro c'è il
     **passaggio a livello** (croci di Sant'Andrea, senza sbarre: nella tavolozza comune non c'è il
     rosso). A est finiscono contro il bordo della mappa. Visti in gioco dal passaggio e da Borgo
     Chiaro. ROM del commit `1c86384461`. Pezzi nuovi in `disegni.py` (`binario`), chiave `binari`
     nella pianta. «Eventualmente poi prosegue»: per continuarla in Borgo Chiaro o a Monticelli
     basta aggiungere i tratti alle loro piante (Monticelli deve prima avere i pezzi nel suo set).
   - [x] **Cattedrale di Sant'Emidio più profonda** (Jacopo: «così pare schiacciata»): da 9×7 a 9×9
     celle, col tetto della navata dietro la facciata. Vista solo nel disegno della pianta.
   - [x] **Tetti degli edifici importanti** (Jacopo: «non possono essere tutti uguali»; le case
     restano coi coppi): bar marrone, tabacchi blu, pizzeria verde, Teatro Ventidio Basso grigio
     piombo, cupola col tiburio sulla Cattedrale, piramide sul Battistero, padiglione e corpo a due
     falde sulla stazione, due falde sulle chiese di pietra, lamiera ondulata sul capannone. Il
     Palazzo dei Capitani è rimasto com'era (ha già la torre merlata; il set del Centro è a 510
     tessere su 512). `tetto(..., forma=)` in `disegni.py`. Visti nel foglio dei pezzi, non uno per uno in gioco.
   - [x] **Saltelli sulla discesa di Maltignano** (Jacopo): tre gradoni di traverso alla strada (righe
     21, 24, 27). Scendendo si salta; per risalire si passa dall'erba alta a est. Provato con
     l'emulatore: da sotto il gradone non si sale, scendendo si saltano.
   - [x] **Centro Storico senza erba** (Jacopo: «non può e non deve avere nessun tipo di erba»): tutto
     lastricato (`"fondo": "lastricato"` nella pianta), via le strade di terra, le piazze segnate e
     l'erba alta: nel Centro non si incontrano più Pokémon selvatici. Restano gli alberi del bordo e
     sei alberi isolati (hanno l'erba ai piedi), e i cartelli degli edifici hanno il loro quadretto
     verde: da decidere se toglierli. Visto in gioco.
   - Per farlo: il lastricato ora usa una tavolozza comune a tutte le zone ed è lo stesso blocco in ogni
     set (può arrivare al bordo di una mappa); **ha cambiato colore, da crema a rosato, in tutte le
     piazze del gioco** (la tavolozza comune non ha il crema: l'alternativa è grigio chiaro). I set
     condividono le tessere dei colori comuni (`COLORI_COMUNI` in `edifici.py`): Porta Maggiore è a
     503 su 512, il Centro a 510. Rigenerate tutte e 15 le zone. Corretta per strada una battuta di
     Castel di Lama che usciva senza accenti e senza spazio («era nu bar.Mo»). ROM del commit `e8f5db8327`.
   - [x] **Centro Storico, secondo giro** (Jacopo: «me l'hai fatto tutto uguale, si devono distinguere le
     strade e le piazze»): fondo di selciato grigio chiaro, vie di selciato più scuro, piazze di lastre
     rosate col bordo (`"fondo": "selciato"`). Il Battistero ha il tetto a due falde, non a piramide
     (costava 13 tessere).
   - [x] **Ponte di Porta Maggiore e viale** (Jacopo, 28/11): via gli alberi fra Porta Maggiore e il
     Centro; il Castellano è largo cinque celle a Porta Maggiore più due nel Centro e arriva al
     confine; il ponte è di pietra coi parapetti (`"pietra": true` sulla voce del ponte) e continua
     nel Centro. Viale Indipendenza è asfaltato, con mezzeria e cordoli (`"fondo": "asfalto"` sulla
     strada). Attraversato con l'emulatore nei due versi. Difetto visto: sotto il ponte l'acqua fa
     il bordo di riva, come se fossero due specchi d'acqua. Le altre strade di Porta Maggiore sono
     ancora di terra. ROM del commit `a24886f494`.
   - **Limite delle tessere** (domanda di Jacopo): una mappa vede 1024 tessere, 512 del set comune di
     Hoenn e 512 della zona. Le nostre mappe usano solo 75 tessere e 42 blocchi del set comune: il
     modo di aggirare il limite è un set comune nostro, con dentro solo quello che serve più tutti i
     pezzi condivisi (pietre, binari, asfalto, tetti e muri uguali), che libererebbe circa 400
     posti. È un lavoro a sé (tutte le mappe cambiano set comune): **da decidere**. Oggi: Porta
     Maggiore 510 su 512, Centro 504.
   - [x] **Set primario nostro** (28/11, Jacopo: «fai adesso il lavoro di razionalizzazione con Hoenn»):
     le 15 mappe all'aperto usano `gTileset_PicenoGenerale`, una copia del set di Hoenn con le tessere
     comuni dei nostri set nei 329 posti che non usiamo. Porta Maggiore scende da 510 a 205 tessere su
     512, il Centro da 504 a 393, le altre zone fra 66 e 222. Le mappe di Hoenn non sono toccate. Il
     numero di tessere per mappa (1024) non si può aumentare. Visto in gioco a Porta Maggiore, sul
     ponte, in spiaggia e nel Centro. ROM del commit `2332972e4e`.
   - [x] **Il Castellano passa sotto il ponte** senza fare la riva.
   - [x] **Pezzi di Hoenn** (Jacopo: «anche Hoenn ha gli ombrelloni»): gli ombrelloni di Porto d'Ascoli
     e San Benedetto sono quelli della spiaggia di Porto Selcepoli, con la loro ombra (ora due celle
     per tre). `da_hoenn()` in `disegni.py` prende qualunque blocco di un set di Hoenn. Sulla stessa
     spiaggia Hoenn ha anche lettini, materassini e ombrelloni blu e verdi: **non messi, da decidere**.
     Le tavolozze 11 dei set di Costa e Jonathan passano i 15 colori e sono approssimate (18 e 22).
   - [ ] **Ritocchi alle zone:** il foglio per segnarli è `pokemon-piceno/tasks/piante/piante.html`
     (si rifà con `python tools/piceno/foglio_piante.py`): per ogni zona la pianta, gli edifici, i
     cartelli, i personaggi con la battuta, gli allenatori. Aspetta le indicazioni di Jacopo.
   - ROM del commit `61b3b76b21`. Prove: sette passano; `prova_ciclista.py` è passata tre volte su
     quattro (instabile come `prova_abilita.py`: da sistemare tutte e due).

11. **Verso la demo per gli amici: elenco rifatto il 28/11 sera** (Jacopo: «massimizzare la qualità di
    questo primo spicchio di gioco per rilasciare una demo e raccogliere pareri»). ROM: commit
    `a51525fa57` più gli sprite del quinto giro.

    **Fatto il 28/11**
    - [x] Schermata del titolo: profilo di Ascoli, «VERSIONE PICENO» (quella di Smeraldo salvata: `titolo.py smeraldo`).
    - [x] Sprite di Bree, Ombrellone, Pozza, Sciapezza, Segaccio dai fogli di Jacopo: **tutti i 33 Pokémon
          dello spicchio hanno lo sprite vero** (39 su 149 in tutto). Non visti in lotta.
    - [x] Strade: asfalto a Porta Maggiore, Monticelli, Campo Parignano, Borgo Chiaro, Castel di Lama; selciato
          a Borgo Solestà e Porta Cartara.
    - [x] Quartieri ridisegnati: Borgo Chiaro, Campo Parignano, Monticelli, Borgo Solestà.
    - [x] Centro Storico di pietra (vie, piazze, fondo), ponte di Porta Maggiore, Castellano da bordo a bordo.
    - [x] Ferrovia e passaggio a livello a Porta Maggiore; tetti diversi; Cattedrale e Teatro più profondi,
          Teatro con l'insegna da palestra; saltelli sulla discesa di Maltignano.
    - [x] Vagone rifatto sul Jazz; tappeti che non coprono Oliver; dietro lampioni e palme si passa; cime
          degli alberi intere.
    - [x] Cartina del Piceno ridisegnata; Porto d'Ascoli e San Benedetto del Tronto; ombrelloni di Hoenn.
    - [x] Set comune nostro: ogni zona ha posto per altri disegni.

    **Da guardare giocando (fatto ma non visto in gioco da nessuno)**
    - [ ] I cinque sprite nuovi in lotta; la cartina aperta dal gioco; il tappeto e i lampioni; i quartieri
          ridisegnati camminandoci (case e aiuole le ho messe io); i tetti uno per uno.
    - [ ] Colore delle lastre delle piazze: rosato (ora) o grigio chiaro.

    **A. Fatto il 28/11 notte (Jacopo: «fai tutto il pezzo A»; ROM del commit `00f31a8b14` e seguenti)**
    - [x] Porto d'Ascoli: tolta l'ultima fila in basso di ombrelloni.
    - [x] Piramide sul Battistero e padiglione sul Palazzo dei Capitani.
    - [x] Sbarre bianche e rosse al passaggio a livello; il Jazz fermo ai binari della stazione.
    - [x] Centro Storico: via i cinque alberi isolati; i cartelli stanno su un fondo di pietra (cartello nostro).
    - [x] Titolo: «PREMI START» e «CORDATA COCCHIA GRATIS SNC» al posto di «© 2005 GAME FREAK inc.» (Jacopo).
    - [x] `prova_ciclista.py` ora è stabile (4 su 4). **`prova_abilita.py` fallisce ancora una volta su quattro**
          dopo la lotta: non era il menu, da capire.
    - [x] **Titolo, secondo giro** (Jacopo: «non mi piace l'immagine dietro, qualcosa di più simile a una foto di
          Ascoli vera, oppure a una mappa del Piceno stile Google Earth»): al posto del profilo delle torri c'è il
          Piceno visto dall'alto, in rilievo: Sibillini e Laga con la neve, le valli dei fiumi, la costa, le luci
          dei paesi che pulsano. È disegnato dal programma, non è una foto: **se Jacopo dà una foto sua di Ascoli
          la si può convertire** (16 colori, 240×160).
    - [x] **Cartina, secondo giro** (Jacopo: «così non è bella, vorrei più dettaglio»): campi, vigne e boschi diversi
          da riquadro a riquadro, case col tetto rosso al posto dei quadretti, la ferrovia da Ascoli al mare e su
          lungo la costa, il Tesino a nord, la spiaggia, il mare che scurisce al largo, le cime. Vista in anteprima.

    **B. Zone: fatto il 28/11 notte (ROM del commit `237810e827`)**
    - [x] **Ponti** di pietra coi parapetti anche da nord a sud: Campo Parignano, Porta Cartara, Marino, la
          passerella dell'Oasi (oltre a Porta Maggiore e Borgo Solestà).
    - [x] **Oasi**: il lago ha una forma naturale; erba alta in macchie, qualche fiore.
    - [x] **Porta Cartara**: la Cartiera Papale con la ruota accanto alla porta, vie di selciato, rive a macchie.
    - [x] **Castel di Lama, Spinetoli, Marino, Ripatransone**: erba alta in macchie irregolari, campi arati e di
          grano (ci si cammina, niente Pokémon). A Ripatransone le tre file della vigna restano.
    - [x] **Porto d'Ascoli e San Benedetto**: lungomare lastricato, strade asfaltate, ombrelloni di tre colori e
          lettini di Hoenn. Le tinte di ombrelloni e lettini sono approssimate (21 colori in 15).
    - [x] **Case in tre varianti** (comignolo e gerani; tre finestrelle e tenda), scelte dal posto: stessi colori.
    Le posizioni di campi, macchie d'erba e cartiera sono mie: da guardare sul foglio `piante.html`.

    **B. Rimasto fuori (non ci stava in un rilascio)**
    - [ ] **Ferrovia** oltre Porta Maggiore: le righe dei binari non combaciano con Monticelli (il confine è sfalsato
          di due righe), va ripensato il tracciato o va data una fine a est.
    - [ ] **Bordi delle città**: mura, case a schiera, recinzioni al posto degli alberi.
    - [ ] **Cartelli** diversi per fermate, piazze, confini.
    - [ ] **Interni** da riguardare uno per uno (bar, stazione, chiese, palestra).
    - [ ] **Teatro Ventidio Basso**: fuori è una palestra, dentro no. Chi è il capopalestra?
    - [ ] Il porto a Porto d'Ascoli; le palme in fila sul lungomare.

    **C. Personaggi e testi**
    - [ ] **Personaggi**: nomi e fissazioni ai «Residente», «Passante», «Abitante», «Anziano»; i nomi ripetuti
          (due Renzo, due Learco, due Osvaldo oltre ai ciclisti); De Vitis che ricorre (punto 9).
    - [ ] **Iban e Teo** da rifare (servono fogli); la turista donna; la testina di Oliver sulla cartina.
    - [ ] **Descrizioni delle mosse nostre**: 220 tagliate a metà frase. Riscriverle corte.
    - [ ] **62 abilità** con «ancora senza effetto» come descrizione.
    - [ ] **Dialetto**: le 147 battute aspettano la rilettura di un ascolano (piano di Giulio).
    - [ ] **Resti d'inglese** da cercare giocando; frasi delle schede che non corrispondono più alla mossa.

    **D. Rifiniture di motore**
    - [ ] Giorno e notte: la tinta è spenta dal 19/11.
    - [ ] Versi dei Pokémon in prestito da Hoenn.
    - [ ] Alfabeto delle etichette tradotte, più sottile dell'originale.
    - [ ] Le 15 evoluzioni rimaste (strumenti e luoghi che non ci sono): «andando avanti, con calma».

    **Prima di consegnare la demo**
    - [ ] Una partita intera dal treno alla seconda medaglia, giocata da Jacopo sulla ROM finale.
    - [ ] Guida e presentazione rigenerate (`documenta.py`, `presentazione.py`): sono del 20/11.
    - [ ] Decidere come la si consegna (la ROM, le istruzioni per l'emulatore, cosa chiedere agli amici).

12. **Rilascio del 28/11 (dai mini test di Jacopo sulla ROM `237810e827`)**
    - [x] **Dietro la statua di piazza Immacolata si passa** (Jacopo): la cella della Madonna ora si
          attraversa e la statua resta davanti a Oliver, come lampioni e palme (`DIETRO` in `edifici.py`); la
          cella del basamento resta chiusa.
    - [x] **Vagone del Jazz rifatto** (Jacopo: «dagli interni non si capisce molto che è un treno jazz»): era
          una stanza 15×7 coi sedili visti di fronte. Ora è lungo 21 (più dello schermo: ci si cammina
          dentro), con quattro salottini per lato (due sedili di profilo e il tavolino sotto ogni finestrino),
          le colline nei finestrini, in mezzo il vestibolo con la porta a due ante di fronte a quella da cui si
          scende, le paratie di vetro, una bici, il display «ASCOLI», alle due teste i soffietti verso le altre
          carrozze, in basso la fiancata. La partita comincia in (10,3), il capotreno sta in (12,3).
          **Disegno e disposizione sono miei**: da guardare. Restano com'erano la parete crema e il pavimento.
          ROM del commit `c2c26decfe`: otto prove passano (`prova_lotta.py` alla seconda: il caso sporadico
          dell'esperienza dopo il veleno). Visti in gioco il vagone (foto `vagone_*.png`) e Oliver dietro la
          statua (`statua_dietro.png`).
    - **Jacopo ha già giocato una partita intera** sulla ROM `237810e827` (detto il 28/11) e ne farà altre:
      i rilievi arrivano man mano.
    - [x] **Secondo rilascio del 28/11** (Jacopo: «via SEL New Game e il pezzo di ferrovia, cartelli, bordi e
          porto»; commit `dae57e1d03`). **Tutte le scelte di posto e di disegno qui sotto sono mie.**
      - **«SEL New Game» tolto dal titolo**: `ENABLE_QUICKSTART` spento, quindi SELECT sul titolo non comincia
        più una partita nuova.
      - **Ferrovia, la fine a est**: dopo il passaggio a livello i binari entrano sotto un cavalcavia di
        pietra (`"pezzo": "galleria"` nei binari); il treno arriva da est, quindi niente respingente.
      - **Cartelli diversi**, riconosciuti dal testo (`tipo_di_cartello` in `porta_mappa.py`; `"tipo"`
        sull'etichetta lo forza): il **confine** col nome della zona accanto è il cartello bianco su due
        pali; **piazze, vie, ponti, lungomare, rotonde** hanno la targa di marmo su un cippo; le **fermate**
        della corriera la palina blu. Gli altri luoghi tengono il cartello di legno.
      - **Bordi delle città** al posto degli alberi (`"bordi": {"n": ..., "s": ..., "w": ..., "e": ...}`
        nella pianta; vale solo dove c'erano gli alberi, strade e fiumi restano): **mura** di travertino coi
        merli al Centro Storico (nord, sud, ovest) e tutto attorno a Ripatransone; **case a schiera** a nord e
        **tetti** visti da dietro a sud a Monticelli, Borgo Solestà, Castel di Lama, e dove c'è posto a Borgo
        Chiaro, Campo Parignano, Porta Maggiore, Porta Cartara; **muro di cinta con la siepe** sui lati est e
        ovest dei quartieri. Campagna, Oasi e costa tengono gli alberi. Fuori dalla mappa continuano gli alberi.
        Dove due quartieri si toccano si vedono due muri con la siepe in mezzo: da guardare.
      - **Porto a Porto d'Ascoli**: il pontile di legno è un molo di pietra che esce in mare e gira a sud,
        col faro bianco e rosso in testa e tre pescherecci ormeggiati. Sul molo si cammina.
      - Per farlo: i pezzi nuovi sono comuni a tutti i set e usano le tavolozze 01-04 del set primario (si
        vedono giusti anche dalla zona accanto). Il set del Centro è a 502 tessere su 512 e a 0x3FC blocchi
        su 0x3FF: **non ci sta più niente**, e `edifici.py` non avvisa se i blocchi passano il limite.
    - [ ] **Cartina (la Mappa Città), terzo giro** (Jacopo: «ci sono modi per farla meglio che sfruttano altre
          IA?»). Sì: il limite della cartina di oggi è che la disegna un programma. Proposta: **il fondo lo
          dipinge un'IA di immagini** (quella di ChatGPT, come per i fogli degli sprite) a partire dalla
          cartina di oggi come traccia, **senza paesi, strade e scritte**; paesi, strade, ferrovia e caselle
          li timbra `cartina.py` sopra, così il cursore cade sempre giusto. Vincoli del motore, verificati: 240×160,
          45 colori nostri (tre file da 16, `LoadPalette(..., 3 * PLTT_SIZE_4BPP)`: oggi usiamo i 28 di
          Hoenn), al più 232 tessere 8×8 diverse su 600 (mare e monti si ripetono; il resto va ridotto
          accorpando le tessere più simili). Il prompt è stato dato a Jacopo il 28/11; quando arriva
          l'immagine: riduzione a colori e tessere dentro `cartina.py`, anteprima, poi in gioco.
          ROM del secondo rilascio provata: otto prove passano; visti in gioco galleria, tetti, case a schiera,
          mura, molo, faro e pescherecci (`emulatore/foto/rilascio2_tutte.png`). Il titolo senza la scritta
          non l'ho fotografato (la foto ha preso il filmato d'apertura).
    - [x] **Mimmo e il minigioco della bottiglietta** (Jacopo, 28/11; commit `42a9f6c361`).
      - **Mimmo**, classe **Bagnante**, in fondo al lungomare di Porto d'Ascoli (31,50), guarda a nord e vede
        a quattro celle: «CONVOCATO!» (di Jacopo). **Miei, da guardare:** la squadra (Bagnetto 20, Alghetta
        20, Lettino 21), la battuta della sconfitta («Sostituzione...»), le battute del minigioco, il posto.
        La classe è il «Tuber» di Hoenn col nome tradotto; in lotta e sulla mappa ha la figura del nuotatore.
      - **Il minigioco** (regole di Jacopo): battuto Mimmo, a riparlarci lo propone. Lui va in porta; la
        bottiglietta e lui vanno avanti e indietro a velocità diverse; con A si tira il pallone dritto, e
        bisogna prendere la bottiglietta tre volte; a ogni centro le due velocità cambiano. **Scelte mie:**
        dieci tiri in tutto, B per smettere, si gioca sopra la mappa senza cambiare schermata, in alto a
        sinistra le bottigliette prese e in basso le palle rimaste. Codice in `src/piceno_minigioco.c`,
        script in `tools/piceno/mappe/costa.inc` (nella pianta `"poi"` sulla voce dell'allenatore manda a uno
        script scritto a mano dopo la lotta).
      - **Il premio: l'Integratore Herbalife** (Jacopo): strumento da far tenere a un Pokémon; in lotta,
        sotto un terzo dei PS, gliene ridà metà e toglie i problemi di stato (anche la confusione). **Scelte
        mie:** si consuma dopo l'uso; Mimmo lo dà solo la prima volta che si vince; dallo zaino non si usa;
        l'icona è quella del Succo di Bacca; nello zaino si chiama «Integratore».
      - `prova_mimmo.py` (nuova): sfida, minigioco perso, vinto, rivinto. **Passa** sulla ROM del commit
        `76443a037d`: Mimmo sfida, battuto propone il gioco, perso niente premio, vinto arriva l'Integratore,
        rivinto non ne arriva un altro. **L'effetto dell'Integratore in lotta non è provato.**
      - Visto in foto che Oliver tirava alle proprie spalle (guardava Mimmo a sud, la porta era a nord): il
        campo è girato, porta e bottiglietta in basso e Oliver rivolto in giù (commit dopo `76443a037d`).
    - [x] **Il porto è a San Benedetto** (Jacopo: «il porto in realtà è a San Benedetto, mettilo lì»; commit
          `76443a037d`): molo, faro e pescherecci a sud degli ombrelloni del Jonathan, cartello «Porto di San
          Benedetto». A Porto d'Ascoli è tornato il pontile di legno; il cartello «Porto» ora dice «Pontile»
          (scelta mia) e il «Pescatore del porto» è rimasto lì: da decidere se spostarlo.
    - **Bordi: a Jacopo non piacciono** («tra Porta Maggiore e Monticelli non ha senso fatto così, non può non
      esserci un confine?»). Provato lì il **confine aperto** (`"aperto"` nei bordi dei due lati che si
      toccano): niente muro né siepe, erba e viale continuano, resta il cartello bianco. **Proposta mia, aspetta
      il suo parere:** confini aperti fra i quartieri di Ascoli che si toccano; mura, schiera e tetti solo sui
      lati esterni. Gli altri bordi sono ancora quelli del secondo rilascio.
    - **ROM finale del 28/11: commit `4edfef1fda` (campo del minigioco girato; `208d837e94` cambia solo le prove), nove prove su nove.** Visti
      in gioco: il minigioco con la porta in basso, il confine aperto attraversato sull'erba fuori dalla
      strada, il molo di San Benedetto percorso fino in testa (`emulatore/foto/rilascio3_tutte.png`). **Non
      visti:** il titolo senza «SEL New Game» (la foto prende il logo in movimento), l'Integratore in lotta.
    - [x] **Terzo giro del 28/11 pomeriggio** (commit dopo `208d837e94`; Jacopo: il vocale per Hills, la mappa
          scaricata, «pescatore spostalo a SBT»).
      - **Cartina col fondo dipinto.** L'immagine di Jacopo (ChatGPT immagini, sul mio prompt) sta in
        `tools/piceno/fogli/cartina_fondo.png`; `cartina.py` la tira in orizzontale a pezzi perché la
        confluenza Tronto-Castellano cada fra Centro Storico e Porta Maggiore e la spiaggia dopo Porto
        d'Ascoli (`PUNTI_FERMI`), la porta a 39 colori più i 6 di case e strade, e accorpa le tessere fino a
        232. La tavolozza del Pokénav ora è nostra (48 colori); quella del Pokédex non è toccata (lì i colori
        prendono il più vicino: i monti vengono meno bene). Fiumi disegnati dal programma tolti. **Limite
        che si vede:** nelle colline un effetto a quadretti, perché 232 tessere su 600 non bastano a tenere
        tutto il dettaglio. Per migliorare: un'immagine con colline più piatte e ripetitive, o mare e monti
        ancora più uniformi.
      - **Hills**: battute riscritte sul vocale del venerdì del suo ispiratore (`Free spirit.oga`, trascritto
        qui con faster_whisper): il venerdì, il Free Spirit dopo quindici anni di Saturnia, i soliti cinque
        single, «dove esci? sempre a Colli stai», «bisogna essere predatori», «stasera si va a caccia.
        Carichi, eh!». In italiano come il vocale (prima era in dialetto). **Tolte da me** bestemmie e gli
        insulti pesanti. Alla fine resta solo il rimando a Riccio e alla costa. Cambiate anche la battuta
        della sconfitta, quella della MT e quella di dopo.
      - **Pescatore del porto** sul molo di San Benedetto (50,31), con la sua battuta e le tre Rete Ball
        (stesso indicatore).
    - [x] **Quarto giro del 28/11** (risposte di Jacopo alla lista: confini, Mimmo «va bene per ora», Hills «va
          bene in italiano», cartina «per ora ok», descrizioni «fallo ora», Ossini, guida e presentazione).
      - **Confini aperti fra i sette quartieri di Ascoli**, alberi sui lati esterni (Jacopo): via mura, case a
        schiera, tetti e muri di cinta dai quartieri. Castel di Lama (schiera e tetti) e Ripatransone (mura)
        li ho lasciati: non sono Ascoli, **da confermare**.
      - **Difetto trovato e chiuso:** col lato est di Porta Maggiore aperto si poteva uscire senza starter
        passando dall'erba (le soglie coprivano solo il viale; era così già nella ROM `4edfef1fda`). Ora la
        soglia copre tutta la colonna 49.
      - **Teatro Ventidio Basso = palestra di Ossini, chiusa** (Jacopo: «ispirato a Ossini, noto presentatore
        ascolano; in teoria è la prima palestra, ma sarà chiusa e verrai mandato verso Castel di Lama»). Una
        maschera sta sulla cella davanti alla porta e manda al Free Spirit. **Miei:** la battuta, la figura
        (il vigile), il nome «Ossini» usato così com'è (provvisorio: è una persona vera).
      - **Descrizioni delle mosse nostre: 156 riscritte corte** (`DESCRIZIONI_NOSTRE` in
        `mosse_descrizioni.py`), nessuna più tagliata. Regola mia: se l'effetto nel gioco c'è lo si dice, se la
        mossa per ora fa solo danno la frase è di colore e non promette niente. **Da rileggere**; quando una
        mossa riceve il suo effetto la descrizione va aggiornata lì.
      - **Guida e presentazione rigenerate** al 28/11, PDF nella radice della wiki. `documenta.py` era rotto
        dal 27/11 (l'apostrofo di «Porto d'Ascoli»): riparato.
    - **ROM `…descrizioni`: nove prove su nove**, dopo aver corretto la prova dei regali (metteva Oliver in una
      cella di mare credendola libera: ora l'acqua conta come chiusa). Vista in gioco la maschera del Teatro.
    - **Difetto vecchio trovato il 28/11 e chiuso (in compilazione):** senza starter, nell'erba a est di Porta
      Maggiore, lo Zaotto Tobia sfidava Oliver e partiva una lotta senza Pokémon («Vai, !», livello 0). Ora nel
      motore, senza Pokémon in squadra: nessun allenatore ti vede, nessun selvatico esce, e a parlarci un
      allenatore dice «Senza POKéMON non si lotta. Passa prima da BOBBY, al bar.» (`src/trainer_see.c`,
      `src/wild_encounter.c`, `data/scripts/trainer_battle.inc`). `prova_base.py` ora lo controlla.
      **ROM finale del 28/11 sera: quella della compilazione 46151310141 (ultimo commit di `pokemon-piceno`),
      nove prove su nove** (`prova_lotta.py` una volta su cinque cade ancora sull'esperienza dopo un KO: è il
      caso sporadico di sempre). **Vista in gioco la cartina dipinta**, aperta dallo zaino con la Mappa Città
      (`emulatore/foto/cartina_in_gioco.png`). **Non ancora visti:** l'Integratore in lotta, il titolo senza SEL,
      le battute nuove di Hills a schermo.
    - [x] **Alberi anche a Castel di Lama e Ripatransone** (Jacopo, 28/11 sera). Mura, case a schiera, tetti e
          muri di cinta non li usa più nessuna zona: tolti dai set e dagli strumenti, resta solo `"aperto"`. Il
          set del Centro Storico torna a 491 tessere su 512 e 0x3EB blocchi. In compilazione (46153213523).
    - [x] **Quinto giro del 28/11 sera, dai rilievi di Jacopo mentre gioca** (compilazione 46154594513).
      - **«Alberi tagliati e tunnel che si apre nel nulla» all'angolo fra Porta Maggiore, Monticelli e Borgo
        Chiaro; «sarebbe quasi da tenere la ferrovia fino alla costa».** Fatto: via la galleria, **i binari
        continuano fino a Porto d'Ascoli** lungo il bordo nord di Monticelli, Marino, Oasi, Maltignano, Castel
        di Lama, Spinetoli e Porto d'Ascoli, dove finiscono col respingente poco prima del lungomare. Dove due
        zone sono sfalsate i binari girano (curve nei quattro versi: `curvabl`, `curvatr`, `curvatl`;
        `fineo` il respingente a est). **Mio:** il tracciato e la fine a Porto d'Ascoli senza stazione.
      - **I confini aperti** ora si aprono solo dove la zona accanto c'è davvero (`_aperti`, dai
        collegamenti): dove oltre non c'è una mappa restano gli alberi. Borgo Chiaro verso sud è richiuso (lì
        c'è la ferrovia).
      - **Alberi con la punta tagliata** (Jacopo): le punte ora ci sono anche sopra acqua dei fiumi, sabbia e
        binari, e hanno gli stessi numeri in ogni set (valgono anche sui bordi). `porta_mappa.py` elenca
        quelle rimaste: otto, tutte di alberi che hanno sopra un edificio o una panchina (Monticelli in basso,
        le siepi del Jonathan, una a Borgo Solestà).
      - **Ponte fra Porta Maggiore e Centro Storico uniforme** (Jacopo): il pezzo nel Centro era disegnato
        come un ponte da nord a sud (`"orizzontale": true` sulla voce).
      - **Da Ascoli non si esce senza aver parlato con la maschera del Ventidio Basso** (Jacopo): a Monticelli,
        colonna 49, una soglia rimanda indietro («Prima di lasciare Ascoli passa dal Teatro Ventidio Basso»,
        frase mia) finché la maschera non ha parlato (`FLAG_UNUSED_0x02C`, `VAR_UNUSED_0x409D`). **La corriera
        per Ripatransone resta libera**: da decidere. Chi ha un salvataggio già oltre Monticelli e torna
        indietro verrà fermato finché non parla con la maschera.
      - **Il pescatore di Porta Cartara** guardava il cartello: ora guarda il fiume (sfida solo se gli parli).
      - Le prove accettano `PICENO_ROM=<file>` per girare su un'altra ROM mentre quella solita è aperta in mGBA.
      - ROM della compilazione 46154594513 (in `pokemon-piceno-nuova.gba`, quella solita era aperta in mGBA):
        nove prove su nove (`prova_abilita.py` cade ancora una volta su tre) più **`prova_uscita.py`, nuova**:
        senza la maschera da Monticelli non si esce, dopo sì. Visto in gioco.
      - **«Messe nella tasca Berries»** (Jacopo): nei messaggi di quando si riceve uno strumento i nomi delle
        cinque tasche erano rimasti in inglese. Ora COCCHIE, STRUMENTI, STRUM. BASE, POKé BALL, MT e MN
        (`traduzione/tasche.txt`). In compilazione (46155892641), non visto in gioco.
      - **«Tizio è stato trasferito nel box» in inglese** (Jacopo): tradotti i messaggi del deposito
        (`traduzione/deposito.txt`): Pokémon mandato nel box dopo una cattura o un regalo, box pieno, «vuoi
        dare un soprannome», «riceve». Il PC da noi è «il deposito dei POKéMON» (la slot del bar). In
        compilazione (46156710426), non visto in gioco. **Restano di sicuro altri resti d'inglese**: si
        trovano giocando.
    - **ROM `2c143f6391` messa al posto di `pokemon-piceno.gba` (mGBA chiuso): dieci prove su dieci**, con
      tasche e deposito in italiano (non visti a schermo).
    - [x] **Lampioni del piazzale della stazione di Ascoli simmetrici** (Jacopo): ai due angoli bassi del
          piazzale, (7,14) e (18,14). In compilazione (46165334453).
    - **La corriera per Ripatransone resta libera anche prima della maschera** (Jacopo: «può andare»).
    - [x] **«Un tizio irraggiungibile a Porto d'Ascoli, Oliver non può andare sotto gli ombrelloni»** (Jacopo):
          era il bagnino Renzo (42,14), chiuso fra ombrelloni e lettini. Ora sotto la tela degli ombrelloni si
          passa (chiusa solo la fila in basso, col palo e l'ombra), a Porto d'Ascoli e a San Benedetto.
          `tools/piceno/raggiungibili.py` (nuovo) controlla in ogni zona che personaggi e cartelli abbiano
          accanto una cella raggiungibile: ora «tutti raggiungibili». Da lanciare dopo ogni ritocco alle piante.
          In compilazione (46167942110), non visto in gioco.
    - [x] **«Al limitare del mare ci sono gli alberi, mettimi delle rocce tipo scogliera»** (Jacopo, dallo
          screenshot di San Benedetto): una fila di scogli di Smeraldo lungo il bordo est di Porto d'Ascoli e
          San Benedetto, sul tratto di mare del bordo nord di San Benedetto e del bordo sud di Porto d'Ascoli.
          Il molo è due celle più corto (arriva a x=51), così dalla sua testa non si vede oltre gli scogli. A
          nord e a sud, dietro gli scogli, gli alberi del bordo si vedono ancora (non si possono togliere: il
          bordo di una mappa è uno solo per tutti i lati). Gli screenshot di Jacopo stanno in
          `OneDrive\Pictures\Screenshots 1`.
    - [x] **Riccio sulla mappa «brutto, allungato e poco definito, gli altri sono più tozzi»** (Jacopo): era il
          ritaglio rimpicciolito del foglio del 21/11. Rifatto come gli altri su uno sprite di Smeraldo (`man_5`):
          capelli a punta ossigenati, occhiali da sole, camicia rossa, calzoncini chiari. **Disegno mio.** La
          figura in lotta resta quella del foglio. **Hanno lo stesso difetto** Bro Security, DJ Piceno, Iban e
          Teo (anche loro ritagli dei fogli): da decidere se rifarli allo stesso modo. In compilazione (46169326426).
    - [x] **Saluto di fine demo** (Jacopo): dopo la Medaglia Balneare, una volta, un messaggio in dialetto che
          fa i complimenti, dice che il gioco vero è in lavorazione e ringrazia. **Scritto da me**: da far
          rileggere a un ascolano (`mappe/Jonathan_Palestra.inc`). In compilazione (46168672554).
    - `prova_ciclista.py` era fragile (lo starter cadeva in un colpo): ora nella prova l'avversario ha Attacco
      1; cinque su cinque. Una compilazione in corso viene annullata dal push successivo.

**Proposte del 21/11 mattina sulle mosse: aspettano il sì di Jacopo, niente è montato**

*Risposte di Jacopo (21/11 pomeriggio):* «Portacocchie perfetto»; Aeroattacco = Aeroassalto, sì; Battipiedi
ufficiale per Tifotto e Sciarpone, sì; il Battipiedi di Fatella e Ancella in sospeso. Sul resto non ha
ancora risposto.
- [x] Aeroassalto: nome corretto nelle sei schede (pubblicate e bozze), `species.js`/`moves.js` rigenerati.
- [x] Battipiedi: `MOSSE_PER_SPECIE` in `porta_pokedex.py` (Tifotto e Sciarpone → `STOMPING_TANTRUM`).
- [x] Montati nella ROM (commit `07fac9ad00` di `pokemon-piceno`): Aeroassalto, Battipiedi ufficiale per
      Tifotto e Sciarpone.
- [x] **Riduttore e Flagello «con lo stesso effetto dei giochi normali»** (Jacopo, 21/11 sera): Riduttore ha
      il contraccolpo del 25%, Flagello è più forte quanti meno PS restano a chi lo usa (`EFFETTI_DEL_MOTORE`).
      I numeri restano quelli della wiki. La scheda di Moro descrive ancora Flagello con la regola della
      velocità: da correggere nella wiki se la decisione resta questa. Le quattro righe diverse di
      Riduttore nelle schede restano com'erano (nel gioco vale quella di Banconio, 80/75/20).
- `Wikascolemon/gioco/`: Jacopo ha chiesto «ci interessa?». È la demo nel browser pubblicata sul sito;
  dal 16/11 si lavora sulla ROM, quindi no, a meno di voler aggiornare la demo online.

**IbanGreco e Teo Allisix (già Ivo e Teo), chiesto da Jacopo il 21/11 sera**
- [x] Sulla spiaggia della Costa: giornalisti e congressisti, parlano romano, hanno tentato l'agguato a
      Riccio, le hanno prese e sfidano Oliver **in doppio** per rifarsi (Sciapezza e Bree al 20, scelti da
      me). Sconfitti: «Forse dovevamo restà co Wercom tu Favelas...»; a riparlarci: «E mo chi li sente
      Marra e Fedez...». Con un Pokémon solo non lottano. In lotta si chiamano «GIORNALISTI IBAN E TEO»
      (il nome regge 10 lettere). Riccio in palestra ora dice «Iban e Teo».
      Script in `tools/piceno/mappe/costa.inc`, allenatore in `allenatori.py` (`SOLO_NEL_GIOCO`).
      Provato con l'emulatore: `python tools/piceno/prova_iban_teo.py`. Le battute dell'incontro sono mie.
- [x] **Sprite dedicati** (commit `75eb8fdf5a`): dai tre fogli di Jacopo (prompt in
      `schede _Pokemon/tasks/prompt_grafica_4/PROMPT.txt`). Iban pelato, a torso nudo col microfono; Teo
      con la polo rosa; in lotta i due insieme in una figura sola. Sulla mappa visti con l'emulatore
      (`emulatore/foto/iban_teo_prima.png`); **la figura in lotta non l'ho vista in gioco**, solo ritagliata:
      da guardare da Jacopo, insieme al colore della pelle di Iban sulla mappa (tira al giallo).
- [x] Provata da Jacopo la lotta con Iban e Teo (21/11 sera, dalla partita di `partita_iban_teo.py`): «è ok».
- [ ] **Da rifare gli sprite nel gioco: «sono un po' confusi»** (Jacopo, 21/11 sera). L'ha detto dopo la
      prova di Iban e Teo: intendo i loro sprite (sulla mappa e in lotta), da chiedergli se vale anche
      per altri. Servono fogli nuovi, più semplici e leggibili a 16×32 e a 64×64.
- Trovato per caso: `Wikascolemon/gioco/` non è allineata ai sorgenti della demo (mappe e allenatori
  cambiati senza rilanciare `build-gioco.mjs`), quindi `tests/build.test.mjs` fallisce. Non toccata.

*Le sei mosse che fanno solo danno.* Guardando le schede, tre non sono «senza effetto»: hanno righe
diverse da una scheda all'altra, o i numeri di un'altra mossa ufficiale.
| Mossa | Cosa dice la wiki | Proposta |
|---|---|---|
| Aeroattacco | Volante, fisico, 60, non manca mai, 20 PP (6 specie) | Sono i numeri di **Aeroassalto** (Aerial Ace, la MT40), uguali in tutto: ricondurla a quella e correggere il nome nelle schede. Aeroattacco ufficiale è un'altra mossa (140, due turni). |
| Battipiedi | Tifotto e Sciarpone: Terra, fisico, 75/100/10. Fatella e Ancella: Normale, fisico, 30/100/20 | Sono due mosse. Quella di Tifotto e Sciarpone è il **Battipiedi ufficiale** (Stomping Tantrum), uguale in tutto: ricondurla. Quella delle fate è un'altra: le serve un nome suo (resta solo danno). Oggi nel gioco tutte e quattro hanno la versione da 30. |
| Riduttore | Quattro righe diverse: Banconio 80/75/20 fisico; Soldatino stato 10 PP; Zurriò stato 100%/20 PP; Ciammarica Coleottero, stato, 95%/40 PP (i numeri di Millebave) | Da decidere scheda per scheda cosa volevano essere. Oggi nel gioco tutti hanno la versione di Banconio. Il Riduttore ufficiale è 90/85/20 col contraccolpo. |
| Flagello | Esclusiva di Moro: «la potenza aumenta quanto più l'avversario è lento di lui, fino a 150» | È la formula di **Energisfera** (Electro Ball): prendere quell'effetto, coi numeri della wiki (Acciaio, fisico, 100%, 10 PP). Si fa con una riga in `EFFETTI_DEL_MOTORE`. |
| Elettroraggio | Elettro, speciale, 60/100/20, nessuna descrizione (Faro, Repetito) | Lasciarla solo danno. L'ufficiale (130, due turni) non c'entra. |
| Marchiafuoco | Fuoco, fisico, 120/85/5, «potentissimo ma impreciso» (Bracignale) | Lasciarla solo danno: è quello che dice la scheda. |

*Le 32 righe «mosse da MT» (20 mosse diverse).* Nessuna è inventata da zero: quasi tutte sono mosse
ufficiali scritte con un nome che non è quello italiano.
| Nella wiki | È | Esito proposto |
|---|---|---|
| Raggioscuro (famiglia Soldatino) | **Geloraggio**, MT13, numeri uguali | Correggere il nome: la imparano subito |
| Assorbenergia (Vlurde) | **Gigassorbimento**, MT19, numeri uguali | Correggere il nome: la impara subito |
| Sole Cocente (Alghetta) | **Giornodisole**, MT11 (la wiki dice Normale, è Fuoco) | Correggere nome e tipo |
| Roccia Massiccia (Scoglieràx) | **Rocciotomba**, MT39 (wiki 50/95/10, ufficiale 60/95/15) | Correggere nome e numeri |
| Stoccata (Cocchia, Lu Pà) | 70/100/20 Normale: i numeri di **Facciata** (MT42) e di **Forzasegreta** (MT43) | Scegliere quale delle due |
| Bomba Acida (Totera) | **Acidobomba**, numeri uguali | Mossa del motore, ma non è una MT |
| Zanna di ghiaccio (Bracignale) | **Gelodenti**, numeri uguali | idem |
| Fuocodenti (Lupittə, Sibillupo) | **Rogodenti**, numeri uguali | idem |
| Eco Voce (Caciara, Trecaciare) | **Echeggiavoce**, numeri uguali | idem |
| Chiacchiera (Sciapezza, Saputezza) | **Schiamazzo**, numeri uguali | idem |
| Facciabuffa (Caciara) | **Visotruce**, numeri uguali | idem |
| Roccia tagliente (Bracignale) | **Pietrataglio** (wiki 10 PP, ufficiale 5) | idem, correggendo i PP |
| Palla Ferro (Sammarò) | 130/100/5 Acciaio: i numeri di **Ferrorullo** (che però fallisce senza un campo attivo) | Da decidere |
| Sfuriata (Mixaro) | Buio, speciale, 80/100/10: quasi **Neropulsar** (15 PP) | Da decidere |
| Sgambetto (Maranzino, Coperto) | Buio, fisico, 60/100/20: nessuna uguale (Furto, MT46, ha 25 PP e ruba) | Creata nuova il 16/12, solo danno |
| Coraggio (Vecciandò) | Lotta, fisico, 70/100/20: nessuna uguale (Breccia, MT31, è 75/100/15) | Da decidere |
| Ognimossa (7 specie di vigna e orto) | Normale, fisico, 50/100/20: nessuna uguale | Da decidere |
| Facilotto (Totera) | Normale, stato, 20 PP: non si capisce cosa sia | Da decidere |
| Girospada (Retrabbiə) | Acciaio, stato, 15 PP: i PP di Ferroscudo e Sganciapesi | Da decidere |

Per le sei «mossa del motore, ma non è una MT» ci sono due strade: farne MT nostre (i posti da 53 a
100 sono vuoti) o toglierle dalla tabella MT delle schede. Raccomando la prima per Gelodenti e
Rogodenti (le hanno in tre), la seconda per le altre.

**Come provo io la ROM** (dal 20/11): `python tools/piceno/prova_base.py`, `prova_lotta.py`,
`prova_rilascio.py` nel repo del gioco, con l'emulatore senza finestra (`tools/piceno/emulatore.py`).
Tutto spiegato in `pokemon-piceno/tasks/manuale_sviluppo.md`.

**Provato in gioco da Jacopo (detto il 20/11): il lavoro del 17/11 e i rilasci del 18 e del 19/11**
- [x] La scena del treno (serve una partita nuova): scossa, annuncio, discesa, Bobby alla stazione.
- [x] Spinetoli e Centobuchi, e il blocco a Castel di Lama senza la Medaglia Spirito.
- [x] Le piante di cocchie: cogliere, ripiantare, i messaggi tradotti.
- [x] Gli interni coi mobili nuovi.
- [x] Zaotto e zaotta in lotta.
- [x] **Rilascio del 18/11** (commit `b449edd3d0` di `pokemon-piceno`): *(provato da Jacopo, detto il 20/11)* il capanno dell'Oasi con dentro il
      custode che dà il **Vaso Cavedì**; perdere dopo essersi curati al Bar Centrale di Castel di Lama
      (si deve riapparire lì davanti); tabacchi e pizzeria senza fessura.

- [x] **Rilascio del 19/11** (commit `6339a6ce80`), visto solo in anteprima: *(provato da Jacopo, detto il 20/11)*
      - la **Costa**: si entra da Spinetoli (est), lungomare, gradini, spiaggia, pontile, Ristoro al Porto
        (cura), i cinque allenatori, Ivo e Teo sulla sabbia, le tre cocchie di mare in fondo al lungomare;
      - la **corriera**: autista sul piazzale della stazione di Porta Maggiore, andata a Ripatransone e ritorno;
      - **Ripatransone**: piazza, bar (cura), chiesa, tre case, le vigne con Renzo sulla salita;
      - le **piante di cocchie** sul terreno giusto (Oasi accanto al capanno, Spinetoli sotto la provinciale,
        Costa, Ripatransone) e sparite da tutte le altre zone;
      - **Hills in lotta** con lo smartphone; i nomi degli strumenti in italiano nello zaino e ai tabacchi;
      - in una partita già cominciata le piante nuove possono risultare vuote o con la bacca vecchia finché
        non si ripiantano (lo stato sta nel salvataggio).

- [x] **Secondo rilascio del 19/11** (commit `f985a3753c`), dopo la prova di Jacopo. Da riprovare: *(provato da Jacopo, detto il 20/11)*
      - il **DJ** della Costa ora si vede (aveva uno sprite che esiste solo nel motore di Rosso Fuoco: era
        invisibile e bloccava il gioco; `porta_mappa.py` adesso si ferma se uno sprite non esiste);
      - **Castel di Lama**: senza medaglia Bobby ferma sulla strada per Spinetoli e non si aggira più
        dall'erba (le soglie erano una colonna troppo indietro); con la medaglia Bobby non c'è più;
      - le **piante di cocchie** coi colori giusti (prendevano le tavolozze di Oliver, Bobby, Steven ed
        Elena: `personaggi.py` metteva i nostri in testa alla tabella, ora in fondo);
      - la **Costa col mare a est**: provinciale da Spinetoli, lungomare nord-sud, spiaggia e pontile a est;
      - gli **interni dei tre capannoni** (Percorso 1, Spinetoli, Centobuchi) col contadino che regala
        Noci, Mandorle, Latte Mumu; la **chiesa di Maltignano**;
      - i **saltelli** a Maltignano: nei due varchi della salita si salta giù, in salita non si passa;
      - gli **strumenti a terra**: 14 Poké Ball in 13 zone (`tools/piceno/strumenti_mappa.json`).

- [x] **Terzo rilascio del 19/11** (commit `72b96e5adc`), da provare: *(provato da Jacopo, detto il 20/11)*
      - **Box**: le icone delle nostre 149 specie erano troppo grandi (30 pixel), ora stanno in 22 come le ufficiali;
      - **chalet**: i quattro stabilimenti della Costa hanno l'interno (`interno_chalet`), il barista vende
        Acqua Fresca, Gassosa e Lemonsucco;
      - **giorno e notte**: l'orologio resta, la tinta della mappa è spenta (`OW_ENABLE_DNS FALSE`; Jacopo:
        «non funziona ancora bene a livello visivo»).

- [x] **Quarto rilascio del 19/11** (commit `c2b2e46fd0`), da provare: *(provato da Jacopo, detto il 20/11)*
      - il **Jonathan**, a nord della Costa: il lungomare prosegue dritto, parcheggio, biglietteria, spiaggia;
      - **Nando** nel vialetto fra le siepi davanti alla discoteca (terza sfida);
      - la **discoteca-palestra**: i tre Bro della Security accanto ai varchi, Riccio in fondo, la
        **Medaglia Balneare**; lo chalet «Bagni Jonathan»;
      - nella Costa il DJ Mauri e il cartello del Jonathan ora sono in cima al lungomare.
      - le **figure in lotta dai fogli di Jacopo**: Hills con lo smartphone, il Bro della Security, il DJ, Riccio
        (`tools/piceno/ritaglia_figura.py`, sorgenti in `tools/piceno/fogli/sorgenti/`).
      Provvisori: gli sprite sulla mappa di Riccio, dei Bro e del DJ (di
      Smeraldo), la MT Idrogetto (non c'è lo strumento MT).

- [x] **Rilascio del 20/11** (commit `e79f49548b`), dopo la seconda prova di Jacopo *(provato da Jacopo il 20/11: tutto a posto)*:
      - **perdere una lotta** dopo essersi curati in un nostro bar (Costa, Ripatransone, Castel di Lama...): si
        deve riapparire davanti al bar, non in una mappa a caso. Causa: le tabelle della ripartenza del motore
        finiscono all'ultima voce con «respawn_npc», e le nostre stavano dopo. Era questo anche il blocco
        dopo il DJ del 19/11 (lo sprite sbagliato lo rendeva solo invisibile);
      - **arrivare a Porta Maggiore da nord**: chiesa e stazione devono vedersi bene. Gli edifici stanno ora ad
        almeno 7 celle da ogni lato collegato (prima 5 sopra e sotto) e `porta_mappa.py` avvisa;
      - i **capannoni** con balle di fieno, cassette, sacchi e botti; le due **palazzine della Costa** con l'interno;
      - il **bigliettaio** dentro la stazione: era coperto dal gabbiotto, ora sta accanto; l'autista sta di
        fianco alla corriera;
      - **Oliver di spalle in lotta** (dal foglio di Jacopo) al posto di Brendan. I quattro fotogrammi del
        lancio sono uguali: per l'animazione servono altri tre disegni. Sulla scheda allenatore e nel
        menu la figura di fronte è ancora quella di Brendan.

**Segnalato da Jacopo il 20/11 dopo la prova: corretto nella ROM del 20/11 sera (commit `ce44c4bfec`)**
- [x] **Niente esperienza se l'ultimo Pokémon dell'avversario cade per il veleno** (Zaotto Dino, Ciclista
      Renzo). Era del motore: a esito deciso la fine del turno saltava il passo che dà l'esperienza
      (`src/battle_end_turn.c`). Vale anche per scottatura e simili. Provato con l'emulatore: 135 → 198
      punti, come con un colpo normale.
- [x] **Riposo non funzionava**: era una mossa nostra (10 PP, la ufficiale ne ha 5) rimasta senza effetto.
      Ora ha l'effetto di Rest (`EFFETTI_DEL_MOTORE` in `porta_pokedex.py`). Provato con l'emulatore:
      «Basilino dorme e recupera i PS!», PS pieni.
- [ ] Da riprovare in gioco da Jacopo: le due correzioni qui sopra.
- [x] Le sette mosse nella stessa condizione di Riposo hanno ora l'effetto della ufficiale (Jacopo, 20/11):
      Baratto (Skill Swap), Cuordileone (Work Up), Fangata (Mud Sport), Fortuncanto (Lucky Chant), Precedenza
      (Me First), Rancore (Grudge), Schizzo (Sketch). I numeri restano quelli della wiki. Provata con
      l'emulatore solo Cuordileone (alza Attacco e Att. Sp.).
- [ ] Restano senza l'effetto speciale, da guardare una per una con Jacopo: Aeroattacco, Elettroraggio,
      Flagello, Marchiafuoco, Riduttore, Battipiedi (fanno solo danno). E le 83 mosse nuove senza effetto.

**Rilascio del 21/11 (commit `b7fb2f9792` di `pokemon-piceno`), da provare da Jacopo**
- [ ] Le sette mosse qui sopra, in lotta.
- [x] **«Fuga» di Tifotto è Fugafacile** (`ABILITY_RUN_AWAY`): fatto in `porta_pokedex.py`. Da provare: Tifotto
      scappa sempre dai selvatici.
- [ ] **MT51 Velenospina** da Hills e **MT52 Idrogetto** da Riccio, appena battuti; chi ha già la medaglia
      la riceve riparlandogli. Le due battute («Tè, pìjate pure questa. Dentro ce sta...») sono mie: da
      rileggere. NON provato con l'emulatore il momento della consegna.
- [x] **Mosse da MT per specie**: dalla tabella «Tramite MT/DT» di ogni scheda della wiki. Valgono solo
      quelle che sono una MT del gioco (le 50 di Smeraldo più le nostre due). Velenospina va anche a tre
      Pokémon di tipo Veleno scelti a caso (Spesurde, Mucillax, Sparpagghjò), oltre a chi la impara per
      livello (Peccio, Peccionara, Pozza) e a Vecciando che la ha nella wiki. Idrogetto: solo chi la impara
      per livello (Tuffito, Brasero, Compadrone, Cavedì, Cavedone). Letto dalla ROM con l'emulatore.
- [ ] 32 mosse delle tabelle MT della wiki non esistono nel gioco (Raggioscuro, Sgambetto, Ognimossa,
      Fuocodenti, Stoccata, Chiacchiera...): elenco in `tools/piceno/rapporto.txt`, «mosse da MT».
- [x] **Fogli di grafica** (21/11): Jacopo ha fatto i dodici fogli coi prompt di
      `schede _Pokemon/tasks/prompt_grafica/`; ritagliati da `tools/piceno/ritaglia_fogli.py` e montati
      (ROM del commit `9557a0e7a6`):
      - Oliver di spalle coi quattro fotogrammi del lancio, Oliver di fronte al posto di Brendan (scheda
        allenatore e menu);
      - otto figure in lotta: contadino, zaotto, zaotta, ascolano, ciclista, bagnino, turista, pescatore;
      - Riccio, Bro della Security e DJ sulla mappa (prima erano personaggi di Smeraldo);
      - le 17 icone delle cocchie nello zaino e la pianta di cocchie (una per tutte: alberello, fiorita,
        coi frutti; terra e germoglio restano quelli di Smeraldo);
      - sprite fronte e retro di Basilino, Puledrotto, Tuffito, Tifotto (e le loro icone).
      Visto in gioco con l'emulatore: Oliver che lancia, Basilino di spalle, Puledrotto, i Bro in palestra,
      il DJ sulla Costa, le piante all'Oasi, la Mandorla nello zaino (`emulatore/foto/grafica_in_gioco.png`).
      **Da guardare da Jacopo**: la scheda allenatore, le otto figure in lotta, Riccio, Tuffito e Tifotto;
      i personaggi dai fogli sono più magri di quelli di Smeraldo.
- [ ] Grafica ancora da fare: sprite degli altri Pokémon, la figura della turista donna (usa ancora la
      Pokéfan di Smeraldo), terreno/alberi/acqua.
- [ ] `prova_lotta.py` è fallita una volta su cinque il 21/11 senza motivo trovato (il controllo
      dell'esperienza dopo un colpo normale): da tenere d'occhio.

**Secondo rilascio del 21/11 (commit `bb77b297cc` di `pokemon-piceno`), da provare da Jacopo**
- [x] **La mappa della città nel gioco** (chiesto da Jacopo il 21/11): è la **Mappa Città** (`ITEM_TOWN_MAP`,
      c'era già nel motore), fra gli strumenti base; apre la cartina del Piceno col punto dove si è. La
      dà il **capotreno** sul treno all'arrivo (partita nuova) e il **bigliettaio** in stazione a chi ha
      già una partita (`FLAG_UNUSED_0x02A`). Tradotti «OLIVER guarda da vicino la mappa del PICENO» e
      l'etichetta PICENO (era HOENN, anche nel Pokédex). Visto con l'emulatore. Le battute di capotreno
      e bigliettaio sono mie. Sulla cartina la testina è ancora quella di Brendan.
- [x] **Idrogetto da MT** anche alle famiglie di Soldatino (Batterino, Dehor) e di Bagnetto (Coperto, Mixaro),
      scelte da me su richiesta di Jacopo. Letto dalla ROM.
- [x] **Sprite fronte e retro di altri dodici Pokémon** dai fogli di Jacopo (prompt in
      `schede _Pokemon/tasks/prompt_grafica_2/`): Banconio, Zanzì, Zanzarax, Pef'na, Tamburino, Anicino,
      Pito, Ciucì, Sorcì, Cavedì, Soldatino, Totera, con le loro icone. Con quelli del primo giro sono 16
      su 149. Visti solo in anteprima, non in lotta.

**Documentazione (20/11)**
- [x] Presentazione rifatta: `Presentazione Pokemon Piceno - 20 novembre.pdf` nella radice di Wikascolemon;
      si rigenera con `python tools/piceno/presentazione.py` nel repo del gioco e si stampa con Edge.
- [x] Guida al gioco con la tabella degli incontri: `Guida a Pokemon Piceno.pdf` (radice di Wikascolemon),
      scritta dai dati del gioco da `tools/piceno/documenta.py`.
- [x] Manuale per chi ci lavora: `pokemon-piceno/tasks/manuale_sviluppo.md`.
- [x] Provare il gioco da qui (20/11): `python tools/piceno/emulatore.py` nel repo del gioco, il motore di
      mGBA in versione libretro pilotato da Python (tasti, attese, schermate, stati; istruzioni nel manuale).
      La compilazione consegna anche `pokeemerald.sym` (da copiare su `pokemon-piceno.sym`): con quello
      l'emulatore legge dalla memoria mappa, casella, squadra.
- [x] Prova di base (20/11): `python tools/piceno/prova_base.py`, 3 secondi. Partita nuova, scena del treno,
      discesa a Porta Maggiore, saluto di Bobby, starter, lotta con Nando fino in fondo. Sulla ROM del 20/11
      passa. Premendo solo A la lotta si perde, e si riappare davanti al bar di Porta Maggiore.
- [x] Prove del rilascio del 20/11 con l'emulatore (`python tools/piceno/prova_rilascio.py`, 35 secondi),
      **tutte passate**: persa una lotta si riappare davanti a chi ha curato in tutte e nove le zone
      (Monticelli con l'ospedale, Campo Parignano, Maltignano, Castel di Lama, Spinetoli, Costa, Porta
      Maggiore, Centro Storico, Ripatransone); il bigliettaio in stazione si raggiunge e risponde; la
      corriera va a Ripatransone e torna. Restano a Jacopo, a occhio: Porta Maggiore da nord, capannoni e
      palazzine, Oliver di spalle. Non provato: il bar di Monticelli.
- [x] I salvataggi vecchi si rompono a ogni ROM nuova (scoperto il 20/11): quello di Jacopo del 19/11,
      fatto a Marino del Tronto, con la ROM del 20/11 mostra la mappa a pezzi e si cammina attraverso i
      muri. La partita ricorda il numero della pianta e l'ordine in `layouts.json` cambia a ogni
      generazione. **Jacopo (20/11): non tenere fermo l'ordine, resta così.**

**Fogli**
- [x] Hills, Bro della Security, DJ e Riccio in lotta: arrivati il 19/11 e montati.
- [x] Icone delle cocchie: per ora non serve un'immagine apposta (Jacopo, 19/11).

**Chiesto da Jacopo il 19/11 sera e ancora aperto**
- [x] Altri strumenti in mappa e altri personaggi che ne regalano: fatto il 25/11 (punto 6 in cima), a giudizio mio.
- [x] Regola della ripartenza: si riparte dall'ultimo posto che ha curato (è già così).

**Decisioni che aspettano Jacopo**
- [ ] Approvare la proposta di Giulio sulle 120 abilità (`pokemon-piceno/tasks/abilita_proposte.md`, 5 decisioni aperte).
- [x] Abbinamento cocchia → effetto: va bene così (Jacopo, 18/11).
- [x] Il nome dell'annaffiatoio: **Vaso Cavedì** confermato «per ora» (Jacopo, 19/11). L'icona è ancora quella di Wailmer.
- [x] «CAMPEGGIAT.» è diventato **«ASCOLANO»** (Jacopo, 18/11): la classe di Gino (Monticelli) e Marco (Oasi).
- [x] Le altre classi degli allenatori: per ora non si rinominano (Jacopo, 19/11). Con la Costa sono entrate
      tre classi nuove, tradotte come nella demo: BAGNINO, TURISTA, DJ.
- [ ] Togliere Hoenn (passo 6): **analisi fatta il 19/11, `tasks/analisi_hoenn.pdf`**. Proposta: non toglierla
      adesso (5,8 MB liberi su 32, 635 riferimenti di script da sistemare, aggiornamenti del motore più
      difficili per sempre); sistemare Vola, la ripartenza di riserva e un secondo gruppo di mappe (il
      nostro è a 66 su 127). **Aspetta la decisione di Jacopo.**

**Piccole cose lasciate aperte**
- [x] MT Velenospina (fatto il 21/11, vedi sopra). Prima: Hills non la dà. Non basta aggiungere lo strumento: nessuna delle nostre specie ha
      l'elenco delle mosse da MT (in `piceno_families.h` non c'è), quindi non la imparerebbe nessuno.
      Va con il lavoro sul motore di lotta (Giulio).
- [x] Punto di ripartenza a Castel di Lama (18/11): chi cura fissa il punto della sua zona, se la zona ha
      «ritorno» in `mappe/<id>.json`. Ce l'hanno tutte le zone con un bar o l'ospedale (commit `d993275df6`).
- [x] L'annaffiatoio lo dà il custode nel capanno dell'Oasi (18/11; stanza `interno_capanno` in
      `stanze.json`, script in `mappe/Oasi_Capanno.inc`, battute mie in italiano).
- [x] «CAMPEGGIAT.» è diventato «ASCOLANO»; le gemelle restano «NICE-DICE» per ora (Jacopo, 18/11).
- [ ] Le righe tradotte più lunghe dell'originale, da guardare a schermo (`python tools/piceno/traduci.py --avvisi`).
      25/11: sono 18; menu, zaino e salvataggio ci stanno. Restano da vedere quelle dei messaggi di lotta.
- [x] Fessure di cassa e bancone delle pizze chiuse (18/11: ora sono larghi 32 pixel).
- [x] Tappeto davanti al divano nelle case (18/11 sera, con «_cambi» in `stanze.json`).
- [x] Battute scritte da me (treno, capotreno, cartelli, medaglia): vanno bene (Jacopo, 18/11).

**Chiesto da Jacopo il 18/11**
- [x] **Box nei bar** (18/11 sera, commit `ae88d34874`): in ogni bar c'è una **slot** (idea di Jacopo), disegnata
      da me in `mobili.py` «per ora»; le si parla da sotto e apre il deposito di Smeraldo. Messaggio adattato
      («infila una moneta nella slot»). In `stanze.json`: «_arredi» = mobili che la demo non ha, «_cambi» =
      ritocchi alle stanze della demo. **Da provare in gioco**: depositare e ritirare, e uscire dal deposito.
- [x] **Hills in lotta** (19/11): «un tizio che sbraita davanti a uno smartphone» (Jacopo). È il rocker di
      Rosso Fuoco ritoccato in `figure.py`: via fulmini e cavi, telefono in mano, capelli viola. Resta una
      figura ufficiale ritoccata: per una disegnata da zero serve un foglio di Jacopo.
- [ ] **Rifare un po' di sprite dei Pokémon dell'inizio** (quelli che si incontrano fino alla prima medaglia).
      Da decidere quali e come (fogli di Jacopo in ChatGPT, poi li ritaglio io).

**Grafica**
- [x] Piante di cocchie che «si vedono male» (Jacopo, 19/11): il terreno soffice era un blocco che nei nostri
      set non c'è, sotto la pianta usciva un pezzo di edificio. Corretto (`edifici.py` ne mette una copia in
      ogni set). Ora sono **poche e in campagna**: le dice la pianta della zona («cocchie»), 11 in tutto
      (Oasi 3, Spinetoli 3, Costa 3 di mare, Ripatransone 2). Il Riccio di mare aspetta il Jonathan.
- [ ] Le piante e le icone delle cocchie hanno ancora il disegno delle bacche di Hoenn (la noce cresce sulla
      pianta della Baccarancia).
- [ ] Figure in lotta degli altri allenatori. Il contadino usa la figura dell'escursionista di Hoenn: nel file
      il cappello è color sabbia e il gilet verde, e cappello, zaino e pantaloni hanno le stesse tinte. Da
      capire con Jacopo cosa cambiare (18/11: non toccato).
- [ ] Terreno, alberi e acqua sono di Hoenn; edifici dipinti da codice. Fogli di Jacopo in ChatGPT quando vuole.

**Traduzione**
- [x] Strumenti in italiano, secondo giro (21/11, commit `1b5fb2a8fc` e seguente): **794 più le 17 cocchie su 872**.
      Entrati megapietre, cristalli Z, le bacche che non sono cocchie, posta, strumenti chiave di Hoenn e
      Kanto, ottava e nona generazione, e le MT/MN (ora «MT01»... «MN08», come le chiama il menu). Nomi
      ufficiali da PokeAPI (`item_names.csv`) e dalla Pokémon Central Wiki; descrizioni mie. Restano in
      inglese 14 strumenti di cui non ho trovato il nome ufficiale (Berserk Gene, Fresh-Start Mochi,
      Jubilife Muffin, i tre Remedy, i quattro Aux, Choice Dumpling, Swap Snack, Twice-Spiced Radish,
      Pokéshi Doll) e le MT vuote 53-100. «Portacocchie» (il Berry Pouch) confermato da Jacopo il 21/11.
- [x] Primo giro: **326 su circa 870** al 19/11 (tutte le Ball, cure, vitamine, strumenti X, pietre
      e strumenti evolutivi, quasi tutti quelli da tenere, fossili, oggetti di valore, canne e bici). Fuori:
      megapietre e cristalli Z, strumenti di ottava e nona generazione dal nome incerto, quelli della trama
      di Hoenn, la posta. Da rileggere: «Attacco Sp. X»/«Difesa Sp. X» e il Condividi Esp. (descritto come
      strumento da tenere, com'è configurato ora). I primi 27 (Ball, pozioni, cure di stato,
      eteri, repellenti, Fune di Fuga, Caramella Rara, Vaso Cavedì) con `tools/piceno/strumenti.py` (commit
      `96a28d6a9d`), che riscrive la voce intera: nome, plurale, descrizione. Gli altri ~850 restano in inglese e
      si aggiungono alla tabella man mano che entrano nel gioco. **Non usare `traduci.py` per le descrizioni**:
      sostituisce una riga ovunque compaia (la Poké Ball era rimasta «Per annaffiare / catching wild»).
- [ ] Testi delle mappe di Hoenn.
- [x] Prefissi in lotta «Nemico X» / «Selvatico X» senza articolo: Jacopo il 18/11 ha detto di lasciarli così.
- [ ] Dialetto: rilettura di un parlante sul foglio di Giulio (`pokemon-piceno/tasks/battute_da_rileggere.md`).

**Motore di lotta (lo sta seguendo Giulio)**
- [x] **«Fuga» di Tifotto = Fugafacile** (Jacopo, 20/11; fatto il 21/11): l'abilità è analoga a quella dei giochi esistenti
      (Run Away, `ABILITY_RUN_AWAY`), quindi va ricondotta a quella e non creata nuova. Da riportare nella
      tabella degli alias di `porta_pokedex.py` e nella proposta di Giulio (`pokemon-piceno/tasks/abilita_proposte.md`).
- [ ] Le 120 abilità senza effetto, le ~85 mosse con effetti particolari, le evoluzioni rimaste fuori, Iperfuria.
- [ ] Le mosse scelte a mano nella demo non sono portate: è **un solo allenatore** (Renzo il ciclista a Borgo
      Chiaro, Puledrotto con Azione e Braciere). Bilanciamento mai guardato.

**Zone ancora da portare**
- [x] Costa e Ripatransone con la corriera (19/11). Costa 60×60 (rifatta la sera col mare a est), set
      `piceno_costa`, carta delle zone 380,−11, cartina 19,7; Ripatransone 50×38, set `piceno_ripa`, cartina 18,5, non confina con niente.
- [x] Jonathan e la seconda palestra (19/11): a NORD della Costa (Jacopo), 60×40, set `piceno_jonathan`,
      carta delle zone 380,−51, cartina 19,6. A nord del Jonathan il lungomare per ora finisce.

---


**La ROM è una sola:** `pokemon-piceno.gba` nella cartella del repo `pokemon-piceno` (ignorata da git).
Si aggiorna sempre quel file; se mGBA lo tiene aperto non si può sovrascrivere, quindi va chiuso prima.
Le porte si aprono (provato da Jacopo il 17/11).

**Fatto il 17/11 pomeriggio (commit `33fe494659` e `af4e913216` di `pokemon-piceno`) — DA PROVARE in gioco**
Jacopo ha chiesto i passi 4 e 5, Spinetoli e Centobuchi, zaotto/zaotta e le cocchie (messe «un po' in
giro, possibilmente ai bordi delle aree»). Il passo 6 (togliere Hoenn) vuole prima un'analisi a parte.
- **Passo 4, la scena del treno.** La partita nuova comincia nel vagone (`PortaMaggiore_Treno`, una
  «stanza in più» della pianta): il vagone trema, il treno frena, l'altoparlante annuncia Ascoli, si
  scende dalla porta e si esce davanti alla stazione, dove Bobby viene incontro col saluto della demo
  e poi aspetta al bar. `VAR_UNUSED_0x404E` conta i passi (0 in treno, 1 sceso, 2 salutato);
  `FLAG_UNUSED_0x022` nasconde il Bobby della stazione. I suoni sono quelli del camion di Smeraldo.
  **Si vede solo con una partita nuova.** Battute mie da rivedere: l'annuncio («Dlin dlon! Stazione di
  ASCOLI PICENO. Fine della corsa. Si prega di scendere.») e il capotreno.
- **Passo 5, interni.** I 44 mobili sono ridisegnati in codice col kit (`tools/piceno/mobili.py`),
  alla stessa misura dei ritagli della demo; le piante sono verdi. Tutti usano le stesse 15 tinte: le
  stanze sono a filo dei 15 colori, aggiungere una tinta vuol dire toglierne un'altra. Sbavature
  note: 1 pixel di fessura fra cassa e bancone ai tabacchi e fra i due banconi della pizzeria; il
  tappeto dietro il divano si legge male.
- **Spinetoli e Centobuchi** (60×40, set `piceno_campagna` più il bar): la provinciale con la rotonda,
  Bar dello Sport e due case coloniche con interno, due capannoni, i campi. Quattro allenatori sulle
  strade bianche (Learco, Dante, Renzo, le gemelle «NICE-DICE»: il motore regge 10 lettere). Da
  Castel di Lama **non si passa senza la Medaglia Spirito**. A est la strada per la Costa è chiusa.
  Carta delle zone: 320,0. Cartina: casella 18,7 («SPINETOLI»).
- **Zaotto e zaotta**: fatto (`classi.txt` e `src/battle_main.c`).
- **Cocchie**: fatto. `tools/piceno/cocchie.py` rinomina 17 bacche (nome, plurale, descrizione) e ne
  tiene l'effetto. L'abbinamento l'ho scelto io, **da rivedere**: Noce = Baccarancia (10 PS),
  Castagna = Baccacedro (PS), Pistacchio = paralisi, Nocciola = sonno, Mandorla = veleno,
  Cocco = scottatura, Ghianda = gelo, Pinolo = PP, Lupino = confusione, Uovo = tutti gli stati,
  Granchio = Attacco, Cozza = Difesa, Lumaca = Velocità, Riccio di mare = Att. Sp., Vongola = Dif. Sp.,
  Bruscolino = brutti colpi, Arachide = una statistica a caso. «Bacca/Bacche» è «Cocchia/Cocchie»
  in menu e lotta. In giro: due o tre per zona (27 in tutto), ai bordi, sull'erba.
  **Si colgono dalle PIANTE, come le bacche di Smeraldo** (chiesto da Jacopo il 17/11 sera, commit
  `eb24b09c89`, ROM delle 19:17): terreno soffice, crescono, si colgono, si ripiantano, si annaffiano.
  I numeri degli alberi sono presi in prestito da quelli di Hoenn (dove si può, uno che in Hoenn ha
  la stessa bacca); posto e albero stanno in `tools/piceno/cocchie.json`, e cosa c'è piantato in una
  partita nuova lo scrive `cocchie.py` in `data/scripts/new_game.inc`. Messaggi delle piante
  tradotti (`traduzione/alberi.txt`). Per ora solo quelle «di terra»: granchio, cozza, vongola e
  riccio aspettano la Costa.
  Da fare o da guardare: **la pianta e l'icona sono ancora quelle della bacca di Hoenn** (la noce
  cresce sulla pianta della Baccarancia); in una partita cominciata prima di oggi quattro piante
  (le due «Uovo» e due «Castagna») hanno ancora la bacca di Hoenn finché non si ripiantano; nessuno
  dà ancora il Vaso Wailmer; le altre bacche restano nel motore ma non si trovano.
- **Numeri degli allenatori** (correzione, Jacopo aveva ragione): nel motore gli allenatori di Hoenn
  sono 855. `allenatori.py` prende in prestito solo le 53 reclute (27 usate): finite quelle basta
  allargare l'elenco. Togliere Hoenn non serve per questo.

**Fatto il 17/11 mattina (commit `2e5c76e9a7` di `pokemon-piceno`) — giocato da Jacopo fino alla medaglia: «stupendo», le scritte stanno nella finestra**
- **Passo 1, strada fino alla prima palestra.** Maltignano (50×44, set `piceno_campo`): si entra
  dall'Oasi in basso a ovest, tornanti fino al paese in cima (chiesa, Bar della Salita con interno),
  discesa a est; fra i tornanti alberi, con due varchi d'erba alta per tagliare. Allenatori Renzo,
  Dino, Osvaldo; **Nando** aspetta sulla discesa (tre celle della strada lo fanno partire, battuto se
  ne va: `FLAG_UNUSED_0x021`). Castel di Lama (60×46, set nuovo `piceno_lama`): piazza della Fontana,
  Bar Centrale, tabacchi, quattro case con interno, campo sportivo, e il **Free Spirit**. A est la
  strada per Spinetoli finisce contro gli alberi. Interno della palestra (`interno_palestra`, scritto
  da noi in `tools/piceno/mappe/stanze.json`): i banconi dell'ex bar fanno il percorso, Cencio e
  Miriam ai due varchi, **Hills** in fondo dà la Medaglia Spirito (`FLAG_BADGE01_GET`).
  Carta delle zone: Maltignano 210,−12 · Castel di Lama 260,−6. Cartina: caselle 16,7 e 17,7.
- **Passo 2, sprite.** Bobby: il grembiule parte dalla vita, fra barba e grembiule resta la maglia.
  Nando e Hills hanno sprite propri (basi `boy_3` e `psychic_m`) e **figura in lotta propria**:
  `tools/piceno/figure.py` ricolora una figura ufficiale (Nando da `cooltrainer_m`, Hills da
  `guitarist`, il pescatore in giallo). Le altre figure in lotta restano quelle di Hoenn.
- **Passo 3, italiano.** `tools/piceno/traduci.py` applica ai sorgenti le coppie di
  `tools/piceno/traduzione/*.txt` (2.147 stringhe: menu, lotta, zaino, squadra, salvataggio, cura,
  Pokédex, nature, tipi, classi). Rilanciabile dopo un aggiornamento dell'expansion: dice cosa non
  trova più. Classi: RAGAZZINO, RAGAZZINA, PESCATORE, BIRDWATCHER, CAMPEGGIAT. (il motore regge 12
  lettere), CONTADINO, CICLISTA, GEMELLE, CAPOPALESTRA, RIVALE (quest'ultima scritta a mano in
  `src/battle_main.c`).
- **T dei tabacchi** rifatta sulla foto di Jacopo: cartello verticale blu col bordo chiaro, T larga,
  riquadro del numero di rivendita, le tre righe di scritta come tratti.

**Rimasto fuori o da rivedere (17/11)**
- La **MT Velenospina** che l'assistente della palestra dà nella demo: la mossa c'è, lo strumento MT no.
- Dopo una sconfitta si riparte sempre da Porta Maggiore: Castel di Lama non ha ancora il suo punto.
- Traduzione: **non tradotti** nomi e descrizioni degli strumenti, i testi delle mappe di Hoenn, il
  discorso di Birch (saltato). Prefissi in lotta: «Nemico X» / «Selvatico X» senza articolo (il
  motore mette il prefisso prima del nome). 26 righe sono più lunghe dell'originale e vanno guardate
  a schermo (`python tools/piceno/traduci.py --avvisi`): «NUOVA PARTITA», «STRUMENTI», il messaggio
  di salvataggio. Scelte dei traduttori da confermare: BIMBO/BIMBA per la scelta del sesso, «Liv.»,
  WALLY → LINO, virgolette tolte.
- Battute nuove scritte da me: «NANDO: Che guardi? Passa, passa...», «HILLS: La medaglia ce l'hai.
  Mo' vedi d'usalla bene.», il messaggio della medaglia, il cartello «Spinetoli - strada chiusa».
- Le figure in lotta del contadino e degli altri sono ancora quelle di Hoenn (il contadino in lotta
  ha il cappello verde, sulla mappa di paglia).
- «CAMPEGGIAT.» è abbreviato perché il motore regge 12 lettere per il nome di una classe
  (`u8 name[13]` in `include/data.h`): o si allarga il campo, o si sceglie un nome più corto.
- La sala della palestra è 15×14, più piccola di quella della demo (24×20).
- Nell'insegna dei tabacchi le tre righe di scritta sono tratti bianchi: a quella misura le lettere non ci stanno.
- Niente di tutto il lavoro del 17/11 è stato provato in gioco da me: solo anteprime e compilazione.
  Jacopo, il 17/11, a ROM ricevuta: «semplicemente stupendo».

**Chiesto da Jacopo il 17/11: cambiare i nomi delle classi degli allenatori (zaotto e zaotta FATTI nel pomeriggio)**
- bullo/ragazzino diventa **«ZAOTTO»**, ragazzina diventa **«ZAOTTA»**. Oggi sono RAGAZZINO e RAGAZZINA:
  si cambiano in `tools/piceno/traduzione/classi.txt` (righe YOUNGSTER e LASS) e si rilancia
  `python tools/piceno/traduci.py`; attenzione che lo strumento cerca l'originale inglese, quindi nel
  sorgente (`src/battle_main.c`) va prima rimesso YOUNGSTER/LASS o cambiato a mano.
  Jacopo ha parlato di «tipologia personaggi»: probabile che voglia rivedere anche le altre classi.

**Deciso da Jacopo il 17/11: la musica di Hoenn resta.** «Togliere Hoenn» (passo 6) vuol dire mappe,
allenatori e schermata di Vola, non le musiche: quelle si tengono e si riusano nelle nostre zone.

**Chiesto da Jacopo il 17/11: le bacche diventano «COCCHIE» (FATTO nel pomeriggio, vedi in cima)**
- «Cocchia» è una parola nostra: il guscio, la buccia. Nel gioco le bacche si chiamano cocchie e
  sono al massimo una quindicina (oggi il motore ne ha una settantina).
- L'elenco da cui prenderle è il preset «Cocchie» di TierForge (https://g95g95.github.io/tierforge/,
  39 voci: frutta secca, frutta con la buccia, «il resto»), **tolte quelle esotiche**.
- **Scelte da Jacopo il 17/11 (10):** Noce, Nocciola, Mandorla, Pinolo, Castagna, Pistacchio,
  Arachide, Uovo, Granchio, Cocco. Il criterio è il **guscio duro**, non la buccia: per questo la
  mia prima proposta con la frutta (arance, mele, meloni) è caduta, e ci stanno anche cose che non
  sono frutti (uovo, granchio).
- **Aggiunte da Jacopo il 17/11 (7):** Lumaca, Cozza, Vongola, Riccio di mare, Bruscolino, Lupino,
  Ghianda. **L'elenco è chiuso a 17** («vanno bene»). Restano fuori, fra le mie idee: Pigna, Fava,
  Carruba, Tartaruga.
- Le cocchie **prendono gli effetti delle bacche** (detto da Jacopo): non sono strumenti nuovi, ogni
  cocchia sostituisce una bacca e ne eredita l'effetto.
- Da decidere quando si fa: quale bacca va a quale cocchia (17 effetti da scegliere fra una
  settantina: cura dei PS, degli stati, dei PP...) e cosa succede alle bacche che restano fuori.

**Difetto pagato il 16/11:** dopo aver ridipinto gli edifici nessuna porta si apriva (i muri avevano
un pixel trasparente ai lati e `edifici.py` prendeva gli edifici per arredi). Ora `edifici.py` si
ferma se la porta di un edificio non è una soglia. Controllare che una porta sia raggiungibile non
basta: va controllato anche il comportamento del blocco.

**Prossimi passi, nell'ordine proposto a Jacopo il 16/11 (1-3 fatti il 17/11, gli altri non ancora scelti)**
4. e 5. fatti il 17/11 pomeriggio (scena del treno, interni).
6. Togliere Hoenn: schermata di Vola, mappe e allenatori di Hoenn. **Prima serve un'analisi più
   approfondita** (detto da Jacopo il 17/11); la musica resta.
7. Le cose messe da parte: Iperfuria, le 120 abilità senza effetto, le 38 mosse con numeri diversi
   dalle ufficiali, le ~85 mosse con effetti particolari, le 17 evoluzioni speciali lasciate fuori.
8. Le altre zone della demo: Costa, Jonathan, Ripatransone (Spinetoli e Centobuchi fatta il 17/11).

**In una giornata si è passati dalla demo nel browser alla ROM hack vera.** Decisione di Jacopo del
16/11: si lavora direttamente sul motore (`pokeemerald-expansion`); alla demo non si aggiungono più
funzioni, resta come banco di prova e come sorgente dei dati.

**Dove sta tutto**
- Repository privato: https://github.com/JacopoCiccoianni/pokemon-piceno (ramo `master`; Giulio,
  `g95g95`, invitato il 16/11 con permesso di scrittura: deve ancora accettare).
- Copia locale: `C:\Users\39329\Desktop\Coding\pokemon-piceno` (remoto `upstream` = expansion, `origin` = il nostro).
- ROM dell'ultima compilazione: `C:\Users\39329\Desktop\Coding\pokemon-piceno\pokeemerald.gba` (ignorata da git).
- mGBA 0.10.5: `C:\Program Files\mGBA\mGBA.exe`. Tasti: frecce, X = A, Z = B, Invio = Start.
- Porymap 6.3.1: `%LOCALAPPDATA%\Programs\porymap\porymap.exe` (mappa nel gruppo `gMapGroup_Piceno`).
- Strumenti nostri, tutti in `tools/piceno/` del repo: `porta_pokedex.py` (specie, mosse, abilità),
  `hoenn_provvisoria.py` (selvatici e rivale in Hoenn), `edifici.py` (scrive il set di tessere
  nostro, `gTileset_Piceno`: edifici e arredi), `porta_mappa.py` (mappa dalla demo, o dalla pianta
  disegnata a mano in `mappe/<id>_pianta.json`), `disegna_mappa.py` (mappa → PNG), `rapporto.txt`
  (tutto ciò che resta provvisorio nel Pokédex).

**Come si lavora:** modifica in locale, push, GitHub Actions compila (6-9 minuti), si scarica la ROM
con `gh run download <id> -R JacopoCiccoianni/pokemon-piceno -n pokemon-piceno -D .` e si apre in mGBA.
Sul motore si lavora davvero: è il sorgente C del gioco (Terrasanta è codice di lotta nuovo).
Intoppi già pagati: `gh auth refresh` va lanciato in una finestra PowerShell vera con `-h github.com`;
su un repository nuovo Actions va acceso a mano dalla scheda Actions; in quella cartella `gh` senza
`-R` punta all'expansion; il codice C sbagliato si scopre solo a compilazione finita.

**Cosa c'è nella ROM adesso**
- Le 149 specie del Pokédex del Piceno, con 288 mosse nostre e 120 abilità nostre (solo di nome).
- Partita nuova **senza il discorso di Birch** (`PICENO_SALTA_PRESENTAZIONE` in `src/main_menu.c`: è
  l'aggancio per la scena iniziale nostra). Il filmato prima del titolo resta: a Jacopo va bene.
- Si arriva alla **stazione di Porta Maggiore** (52×38) come **Oliver**, con lo sprite della demo
  rimpicciolito alla misura di Smeraldo (16×32), come tutti gli altri personaggi nostri.
  Bobby, Steven ed Elena davanti al bar con i loro sprite; Steven ed Elena spariscono avuto lo starter.
- **Senza Pokémon** l'erba alta non fa uscire niente e le uscite del quartiere rimandano da Bobby.
- **Sette zone collegate: tutta Ascoli città.** Oltre alle quattro qui sotto: **Campo Parignano**
  (58×40, a nord del Centro oltre il Tronto: Happy Coffee, cinema Odeon, chiesa del Sacro Cuore,
  Sant'Emidio alle Grotte), **Borgo Solestà** (50×50, a ovest: le case, l'area sportiva, i due ponti),
  **Porta Cartara** (50×36, a sud: la porta, il Rio Castellano).
- Le prime quattro, disegnate a mano guardando i luoghi veri: Porta Maggiore al centro,
  Centro Storico (52×46) a ovest oltre il ponte, **Monticelli** (52×34) a est con l'ospedale Mazzoni,
  il Little Bar, la pizzeria Mosè e il benzinaio, **Borgo Chiaro** (48×34) a nord con lo stadio Del Duca. Centro Storico: piazza del Popolo col Palazzo dei Capitani e il bar Callare, Teatro
  Ventidio Basso, piazza Arringo con Cattedrale, Battistero e fontane.
- **Interni veri con le porte**: le stanze arredate della demo. Porta Maggiore: stazione, chiesa, bar
  (la barista cura), tabacchi (vende), cinque case. Centro Storico: palazzo, bar, cattedrale, tre case.
  Monticelli: ospedale (l'infermiera cura), emporio del benzinaio, pizzeria, bar, due case.
- **Nove set di tessere nostri**: per gli esterni `piceno` (Porta Maggiore), `piceno_centro`,
  `piceno_monticelli`, `piceno_borgo`, `piceno_campo`, `piceno_borghi` (Solestà e Cartara); per gli interni `piceno_interni`, `piceno_case`, `piceno_servizi`. Il terreno (erba, strade, alberi, acqua) è ancora quello di Hoenn.
- La chiesa di piazza Immacolata è ridisegnata dalla foto di Jacopo (facciata chiara a pilastri,
  tiburio ottagonale); la stazione dalle foto di Wikimedia.
- **Alberi composti come in Hoenn**: bordi, base e la punta nella cella sopra, calpestabile (prima
  le punte erano tagliate). Sopra le strade la punta è un blocco nostro, solo lontano dai bordi.
- Hoenn è ancora tutta dentro, ma non ci si arriva.

**Come si rigenera tutto** (dalla cartella `tools/piceno` del repo `pokemon-piceno`, in quest'ordine):
`python edifici.py` → `python personaggi.py` → `python figure.py` → `python allenatori.py` →
`python cartina.py` → `python traduci.py` (dalla radice: `python tools/piceno/traduci.py`) → per ogni zona
`python porta_mappa.py <id> <Nome> "<TITOLO>" --rifai` e `python interni.py <id>`.
Le piante stanno in `mappe/<id>_pianta.json`, gli eventi scritti a mano in `mappe/<id>.json` e `.inc`.
**`--rifai` butta le modifiche fatte a mano in Porymap**: finora non ce ne sono.

**Regola dei confini** (pagata il 16/11): il gioco disegna il lembo della mappa vicina con le tessere
della mappa in cui si è. Edifici e arredi (che stanno nel set della zona) vanno tenuti ad almeno 7
celle dai lati collegati e 5 da sopra e sotto.

**Terza sessione del 16/11 (richieste di Jacopo: allenatori, Percorso 1, interni e Pokédex insieme; sprite da rifare; scritte)**
- **Allenatori** (`tools/piceno/allenatori.py`, da lanciare PRIMA di `porta_mappa.py`): 14 della
  demo, con squadre e battute. Il gioco ha solo 9 numeri liberi per gli allenatori, quindi i nostri
  **prendono in prestito i numeri delle reclute Aqua/Magma** (`TRAINER_GRUNT_...`): l'abbinamento è in
  `tools/piceno/allenatori.json` e non va cambiato a mano. Dove stanno lo dice la pianta
  («allenatori»). Le classi sono quelle di Hoenn più vicine (in lotta si legge il nome inglese); le
  mosse scelte a mano nella demo non sono portate.
- **Nando**, il rivale: compare sotto il bar di Bobby avuto lo starter (`FLAG_UNUSED_0x020` lo
  nasconde prima) e sfida con lo starter che batte quello scelto. Sprite e figura in lotta provvisori.
- **Marino del Tronto (Percorso 1) e Oasi**, a est di Monticelli (104,2 e 160,2 sulla carta delle
  zone), set `piceno_campagna`. Sulla cartina Marino si chiama «PERCORSO 1»: il nome intero non
  sta nei 16 caratteri. A est dell'Oasi si andrà a Maltignano.
- **La prima palestra è a Castel di Lama**: mancano Maltignano, Castel di Lama e l'interno della palestra.
- **Sprite**: `personaggi.py` non rimpicciolisce più i fogli della demo. Ogni personaggio è una
  ricetta: uno sprite di Smeraldo ricolorato e ritoccato; Oliver è disegnato da zero in codice.
- **Interni**: pavimenti e pareti da `disegni.py`; i mobili sono i ritagli della demo ripuliti
  (`disegni.pulisci`: cinque colori del kit, niente pixel isolati, contorno). Alcune piante vengono
  scure anziché verdi.
- **Insegne**: carattere a pixel nostro (`disegni.scritta`), non più quello di PIL.
- **Pokédex regionale**: solo le nostre 149 specie nell'ordine della wiki (posizioni consecutive:
  il buco del #137 fa scalare di uno le specie #138-150). Sta in `porta_pokedex.py`.
- **Cartina** (`tools/piceno/cartina.py`): nove caselle, una per zona, disegno schematico. La
  schermata di Vola mostra ancora i pallini delle città di Hoenn: va rifatta in codice.

**Grafica (decisioni di Jacopo del 16/11)**
- I personaggi devono avere **le stesse misure di quelli di Smeraldo**: ora la figura è alta 20 pixel
  (loro 19-21), ricavata dai fogli della demo. Sono più stretti (10-14 contro 14-16).
- Gli elementi nostri vanno **nello stile dei giochi Pokémon**: `tools/piceno/disegni.py` dipinge
  tutti gli edifici e gli arredi degli esterni con lo stesso kit (contorno blu-ardesia, tre toni per
  materiale, tetti a tegole, finestre col riflesso). Niente più ritagli della demo negli esterni; gli
  interni sono ancora quelli della demo. Lo stile del gioco sarà un misto: terreno di Hoenn e tessere
  nostre, e nulla vieta di farne di nuove.
- I **tabacchi hanno la T** bianca su fondo scuro. Cartelli col nome accanto a ogni luogo d'interesse.
- Le piazze sono lastricate di travertino (blocchi nostri).
- Se mGBA ha la ROM aperta non si può sovrascrivere `pokeemerald.gba`: in quel caso la ROM nuova
  finisce in `pokemon-piceno-nuova.gba`, nella stessa cartella.

**Da dove si riparte**
- Aspetta la prova di Jacopo su Monticelli, Borgo Chiaro, alberi e sprite piccoli.
- **Definizione grafica** (domanda di Jacopo del 16/11): la risoluzione è quella del Game Boy Advance
  (240×160, tessere 8×8, 16 colori per tavolozza) e non si alza. Il dettaglio si migliora dentro quel
  limite: edifici e personaggi disegnati a mano alla misura giusta invece che rimpiccioliti o dipinti
  da codice (oggi stazione, chiese, monumenti, ospedale, stadio sono dipinti da me in Python).
  Strada concreta: Jacopo fa i fogli in ChatGPT già a 16×32 (personaggi) e a multipli di 16 (edifici).
- **Carta delle zone** (posizione dell'angolo in alto a sinistra, in celle, Porta Maggiore = 0,0):
  Centro Storico −52,−4 · Monticelli 52,2 · Borgo Chiaro 6,−34 · Campo Parignano −52,−44 · Borgo
  Solestà −102,−24 · Porta Cartara −48,42. Una zona nuova deve incastrarsi qui senza sovrapporsi.
- Zone ancora da portare, dalla demo: **Marino del Tronto** (Percorso 1, a est di Monticelli), poi
  Oasi, Maltignano, Castel di Lama, Spinetoli e Centobuchi, Costa, Jonathan, Ripatransone e le due
  palestre. Nessuna di queste ha ancora allenatori nel gioco: `trainers/<mappa>.js` è da portare.
- Passaggi della demo che sulla carta non tornano e ho lasciato fuori: Borgo Solestà ↔ Borgo Chiaro
  (la strada a nord di Borgo Chiaro non porta da nessuna parte) e la corriera per Ripatransone.
- A Borgo Solestà case, campetto ed erba alta li ho messi io (nella demo sono riquadri senza
  edifici); a Porta Cartara le due case. La chiesa del Sacro Cuore ha una facciata generica.
- Lo stadio, il Teatro e il Battistero sono chiusi (la demo non ha una stanza per loro).
- Steven dopo lo starter dovrebbe stare al bar Callare: oggi nel Centro Storico c'è sempre.
- A Monticelli le due palazzine le ho aggiunte io: nella demo non ci sono.
- Battute scritte da me, da rivedere: il tabaccaio («Che te serve?», «Arrivederci!»), il saluto di chi
  vende («Arrivederci!») e il cartello delle soglie («Senza POKéMON è pericoloso. Prima parla con
  BOBBY, al bar.»).
- La scena iniziale del Piceno è da scrivere (Oliver che arriva in treno).

**Idee e questioni venute fuori oggi, da non perdere**
- *Messe da parte per scelta di Jacopo:* le 38 mosse col nome di una ufficiale ma numeri diversi
  (probabili errori della wiki), le 120 abilità senza effetto (alcune forse ufficiali scritte male,
  es. «Intimidazione»), **Iperfuria** (la wiki la nomina e basta: va deciso cosa fa), le ~85 mosse
  nuove con effetti particolari che per ora valgono solo i numeri.
- *Regola di Jacopo:* una mossa o abilità si riconduce a una esistente solo se l'effetto è uguale in
  tutto; altrimenti si crea nuova.
- *Compilatore in locale:* eventualità segnata più sotto, non decisa.
- *Dimensioni:* le mappe si restringono rispetto alla demo (Porta Maggiore a metà). Una regione
  grande si fa con tante mappe collegate; limite per mappa (larghezza+15)×(altezza+14) ≤ 10.240.
- *Bar:* devono avere l'estetica dei bar del Piceno, non dei Centri Pokémon. Nel gioco i bar curano.
- *Interni e porte:* gli edifici sono ancora chiusi. Servono le mappe degli interni e le porte vere.
- *Steven ed Elena* oggi parlano dentro il dialogo di Bobby: nella demo sono personaggi a sé.
- *Evoluzioni speciali* (29): luoghi, strumenti, squadra, pioggia, fusione. 12 solo per livello, 17
  lasciate fuori; i luoghi diventeranno possibili man mano che nascono le mappe.
- *Lingua:* i testi nostri sono in italiano, il resto del gioco (menu, mosse di Hoenn, messaggi di
  lotta) è ancora in inglese. Non se n'è parlato: va deciso se e quando tradurre.
- *Provvisori grafici e sonori:* versi presi da Pokémon esistenti, cromatico uguale al normale,
  98 sprite ricavati dall'artwork con il retro uguale al fronte, niente impronte né sprite da
  passeggio, animazioni delle mosse nuove prese in prestito.
- *Ordine nel Pokédex:* le nostre specie stanno in fondo al Pokédex di Hoenn; il Pokédex regionale
  vero va rifatto quando Hoenn esce.
- *Wiki da correggere alla fonte:* 34 specie con crescita non valida («medio», «nessuno»), nomi di
  mosse e abilità non ufficiali, 11 categorie più lunghe di 12 caratteri.

**Tappe concordate**
- [x] R1. Repository privato su GitHub con la compilazione automatica; prima ROM del gioco base scaricata
      e aperta in mGBA. Fatto il 16/11: Jacopo l'ha provata, «è ok ma è ancora Pokémon Smeraldo».
- [x] R2. Portare una specie a mano (es. Tifotto: statistiche, tipi, mosse, voce Pokédex, sprite 64×64 a
      16 colori) per capire formato e intoppi.
      **16/11: fatto con le tre linee starter** (scelta di Jacopo), 9 specie, compilazione riuscita
      (6 min 20 s); provata da Jacopo (prima battaglia: «ottimo»). Le scrive `tools/piceno/porta_specie.py`
      nel repo `pokemon-piceno` (legge `species.js` della demo + le schede della wiki + gli sprite
      della demo): è già il seme del generatore di R3, basta allungare l'elenco `SPECIE` e le tabelle
      di traduzione. Le costanti (`species.h`, `pokedex.h`, ordini del Pokédex) per ora sono a mano.
      Intoppi e scelte provvisorie:
      - **Regola di Jacopo (16/11):** una mossa o abilità si riconduce a una esistente solo se
        l'effetto è uguale in tutto e per tutto; altrimenti si crea nuova. Applicata: Fortificazione =
        Harden e Rafforzatore = Sharpen (identiche); Idrogetto, Vigorcolpo e Girandola create nuove in
        `src/data/moves_info_piceno.h` (animazioni prese in prestito).
      - Abilità «Iperfuria» (linea Tuffito): non ufficiale e mai descritta nella wiki; provvisoria
        Anger Point (Grancollera). **Serve che Jacopo dica cosa fa.**
      - Mosse ancora fuori: Terrasanta (5 turni senza mosse Terra: effetto di campo nuovo) e
        Comparanza (+Attacco e +Difesa a sé e all'alleato: effetto nuovo). Serve codice nel motore.
      - Evoluzione di Turibasil «presso Sant'Emidio alle Grotte»: il luogo non esiste, per ora solo
        livello 36. Cavalbrace → Fuocavallo: livello 36 di sera o di notte, funziona con l'orologio.
      - Voce Pokédex: 4 righe da 40 caratteri; quella di Vescovasil è stata accorciata alla prima frase.
      - Provvisori: versi di Pokémon esistenti, cromatico = normale, niente impronta né sprite da
        passeggio, ordini del Pokédex (alfabetico/peso/altezza) in coda, i nove messi in fondo al
        Pokédex di Hoenn. Il rivale ha ancora Treecko/Torchic/Mudkip (R4).
- [x] R3. Scrivere il generatore gemello di `tools/build-dex.mjs` che dalla wiki scrive le specie nel
      formato della ROM hack, e portarle tutte.
      **16/11: fatto e compilato (9 min).** Le specie escono giuste in gioco; resta aperto l'elenco qui sotto. `tools/piceno/porta_pokedex.py`
      nel repo `pokemon-piceno` genera le 149 specie, 283 mosse nuove e 120 abilità nuove, e scrive
      `tools/piceno/rapporto.txt` con tutto ciò che resta provvisorio. Terrasanta e Comparanza sono
      nel motore (Terrasanta è codice di lotta nuovo). Da rivedere con Jacopo, in ordine di peso:
      - 120 abilità su 184 non sono ufficiali: dentro solo come nome, SENZA effetto. Alcune sono
        forse ufficiali scritte male (es. «Intimidazione»). Iperfuria è fra queste.
      - 38 mosse hanno il nome di una ufficiale ma numeri diversi (Fulmine 95, Fuococarica 50,
        Turbine come attacco…): create a sé per la regola, ma molte sembrano errori della wiki.
      - 84 mosse nuove con effetti particolari + le mosse di stato senza effetto dichiarato: per ora
        valgono solo i numeri (Jacopo: «possono per ora rimanere senza effetto»).
      - 29 evoluzioni legate a luoghi/strumenti/condizioni: 12 solo per livello, 17 lasciate fuori.
      - 34 specie con crescita non valida nella wiki («medio», «nessuno») messa medio-veloce (= K13).
      - 98 sprite ricavati dall'artwork (retro = fronte); 11 categorie Pokédex più lunghe di 12
        caratteri (campo allargato a 19, da controllare a schermo); 9 nomi di mossa accorciati a 16.
- [x] R4. Sostituire starter e selvatici dei primi percorsi: ROM giocabile con i nostri Pokémon nella
      Hoenn originale, su emulatore o telefono.
      **16/11: scritto e compilato** (`tools/piceno/hoenn_provvisoria.py` nel repo `pokemon-piceno`),
      provato da Jacopo: «vengono fuori i pokemon giusti». Erba alta, con i livelli originali di Hoenn: Percorso 101 ← Porta
      Maggiore, 103 ← Centro Storico, 102 ← Campo Parignano, 104 ← Porta Cartara, Bosco Petalo ←
      Borgo Solestà, 116 ← Monticelli. Rivale con le nostre linee starter. Acqua, pesca, grotte e
      tutti gli altri allenatori sono ancora di Hoenn; Borgo Chiaro non è stato messo da nessuna parte.
- [ ] **Eventualità: compilatore in locale** (chiesto da Jacopo il 16/11, da tenere segnato, non
      deciso). Oggi ogni prova costa un push e 6-9 minuti. Strade su Windows: WSL2 (la più veloce,
      richiede di attivare Linux e riavviare) o MSYS2 (niente riavvio, circa 20 volte più lenta
      secondo `INSTALL.md` dell'expansion). Da riprendere se l'attesa comincia a pesare.
- [ ] R5. (IN CORSO) Le mappe del Piceno, disegnate da Jacopo (e Giulio) in Porymap con la demo come bozza.
      **16/11: prima mappa fatta e compilata, Porta Maggiore** (79×55), da provare. Decisioni di
      Jacopo: tessere di Hoenn per ora; bozza generata dalla demo e poi rifinita a mano in Porymap;
      dimensioni della demo tenute così. Nel repo `pokemon-piceno`:
      - `tools/piceno/porta_mappa.py <id demo> <NomeMappa> "<TITOLO>"` crea la bozza UNA volta (poi la
        mappa si modifica in Porymap; `--rifai` la rigenera buttando le modifiche a mano). Trama e
        script scritti a mano stanno in `tools/piceno/mappe/<id>.json` e `.inc`.
      - `tools/piceno/disegna_mappa.py LAYOUT_X uscita.png [--griglia]` disegna una mappa in PNG.
      - Porymap 6.3.1 in `%LOCALAPPDATA%\Programs\porymap\porymap.exe`.
      - Partita nuova: si comincia a Porta Maggiore (11,17), non sul camion. Bobby davanti al bar dà lo
        starter, la barista cura. La mappa NON è collegata a nulla: i quattro passaggi della demo
        (Centro Storico, Monticelli, Borgo Chiaro, corriera) mancano finché non esistono quelle mappe.
      - Edifici: timbri di Hoenn (bar = Centro Pokémon, tabacchi = Market, stazione e chiesa =
        palestra, case = casa rossa), porte chiuse, niente interni.
      - **Dopo la prima prova di Jacopo (16/11):** «qualità molto brutta, ma passi da gigante». Tre
        correzioni fatte e compilate: tolto il tremolio iniziale (sequenza del camion); bar, tabacchi e
        casa con la grafica della demo (`tools/piceno/edifici.py` li aggiunge al set di tessere
        petalburg: c'era posto per tre edifici, stazione e chiesa sono ancora palestre di Hoenn);
        mappa a metà scala, 40×28 (`porta_mappa.py --scala=0.5`). **Le dimensioni della demo NON si
        tengono più: si restringe.** Da rifinire: stagno sparito, erba alta piccola, case fitte.
        Per altri edifici nostri serve un set di tessere secondario del Piceno (da fare).
      - **Seconda sessione del 16/11** (richieste di Jacopo: «rendiamola più sensata», alberi davanti
        agli edifici e in piazza che non hanno senso, edifici con le tessere della palestra, la
        stazione da cui arriva Oliver, tagliare la scena iniziale). Fatto: set di tessere nostro,
        pianta disegnata a mano dopo aver guardato le foto del quartiere, partenza dalla stazione,
        discorso di Birch saltato. La pianta sta in `tools/piceno/mappe/porta_maggiore_pianta.json`
        (stesso formato della demo, misura del gioco): si cambia lì e si rilancia
        `python tools/piceno/porta_mappa.py porta_maggiore PortaMaggiore "PORTA MAGGIORE" --rifai`.
        **Attenzione:** `--rifai` butta le modifiche fatte a mano in Porymap; finora non ce ne sono.
        Per un edificio nuovo: aggiungerlo in `edifici.py` (`pezzi_del_set`) e rilanciarlo.
      - **Limite del motore:** (larghezza+15)×(altezza+14) ≤ 10.240 per mappa. Castel di Lama (9.804)
        e Costa (9.525) sono al limite; una regione grande si fa con tante mappe collegate.

**Cosa si porta dietro dalla demo:** specie (statistiche, tipi, mosse per livello, evoluzioni, voci
Pokédex), sprite di battaglia, squadre degli allenatori, tabelle degli incontri, testi dei dialoghi,
i numeri del bilanciamento.
**Cosa va rifatto a mano:** mappe, mosse inventate e abilità nuove (una per una nel motore), eventi
della trama, evoluzioni legate a luoghi, ora e squadra (da verificare una per una nell'expansion).
**Cosa non serve più:** menu, Borsa, motore di lotta, animazioni, interni della demo.

**Stato della demo al 16/11** (ultimo commit pubblicato: «nome dell'edificio negli interni, dissolvenza
in uscita, tre case…»): si gioca dalla stazione alla seconda medaglia; 11 suite di test verdi;
`node tools/gioca.mjs` (6 minuti) senza problemi. L'elenco delle cose ancora aperte sulla demo è nelle
sezioni K, L, M più sotto: restano valide, ma dopo la decisione di oggi non sono la priorità.
Da riprendere comunque perché valgono anche per la ROM hack: K13 (campo `growth` sbagliato per 23
specie), K21 (Zanzì con Velenpuntura 80), i tre refusi «Evo» sulla wiki (L6), le 37 mosse inventate
senza effetto (K1), le evoluzioni legate a luoghi che non esistono come mappe (L4).

---

# Piano: il gioco prende l'aspetto di un gioco Pokémon (demo due palestre)

Scritto il 14/11/2026. Il motore (logica, mappe, lotte, script) resta: cambia lo strato grafico.
Le mappe oggi sono rettangoli (`roads`, `waters`, `buildings`…) dipinti con `fillRect` su un canvas
240×160; gli edifici sono scatole colorate e le zone d'incontro sono invisibili.

## A. Scheda Pokémon nel gioco
- [x] A1. Clic su un Pokémon in Squadra/Deposito → scheda con tipi, stato, 6 statistiche, esperienza
      (barra + mancante al prossimo livello), mosse con tipo/categoria/potenza/precisione/PP/descrizione,
      link alla wiki. Verificato in Chrome headless il 14/11, test verdi. Pubblicato (3e57edb).
- [ ] A2. Stessa scheda dal Pokédex (specie catturate: statistiche base, mosse per livello, evoluzione) e
      dalla lotta (menu Squadra → «Info»; descrizione della mossa nel menu mosse).
- [ ] A3. `build-dex.mjs` porta in `species.js` anche categoria («Pokémon Quercia»), voce Pokédex,
      altezza/peso e abilità (solo testo) → la scheda li mostra.
- [x] A4. (14/11) `createMonster` partiva da `exp: 0` a qualunque livello: ora parte da livello³ e
      `hydrateMonster` riallinea i vecchi salvataggi. In `simulate-balance.mjs` il livello d'arrivo alle
      palestre sale di 0,3-1: nessun ritocco al moltiplicatore. ⚠️ La simulazione (già prima) dà
      Puledrotto 0% contro entrambi i capipalestra: da guardare a parte.
- [ ] A5. `growth` è sbagliato per 23 specie (`nessuno (genere sconosciuto)`: il generatore legge la
      riga del genere). Oggi il motore lo ignora, ma va sistemato prima del porting.

## B. Mondo: da rettangoli a tileset
- [ ] B0. **Fonte dei tile**: atlante originale in stile terza generazione, generato (deciso il 14/11).
      Non si usano tile estratti dai giochi ufficiali. Su questo PC manca un generatore di immagini
      (`codex` non è installato): o lo si installa, o l'atlante lo genera Jacopo e qui lo si affetta (PIL c'è).
- [x] B1. (14/11) Motore a tileset: `assets/tiles/tileset.png` 16×16, contratto `TILES` in `game.js`,
      bordi automatici erba/strada/acqua/sabbia, acqua animata, alberi con chioma. L'atlante attuale è
      **provvisorio** (`tools/build-tileset.py`): va sostituito con quello generato.
- [x] B2. (14/11) Erba alta visibile sulle zone d'incontro, copre i piedi del giocatore. Manca il fruscio.
- [ ] B2b. Le zone d'incontro sono rettangoli enormi (es. 45×42): ora che si vedono sono prati interi
      d'erba alta. Da ridisegnare a chiazze nel configuratore.
- [x] B1b. (14/11) Disegno spostato in `tiles.js`, condiviso: il configuratore mostra la mappa com'è nel
      gioco. Pennelli fino a 15; «Incontri» con probabilità 0 toglie l'erba alta.
- [ ] B1c. Il configuratore salva solo nel browser: per pubblicare ciò che Jacopo disegna, esporta il
      JSON (Dati → Esporta) e va riversato in `maps/<id>.js` (a mano o con uno script da scrivere).
- [x] B3a. (14/11) Primo foglio generato da Jacopo (ChatGPT immagini) → `tools/build-oggetti.py` →
      alberi ed edifici composti da pezzi veri (tetto, muro tinto, porte per `kind`, finestre, vetrine).
      Codex CLI su questo account non genera immagini: i fogli si generano dal browser.
- [x] B3b. (14/11) Arredo urbano: campo `map.decor`, strumento «Arredo» nel configuratore (clic piazza,
      clic sull'oggetto toglie), il gioco lo disegna e lo tratta come ostacolo. Nessuna mappa ne ha ancora.
- [x] B3c. (14/11) Secondo foglio: insegne sopra la porta (bar, tabacchi, palestra, croce) scelte da
      `interior`/nome, rosone sulle chiese, tetto piatto e in lamiera, spalti dello stadio; nuovo arredo
      (staccionata, muretto, siepe, tavolino, ulivo, cipresso, ombrellone, barca).
- [ ] B3. Edifici: campanile, varianti di facciata (bar, tabacchi, palestra, chiesa,
      ospedale, stadio…); il giocatore passa dietro tetti e chiome (ordinamento per Y).
- [ ] B4. Animazioni: acqua, mare, fiori; ombra sotto gli sprite; camminata NPC a 4 frame.
- [ ] B5. I 6 fogli NPC mancanti (bro_security, dj, turista, congressista, rivale, capopalestra) —
      verificare: in `assets/npc/` i file ora ci sono tutti.

## C. Interfaccia
- [x] C1. (14/11) Finestra di dialogo in basso con cornice, targhetta del nome, testo a macchina da
      scrivere (A/clic completa la frase, poi avanza) e freccia ▼; font pixel VT323 (licenza OFL) in
      `assets/fonts/`. Dialoghi e lotta sono misurati in `--u` (1/240 dello schermo): scalano col gioco.
- [x] C2. (14/11) Lotta: sfondo con pedane, riquadri PS con barra verde/gialla/rossa animata e barra
      exp, riquadro messaggi, menu LOTTA/BORSA/SQUADRA/FUGA, mosse con tipo e PP, lampo d'ingresso.
- [x] C2b. (14/11, deciso da Jacopo) Lati come nei giochi Pokémon: avversario in alto a destra con scheda
      in alto a sinistra, proprio Pokémon in basso a sinistra con scheda in basso a destra. Sostituisce la
      scelta precedente (selvatico a sinistra); `regression.mjs` aggiornato.
- [x] C3. (15/11, = I7) Transizioni: dissolvenza fra mappe, animazione della Ball, colpo/KO.
- [x] C4a. (14/11) Schermata Squadra a riquadri: capofila grande a sinistra, altri cinque in colonna,
      barre PS colorate, KO in rosso, posti vuoti tratteggiati; clic → scheda. Grafica originale.
- [x] C4b. (15/11) Menu di pausa a lista sulla destra; Borsa a tasche (= I3).
- [ ] C5. Icone delle 2 medaglie (era E3). La schermata titolo è fatta (15/11, = I3).

## E. Movimento e scala (richiesta del 14/11: «mappe enormi», «fluidità di Oliver»)
- [x] E1. (14/11) Movimento fluido: velocità costante (via l'accelera-e-frena a ogni cella), passi
      concatenati senza pausa col tasto giù, due fotogrammi per cella, giro sul posto con un colpetto,
      corsa con Maiusc o B tenuto (≈5 celle/s a piedi, ≈9 di corsa).
      ⚠️ `tests/e2e/` muove Oliver con pressioni singole: col giro sul posto un cambio di direzione
      ora richiede due pressioni (o tasto tenuto). Da adeguare prima di rilanciare il playthrough.
- [x] E2. (14/11, deciso da Jacopo: «i due terzi») Mappe esterne ridotte con
      `tools/scala-mappe-due-terzi.mjs` (NON rilanciare: non è idempotente): 144×108 → 96×72,
      180×120 → 120×80, 144×120 → 96×80; interni invariati. 781 coordinate, 4 ritocchi a mano (arrivo
      del Ponte Nuovo, tre terne di Nando). Chiavi del configuratore portate a `ConfigV3`/`TrainersV2`;
      i salvataggi vengono riposizionati (`mapScale`). Storia: 256×160 → 48×36 → ×3 (20/08) → ×2/3.
      ⚠️ `tests/e2e/` ha coordinate fisse della scala vecchia: da rifare.
- [x] E3. (14/11) Sprite degli NPC: terzo foglio (anziano, signora, ragazzo, infermiera) ritagliato con
      `tools/build-npc.py`; i cartelli usano l'oggetto cartello; `guessNpcSprite` assegna uno sprite a
      chi non ne dichiara. Servono altri passanti per variare.
- [x] E4. (14/11) Prima sistemazione automatica: `tools/arreda-mappe.mjs` → `maps/zz_arredo.js`
      (erba alta a chiazze + ~1600 oggetti). Da ritoccare a mano. ⚠️ La probabilità d'incontro nelle
      zone a chiazze è ×1,5: il bilanciamento dei livelli va riguardato giocando.

## F. Dal test di Jacopo del 14/11 sera
- [x] F1. Oliver a scatti: foglio riallineato (i fotogrammi erano a passo ~27,5 px invece di 32),
      telecamera a pixel interi.
- [x] F2. NPC fermi; allenatori che camminano davvero verso il giocatore (`trainerSpots`), giocatore
      bloccato durante l'avvicinamento.
- [x] F3. Mappe ai 3/4 (72×54 / 90×60) con `tools/scala-mappe.mjs 3/4`; chiavi ConfigV4/TrainersV3,
      `mapScale: 3`.
- [x] F4. Cartelli leggibili accanto alle porte (arredo `cartello` con `text`), via le scritte sugli
      edifici. Restano le etichette dei passaggi e dei luoghi (`map.labels`). 7 edifici senza cartello.
- [x] F5. Tifotto/Anicino: sprite scambiati sistemati; Tifotto provvisorio dall'artwork wiki.
      ⚠️ Il vecchio `anicino-*.png` (un essere dorato tondo) non era né l'uno né l'altro: gli sprite di
      battaglia vanno ricontrollati uno per uno contro la wiki.
- [x] F6. Fruscio dell'erba alta, animazione della Ball, barra exp che si riempie, mappa della regione
      nel menu (provvisoria: posizioni disegnate a mano in `regionSpots`).
- [x] F7. (14/11) Interni di bar e tabacchi: `maps/interni.js` (due stanze 15×10 condivise), collegamento
      in `data.js`, ritorno alla porta d'ingresso (`save.returnSpot`, passaggio `back`), si parla
      attraverso i banconi (`counter` in `DECOR_KINDS`), si entra camminando contro la porta.
      Da fare: stanze diverse per i bar della trama (Bobby, Steven, Elena), case visitabili.
- [x] F9. (14/11) Effetti sonori provvisori sintetizzati (`SOUNDS` in `game.js`). Musica: no.
- [ ] F10. **Interni, passo successivo** (Jacopo, 14/11: «molto interessante», da riprendere). Due strade,
      da scegliere:
      (a) bar personalizzati per Bobby, Steven ed Elena: una stanza ciascuno, il personaggio dietro il
      bancone al posto del barista generico, con i suoi dialoghi di trama spostati dentro;
      (b) case visitabili: una o due stanze-tipo (cucina, salotto) con un abitante che dice una battuta.
      Per (b) serve un foglio di arredi di casa (letto, tavolo, cucina, divano, libreria, tappeto).
- [ ] F8. Sprite veri per Tifotto (fronte e retro).

## G. Dal secondo test di Jacopo (14/11, tarda notte)
- [x] G1. ⚠️ ERRORE MIO corretto: «rimpicciolire la mappa» voleva dire togliere spazio vuoto, non
      scalare gli elementi. Ripristinate le mappe a misura piena (commit 06cbcc8) e compattate con
      `tools/compatta-mappe.mjs` (toglie righe/colonne non protette; ogni mappa ha `width`/`height`
      suoi; non si rilancia). `tools/scala-mappe.mjs` resta ma NON va più usato sulle mappe.
      `mapScale: 4`, chiavi ConfigV5/TrainersV4, salvataggi vecchi ripartono dalla stazione.
- [x] G2. Via tutte le scritte nel mondo (`drawWorldLabel` eliminata): cartelli per uscite e luoghi.
- [x] G3. Cartelli a 2 celle dalla porta; erba alta a 1 cella dagli edifici; alberi dentro/davanti agli
      edifici ignorati da `terrainAt`; incontri solo sull'erba alta visibile.
- [x] G4. Oliver: fotogrammi del passo rifatti in codice dal fotogramma fermo (piede alzato a turno);
      passo 250 ms, corsa 130 ms. Se servisse di più: farsi generare un vero foglio di camminata.
- [x] G5. Ball all'ingresso del proprio Pokémon (`sendOutAlly`); colonna sonora (`MUSIC_BARS`).
- [ ] G6. Nando davanti al bar di Bobby: con le mappe a misura piena sta di nuovo a 6 celle dalla porta
      (il blocco veniva dalla mappa rimpicciolita). Da ricontrollare giocando.

## H. Terzo giro di test (15/11)
- [x] H1. Ball all'ingresso del proprio Pokémon: partiva sotto il lampo d'ingresso → ritardata e rallentata.
- [x] H2. Incontri solo su erba alta visibile (o sabbia/pendio in zona), mai su strada/piazza/ponte;
      aiuole d'erba alta nelle zone su selciato (Centro Storico) generate da `arreda-mappe.mjs`.
- [x] H3. NPC nascosti da `when` non bloccano più (`isBlocked` usa `visibleRuntimeNpcs`).
- [x] H4. Secondo giro di `compatta-mappe.mjs --ancora --stretto --lato=0.7`; `MAP_SCALE = 5`,
      ConfigV6/TrainersV5. Oltre non si può con tagli dritti: servirebbe ridisegnare i quartieri.
- [x] H5. Case visitabili (`interno_casa`, `interior: 'house'` assegnato in `data.js` alle «Casa…»).
      Manca il foglio di arredi di casa per arredarle davvero.
- [x] H6. Case arredate (foglio `interni-2.png`); esperienza divisa fra i partecipanti (`battle.participants`);
      niente rimbalzo sui passaggi (`justArrived`).
- [x] H7. `tools/gioca.mjs`: giocatore automatico via CDP, aggancio `PokemonAscoliDebug` con `?debug=1`.
      Da lanciare dopo ogni giro di modifiche a mappe o motore. Non controlla la resa visiva né l'audio.
- ⚠️ Nota tecnica: negli script lanciati da shell un `\b` dentro una stringa Python arriva come
  backspace (0x08) e rompe le regex in silenzio. Per scrivere regex nei sorgenti usare Edit.

## I. Da dove ripartire (elenco concordato con Jacopo il 15/11/2026)
Ordinati per quanto si notano giocando. Jacopo sceglie da quale partire.

**Le tre consigliate**
- [x] I1. (15/11) Tavola sprite/artwork con `tools/tavola-sprite.py <cartella>` (49 specie, 12 per foglio).
      Trovato e corretto: **Sciarpone aveva lo sprite di Anisetta** → provvisorio dall'artwork con
      `tools/sprite-da-artwork.py` (retro = fronte, come Tifotto). Da rifare quando ci sono i fogli:
      Ciccharizard e Coperto (sbiaditi, pieni di pixel semitrasparenti; Ciccharizard è anche chiaro mentre
      l'artwork è scuro), Cavedòne (bipede, l'artwork è un pesce), Sbandiera (figura umana, l'artwork no).
      Nessuna di queste quattro compare nella demo se non per evoluzione.
- [x] I2. (15/11) Lo 0% di Puledrotto veniva soprattutto dal simulatore: giocava col solo starter, non
      cambiava Pokémon, buttava le mosse nuove a quattro mosse piene e sfidava il Nando sbagliato (la
      chiave `nando_<x>` è lo starter di Nando, non il tuo). Riscritto il giocatore simulato: cattura un
      Pokémon per mappa (squadra fino a 4), manda in campo l'abbinamento migliore, esperienza divisa come
      in `game.js`; `--solo`, `--selvatici=N`, `--squadra=N` per provare altri profili.
      Ritocchi alle squadre: Gino (Monticelli) Segaccio 6 + Venagrox 5 → Pito 5 + Segaccio 5 (lo vincevano
      1 volta su 3 Basilino e Tuffito); Pozza di Hills 12 → 11. Con 200 partite per starter: Hills
      95% / 67% / 94% (Basilino / Puledrotto / Tuffito), Riccio 100% / 67% / 72%; livello più alto
      15-16 alla 1ª palestra, 22-24 alla 2ª.
      ⚠️ Restano sul 60-70% alla prima prova, per chi gioca senza strumenti: `costa_dj_1` (Mucillax 19),
      `costa_turista_1` (Maranzino 18), il terzo Bro della Security, Nando allo Jonathan. Da giudicare
      giocando, non li ho toccati.
      ⚠️ Dalla wiki: Zanzì ha Velenpuntura (80) fra le mosse iniziali, quindi quello di Hills al livello 9
      picchia forte; il Repellente si compra ma nel motore non fa nulla.
- [x] I3. (15/11) Menu di pausa a lista sulla destra col mondo dietro (frecce + A, B/Esc torna indietro),
      Borsa a tasche (Strumenti, Ball, Strumenti base, MT; si sceglie su chi usare Pozione e Antidoto),
      schermata titolo nuova con riepilogo della partita salvata. Le pagine Pokédex, Allenatore, Deposito,
      Salva e Opzioni hanno la cornice nuova ma dentro sono ancora quelle vecchie (testo piccolo su PC).

**Quarto giro di test (Jacopo, 15/11 pomeriggio) — fatto il 15/11**
- [x] J1. Little Bar (Monticelli): non aveva né porta né interno. Ora è un bar come gli altri (si entra, cura).
- [x] J2. Interni per i luoghi della città, stadio escluso (sarà la sede della Lega): chiesa, ospedale
      (l'infermiera cura), cinema, pizzeria, stazione, palazzo, emporio del benzinaio. Una stanza per tipo
      in `maps/interni.js`, assegnata da `interiorRules` in `data.js` (per `kind` o per nome); la porta va
      al centro della facciata. 13 edifici in tutto, anche fuori Ascoli (le chiese di Maltignano e
      Ripatransone). Arredate con i mobili che ci sono: banchi = panchine, altare = tavola, schermo = quadri.
      Per farle belle serve un foglio dedicato (banchi di chiesa, altare, lettino d'ospedale, schermo, forno).
      Il Teatro Ventidio resta col suo copione («chiuso per riprese»).
- [x] J3. Angoli smussati: dove strade, piazze, asfalto, ghiaia, sabbia e travertino fanno angolo verso
      l'erba, l'erba ne arrotonda la punta (`CORNER_ROWS` in `tiles.js`). Non tocca rive ed edifici.
- [x] J4. Cambio Pokémon scelto dal giocatore: «X, rientra!», poi «Vai, Y!» con la Ball, e solo dopo la
      mossa dell'avversario (prima partiva tutto insieme).
- [x] J5. Pokémon esausto: non entra più da solo il primo disponibile, si sceglie dalla lista («Chi mandi in campo?»).
- [x] J6. Alberi e arredo più in basso del giocatore lo coprono: si passa dietro le chiome, non sopra
      (era il primo pezzo di B3, ordinamento per Y; per NPC e tetti resta da fare).
- [x] J7. Via «ha un effetto speciale!». ⚠️ **Ruggito era catalogato come Boato** (sostituzione forzata)
      invece che «abbassa l'Attacco»: corretto in `tools/moves-catalog.json` insieme ad altre 17 mosse il
      cui effetto il motore sa già fare (calo/aumento di statistiche anche doppie, veleno, tentennamento,
      colpi doppi, cura). Messaggi come nei giochi: «L'Attacco di Pito diminuisce!», «…aumenta di molto!».
      Gli effetti sulle statistiche ora scattano anche sulle mosse che fanno danno (Acido non lo faceva).
      Restano 55 mosse con effetto non previsto dal motore (confusione, Boato, Riposo, campi…): quelle di
      stato dicono «Ma non ha effetto!», quelle d'attacco fanno solo danno. Da fare a parte.
- [x] J8. Mossa nuova imparata salendo di livello: annunciata nel riquadro («X ha imparato Y!»); con
      quattro mosse piene, dopo la scelta: «X ha dimenticato A e ha imparato B!» o «X non ha imparato B.».

**Grafica e atmosfera**
- [ ] I4. Foglio di camminata vero per Oliver (oggi i passi sono ricavati in codice dal fotogramma fermo).
- [ ] I5. Sprite veri per Tifotto, fronte e retro (= F8).
- [x] I6. (15/11) Allenatori che camminano: il passo è ricavato in codice dal fotogramma fermo (un piede
      alzato a turno, `stride` in `drawSpriteFrame`). È un accenno: per un passo vero servono fogli con i
      fotogrammi di camminata, come per Oliver (I4).
- [x] I7. (15/11) Dissolvenza al cambio di mappa (nero, poi la mappa affiora); in lotta chi attacca scatta
      in avanti, chi è colpito lampeggia, chi va KO scivola giù e sparisce (= C3).
      ⚠️ La barra dei PS scende già sul messaggio «X usa Y!», prima del colpo: da allineare.
- [x] I8. (15/11) Quattro temi sintetizzati (`MUSIC_THEMES`): città, percorso (Marino, Oasi, Maltignano,
      Spinetoli), palestra (le due palestre e lo Jonathan), lotta. Il tema vecchio sfuma, il nuovo riparte.
      ⚠️ Scritti senza poterli ascoltare: vanno giudicati a orecchio.

**Contenuti**
- [ ] I9. Interni dei bar della trama (Bobby, Steven, Elena). Da decidere insieme: tocca la storia, oggi
      il bar di Bobby risulta chiuso dopo la rissa (= F10a).
- [ ] I10. Stanze diverse per le case (oggi una sola condivisa).
- [ ] I11. Scheda Pokémon più ricca: categoria, voce Pokédex, altezza, peso, abilità dalla wiki; scheda
      apribile anche dal Pokédex (= A2, A3).
- [ ] I12. Mappa della regione disegnata, al posto dello schema provvisorio.

**Sotto il cofano**
- [ ] I13. Portare nel gioco ciò che Jacopo disegna nel configuratore (= B1c).
- [ ] I14. Campo `growth` sbagliato per 23 specie (= A5), prima del porting verso la ROM hack.
- [ ] I15. Prova su un telefono vero.
- [ ] I16. Mappe: Jacopo le sta provando. Se servono più raccolte, ridisegnare a mano i quartieri fitti
      (Porta Maggiore, Castel di Lama, Centro Storico, Costa): con i tagli dritti siamo al limite.
- Dopo ogni giro di modifiche: `node tools/gioca.mjs`.

## K. Elenco aggiornato (15/11/2026 sera) — Jacopo: «teniamolo a mente, è pieno di cose interessanti»
Scelti da Jacopo per primi: K1-K6, più K0 e K7 arrivati dal test.

**In corso**
- [x] K0. (15/11) ⚠️ Blocco in lotta alla palestra di Castel di Lama: il riquadro «quale mossa dimenticare»
      si apriva DIETRO la schermata di lotta (stesso z-index, viene prima nel DOM) e il gioco aspettava una
      scelta invisibile. C'era da sempre; `gioca.mjs` non lo vedeva perché clicca i bottoni anche coperti.
      Ora sta sopra, nello stile nuovo.
- [x] K1. (15/11) Effetti delle mosse: il motore ora sa fare confusione (anche su di sé), Riposo, Sbadiglio,
      Boato/Stordiscappo (chiudono l'incontro selvatico; contro un allenatore trascinano in campo un altro
      Pokémon), Teletrasporto, Provocazione, ricarica dopo la mossa, KO in un colpo, cura dello stato,
      radici, vortice. 18 mosse sistemate in `tools/moves-catalog.json`; test in `tests/battle.test.mjs`.
      Restano 37 mosse con effetto non previsto (quasi tutte esclusive di specie fuori dalla demo, o
      pensate per le lotte in doppio): quelle di stato dicono «Ma non ha effetto!». Elenco: aiuto, arringa,
      bolgia, braciscavo, cappottone, chicco_doro, colpo_sordo, contatore, corretto, desiderio,
      dialettica_critica, diceria, difesa_del_forestiero, differita, dropbeat, favorino, filiera_corta,
      fischio_lungo, flagello, fora_fora, ghiannata, jnen, malocchio, ombra_fresca, partecipazione,
      ponteggio, raddrizzafogna, scattomatto, scia_di_braci, sconfinata, sei_piatti, sfocatura,
      smistamento, solito, solo_piombo, staffetta, terrasanta.
      ⚠️ Per molte la descrizione sulla wiki è tronca («è la sua mossa esclusiva: agisce»): prima di
      implementarle va letta la scheda.
- [x] K2. (15/11) La lotta racconta gli eventi uno alla volta (`playEvents`): la barra dei PS scende quando
      il colpo si vede, non sul messaggio «X usa Y!». Gli eventi del motore portano i PS rimasti (`hp`).
      Resta: l'etichetta dello stato (VEL, PAR…) compare un messaggio prima dell'annuncio.
- [x] K3. (15/11) Repellente: si usa dalla Borsa, per 100 passi niente selvatici di livello più basso del
      primo Pokémon in piedi; avvisa quando finisce.
- [x] K4. (15/11) Scheda Pokémon con categoria, altezza, peso, abilità e voce Pokédex (`build-dex.mjs` le
      porta in `species.js`). Si apre dalla Squadra, dal Deposito, dal Pokédex (specie catturate:
      statistiche base, mosse per livello, evoluzione) e in lotta (Squadra → Schede). Nel menu mosse il
      riquadro dei messaggi descrive la mossa su cui si passa.
- [x] K5. (15/11) Pokédex, Allenatore, Deposito, Salva e Opzioni rifatti nello stile nuovo (classe `.page`).
- [x] K6. (15/11) Icone delle due medaglie sulla Tessera Allenatore (goccia viola, ombrellone): disegni
      originali in SVG, grigie finché non sono vinte.
- [x] K7. (15/11) Animazioni degli stati: tinta sullo sprite più segni che salgono (bolle per veleno e
      scottatura, scintille per paralisi e gelo, Z per il sonno, ? per la confusione), sia quando lo stato
      arriva sia quando agisce.
- [x] K0c. (15/11) Alberi, seconda correzione: la prima (ridisegnare gli alberi vicini a Oliver) metteva quel
      pezzo sopra la fila successiva e sembrava una fila che lo seguiva. Ora alberi, arredo, personaggi e
      allenatori si disegnano riga per riga dall'alto (`afterRow` in `drawStanding`): chiude anche K10 per
      alberi e personaggi; restano i tetti degli edifici.
- [x] K0d. (15/11) Squadra → «Ordina»: scegli un Pokémon e poi con chi scambiarlo; il primo riquadro è
      quello che scende in campo per primo.
- [x] K0b. (15/11) X/Esc/B durante un turno faceva ricomparire il menu principale della lotta (è così che
      Jacopo si è sbloccato): ora vale solo da un sottomenu con il suo «Indietro».

**Posso farle da solo, dopo**
- [x] K8. (16/11) Tre case diverse (`interno_casa`, `_2` dei nonni, `_3` del ragazzo), scelte dalla posizione
      dell'edificio in `data.js`: la stessa casa apre sempre la stessa stanza.
- [ ] K9. Mappa della regione disegnata (= I12).
- [ ] K10. Passare dietro i tetti degli edifici (= B3). Alberi e personaggi: fatto, vedi K0c.
- [ ] K11. Ombra sotto gli sprite, fiori animati (= B4).
- [ ] K12. Erba alta a chiazze dove è rimasta a rettangoli (= B2b).
- [ ] K13. Campo `growth` sbagliato per 23 specie (= I14).
- [ ] K14. Portare nel gioco ciò che Jacopo disegna nel configuratore (= I13).
- [ ] K15. Test di playthrough `tests/e2e/` fermo da quando sono cambiati movimento e mappe.

**Servono i fogli di Jacopo (ChatGPT immagini)**
- [ ] K16. Camminata vera: Oliver fatto (15/11, foglio `oliver-cammino.png`), ragazzino e ragazzina fatti
      (`cammino-1.png`). Mancano i fogli 2-7: pescatore/birdwatcher, campeggiatore/contadino,
      ciclista/bagnino, turista/DJ, buttafuori/gemelle, rivale. `tools/build-npc.py` li ritaglia: basta
      aggiungere il foglio a `WALK_SHEETS`.
- [x] K17. (15/11) Foglio `battaglia-1.png` ritagliato con `tools/build-battaglia.py`: fronte e retro veri per
      Tifotto, Sciarpone, Ciccharizard, Coperto, Cavedòne, Sbandiera, più Capultrà e Quintanaro che non
      avevano sprite. ⚠️ Il generatore ha messo le creature in un ordine diverso da quello chiesto:
      l'ordine va scritto in `SHEETS` guardando il foglio.
- [x] K18. (15/11) Foglio `interni-3.png` (16 arredi: banco di chiesa, altare, candelabro, confessionale,
      lettino, flebo, paravento, armadietto, schermo, poltroncina, proiettore, popcorn, forno, bancone
      pizze, tabellone, biglietteria) ritagliato e messo in chiesa, ospedale, cinema, pizzeria, stazione.
      Palazzo ed emporio usano ancora i mobili vecchi.
- [ ] K19. Atlante dei tile definitivo (= B0).

**Serve una decisione di Jacopo**
- [ ] K20. Interni dei bar della trama: Bobby, Steven, Elena (= I9).
- [ ] K21. Zanzì parte con Velenpuntura (80) sulla wiki: voluto o svista?
- [x] K22. Difficoltà: Jacopo, 15/11 sera: «per adesso va bene così» (esperienza ×2,2, squadre invariate). Da riaprire solo se lo chiede.

**Da provare Jacopo**
- [ ] K23. Musica: i quattro temi sono scritti senza ascoltarli.
- [ ] K24. Prova su un telefono vero (= I15).
- [ ] K25. Mappe ancora più raccolte? Servirebbe ridisegnare a mano i quartieri fitti (= I16).
- [ ] K26. Nando davanti al bar di Bobby: non deve bloccare la porta (= G6).

## L. Notate da me provando il gioco (15/11/2026 sera) — da decidere con Jacopo
**Regole di gioco che non fanno quello che promettono**
- [x] L1. (15/11) MT: si usano dalla Borsa (tasca MT → Usa → scegli il Pokémon). La impara chi è dello
      stesso tipo della mossa o ce l'ha già fra le mosse per livello; si consuma, a meno che si rinunci
      nel riquadro «quale dimenticare». ⚠️ Regola mia: sulla wiki nessuna specie elenca Velenospina o
      Idrogetto fra le MT, quindi non c'era una lista da seguire. Da decidere se allargarla.
- [x] L2. (15/11) Strumenti evolutivi: si usano dalla Borsa sul Pokémon giusto (Acquasanta su Pozza…), che
      evolve subito e consuma lo strumento. Resta la vecchia via per chi ha anche un livello minimo.
- [x] L3. (15/11) Amicizia: oltre al punto per ogni livello, un punto ogni 50 passi a tutta la squadra.
      Ne servono 20: circa 1000 passi insieme, poi l'evoluzione scatta al livello successivo.
- [x] L4. (15/11) Evoluzioni speciali in `evolutionReady` (battle.js): notte (20-6) e tramonto (17-20)
      dall'orologio del dispositivo, compagno in squadra, mossa sonora conosciuta (`sound` in moves.js,
      messo da `build-dex.mjs`), specie appena battuta (scatta anche senza salire di livello).
      ⚠️ Restano impossibili nella demo: quelle con un luogo che non è una mappa del gioco (sestiere,
      avvistamenti, ascensione, castel_trosino) e Ombrellone (vuole un «bagnino» in squadra, che non è
      una specie). L'ora è quella vera del dispositivo: per la ROM hack andrà rifatta sull'RTC.
- [x] L5. (15/11) All'evoluzione si imparano le mosse «Evo» della nuova specie (`evoMoves`) e quelle del
      suo livello; a quattro mosse piene si sceglie quale dimenticare.
- [x] L6. (15/11) Mosse «Evo» sulla forma base di una linea: scartate dal generatore (Zanzì non parte più
      con Velenoshock, Cavedì senza Correntina, Cignalò senza Fangobomba). ⚠️ Sono refusi delle tre schede
      wiki: la riga «Evo» andrebbe spostata sulla scheda dell'evoluzione.
- [x] L7. (15/11) Borsa in lotta: mostra gli strumenti posseduti che servono in lotta, con la descrizione;
      per Pozione e Antidoto si sceglie il Pokémon, anche uno in panchina. Usarli costa il turno.
**Bilanciamento**
- [x] L8. (15/11, deciso da Jacopo: «Venagrox e Segaccio sono troppo, Banconio molto raro e a livelli
      bassi») Monticelli: Pito, Tamburino, Anicino, Banconio al 3% al livello 7. Tolto Segaccio anche dai
      selvatici di Borgo Chiaro (→ Ciucì) e Borgo Solestà (→ Tamburino). Restano con Segaccio due
      allenatori: Gino a Monticelli (livello 5) e il ciclista di Borgo Chiaro (livello 9).
      ⚠️ Il bilanciamento di prima si appoggiava a quei selvatici (tanta esperienza e un compagno
      fortissimo da catturare): per tenere gli stessi livelli alle palestre l'esperienza passa da ×1,8 a
      ×2,2. Con 200 partite: Hills 95% / 54% / 95% (Basilino / Puledrotto / Tuffito), Riccio 98% / 53% /
      77%; livello più alto 16-17 e 22-25. Puledrotto è la «modalità difficile»: Hills ha un Roccia e
      Riccio è tutto Acqua. Da decidere insieme a K22.
- [x] L9. (16/11, Jacopo: «Mucillax correggilo») In palestra a Castel di Lama Mucillax (evolve dal 18) era al
      livello 9-10: ora c'è Alghetta, la sua forma base, agli stessi livelli. ⚠️ Restano sotto il livello
      d'evoluzione, non toccati: il Pozza di Hills (11, evolve al 21), l'Ombrellone di Riccio (20, evolve
      al 22) e, fra i selvatici, Caìta a Castel di Lama (11-12, evolve al 20) e Scoglierax sulla costa
      (18-19, evolve al 30).
      Bilanciamento dopo il cambio (200 partite): Hills 98% / 70% / 98% (Basilino / Puledrotto / Tuffito),
      Riccio 98% / 44% / 58%. Riccio è sceso perché Alghetta dà meno esperienza di Mucillax.
**Schermate**
- [x] L10. (15/11) Pokédex: l'elenco arriva fino all'ultimo numero incontrato; chi non si è mai visto è una
      riga vuota, senza sagoma.
- [x] L11. (15/11) L'etichetta dello stato compare con l'annuncio (`battle.shown.allyStatus/enemyStatus`).
- [x] L12. (15/11) La descrizione della mossa sparisce quando si esce dal bottone o dal menu mosse.
- [x] L13. (15/11) Schermata titolo: su e giù spostano il cursore fra le voci, Invio/A sceglie.
- [x] L14. (15/11) Telefono: nel titolo e nella lista del menu la croce sposta il cursore e A sceglie la voce.
      Dentro le pagine (Borsa, Squadra…) si tocca ancora la voce.
- [x] L15. (16/11) Nelle stanze condivise in alto c'è il nome dell'edificio da cui si è entrati
      (`save.roomName`, `locationName()`): «Chiesa dell'Immacolata», «Little Bar», «Casa popolare».
- [x] L16. (16/11) Dissolvenza anche in uscita: lo schermo va a nero in 170 ms, a nero pieno si cambia mappa
      (`changeMap`), poi la nuova affiora.
**Attrezzi**
- [x] L17. (15/11) `gioca.mjs` apre il gioco con `?debug=1&veloce=8`: passi, attese di lotta e dialoghi
      durano un ottavo (`pace()` in game.js). `--lento` per la velocità vera.
- [x] L18. (15/11) `gioca.mjs` preme i bottoni con `press()`: se al loro posto sullo schermo c'è altro lo
      segnala come problema («non si può toccare: coperto da …»).
- [ ] L19. Git avvisa a ogni commit sui fine riga (LF/CRLF): un `.gitattributes` lo zittisce.

## M. Segnalate da Jacopo il 15/11 notte
- [x] M1. (15/11) Macchia viola sotto il DJ: era il foglio, non il gioco. Le righe di `dj.png` avevano un
      passo di ~28 pixel invece di 32, quindi nella cella della vista di lato entrava il cappello della
      vista sotto. Stesso difetto, più piccolo, su Ivo, Steven, congressista, buttafuori, ciclista,
      turista. `tools/allinea-npc.py` rimette ogni vista nella sua cella con i piedi sulla riga 28 (si
      può rilanciare: i fogli a posto restano identici). Riallineati 23 fogli su 32.
- [x] M2. (15/11) Camminata, primo giro in codice: Oliver passa da 22 a 26 pixel d'altezza (come gli altri),
      il corpo sale di un pixel nei fotogrammi di passo, e tutti i personaggi hanno un'ombra a terra che
      resta ferma. Piedi di tutti sulla stessa riga (prima Oliver stava 3 pixel più in basso degli NPC).
      Da giudicare giocando. Se non basta: rifare il foglio con un passo esagerato (ginocchio alto, gambe
      ben aperte, braccia larghe) e polvere quando corre.

## N. Decisioni di Jacopo del 16/11
- [x] N1. «Segaccio lascialo solo a un allenatore, difficile da raggiungere»: resta al ciclista Renzo di
      Borgo Chiaro (Puledrotto 8, Segaccio 9), spostato in una radura a nord-est chiusa da due file di
      alberi, con un solo varco in (54, 8). Gino a Monticelli ora ha Pito 5 e Tamburino 6.
- [x] N2. `gioca.mjs`: il passo del giocatore automatico rilascia il tasto appena il passo parte. Tenendolo
      fino in fondo ne concatenava un secondo, e a velocità di prova Oliver usciva dalla chiazza d'erba
      («400 passi e nessun incontro», ogni volta su una mappa diversa: falso allarme).

## D. Suono (dopo)
- [ ] D1. Effetti chiptune e 3-4 temi (città, percorso, lotta, vittoria) generati in WebAudio.

## Ordine
A1 → B0 (decisione) → C1-C2 (non dipendono dai tile) → B1-B3 → C3-C4 → B4 → A2-A3 → D.
Ogni blocco: test verdi, `build-gioco.mjs`, verifica in Chrome, commit; il push è la pubblicazione.

## Vincoli
- Resta statico, zero dipendenze, giocabile da `file://`: niente Phaser o simili — il motore c'è già,
  manca l'arte. Un framework costringerebbe a riscrivere 70 KB di `game.js` per lo stesso risultato.
- Niente tile estratti dai giochi ufficiali: il sito è pubblico. Arte originale o con licenza libera.

---

# Piano: dalla trama "prime due palestre" a una demo giocabile

Approvato il 20/08/2026; riscritto il 20/08/2026 dopo il completamento dei punti 1-3.

## Fatto (20/08/2026, commit 795bf80 → eb357db)
- Demo originale congelata in `Wikascolemon/demo/` (online a `/demo`).
- `Trama/bibbia.md`: 8 palestre, cast con nomi di gioco, percorso, squadre, specie nuove (proposte).
- `Pokemon_Ascoli/ARCHITETTURA.md`: contratti fra moduli.
- Fonte unica: `tools/build-dex.mjs` → `species.js` (57) + `moves.js` (274) dalla wiki; `data.js` senza specie.
- Moduli puri con test: `battle.js` (Gen 3: stati, critici, STAB, priorità, PP, IA, cattura, exp), `events.js` (flag, script, runner), `trainers.js` (15 classi, 8 allenatori, 2 palestre).
- `game.js` integrato: lotte allenatori con sguardo, soldi, bar-cura, tabacchi, medaglie, scheda Allenatore, save v2 con migrazione, Bobby che dà lo starter per luogo.
- Configuratori: mappa vera (POI Palestra + precompila 8); pixel (strumenti Allenatore e Palestra, validazione, export/import → override `pokemonAscoliTrainersV1`).
- Verifica in Chromium headless: partita reale, 2 bug corretti; 7 suite verdi.

## Piano di implementazione F3 → D (flottiglia) → D4 → B1

Regole della flottiglia: Fable orchestra; τ facile → Sonnet, medio → Opus, difficile → Fable.
Ogni agente possiede file disgiunti, non committa, lascia i test verdi; dopo ogni ondata verifica
scettica in Chromium e commit.

### F3. Online subito a `/gioco` (sequenziale, 1 agente)
- [x] F3.1 τ=facile/Sonnet — `tools/build-gioco.mjs`: copia in `Wikascolemon/gioco/` i file di gioco
      (`index.html`, `game.js`, `data.js`, `species.js`, `moves.js`, `trainers.js`, `battle.js`, `events.js`,
      `styles.css`, `configuratore.*`, `assets/`, `README.md`), cancellando prima la destinazione;
      verifica che i link wiki `../<id>.html` risolvano da lì (→ `Wikascolemon/<id>.html`).
      `tests/regression.mjs`: se `Wikascolemon/gioco/` esiste, i file devono essere identici ai sorgenti
      (così nessuno edita la build a mano). → verifica: `node tools/build-gioco.mjs && node tests/regression.mjs`.
- [x] F3.2 τ=facile/Sonnet — `Wikascolemon/index.html`: riquadro «Gioca» con due link (`gioco/` = in
      sviluppo, `demo/` = demo originale) nello stile della pagina; `README.md` della wiki idem.
- [x] F3.3 Orchestratore — commit, push, controllo che https://g95g95.github.io/Wikascolemon/gioco/ parta
      (title screen, nuova partita, Bobby).

### D0. Preparazione per la flottiglia (sequenziale, prima di D1-D2)
- [x] D0.1 τ=medio/Opus — spezzare `data.js`: ogni mappa in `maps/<id>.js` che fa
      `window.PokemonAscoliMaps = window.PokemonAscoliMaps || {}; window.PokemonAscoliMaps.<id> = {...}`
      usando helper condivisi in `maps/_helpers.js` (`building, rect, zone, transition, npc, city, wide, tall`);
      stesso split per gli allenatori: `trainers/<mapId>.js` che estende `window.PokemonAscoliTrainers.trainers`
      con `Object.assign` (classi e gyms restano in `trainers.js`);
      `data.js` tiene tile/start/items e fa `maps: window.PokemonAscoliMaps`; `index.html`/`configuratore.html`
      caricano `maps/_helpers.js` + un `<script>` per mappa + un `<script>` per file allenatori;
      `tests/regression.mjs` e `tests/trainers.test.mjs` caricano i file in vm e tolgono il vincolo «7 mappe» (→ «≥ 7»).
      `tools/build-gioco.mjs` copia anche `maps/` e `trainers/`. → verifica: tutti i test verdi, gioco identico a prima.
- [x] D0.2 τ=facile/Sonnet — `drawTile` in `game.js`: nuovi tile `sabbia`, `mare` (blocca, come water),
      `pendio` (percorribile, righe oblique), `asfalto`, `binari` (blocca), `ghiaia`, `pavimento` (interni),
      `albero` (già blocca, ora disegnato); stessa palette Gen 3; il configuratore li elenca nel select
      `tileType` e in `colorForTile`. → verifica: `node --check`, screenshot in Chromium di una mappa di prova.
- [x] D0.3 τ=facile/Sonnet — `tests/maps.test.mjs`: per ogni mappa, oltre ai controlli esistenti: ogni
      `door` adiacente all'edificio e percorribile; tabella incontri con livelli dentro la fascia dichiarata
      in `map.levelRange` (nuovo campo `[min,max]`); ogni allenatore di quella mappa dentro i limiti e su
      cella percorribile; ogni script/`when` valido (`validateScript`); percorso a piedi BFS dalla stazione
      a ogni mappa raggiungibile (ignorando `when`). Il test gira già su Ascoli.
- [x] D0.5 τ=medio/Opus (richiesta del 20/08: «quartieri troppo piccoli») — scala ×3 delle 7 mappe
      (`city` 144×108, `wide` 180×120, `tall` 144×120) con `tools/scale-maps.mjs`, cornice e boschetti di
      `albero`, `levelRange`, BFS di raggiungibilità in `regression.mjs`.
- [x] D0.6 τ=medio/Opus (richiesta del 20/08: «scritte sgranate») — etichette dei luoghi in un livello HTML
      `#labelLayer` sopra il canvas invece di `fillText` sul canvas 240×160.
- [x] D0.4 Orchestratore — `Trama/bibbia.md` §3 → tabella di consegna per agente: id mappa, dimensioni,
      mappe confinanti con coordinate dei passaggi (decise QUI, così due agenti vicini combaciano),
      landmark, specie e livelli, allenatori (classe, squadra, posizione indicativa), script richiesti.
      Le coordinate dei passaggi sono l'unico accoppiamento fra agenti: vanno fissate prima.

### D1-D2. Mappe — ondata parallela (un agente per mappa: `maps/<id>.js` + `trainers/<id>.js`)
Ondata eseguita il 20/08/2026 (10 agenti, commit 3a6e40b), verificata (ca5e4bb). Tutte le righe ✅.

| Agente | Mappa | τ/modello | Note |
|---|---|---|---|
| D1-a | `porta_maggiore` + `centro_storico` (ritocco) | medio/Opus | Bar Callare Centro, Ventidio con `door` + script «chiuso per riprese» → flag `ventidio_visto`; corriera per Ripatransone alla stazione (`transition` con `when`) |
| D1-b | `campo_parignano` + `porta_cartara` (ritocco) | facile/Sonnet | Happy Coffee Centro; cartelli «Sant'Emidio alle Grotte» / «Rio Castellano» come luoghi-starter (lore, lo starter lo dà Bobby) |
| D2-a | `ripatransone` | medio/Opus | colline con filari, piazza, bar; incontri Pef'na, Pətò raro; 1 allenatore; solo corriera |
| D2-b | `marino_del_tronto` | medio/Opus | Salaria «Percorso 1», L4-7; 3 allenatori; `when:{flag:'ventidio_visto'}` all'ingresso da Monticelli |
| D2-c | `oasi` | medio/Opus | laghetto, canneto, L5-8; 2 allenatori; incontri in acqua (pesca) |
| D2-d | `maltignano` | medio/Opus | salita a tornanti con `pendio`, L7-10; 3 allenatori + rivale Nando (script, lotta 2) |
| D2-e | `castel_di_lama` + `palestra_castel_di_lama` (interno) | difficile/Fable | città + edificio Free Spirit con `interior:'gym'` → warp nell'interno; interno con 2 allievi e Hills; script medaglia 1 + MT; dialogo post-sconfitta |
| D2-f | `spinetoli_centobuchi` | facile/Sonnet | pianura, L12-16; 4 allenatori; ingresso con `when:{badge:1}` |
| D2-g | `costa` | difficile/Fable | Ristoro al Porto (bar), spiaggia con `sabbia`/`mare`, L15-19; 5 allenatori; script Ivo e Teo (agguato respinto); passaggio allo Jonathan |
| D2-h | `jonathan` + `palestra_costa` (interno) | difficile/Fable | discoteca: 3 Bro della Security a catena, rivale Nando (lotta 3) all'ingresso, Riccio; medaglia 2; titoli di coda della demo (overlay `creditsScreen`: unico tocco a `game.js`/`index.html`, assegnato solo a questo agente) |

Ogni agente: legge la riga di D0.4, `ARCHITETTURA.md`, una mappa esistente come modello; consegna mappa,
allenatori, script; `node tests/*.mjs` verdi; screenshot della mappa dal configuratore.
- [x] D-verifica τ=difficile/Fable — playthrough in Chromium stazione → medaglia 2 (con livelli forzati),
      controllo dei passaggi fra mappe adiacenti, dei blocchi `when`, di ogni allenatore (sguardo), delle
      due palestre. Poi commit.

### D4. Script di trama trasversali (sequenziale, dopo D1-D2)
- [x] D4.1 τ=medio/Opus — intro: arrivo in treno (schermata nera → binari → Bobby che aspetta), nome
      giocatore (prompt nell'overlay titolo), Steven ed Elena al bar che spiegano il piano (3-4 pagine),
      Bobby: scelta del luogo (già fatto) + benedizione. Rivale Nando, lotta 1 subito fuori dal bar.
- [x] D4.2 τ=facile/Sonnet — testi degli NPC di colore delle 7 mappe di Ascoli riallineati alla trama
      (degrado, bande, bar chiusi), 2-3 NPC per mappa.
- [x] D4.3 τ=medio/Opus — tabella `Trama/flag.md`: tutti i flag usati, chi li imposta, chi li legge;
      test che ogni flag letto sia impostato da qualche script (e viceversa).

### B1. Specie nuove (parallela, 4 agenti + 1 per le mosse; nessun file in comune)
Numeri **#057-#064** (#055 Vlurde e #056 Moccolo presi il 20/08). Nomi da confermare da bibbia §5.
Eseguita il 20/08/2026: pubblicate come #060-067 (un'altra sessione aveva preso #057-059 nel frattempo: rinumerate al merge), tabelle incontri aggiornate (06dd129). Nota: Sorcì/Sorcione e Cavedì/Cavedòne sono mono-tipo come da bibbia; Ciuciòne ha una mossa esclusiva «Bricioleria» catalogata.
⚠️ **I numeri di questa sezione sono quelli del piano del 20/08 e non valgono più**: dal 22/08/2026 la linea sta a #061-#068 (Trecaciare #054 ha spostato di uno tutto il blocco da Pətò in poi). I numeri veri sono nei file di `Wikascolemon/`, non qui.

| Agente | Linea | τ/modello |
|---|---|---|
| B1-a | #057 Ciucì → #058 Ciuciòne (Normale/Volante, 245→400, ev. L18) | medio/Opus |
| B1-b | #059 Sorcì → #060 Sorcione (Normale, 235→390, L20) | medio/Opus |
| B1-c | #061 Zanzì → #062 Zanzarax (Coleottero/Veleno, 220→385, L10) | medio/Opus |
| B1-d | #063 Cavedì → #064 Cavedòne (Acqua, 240→410, L25) | medio/Opus |
| B1-e | catalogare le 7 mosse inventate in `tools/moves-catalog.json` + decidere in `dex-overrides.json` quali evoluzioni non standard supporta la demo (night/friendship/item) e quali restano lore | difficile/Fable |

Ogni agente B1-a..d: skill `crea-scheda` (artwork via `codex exec`), learnset coerente con
`moves-catalog.json`, bozza in `schede _Pokemon/`, NON pubblica. L'orchestratore pubblica in sequenza con
`pubblica-scheda` (index/README/dexnav sono file condivisi), rigenera il dex, aggiorna `trainers/` (Hills
usa `zanzi` al posto del secondo Mucillax) e le tabelle incontri di Marino/Oasi/Maltignano/Rio Castellano.
- [x] B1-verifica — `node tools/build-dex.mjs`, test verdi, 8 schede online.

### E. Asset
- [x] E1. Sprite battaglia front/back per le specie usate nella demo: 33 linee generate il 20/08 con Codex (48 specie coperte su 48 usate).
- [x] E2. (parziale: 17 fogli su 23 — mancano `bro_security`, `dj`, `turista`, `congressista`, `rivale`, `capopalestra`: quota Codex esaurita fino al 23/08; il motore ripiega sui rettangoli colorati) Sprite overworld 4 direzioni (`assets/npc/<sprite>.png`, formato di `oliver-sheet.png`) per Bobby, Steven, Elena, Nando, Hills, Riccio e per le 15 classi; `game.js` li carica già se esistono.
- [ ] E3. Icone medaglie, schermata titolo, suono (opzionale — non fatto).

### F. Rifinitura e pubblicazione
- [x] F1. (coperto da D1-D2 e D4.2; rifinitura redazionale ancora possibile) Testi e dialoghi definitivi di tutti gli NPC della demo (italiano con colore ascolano).
- [x] F2. (`tools/simulate-balance.mjs`, exp ×1.8, Hills L9-12) Bilanciamento: L14-15 alla 1ª palestra, L21-22 alla 2ª senza grinding; curva exp cubica già attiva.
- [x] F3. Build in `Wikascolemon/gioco/` + link dall'indice della wiki; deploy. (Può essere anticipata per far provare lo stato attuale.)
- [x] F4. (`tests/e2e/`, PLAYTHROUGH OK in ~14 min il 20/08) Test di playthrough scriptato in Chromium (riusare lo script del verificatore dalla scratchpad, portarlo in `tests/e2e/` con `playwright-core` come dipendenza di sviluppo opzionale) che percorre stazione → 2ª medaglia.
- [x] F5. Aggiornare `CLAUDE.md`, README del gioco, brief.

### G. Roadmap oltre la demo (non in questo piano)
Palestre 3-8, sottotrama San Giacomo, Polesio e Di Silvestro, Lega, leggendario (picchio/Sibilla/Pretalien), porting a pokeemerald-expansion.

## Ordine
F3 → D0 → D1-D2 (flottiglia, 10 agenti) → D-verifica → D4 → B1 (flottiglia, 5 agenti) → E → F1-F2 → F4-F5.

## Criteri di accettazione della demo
- Si gioca da `file://` e da GitHub Pages, zero dipendenze.
- Trama eseguibile come in `Trama/trama_prime_due_palestre.md`.
- Nessun nome di persona reale nei testi di gioco.
- Tutti i dati di gioco da JSON/JS generati o validati dai test.

---

# Piano: Cerqua (evoluzione di Totera) → #044, con slittamento di +1 di tutto il blocco successivo

⚠️ *Verbale di un piano già eseguito il 20/08/2026: la tabella qui sotto fotografa quella rinumerazione. Il 22/08 ce n'è stata un'altra (Trecaciare #054), quindi da #054 in su questi numeri sono superati.*

Da fare, **non ancora fatto**. Annotato il 20/08/2026 su richiesta di Jacopo.

Cerqua è l'evoluzione di **Totera (#043)** e va messa subito dopo, quindi prende il **#044**,
che oggi è di Pito. Tutto ciò che sta da #044 in su slitta avanti di uno. **#150 Pretalien
non si tocca** (è fuori blocco, numero riservato per il leggendario).

## Rinumerazione

| Oggi | Domani | Pokémon |
|---|---|---|
| — | **#044** | **Cerqua** (nuova, da scrivere) |
| #044 | #045 | Pito |
| #045 | #046 | Pozza |
| #046 | #047 | Umito |
| #047 | #048 | Segaccio |
| #048 | #049 | Venagrox |
| #049 | #050 | Ciccharizard |
| #050 | #051 | Cignalò |
| #051 | #052 | Bracignale |
| #052 | #053 | Caciara |
| #150 | #150 | Pretalien (invariato) |

⚠️ Il blocco #044-#049 sono le sei schede più vecchie della wiki (i tre starter originari più
Segaccio, Venagrox, Ciccharizard): erano "riservate per disegno" e finora mai toccate. Con
questo giro hanno smesso di esserlo: la nota sulla numerazione in `CLAUDE.md` è stata aggiornata
(diceva "#044-049 taken", ora dice "#045-050 taken, #044 reserved for Cerqua").

## Task

**Piano completato il 20/08/2026.** Rinumerazione e scheda di Cerqua pubblicate.

- [x] 1. Scritta la scheda di **Cerqua** (arrivata già pronta in Downloads, artwork incorporato):
      Erba/Terra, "Pokémon Quercia", evoluzione di Totera dal livello 36, 485 di totale
      (90/100/120/60/85/30). Validata: somma statistiche giusta, barre `round(v/150*100)%`
      corrette su tutte e sei, efficacie ricalcolate a mano dalla type chart e coincidenti
      (Ghiaccio 4×, Fuoco/Volante/Coleottero 2×, Terra/Roccia ½×, Elettro 0×), ancore del
      sommario tutte esistenti, nessun asset esterno.
- [x] 2. Rinumerate le **9 schede** da Pito a Caciara, +1 ciascuna (4 punti per file).
- [x] 3. Dexnav ripuntate: il "successivo" di **Totera** e il "precedente" di **Pito** ora
      passano da Cerqua #044. Sistemata anche l'**incoerenza di contenuto**: la scheda di
      Totera dichiarava "Totera non si evolve" in tre punti (intro, riquadro Evoluzioni,
      card dell'indice) — ora mostra la catena a due stadi verso Cerqua.
- [x] 4. Aggiornati `index.html` (card + riga dell'indice rapido, in posizione numerica) e la
      tabella del `README.md`. Nessuna classe `.t-<tipo>` nuova: `.t-erba` e `.t-terra`
      c'erano già sia nell'indice sia in `totera.html`.
- [x] 5. Bozze in `schede _Pokemon/` allineate, tabella della skill `crea-scheda` aggiornata
      (#044 Cerqua ✅, primo libero #054), skill `pubblica-scheda` e `CLAUDE.md` idem.
- [x] 6. Commit + push, deploy verificato.


## Criteri di accettazione

- Nessun numero duplicato, nessun buco: #001-#053 contigui + #150 invariato.
- Ogni dexnav punta al vicino corretto in entrambe le direzioni.
- Nessun riferimento residuo alla vecchia numerazione in HTML, README, index o skill.

---

# Piano: ridurre i quartieri della demo Pokémon Ascoli a scala Gen 3

Le sette mappe sono 256×160 tile (~270 schermate ciascuna): la città sembra vuota per aritmetica.
Target: 40×30 – 60×40 tile per quartiere, stessi landmark, stessi collegamenti.

## Task

- [x] 1. `data.js`: ridisegnare le 7 mappe (48×36 città, 60×40 Monticelli e Porta Cartara) con strade, acque, ponti, edifici, piazze, etichette, zone incontro, passaggi reciproci e NPC alle nuove coordinate; `start`/`respawn` sulla strada davanti alla stazione → verifica: `node tests/regression.mjs`.
- [x] 2. `game.js` + `configuratore.js`: chiave di configurazione `V2` (le vecchie override in localStorage puntano a coordinate 256×160) e guardia in `startSession`: salvataggio con posizione fuori mappa o bloccata → ripristino a `data.start` → verifica: salvataggio vecchio non lascia il giocatore dentro un muro.
- [x] 3. `configuratore.js`: canvas dimensionato sulla mappa corrente (scala 16 px/tile), griglia per tile, clamp del cursore su `width/height` reali invece dei fissi 255/159 → verifica: apertura configuratore, click sull'ultimo tile.
- [x] 4. `tests/regression.mjs`: asserzioni su dimensioni 40-60 × 30-40, oggetti dentro i limiti, spawn/start non su acqua o edificio → verifica: test verdi.

## Criteri di accettazione

- Ogni quartiere è fra 40×30 e 60×40; landmark richiesti dal test invariati; percorso a piedi fra tutti i quartieri possibile.
- Test verdi; nessuna dipendenza aggiunta; nessuna feature nuova al motore.

---

# Piano: Gioco "Pokémon GO del Piceno" (virtuale-prima, predisposto al GPS)

Cartella di lavoro: `Mappa_Pokemon/`. Due file HTML + un file dati condiviso.
La mappa esistente (`mappa_piceno_1.html`, PNG 1024×640 in base64) è il mondo di gioco.

## Architettura

- `Mappa_Pokemon/mappa_piceno.js` — la base64 della mappa estratta in una costante condivisa (evita di duplicare ~850 KB in ogni file).
- `Mappa_Pokemon/configuratore.html` — **editor SVG della mappa** (il pezzo fondamentale):
  - mostra la mappa come sfondo di un `<svg viewBox="0 0 1024 640">`;
  - click sulla mappa per creare punti/zone di spawn (cerchio con raggio regolabile), assegnando: Pokémon (lista: Pito, Pozza, Umito, Segaccio, Venagrox, estendibile), rarità/probabilità, note;
  - stessi strumenti per piazzare luoghi speciali: PokéStop, palestre, laboratorio del Professore;
  - i dati vivono in `localStorage` durante l'editing; pulsanti **Esporta JSON** (download di `mappa_dati.json`) e **Importa JSON**;
  - campo opzionale per la calibrazione GPS: coordinate lat/lon di 2 punti di riferimento noti (es. Ascoli e San Benedetto) → basteranno per la proiezione lat/lon→pixel della fase GPS.
- `Mappa_Pokemon/gioco.html` — il gioco:
  - mappa + marcatore giocatore mosso con frecce/tap (modulo "position provider": oggi tastiera, domani Geolocation API senza riscritture);
  - entri in una zona di spawn → possibile incontro → schermata di cattura semplice (artwork + tap sulla ball a timing);
  - Pokédex: i catturati sbloccano il link alla scheda wiki corrispondente;
  - salvataggio in `localStorage` (catture, inventario);
  - carica i dati di spawn: default incorporato nel file + pulsante "Importa JSON dal configuratore".

## Task

- [x] 1. Estrarre la base64 della mappa in `mappa_piceno.js` → verifica: una pagina di prova la mostra identica all'originale.
- [x] 2. Costruire `configuratore.html`: sfondo SVG + creazione/spostamento/cancellazione di zone spawn e POI, pannello proprietà (Pokémon, raggio, rarità) → verifica: piazzo 3 zone, ricarico la pagina, sono ancora lì (localStorage).
- [ ] 3. Export/Import JSON nel configuratore → verifica: esporto, svuoto localStorage, importo, tutto torna.
- [ ] 4. Costruire `gioco.html`: mappa, movimento a frecce (+ tap su mobile), collision con le zone di spawn → verifica: entrando in zona compare l'incontro.
- [ ] 5. Cattura: schermata incontro con artwork, lancio ball a timing, esito cattura/fuga → verifica: cattura registrata in localStorage.
- [ ] 6. Pokédex in-game: griglia dei catturati con link alle schede wiki → verifica: link corretti, non-catturati oscurati.
- [ ] 7. Seed iniziale dei dati: zone coerenti con la wiki (linea di Pito ad Acquasanta, Segaccio a Offida/Polesio, Venagrox nelle fogne di Venagrox... cioè Ascoli) → verifica: giro di prova completo.
- [ ] 8. Predisposizione GPS: campo calibrazione nel configuratore + stub `positionProvider` con Geolocation dietro un toggle (non attivo di default) → verifica: il toggle non rompe la modalità frecce.

## Criteri di accettazione

- Tutto statico, zero dipendenze esterne, funziona da `file://` e su GitHub Pages.
- Il configuratore permette di piazzare Pokémon sulla mappa e il gioco li usa senza toccare il codice (via JSON).
- Il passaggio futuro al GPS richiede solo di attivare il provider Geolocation, non riscritture.

---

# Piano: scheda Pokédex di Venagrox

- [x] Usare `segaccio_6.html` come base strutturale e mantenere stile, impaginazione responsive e formato autosufficiente con immagine incorporata.
- [x] Definire Venagrox come Pokémon singolo #048, categoria Trattore, tipo Acciaio/Terra, con statistiche, resistenze, abilità e mosse coerenti con la descrizione.
- [x] Generare con GPT Image 2 un artwork originale in stile creatura da enciclopedia di mostri: gigantesco trattore antropomorfo rurale, massiccio e minaccioso, senza loghi, testo o personaggi reali.
- [x] Costruire `venagrox.html`, incorporando l'artwork e adattando tutte le sezioni narrative: grugniti, riparazione delle fogne, critica analitica, produzione di carni e salumi, paura di Zio Peppe e Nonna, mossa finale Armageddon e difesa a base di piombo in chiave fantastica.
- [x] Aggiornare soltanto i collegamenti di navigazione necessari nella scheda precedente e AGENTS.md solo se presente e se emerge una nuova regola di business da documentare.
- [x] Verificare HTML, asset incorporati, collegamenti locali, encoding UTF-8 e contratto responsive; eseguire i controlli di regressione disponibili su tutte le schede esistenti.
- [x] Correggere la mancata visualizzazione dell'artwork sostituendo la variabile CSS sovradimensionata con due elementi `<img>` JPEG incorporati e rigenerando Venagrox in stile più pokemonizzato.
- [ ] Controllare manualmente la resa visiva desktop/mobile: il browser automatico non può aprire URL `file://` per policy di sicurezza.

## Criteri di accettazione

- `venagrox.html` si apre senza dipendenze esterne e replica fedelmente il template delle schede esistenti.
- L'artwork rappresenta chiaramente Venagrox ed è salvato/incorporato nel progetto.
- Tutti gli elementi richiesti compaiono nella scheda in tono Pokédex satirico ma coerente.
- Le quattro schede esistenti restano valide e non subiscono modifiche estranee.

---

# Piano: scheda Pokédex di Ciccharizard

- [x] Usare `venagrox.html` come base strutturale, mantenendo stile, navigazione, impaginazione responsive e formato autosufficiente con immagini incorporate.
- [x] Definire Ciccharizard come Pokémon singolo #049, barista elegante e colto, ibrido ornitorinco/gatto in frac, con tipi, statistiche, abilità e mosse coerenti con l'evocazione di spiriti notturni e con il suo potere centrale di ascolto e partecipazione.
- [x] Trattare la sua durezza verso le minoranze etniche come un difetto contraddittorio e criticabile del personaggio, contrapponendolo alla sua disponibilità a difenderle quando subiscono un torto, senza contenuti degradanti o stereotipi.
- [x] Generare con la modalità integrata di ImageGen un artwork originale in stile creatura da enciclopedia di mostri: elegante barista notturno metà ornitorinco e metà gatto, in frac, circondato da spiriti antichi; niente testo, loghi o personaggi reali.
- [x] Creare `ciccharizard.html`, salvare gli asset sorgente nel progetto e incorporarli nella scheda; ambientare habitat e attività nei locali notturni del centro di Ascoli Piceno.
- [x] Aggiornare soltanto i collegamenti di navigazione necessari, in particolare il passaggio da `venagrox.html` a `ciccharizard.html`; aggiornare `AGENTS.md` solo se presente e se emerge una nuova regola di business.
- [x] Verificare HTML, asset incorporati, link locali, encoding UTF-8 e resa responsive; eseguire i controlli di regressione disponibili su tutte le schede.

## Criteri di accettazione

- `ciccharizard.html` si apre senza dipendenze esterne e replica fedelmente il formato delle schede esistenti.
- L'artwork rappresenta chiaramente Ciccharizard ed è salvato e incorporato nel progetto.
- Tutti i tratti richiesti compaiono in tono Pokédex satirico, con la discriminazione trattata come difetto e non celebrata.
- Le schede esistenti restano valide e ricevono solo l'eventuale modifica minima alla navigazione.

---

# Piano: mappa vettoriale del Piceno in stile videogioco di mostri

## Direzione approvabile

- Usare lo screenshot fornito soltanto come riferimento geografico: area da Ascoli Piceno alla costa adriatica, con rilievi a ovest, valle del Tronto, centri abitati e viabilità principale.
- Creare un'illustrazione originale da videogioco top-down, con forme semplificate, colori naturali saturi, boschi, montagne, fiume, strade e città leggibili; nessun elemento dell'interfaccia Google Maps e nessun asset ufficiale Pokémon.
- Consegnare la base come vero SVG a livelli, non come immagine raster convertita: terreno, acqua, rilievi, vegetazione, strade, insediamenti, etichette e POI restano modificabili separatamente.
- Mantenere, se recuperabile, il `viewBox="0 0 1024 640"` della mappa precedente per non invalidare coordinate, spawn e POI già configurati.

## Task

- [x] 1. Recuperare il contesto reale in `../Mappa_Pokemon/`: verificare la vecchia mappa, il configuratore e le coordinate esistenti prima di modificare l'integrazione.
- [x] 2. Definire la gerarchia SVG e una palette originale coerente con un gioco di cattura mostri: mare, pianura, colline, Appennini, fiume Tronto, boschi, strade, città e landmark.
- [x] 3. Disegnare la nuova mappa vettoriale del Piceno nello stesso sistema di coordinate 1024×640 della mappa precedente, con dettaglio maggiore nelle aree utili al gioco e semplificazione nelle zone di contorno.
- [x] 4. Integrare l'SVG come sfondo sostitutivo nel configuratore e nella pagina di test, mantenendo separato il livello interattivo di spawn e POI.
- [ ] 4b. Collegare lo stesso SVG a `gioco.html` quando verrà realizzato: il file di gioco non esiste ancora.
- [x] 5. Aggiornare solo la documentazione di progetto necessaria; `AGENTS.md` non è presente e non sono state introdotte nuove regole di business.
- [x] 6. Eseguire i test di regressione disponibili e controlli specifici: validità SVG/HTML, assenza di dipendenze esterne, compatibilità statica, coordinate invarianti, resa desktop/mobile e leggibilità con overlay di gioco.

## Criteri di accettazione

- La mappa è un SVG realmente editabile e scalabile senza perdita, non contiene screenshot, tile o immagini incorporate.
- La geografia del Piceno rimane riconoscibile e coerente con il riferimento, ma l'aspetto è un'illustrazione originale da videogioco.
- Spawn, POI e movimento del giocatore restano nello stesso sistema di coordinate o vengono migrati in modo verificabile.
- La nuova base sostituisce la vecchia mappa nel configuratore senza rompere salvataggi o schede Pokédex ed è pronta per il futuro `gioco.html`.
- Tutti i controlli di regressione passano e la resa è verificata almeno a 1024×640, desktop widescreen e mobile.

---

# Piano: editor degli elementi territoriali nel configuratore

## Comportamento previsto

- Separare visivamente la toolbar in strumenti di gioco e strumenti territoriali, senza cambiare le funzioni esistenti.
- Aggiungere tre strumenti: **Montagna**, **Corso d'acqua** e **Struttura**.
- Montagne e strutture si inseriscono con un clic, si trascinano, si ridimensionano e si eliminano come gli elementi già presenti.
- Le strutture possono essere classificate almeno come edificio, borgo, ponte o torre, con nome e dimensione modificabili.
- I corsi d'acqua si disegnano per punti successivi; il tracciato selezionato mostra vertici trascinabili e permette di modificare nome, categoria (fiume, torrente o canale) e larghezza.
- Disegnare gli elementi territoriali in un livello SVG separato sotto spawn e POI, così non coprono né alterano i dati di gioco.

## Task

- [x] 1. Estendere il modello salvato aggiungendo `territorio`, con migrazione trasparente dei salvataggi versione 1 e conservazione integrale di `elementi`.
- [x] 2. Aggiungere toolbar, modalità di disegno e comandi di conclusione/annullamento per montagne, corsi d'acqua e strutture.
- [x] 3. Implementare il rendering vettoriale originale degli elementi territoriali nel nuovo livello SVG dedicato.
- [x] 4. Estendere selezione, trascinamento, modifica dei vertici, pannello proprietà, eliminazione e riepilogo.
- [x] 5. Verificare la persistenza dopo ricaricamento e la compatibilità con dati già presenti in `localStorage`.
- [x] 6. Eseguire le regressioni: creazione/spostamento/eliminazione di spawn e POI, disegno dei tre elementi territoriali, resa desktop/mobile, assenza di errori browser e validità HTML/SVG.
- [x] 7. Aggiornare la documentazione tecnica necessaria; `AGENTS.md` non è presente.

## Criteri di accettazione

- Il configuratore permette di creare, modificare, spostare e cancellare montagne, corsi d'acqua e strutture senza modificare manualmente l'SVG di base.
- Un corso d'acqua può avere più segmenti e i singoli vertici possono essere riposizionati.
- Gli elementi territoriali persistono al ricaricamento, mentre spawn e POI preesistenti restano invariati.
- Il livello territoriale rimane sotto gli overlay di gioco e usa lo stesso sistema di coordinate 1024×640.
- Il configuratore resta statico, senza dipendenze esterne, e funziona sia desktop sia mobile.

---

# Piano: rendere eliminabili gli elementi già presenti sulla mappa

## Causa e soluzione

- La mappa attuale è caricata come un'unica `<image>`: montagne, città e altri elementi disegnati dentro `mappa_piceno.svg` non possono essere selezionati singolarmente.
- Creare una variante di sfondo contenente soltanto gli elementi bloccati: terreno, mare, campi, strade, cornice, titolo, bussola e decorazioni non modificabili.
- Trasformare gli elementi geografici iniziali in dati territoriali con ID stabili: montagne, città/borghi con etichetta, ponti, landmark e corsi d'acqua.
- Conservare i boschi decorativi nello sfondo bloccato in questa fase; potranno diventare modificabili con un tipo dedicato se richiesto.

## Task

- [x] 1. Creare `mappa_piceno_base.svg`, derivata dalla mappa esistente ma senza duplicare gli elementi che diventeranno modificabili.
- [x] 2. Definire un seed territoriale versione 1 con posizioni e nomi degli elementi iniziali nel sistema 1024×640.
- [x] 3. Migrare i salvataggi esistenti aggiungendo il seed una sola volta, senza alterare spawn, POI o elementi territoriali creati dall'utente.
- [x] 4. Rendere selezionabili, spostabili, modificabili ed eliminabili anche montagne, città/borghi, ponti, landmark e corsi d'acqua iniziali.
- [x] 5. Registrare separatamente gli ID degli elementi base eliminati e aggiungere **Ripristina elementi iniziali**, senza cancellare gli elementi creati dall'utente.
- [x] 6. Verificare che eliminare una città rimuova insieme simbolo ed etichetta e che il ripristino non produca duplicati.
- [x] 7. Eseguire regressioni su vecchi salvataggi, elementi territoriali personalizzati, spawn/POI, ricaricamento, desktop/mobile e assenza di errori browser.
- [x] 8. Aggiornare la documentazione tecnica necessaria; `AGENTS.md` non è presente nel progetto.

## Criteri di accettazione

- Ogni elemento geografico iniziale convertito può essere selezionato ed eliminato come un elemento aggiunto manualmente.
- La cancellazione persiste dopo il ricaricamento ed è reversibile tramite il comando di ripristino.
- Il ripristino reinserisce soltanto gli elementi base mancanti e non modifica gli elementi creati dall'utente.
- Non restano copie visive dell'elemento eliminato nello sfondo SVG.
- Spawn, POI e coordinate 1024×640 rimangono invariati.

---

# Piano: sprite overworld di tutti i Pokémon

## Ambito

- Convertire i 16 Pokémon presenti nelle schede HTML: Banconio, Basilino, Brasero, Cavalbrace, Ciccharizard, Compadrone, Fuocavallo, Pito, Pozza, Puledrotto, Segaccio, Tuffito, Turibasil, Umito, Venagrox e Vescovasil.
- Usare per ogni Pokémon l'artwork principale della relativa scheda come riferimento di identità; i file sorgente duplicati di Ciccharizard e Venagrox non generano output aggiuntivi.
- Applicare la skill locale `.agents/skills/image-to-overworld-sprites/` con la modalità integrata `imagegen` e sfondo antracite `#242628`.
- Salvare gli asset finali come frame separati in `sprite/<pokemon>/`, con nomi `front_1.png`...`front_4.png`, `back_1.png`...`back_4.png`, `left_1.png`...`left_4.png` e `right_1.png`...`right_4.png`.

## Task

- [x] 1. Estrarre in staging gli artwork principali incorporati nelle 16 schede, senza modificare le schede originali.
- [x] 2. Analizzare per ogni Pokémon silhouette, palette e tratti identitari da preservare.
- [x] 3. Generare un foglio 4×4 coerente per ciascun Pokémon: 16 frame, righe fronte/retro/sinistra/destra e quattro pose per direzione.
- [x] 4. Validare ogni foglio per identità, griglia, direzioni, scala, baseline, palette, pixel art e assenza di testo/scenari; effettuare fino a tre tentativi mirati se necessario.
- [x] 5. Dividere ogni foglio validato in 16 PNG individuali e salvarli nella directory dedicata al Pokémon.
- [x] 6. Verificare che `sprite/` contenga esattamente 16 directory e 256 frame PNG finali, tutti leggibili e senza output mancanti o duplicati.
- [x] 7. Eseguire i controlli di regressione disponibili e confermare che nessuna scheda HTML o immagine sorgente sia stata alterata.

## Criteri di accettazione

- Ogni Pokémon ha una directory dedicata sotto `sprite/` contenente esattamente 16 frame PNG separati.
- I frame rappresentano le quattro direzioni e un ciclo di camminata coerente, mantenendo l'organizzazione validata della griglia 4×4 usata in generazione.
- I tratti riconoscibili dell'artwork sorgente restano leggibili e coerenti in tutti i frame.
- Tutti gli asset condividono il linguaggio visivo pixel-art overworld da JRPG portatile dei primi anni 2000, senza copiare personaggi esistenti.
- Le schede e gli asset sorgente restano invariati.

---

# Piano approvato: demo statica "Pokémon Ascoli"

## Ambito della prima demo

- Creare in `Pokemon_Ascoli/` un gioco browser statico, in italiano, senza trama e con ambientazione diurna fissa.
- Usare una griglia reale a celle da 16×16 pixel, visuale top-down originale ispirata ai JRPG portatili di terza generazione, viewport logica 240×160 e scaling senza smoothing.
- Avviare la partita all'uscita della stazione ferroviaria di Ascoli Piceno; mostrare subito la scelta dello starter tra Basilino, Puledrotto e Tuffito al livello 5.
- Usare lo sprite provvisorio di Oliver fornito dall'utente, con movimento cella per cella, quattro direzioni, animazione e telecamera a inseguimento.
- Realizzare sette mappe esterne collegate: Centro Storico, Porta Maggiore, Monticelli, Campo Parignano, Borgo Chiaro, Borgo Solestà e Porta Cartara. Gli interni restano fuori da questa fase.

## Geografia e collegamenti approvati

- Centro Storico: Piazza del Popolo, Piazza Arringo, Cattedrale e Battistero, Palazzo dei Capitani e Teatro Ventidio Basso; incontri urbani a bassa frequenza.
- Porta Maggiore: stazione iniziale, Piazza Immacolata e Ponte di Porta Maggiore; incontri nelle aree verdi e periferiche.
- Monticelli: Ospedale Mazzoni, Little Bar, benzinaio di fronte all'ospedale e Pizzeria Mosè; incontri nelle celle esterne attorno ai quattro luoghi con uguale probabilità.
- Campo Parignano: Cinema Odeon, Chiesa del Sacro Cuore e Sant'Emidio alle Grotte; quest'ultima area è esplorabile, inizialmente vuota e con incontri molto rari.
- Borgo Chiaro: Stadio Cino e Lillo Del Duca e aree esterne circostanti come zona incontri.
- Borgo Solestà: Porta Solestà, Ponte Romano, asse urbano, area verde/sportiva e margine collinare.
- Porta Cartara: Rio Castellano, rive esplorabili con incontri e acqua non attraversabile; ponte pedonale verso il Centro Storico.
- Collegamenti: Centro–Porta Maggiore, Porta Maggiore–Monticelli, Centro–Campo Parignano, Campo Parignano–Borgo Chiaro, Centro–Borgo Solestà, Borgo Solestà–Campo Parignano, Borgo Solestà–Borgo Chiaro, Borgo Chiaro–Porta Maggiore e Centro–Porta Cartara.
- Dimensionare i percorsi per circa due minuti di attraversamento medio per quartiere, mantenendo la geografia riconoscibile ma compressa.

## Sistemi di gioco

- Incontri casuali soltanto nelle celle configurate; tabelle per quartiere con specie, livello minimo/massimo, peso e frequenza modificabili.
- Dati delle schede HTML come fonte per nomi, tipi, statistiche, mosse, livelli ed evoluzioni; usare nella demo i Pokémon base che dispongono di sprite.
- Lotta a turni essenziale con quattro mosse, PS, statistiche e tipi, cambio, borsa, fuga e cattura; niente abilità o effetti avanzati nella prima demo.
- Inventario iniziale: 10 Ball e 5 Pozioni. Squadra massima di sei; catture eccedenti nel Deposito accessibile dal menu.
- Menu: Squadra, Borsa, Pokédex, Deposito, Salva e Impostazioni. Pokédex con sagoma/dati minimi dopo l'avvistamento, dati completi e collegamento alla scheda HTML dopo la cattura.
- Sconfitta totale: ritorno alla stazione, squadra curata e nessuna perdita di strumenti.
- Controlli tastiera/frecce/WASD e comandi touch; salvataggio automatico locale, esportazione/importazione JSON e ripristino.
- Effetti sonori essenziali; musica rimandata.

## Configuratore

- Fornire un editor visuale per selezionare il quartiere e modificare tile, collisioni, passaggi, zone e tabelle incontri, edifici/attività e NPC.
- Salvare le modifiche in `localStorage` e permettere esportazione/importazione JSON compatibile con il gioco.
- Lasciare attività commerciali, livelli, rarità, dialoghi e movimenti NPC modificabili senza intervenire sul codice.

## Task

- [x] 1. Creare struttura statica, dati condivisi e controlli di integrità delle schede/sprite.
- [x] 2. Implementare rendering pixel-perfect, sette tilemap, collisioni, movimento, telecamera e transizioni.
- [x] 3. Integrare sprite provvisorio di Oliver, controlli desktop/touch e schermata starter.
- [x] 4. Implementare incontri, battaglie, cattura, squadra, deposito, inventario e sconfitta.
- [x] 5. Implementare menu, Pokédex, salvataggio automatico ed export/import/reset JSON.
- [x] 6. Implementare configuratore visuale completo e compatibile con i dati del gioco.
- [x] 7. Aggiungere NPC ambientali essenziali e relativi controlli configurabili.
- [ ] 8. Eseguire regressioni automatiche, test browser desktop/mobile e verifica del funzionamento statico.
  - [x] Regressioni automatiche, asset e flusso desktop: avvio, starter, movimento, menu, incontro, lotta, Pozione e cattura.
  - [ ] Ripetere la verifica visiva con viewport mobile: il controllo del browser si è disconnesso durante il cambio di viewport.

## Criteri di accettazione

- Il gioco si avvia senza server e senza dipendenze esterne moderne, funziona da file statici su desktop e mobile e non richiede chiavi API.
- Il giocatore parte dalla stazione, sceglie lo starter e può visitare tutte e sette le mappe, incontrare, combattere e catturare Pokémon.
- Il configuratore modifica realmente il comportamento del gioco tramite dati esportabili e importabili.
- Le schede e gli sprite preesistenti non vengono modificati; i nuovi asset sono originali e separati.
- I test di regressione e i controlli browser previsti risultano superati.

---

# Piano: correggere i lati dei Pokémon durante la lotta

## Causa verificata

- I dati della lotta sono corretti: il Pokémon selvatico usa nome, livello e sprite frontale dell'incontro, mentre il Pokémon della squadra usa i propri dati e lo sprite posteriore.
- Il problema è nel layout: attualmente il Pokémon della squadra è mostrato a sinistra e quello selvatico a destra.

## Task

- [x] 1. Invertire soltanto i due schieramenti visivi: Pokémon selvatico a sinistra e Pokémon della squadra a destra.
- [x] 2. Spostare coerentemente ombre e schede PS, evitando sovrapposizioni e mantenendo leggibili nome, livello e salute.
- [x] 3. Aggiungere una regressione sul contratto di posizionamento dei due schieramenti.
- [x] 4. Eseguire la suite automatica e verificare visivamente una lotta su desktop e mobile.

## Criteri di accettazione

- Il Pokémon incontrato appare a sinistra con lo sprite frontale.
- Il Pokémon già posseduto appare a destra con lo sprite posteriore.
- Nome, livello, PS e sprite restano associati al Pokémon corretto.
- Nessun elemento della schermata di lotta si sovrappone su desktop o mobile.

---

# Piano correttivo: associare ogni scheda PS al proprio Pokémon

## Causa verificata

- Gli sprite sono ora sui lati richiesti: Pokémon selvatico a sinistra e Pokémon della squadra a destra.
- Le schede PS sono però rimaste sul lato opposto: a sinistra compare la scheda della squadra accanto al selvatico e a destra quella del selvatico accanto al Pokémon della squadra.

## Task

- [x] 1. Mantenere il Pokémon selvatico a sinistra e quello della squadra a destra.
- [x] 2. Riposizionare la scheda del selvatico nello stesso gruppo visivo dello sprite selvatico e la scheda della squadra nello stesso gruppo dello sprite alleato.
- [x] 3. Calcolare spaziature che evitino sovrapposizioni tra sprite, schede PS, messaggio e pulsanti sia su desktop sia su mobile.
- [x] 4. Aggiornare la regressione affinché verifichi l'associazione visiva corretta, non soltanto il lato dei singoli elementi.
- [x] 5. Eseguire regressioni, controlli di sintassi e una battaglia reale con verifica visiva desktop/mobile.

## Criteri di accettazione

- Nello stesso lato/gruppo visivo compaiono sempre nome, livello, PS e sprite del medesimo Pokémon.
- Incontrando Banconio con Basilino in squadra, Banconio e la sua scheda risultano chiaramente associati a sinistra, mentre Basilino e la sua scheda risultano associati a destra.
- La schermata resta leggibile e senza sovrapposizioni su desktop e mobile.

---

# Piano approvato: pubblicazione GitHub Pages di Pokémon Ascoli

- [x] Conservare la wiki esistente alla radice del sito pubblicato.
- [x] Copiare la demo statica in `/Pokemon_Ascoli/` durante il workflow Pages.
- [x] Validare l'artefatto, pubblicare su `main` e verificare il link live.
