# 02 – Aggiunta e promozione del Domain Controller SERVER02

## 1. Obiettivo

Questa fase del laboratorio documenta l'aggiunta di SERVER02 al dominio Active Directory esistente e la sua successiva promozione a Domain Controller aggiuntivo.

L'obiettivo è ottenere due Domain Controller nello stesso dominio, predisponendo l'infrastruttura per la replica dei servizi Active Directory e DNS.

## 2. Ambiente di laboratorio

| Componente | Configurazione |
|---|---|
| Sistema operativo | Windows Server 2022 Standard Evaluation |
| Nome computer | SERVER02 |
| Dominio | `destronet.local` |
| Nome NetBIOS | `DESTRONET` |
| Indirizzo IPv4 rilevato | `192.168.1.12` |
| Subnet mask | `255.255.255.0` |
| Gateway predefinito | `192.168.1.1` |
| DNS preferito | `192.168.1.24` |
| Domain Controller esistente | SERVER01 |

## 3. Preparazione della macchina

SERVER02 è stato predisposto come seconda macchina virtuale Windows Server 2022.

La scheda di rete virtuale VMware è stata impostata in modalità Bridged, consentendo alla macchina di comunicare con la rete locale del laboratorio.

Successivamente sono stati verificati:

- Nome del computer.
- Connettività di rete.
- Indirizzo IPv4.
- Gateway predefinito.
- Server DNS utilizzato.

Il DNS preferito è stato configurato con l'indirizzo IPv4 di SERVER01 (`192.168.1.24`), in modo da consentire a SERVER02 di individuare il dominio Active Directory esistente.

## 4. Ingresso nel dominio

Prima della promozione, SERVER02 è stato aggiunto al dominio esistente.

**Dominio di destinazione:**

```text
destronet.local
```

Per completare l'operazione sono state utilizzate le credenziali di un account autorizzato del dominio.

Dopo l'autenticazione e la conferma dell'operazione, SERVER02 è entrato correttamente nel dominio.

## 5. Installazione del ruolo AD DS

Da Server Manager è stato installato il ruolo:

**Active Directory Domain Services (AD DS)**

Al termine dell'installazione è stata avviata la procedura di promozione del server.

È stata selezionata l'opzione:

**Aggiungi un controller di dominio a un dominio esistente**

Il dominio indicato è stato:

```text
destronet.local
```

## 6. Promozione a Domain Controller aggiuntivo

Durante la procedura di configurazione sono state selezionate le seguenti opzioni:

- Domain Name System (DNS) Server.
- Global Catalog (GC).

È stata inoltre impostata la password per la modalità di ripristino dei servizi directory (DSRM).

Come origine della replica è stato selezionato SERVER01.

I percorsi predefiniti dei database e dei file di Active Directory sono rimasti invariati:

| Componente | Percorso |
|---|---|
| Database NTDS | `C:\Windows\NTDS` |
| SYSVOL | `C:\Windows\SYSVOL` |

La procedura è stata completata e SERVER02 è stato riavviato.

*Nota di sicurezza: la password DSRM è una credenziale riservata e non deve essere inserita nella documentazione pubblica.*

## 7. Verifiche successive alla promozione

Dopo il riavvio sono state effettuate verifiche tramite gli strumenti grafici di amministrazione di Windows Server.

### 7.1 Utenti e computer di Active Directory

In Active Directory Users and Computers è stata aperta l'unità organizzativa:

```text
Domain Controllers
```

Sono stati individuati entrambi i server:

- SERVER01
- SERVER02

Questo ha consentito di verificare la presenza dei due Domain Controller nella struttura del dominio.

### 7.2 Siti e servizi di Active Directory

In Active Directory Sites and Services è stato aperto il sito:

```text
Default-First-Site-Name
```

All'interno della sezione Servers sono stati individuati SERVER01 e SERVER02.

Entrambi risultano configurati come Domain Controller e Global Catalog.

## 8. Considerazioni tecniche

Al termine della promozione, il dominio dispone di due Domain Controller:

| Server | Ruolo |
|---|---|
| SERVER01 | Domain Controller principale, DNS e Global Catalog |
| SERVER02 | Domain Controller aggiuntivo, DNS e Global Catalog |

Entrambi appartengono attualmente allo stesso sito Active Directory predefinito e alla stessa rete locale.

La separazione geografica tra Italia e Australia non è ancora stata realizzata in questa fase.

## 9. Conclusione

SERVER02 è stato aggiunto correttamente al dominio `destronet.local` e promosso a Domain Controller aggiuntivo.

La presenza di due Domain Controller costituisce la base per le successive verifiche della replica Active Directory e per la configurazione della replica DFS.

---

**Ambiente:** laboratorio virtualizzato Windows Server 2022 su VMware.

**Progetto:** Active Directory – Windows Server Labs.
