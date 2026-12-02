# Network
Una rete di computer è un insieme di computer collegati in modo da potersi scambiare informazioni tra di loro.
In una rete ci possono essere molti dispositivi, ognuno che svolge una funzione specifica. Alcuni di questi dispositivi possono essere: routers, switches, firewalls, clients o servers.

## Principali dispositivi di rete
### Switch
Uno switch è un dispositivo che serve per connettere tanti dispositivi nella stessa rete, perché solitamente non si collegano i dispositivi direttamente tra di loro.
Per questo, gli switch hanno molte interfacce (o porte).
Uno switch da solo non permette di collegare i dispositivi della LAN a internet.
Alcuni esempi di switch sono:
- Cisco Catalyst 9200
- Cisco Catalyst 3650
<img width="1349" height="519" alt="immagine" src="https://github.com/user-attachments/assets/f259c0fa-fc0e-40bf-8afa-b664985fa4df" />


### Router
Un router è un dispositivo che serve per collegare una LAN a internet.
I router forniscono quindi la connettività tra diverse LAN.
I router hanno solitamente meno interfacce degli switch.
Alcuni esempi di routers sono:
- Cisco ISR 1000
- Cisco ISR 900
- Cisco ISR 4000
<img width="1391" height="389" alt="immagine" src="https://github.com/user-attachments/assets/143b1dad-19e4-4c3d-9740-281834ad6361" />


### Firewalls
I firewalls sono dispositivi di sicurezza di una rete. Possono essere piazzati davanti oppure dietro a un router.
<img width="1231" height="391" alt="immagine" src="https://github.com/user-attachments/assets/dadbd747-2e51-41ed-8035-fcbce817b7f7" />
Per proteggere la rete, vengono definite delle regole nei firewalls che permettono di controllare i pacchetti in entrata e in uscita e decidere cosa fare con quei pacchetti.
Questo permette ad esempio di bloccare pacchetti da un determinato dispositivo.
I firewalls possono essere dispositivi a parte, per proteggere una rete, o un software su un dispositivo, per proteggere il dispositivo stesso.
Alcuni esempi di firewalls sono:
- Cisco ASA 5500-X
- Cisco Firepower 2100:
questi due sono next gen firewalls, vuol dire che hanno features aggiuntive integrate, come ad esempio l'Intrusion Prevention System

## Interfacce e cavi
<img width="1097" height="497" alt="immagine" src="https://github.com/user-attachments/assets/2d3621a7-682a-4453-85ea-fac7eec93a4e" />
Questa è una foto di uno switch: ci sono 24 interfacce, o porte.
Queste sono porte Registeder Jack-45.
RJ-45 è un'interfaccia/protocollo che serve per definire come trasferire e ricevere i dati.
La velocità di trasferimento tra un dispositivo e un altro è misurata in bit per secondo (perché i dati vengono mandati in modo seriale, non parallelo).

### Cavi in rame
Esistono degli standard per i cavi ethernet, definiti dall'IEEE, alcuni sono questi:
<img width="1646" height="1018" alt="immagine" src="https://github.com/user-attachments/assets/5adfb390-7289-4da9-9d72-1aa6344ea54d" />
Per questi standard, sono utilizzati cavi chiamati Unshielded Twisted Pair.
Sono tutti cavi che trasmettono informazioni attraverso fili di rame.
<img width="1050" height="843" alt="immagine" src="https://github.com/user-attachments/assets/aa7bf1f5-0ef3-4f23-9081-aadd0e4aeb89" />
I cavi sono twisted pair per essere protetti da interferenze elettromagnetiche.
I cavi UDP hanno 8 pin, ma non tutti gli standard ethernet usano gli 8 pin.
Ad esempio, gli standard 10BASE-T e 100BASE-T usano due coppie, quindi 4 pin, invece 1000BASE-T e 10GBASE-T usano quattro coppie, quindi 8 pin.

Un collegamento tra un pc e uno switch con ethernet 10BASE-T o 100BASE-T è raffigurato nel seguente modo:
<img width="1913" height="1064" alt="immagine" src="https://github.com/user-attachments/assets/1fe81be7-9fe8-483f-a185-6aa2faf705bf" />
Un router riceve e invia dati dagli stessi pin di un computer, quindi un collegamento tra un router e uno switch è rappresentato nel seguente modo:
<img width="1863" height="1048" alt="immagine" src="https://github.com/user-attachments/assets/c1c9c03e-a6b4-4a1e-947b-81b6fa5aab2d" />
In questi dispositivi, i pin di ricevimento e invio dati sono gli opposti, quindi usare lo stesso cavo non comporta nessun problema dato che non succede mai che i pin di ricevimento vengano collegati con altri pin di ricevimento.
Questi cavi sono chiamati Straight-through, perché i pin di un dispositivo vengono collegati al pin corrispondente dell'altro dispositivo (pin 1 al pin 1, pin 2 al pin 2, ....).
Se invece volessimo connettere due dispositivi uguali allora ci sarebbe un problema: con i cavi straight-through i pin di ricevimento di un dispositivo si connetterebbero ad altri pin di ricevimento.
<img width="1849" height="790" alt="immagine" src="https://github.com/user-attachments/assets/227e9c06-54b5-489d-8d99-58a1b0b6ed0d" />
Questa situazione può succedere anche collegando un PC a un router, dato che hanno gli stessi pin di invio/ricevimento, quindi non per forza con dispositivi uguali.
In questi casi vengono usati cavi Crossover: i pin di un end non vengono collegati al pin corrispondente dell'altro end, ma sono invertiti.
Per cui, un collegamento con un cavo crossover è rappresentato così:
<img width="1864" height="928" alt="immagine" src="https://github.com/user-attachments/assets/7d735c27-0daf-4003-8aa4-559b0d0d4be6" />
Di seguito, una tabella rappresentate l'utilizzo dei pin in alcuni dispositivi che abbiamo visto:
<img width="1557" height="854" alt="immagine" src="https://github.com/user-attachments/assets/c1c9d784-3e2d-498c-98cc-4c7385f3f44b" />
Ad ogni modo, ormai questa distinzione dei cavi è superata, perché quasi ogni dispositivo ha una funzionalità chiamata Auto MDI-X.
Con Auto MDI-X il dispositivo riesce a capire in automatico a quale pin il dispositivo collegato sta inviando dati, quindi sa come mappare i pin

Un collegamento con ethernet 1000BASE-T o 10GBASE-T invece usa tutti i pin e ogni coppia di cavi è bidirezionale, questo permette maggiori velocità.
<img width="1903" height="1053" alt="immagine" src="https://github.com/user-attachments/assets/edb1a37f-f8b5-4f09-9b65-450fcc1a8fe5" />

### Cavi in fibra ottica
Un altro modo che viene utilizzato per inviare/ricevere informazioni è la fibra ottica.
I cavi UTP in rame, ad esempio, hanno una distanza massima di 100m garantendo l'integrità delle informazioni.
Questo non è abbastanza per grandi network.
Gli switch infatti, oltre alle porte ethernet che abbiamo visto prima, hanno anche porte per la fibra ottica.
<img width="1655" height="828" alt="immagine" src="https://github.com/user-attachments/assets/dac5f1b8-1824-4bc9-97ea-07d678f2cf7b" />
In queste porte va collegato un Small Form-Factor Pluggable Transceiver
<img width="606" height="420" alt="immagine" src="https://github.com/user-attachments/assets/ab3d5159-4264-4f3c-9d9d-ec311e5667cf" />
a cui va collegato a sua volta il cavo vero e proprio
<img width="1120" height="669" alt="immagine" src="https://github.com/user-attachments/assets/044c6f62-efb0-4fc6-8dce-0260c651c56b" />
Questo cavo, invece di inviare segnali elettrici, invia segnali di luce attraverso fibre di vetro.
Ci sono due connettori per ogni end: uno per trasmettere e l'altro per ricevere.
<img width="1858" height="430" alt="immagine" src="https://github.com/user-attachments/assets/4786f83b-4ef4-4752-8122-e18ea02c7330" />
Un cavo in fibra ottica ha i seguenti componenti:
<img width="1774" height="790" alt="immagine" src="https://github.com/user-attachments/assets/ffc7a831-5f4a-49c6-9813-d184ca1e3a88" />
e può essere single-mode o multimode.
Un cavo multimode ha un diametro del core più ampio rispetto ai single-mode.
Questo permette alla luce di entrare in molteplici angoli (modi) diversi.
I cavi multimode sono più lunghi degli UTP, ma più corti dei single mode.
I cavi multimode sono più economici dei single mode.
<img width="853" height="407" alt="immagine" src="https://github.com/user-attachments/assets/c09eabf3-180a-4488-8fb5-788761f59631" />

I cavi single mode hanno un diametro del core molto più stretto.
Nei cavi single mode, la luce entra da un singolo angolo (modo).
I cavi single mode sono più lunghi dei multi-mode e sono più costosi.
Anche per i cavi ethernet in fibra ottica ci sono degli standard definiti dall'IEEE, eccone alcuni:
<img width="1617" height="818" alt="immagine" src="https://github.com/user-attachments/assets/9881c570-99ab-43c9-af7b-7e3bae6b29ed" />

Di seguito, un recap delle differenze tra i cavi UTP e in fibra ottica:
<img width="1854" height="927" alt="immagine" src="https://github.com/user-attachments/assets/3c339735-0d70-41b6-abd0-7cb3c404a47a" />

## TCP/IP model
Cominciamo parlando di protocolli e standard.
Un protocollo è un insieme di regole che definiscono come i dati devono essere comunicati tra i dispositivi sulle reti.
Uno standard è una specifica che descrive come una tecnologia o un protocollo deve funzionare.

Con protocolli e standard indipendenti dalle aziende, tutti i tipi di dispositivi possono comunicare tra loro.
Gli istituti che definiscono gli standard e protocolli sono principalmente due:
- IEEE, che ha sviluppato ad esempio gli standard Ethernet (802.3) e WiFi (802.11)
- IETF, che ha sviluppato ad esempio i protocolli IP, TCP, UDP, HTTP, DNS, ... sottoforma di Request For Comments

Per capire al meglio standard e protocolli, conviene raggruppare i loro lavori in layer: introduciamo i layered models.
Un dato, per passare da un computer a un altro, passa attraverso diversi processi (ad esempio: la trasmissione fisica del segnale, la trasmissione nella LAN, routing tra diverse LAN, ecc...).
Un modello ci permette di raggruppare questi lavori in layer.
I protocolli vivono, solitamente, in uno di questi livelli.
Insieme formano uno Stack.
Un esempio di stack è questo:
<img width="584" height="549" alt="immagine" src="https://github.com/user-attachments/assets/4ecf7f82-cd2d-430d-981b-df8d4ea24300" />
preso dall'Internet Protocol, usato ancora oggi.

Un modello è una descrizione, non una legge.
Per questo, esistono versioni diverse dei modelli di rete.
Di base, il TCP/IP model ha 5 layer:
- application layer: rappresenta il dato finale che serve all'applicazione, ad esempio un html per un browser
- transport layer: indica a quale servizio va mandato il dato, ad esempio indicando una porta nella richiesta
- internet/network layer: indica come il dato deve essere trasportato al server tra una rete e l'altra
- local network/data link layer: indica come il dato raggiunge il router della LAN
- physical layer: indica come il dato viene fisicamente passato da un dispositivo all'altro nella LAN

Il physical layer riceve e invia segnali elettrici, ottici o onde radio.
Definisce: cavi, connettori, livelli di segnale e velocità di collegamento.
Esempi: cavi UTP in rame, cavi in fibra ottica, segnali WiFi e antenne, Network Interface Cards.

Il local network layer fornisce l'invio "hop-to-hop" dei dati in una LAN.
Un hop è uno step di un path tra due device: da un router/host, a un router/host.
Uno switch non conta come hop: gli switch servono solo per estendere la LAN, permettendo a più dispositivi di essere connessi.
Il local network layer usa i Media Access Control addresses per identificare i dispositivi.
I protocolli più usati in questo layer sono Ethernet (802.3) e WiFi (802.11).

L'internet layer fornisce il trasporto di dati da host a host attraverso diverse LAN.
Utililzza gli IP addresses per identificare i dispositivi nelle reti.
I router operano principalmente a questo livello, usando gli indirizzi ip del destinatario per inoltrare il messaggio all'host finale.
In questo layer ci sono due protocolli fondamentali: IP (IPv4, IPv6) e ICMP (Internet Control Message Protocol).

Il transport layer fornisce comunicazione end-to-end tra processi.
Ad esempio, se un server sta facendo girare molti servizi, come un web server e un file server, quando esso riceve un messaggio deve sapere a quale servizio è stato richiesto.
Può essere anche chiamato "process-to-process" o "service-to-service".
Questo layer usa le porte per identificare i processi negli host (80, 21, ...).
Tipicamente opera tra gli host comunicanti; i router operano di solito in base agli ip a livello 3, non a questo (livello 4).
I due protocolli più importanti in questo layer sono: UDP (User Datagram Protocol) e TCP (Transmission Control Protocol)

