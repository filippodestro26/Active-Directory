# 04 – Topologia e replica Active Directory

## 1. Obiettivo

Questo documento descrive la configurazione della topologia di replica Active Directory tra i due Domain Controller del laboratorio: SERVER01 e SERVER02.

L'obiettivo è predisporre e verificare la comunicazione tra i controller di dominio, in modo che le modifiche apportate alla directory possano essere replicate tra i server.

## 2. Ambiente di laboratorio

| Componente | Configurazione |
|---|---|
| Dominio | `destronet.local` |
| Domain Controller 1 | SERVER01 |
| Indirizzo IPv4 SERVER01 | `192.168.1.24` |
| Domain Controller 2 | SERVER02 |
| Indirizzo IPv4 SERVER02 | `192.168.1.12` |
| Sito Active Directory | `Default-First-Site-Name` |
| Rete locale | `192.168.1.0/24` |

In questa fase entrambi i Domain Controller appartengono allo stesso sito Active Directory e alla stessa rete locale.

## 3. Verifica della struttura dei siti

Attraverso lo strumento grafico **Active Directory Sites and Services** è stata verificata la struttura dei siti.

Percorso utilizzato:

```text
Sites
└── Default-First-Site-Name
    └── Servers
        ├── SERVER01
        └── SERVER02
```

Entrambi i server risultano presenti nel sito predefinito.

All'interno delle rispettive strutture sono stati individuati gli elementi relativi ai servizi NTDS e ai Domain Controller.

## 4. Generazione della topologia di replica

Durante la verifica iniziale non erano immediatamente visibili gli oggetti di connessione NTDS.

È stata quindi eseguita l'operazione grafica:

**Controlla topologia di replica**

L'operazione ha consentito al servizio KCC (Knowledge Consistency Checker) di generare gli oggetti di connessione necessari alla topologia di replica.

Dopo l'aggiornamento della visualizzazione sono comparsi gli oggetti di connessione relativi ai Domain Controller.

## 5. Ruolo del KCC

Il Knowledge Consistency Checker (KCC) è il componente di Active Directory responsabile della generazione e della gestione della topologia di replica.

Il KCC analizza la struttura dei siti e dei Domain Controller e determina le connessioni necessarie per mantenere la replica della directory.

Gli oggetti di connessione NTDS rappresentano le relazioni attraverso le quali viene organizzata la replica tra i controller di dominio.

## 6. Distinzione tra topologia e replica effettiva

La presenza degli oggetti di connessione NTDS dimostra che la topologia di replica è stata generata.

Tuttavia, la sola presenza di questi oggetti non dimostra che la replica degli oggetti Active Directory sia avvenuta correttamente.

Per completare la verifica è necessario eseguire controlli specifici sullo stato della replica e un test pratico di propagazione di un oggetto della directory tra SERVER01 e SERVER02.

## 7. Comandi utili per le verifiche

I seguenti comandi PowerShell possono essere utilizzati per approfondire i controlli sulla replica.

### 7.1 Verifica dello stato della replica

```powershell
repadmin /replsummary
```

Fornisce un riepilogo degli errori e dello stato delle operazioni di replica.

### 7.2 Visualizzazione delle connessioni di replica

```powershell
repadmin /showrepl
```

Mostra le informazioni sulle connessioni e sui tentativi di replica in ingresso.

### 7.3 Verifica diagnostica del Domain Controller

```powershell
dcdiag
```

Esegue una serie di controlli diagnostici sul Domain Controller.

*Nota: questi comandi sono riportati come strumenti di verifica. I relativi risultati devono essere acquisiti ed eventualmente aggiunti alla documentazione dopo l'esecuzione.*

## 8. Attività ancora da completare

Per considerare verificata anche la replica effettiva degli oggetti Active Directory, restano da documentare:

- Esecuzione di `repadmin /replsummary`.
- Esecuzione di `repadmin /showrepl`.
- Creazione di un oggetto di test su SERVER01.
- Verifica della presenza dello stesso oggetto su SERVER02.
- Eventuale verifica della propagazione nella direzione opposta.

Questi controlli permetteranno di distinguere la corretta generazione della topologia dalla replica effettivamente funzionante.

## 9. Considerazioni tecniche

La replica Active Directory e la DFS Replication sono due meccanismi distinti.

- **Replica Active Directory:** mantiene sincronizzati gli oggetti della directory, come utenti, gruppi e configurazioni del dominio.
- **DFS Replication (DFSR):** consente la sincronizzazione dei contenuti delle cartelle configurate per la replica.

Entrambi i servizi sono importanti per l'infrastruttura, ma devono essere verificati separatamente.

## 10. Conclusione

In questa fase è stata verificata la presenza di SERVER01 e SERVER02 nel sito Active Directory predefinito ed è stata generata la topologia di replica tramite l'operazione di controllo del KCC.

La verifica della replica effettiva degli oggetti Active Directory rimane un'attività da completare e documentare con test specifici.

---

**Ambiente:** laboratorio virtualizzato Windows Server 2022 su VMware.

**Progetto:** Active Directory – Windows Server Labs.
