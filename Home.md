Welcome to the CLR-JS wiki!

Pong
```Javascript
import System.Windows.Forms as WinForms;
import System.Drawing as Drawing;

let form = new WinForms.Form();
form.Text = "Pong (WinForms Script)";
form.Width = 800;
form.Height = 450;
form.KeyPreview = true;
form.BackColor = Drawing.Color.Black;

// ---- Game constants ----
let paddleW = 12;
let paddleH = 90;
let ballSize = 12;

let paddleSpeed = 7;
let baseBallSpeed = 6.0;

// ---- Game state ----
let scoreL = 0;
let scoreR = 0;

let leftY = 0;
let rightY = 0;

let ballX = 0.0;
let ballY = 0.0;
let ballVX = 0.0;
let ballVY = 0.0;

let paused = true;     // start: wait for SPACE
let running = true;

// input flags
let wDown = false;
let sDown = false;
let upDown = false;
let downDown = false;

let fontScore = new Drawing.Font("Consolas", 22);
let fontInfo  = new Drawing.Font("Consolas", 12);

// Helper clamp
let clamp = function(v, min, max) {
    if (v < min) return min;
    if (v > max) return max;
    return v;
};

let resetPositions = function() {
    let h = form.ClientSize.Height;
    leftY = (h - paddleH) / 2;
    rightY = (h - paddleH) / 2;
};

let serveBall = function(dir /* -1 left, +1 right */) {
    let w = form.ClientSize.Width;
    let h = form.ClientSize.Height;

    ballX = (w - ballSize) / 2;
    ballY = (h - ballSize) / 2;

    // Start direction + small random vertical
    let rnd = new System.Random();
    let vy = (rnd.NextDouble() * 2.0 - 1.0) * 3.0; // -3..+3

    ballVX = dir * baseBallSpeed;
    ballVY = vy;

    paused = false;
};

let pointLeft = function() {
    scoreL += 1;
    paused = true;
    serveBall(+1); // next serve to right
    paused = true; // keep paused until SPACE
};

let pointRight = function() {
    scoreR += 1;
    paused = true;
    serveBall(-1); // next serve to left
    paused = true; // keep paused until SPACE
};

// Init layout
resetPositions();
serveBall(+1);
paused = true;

// ---- Input ----
form.KeyDown = function(sender, e) {
    if (e.KeyCode == WinForms.Keys.W) wDown = true;
    if (e.KeyCode == WinForms.Keys.S) sDown = true;
    if (e.KeyCode == WinForms.Keys.Up) upDown = true;
    if (e.KeyCode == WinForms.Keys.Down) downDown = true;

    if (e.KeyCode == WinForms.Keys.Space) {
        // toggle pause OR serve
        paused = !paused;
    }

    if (e.KeyCode == WinForms.Keys.R) {
        scoreL = 0; scoreR = 0;
        resetPositions();
        serveBall(+1);
        paused = true;
    }

    if (e.KeyCode == WinForms.Keys.Escape) {
        running = false;
        form.Close();
    }
};

form.KeyUp = function(sender, e) {
    if (e.KeyCode == WinForms.Keys.W) wDown = false;
    if (e.KeyCode == WinForms.Keys.S) sDown = false;
    if (e.KeyCode == WinForms.Keys.Up) upDown = false;
    if (e.KeyCode == WinForms.Keys.Down) downDown = false;
};

form.Resize = function() {
    // keep paddles inside bounds on resize
    leftY = clamp(leftY, 0, form.ClientSize.Height - paddleH);
    rightY = clamp(rightY, 0, form.ClientSize.Height - paddleH);
};

// ---- Update loop (Timer) ----
let timer = new WinForms.Timer();
timer.Interval = 16; // ~60fps

timer.Tick = function() {
    if (!running) return;

    let w = form.ClientSize.Width;
    let h = form.ClientSize.Height;

    // paddles move
    if (wDown) leftY -= paddleSpeed;
    if (sDown) leftY += paddleSpeed;
    if (upDown) rightY -= paddleSpeed;
    if (downDown) rightY += paddleSpeed;

    leftY = clamp(leftY, 0, h - paddleH);
    rightY = clamp(rightY, 0, h - paddleH);

    if (!paused) {
        // move ball
        ballX += ballVX;
        ballY += ballVY;

        // top/bottom bounce
        if (ballY <= 0) { ballY = 0; ballVY = -ballVY; }
        if (ballY + ballSize >= h) { ballY = h - ballSize; ballVY = -ballVY; }

        // paddle rectangles
        let leftX = 20;
        let rightX = w - 20 - paddleW;

        let ballRect = new Drawing.Rectangle(ballX, ballY, ballSize, ballSize);
        let leftRect = new Drawing.Rectangle(leftX, leftY, paddleW, paddleH);
        let rightRect = new Drawing.Rectangle(rightX, rightY, paddleW, paddleH);

        // collision with left paddle
        if (ballRect.IntersectsWith(leftRect) && ballVX < 0) {
            ballX = leftX + paddleW; // push out
            ballVX = System.Math.Abs(ballVX) * 1.03; // speed up a bit

            // add "spin" depending on hit position
            let ballCenter = ballY + ballSize / 2.0;
            let paddleCenter = leftY + paddleH / 2.0;
            let rel = (ballCenter - paddleCenter) / (paddleH / 2.0); // -1..+1
            ballVY = rel * 6.0;
        }

        // collision with right paddle
        if (ballRect.IntersectsWith(rightRect) && ballVX > 0) {
            ballX = rightX - ballSize; // push out
            ballVX = -System.Math.Abs(ballVX) * 1.03;

            let ballCenter2 = ballY + ballSize / 2.0;
            let paddleCenter2 = rightY + paddleH / 2.0;
            let rel2 = (ballCenter2 - paddleCenter2) / (paddleH / 2.0);
            ballVY = rel2 * 6.0;
        }

        // scoring: out of bounds
        if (ballX + ballSize < 0) {
            pointRight();
        } else if (ballX > w) {
            pointLeft();
        }
    }

    // redraw
    form.Invalidate();
};

timer.Start();

// ---- Render ----
form.Paint = function(sender, e) {
    let g = e.Graphics;

    // clear
    g.Clear(Drawing.Color.Black);

    let w = form.ClientSize.Width;
    let h = form.ClientSize.Height;

    // mid dashed line
    let penMid = new Drawing.Pen(Drawing.Color.FromArgb(60, 255, 255, 255), 2);
    let y = 0;
    while (y < h) {
        g.DrawLine(penMid, w/2, y, w/2, y + 12);
        y += 22;
    }

    // paddles + ball
    let brush = Drawing.Brushes.White;
    let leftX = 20;
    let rightX = w - 20 - paddleW;

    g.FillRectangle(brush, leftX, leftY, paddleW, paddleH);
    g.FillRectangle(brush, rightX, rightY, paddleW, paddleH);
    g.FillRectangle(brush, ballX, ballY, ballSize, ballSize);

    // scores
    let s = scoreL + "   " + scoreR;
    let size = g.MeasureString(s, fontScore);
    g.DrawString(s, fontScore, brush, (w - size.Width) / 2, 20);

    // info
    if (paused) {
        let msg = "SPACE = Serve/Pause   W/S & Up/Down   R = Reset   ESC = Quit";
        let size2 = g.MeasureString(msg, fontInfo);
        g.DrawString(msg, fontInfo, Drawing.Brushes.Gray, (w - size2.Width) / 2, h - 40);
    }
};

form.ShowDialog();
```