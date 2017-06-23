
# Anforderung:
Festlegung innerhalb des Projekts nötiger Datentypen und zugehöriger Hilfsfunktionen.

# Umsetzung:

## Datentypen:

**Primitives:**
```c
typedef bool IG_Bool;
typedef uint32_t IG_UInt32;
typedef uint64_t IG_UInt64;
typedef int32_t IG_Int32;
typedef int64_t IG_Int64;
typedef uint8_t IG_Byte;
typedef float IG_Float;
typedef double IG_Double;
```
**Datentyp der als interne ID dient:**
```c
typedef uint32_t IG_Id; 
```

**Datentyp für Zeit:**
in 100ns Intervallen (seit 01.01.1601)
```c
typedef uint64_t IG_Duration;
typedef uint64_t IG_DateTime;
```

**Enumarations:**
```c
typedef enum {
    IG_STATUS_GOOD, 
    IG_STATUS_BAD,
    /*add more as needed*/
} IG_Status;
```

```c
typedef enum {
    IG_BYTE,
    IG_DOUBLE, 
    IG_FLOAT,
    IG_NULL,
    IG_INT32,
    IG_UINT32,
    IG_INT64,
    IG_UINT64,
    IG_DATETIME,
    IG_DURATION,
    IG_BOOL,
    IG_CHAR
} IG_Datatype;
```

**IG_Data:**
```c
typedef struct{
	IG_Id id;
	IG_Datatype datatype;
        IG_DateTime timestamp;
	void * data;
} IG_Data;
```
* `id`: Die Interne Id zu der der Datensatz gehört
* `datatype`: Der Datentyp den dieser Datensatz beinhaltet
* `timestamp`: Der Zeitstempel dieses Datensatzes
* `data`: Pointer auf die eigentlichen Daten

## Datums und Zeitfunktionen
### Erzeugung vom momentanen Zeitpunkts
```c
IG_DateTime IG_DateTime_now()
```
Die Funktion benutzt intern `time()` und rechnet die UNIX-Time dann um in das IG_DateTime-format.

**Parameter:**
Keine

**Rückgabewert:**
Momentaner Zeitpunkt.

### Erzeugung eines zukünftigen Zeitpunktes
```c
IG_DateTime IG_DateTime_add_duration(IG_DateTime time, IG_Duration duration)
```
Die Funktion liefert den Zeitstempel der sich aus time + duration ergibt.

**Parameter:**
* `time`: Der Zeitpunkt auf den addiert wird
* `duration`: Das Intervall das addiert werden soll

**Rückgabewert:**
addierter Zeitpunkt


### Erzeugung eines Intervalls

```c
IG_Duration IG_Duration_from_ms(IG_Uint64 ms)
IG_Duration IG_Duration_from_s(IG_Uint64 s)
```
Erstellt ein Intervall von einer Anzahl von (Milli-)Sekunden

**Parameter:**
* `(m)s`: die Anzahl der (Milli-)Sekunden

**Rückgabewert:**
Intervall welches den (Milli-)Sekunden entspricht

## IG_Data Funktionen

### Erzeugung eines Datensatzes
```c
IG_Data * IG_Data_create(IG_Id id, 
			              IG_Datatype type, 
				     void * data, 
				     IG_DateTime time);
```
Erstellt ein Datensatz aus den übergebenen Parametern. Speicher wird auf dem Heap neu allokiert. Die Daten im data pointer werden dabei nicht kopiert, sie sollten daher auf dem Heap liegen und nicht freigegeben werden.

**Parameter:**
* `id`: Die Interne Id
* `type`: Der Datentyp
* `data`: Der Pointer auf die Daten
* `time`: Zeitstempel

**Rückgabewert:**
Pointer auf die neue Struktur

```c
IG_Data * IG_Data_create_empty();
```
Erstellt ein neuen leeren Datensatz auf dem Heap

**Parameter:**
-

**Rückgabewert:**
Pointer auf die neue Struktur

### Kopieren eines Datensatzes
```c
IG_Data * IG_Data_copy(IG_Data * data);
```
Erstellt ein neuen Datensatz auf dem Heap, welcher eine Kopie des Parameters ist. Dabei handelt es sich um eine tiefe Kopie.

**Parameter:**
* `data`: Die Struktur die kopiert werden soll.

**Rückgabewert:**
Pointer auf die neue Struktur

### Löschen eines Datensatzes
```c
void IG_Data_delete_members(IG_Data * data);
```
Löscht den benötigten speicher der für die gespeicherten Daten benötigt wurden. Nur ausführen wenn die Daten von keiner anderen Stelle aus benutzt werden. Danach `IG_Data_delete()` aufrufen.

**Parameter:**
* `data`: Die Struktur von der die Daten gelöscht werden sollen.

**Rückgabewert:**
Keiner

```c
void IG_Data_delete(IG_Data * data);
```
Löscht den benötigten Speicher der Struktur (`free()`). Gibt den Speicher der für die Daten benötigt wird **NICHT** frei.

**Parameter:**
* `data`: Die Struktur die gelöscht werden soll.

**Rückgabewert:**
Keiner

## Sonstiges
```c
void * IG_Data_allocate(IG_Datatype type);
```
Allokiert Speicher auf dem Heap für den entsprechenden Datentyp

**Parameter:**
* `type`: Der Typ für den Speicher allokiert werden soll.

**Rückgabewert:**
Pointer auf den allokierten Speicher.

