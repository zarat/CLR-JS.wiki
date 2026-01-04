```Javascript
// 1. Ruft man direkt die Eigenschaft Result ab blockiert der Task bis das Result da ist.
let result = LangeOperationAsync(1).Result;
```
```Javascript
// 2. Hier wird nur der Task gestartet aber noch kein Result abgerufen
let t = Test.LangeOperationAsync(3);

// Bis das Result da ist kann man andere Aufgaben ausführen
while(!t.IsCompleted)
{	
    print(".");  
} 

// await wartet bis der Task fertig ist
await t;      

// Erst hier holen wir das result       
print(t.Result);
```
```Javascript
// 3. Leere Variable erstellen
let result = null;

// Task in einem eigenen Block starten, result wird gesetzt sobald das Result da ist
task {
	let tmp = Test.LangeOperationAsync(2);
	result = tmp.Result;
}

// Hier kann man andere Aufgaben ausführen bis das Result im Hintergrund gesetzt wurde
while(result == null)
{	
	print(".");  
}   

// Das fertige Result
print(result); 
```
