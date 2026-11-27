# Panoramica del Laboratorio - Active Directory e DFS Replication

## 1. Introduzione

Questo progetto documenta la realizzazione di un ambiente di laboratorio basato su Windows Server 2022, Active Directory Domain Services, DNS e DFS Replication.

L'obiettivo è configurare un dominio Active Directory con due Domain Controller e verificare il funzionamento dei principali servizi di infrastruttura.

Il laboratorio è stato realizzato utilizzando macchine virtuali.

## 2. Obiettivi

Le attività svolte comprendono:

- Installazione e configurazione del primo Domain Controller.
- Creazione del dominio Active Directory.
- Configurazione del servizio DNS.
- Aggiunta di un secondo Domain Controller al dominio esistente.
- Configurazione e verifica della replica di Active Directory.
- Configurazione e verifica di DFS Replication.
- Test di sincronizzazione dei file tra i due server.

## 3. Ambiente di laboratorio

| Componente | Configurazione |
|---|---|
| Sistema operativo | Windows Server 2022 Standard Evaluation |
| Dominio | `destronet.local` |
| NetBIOS | `DESTRONET` |
| Primo Domain Controller | `SERVER01` |
| Indirizzo IP SERVER01 | `192.168.1.24` |
| Secondo Domain Controller | `SERVER02` |
| Indirizzo IP SERVER02 | `192.168.1.12` |
| Servizio directory | Active Directory Domain Services |
| Risoluzione dei nomi | DNS |
| Replica dei file | DFS Replication |
| Virtualizzazione | VMware |

*Nota: gli indirizzi IP riportati rappresentano i valori rilevati durante la configurazione del laboratorio.*

## 4. Architettura

L'ambiente è composto da due server appartenenti allo stesso dominio Active Directory.

**SERVER01**
- Primo Domain Controller installato.
- Gestisce il dominio `destronet.local`.
- Ospita il servizio DNS.
- Detiene i ruoli FSMO.

**SERVER02**
- Secondo Domain Controller del dominio.
- Utilizza Active Directory Domain Services.
- È configurato come Global Catalog.
- Partecipa alla replica di Active Directory e alla replica DFS.

## 5. Attività realizzate

### 5.1 Configurazione di SERVER01

Installazione di Windows Server 2022, configurazione iniziale del server, installazione dei ruoli Active Directory Domain Services e DNS e promozione a Domain Controller.

### 5.2 Aggiunta di SERVER02

Configurazione del secondo server, inserimento nel dominio esistente e successiva promozione a Domain Controller aggiuntivo.

### 5.3 Configurazione DNS

Verifica delle zone DNS, dei record necessari al funzionamento di Active Directory e della risoluzione dei nomi del dominio.

### 5.4 Replica Active Directory

Verifica della presenza dei due Domain Controller nella struttura Active Directory e controllo della topologia di replica.

### 5.5 DFS Replication

Configurazione e verifica della replica dei contenuti tra SERVER01 e SERVER02.

Per il test è stata utilizzata la cartella `Pubblica\Share`, all'interno della quale è stato creato il file `test01` su SERVER01.

La successiva verifica su SERVER02 ha confermato la presenza del file replicato.

## 6. Struttura della documentazione

La documentazione tecnica è organizzata in capitoli distinti:

1. Configurazione del Domain Controller SERVER01.
2. Aggiunta e promozione di SERVER02.
3. Configurazione e verifiche DNS.
4. Topologia e replica Active Directory.
5. Configurazione e test DFS Replication.

## 7. Risultato

Il laboratorio ha permesso di realizzare un ambiente Active Directory composto da due Domain Controller e di verificare la replica dei file tramite DFS Replication.

Le attività sono documentate attraverso procedure, verifiche e schermate dell'ambiente di laboratorio.

## 8. Conclusioni

Questo progetto rappresenta un'esercitazione pratica sulle tecnologie Windows Server utilizzate nell'amministrazione di infrastrutture IT.

Le attività svolte permettono di approfondire la gestione di Active Directory, DNS, Domain Controller e replica dei dati attraverso DFS Replication.
