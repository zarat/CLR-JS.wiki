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
class Test {
  constructor(v) { this.value = v; }
  mul(k) { return this.value * k; }
}
let t = new Test(3.14159);
print(t.mul(2));
```

# CLR Interop
Man kann Namespace und Typ importieren
```Javascript
import System.Windows.Forms as WinForms;
import System.IO.File as File;
```
CLR Objekte erstellen
```Javascript
import System.Collections.Generic.List as List;

let list = new List();
list.Add("Hello");
list.Add("World");
print(list.Count);
```
Statische Klassen (z.B System.IO.File)
```Javascript
import System.IO.File as File;
let txt = File.ReadAllText("test.txt");
print(txt);
```
Man kann CLR-Properties setzen/lesen, Methoden aufrufen, und Overloads werden automatisch gewählt.
```Javascript
let btn = new System.Windows.Forms.Button();
btn.Text = "OK";
btn.Width = 120;
btn.Height = 30;
```
Crypto
```javascript
import System.Security.Cryptography as Crypto;

let rsa = Crypto.RSA.Create();
rsa.KeySize = 2048;

let pubkey = rsa.ExportRSAPublicKey();
let pub = System.Convert.ToBase64String(pubkey);

System.Console.WriteLine("Public Key: " + pub + "\n");

let privkey = rsa.ExportRSAPrivateKey();
let priv = System.Convert.ToBase64String(privkey);

System.Console.WriteLine("Private Key: " + priv);
```
oder mit Imports
```Javascript
import System.Security.Cryptography as Crypto;
import System.Convert as Conv;
import System.Console as Console;

let rsa = Crypto.RSA.Create();
rsa.KeySize = 2048;

let pubkey = rsa.ExportRSAPublicKey();
let pub = Conv.ToBase64String(pubkey);

Console.WriteLine("Public Key: " + pub);

let privkey = rsa.ExportRSAPrivateKey();
let priv = Conv.ToBase64String(privkey);

Console.WriteLine("Private Key: " + priv);
```
CsvHelper aus DLL laden
```Javascript
loadDll("CsvHelper.dll");   // oder loadDll("CsvHelper")

import CsvHelper as Csv;
import CsvHelper.Configuration as Cfg;
import System.IO as IO;
import System.Globalization as GI;

let sw = new IO.StreamWriter("out.csv");

let config = new Cfg.CsvConfiguration(GI.CultureInfo.InvariantCulture);
config.Delimiter = ";";

let csv = new Csv.CsvWriter(sw, config);

csv.WriteField("Name");
csv.WriteField("Value");
csv.NextRecord();

csv.WriteField("A");
csv.WriteField("1");
csv.NextRecord();

csv.Dispose();
sw.Dispose();
```

# Events
Events über Zuweisung setzen
```Javascript
btn.Click = function(sender, e) {
  print("clicked!");
};
```
* sender und e sind echte CLR-Objekte (z.B. EventArgs)
* this innerhalb der Handler-Function ist ebenfalls sender
* Event entfernen: btn.Click = null;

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

## Concurrency

Einen Task starten
```Javascript
let t = task {
  let x = 21;
  return x * 2;
};
print(await t); // 42
```
oder als Expression
```Javascript
let t = task doWork(1000);
join t;
```
Task Stats (JSTask ist CLR)
```Javascript
let t = task { return 123; }
print(t.IsCompleted);
print(await t);
```
yield; macht Thread.Sleep(1) -> nützlich in Poll-Loops
```Javascript
while(!t.IsCompleted) { yield; }
```
lock
* lock("name") ist ein named lock
* lock(obj) sperrt auf dem Objekt
* primitives sind verboten (lock(1) -> error)
```Javascript
let c = 0;
task { lock("g"){ c += 1; } };
task { lock("g"){ c += 1; } };

while(true){
  lock("g"){
    if(c >= 2) break;
  }
  yield;
}
```
Task-Limit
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