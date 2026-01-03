# Werte / Typen
* number (intern double)
* string
* bool
* null
* array → [1, "a", true]
* object → {a: 1, b: "x"}
```Javascript
let n = 3.14;
let s = "hi";
let b = true;
let x = null;

let arr = [1,2,3];
let obj = {a:1, b:"Hello"};
print(arr.length);
print(obj.a);
```

# Variablen und Blöcke
```Javascript
let x = 1;
{
  let x = 2;
  print(x); // 2
}
print(x);   // 1
```

# Operatoren
* Arithmetik: + - * / % **
* Vergleich: == != < <= > >=
* Bool: && || !
* Bitwise: & | ^ ~
* Inc/Dec: ++ --
* Zuweisung: = += -= *= /= %=

# Kontrollstrukturen
```Javascript
let a = 7;

// if else
if (a < 10) 
{
    print("small"); 
} 
else 
{
    print("big");
}

// while
let i = 0;
while(i < 3) 
{ 
    print(i); 
    i++; 
}

// for
let sum = 0;
for(let k = 0; k < 5; k++) 
{
    sum += k;
}
print(sum);

// foreach
let arr = [2,4,6];
foreach(el in arr) 
{
    print(el);
}

let obj = { 
    a: 1, 
    b: 2, 
    c: 3
};
foreach(k, v in obj) 
{
    print(k + " -> " + v);
}
```

# Funktionen (Closures)
```Javascript
function add(a,b){ return a+b; }
print(add(2,3));

let mk = function(x){
  return function(y){ return x+y; }
};
let f = mk(10);
print(f(5)); // 15
```

# Klassen
```Javascript
class Test 
{
	mul(val1, val2) 
	{ 
		return val1 * val2; 
	}
}

let t = new Test();

let result = t.mul(2, 3);
```

Konstruktor
```Javascript
class Test 
{
	constructor(val) 
	{
		this.val = val;
	}
	mul(val) 
	{ 
		return this.val * val; 
	}
}

let t = new Test(2);

let result = t.mul(3);
```

# Threading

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

```Javascript
function awaitResult(task) {
    await task;
    return task.Result;
}

let result = awaitResult(LangeOperationAsync(3));
```

## Concurrency

lock
* lock("name") ist ein named lock
* lock(obj) sperrt auf dem Objekt
* primitives sind verboten (lock(1) -> error)

```Javascript
let c = 0;

task 
{ 
    lock("g") 
    { 
        c += 1; 
    } 
}

task 
{ 
    lock("g") 
    { 
        c += 1; 
    } 
}

while(true)
{
    lock("g")
    {
        if(c >= 2) break;
    }
    yield;
}
```

Task-Limit prüfen/setzen
```Javascript
print(taskStats());      // {MaxConcurrency:..., QueueLimit:..., Queued:...}

setTaskLimit(4);         // max 4 gleichzeitig
setTaskQueueLimit(200);  // max 200 queued+running

// Demo: viele tasks enqueuen
let ok = 0;
for(let i=0;i<100;i++){
  task { lock("g"){ ok += 1; } };
}
while(true){
  lock("g"){ if(ok >= 100) break; }
  yield;
}
print("done");
```