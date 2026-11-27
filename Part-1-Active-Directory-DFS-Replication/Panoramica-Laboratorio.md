# Panoramica del laboratorio – Active Directory e DFS Replication

## 1. Introduzione

Questo progetto documenta la realizzazione di un'infrastruttura di laboratorio basata su Windows Server 2022, Active Directory Domain Services (AD DS), DNS e DFS Replication (DFSR).

L'obiettivo è approfondire le attività di amministrazione di un ambiente Windows Server con due Domain Controller appartenenti allo stesso dominio, verificando la comunicazione tra i server, la gestione dei servizi di directory e la sincronizzazione bidirezionale di file e cartelle.

Il laboratorio è stato realizzato utilizzando macchine virtuali VMware.

## 2. Ambiente di laboratorio

L'infrastruttura è composta da due macchine virtuali Windows Server 2022 Standard Evaluation.

| Componente | SERVER01 | SERVER02 |
|---|---|---|
| Sistema operativo | Windows Server 2022 | Windows Server 2022 |
| Ruolo | Domain Controller principale | Domain Controller aggiuntivo |
| Indirizzo IPv4 | `192.168.1.24` | `192.168.1.12` |
| Dominio | `destronet.local` | `destronet.local` |
| DNS | Installato | Installato |
| Global Catalog | Abilitato | Abilitato |

**Dominio Active Directory:**

```text
destronet.local
```

**Nome NetBIOS:**

```text
DESTRONET
```

Entrambi i server appartengono alla stessa rete locale e allo stesso sito Active Directory predefinito.

## 3. Obiettivi del laboratorio

Le attività realizzate sono state organizzate nei seguenti ambiti:

- Installazione e configurazione di Active Directory Domain Services.
- Creazione del dominio `destronet.local`.
- Configurazione del primo Domain Controller SERVER01.
- Aggiunta e promozione di SERVER02 come Domain Controller aggiuntivo.
- Installazione e configurazione dei servizi DNS.
- Verifica della struttura dei siti e della topologia di replica Active Directory.
- Configurazione di cartelle condivise e relativi accessi.
- Configurazione di DFS Replication.
- Verifica della sincronizzazione bidirezionale tra i due server.

## 4. Active Directory Domain Services

SERVER01 è stato configurato come primo Domain Controller del dominio.

Successivamente SERVER02 è stato aggiunto al dominio esistente e promosso a Domain Controller aggiuntivo.

Entrambi i server dispongono dei ruoli AD DS e DNS e sono configurati come Global Catalog.

Questa configurazione permette di approfondire la gestione di un dominio con più controller di dominio.

## 5. DNS

Il servizio DNS è stato installato e configurato per supportare il funzionamento di Active Directory.

Sono state verificate le zone DNS del dominio e i record di servizio utilizzati per individuare i servizi LDAP e Kerberos.

SERVER02 utilizza SERVER01 come server DNS preferito nella configurazione di rete documentata durante la fase di aggiunta al dominio.

## 6. Replica Active Directory

È stata verificata la presenza di entrambi i Domain Controller nella struttura di Active Directory Sites and Services.

Attraverso l'operazione di controllo della topologia di replica è stata generata la struttura delle connessioni NTDS.

La verifica della replica effettiva degli oggetti Active Directory richiede controlli specifici aggiuntivi, documentati separatamente.

## 7. Cartelle condivise e DFS Replication

Nel laboratorio sono state predisposte cartelle condivise per consentire l'accesso alle risorse tra i server.

È stata inoltre configurata DFS Replication per sincronizzare file e cartelle tra SERVER01 e SERVER02.

Sono stati effettuati test in entrambe le direzioni:

- Creazione di file e cartelle su SERVER01 e verifica della loro presenza su SERVER02.
- Creazione della cartella `TEST_AUSTRALIA` su SERVER02 e verifica della sua presenza su SERVER01.

I test hanno confermato la sincronizzazione bidirezionale degli elementi utilizzati durante le prove.

## 8. Architettura attuale

L'infrastruttura realizzata in questa prima fase è composta da due server virtualizzati collegati alla stessa rete locale.

Non è stata ancora configurata una separazione geografica tra sedi, né sono stati creati siti Active Directory distinti per sedi remote.

La cartella `TEST_AUSTRALIA` è esclusivamente un elemento utilizzato durante il test di replica e non rappresenta una sede geografica.

## 9. Sviluppi futuri – Parte 2

La seconda parte del progetto prevede l'evoluzione dell'ambiente verso uno scenario aziendale distribuito geograficamente.

Tra le attività previste:

- Simulazione di due sedi geograficamente distinte: Italia e Australia.
- Configurazione di Active Directory Sites and Services.
- Definizione delle subnet associate alle sedi.
- Configurazione dei Site Link.
- Analisi della replica Active Directory tra siti differenti.
- Configurazione di DFS Namespace.
- Organizzazione delle cartelle condivise tra le sedi.
- Verifica dell'accesso alle risorse da entrambe le sedi.

Queste attività saranno documentate separatamente nella Parte 2 del progetto.

## 10. Conclusione

La prima parte del laboratorio ha permesso di realizzare un'infrastruttura Windows Server 2022 con due Domain Controller appartenenti allo stesso dominio, configurare i servizi DNS e sperimentare la sincronizzazione bidirezionale tramite DFS Replication.

Il progetto costituisce una base pratica per approfondire l'amministrazione di Active Directory, la gestione delle risorse condivise e la progettazione di infrastrutture Windows Server distribuite.

---

**Tecnologie:** Windows Server 2022, Active Directory Domain Services, DNS, DFS Replication, VMware.

**Progetto:** Active Directory – Windows Server Labs.