L'application layer è dove la comunicazione network incontra l'applicazione.
Definisce come l'applicazione formatta, invia e interpreta i dati.
Alcuni protocolli di questo livello sono:
- http/https        (web pages)
- ftp, tftp         (transferring files)
- smtp, pop3, imap  (inviare/ricevere email)
I dispositivi di rete se ne sbattono dei dettagli di questo layer.

### Encapsulation e decapsulation
L'encapsulation è il processo di come il dato viene "modificato" per essere mandato da un computer all'altro.
Ogni passaggio dell'encapsulation è associato a un layer ed è fondamentale per il passaggio successivo.
La decapsulation è il processo inverso, per leggere un dato arrivato da un altro computer.

Inviando un dato, i passaggi sono:
- l'application layer prepara il dato da essere inviato, per esempio una richiesta http, una pagina html, un dato in formato json, ....
- scendendo di layer, il transport layer aggiunge prima del dato un L4 header, aggiungendo porte di destinazione e "mittente"
- poi l'internet layer aggiunge prima del L4 header il suo L3 layer, che contiene ip di mittente e destinatario
- il layer 2 poi encapsula il dato con un L2 header davanti all'L3 header, e un L2 trailer dopo i dati dell'application layer. il trailer è usato dal destinatario per controllare se ci sono stati errori di trasmissione
- infine il physical layer trasmette i bit tramite il medium, che può essere un cavo o un segnale WiFi. i primi dati da essere inviati sono quelli dell'L2 header, finendo poi con quelli dell'L2 trailer per ultimi.

Per ricevere un dato, i passaggi sono:
- l'host riceve i bit dal layer 1, che "passa" i bit al layer superiore
- il device esamina le informazioni del L2 header e trailer e le rimuove. questo passaggio è chiamato decapsulation.
- questo processo continua anche per i layer superiori, dove a livello 3 viene esaminato e tolto l'L3 header e viene passato il messaggio al layer 4
- e nel layer 4 viene esaminato e tolto l'L4 header e il dato passa al layer 5
- infine nel layer 5 l'applicazione processa il dato, e se necessario fornisce una risposta, che segue gli stessi passaggi dell'encapsulation essendo un messaggio che esce dal device.

La decapsulation è il contrario dell'encapsulation.

A ogni livello di encapsulation/decapsulation viene dato un nome all'insieme di dati attualmente presenti:
- la combinazione tra il dato (layer 5) e l'L4 header è chiamata segment quando si usa TCP e datagram quando si usa UDP
- la combinazione tra il segment/datagram e l'L3 header è chiamata packet
- la combinazione tra il packet e l'L2 header e trailer è chiamata frame

Esistono anche altri nomi alternativi: Protocol Data Unit.
- segment/datagram sono anche chiamati L4PDU
- packet sono anche chiamati L3PDU
- frame sono anche chiamati L2PDU

Il contenuto di ogni PDU è chiamato payload:
- al layer 4, il payload è il dato proveniente dal layer 5, senza l'L4 header
- al layer 3, il paylaod è segment/datagram, quindi anche l'L4 header, ma non l'L3 header
- al layer 2, il payload è il packet, per cui l'L4 e L3 header più il dato del layer 5, ma non sono inclusi l'L2 header e trailer

### OSI model
Il modello OSI è stato sviluppato per cercare di sostituire il modello TCP/IP.
Il modello OSI è costituito da 7 livelli:
- application
- presentation
- session
- transport
- network
- data link
- physical

Però è risultato essere molto complesso, quindi alla fine non ha mai avuto la stessa popolarità di TCP/IP

## Cisco IOS CLI
Cisco IOS è il sistema operativo che gira nei dispositivi cisco.
Viene utilizzata per gestire i dispositivi.
Per poter usare la CLI su un dispositivo Cisco, di base, non ci si può connettere in SSH, quindi va collegato fisicamente un cavo (solitamente RJ-45 o USB Mini-B) al computer e usare un emulatore.
Un cavo RJ-45 usato per la console è chiamato Rollover
<img width="565" height="490" alt="immagine" src="https://github.com/user-attachments/assets/e0b7959e-d427-49bc-aa68-562db3183338" />
I pin sono collegati nel seguente modo
<img width="602" height="543" alt="immagine" src="https://github.com/user-attachments/assets/5681f3c6-fc47-4d84-81b9-e3dcdceab8dc" />

### Comandi base
Una volta fatto l'accesso alla CLI, ci troveremo nella `user EXEC mode` di un dispositivo Cisco, indicata dal carattere `>`, preceduto dall'hostname di default del dispositivo.
La user EXEC mode è limitata, serve solo per guardare poche cose, non si possono fare configurazioni.

Per andare in un contesto con più potere, si può usare il comando `enable` (oppure abbreviato `en`) per passare alla `privileged EXEC mode`.
La privileged EXEC mode è contrassegnata da un `#`.
La privileged EXEC mode fornisce un accesso completo alle configurazioni del dispositivo, permette di riavviare il dispositivo, ecc...
Non è la modalità per cambiare le configurazioni, anche se si può cambiare l'ora, salvare i file di configurazione, ecc...
Per avere una lista di comandi disponibili, usare il comando `?`.

Per modificare le configurazioni, bisogna entrare in `global configuration mode`.
Per entrare in `global configuration mode` bisogna usare il comando `configure terminal` (o `conf t`) dalla `user EXEC mode`.
Noteremo di essere in `global configuration mode` perché subito dopo l'hostname comparirà `(config)#`.

#### Impostare una password (non sicura)
Per evitare che chiunque abbia un cavo console si connetta al nostro dispositivo e guardi/cambi le configurazioni, dalla `global configuration mode` possiamo impostare una password.
Il comando è
```
enable password <password>
```
Possiamo vedere che questo comando ha subito fatto effetto usando due volte di fila il comando `exit` per tornare alla `user EXEC mode` e di nuovo il comando `enable` per tornare in `privileged EXEC mode`: questa volta ci verrà chiesta la password.

#### Leggere e salvare file di configurazione
Ci sono due file di configurazione nel dispositivo:
- `running-config`: il file attualmente attivo che contiene le impostazioni del dispositivo. Usando i comandi dalla CLI, modifichi solo questo file.
- `startup-config`: il file di configurazione che viene caricato all'avvio del dispositivo.

Per mostrare il contenuto di `running-config` bisogna usare il comando
```
show running-config
```
Guardando l'output possiamo vedere il comando che abbiamo utilizzato prima per impostare la password, con la password scritta in chiaro.

Per mostrare il contenuto di `startup-config` invece si usa il comando
```
show startup-config
```
La prima volta, verrà visualizzato solo il messaggio `startup-config is not present`, perché non abbiamo ancora salvato il file `running-config`.

Per salvare le configurazioni attive ci sonon tre modi:
- `write`
- `write memory`
- `copy running-config startup-config`

Ora usando il comando `show startup config` possiamo vedere le configurazioni aggiornate.
Possiamo notare però anche in questo caso che la password è visualizzata in chiaro, ed è un rischio.
Vediamo come migliorarlo.

#### Password encryption
Per aumentare la sicurezza della nostra password, possiamo usare il seguente comando nella `privileged EXEC mode`:
```
service password-encryption
```
In questo modo, se runniamo di nuovo `show running config`, vedremo la password crittata, preceduta da un `7` che indica il tipo di algoritmo usato per la crittazione.
Usare password-encryption comunque non è molto sicuro, in quanto i testi crittografati possono essere decifrati in poco tempo da siti che sono anche online.
Comunque esiste un metodo più sicuro

#### Impostare password (sicuro)
Il modo più sicuro per impostare una password è usare il comando
```
enable secret <password>
```
Usando ora `do sh run` (`do` da usare in `global configuration mode`, `sh run` abbreviazione di `show running-config`) possiamo vedere nel file `enable secret 5 <SNIP>`.
Il `5` indica l'algoritmo `MD5`.
Possiamo anche vedere ancora il comando `enable password 7 <SNIP>`, non viene sovrascritto.
Però se entrambi i comandi sono attivi, `enable password` sarà ignorato.

#### Cancellare/disattivare comandi
Per annullare i comandi fatti precedentemente, si può usare il `no` davanti al nome del comando che si vuole annullare.
Ad esempio se uso
```
no service password-encryption
```
le future password non saranno crittate, quelle precedenti però restano crittate.

## Ethernet LAN switching
Analiziamo un L2PDU (frame).
L'header contiene 5 campi:
1. Preamble
2. Start Frame Delimiter
3. Destination: il layer 2 address (MAC address) a cui è destinato il frame
4. Source: il layer 2 address (MAC address) che ha inviato il frame
5. Type: indica il protocollo al layer 3 usato nell'encapsulated packet, è quasi sempre IPv4 o IPv6. A volte può essere un campo che indica la lunghezza del dato, dipende dalla versione di Ethernet.

Il trailer invece ha solo un campo: il Frame Check Sequence. Viene usato dal destinatario per controllare che non ci siano stati problemi di trasferimento/ricevimento.

Guardiamo i campi più in dettaglio.

### Frame preamble & SFD
Il preamble è lungo 7 bytes.
Il preamble è una serie di 1 e 0 alternati (10101010 * 7).
Il preamble permette ai dispositivi di sincronizzare il clock del ricevitore, per far sì che il ricevitore ottenga correttamente il resto dei bit.

Lo Start Frame Delimiter invece è lungo 1 byte.
Ha questo pattern: 10101011.
Lo Start Frame Delimiter indica la fine del preamble e l'inizio del resto del frame.

### Frame destination & source
La destination e la source indicano i dispositivi che ricevono e inviano i dati.
Sono quindi i MAC address dei due dispositivi.
Il MAC address è composto da 6 byte e indica il dispositivo fisico.
Il MAC address è fisso ed è assegnato quando è creato il dispositivo.
Parliamo del MAC address più avanti.

### Frame type/lenght
Il campo type/lenght è lungo due bytes.
Questo campo può essere usato per indicare il tipo del packet o la lunghezza del packet.
Come si distingue?
Se il valore presente in questo campo è minore o uguale a 1500, allora quel valore indica la lunghezza in bytes del packet, ed è la lunghezza massima del frame.
Invece se il valore presente in questo campo è maggiore o uguale a 1536, allora quel valore indica il tipo del packet (tipicamente IPv4 o IPv6) e la lunghezza è definita in altri modi.
Per esempio, in questo campo il valore `0x0800` indica il tipo IPv4, invece il valore `0x86DD` indica il tipo IPv6  

### Frame FCS
Il frame check sequence è l'unico campo del trailer e serve per controlli.
è lungo 4 bytes.
Per eseguire i controlli se ci sono dati corrotti nel frame, viene usato un algoritmo CRC (Cyclic Redundancy Check)

### MAC Addresses
Per l'Ethernet LAN Switching, i MAC addresses sono fondamentali.
I MAC addesses sono indirizzi fisici di 6 byte assegnati al dispositivo quando viene costruito.
Sono a.k.a. Burned-In-Address
I MAC address sono unici globalmente, esistono MAC address che sono locally unique, ma generalmente sono tutti globally unique.
I primi tre bytes del MAC address sono gli Organizationally Unique Identifiers, ovvero bytes che identificano la casa produttrice del dispositivo.
Gli ultimi tre bytes sono unici per ogni dispositivo.
Un MAC address è composto da 12 cifre esadecimali.

### Flusso di comunicazione locale
Vediamo come avviene una comunicazione tra dei dispositivi in una LAN.
Supponiamo che questa sia la rete:
<img width="1731" height="823" alt="immagine" src="https://github.com/user-attachments/assets/c878ba62-49c5-43cd-9a2e-9d2d2e636e6e" />
I MAC address usati in questo esempio non sono realistici, sono solo per dimostrazione.
Ipotiziamo che il PC1 voglia mandare un messaggio al PC2: il PC1 perpara un frame con destination address `AA.AA.AA.00.00.02` e source address `AA.AA.AA.00.00.01`.
Questo frame è chiamato `Unicast frame`, ovvero un frame indirizzato a un singolo dispositivo.
Il PC1 trasmette il frame attraverso la sua interfaccia di rete, arrivando allo switch SW1.
Appena lo SW1 riceve il frame, controlla il source address di esso e lo usa per imparare come raggiungere il PC1.
Essendo il frame arrivato dall'interfaccia F0/1 con source address `AA.AA.AA.00.00.01`, lo switch sa che per raggiungere il PC1 deve usare l'interfaccia F0/1.
Per "impararlo" usa una tabella chiamata MAC Address Table.
A questo punto della simulazione, la MAC Address Table di SW1 sarà così
<img width="220" height="207" alt="Screenshot 2026-07-20 at 22 11 29" src="https://github.com/user-attachments/assets/b3a847c9-6e41-4c3d-a21c-62432d2e804b" />
Il MAC address che lo SW1 ha imparato si dice dynamically learned MAC address, perché non è stato configurato manualmente sullo switch.

