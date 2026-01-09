# TableLayoutPanel
```Javascript
import System.Windows.Forms as WinForms;
import System.Drawing as Drawing;

let form = new WinForms.Form();
form.Text = "Layout Demo";
form.Width = 900;
form.Height = 500;

let root = new WinForms.TableLayoutPanel();
root.Dock = WinForms.DockStyle.Fill;
root.ColumnCount = 1;
root.RowCount = 3;

// Rows: 1) Top fixed, 2) Fill, 3) Bottom fixed
root.RowStyles.Add(new WinForms.RowStyle(WinForms.SizeType.Absolute, 50));
root.RowStyles.Add(new WinForms.RowStyle(WinForms.SizeType.Percent, 100));
root.RowStyles.Add(new WinForms.RowStyle(WinForms.SizeType.Absolute, 45));

// --- Top Panel
let top = new WinForms.Panel();
top.Dock = WinForms.DockStyle.Fill;

let txt = new WinForms.TextBox();
txt.Left = 10; txt.Top = 12; txt.Width = 300;

let btn = new WinForms.Button();
btn.Text = "Add Row";
btn.Left = 320; btn.Top = 10; btn.Width = 120;

let btnDel = new WinForms.Button();
btnDel.Text = "Del Row";
btnDel.Left = 430; btn.Top = 10; btn.Width = 120;

top.Controls.Add(txt);
top.Controls.Add(btn);
top.Controls.Add(btnDel);

// --- Middle: DataGridView
let dgv = new WinForms.DataGridView();
dgv.Dock = WinForms.DockStyle.Fill;
dgv.AllowUserToAddRows = false;
dgv.AutoSizeColumnsMode = WinForms.DataGridViewAutoSizeColumnsMode.Fill;
dgv.Columns.Add("c1", "Name");

// --- Bottom Panel
let bottom = new WinForms.Panel();
bottom.Dock = WinForms.DockStyle.Fill;

let status = new WinForms.Label();
status.Text = "ready";
status.Left = 10; status.Top = 12; status.AutoSize = true;

bottom.Controls.Add(status);

// compose
root.Controls.Add(top, 0, 0);
root.Controls.Add(dgv, 0, 1);
root.Controls.Add(bottom, 0, 2);

form.Controls.Add(root);

// events
btn.Click = function() {
    dgv.Rows.Add(txt.Text);
    status.Text = "rows: " + dgv.Rows.Count;
    txt.Text = "";
};
btnDel.Click = function() {
    if (dgv.SelectedRows.Count > 0) {
        // von hinten nach vorne löschen, falls mehrere markiert sind
        for (let i = dgv.SelectedRows.Count - 1; i >= 0; i--) {
            dgv.Rows.Remove(dgv.SelectedRows[i]);
        }
        status.Text = "rows: " + dgv.Rows.Count;
    } else if (dgv.CurrentRow != null) {
        // fallback: aktuelle Zeile löschen
        dgv.Rows.Remove(dgv.CurrentRow);
        status.Text = "rows: " + dgv.Rows.Count;
    } else {
        status.Text = "keine Zeile markiert";
    }
};

form.ShowDialog();
```

# FlowLayoutPanel
```Javascript
import System.Windows.Forms as WinForms;

let form = new WinForms.Form();
form.Text = "FlowLayout Demo";
form.Width = 700;
form.Height = 400;

let toolbar = new WinForms.FlowLayoutPanel();
toolbar.Dock = WinForms.DockStyle.Top;
toolbar.Height = 45;

let b1 = new WinForms.Button(); b1.Text = "Open";
let b2 = new WinForms.Button(); b2.Text = "Save";
let b3 = new WinForms.Button(); b3.Text = "Run";

toolbar.Controls.Add(b1);
toolbar.Controls.Add(b2);
toolbar.Controls.Add(b3);

let txt = new WinForms.TextBox();
txt.Multiline = true;
txt.Dock = WinForms.DockStyle.Fill;

form.Controls.Add(txt);
form.Controls.Add(toolbar);

b3.Click = function(){ txt.AppendText("Run clicked\n"); }

form.ShowDialog();
```

# SplitContainer
```Javascript
import System.Windows.Forms as WinForms;

let form = new WinForms.Form();
form.Text = "Split Demo";
form.Width = 900;
form.Height = 500;

let split = new WinForms.SplitContainer();
split.Dock = WinForms.DockStyle.Fill;
split.SplitterDistance = 250;

let list = new WinForms.ListBox();
list.Dock = WinForms.DockStyle.Fill;
list.Items.Add("Page A");
list.Items.Add("Page B");

let right = new WinForms.Panel();
right.Dock = WinForms.DockStyle.Fill;

let lbl = new WinForms.Label();
lbl.Text = "Select an item";
lbl.Left = 10; lbl.Top = 10; lbl.AutoSize = true;

right.Controls.Add(lbl);

split.Panel1.Controls.Add(list);
split.Panel2.Controls.Add(right);

list.SelectedIndexChanged = function(){
    lbl.Text = "Selected: " + list.SelectedItem;
};

form.Controls.Add(split);
form.ShowDialog();
```