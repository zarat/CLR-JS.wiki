```Javascript
// 1. blockiert
let result = LangeOperationAsync(1).Result;

// 2. blockiert nicht
let t = Test.LangeOperationAsync(3);
while(!t.IsCompleted)
{	
    print(".");  
} 
await t;             
print(t.Result);

// 3. Da sselbe wie 2 aber als Statement expression
let result = null;
task {
	let tmp = Test.LangeOperationAsync(2);
	result = tmp.Result;
}
while(result == null)
{	
	print(".");  
}    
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

Tasks als Expressions
```Javascript
let t = task {
    // eigener Block im Background
    let x = 21;
    return x * 2;        // optional
};

print(await t);          // -> 42

task {
    print("fire and forget");
};
```

Stats
```Javascript
setTaskLimit(4);        // max. 4 parallel
setTaskQueueLimit(500); // max. 500 pending+running
print(taskStats());     // { MaxConcurrency: ..., QueueLimit: ..., Queued: ... }
```