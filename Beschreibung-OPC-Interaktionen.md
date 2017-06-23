# Beschreibung
Der OPC Client, welcher sich innerhalb des IoT-Gateways befindet wird beim Start des Systems als Thread gestartet. Innerhalb des Gateways wird der OPC Client als Datenerfasser bezeichnet, da der OPC Client die Daten vom OPC Server erfasst. 

Beim Start des Systems wird die run(config_filename) aufgerufen welche in der starter.c Datei definiert ist. Dort wiederum wird das Konfigurationsfile verarbeitet und die Konfigurationen für die weiteren Threads weitergegeben. 

```c
IG_Config * erfassercfg = IG_Config_create(opccfg_filename, IG_CONFIG_OPC);
```
Nach erstellen der Konfiguration über das entsprechende Konfigurationsfile, wird der Erfasser initialisiert. Dies geschieht über folgenden Aufruf:

```c
IG_Datenerfasser * erfasser = IG_Datenerfasser_create_nonBlocking(erfassercfg);
```

Die Struktur des Datenerfassers sieht hierbei folgendermaßen aus:

```c
typedef struct{
    IG_Queue * queue;
    IG_Config * config;
    pthread_t erfasserThread;
    IG_Bool running;
} IG_Datenerfasser;
```
Durch den Aufruf der Funktion IG_Datenerfasser_create_nonBlocking(erfassercfg) bekommt die Struktur bzw. der Erfasser seine Konfiguration und eine Queue zugewiesen, in die der Datenerfasser später seine erfassten Daten schreibt. Bei der Queue handelt es sich hierbei um eine „non Blocking Queue“ (siehe Dokumentation Queue). Der Thread in der Struktur ist später der Thread in dem die Loop des Datenerfasser läuft.

Als nächstes wird die Funktion init_erfasser(erfasser) aufgerufen, wobei hier die oben erstellte IG_Datenerfasser Struktur übergeben wird. Diese Funktion ist in der datenerfasser.c definiert und initialisiert zu Beginn einen OPC Client mit folgender Funktion aus dem open62541 Stack:
```c
UA_Client *client = UA_Client_new(UA_ClientConfig_standard);
```
Für den OPC Client wird eine Standardkonfiguration verwendet welche vom open62541 Stack definiert worden ist. Diese Struktur sieht folgendermaßen aus:
```c
const UA_EXPORT UA_ClientConfig UA_ClientConfig_standard = {
    .timeout = 5000, /* 5 seconds */
    .secureChannelLifeTime = 10 * 60 * 1000, /* 10 minutes */
    .logger = UA_Log_Stdout,
    .localConnectionConfig = {
        .protocolVersion = 0,
        .sendBufferSize = 65535, /* 64k per chunk */
        .recvBufferSize  = 65535, /* 64k per chunk */
        .maxMessageSize = 0, /* 0 -> unlimited */
        .maxChunkCount = 0 /* 0 -> unlimited */
    },
    .connectionFunc = UA_ClientConnectionTCP
};
```
Des Weiteren wird die Adresse des OPC Servers aus der OPC Konfigurations XML Datei geholt, um sich mit diesem verbinden zu können:
```c
IG_ConfigResponse res;
if(IG_Config_OPC_get_conn_string(erfasser->config,&res) != 	IG_STATUS_GOOD){
        UA_Client_delete(client);
        return IG_STATUS_BAD;
}
```
Daraufhin verbindet sich der Client mit dem entsprechenden OPC Server über folgende Funktion, welche der open62541 Stack zur Verfügung stellt:
```C
retval = UA_Client_connect(client, (char*)res.data);
    if(retval != UA_STATUSCODE_GOOD) {
        UA_Client_delete(client);
        return IG_STATUS_BAD;
    }
```

## Die Kommunikation zwischen Server und Client:

Der OPC Server hat mehrere Knotenpunkte, welche in unserem Fall Messwerte halten. Der Client will diese Messwerte in einem bestimmten Intervall haben. Somit abonniert er einen oder mehrere Knotenpunkte und fragt den Server, nach dem definierten Zeitintervall, nach den abonnierten Werten. Will man mehrere Werte, allerdings in unterschiedlichen Intervallen haben, macht der Client mehrere Abonnements auf die verschiedenen Knoten. 

Parameter sind hierbei der initialisierte Client (siehe oben) und der String aus der OPC Konfigurationsdatei welcher die Adresse des OPC Servers ist.

Ist das Erstellen der Verbindung erfolgreich, wird eine Struktur erstellt, welche die nötigen Informationen zur Beobachtung des OPC Servers speichert.


Zu diesen Informationen gehören die sogenannten „Monitored Items“ bzw. die Knotenpunkte die vom Client beobachtet werden sollen und die Information wie der Client darauf zugreifen kann. Die Informationen die für die Abonnements benötigt werden, werden ebenfalls in dieser Struktur gespeichert.
Die Funktion:  

