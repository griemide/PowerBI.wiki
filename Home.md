Welcome to the PowerBI wiki!


## Measure (examples)

**10 stellige Nummer aus Dateinamenstring (Source.Name) extrahieren**  
Beispiel: Weights_0000000148.CSV  
```Batch ID = VALUE(MID(Weights[Source.Name],FIND("_",Weights[Source.Name])+1,10))```
oder allgemeiner:  
**Nummer aus Dateinamenstring (Source.Name) zwischen '_' und '.' extrahieren**  
```Batch ID = VALUE(MID(W[Source.Name],FIND("_",W[Source.Name])+1,FIND(".",W[Source.Name])-FIND("_",W[Source.Name])))```  
**oder Darstellung mit DAX Variablen (lesbarer)**
```
Batch ID = 
VAR NumStart = FIND("_",Weights[Source.Name])
VAR NumEnd = FIND(".",Weights[Source.Name])
VAR NumString = MID(Weights[Source.Name], NumStart + 1, NumEnd - NumStart)
VAR Num = VALUE(NumString)
RETURN Num
```
**Neue Tabelle aufgrund eines Filters**  
```Weights_HiHiLoLo = FILTER('Weights_', Weights_[Bad] = 1)```  
```Batch Einlauf = FILTER('Batch', 'Batch'[Einlauf] > 0 && 'Batch'[Gutauslauf] > 0)```  
```Batch Einlauf = FILTER('Batch', 'Batch'[Einlauf] > 0 && 'Batch'[Gutauslauf] > 0 && NOT(CONTAINSSTRING('Batch'[Kommentar],"")))```

**New Table**  
```MeasureTable = Row("Author", "Michael Gries", "Contact","https://github.com/griemide/PowerBI")```  

**Google Lat, Lon:** 50.877044143876574, 9.691222909776272  
```Breitengrad = LEFT(Address[Google Lat, Lon],SEARCH(",",Address[Google Lat, Lon],1)-1)```    
```Längengrad = RIGHT(Address[Google Lat, Lon],LEN(Address[Google Lat, Lon])-FIND(",",Address[Google Lat, Lon]))```        

**Uhrzeit abtrennen **  
```feeds.time = RIGHT('feeds_af104-uwz'[channel.created_at],LEN('feeds_af104-uwz'[channel.created_at])-FIND(" ",'feeds_af104-uwz'[channel.created_at]))```      

**DAX-Ausdruck für eine neue Spalte einer Tabelle**
```
Spalte Vergleich =  
VAR A = 150  
VAR B = 100  
  
RETURN IF(A > B, B, A)
```  

## Private Power BI reports and datasets
see [PowerBI-Berichte](https://github.com/griemide/PowerBI-Berichte)
