Welcome to the PowerBI wiki!


## Measure (examples)

**10 stellige Nummer aus Dateinamenstring (Source.Name) extrahieren**  
Beispiel: Weights_0000000148.CSV  
```Batch ID = VALUE(MID(Weightsdata[Source.Name],FIND("_",Weightsdata[Source.Name])+1,10))```
oder allgemeiner:  
**Nummer aus Dateinamenstring (Source.Name) zwischen '_' und '.' extrahieren**  
```Batch ID = VALUE(MID(Weights[Source.Name],FIND("_",Weights[Source.Name])+1,FIND(".",Weights[Source.Name])-FIND("_",Weights[Source.Name])))```

**New Table**  
```MeasureTable = Row("Author", "Michael Gries", "Contact","https://github.com/griemide/PowerBI")```  

**Google Lat, Lon:** 50.877044143876574, 9.691222909776272  
```Breitengrad = LEFT(Address[Google Lat, Lon],SEARCH(",",Address[Google Lat, Lon],1)-1)```    
```Längengrad = RIGHT(Address[Google Lat, Lon],LEN(Address[Google Lat, Lon])-FIND(",",Address[Google Lat, Lon]))```    

## Private Power BI reports and datasets
see [PowerBI-Berichte](https://github.com/griemide/PowerBI-Berichte)