Ora c'è un problema: la destinazione del frame è `AA.AA.AA.00.00.02` ma SW1 non ce l'ha nella tabella, quindi non sa come raggiungerlo.
Questo frame è detto Unknown unicast frame, perché la destinazione non è nella MAC address table.
In questo caso, lo switch può fare solo una cosa: inviare il frame a tutte le interfacce che ha, tranne quella da cui l'ha ricevuto.
Il pacchetto quindi viene inviato tramite le interfacce F0/2 e F0/3, raggiungendo rispettivamente PC2 e PC3.
A questo punto, PC3 ignora il pacchetto, perché la destination non corrisponde al suo indirizzo MAC.
PC2 invece processa il pacchetto, seguendo lo stack OSI (decapsulation).
Se però PC2 non invia mai una risposta di qualche tipo, SW1 non saprà mai che per raggiungere PC2 deve essere usata l'interfaccia F0/2
<img width="876" height="423" alt="Screenshot 2026-07-20 at 22 22 52" src="https://github.com/user-attachments/assets/fbed9211-a312-452a-98b7-e1ef663910ff" />

Immaginiamo quindi che PC1 invii un nuovo frame a PC2: il frame raggiunge F0/1; SW1 non aggiorna la MAC address table perché ha già il valore inserito; SW1 invia il frame a tutte le interfacce; PC3 ingora il frame; PC2 lo processa e questa volta invia una risposta a PC1.
Il nuovo frame che viene mandato come risposta, con dest `AA.AA.AA.00.00.01` e source `AA.AA.AA.00.00.02`, raggiunge SW1 alla porta F0/2.
A questo punto, SW1 non avendo nella MAC address table il valore di `AA.AA.AA.00.00.02` lo aggiunge, "imparando" quindi che `AA.AA.AA.00.00.02` è raggiungibile dall'interfaccia F0/2.
Dopodiché SW1 guarda la destinazione: l'indirizzo di destinazione è nella MAC address table, quindi il frame, chiamato known unicast frame, viene inviato solo al PC1, tramite l'interfaccia F0/1.
Infine, PC1 processa il frame seguendo lo stack OSI (decapsulation).

