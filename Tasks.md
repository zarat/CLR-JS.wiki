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

2 Tasks asynchron im Hintergrund ausführen.
```Javascript
let done = 0;
let x = 0;

function doWork(maxVal) {
    let i = 0;
    while(i < maxVal) {
        x++; 
        i++;
    }
    done += 1; 
}

task doWork(100000);
task doWork(200000);

while(true) {
    print(x);
    if (done >= 2) 
		break;
    yield;
}
```

2 Tasks asynchron im Hintergrund ausführen, die an den selben Daten arbeiten. Ein Lock-Objekt kann nur von einem Task zur selben Zeit gelockt werden.
```Javascript
let done = 0;
let x = 0;

function doWork(maxVal) {
    let i = 0;
    while(i < maxVal) {
        lock("g") { x++; }
        i++;
    }
    lock("g") { done += 1; }
}

task doWork(100000);
task doWork(200000);

while(true) {
    lock("g") {
        print(x);
        if (done >= 2) break;
    }
    yield;
}
```


Stats
```Javascript
setTaskLimit(4);        // max. 4 parallel
setTaskQueueLimit(500); // max. 500 pending+running
print(taskStats());     // { MaxConcurrency: ..., QueueLimit: ..., Queued: ... }
```