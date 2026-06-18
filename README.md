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