```C
OPC_init(client, nodeStruct, erfasser);
```
liest nun aus der Konfigurationsdatei was abonniert werden muss und in welchem Zeitintervall, sprich welcher Knoten muss in welches Abonnement bzw. wie viele Abonnements muss der Client machen. Daraufhin speichert das System die Daten, die nötig sind um auf den  OPC Server zuzugreifen, in der  nodeStruct Struktur.

Anschießend geht es an das Starten des OPC Client Threads. Dieser benötigt allerdings Informationen, welche dem Thread über folgende Struktur übergeben werden:
```c
IG_Datenerfasser_threadparamerters * param = (IG_Datenerfasser_threadparamerters*)malloc(sizeof(IG_Datenerfasser_threadparamerters));
    
param->erfasser = erfasser;
param->client = client;
param->nodes = nodeStruct;

if(pthread_create(&erfasser->erfasserThread, NULL, (void*) 	start_OPC_Client_thread, param) != 0){
            printf("OPC Client konnte nicht gestartet werden\n");
            return IG_STATUS_BAD;
} 

return IG_STATUS_GOOD;
```
Die Threadfunktion des OPC Clients sieht dann folgendermaßen aus:
```C
void start_OPC_Client_thread(void * param){
    printf("Erfasser Thread started!\n");
    UA_Client * client = ((IG_Datenerfasser_threadparamerters*) param)->client;
    IG_Datenerfasser * erfasser = ((IG_Datenerfasser_threadparamerters*) param)->erfasser;
    IG_OPC_Nodes * node_struct = ((IG_Datenerfasser_threadparamerters*) param)->nodes;
  while (1) {
    //Subscriptions werden ausgeführt/angefragt
    //Main loop des Clients
    if(!erfasser->running)
        break;
    UA_Client_Subscriptions_manuallySendPublishRequest(client);
  }
```
In der Loop wird lediglich eine Funktion des open62541 Stacks ausgeführt, welche die in der init_OPC(...) definierten und erstellten Abonnements abfragt und sich die dementsprechenden Werte vom OPC Server holt.

Wird ein Wert abgefragt wird die Weiterverarbeitung eingeleitet. Dies geschieht über die vom  open62541 Stack vorgegebene Callback Funktion, welche eine IG_Data Struktur initialisieren soll, um diese weiterverarbeiten zu können:
```c
void response_handler(UA_UInt32 monId, UA_DataValue *value, void *newMonitoredItem) {
   
    IG_Data *data = IG_Data_create_empty();

    IG_OPC_Item *dataInfo = (IG_OPC_Item*) newMonitoredItem;
    
    if(value->value.data == NULL){
        printf("Datapointer ist NULL");
        return;
    }
    switch((intptr_t)value->value.type->typeIndex){
        case UA_TYPES_DOUBLE:
            data->datatype = IG_DOUBLE;
            break;
        case UA_TYPES_BYTE:
            data->datatype = IG_BYTE;
            break;
        default: printf("Unknowen Type\n");
            break;
    }
    
    data->timestamp = value->sourceTimestamp;
    //UA_String sourceTimestamp = UA_DateTime_toString(value->sourceTimestamp);
    //printf("%.*s\n", (int)sourceTimestamp.length, sourceTimestamp.data);

    //zuweisung der Daten
    data->data = value->value.data;

    //Zuweisung der internen Id
    data->id = dataInfo->internal_id;

    //Testausgabe
    //printf("ItemId:  %d\tWert:  %f   \t\n", data->id,*((double*)data->data));
    
    //(void*)data pointer soll nicht gefreet werden da dieser weiter
    //verwendet wird
    value->value.storageType = UA_VARIANT_DATA_NODELETE;
    
    //Schreibe data in Queue

    IG_Queue_put(dataInfo->queue, data);
}
```
In der Callback Funktion werden nun die empfangenen Daten verarbeitet und in Form einer IG_Data Struktur an die Queue weitergegeben. Hierbei ist anzumerken, dass über den void Pointer eine Struktur vom Typ  IG_OPC_Item ankommt, welche den zu verarbeitenden Wert beschreibt (in welche Queue muss der Wert geschrieben werden, was ist es für ein Wert,...). Diese Struktur sieht wie folgt aus:
```c
typedef struct {
    IG_UInt32   monId;
    IG_UInt32   to_sub_id   ;//which subscription it belongs to
    IG_UInt32   nodeid      ;//the numeric (for now!) OPCUA NodeId
    IG_Id       internal_id ;//which internal id it belongs to
    IG_Queue    *queue;
} IG_OPC_Item;
```
Nachdem alel erforderlichen Information entnommen wurden und die IG_Data Struktur gefüllt ist, wird diese mit der Funktion:
```c
IG_Queue_put(dataInfo->queue, data);
```
in die Queue zur Weiterverarbeitung (Durchschnittswertberechnung mehrerer Werte des selben Typs etc.) geschrieben.
