Um einen OPC Server zu erstellen muss dieser zu beginn initialisiert bzw. Instanziiert werden. Des geschieht durch den Aufruf der Funktion:
```c
UA_Server_new(config);
```
In dieser Funktion wird eine Konfigurationsstruktur übergeben, welche in unserem Fall die Standartkonfiguration ist, die von open62541 initialisiert und vorgegeben wird. Das Erstellen bzw. Ändern der Konfiguration, ist über das eigenhändige initialisieren der Konfigurationsstruktur möglich. Die Standardkonfiguration sieht folgendermaßen aus:
```c
const UA_EXPORT UA_ServerConfig UA_ServerConfig_standard = {
    .nThreads = 1,
    .logger = UA_Log_Stdout,

    /* Server Description */
    .buildInfo = {
        .productUri = UA_STRING_STATIC(PRODUCT_URI),
        .manufacturerName = UA_STRING_STATIC(MANUFACTURER_NAME),
        .productName = UA_STRING_STATIC(PRODUCT_NAME),
        .softwareVersion = UA_STRING_STATIC(VERSION(UA_OPEN62541_VER_MAJOR,
                                                    UA_OPEN62541_VER_MINOR,
                                                    UA_OPEN62541_VER_PATCH,
                                                    UA_OPEN62541_VER_LABEL)),
        .buildNumber = UA_STRING_STATIC(__DATE__ " " __TIME__),
        .buildDate = 0 },
    .applicationDescription = {
        .applicationUri = UA_STRING_STATIC(APPLICATION_URI),
        .productUri = UA_STRING_STATIC(PRODUCT_URI),
        .applicationName = { .locale = UA_STRING_STATIC("en"),
                             .text = UA_STRING_STATIC(APPLICATION_NAME) },
        .applicationType = UA_APPLICATIONTYPE_SERVER,
        .gatewayServerUri = UA_STRING_STATIC_NULL,
        .discoveryProfileUri = UA_STRING_STATIC_NULL,
        .discoveryUrlsSize = 0,
        .discoveryUrls = NULL },
    .serverCertificate = UA_STRING_STATIC_NULL,

    /* Networking */
    .networkLayersSize = 0,
    .networkLayers = NULL,

    /* Login */
    .enableAnonymousLogin = true,
    .enableUsernamePasswordLogin = true,
    .usernamePasswordLogins = usernamePasswords,
    .usernamePasswordLoginsSize = 2,

    /* Limits for SecureChannels */
    .maxSecureChannels = 40,
    .maxSecurityTokenLifetime = 10 * 60 * 1000, /* 10 minutes */

    /* Limits for Sessions */
    .maxSessions = 100,
    .maxSessionTimeout = 60.0 * 60.0 * 1000.0, /* 1h */

    /* Limits for Subscriptions */
    .publishingIntervalLimits = { .min = 100.0, .max = 3600.0 * 1000.0 },
    .lifeTimeCountLimits = { .max = 15000, .min = 3 },
    .keepAliveCountLimits = { .max = 100, .min = 1 },
    .maxNotificationsPerPublish = 1000,
    .maxRetransmissionQueueSize = 0, /* unlimited */

    /* Limits for MonitoredItems */
    .samplingIntervalLimits = { .min = 50.0, .max = 24.0 * 3600.0 * 1000.0 },
    .queueSizeLimits = { .max = 100, .min = 1 }
};
```
Allerdings muss bei jeder Konfiguration der Networklayer initialisiert werden. Der Networklayer ist der Verbindungstyp und der Port über den der Server erreichbar sein soll.

