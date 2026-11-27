# Parte 1 – Active Directory e DFS Replication

## 1. Panoramica del laboratorio

Questa prima fase del progetto consiste nella realizzazione di un'infrastruttura Windows Server 2022 basata su Active Directory Domain Services (AD DS), con due Domain Controller appartenenti allo stesso dominio.

Successivamente è stata configurata la replica DFS (Distributed File System Replication) per consentire la sincronizzazione bidirezionale di file e cartelle tra i due server.

## 2. Obiettivi

- Configurare un dominio Active Directory.
- Installare e configurare un Domain Controller principale.
- Aggiungere un secondo server al dominio esistente.
- Promuovere il secondo server a Domain Controller aggiuntivo.
- Configurare i servizi DNS e Global Catalog.
- Verificare la topologia di replica di Active Directory.
- Configurare DFS Replication.
- Verificare la replica bidirezionale di file e cartelle.

## 3. Ambiente di laboratorio

| Componente | Configurazione |
|---|---|
| Sistema operativo | Windows Server 2022 Standard Evaluation |
| Virtualizzazione | VMware |
| Dominio | `destronet.local` |
| NetBIOS | `DESTRONET` |
| Primo server | SERVER01 |
| Secondo server | SERVER02 |
| Servizio directory | Active Directory Domain Services |
| Replica file | DFS Replication |

## 4. Architettura

L'ambiente è composto da due server:

- **SERVER01:** Domain Controller principale del dominio.
- **SERVER02:** Domain Controller aggiuntivo del dominio esistente.

Entrambi i server operano attualmente nella stessa rete locale e nello stesso sito Active Directory predefinito.

## 5. Attività realizzate

1. Installazione e configurazione di Windows Server.
2. Configurazione del dominio Active Directory.
3. Installazione dei servizi AD DS e DNS.
4. Aggiunta di SERVER02 al dominio.
5. Promozione di SERVER02 a Domain Controller aggiuntivo.
6. Configurazione del Global Catalog.
7. Controllo della topologia di replica Active Directory.
8. Configurazione di DFS Replication.
9. Test di replica bidirezionale tra SERVER01 e SERVER02.

## 6. Risultati dei test

Sono stati effettuati test pratici di replica DFS:

- Creazione di file e cartelle su SERVER01 e verifica della loro comparsa su SERVER02.
- Creazione della cartella `TEST_AUSTRALIA` su SERVER02 e verifica della sua comparsa su SERVER01.

I test hanno confermato il funzionamento della replica bidirezionale degli elementi utilizzati nelle prove.

## 7. Documentazione tecnica

La documentazione dettagliata delle singole configurazioni, delle verifiche e dei test sarà organizzata nelle sezioni dedicate di questa cartella.

## 8. Sviluppi successivi

La seconda parte del progetto sarà dedicata alla simulazione di un'infrastruttura geograficamente distribuita tra Italia e Australia, attraverso:

- Active Directory Sites and Services.
- Configurazione delle subnet e dei Site Links.
- Replica Active Directory tra siti differenti.
- Implementazione di DFS Namespace.
- Accesso alle risorse condivise tra le sedi.

---

**Nota:** laboratorio realizzato a scopo didattico e professionale in ambiente virtualizzato con VMware.
