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

## OSI model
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