Facciamo ora un altro esempio:
<img width="1908" height="905" alt="Screenshot 2026-07-23 at 23 21 11" src="https://github.com/user-attachments/assets/e159c33e-9710-4631-ae32-fe6e7b8cb871" />
In questa rete notiamo alcune cose:
- le porte degli switch sono ora G0/*, il che vuol dire che hanno una velocità maggiore
- i mac address sono realistici, inoltre tutti i mac address hanno lo stesso OUI, ciò vuol dire che sono tutti della stessa marca
- è stato aggiunto il seguente indirizzo ip in alto: 192.168.1.0/24
- a ogni PC è stato assegnato un indirizzo ip: 192.168.1.1|2|3|4
Non andremo nel dettaglio degli indirizzi ip in questa sezione, per ora basta sapere che sono un identificativo di un dispositivo in una rete.

Quando un dispositivo manda un frame, non è presente solo il mac address del mittente/destinatario.
Encapsulato nel frame è presente l'internet protocol packet, che contiene source e destination ip addresses.
Ad esempio se PC1 vuole comunicare con PC3 viene fatto con l'ip address, ma il frame conterrà:
- source ip: 192.168.1.1
- destination ip: 192.168.1.3
- source mac: 0C.2F.B0.11.9D.00
- destination mac: unknown
PC1 deve quindi scoprire il MAC address di PC3, perché gli switch operano con i MAC address, non gli indirizzi ip.

#### Address Resolution Protocol
Address Resolution Protocol (ARP) è un protocollo utilizzato per scoprire un Layer 2 address (ovvero MAC addresses) a partire da un Layer 3 address (ip address) conosciuto.
L'esempio che stavamo guardando prima è proprio il caso in cui ci serve ARP: il mittente conosce l'ip del destinatario, ma non il mac address del destinatario.

ARP consiste in due messaggi:
- ARP request, mandato dal device che vuole conoscere il mac addres del destinatario
- ARP reply, inviato per informare il mittente del MAC address
Nel nostro esempio, PC1 manda ARP request e PC3 manda ARP reply.
ARP request è un broadcast ethernet frame, ovvero è mandato a tutti gli host della rete.
ARP reply è unicast, inviata solo a chi ha mandato la richiesta.

Vediamo nell'effettivo come avviene lo scambio di pacchetti se PC1 vuole mandare un messaggio a PC3.
PC1 conosce l'ip di destinazione 192.168.1.3 ma non il mac address, il frame risulta quindi questo
<img width="505" height="239" alt="Screenshot 2026-07-24 at 00 13 29" src="https://github.com/user-attachments/assets/c02d1297-ceca-44d0-ba52-cd16113e9439" />
per scoprire il mac address, PC1 manda un ARP request, prepara quindi un frame simile a quello sopra, con destination mac FF.FF.FF.FF.FF.FF, ovvero broadcast
<img width="615" height="329" alt="Screenshot 2026-07-24 at 00 15 12" src="https://github.com/user-attachments/assets/69d8ac1b-4376-4c80-b9f9-dde0edd8070f" />
Il frame raggiunge SW1, SW1 si segna nella sua MAC address table che 0C.2F.B0.11.9D.00 è raggiungibile da G0/0
<img width="1914" height="931" alt="Screenshot 2026-07-24 at 00 20 27" src="https://github.com/user-attachments/assets/ba2a3fec-05a7-4e2a-bb38-ef650c03a608" />
Poi leggendo come destination FF.FF.FF.FF.FF.FF, inoltra il frame a tutte le interfacce tranne a quella da cui l'ha ricevuto.
PC2 ignora il frame perché il campo dst ip non corrisponde al suo ip.
<img width="1903" height="956" alt="Screenshot 2026-07-24 at 00 21 22" src="https://github.com/user-attachments/assets/fca0d49f-975c-44b3-b34d-8363185762b4" />
SW2 fa la stessa cosa di SW1, quindi si segna che 0C.2F.B0.11.9D.00 è raggiungibile da G0/2, inoltra il frame a tutte le interfacce tranne a quella da cui l'ha ricevuto.
<img width="1919" height="940" alt="Screenshot 2026-07-24 at 00 22 30" src="https://github.com/user-attachments/assets/29787c74-8784-4f39-bf81-669640ffbf58" />
PC4 ignora il frame perché il campo dst ip non corrisponde al suo ip.
<img width="1920" height="950" alt="Screenshot 2026-07-24 at 00 23 18" src="https://github.com/user-attachments/assets/b93d1122-6458-494a-a751-39ae23306b0f" />
A questo punto, PC3 riconosce che il destination ip corrisponde al suo stesso ip, quindi invia un ARP reply a PC1
<img width="612" height="330" alt="Screenshot 2026-07-24 at 00 25 09" src="https://github.com/user-attachments/assets/96869e77-aad5-4fbc-b27d-a9c963334ec1" />
PC3 manda il pacchetto alla sua interfaccia di rete e raggiunge SW2, che si segna che per raggiungere PC3 deve usare l'interfaccia G0/0 nella sua MAC address table
<img width="1920" height="962" alt="Screenshot 2026-07-24 at 00 27 01" src="https://github.com/user-attachments/assets/c1aa18bd-43da-407f-b760-b2f602369cb3" />
A questo punto siccome SW2 conosce già come raggiungere PC1, manda un known unicast frame all'interfaccia G0/2.
SW1 fa la stessa cosa, inviando l'ARP reply a PC1, che potrà finalmente imparare il MAC address di PC3.

Per tenere traccia dei mac address i computer hanno l'ARP table, ovvero una tabella in cui agli indirizzi ip sono associati i mac address.
Per vederla su Unix/Mac/Windows puoi usare `apr -a`.

#### Ping
ping è un tool per testare se due dispositivi di una rete sono raggiungibili.
ping misura roundtrip time (PC1->PC3->PC1).
similmente ad ARP, ping usa due messaggi:
- ICMP Echo Request
- ICMP Echo Reply
Ping viene utilizzato con l'inidirizzo ip, quindi se il dispositivo non conosce il mac address del destinatario, prima dei messaggi ICMP ci saranno i messaggi ARP
<img width="1871" height="411" alt="Screenshot 2026-07-24 at 00 38 18" src="https://github.com/user-attachments/assets/5b342001-eb9a-4f5d-aa60-a4ad6f6c392d" />
in quest'immagine il primo ping faila perché è stata prima dovuta fare un arp request, poi una volta conosciuto il mac address non ci sono stati problemi.
<img width="1920" height="785" alt="Screenshot 2026-07-24 at 00 41 03" src="https://github.com/user-attachments/assets/c1bf3bf1-d7d6-48be-b5a7-e42faf822656" />
qua vediamo lo scambio di pacchetti per il ping.

Per vedere l'arp table in un dispositivo cisco tipo un router, il comando è `show arp`.
Per vedere la MAC address table invece in un dispositivo cisco tipo uno switch, il comando è `show mac address-table`.

Prima di procedere osserviamo una cosa interessante da wireshark: se mandiamo un pacchetto di 36 byte tramite `ping <ip> size 36`, possiamo vedere che viene aggiunto del padding alla fine del frame, questo perché il frame deve avere una lunghezza minima di 60 bytes.

## IPv4 Addressing
Nella precedente sezione abbiamo parlato dell'Ethernet LAN switching, quindi come i dati viaggiano all'interno di una LAN collegati a uno switch.
Da adesso espanderemo il nostro orizzonte, capendo come inoltrare i pacchetti al di fuori della LAN, ad altre LANs.
Stiamo quindi andando dal Layer 2 (data link layer) al Layer 3 (network layer) dell'osi model.
Ricordiamo che il Layer 3 fornisce connessione tra host di diverse reti, fornendo indirizzi logici (IP addresses).
Il layer 3 fornisce inoltre anche una selezione di un percorso da un mittente al destinatario.
Un esempio di dispositivo che opera al Layer 3 è il router.

Prendiamo questa rete
<img width="1916" height="494" alt="Screenshot 2026-08-02 at 23 33 41" src="https://github.com/user-attachments/assets/1251f59c-650c-48f1-8c29-59b86df42019" />
I dispositivi sono collegati tutti tramite switch, quindi vuol dire che sono nella stessa rete.
Anche aggiungendo altri switch, la situazione non cambia, perché ricordiamo che gli switch servono ad ampliare una LAN.
Ipotizzando quindi che PC1 invii un broadcast frame, esso verrebbe raggiunto da PC2, PC3 e PC4
<img width="1910" height="451" alt="Screenshot 2026-08-02 at 23 36 59" src="https://github.com/user-attachments/assets/c5b8202f-d664-435c-9905-c580ab5ff6da" />

Ipotiziamo adesso di aggiungere un router in mezzo ai due switch in questo modo
<img width="1914" height="498" alt="Screenshot 2026-08-02 at 23 38 42" src="https://github.com/user-attachments/assets/dda636bd-12fc-4d34-bf32-1e4f0fbcb416" />
Adesso abbiamo diviso i dispositivi in due reti diverse.
Avendo diviso le due reti dobbiamo anche aggiornare gli indirizzi ip, vedendo una situazione come questa
<img width="1917" height="483" alt="Screenshot 2026-08-02 at 23 44 31" src="https://github.com/user-attachments/assets/46a0bc8c-4fab-4267-b060-a4a839b03b89" />

Notiamo che nelle reti prese in considerazione, i primi tre numeri sono sempre uguali per ogni dispositivo della rete e cambia solo il quarto numero, questo perché i primi tre rappresentano la rete e il quarto rappresenta il dispositivo all'interno della rete.
Allo stesso modo, anche il numero dopo lo `/` rimane uguale.
Quel numero serve a indicare quali numeri, prima del `/`, indicano la rete e quali numeri indicano gli hosts.
In questo caso, `/24` indica che i primi tre numeri indicano la rete e l'ultimo numero indica gli host.

Nella rete appena vista comunque manca qualcosa: anche il router ha bisogno di un indirizzo IP.
Più precisamente ha bisogno di un indirizzo IP per ogni interfaccia che usa.
Possiamo quindi assegnare all'interfaccia G0/0 l'IP 192.168.1.254 e all'interfaccia G0/1 l'ip 192.168.2.254
<img width="1915" height="557" alt="Screenshot 2026-08-02 at 23 52 02" src="https://github.com/user-attachments/assets/347391a0-62cf-4045-817b-eb0a0dbf4d7f" />

Adesso, se PC1 invia un broadcast frame, il pacchetto si fermerà a PC2 e a R1 poiché il router, non agendo come lo switch, non invia il pacchetto a tutte le interfacce quando riceve un broadcast frame dato che il broadcast "agisce" solo a livello di LAN.


IP è il protocollo maggiormente usato al livello 3, e v4 è la versione in uso nella maggior parte delle reti.
Diamo un'occhiata a un IPv4 header
<img width="1895" height="573" alt="Screenshot 2026-08-02 at 23 56 10" src="https://github.com/user-attachments/assets/423418e1-169b-4855-be11-2b49007ccb0c" />

Possiamo notare che ci sono tanti campi all'interno di un IPv4 header, molti di più rispetto a quelli dell'Ethernet header.
Di questi campi ne parleremo più avanti, ma adesso concentriamoci su Source IP Address e Destination IP Address

### IPv4 addresses
Gli indirizzi IPv4 sono lunghi 4 bytes (32 bits).
Un esempio di indirizzo ip è `192.168.1.254`.
Ognuno di questi numeri separati da un punto rappresenta 1 byte (8 bits)

<img width="1137" height="452" alt="Screenshot 2026-08-03 at 22 50 02" src="https://github.com/user-attachments/assets/e696148c-f1dc-4fb4-9105-00c661711fe7" />

<img width="1170" height="615" alt="Screenshot 2026-08-03 at 22 51 31" src="https://github.com/user-attachments/assets/c6ea805b-2370-4ade-8b88-3df192f18db7" />

Prima abbiamo visto che c'era anche quel `/24` e abbiamo detto che rappresenta quanti numeri indicano la rete e quanti gli host.
Dopo aver visto come sono fatti gli ip addresses in binario, possiamo dire che il numero dopo lo slash indica il numero di bit che rappresentano la rete a partire da sinistra.
I primi 24 bit sono proprio i primi 3 bytes.
Gli ultimi bits (8) indicano gli hosts.

<img width="1175" height="598" alt="Screenshot 2026-08-03 at 22 55 09" src="https://github.com/user-attachments/assets/133af63f-d569-4945-b88c-1b59c83410f4" />

In questo caso, `192.168.1` è l'indirizzo di rete e `.254` è "l'identificativo" dell'host all'interno di quella rete.

Tornando allo schema di rete di prima, abbiamo questa situazione

<img width="1326" height="514" alt="Screenshot 2026-08-03 at 22 56 52" src="https://github.com/user-attachments/assets/2f6b137e-8e3c-4f0e-92fd-e1ba863bf7ea" />

Vediamo un altro esempio

<img width="1080" height="595" alt="Screenshot 2026-08-03 at 22 58 45" src="https://github.com/user-attachments/assets/08197e6f-5f11-4b6a-9094-703e7342e860" />

In questo indirizzo abbiamo `/16` cioè i primi 16 bits (2 bytes) indicano la rete, gli altri due gli hosts.
Questo vuol dire che tutti gli host in quella rete avranno i primi due bytes uguali a `154.78`.

Come ultimo esempio prendiamo questo

<img width="1062" height="572" alt="Screenshot 2026-08-03 at 23 00 39" src="https://github.com/user-attachments/assets/620c4f98-ae9e-4f69-b9dd-369d7b8329a6" />

In questo indirizzo ip i bist di rete sono i primi 8 (1 byte), gli altri indicano i dispositivi.

#### IPv4 classes
Gli ipv4 sono divisi in classi.
Le classi sono definite da come cominciano i primi 8 bit dell'indirizzo.
Di seguito una tabella rappresentate le classi:

<img width="865" height="588" alt="Screenshot 2026-08-03 at 23 03 57" src="https://github.com/user-attachments/assets/25282cd4-66c3-4659-9d3a-cbcd2b5ef3f0" />

La prima classe è la clasee A.
Un IPv4 è di classe A se il primo bit è 0, questo vuol dire che il valore decimale del primo byte è compreso nel range 0-127 (perché mettendo a 1 tutti gli altri bit si ottiene 127).
La seconda classe è B.
Un ip di classe B comincia con i bit `10`, dunque i valori decimali del primo byte vanno da 128 a 192
(continua con le altre classi: C -> 110; D -> 1110; E -> 1111).

Le classi su cui ci concentriamo per ora sono A, B e C.
Gli indirizzi in classe D sono indirizzi riservati per il multicast, altro tipo di indirizzo diverso da unicast e broadcast di cui parleremo più avanti.
Gli indirizzi di classe E sono riservati per usi sperimentali.

Possiamo dedurre che nella classe A è possibile avere poche reti, ma ognuna di queste reti può avere tantissimi hosts.
Al contrario, la classe C può avere tante reti, ma ognuna con "pochi" hosts.
Di seguito una tabella che rappresenta il numero di reti e host per le tre classi principali:

<img width="1288" height="207" alt="Screenshot 2026-08-03 at 23 19 50" src="https://github.com/user-attachments/assets/0be27ec4-9332-40d6-8659-8d22c7f55000" />

C'è però da considerare una cosa: siccome il primo indirizzo di ogni rete è riservato perché è l'indirizzo di rete appunto, non può essere assegnato a nessun host e allo stesso modo l'ultimo indirizzo di ogni rete che è l'indirizzo di broadcast non può essere assegnato a nessun host.
Il numero di hosts per ogni rete è dunque uguale al numero di indirizzi possibili meno 2.

#### Loopback addresses
Un ultima cosa sugli indirizzi di classe A: l'ultimo indirzzo considerato utilizzabile nella classe A è 126.
Questo perché la rete 127 è chiamata `loopback`, ovvero quando si vogliono mandare dei pacchetti di rete allo stesso dispositivo da cui sono stati inviati, ad esempio per fare dei test.

<img width="1247" height="542" alt="Screenshot 2026-08-03 at 23 14 51" src="https://github.com/user-attachments/assets/f32c9c04-b63d-45d9-bb5b-d7776bc7a008" />

Facendo un ping a un ip di questa rete infatti notiamo che otteniamo le risposte e che il round trip time è zero, perché i pacchetti non vanno da nessuna parte ma semplicemente tornano indietro.

### Netmask
Usare la notazione `/xx` per indicare i bit che rappresentano la rete è una cosa relativamente nuova, prima si usava un altro sistema.
I dispositivi Cisco ancora usano questa vecchia notazione, chiamata netmask.
La netmask è come un indirizzo ip, dove i bit della porzione di rete è tutta 1 e i bit della porzione di host è tutta 0.
Ad esempio, per la classe A (`/8`), la netmask è `255.0.0.0`, per la classe B (`/16`) è `255.255.0.0`, per la classe C (`/24`) è `255.255.255.0`.
Questa notazione è scritta così perché facendo l'AND bitwise tra l'indirizzo ip e la netmask si ottiene l'indirizzo di rete di un indirizzo ip.

```
indirizzo ip: 192.168.1.1   => 11000000.10101000.00000001.00000001
maschera:     255.255.255.0 => 11111111.11111111.11111111.00000000
                               -----------------------------------
                               11000000.10101000.00000001.00000000  => 192.168.1.0: indirizzo di rete
```

### network addresses
Gli indirizzi di rete sono gli indirizzi che hanno la porzione di host tutta a 0.
Rappresentano la rete stessa.
Un indirizzo di rete non piò essere assegnato ad un host.
Ad esempio `192.168.1.0/24` è un indirizzo di rete perché l'ultimo byte, che è la porzione di host, ha tutti i bit a zero.
Questo indirizzo non piò essere assegnato a nessuno, il primo inidirzzo utilizzabile è il primo sopra quell'indirizzo, ovvero `192.168.1.1/24`.

### broadcast addresses
Al contrario dei network addresses, i broadcast addresses sono gli indirizzi ip che hanno i bit della porzione di host tutti a 1.
Ad esempio `192.168.1.255/24` è un indirizzo di broadcast.
Allo stesso modo dei network address, non possono essere assegnati a degli host e l'ultimo indirizzo utilizzabile è il numero prima.

Il broadcast address del layer 3 corrisponde al broadcast address del layer 2, `FF:FF:FF:FF:FF:FF`, quindi se un host manda un pacchetto di layer 2 con destination IP = `192.168.1.255`, quando verrà incapsulato il destination mac address conterrà `FF:FF:FF:FF:FF:FF`.

<img width="1315" height="544" alt="Screenshot 2026-09-16 at 22 45 24" src="https://github.com/user-attachments/assets/b8fca6ec-87e8-4d3b-81bf-afaa4a434249" />

### Come impostare un indirizzo IP su un router Cisco
per configurare un interfaccia di un router cisco bisogna andare in global configuration mode, prima però, dalla privileged exec mode possiamo vedere un brief delle interfacce del router
```sh
R1>en
R1#show ip interface brief
Interface              IP-Address    OK?   Method  Status                 Protocol
GigabitEthernet0/0     unassigned    YES   unset   administratively down  down
GigabitEthernet0/1     unassigned    YES   unset   administratively down  down
GigabitEthernet0/2     unassigned    YES   unset   administratively down  down
GigabitEthernet0/3     unassigned    YES   unset   administratively down  down
```
questo comando ci da il nome delle interfacce disponibili (interface), l'indirizzo ip assegnato (IP-Address) che di default è unassigned quindi non è assegnato nessun indirizzo ip, se l'interfaccia ha un indirizzo valido (OK?) campo probabilmente vecchio perché ora se metti un ip non valido ti blocca proprio, il modo in cui è stato assegnato l'indirizzo ip (method), lo stato "fisico" della porta tipo layer 1 quindi tipo se i cavi sono effettivamente collegati correttamente, administratively down è il valore di default quando si usa il comando shutdown (negli switch non esiste administratively down, solo up o down), anche se colleghiamo i cavi delle varie porte, senza fare altre configurazioni, lo status rimane administratively down, infine protocol indica lo stato del layer 2, siccome il layer 1 è down, anche il layer 2 è down, non può essere altrimenti, piò succedere il contrario però

ora impostiamo gli indirizzi ip:
```sh
R1#conf t
R1(config)#interface gigabitethernet0/0
R1(config-if)#ip address 10.255.255.254 255.0.0.0
R1(config-if)#no shutdown
```
ora controlliamo che le impostazioni siano effettivamente impostate, possiamo utilizzare il comando della exec mode direttamente dalla modalità di configurazione usando il `do` prima del comando
```sh
R1(config-if)#do sh ip int br
Interface              IP-Address      OK?   Method   Status                 Protocol
GigabitEthernet0/0     10.255.255.254  YES   manual   up                     up
GigabitEthernet0/1     unassigned      YES   unset    administratively down  down
GigabitEthernet0/2     unassigned      YES   unset    administratively down  down
GigabitEthernet0/3     unassigned      YES   unset    administratively down  down
```
vediamo tutto come aspettato.
per configurare la prossima interfaccia, possiamo direttamente dalla modalità config usare il comando `int g0/1`, senza dover usare exit per tornare alla exec mode.
a questo punto possiamo rifare i passaggi impostando i nuovi valori che ci servono

per ottenere tutte le informazioni sulle interfacce possiamo utilizzare il comando `show interfaces`, eventualmente seguito dal nome dell'interfaccia specifica, per avere tutti i dettagli

possiamo anche settare delle descrizioni alle interfacce.
con il comando `show interfaces description` vediamo la colonna description
```sh
R1#show interfaces description
Interface              Status                 Protocol  Description
GigabitEthernet0/0     up                     up
GigabitEthernet0/1     administratively down  down
GigabitEthernet0/2     administratively down  down
GigabitEthernet0/3     administratively down  down
```
e possiamo settarla dalla modalità configurazione dell'interfaccia con il comando `description`, seguito dalla descrizione
```sh
R1(config)#int g0/0
R1(config-if)#description ## interfaccia rete 1
R1(config-if)#do sh int desc
Interface              Status                 Protocol  Description
GigabitEthernet0/0     up                     up        ## interfaccia rete 1
GigabitEthernet0/1     administratively down  down
GigabitEthernet0/2     administratively down  down
GigabitEthernet0/3     administratively down  down
```

## Switch interfaces
Uno switch di norma ha molte più interfacce di un router, e questo lo sappiamo già.
Guardiamo la configurazione delle porte di uno switch in questa situazione

<img width="419" height="245" alt="Screenshot 2026-09-18 at 00 22 11" src="https://github.com/user-attachments/assets/e0a00e8e-87fd-422b-a575-bf0a7b54db3a" />

```sh
SW1#show ip interface brief 
Interface              IP-Address      OK? Method Status                Protocol 
FastEthernet0/1        unassigned      YES manual up                    up 
FastEthernet0/2        unassigned      YES manual up                    up 
FastEthernet0/3        unassigned      YES manual up                    up 
FastEthernet0/4        unassigned      YES manual down                  down 
FastEthernet0/5        unassigned      YES manual down                  down 
FastEthernet0/6        unassigned      YES manual down                  down 
FastEthernet0/7        unassigned      YES manual down                  down 
FastEthernet0/8        unassigned      YES manual down                  down 
FastEthernet0/9        unassigned      YES manual down                  down 
FastEthernet0/10       unassigned      YES manual down                  down 
FastEthernet0/11       unassigned      YES manual down                  down 
FastEthernet0/12       unassigned      YES manual down                  down 
FastEthernet0/13       unassigned      YES manual down                  down 
FastEthernet0/14       unassigned      YES manual down                  down 
FastEthernet0/15       unassigned      YES manual down                  down 
FastEthernet0/16       unassigned      YES manual down                  down 
FastEthernet0/17       unassigned      YES manual down                  down 
FastEthernet0/18       unassigned      YES manual down                  down 
FastEthernet0/19       unassigned      YES manual down                  down 
FastEthernet0/20       unassigned      YES manual down                  down 
FastEthernet0/21       unassigned      YES manual down                  down
```
notiamo che di default, senza aver fatto nessuna configurazione se non attaccare i cavi, le porte collegate hanno lo stato e il protocol ad up.
notiamo anche che nonostante questo sia uno switch, che quindi opera al layer 2, ha la colonna ip-address (e il comando stesso per mostrare la tabella è show ip interface). questa colonna rimarrà sempre unassigned, per ora. il concetto di multilayer switch lo vedremo più avanti.

nella colonna dello status, il valore administratively down è diverso da down: administratively down vuol dire che una porta, collegata a un altro dispositivo o no, è stata "spenta" con il comando shutdown, down invece vuol dire che la porta non è proprio collegata.
di default, i router hanno il comando shutdown applicato a tutte le porte, gli switch invece no.

un altro comando utile per le interfacce di uno switch è `show interface status`
```sh
SW1#sh int status
Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/1                        connected    1          a-full  a-100 10/100BaseTX
Fa0/2                        connected    1          a-full  a-100 10/100BaseTX
Fa0/3                        connected    1          a-full  a-100 10/100BaseTX
Fa0/4                        notconnect   1          auto    auto  10/100BaseTX
Fa0/5                        notconnect   1          auto    auto  10/100BaseTX
Fa0/6                        notconnect   1          auto    auto  10/100BaseTX
Fa0/7                        notconnect   1          auto    auto  10/100BaseTX
Fa0/8                        notconnect   1          auto    auto  10/100BaseTX
Fa0/9                        notconnect   1          auto    auto  10/100BaseTX
Fa0/10                       notconnect   1          auto    auto  10/100BaseTX
Fa0/11                       notconnect   1          auto    auto  10/100BaseTX
Fa0/12                       notconnect   1          auto    auto  10/100BaseTX
Fa0/13                       notconnect   1          auto    auto  10/100BaseTX
Fa0/14                       notconnect   1          auto    auto  10/100BaseTX
Fa0/15                       notconnect   1          auto    auto  10/100BaseTX
Fa0/16                       notconnect   1          auto    auto  10/100BaseTX
Fa0/17                       notconnect   1          auto    auto  10/100BaseTX
Fa0/18                       notconnect   1          auto    auto  10/100BaseTX
Fa0/19                       notconnect   1          auto    auto  10/100BaseTX
Fa0/20                       notconnect   1          auto    auto  10/100BaseTX
Fa0/21                       notconnect   1          auto    auto  10/100BaseTX
Fa0/22                       notconnect   1          auto    auto  10/100BaseTX
Fa0/23                       notconnect   1          auto    auto  10/100BaseTX
Fa0/24                       notconnect   1          auto    auto  10/100BaseTX
Gig0/1                       notconnect   1          auto    auto  10/100/1000BaseTX
Gig0/2                       notconnect   1          auto    auto  10/100/1000BaseTX
```
la colonna `Name` è come la descrizione di un'interfaccia di un router.
`status` invece è diverso dallo `status` di `show ip interfaces brief`: le porte connesse mostrano con gli host mostrano `connected`, mentre quelle non connesse mostrano `notconnected`. ci possono essere altri stati, li vedremo più avanti.
`vlan` è un campo per gestire le vlan, argomento che andremo a studiare più avanti. il valore di default è 1.
`duplex` indica se la comunicazione tra i due dispositivi è half o full duplex. half duplex vuol dire che i dati in un determinato momento non possono andare sia da un dispositivo A->B che B->A, ma solo in una direzione. full duplex invece vuol dire che i dati possono andare in entrambe le direzioni nello stesso momento. in altre parole, half duplex vuol dire che se un dispositivo sta ricevendo dei dati, non può allo stesso tempo inviarne, e viceversa, con il full duplex invece si. il valore di default negli switch cisco del duplex è auto, vuol dire che quando la porta viene connessa proverà automaticamente a capire se l'altro dispositivo può a sua volta comunicare in full duplex, in tal caso il valore sarà `a-full`, altrimenti `a-half` (?), se impostato manualmente invece `full` e `half` (?).
`speed` indica la velocità con cui i dati vengono trasmessi. il valore di default si comporta in modo simile al duplex: di default è auto, vuol dire che cercherà di configurarsi in maniera automatica alla velocità massima possibile, in base alla velocità che può raggiungere anche l'altro dispositivo. anche questo si può configurare manualmente.
`type` indica il tipo di interfaccia RJ45 per i cavi UTP.

per configurare duplex e speed di un'interfaccia, bisogna andare in modalità config-if:
```sh
SW1(config)#int f0/1
SW1(config-if)#speed ?
  10    Force 10 Mbps operation
  100   Force 100 Mbps operation
  auto  Enable AUTO speed configuration
SW1(config-if)#speed 100
SW1(config-if)#duplex ?
  auto  Enable AUTO duplex configuration
  full  Force full duplex operation
  half  Force half-duplex operation
SW1(config-if)#duplex full
SW1(config-if)#description ## to R1
SW1(config-if)#do sh int stat
Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/1     ## to R1           connected    1          full    100   10/100BaseTX
Fa0/2                        connected    1          a-full  a-100 10/100BaseTX
Fa0/3                        notconnect   1          auto    auto  10/100BaseTX
Fa0/4                        notconnect   1          auto    auto  10/100BaseTX
Fa0/5                        notconnect   1          auto    auto  10/100BaseTX
Fa0/6                        notconnect   1          auto    auto  10/100BaseTX
Fa0/7                        notconnect   1          auto    auto  10/100BaseTX
Fa0/8                        notconnect   1          auto    auto  10/100BaseTX
Fa0/9                        notconnect   1          auto    auto  10/100BaseTX
Fa0/10                       notconnect   1          auto    auto  10/100BaseTX
Fa0/11                       notconnect   1          auto    auto  10/100BaseTX
Fa0/12                       notconnect   1          auto    auto  10/100BaseTX
Fa0/13                       notconnect   1          auto    auto  10/100BaseTX
Fa0/14                       notconnect   1          auto    auto  10/100BaseTX
Fa0/15                       notconnect   1          auto    auto  10/100BaseTX
Fa0/16                       notconnect   1          auto    auto  10/100BaseTX
Fa0/17                       notconnect   1          auto    auto  10/100BaseTX
Fa0/18                       notconnect   1          auto    auto  10/100BaseTX
Fa0/19                       notconnect   1          auto    auto  10/100BaseTX
Fa0/20                       notconnect   1          auto    auto  10/100BaseTX
Fa0/21                       notconnect   1          auto    auto  10/100BaseTX
Fa0/22                       notconnect   1          auto    auto  10/100BaseTX
Fa0/23                       notconnect   1          auto    auto  10/100BaseTX
Fa0/24                       notconnect   1          auto    auto  10/100BaseTX
Gig0/1                       notconnect   1          auto    auto  10/100/1000BaseTX
Gig0/2                       notconnect   1          auto    auto  10/100/1000BaseTX
```
ad ogni modo, se devo configurare più interfacce nello stesso modo, al posto che farle manualmente una a una, posso usare i range
```sh
SW1(config)#int range f0/3 - 12
SW1(config-if-range)#description ## not in use
SW1(config-if-range)#shut
%LINK-5-CHANGED: Interface FastEthernet0/3, changed state to administratively down
%LINK-5-CHANGED: Interface FastEthernet0/4, changed state to administratively down
%LINK-5-CHANGED: Interface FastEthernet0/5, changed state to administratively down
%LINK-5-CHANGED: Interface FastEthernet0/6, changed state to administratively down
%LINK-5-CHANGED: Interface FastEthernet0/7, changed state to administratively down
%LINK-5-CHANGED: Interface FastEthernet0/8, changed state to administratively down
%LINK-5-CHANGED: Interface FastEthernet0/9, changed state to administratively down
%LINK-5-CHANGED: Interface FastEthernet0/10, changed state to administratively down
%LINK-5-CHANGED: Interface FastEthernet0/11, changed state to administratively down
%LINK-5-CHANGED: Interface FastEthernet0/12, changed state to administratively down
SW1(config-if-range)#do sh int stat
Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/1     ## to R1           connected    1          full    100   10/100BaseTX
Fa0/2                        connected    1          a-full  a-100 10/100BaseTX
Fa0/3     ## not in use      disabled 1          auto    auto  10/100BaseTX
Fa0/4     ## not in use      disabled 1          auto    auto  10/100BaseTX
Fa0/5     ## not in use      disabled 1          auto    auto  10/100BaseTX
Fa0/6     ## not in use      disabled 1          auto    auto  10/100BaseTX
Fa0/7     ## not in use      disabled 1          auto    auto  10/100BaseTX
Fa0/8     ## not in use      disabled 1          auto    auto  10/100BaseTX
Fa0/9     ## not in use      disabled 1          auto    auto  10/100BaseTX
Fa0/10    ## not in use      disabled 1          auto    auto  10/100BaseTX
Fa0/11    ## not in use      disabled 1          auto    auto  10/100BaseTX
Fa0/12    ## not in use      disabled 1          auto    auto  10/100BaseTX
Fa0/13                       notconnect   1          auto    auto  10/100BaseTX
Fa0/14                       notconnect   1          auto    auto  10/100BaseTX
Fa0/15                       notconnect   1          auto    auto  10/100BaseTX
Fa0/16                       notconnect   1          auto    auto  10/100BaseTX
Fa0/17                       notconnect   1          auto    auto  10/100BaseTX
Fa0/18                       notconnect   1          auto    auto  10/100BaseTX
Fa0/19                       notconnect   1          auto    auto  10/100BaseTX
Fa0/20                       notconnect   1          auto    auto  10/100BaseTX
Fa0/21                       notconnect   1          auto    auto  10/100BaseTX
Fa0/22                       notconnect   1          auto    auto  10/100BaseTX
Fa0/23                       notconnect   1          auto    auto  10/100BaseTX
Fa0/24                       notconnect   1          auto    auto  10/100BaseTX
Gig0/1                       notconnect   1          auto    auto  10/100/1000BaseTX
Gig0/2                       notconnect   1          auto    auto  10/100/1000BaseTX
```
il comando range può prendere anche dei range separati, per esmpio se vogliamo configurare le porte 5, 6 e poi dalla 9 alla 12, possiamo prender il range così:
```
SW1(config)#int range f0/5 - 6, f0/9 - 12
```

è buona norma impostare le interfacce non in uso in down, per questioni di sicurezza: con le porte sempre in up, una persona con cattive intenzioni può semplicemente attaccare un cavo allo switch e cominciare a mandare pacchetti agli altri host se le porte sono up, invece con le porte in administratively down (e una password allo switch), non può mandare pacchetti agli altri dispositivi.

### autonegotiation (da fare perché non ho voglia ora di questo)

## IPv4 Header
come abbiamo già visto, questo è una rappresentazione di un header del layer 3, in particolare dell'ipv4
<img width="1857" height="582" alt="Screenshot 2026-09-19 at 13 32 06" src="https://github.com/user-attachments/assets/640948a8-beed-4d93-ac1c-0e17a90a1629" />

- version: è lungo 4 bit, indica la versione di internet protocol in uso, le possibilità sono IPv4 (e il valore dei bit è 0100) o IPv6 (e il valore dei bit è 0110). se la versione in uso è la 6, il resto dell'header sarà composto in modo diverso
- IHL: internet header length. anche questo è 4 bit. siccome l'ultimo campo dell'IPv4 header, options, è di lunghezza variabile, questo campo serve ad indicare la lunghezza totale effettiva dell'header. la lunghezza dell'header è specificata in unità di 4 byte, cioè se il valore di IHL è 0101, 5 in decimale, allora la lunghezza dell'header è 5x4B = 20B. il valore minimo di questo campo è proprio 5, perché un header IPv4 è lungo proprio 20 bytes se il campo options è vuoto. il valore massimo, avendo 4 bit a disposizione, è 15, dunque la lunghezza massima di un IPv4 header è 60 bytes.
- DSCP: differentiated services code point. la sua lunghezza è di 6 bit. questo campo è usato per il Quality of Service (QoS), di cui parleremo nello specifico più avanti. serve a priorizzare l'invio di alcuni dati rispetto ad altri. ad esempio dei dati di una chiamata (voce, video) hanno più priorità di un dato di un video su youtube.
- ECN: explicit congestion notificatiom. lungo 2 bits. fornisce un sistema di notificamento di congestione della rete tra end devices senza dover droppare i pacchetti. questo campo è opzionale e per funzionare è richiesto che i dispositivi host e i dispositivi di rete lo supportino.
- Total Length: è lungo 16 bits. indica la lunghezza totale del pacchetto, quindi il layer 4 segment (quello "sopra") e il layer 3 header (questo). a differenza dell'IHL, questo field misura in unità di singoli byte, quindi se il valore è 20, vuol dire che il tutto è lungo 20 bytes. il valore minimo è proprio 20, dato che è la lunghezza minima dell'IPv4 header senza nessun dato encapsulato (nota che il segment può essere completamente assente). il valore massimo invece è $2^{16}=65535$
- identification: lunghezza 16 bits. in caso un pacchetto dovesse venir frammentato in più pacchetti a causa della sua larghezza troppo grande, questo campo è usato per identificare e poi ricostruire a quale pacchetto il frammento appartiene. tutti i frammenti di un pacchetto hanno il loro IPv4 header, ma il valore in questo campo sarà uguale per tutti. i pacchetti vengono frammentati se la loro lunghezza è più grande del Maximum Transmission Unit (MTU). L'MTU solitanetnte è 1500 bytes, che è come la lunghezza massima di un frame ethernet, questi due numeri solo correlati.
- flags: lunghezza 3 bit. è usato per controllare e identificare i frammenti. funzionano così: il primo bit (bit 0) è riservato e sempre valorizzato a zero (not set); il secondo bit (bit 1) è il `don't fragment bit` (`df-bit`) che indica che un pacchetto non deve essere frammentato; il terzo bit (bit 2) è il more fragment bit (mf-bit) ed è impostato a 1 se ci sono più frammenti per un pacchetto e settato a 0 per l'ultimo frammento. se il pacchetto è unico, senza essere frammentato, l'mf bit è not set.
- fragment offset: lunghezza 13 bit. usato per indicare la posizione di un frammento di un pacchetto. con questo campo, anche se i frammenti arrivano in disordine, i ricevente li può riordinare.
- time to live: 8 bits. questo campo è usato per prevenire i loop infiniti. se una serie di pacchetti continuano a essere inviati ad altri router creando un loop, può verificarsi una congestione della rete. per questo ttl indica il numero massimo di hop, ovvero "salti" da un router all'altro", che un pacchetto può ancora fare, prima di essere droppato quando il valore arriva a zero.
- protocol: 8 bits. indica il tipo di protocollo usato nel layer 4. i valori più comuni sono 1 (icmp), 6 (tcp), 17 (udp) e 89 (ospf). parleremo più in dettaglio di questi protocolli più avanti.
- checksum: 16 bits. checksum usato per calcolare se ci sono stati errori nella ricezione dell'header ipv4. quando un router riceve un header ipv4, ricalcola il checksum e controlla se è uguale a quello del pacchetto. se non sono uguali, il router droppa il pacchetto. questo campo serve per trovare errori sono nell'header ipv4, non i tutti i dati encapsulati.
- source/destination ip: 32 bits ciascuno. questi campi li abbiamo già visti nel dettaglio. indicano l'ip del mittente e del destinatario.
- options: 0-320 bits (0-40 bytes). questo campo è usato raramente. quando l'IHL è maggiore di 5, significa che questo campo è valorizzato. il campo options è così strutturato: copied (1 bit) indica se il campo è copiato in tutti i frammenti del pacchetto; option class (2 bit) indica la "categoria" del frame, il valore 0 indica "control options", 2 indica "debugging and measurement", 1 e 3 sono riservati; option length (8 bits) indica la lunghezza del campo option stesso, questo campo può non esistere in alcuni casi; option data (lunghezza variabile) sono dati specifici, questo campo può non esistere in alcuni casi

Analizziamo un pacchetto di rete con Wireshark per vederlo meglio

<img width="1512" height="487" alt="Screenshot 2026-09-25 at 22 36 09" src="https://github.com/user-attachments/assets/6d983861-98a9-4f46-b5ac-539c8eef4222" />

questo è un pacchetto di ping request, in basso a sinistra possiamo vedere il valore in esadecimale all'interno del pacchetto, mentra a destra possiamo vedere le informazioni, suddivise, del pacchetto.
apriamo per esempio "Internet Protocol Version 4", che è proprio quello che abbiamo visto ora

<img width="750" height="368" alt="Screenshot 2026-09-25 at 22 39 31" src="https://github.com/user-attachments/assets/be10929e-7ddf-4456-a490-16f883c1e6f1" />

[rapida spiegazione di nuovo dei campi (identification è valorizzato anche se non è frammentato, se lo fosse sarebbero tutti uguali; bit frammentazione; ttl; checksum e ip) e poi fare esempio con `ping size 100000` e `ping size 10000 df-bit`]

## Routing
Il routing è il processo che fanno i router per determinare quale percorso dovranno fare i pacchetti IP per raggiungere la loro destinazione.
Per farlo hanno una tabella, chiamata routing table, che contiene le reti che il router può raggiungere e a chi inviare il pacchetto per raggiungerle.
Il funzionamento è simile alla MAC address table, con la differenza che la mac address table contiene mac addresses mentre la routing table contiene indirizzi ip.
Quindi quando un router riceve un pacchetto, guarda la sua routing table per vedere se "sa" a quale interfaccia inoltrare il pacchetto per fargli raggiungere la rete di destinazione.

Esistono 3 modi per configurare il routing in un router:

- automatico, configurato automaticamente quando si collega un'interfaccia
- statico, configurato manualmente da un amministratore di rete
- dinamico, configurato dinamicamente con protocolli per scoprire i percorsi, come OSPF

prediamo questa rete come esempio

<img width="1329" height="278" alt="Screenshot 2026-09-28 at 19 06 48" src="https://github.com/user-attachments/assets/bc249fed-3563-43b1-843b-00fac2dfd4b4" />

configuriamo i router in modo che un pacchetto possa arrivare da pc1 a pc4.
partiamo dal router uno, confifuriamo le tre interfacce con il corretto indirizzo ip e attiviamo la porta:
```
Router>en
Router#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#int g0/0
Router(config-if)#ip address 192.168.13.1 255.255.255.0
Router(config-if)#no shut

Router(config-if)#
%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up

Router(config-if)#int g0/1
Router(config-if)#ip address 192.168.12.1 255.255.255.0
Router(config-if)#no shut

Router(config-if)#
%LINK-5-CHANGED: Interface GigabitEthernet0/1, changed state to up

Router(config-if)#int g0/2
Router(config-if)#ip address 192.168.1.1 255.255.255.0
Router(config-if)#no shut

Router(config-if)#
%LINK-5-CHANGED: Interface GigabitEthernet0/2, changed state to up

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/2, changed state to up
```
per gli altri router eseguiamo lo stesso procedimento.

ora che abbiamo configurato i router, andiamo ad esempio in R1 e guardiamo la sua route table
```
R1#show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     192.168.1.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.1.0/24 is directly connected, GigabitEthernet0/2
L       192.168.1.1/32 is directly connected, GigabitEthernet0/2
     192.168.12.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.12.0/24 is directly connected, GigabitEthernet0/1
L       192.168.12.1/32 is directly connected, GigabitEthernet0/1
     192.168.13.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.13.0/24 is directly connected, GigabitEthernet0/0
L       192.168.13.1/32 is directly connected, GigabitEthernet0/0
```

Nella parte in alto possiamo vedere i codici che identificano come una route è stata configurata, nella parte in basso invece vediamo le vere e proprie routes.
Notiamo che i due codici che abbiamo in queste routes sono C ed L:
- C sta per connected e indica la route per per raggiungere la rete a cui è collegata l'interfaccia
- L sta per local e indica la route per raggiungere l'effettivo indirizzo ip configurato nell'interfaccia

quando si configura un indirizzo ip in un'interfaccia e la si abilita (`no shut`), questi due tipi di routes vengono creati sempre in automatico.

guardiamo queste routes con maggiore attenzione.
prendiamo le prime due che vediamo dal comando
```
C       192.168.1.0/24 is directly connected, GigabitEthernet0/2
L       192.168.1.1/32 is directly connected, GigabitEthernet0/2
```
abbiamo detto che una connected route è la route per raggiungere la rete a cui l'interfaccia è connessa.
Notiamo che l'ip del router configurato su quell'interfaccia è 192.168.1.1/24, questo vuol dire che appartiene alla rete 192.168.1.0/24.
Notiamo che questo indirizzo è la destinazione di questa connected route.
Questo vuol dire che questa route è una route verso quella rete.
Questa route quindi fornisce "connettività" a qualsiasi host all'interno di quella rete.
Quindi il router dice "se ricevo un pacchetto che va mandato a uno qualsiasi degli host della rete 192.168.1.0/24, devo trasmetterlo tramite l'interfaccia GigabitEthernet0/2".

la local route invece è una route per raggiungere l'esatto indirizzo ip configurato nell'interfaccia.
la netmask /32 è usata per specificare l'esatto indirizzo IP dell'interfaccia, questo perché /32 indica che tutti i 32 bit sono fissi, non possono cambiare.
anche se l'ip è configurato come 192.168.1.1/24 la local route è verso 192.168.1.1/32, ovvero solo quell'indirizzo ip, nessun altro.
Quindi il router dice "se ricevo un pacchetto destinato a questo indirizzo ip, il pacchetto è per me".

Dato che 192.168.1.1/24 fa parte della rete 192.168.1.0/24, se non avessimo la local route e un host mandasse un pacchetto al router, il router vedrebbe che può raggiungere il dispositivo di destinazione, che in questo caso è sé stesso, tramite l'interfaccia GigabitEthernet0/2 e quindi rimanderebbe lo stesso pacchetto dentro la rete.

la local route evita questo comportamento perché è configurata con un "match" più stretto.
un "match" è un valore booleano risultato dal fatto se un indirizzo ip fa parte di una rete o no.
alcuni esempi: 192.168.1.10/24 è un match per la rete 192.168.1.0/24 perché i primi 24 bit sono uguali, 192.168.1.7/24 è un match per la rete 192.168.1.0/24 per lo stesso motivo di prima, 192.168.2.1/24 **non** è un match per la rete 192.168.1.0/24, perché i primi 24 bit sono diversi.

nei primi due esempi, il router avrebbe mandato il pacchetto tramite l'interfaccia GigabitEthernet0/2, nell'ultimo esempio invece avrebbe mandato il pacchetto tramite un'altra route se era configurata, altrimenti avrebbe droppato il pacchetto se non ci sono route configurate per quella rete.

essendo che la local route è /32, per avere un match tutti e 32 i bit devono essere uguali.
per questo motivo, l'unico match è 192.168.1.1, nessun altro indirizzo ip può fare match.

quindi ora: se il router riceve un pacchetto con destinazione 192.168.1.1, come fa a scegliere quale delle due route utilizzare?
come accennato prima, viene scelta quella con il match più stretto, ovvero quella che ha la porzione di network più grande, in questo caso la local route.
quindi in questo caso il router non manderà il messaggio attraverso l'interfaccia GigabitEthernet0/2.
questo è l'obiettivo delle local routes: dicono al router "tieni il pacchetto, non trasmetterlo".

nella seconda parte del comando `show ip route` c'è ancora una tipologia di riga che non abbiamo spiegato
```
     192.168.1.0/24 is variably subnetted, 2 subnets, 2 masks
```
queste righe **non** sono routes.
questa riga indica che ci sono 2 subnet all'interno della rete 192.168.1.0/24, con due netmask diverse, che nel nostro caso sono /24 e /32.
non abbiamo ancora visto cosa sono le subnet, ma lo vedremo più avanti.
in generale queste righe possono essere ignorate, basta sapere che non sono routes.

### static routing
abbiamo visto i due tipi di route che si configurano automaticamente quando configuriamo un'interfaccia in un router, ma solo con quelle non riusciamo a far comunicare un host di una rete x a un host di una rete y.
per farlo abbiamo bisogno di capire cos'è il default gateway

#### default gateway
sempre facendo riferimento allo stesso schema, PC1 e PC4 possono mandare pacchetti a tutti i dispositivi della loro rete (PC1 connesso a 192.168.1.0/24 e PC4 connesso a 192.168.4.0/24).
per poter mandare pacchetti al di fuori della loro rete però, hanno bisogno di un **default gateway**.
il default gateway è il dispositivo a cui vengono mandati i pacchetti che gli host non sanno come raggiungere, ovvero quelli al di fuori della propria rete.
è anche detto default route.
la default route, al contrario della local route che è il "most specific path", è la "least specific path", ovvero 0.0.0.0/0.
questo vuol dire che qualsiasi indirizzo ip fa match con questa route.
questo cambia il comportamento di "se non so dove mandare il pacchetto, lo droppo" che invece diventa "se non so dove mandare il pacchetto, lo mando al default gateway".
per gli host solitamente non c'è bisogno che abbiano configurate le route, quindi hanno solo bisogno di sapere che se devono mandare un pacchetto al di fuori della propria rete lo devono mandare al loro default gateway.

Nell'esempio della rete di prima, se PC1 vuole mandare un pacchetto a PC4, deve prima inoltrare il pacchetto a R1.
Creerà quindi un pacchetto con i seguenti dati impostando come source ip 192.168.1.10 e come destination ip: 192.168.4.10.
Siccome prima deve mandare il pacchetto al suo default gateway R1, PC1 deve encapsulare i dati in un frame, aggiungendo come destination mac address il mac address dell'interfaccia G0/2 di R1 e come source mac address il mac address di PC1.
PC1 per sapere qual è il mac address di R1 G0/2 deve fare prima una arp request a R1 (192.168.1.1), ma questo procedimento lo vedremo in dettaglio nella sezione "vita di un pacchetto".
PC1 quindi inoltra il suo pacchetto dall'interfaccia della sua scheda di rete, arriva allo switch che la inoltra solo nella porta in cui sa che arriva a R1 G0/2.
Ora che il pacchetto è arrivato a R1, esso decapsula il pacchetto, cioè toglie l'header e trailer del L2, e legge i dati del pacchetto.
Dopodiché controlla la sua routing table per trovare la most-specific matching route: fin'ora, che non abbiamo configurato nessuna route, R1 ha solo connected e local routes nella sua routing table, quindi non sa dove inoltrare il pacchetto per raggiungere il destination ip.
In questo caso quindi R1 droppa il pacchetto.
Per evitare questo comportamento bisogna impostare una route che porti alla rete 192.168.4.0/24.

#### static routes
Guardando lo schema di rete, notiamo che ci sono due possibili path per andare da PC1 a PC4:
- PC1 -> R1 -> R3 -> R4 -> PC4
- PC1 -> R1 -> R2 -> R4 -> PC4

in questa sezione configureremo solo il primo path.
R2 quindi non sarà utilizzato.
Ad ogni modo è importante sapere che i router possono essere configurati anche in modo che possano fare load balancing tra le due routes, o anche usare la prima route come route principale e la seconda come backup.
Queste tecniche verranno spiegate più avanti nel capitolo.

Per far sì che la comunicazione tra PC1 e PC4 vada a buon fine bisogna assicurarsi che ogni router nel path abbia almeno altre due routes configurate: una verso 192.168.1.0/24 e una verso 192.168.4.0/24.
Questo garantisce la two-way reachability, ovvero PC1 può mandare pacchetti a PC4 e PC4 può mandare pacchetti a PC1.
Altrimenti le risposte di PC4 non potrebbero arrivare a PC1.
Le uniche due routes che ci servono che al momento sono configurate sono le due conneted routes una per R1 e una per R4.
Tutte le altre rotte sono da configurare.

Ogni router ha solo bisogno di sapere a chi inoltrare il pacchetto se deve raggiungere una certa rete, non gli interessa di tutti gli hop successivi.
Guardando l'infrastruttura di rete quindi, vediamo che R1 va configurato in modo che debba inoltrare i pacchetti a R3 quando riceve un pacchetto da mandare a un host della rete 192.168.4.0/24.
Quando R1 riceve un pacchetto da mandare alla rete 192.168.4.0/24 quindi sa che deve inoltrare il pacchetto a 192.168.13.3, ovvero R3 G0/0.
Allo stesso modo va configurato R3 per poter mandare sia i pacchetti alla rete 192.168.1.0/24 che alla rete 192.168.4.0/24.
In particolare, quando riceve un pacchetto da mandare a 192.168.4.0/24 deve inoltrarlo a 192.168.34.4, ovvero R4 G0/1 e quando riceve un messaggio da inoltrare a 192.168.1.0/24 deve inoltrarlo a 192.168.13.1, ovvero R1 G0/0.
Infine, va configurato R4 per inviare pacchetti a 192.168.1.0/24, impostando come next-hop 192.168.34.3, ovvero R3 G0/1

<img width="1770" height="737" alt="immagine" src="https://github.com/user-attachments/assets/5cb37a24-b3d8-457e-90a7-de11e94d2207" />

Vediamo adesso come impostare le routes statiche dalla cli di cisco.
Il comando per creare una rotta statica su Cisco IOS è `ip route <destination ip> <subnet mask> <next hop>`.
Configuruani R1:
```
R1(config)# ip route 192.168.4.0 255.255.255.0 192.168.13.3
```
Una volta configurata la rotta statica possiamo vederla dalla routing table:
```
R1#show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

     192.168.1.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.1.0/24 is directly connected, GigabitEthernet0/2
L       192.168.1.1/32 is directly connected, GigabitEthernet0/2
S       192.168.4.0/24 [1/0] via 192.168.13.3
     192.168.12.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.12.0/24 is directly connected, GigabitEthernet0/1
L       192.168.12.1/32 is directly connected, GigabitEthernet0/1
     192.168.13.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.13.0/24 is directly connected, GigabitEthernet0/0
L       192.168.13.1/32 is directly connected, GigabitEthernet0/0
```
Notiamo che c'è `[1/0]` sulla riga della rotta statica: questo significa `[Administrative Distance/Metric]`, lo vedremo più avanti nel capitolo.

Proviamo invece adesso a configurare R3: a questo router va inserita la route sia per raggiungere 192.168.1.0/24 che per raggiungere 192.168.4.0/24:
```
R3(config)#ip route 192.168.4.0 255.255.255.0 192.168.34.4
R3(config)#ip route 192.168.1.0 255.255.255.0 192.168.13.1
R3(config)#do sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

S    192.168.1.0/24 [1/0] via 192.168.13.1
S    192.168.4.0/24 [1/0] via 192.168.34.4
     192.168.13.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.13.0/24 is directly connected, GigabitEthernet0/0
L       192.168.13.3/32 is directly connected, GigabitEthernet0/0
     192.168.34.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.34.0/24 is directly connected, GigabitEthernet0/1
L       192.168.34.3/32 is directly connected, GigabitEthernet0/1
```
Infine, per R4:
```
R4(config)#ip route 192.168.1.0 255.255.255.0 192.168.34.3
R4(config)#do sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

S    192.168.1.0/24 [1/0] via 192.168.34.3
     192.168.4.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.4.0/24 is directly connected, GigabitEthernet0/2
L       192.168.4.4/32 is directly connected, GigabitEthernet0/2
     192.168.24.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.24.0/24 is directly connected, GigabitEthernet0/0
L       192.168.24.4/32 is directly connected, GigabitEthernet0/0
     192.168.34.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.34.0/24 is directly connected, GigabitEthernet0/1
L       192.168.34.4/32 is directly connected, GigabitEthernet0/1
```
Ora che abbiamo configurato tutte le routes su tutti i routers, possiamo confermare se le configurazioni sono corrette facendo un ping da PC1 a PC4:
```
C:\>ping 192.168.4.10

Pinging 192.168.4.10 with 32 bytes of data:

Reply from 192.168.4.10: bytes=32 time<1ms TTL=125
Reply from 192.168.4.10: bytes=32 time<1ms TTL=125
Reply from 192.168.4.10: bytes=32 time<1ms TTL=125
Reply from 192.168.4.10: bytes=32 time<1ms TTL=125

Ping statistics for 192.168.4.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
```
Questa risposta ci indica che il pacchetto è riuscito ad arrivare a destinazione e tornare a PC1, quindi possiamo confermare che la two-way reachability è configurata correttamente.

Il percorso che fa il pacchetto durante questo ping è il seguente:
<img width="1361" height="374" alt="Screenshot 2026-11-27 at 19 44 08" src="https://github.com/user-attachments/assets/620349e6-c8cd-44b8-a752-3cd7e9f20a1c" />

ma, come già detto, lo vedremo meglio nella sezione "la vita di un pacchetto".

Volendo, possiamo anche verificare il valore dei dati dei pacchetti usando la simulazione di cisco packet tracer.

Un altro modo per configurare le routes su un router cisco è specificando l'interfaccia su cui deve essere trasmesso il pacchetto
`ip route <destination ip> <subnet mask> <exit interface>`.
Ad esempio, possiamo configurare R2 specificando che i pacchetti indirizzati alla rete 192.168.1.0/24 devono essere inoltrati dalla porta G0/0:
```
R2(config)#ip route 192.168.1.0 255.255.255.0 G0/0
```
Possiamo anche specificare l'ip del next hop:
```
R2(config)#ip route 192.168.4.0 255.255.255.0 G0/1 192.168.24.4
R2(config)#do sh ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

S    192.168.1.0/24 is directly connected, GigabitEthernet0/0
S    192.168.4.0/24 [1/0] via 192.168.24.4, GigabitEthernet0/1
     192.168.12.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.12.0/24 is directly connected, GigabitEthernet0/0
L       192.168.12.2/32 is directly connected, GigabitEthernet0/0
     192.168.24.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.24.0/24 is directly connected, GigabitEthernet0/1
L       192.168.24.2/32 is directly connected, GigabitEthernet0/1
```
Interessante notare che configurando una route specificando solo l'interfaccia d'uscita nella routing table viene scritto che la rete è connessa direttamente, cosa che in realtà non è.
Possiamo vederlo dalla rotta 192.168.1.0/24 configurata in R2.
Le static route configurate specificando solo l'exit interface si basano su una feature chiamata Proxy ARP per funzionare.
Generalmente non è un problema, ma si può sempre usare il next hop o sia l'interfaccia che il next hop.

Una specificazione sulla configurazione di una rotta statica con interfaccia e next hop: in caso l'ip del router configurato come next hop dovesse cambiare, la rotta non verrebbe aggiornata in automatico e il pacchetto non verrebbe inviato.
Questo perché quando si inserisce una rotta **full specified**, IOS controlla solo se la porta è up, in quel caso viene inserita la rotta nella routing table, senza controllare che l'ip del next hop sia effettivamente raggiungibile.
Quando riceve un pacchetto da mandare alla rete di quella rotta, fa una richiesta ARP chiedendo "chi ha 192.168.24.4?" per mettere nel frame il MAC address di chi rispone, solo uscendo da G0/0.
Se, nel nostro caso, R4 avesse ad esempio l'ip 192.168.44.4, il router non risponderebbe alla richiesta ARP fatta da R2, quindi non potrebbe completare il frame e dunque il pacchetto viene scartato per **encapsulation failed**.
Se invece la porta venisse staccata, la rotta viene tolta dalla tabella di routing, perché l'interfaccia di uscita non è più up.
Se c'è un'altra rotta che copre 192.168.4.0/24 (una default route, una floating static, una rotta dinamica), il traffico passa da quella. Altrimenti la destinazione risulta irraggiungibile.
Quando G0/1 torna up, la rotta ricompare.

#### Default gateway tra routers
Abbiamo parlato del default gateway definendolo come route verso 0.0.0.0/0, ovvero la least specific route, che include tutti i possibili indirizzi ip.
Se un router non ha nessuna route più specifica, il pacchetto viene inoltrato alla default route.
Una default route è spesso usata per mandare pacchetti su internet.
Prendiamo come esempio questa rete

<img width="796" height="390" alt="Screenshot 2026-11-28 at 00 07 53" src="https://github.com/user-attachments/assets/d6b46e1e-ace2-499f-9117-f736b4643168" />

R1 è collegato ai routers R2 ed R3, che sono tutti router della stessa azienda.
In questa situazione possiamo configurare delle rotte specifiche per le reti interne dell'azienda e usare la default route per mandare i pacchetti su internet.

Esempio:

<img width="790" height="331" alt="Screenshot 2026-11-28 at 00 11 43" src="https://github.com/user-attachments/assets/f5259c42-149e-41a2-a07e-c2d6979c974e" />

Possiamo configurare la routing table di R1 così:
```
R1# show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is not set

S     10.0.0.0/8 [1/0] via 192.168.12.2
S     172.16.0.0/16 [1/0] via 192.168.13.3
      192.168.12.0/24 is variably subnetted, 2 subnets, 2 masks
C        192.168.12.0/24 is directly connected, GigabitEthernet0/1
L        192.168.12.1/32 is directly connected, GigabitEthernet0/1
      192.168.13.0/24 is variably subnetted, 2 subnets, 2 masks
C        192.168.13.0/24 is directly connected, GigabitEthernet0/0
L        192.168.13.1/32 is directly connected, GigabitEthernet0/0
      203.0.113.0/24 is variably subnetted, 2 subnets, 2 masks
C        203.0.113.0/24 is directly connected, GigabitEthernet0/2
L        203.0.113.1/32 is directly connected, GigabitEthernet0/2
```
Notiamo le due rotte statiche configurate manualmente e la scritta `Gateway of last resort is not set`: questa frase significa che non è stata configurata nessuna default route.
"Gateway of last resort" è un altro modo per dire default gateway.

Per configurare la default route il comando è lo stesso per configurare qualsiasi altra route:
```
R1(config)#ip route 0.0.0.0 0.0.0.0 203.0.13.2
```

Ora possiamo vedere la nuova rotta nella routing table
```
R1# show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       N1 - OSPF NSSA external type 1, N2 - OSPF NSSA external type 2
       E1 - OSPF external type 1, E2 - OSPF external type 2, E - EGP
       i - IS-IS, L1 - IS-IS level-1, L2 - IS-IS level-2, ia - IS-IS inter area
       * - candidate default, U - per-user static route, o - ODR
       P - periodic downloaded static route

Gateway of last resort is 203.0.13.2 to network 0.0.0.0

S*    0.0.0.0/0 [1/0] via 203.0.13.2
S     10.0.0.0/8 [1/0] via 192.168.12.2
S     172.16.0.0/16 [1/0] via 192.168.13.3
      192.168.12.0/24 is variably subnetted, 2 subnets, 2 masks
C        192.168.12.0/24 is directly connected, GigabitEthernet0/1
L        192.168.12.1/32 is directly connected, GigabitEthernet0/1
      192.168.13.0/24 is variably subnetted, 2 subnets, 2 masks
C        192.168.13.0/24 is directly connected, GigabitEthernet0/0
L        192.168.13.1/32 is directly connected, GigabitEthernet0/0
      203.0.113.0/24 is variably subnetted, 2 subnets, 2 masks
C        203.0.113.0/24 is directly connected, GigabitEthernet0/2
L        203.0.113.1/32 is directly connected, GigabitEthernet0/2
```
Notiamo che adesso c'è la frase `Gateway of last resort is 203.0.13.2 to network 0.0.0.0` invece di `Gateway of last resort is not set`.
Vediamo anche la nuova rotta, indicata come `S*`: guardando tra i codici vediamo che `S*` è un possibile default, questo perché potrebbero anche essercene di più di uno.

## La vita di un pacchetto
In questa sezione vedremo quali sono tutti i passaggi che fa un pacchetto per arrivare a destinazione.
Prendiamo in cosiderazione sempre le stesso schema di rete (mettere schema, con anche mac address se non ci sono) e supponiamo sempre di voler mandare un pacchetto da PC1 a PC4.
Supponendo che nessun dispositivo della rete non abbia ancora fatto nessun'operazione, gli step sono questi:
- PC1 prepara il pacchetto, mettendo nel L3 header il suo indirizzo ip (192.168.1.10) come source ip e l'indirizzo ip di PC4 (192.168.4.10) come destination ip.
- PC1 deve anche preparare il frame, quindi mette il suo mac address (mac address di PC1) come source mac address. Cosa deve mettere come destination mac address? siccome il pacchetto è fuori dalla sua rete, l'instradamento del pacchetto è gestito dal router, ovvero il default gateway, quindi PC1 deve mettere come destination mac address il mac address di R1
- La mac address table di PC1 però è vuota, quindi non sa quale sia il mac address che corrisponde a 192.168.1.1 (R1), deve quindi fare un ARP request al router per imparare il mac address di R1, mettendo quindi come destination ip address 192.168.1.1 e come destination mac address FF:FF:FF:FF:FF:FF, ovvero il broadcast mac address

(mettere schema con PC1 che "fa" il pacchetto e la sua mac address table di fianco vuota)

- PC1 inoltra il pacchetto dalla sua interfaccia, arrivando così a SW1
- SW1 riceve il pacchetto dall'interfaccia (nome interfaccia) e legge il source mac address per imparare che quel mac address è raggiungibile dall'interfaccia (nome interfaccia)

(mettere schema con SW1 che popola la sua mac address table)

- SW1 ora legge il destination mac address per sapere dove inviare il pacchetto. siccome il destination mac address è il broadcast mac address, SW1 inoltra il pacchetto a tutte le interfacce up tranne quella da cui l'ha ricevuto
- a questo punto R1 riceve il pacchetto di PC1: decapsula il pacchetto togliendo l'header e trailer del layer 2 e legge il destination ip address: il destination ip address fa match con la local route di R1 sull'interfaccia G0/2, questo perché è il suo stesso ip di quell'interfaccia, quindi si tiene il pacchetto e lo analizza

(mettere schema con il pacchetto che è arrivato a R1 con l'arp request)

- a questo punto R1 può rispondere con un ARP reply, prepara quindi un pacchetto con destination ip e mac address gli indirizzi di PC1, che impara leggendo l'ARP request (in questo step R1 si salva nella sua mac address table il mac address di PC1? penso di si) e rispedisce il pacchetto con la risposta dall'interfaccia da cui l'ha ricevuto (credo che lo invii in quell'interfaccia proprio perché se la salva nella mac address table, non perché il protocollo dice di rinviare il pacchetto all'interfaccia da cui è stata ricevuta la richiesta, anche se credo che sia uguale)

(schema con R1 che invia l'ARP reply, eventualmente con la sua mac address table)

- SW1 riceve un pacchetto dall'interfaccia (nome interfaccia collegata a R1) e si salva nella sua mac address table che per raggiungere il mac address (mac address di R1) (R1) deve usare (nome interfaccia)
- SW1 legge il destination mac address dell'ARP reply, questa volta il frame è unicast e SW1 conosce già il mac di destinazione dato che se l'era salvato prima, quindi inoltra il pacchetto dalla sua interfaccia (nome interfaccia collegata a PC1)

(schema con SW1 che manda a PC1 l'ARP reply di R1, aggiornando la sua mac address table)

- finalmente PC1 riceve l'ARP reply e si segna che l'indirizzo ip 192.168.1.1 corrisponde all'indirizzo mac (mac address di R1) nella sua arp table
- a questo punto PC1 ha tutto il necessario per poter mandare il suo messaggio a PC4, prepara quindi un pacchetto con destination ip 192.168.4.10 (PC4) e con destination mac address (mac address di R1) (R1)

(schema con nuovo pacchetto di PC1, con anche arp table)

- PC1 spedisce il pacchetto dalla sua interfaccia, che arriva a SW1 che legge il destination mac address, siccome è il mac address di R1, che SW1 si è salvato nella sua mac address table, lo inoltra solo sull'interfaccia (interfaccia con R1)
- R1 riceve il pacchetto di PC1, toglie L2 e legge il destination ip address, non è se stesso di quell'interfaccia, quindi deve trovare una route, altrimenti il pacchetto viene droppato
- la rotta configurata per inviare pacchetti alla rete 192.168.4.0/24 fa inviare i pacchetti a 192.168.13.3
- R1 quindi deve rimettere header e trailer L2 e inviare il pacchetto, ma non conosce il mac address di R3, deve quindi fare un arp request per conoscere il mac address di R3, inoltrando un nuovo pacchetto con destination ip address 192.168.13.3 e destination mac address FF:FF:FF:FF:FF:FF

(schema con R1 che manda due nuovi pacchetti a R2 e R3 per arp request, tenendo il pacchetto di PC1 in "pausa")

- R2 riceve il pacchetto, ma siccome il destination address non fa match con nessuna delle sue rotte, lo droppa
- R3 invece riceve il pacchetto e siccome l'ip corrisponde a quello dell'interfaccia (interfaccia R3-R1), lo esamina, vede che è un arp request e risponde, dando a R1 il suo mac address

(schema risposta di R3, con mac address e arp table)

- R1 riceve la risposta e aggiorna la sua arp e mac address table. a questo punto può finire il pacchetto che stava preparando, aggiungendo il mac address di R3 su quell'interfaccia
- R1 spedisce il nuovo pacchetto a R3 che ne toglie header e trailer L2 e legge destination ip address: non è indirizzato a quell'interfaccia, quindi deve trovare una route per poter inoltrare il pacchetto
- come per R1, la route è presente in R3, ovvero va inviato il pacchetto a 192.168.34.4 (R4), ma R3 ancora non sa il mac address di 192.168.34.4, deve quindi fare un arp request per scoprirlo

(... stessa cosa che ha fatto R1 con R3 ma stavolta è R3 con R4)

- il pacchetto arriva a R4: R4 legge il destination address e non è quello dell'interfaccia in cui gli è arrivato, ma ha nella configurazione una connected route per raggiungere i dispositivi di quella rete
- R4 quindi fa un arp request solo sull'interfaccia in cui è collegata la connected route, così può scoprire il mac address di PC4

(tutto il procedimento di arp da R4 a PC4, con anche la mac address table di SW4, per poi finalmente far arrivare il pacchetto a PC4)

Il pacchetto partito da PC1 ha finalmente raggiunto PC4.
Dopo questo primo "viaggio", se pc4 vuole mandare un pacchetto a pc1 il processo sarebbe più veloce, in quanto non ci sarebbero arp request da fare.


## Subnetting
Il subnetting è una tecnica sviluppata per evitare un problema: lo spreco di indirizzi IP.
Quando un'azienda ha bisogno di un indirizzo ip, un ente come l'IANA assegna una classe come A o B per un'azienda grande, oppure C per un'azienda piccola (riferimento alla tabelle delle classi di indirizzi IP).
Però vediamo questo caso: un'azienda ha bisogno di indirizzi IP per un totale di 5000 hosts, siccome la classe C non è abbastanza per contenere tutti quegli host, gli viene assegnato una rete di classe B.
Questo però risulta in oltre 60000 indirizzi IP sprecati.
Oppure ancora in questa rete risultano 252 indirizzi sprecati (tolti network, broadcast, R1 e R2)

<img width="1337" height="433" alt="Screenshot 2026-12-02 at 17 06 35" src="https://github.com/user-attachments/assets/18957542-2c58-4736-ade0-1e785dda83f9" />

### Classless Inter-Domain Routing
Nel 1993, l'IETF ha introdotto il CIDR per sostituire il sistema di indirizzamento per classi.
Con CIDR, i requisiti
- class A = /8
- class B = /16
- class C = /24

sono stati rimossi (quindi vuol dire che adesso un indirizzo di classe A è solo un indirizzo che comincia con 0, indipendentemente dalla porzione di rete?).
Questo permette alle grandi reti di essere suddivise in sottoreti (subnetworks, subnets) più piccole, aumnetando l'efficienza.

Vediamo degli esempi.
Prendiamo in considerazione i due router di prima

<img width="728" height="221" alt="Screenshot 2026-12-02 at 17 17 03" src="https://github.com/user-attachments/assets/be834f60-37bf-4743-aef6-d66e0d6fb983" />

in questo caso, è stata assegnata la rete 203.0.113.0/24, questo vuol dire che i primi 24 bit sono fissi e gli altri 8 possono variare e come abbiamo già detto in questo caso sono sprecati 252 indirizzi IP.
CIDR ci permette di modificare la porzione di rete: invece di assegnare 203.0.113.0/24 potremmo assegnare 203.0.113.0/25, avendo quindi solo 128 indirizzi ip a disposizione, di cui 4 "in uso" e gli altri 124 sprecati.
Abbiamo fatto un passo avanti.
In questo caso possiamo quindi decidere di aumentare la porzione di rete fino a che non raggiungiamo il numero subito sopra (o uguale) di host necessari per la nostra rete.
Andando avanti con i calcoli (magari mettere una tabella) scopriamo che per due dispositivi la subnet più piccola è la /30, che contiene 4 indirizzi, di cui due che non sono utilizzabili e i due che ci servono per gli host.
Ecco che abbiamo ridotto al massimo il numero di indirizzi IP sprecati, consentendo a tutti gli altri che avremmo sprecato (da 203.0.113.4 a 203.0.113.255) di essere utilizzati da altre sottoreti.

Actually, per una connessione come questa (point to point) usare una sottorete /31 è valido: in una rete con solo due host non c'è bisogno del broadcast e network address, per cui possono essere assegnati a degli hosts.
Infatti se ci proviamo su un router è fattibile, receveremo solo un warning

```
R1(config-if)# ip address 203.0.113.0 255.255.255.254
%Warning: use /31 mask on non point-to-point interface cautiously
```
(spiegare velocemente perché su cisco packet tracer non funziona. su un vero cisco ios funziona, oppure anche su gns)

A questo punto, gli indirizzi ip rimanenti della rete 203.0.113.0/24 (da 203.0.113.2 a 203.0.113.255) sono disponibili in altre subnets, aumentando ancora di due il numero di indirizzi "ottimizzati".

La mask /32 invece non è utilizzabile per assegnare ip agli host ovviamente, perché non ci sono indirizzi disponibili.
Questo però non vuol dire che non sia utilizzata.
Come abbiamo visto nella sezione del routing può essere usata per creare una local route, oppure per fare una route per un singolo indirizzo ip.
Ad ogni modo, non preoccupiamocene adesso.

Vediamo un esempio pratico di come usare le subnet mask:

(un'azienda ha ricevuto l'indirizzo 192.168.0.1/24, c'è un router e 4 reti della stessa azienda: la prima rete ha 70 host, la seconda 45, la terza e la quarta 30 host. fare tutti i calcoli per ogni rete partendo dalla /30 fino a quella con il numero di host minimi per poter far entrare tutto. dire anche che avere il numero perfetto non è il top e sarebbe meglio lasciarsi un po' di spazio se possibile. mettere anche un grafichino)









































































