Unserer OPC Server wird durch die folgenden Aufrufe und Parameter initialisiert und instanziiert:
```C
UA_ServerConfig config = UA_ServerConfig_standard;
UA_ServerNetworkLayer nl =
UA_ServerNetworkLayerTCP(UA_ConnectionConfig_standard, 16664); config.networkLayers = &nl;
config.networkLayersSize = 1;
UA_Server *server = UA_Server_new(config);
```
Dadurch erlangt man eine Referenz auf einen OPC-Server mit der entsprechenden Konfiguration.
Daraufhin werden durch die Aufrufe folgender Funktionen:
```C
defineObjectTypes(server);
addRoboterarmObjectInstance(server, "Roborterarm");
addRoboterarmTypeConstructor(server);
```
Die entsprechenden Nodes dem Server hinzugefügt. Nodes sind Knotenpunkte welche Werte oder sostige Informationen halten können. Über diese Nodes wird später auf den OPC Server zugegriffen. Die Erstellung in initialisiertung der Nodes geschieht in der Roboterarmobjekt_v2.c Datei. Die Nodes liegen später in einer Baumstruktur dar und bilden ein Objekt. In unserem Fall hält der OPC Server ein Objekt mit dem Name „Roboterarm“ welches mehrere untergeordnete Nodes besitzt. Durch folgende Aufrufe wird das Objekt dem OPC Server hinzugefügt:
```c
addRoboterarmObjectInstance(server, "Roborterarm");
addRoboterarmTypeConstructor(server);
```
Hierbei Hierbei verwenden wir die von open62541 Stack vorgegebenen Funktion und haben diese leicht modifiziert. In der Funktion:
```c
defineObjectTypes(server);
```
Wird letztendlich das eigentlich Objekt erstellt, welches später, wie schon erwähnt in einer Baustruktur vorliegt. In dieser Baumstruktur bilden die Blätter die Knotenpunkte in denen letztendlich die Werte gespeichert und abgerufen werden. Die anderen dienen zur Orientierung und Einordnung innerhalb des Objekts, wie bei einem Filesystem Ordner. Das Erstellen eines Solchen Knotens (Node) sieht folgendermaßen aus: 
```c
UA_VariableAttributes nameAttr;
UA_VariableAttributes_init(&nameAttr);
nameAttr.displayName = UA_LOCALIZEDTEXT("en_US", "Modellname");
UA_String name = UA_STRING("Robo9000");
UA_Variant_setScalar(&nameAttr.value, &name, &UA_TYPES[UA_TYPES_STRING]);

  UA_Server_addVariableNode(server, UA_NODEID_NULL, deviceTypeId,
                              UA_NODEID_NUMERIC(0, 									   UA_NS0ID_HASCOMPONENT),
                              UA_QUALIFIEDNAME(1, "Modellname"),
                              UA_NODEID_NULL, nameAttr, NULL, NULL);
```
Bei diesem Beispiel handelt es sich um ein Blatt in der Baumstruktur. Dies erkennt man an dem angegeben Nodetype: 
```c
UA_NODEID_NUMERIC(0, UA_NS0ID_HASCOMPONENT).
```
Des weiteren wird dem Knoten ein Attribut zugewiesen. In diesem Fall ist es der Modellname des Roboterarms:
```C
UA_VariableAttributes nameAttr;
UA_VariableAttributes_init(&nameAttr);
nameAttr.displayName = UA_LOCALIZEDTEXT("en_US", "Modellname");
UA_String name = UA_STRING("Robo9000");
UA_Variant_setScalar(&nameAttr.value, &name, &UA_TYPES[UA_TYPES_STRING]);
```
Dieses Attribut wird in der Darauffolgenden Funktion  UA_Server_addVariableNode(...) übergeben und Dem Server hinzugefügt.

Nun Hat man eine OPC Server in dem sich ein Roboterarm Objekt befindet. Um nun diesen Roboterarm zu simulieren werden in der Server_v2.c Datei drei Threads gestartet welche in der Roboterarmobjekt_v2.c definiert sind. Diese generieren per Zufall Werte und speisen mit diesen den OPC Server. 
```c
//Temperatur Threading Funktion
void *calcCurrentTemp(void *serverPtr) {
    printf("Temperatur Thread started\n");
    while(true){
        printf("Temperatur Wert: %f\n", Temperatur);
        //generateTemperature gibt neue Tempertur zurück vom Typ Double
        Temperatur = generateValues(2.0,-2.0,Temperatur);
        UA_Variant_setScalar(t_temperatureAttr, &Temperatur, &UA_TYPES[UA_TYPES_DOUBLE]);
        UA_Server_writeValue(serverPtr,*temperatureNodeId,*t_temperatureAttr);
        sleep(1);
    }
} 
```
Hierbei wird über die Funktion:
```c
UA_Variant_setScalar(t_temperatureAttr, &Temperatur, &UA_TYPES[UA_TYPES_DOUBLE])
```
Ein Skalar erstellt welches dann über die Funktion :
```c
UA_Server_writeValue(serverPtr,*temperatureNodeId,*t_temperatureAttr)
```
in den dementsprechenden Konten der Temperatur geschrieben wird.

Das Resultat daraus ist ein OPC Server der von einer Simulierten Maschine mit Werten gespeist wird und über eine bestimmte Adresse erreichbar ist. 

