Background Task arbeitet, UI wird live aktualisiert
```Javascript
import System.Windows.Forms as WinForms;
import System.Drawing as Drawing;

let form = new WinForms.Form();
form.Text = "uiAsync Demo";
form.Width = 500;
form.Height = 220;

let lbl = new WinForms.Label();
lbl.AutoSize = true;
lbl.Left = 20;
lbl.Top = 20;
lbl.Text = "Start...";
form.Controls.Add(lbl);

let btn = new WinForms.Button();
btn.Text = "Start Work";
btn.Left = 20;
btn.Top = 60;
btn.Width = 120;
form.Controls.Add(btn);

// Button click => starte background task
btn.Click = function() {

    // disable button im UI thread
    ui(form, function() { btn.Enabled = false; lbl.Text = "Working..."; });

    let t = task {
        let i = 0;
        while (i < 100) {
            i += 1;

            // UI update queued (non-blocking)
            uiAsync(form, function() {
                lbl.Text = "Progress: " + i + "%";
            });

            // bisschen "yield" damit man Updates sieht
            yield;
        }

        // am Ende nochmal UI update + enable
        uiAsync(form, function() {
            lbl.Text = "Done!";
            btn.Enabled = true;
        });

        return 123; // Beispiel-Result
    };

    // Optional: auf Task warten und Result ausgeben (blockt Script-Thread, nicht UI)
    let res = await t;
    print("Task result: " + res);
};

form.ShowDialog();
```

Buttons mit Task hinzufügen
```Javascript
import System.Windows.Forms as WinForms;

let form = new WinForms.Form();
form.Text = "ui() thread-safe add";
form.Width = 600;
form.Height = 300;

let panel = new WinForms.FlowLayoutPanel();
panel.Dock = WinForms.DockStyle.Fill;
form.Controls.Add(panel);

// erst starten wenn Form wirklich angezeigt wurde (Handle + MessagePump aktiv)
form.Shown = function() {
    task {
        let i = 0;
        while (i < 20) {
            i += 1;

            ui(form, function() {
                let b = new WinForms.Button();
                b.Text = "Btn " + i;
                b.Width = 80;
                panel.Controls.Add(b);
            });

            yield;
        }
    };
};

form.ShowDialog();
```

Logger in TextBox
```Javascript
import System.Windows.Forms as WinForms;

let form = new WinForms.Form();
form.Text = "Log Demo";
form.Width = 700;
form.Height = 400;

let box = new WinForms.TextBox();
box.Multiline = true;
box.Dock = WinForms.DockStyle.Fill;
box.ScrollBars = WinForms.ScrollBars.Vertical;
form.Controls.Add(box);

function log(msg) {
    uiAsync(form, function() {
        box.AppendText(msg + "\r\n");
    });
}

form.Shown = function() {
    let t = task {
        let i = 0;
        while (i < 50) {
            i += 1;
            log("tick " + i);
            yield;
        }
        log("finished");

        // optional: Form automatisch schließen
        uiAsync(form, function() { form.Close(); });

        return 1;
    };

    // optional: auf Task warten (nur Script-Thread)
    await t;
};

form.ShowDialog();
```