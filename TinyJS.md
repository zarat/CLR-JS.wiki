Ein Interpreter im Interpreter
```Javascript
//  Statements: let/var, function, return, if/else, while, break, continue, expr;
//  Expr: literals, vars, (), + - * / %, < <= > >=, == !=, && ||, ! - +, calls, member, index, assignment (=)
//
// Usage:
//   runTinyJS("let x=3; while(x>0){ print(x); x=x-1; } print(\"done\");");

let hostPrint = print;

let TINY_OK = true;
let TINY_ERR = "";

function fail(msg) {
    if (TINY_OK) {
        TINY_OK = false;
        TINY_ERR = msg;
    }
}

function ok() { return TINY_OK; }

// String equals by value (wichtig, falls irgendwo noch ref-semantik)
function eqs(a, b) {
    if (a == null) return b == null;
    return a.Equals(b);
}

// nur bei Strings gilt: ("" + v) == v
function isString(v) {
    if (v == null) return false;
    return (("" + v) == v);
}

function ch(src, i) {
    let n = src.Length;
    if (i < 0 || i >= n) return "\0";
    return src.Substring(i, 1);
}

function toChar(c1) { return System.Convert.ToChar(c1); }

function isWs(c) { return System.Char.IsWhiteSpace(toChar(c)); }
function isLetter(c) { return System.Char.IsLetter(toChar(c)); }
function isDigit(c) { return System.Char.IsDigit(toChar(c)); }

function isIdentStart(c) { return eqs(c, "_") || eqs(c, "$") || eqs(c, "@") || isLetter(c); }
function isIdent(c) { return isIdentStart(c) || isDigit(c); }

function digitVal(c) { return System.Convert.ToInt32(toChar(c)) - 48; }

// simple number parser: [ws][+/-]?digits[.digits][ws]
// gibt NaN (0/0) zurück, wenn ungültig
function parseNumStr(s) {
    if (s == null) return 0 / 0;
    let i = 0; let n = s.Length;

    while (i < n && isWs(ch(s, i))) i = i + 1;

    let sign = 1;
    if (i < n && eqs(ch(s, i), "-")) { sign = -1; i = i + 1; }
    else if (i < n && eqs(ch(s, i), "+")) { i = i + 1; }

    let got = false;
    let ip = 0;
    while (i < n && isDigit(ch(s, i))) { got = true; ip = ip * 10 + digitVal(ch(s, i)); i = i + 1; }

    let fp = 0;
    let div = 1;
    if (i < n && eqs(ch(s, i), ".")) {
        i = i + 1;
        while (i < n && isDigit(ch(s, i))) {
            got = true;
            fp = fp * 10 + digitVal(ch(s, i));
            div = div * 10;
            i = i + 1;
        }
    }

    while (i < n && isWs(ch(s, i))) i = i + 1;
    if (!got) return 0 / 0;
    if (i < n) return 0 / 0;

    return sign * (ip + (fp / div));
}

function toNumber(v) {
    if (v == null) return 0;
    if (v == true) return 1;
    if (v == false) return 0;

    // robust: stringify -> parse
    return parseNumStr("" + v);
}

function jsPlus(a, b) {
    if (isString(a) || isString(b)) return ("" + a) + ("" + b);
    return toNumber(a) + toNumber(b);
}

function isTruthy(v) {
    if (v == null) return false;
    if (v == false) return false;

    // JS-like: NaN ist falsy (NaN ist das einzige, das ungleich sich selbst ist)
    if (v != v) return false;

    if (isString(v)) return !eqs(v, "");

    let n = toNumber(v);
    // wenn nicht numerisch (NaN), dann ist es ein "Object" => truthy
    if (n != n) return true;

    return n != 0;
}

function signal(kind, value) { return { kind: kind, value: value }; }
function isSignal(x) {
    if (x == null) return false;
    return eqs(x.kind, "return") || eqs(x.kind, "break") || eqs(x.kind, "continue");
}

// ---------- Lexer ----------
function lex(src) {
    let i = 0;
    let n = src.Length;
    let toks = [];

    function add(t, v, p) { toks[toks.length] = { t: t, v: v, pos: p }; }

    while (i < n && ok()) {
        let c = ch(src, i);

        // ws
        if (isWs(c)) { i = i + 1; continue; }

        // // comment
        if (eqs(c, "/") && eqs(ch(src, i + 1), "/")) {
            i = i + 2;
            while (i < n && !eqs(ch(src, i), "\n")) i = i + 1;
            continue;
        }

        // /* comment */
        if (eqs(c, "/") && eqs(ch(src, i + 1), "*")) {
            i = i + 2;
            while (i < n) {
                if (eqs(ch(src, i), "*") && eqs(ch(src, i + 1), "/")) { i = i + 2; break; }
                i = i + 1;
            }
            continue;
        }

        let p0 = i;

        // string
        if (eqs(c, "\"")) {
            i = i + 1;
            let s = "";
            while (i < n) {
                let cc = ch(src, i);
                if (eqs(cc, "\"")) { i = i + 1; break; }

                if (eqs(cc, "\\")) {
                    i = i + 1;
                    if (i >= n) break;
                    let e = ch(src, i);

                    if (eqs(e, "n")) s = s + "\n";
                    else if (eqs(e, "t")) s = s + "\t";
                    else if (eqs(e, "r")) s = s + "\r";
                    else if (eqs(e, "\"")) s = s + "\"";
                    else if (eqs(e, "\\")) s = s + "\\";
                    else s = s + e;

                    i = i + 1;
                    continue;
                }

                s = s + cc;
                i = i + 1;
            }
            add("STRING", s, p0);
            continue;
        }

        // number
        if (isDigit(c) || (eqs(c, ".") && isDigit(ch(src, i + 1)))) {
            let s2 = "";
            if (eqs(c, ".")) { s2 = "."; i = i + 1; }
            while (i < n && isDigit(ch(src, i))) { s2 = s2 + ch(src, i); i = i + 1; }
            if (i < n && eqs(ch(src, i), ".") && isDigit(ch(src, i + 1))) {
                s2 = s2 + ".";
                i = i + 1;
                while (i < n && isDigit(ch(src, i))) { s2 = s2 + ch(src, i); i = i + 1; }
            }
            add("NUMBER", s2, p0);
            continue;
        }

        // identifier / keyword
        if (isIdentStart(c)) {
            let s3 = "";
            while (i < n && isIdent(ch(src, i))) { s3 = s3 + ch(src, i); i = i + 1; }

            if (eqs(s3, "let") || eqs(s3, "var") || eqs(s3, "function") || eqs(s3, "return") ||
                eqs(s3, "if") || eqs(s3, "else") || eqs(s3, "while") || eqs(s3, "break") || eqs(s3, "continue") ||
                eqs(s3, "true") || eqs(s3, "false") || eqs(s3, "null")) {
                add(s3, s3, p0);
            } else {
                add("IDENT", s3, p0);
            }
            continue;
        }

        // 2-char ops
        let two = c + ch(src, i + 1);
        if (eqs(two, "==") || eqs(two, "!=") || eqs(two, "<=") || eqs(two, ">=") || eqs(two, "&&") || eqs(two, "||")) {
            add(two, two, p0);
            i = i + 2;
            continue;
        }

        // 1-char tokens
        if (eqs(c, "(") || eqs(c, ")") || eqs(c, "{") || eqs(c, "}") || eqs(c, "[") || eqs(c, "]") ||
            eqs(c, ",") || eqs(c, ";") || eqs(c, ".") || eqs(c, ":") ||
            eqs(c, "+") || eqs(c, "-") || eqs(c, "*") || eqs(c, "/") || eqs(c, "%") ||
            eqs(c, "=") || eqs(c, "<") || eqs(c, ">") || eqs(c, "!")) {
            add(c, c, p0);
            i = i + 1;
            continue;
        }

        fail("lexer unexpected char '" + c + "' at " + p0);
        break;
    }

    add("EOF", "", n);
    return toks;
}

// ---------- Parser ----------
function parse(src) {
    let toks = lex(src);
    if (!ok()) return null;

    let p = 0;

    function cur() { return toks[p]; }
    function at(t) { return eqs(cur().t, t); }
    function match(t) { if (at(t)) { p = p + 1; return true; } return false; }
    function eat(t, what) {
        if (!at(t)) { fail("parse expected " + what + " but got " + cur().t + " at " + cur().pos); return { t: "EOF", v: "", pos: cur().pos }; }
        let tk = cur(); p = p + 1; return tk;
    }

    function program() {
        let ss = [];
        while (!at("EOF") && ok()) ss[ss.length] = stmt();
        return { type: "Program", body: ss };
    }

    function stmt() {
        if (!ok()) return null;

        if (match("{")) return blockAfterLBrace();
        if (at("let") || at("var")) return varDecl(true);
        if (match("function")) return funcDecl();
        if (match("return")) return returnStmt();
        if (match("if")) return ifStmt();
        if (match("while")) return whileStmt();
        if (match("break")) { match(";"); return { type: "Break" }; }
        if (match("continue")) { match(";"); return { type: "Continue" }; }

        let e = expr();
        match(";");
        return { type: "ExprStmt", expr: e };
    }

    function blockAfterLBrace() {
        let ss = [];
        while (!at("}") && !at("EOF") && ok()) ss[ss.length] = stmt();
        eat("}", "'}'");
        return { type: "Block", body: ss };
    }

    function varDecl(withSemi) {
        let kw = cur().t; p = p + 1;
        let name = eat("IDENT", "identifier").v;
        let init = null;
        if (match("=")) init = expr();
        if (withSemi) match(";");
        return { type: "VarDecl", kind: kw, name: name, init: init };
    }

    function funcDecl() {
        let name = eat("IDENT", "function name").v;
        eat("(", "'('");
        let ps = [];
        if (!at(")")) {
            ps[ps.length] = eat("IDENT", "param").v;
            while (match(",")) ps[ps.length] = eat("IDENT", "param").v;
        }
        eat(")", "')'");
        let body = stmt();
        if (body != null && !eqs(body.type, "Block")) fail("function body must be a block");
        return { type: "FuncDecl", name: name, params: ps, body: body };
    }

    function returnStmt() {
        let v = null;
        if (!at(";") && !at("}") && !at("EOF")) v = expr();
        match(";");
        return { type: "Return", value: v };
    }

    function ifStmt() {
        eat("(", "'('");
        let c = expr();
        eat(")", "')'");
        let t = stmt();
        let e = null;
        if (match("else")) e = stmt();
        return { type: "If", cond: c, thenS: t, elseS: e };
    }

    function whileStmt() {
        eat("(", "'('");
        let c = expr();
        eat(")", "')'");
        let b = stmt();
        return { type: "While", cond: c, body: b };
    }

    function expr() { return assign(); }

    function assign() {
        let left = lor();
        if (match("=")) {
            let right = assign();
            return { type: "Assign", left: left, right: right };
        }
        return left;
    }

    function lor() {
        let n = land();
        while (match("||")) n = { type: "Binary", op: "||", left: n, right: land() };
        return n;
    }

    function land() {
        let n = eq();
        while (match("&&")) n = { type: "Binary", op: "&&", left: n, right: eq() };
        return n;
    }

    function eq() {
        let n = cmp();
        while (at("==") || at("!=")) {
            let op = cur().t; p = p + 1;
            n = { type: "Binary", op: op, left: n, right: cmp() };
        }
        return n;
    }

    function cmp() {
        let n = term();
        while (at("<") || at("<=") || at(">") || at(">=")) {
            let op = cur().t; p = p + 1;
            n = { type: "Binary", op: op, left: n, right: term() };
        }
        return n;
    }

    function term() {
        let n = factor();
        while (at("+") || at("-")) {
            let op = cur().t; p = p + 1;
            n = { type: "Binary", op: op, left: n, right: factor() };
        }
        return n;
    }

    function factor() {
        let n = unary();
        while (at("*") || at("/") || at("%")) {
            let op = cur().t; p = p + 1;
            n = { type: "Binary", op: op, left: n, right: unary() };
        }
        return n;
    }

    function unary() {
        if (at("!") || at("-") || at("+")) {
            let op = cur().t; p = p + 1;
            return { type: "Unary", op: op, right: unary() };
        }
        return postfix();
    }

    function postfix() {
        let n = primary();

        while (ok()) {
            if (match(".")) {
                let prop = eat("IDENT", "property").v;
                n = { type: "Member", obj: n, prop: prop };
                continue;
            }
            if (match("[")) {
                let idx = expr();
                eat("]", "']'");
                n = { type: "Index", obj: n, index: idx };
                continue;
            }
            if (match("(")) {
                let args = [];
                if (!at(")")) {
                    args[args.length] = expr();
                    while (match(",")) args[args.length] = expr();
                }
                eat(")", "')'");
                n = { type: "Call", callee: n, args: args };
                continue;
            }
            break;
        }

        return n;
    }

    function primary() {
        if (match("(")) { let e = expr(); eat(")", "')'"); return e; }

        if (at("NUMBER")) {
            let tk = cur(); p = p + 1;
            return { type: "Literal", value: System.Double.Parse(tk.v, System.Globalization.CultureInfo.InvariantCulture) };
        }
        if (at("STRING")) { let tk2 = cur(); p = p + 1; return { type: "Literal", value: tk2.v }; }

        if (match("true")) return { type: "Literal", value: true };
        if (match("false")) return { type: "Literal", value: false };
        if (match("null")) return { type: "Literal", value: null };

        if (at("IDENT")) { let tk3 = cur(); p = p + 1; return { type: "Var", name: tk3.v }; }

        fail("unexpected token in primary: " + cur().t + " at " + cur().pos);
        return null;
    }

    return program();
}

// ---------- runtime env (Hashtable) ----------
function makeEnv(parent) {
    return { parent: parent, vars: new System.Collections.Hashtable() };
}

function envGet(env, name) {
    if (env.vars.Contains(name)) return env.vars[name];
    if (env.parent != null) return envGet(env.parent, name);
    fail("ReferenceError: " + name + " is not defined");
    return null;
}

function envDeclare(env, name, val) { env.vars[name] = val; }

function envSet(env, name, val) {
    if (env.vars.Contains(name)) { env.vars[name] = val; return; }
    if (env.parent != null) { envSet(env.parent, name, val); return; }
    env.vars[name] = val;
}

// ---------- Interpreter ----------
function exec(node, env) {
    if (!ok()) return null;
    if (node == null) return null;

    if (eqs(node.type, "Program")) {
        let last = null;
        for (let i = 0; i < node.body.length && ok(); i = i + 1) {
            let r = exec(node.body[i], env);
            if (isSignal(r)) return r;
            last = r;
        }
        return last;
    }

    if (eqs(node.type, "Block")) {
        let benv = makeEnv(env);
        let last = null;
        for (let i = 0; i < node.body.length && ok(); i = i + 1) {
            let r = exec(node.body[i], benv);
            if (isSignal(r)) return r;
            last = r;
        }
        return last;
    }

    if (eqs(node.type, "VarDecl")) {
        let v = null;
        if (node.init != null) v = evalExpr(node.init, env);
        envDeclare(env, node.name, v);
        return v;
    }

    if (eqs(node.type, "FuncDecl")) {
        let fn = { kind: "fn", params: node.params, body: node.body, closure: env };
        envDeclare(env, node.name, fn);
        return fn;
    }

    if (eqs(node.type, "Return")) {
        let v = null;
        if (node.value != null) v = evalExpr(node.value, env);
        return signal("return", v);
    }

    if (eqs(node.type, "Break")) return signal("break", null);
    if (eqs(node.type, "Continue")) return signal("continue", null);

    if (eqs(node.type, "If")) {
        if (isTruthy(evalExpr(node.cond, env))) return exec(node.thenS, env);
        if (node.elseS != null) return exec(node.elseS, env);
        return null;
    }

    if (eqs(node.type, "While")) {
        while (ok() && isTruthy(evalExpr(node.cond, env))) {
            let r = exec(node.body, env);
            if (isSignal(r)) {
                if (eqs(r.kind, "continue")) continue;
                if (eqs(r.kind, "break")) break;
                return r; // return bubble
            }
        }
        return null;
    }

    if (eqs(node.type, "ExprStmt")) return evalExpr(node.expr, env);

    fail("unknown stmt node: " + node.type);
    return null;
}

function evalExpr(n, env) {
    if (!ok()) return null;
    if (n == null) return null;

    if (eqs(n.type, "Literal")) return n.value;

    if (eqs(n.type, "Var")) return envGet(env, n.name);

    if (eqs(n.type, "Unary")) {
        let r = evalExpr(n.right, env);
        if (eqs(n.op, "!")) return !isTruthy(r);
        if (eqs(n.op, "-")) return -toNumber(r);
        if (eqs(n.op, "+")) return toNumber(r);
        fail("unknown unary op " + n.op);
        return null;
    }

    if (eqs(n.type, "Binary")) {
        if (eqs(n.op, "&&")) {
            let l = evalExpr(n.left, env);
            if (!isTruthy(l)) return l;
            return evalExpr(n.right, env);
        }
        if (eqs(n.op, "||")) {
            let l2 = evalExpr(n.left, env);
            if (isTruthy(l2)) return l2;
            return evalExpr(n.right, env);
        }

        let a = evalExpr(n.left, env);
        let b = evalExpr(n.right, env);

        if (eqs(n.op, "+")) return jsPlus(a, b);
        if (eqs(n.op, "-")) return toNumber(a) - toNumber(b);
        if (eqs(n.op, "*")) return toNumber(a) * toNumber(b);
        if (eqs(n.op, "/")) return toNumber(a) / toNumber(b);
        if (eqs(n.op, "%")) return toNumber(a) % toNumber(b);

        if (eqs(n.op, "<")) return toNumber(a) < toNumber(b);
        if (eqs(n.op, "<=")) return toNumber(a) <= toNumber(b);
        if (eqs(n.op, ">")) return toNumber(a) > toNumber(b);
        if (eqs(n.op, ">=")) return toNumber(a) >= toNumber(b);

        // "==" / "!=": für TinyJS reicht CLR-Equality (nach deinem StrictEq-fix ist string ok)
        if (eqs(n.op, "==")) return a == b;
        if (eqs(n.op, "!=")) return a != b;

        fail("unknown binary op " + n.op);
        return null;
    }

    if (eqs(n.type, "Member")) {
        let o = evalExpr(n.obj, env);
        if (o == null) { fail("TypeError: member access on null"); return null; }
        return o[n.prop];
    }

    if (eqs(n.type, "Index")) {
        let o2 = evalExpr(n.obj, env);
        let idx = evalExpr(n.index, env);
        if (o2 == null) { fail("TypeError: index access on null"); return null; }
        return o2[idx];
    }

    if (eqs(n.type, "Assign")) {
        let v = evalExpr(n.right, env);

        if (eqs(n.left.type, "Var")) {
            envSet(env, n.left.name, v);
            return v;
        }

        if (eqs(n.left.type, "Member")) {
            let o = evalExpr(n.left.obj, env);
            if (o == null) { fail("TypeError: member set on null"); return null; }
            o[n.left.prop] = v;
            return v;
        }

        if (eqs(n.left.type, "Index")) {
            let o3 = evalExpr(n.left.obj, env);
            let idx3 = evalExpr(n.left.index, env);
            if (o3 == null) { fail("TypeError: index set on null"); return null; }
            o3[idx3] = v;
            return v;
        }

        fail("Invalid assignment target");
        return null;
    }

    if (eqs(n.type, "Call")) {
        let fnv = evalExpr(n.callee, env);

        let args = [];
        for (let i = 0; i < n.args.length && ok(); i = i + 1) args[args.length] = evalExpr(n.args[i], env);

        // native function object: { kind:"native", call: function(args){...} }
        if (fnv != null && eqs(fnv.kind, "native")) return fnv.call(args);

        // script function object: { kind:"fn", params, body, closure }
        if (fnv != null && eqs(fnv.kind, "fn")) {
            let fenv = makeEnv(fnv.closure);

            for (let i = 0; i < fnv.params.length; i = i + 1) {
                let name = fnv.params[i];
                let val = null;
                if (i < args.length) val = args[i];
                envDeclare(fenv, name, val);
            }

            let r = exec(fnv.body, fenv);
            if (isSignal(r) && eqs(r.kind, "return")) return r.value;
            if (isSignal(r)) { fail("Unexpected control signal out of function: " + r.kind); return null; }
            return null;
        }

        fail("TypeError: call of non-function");
        return null;
    }

    fail("unknown expr node: " + n.type);
    return null;
}

// ---------- public API ----------
function runTinyJS(code) {
    TINY_OK = true;
    TINY_ERR = "";

    let ast = parse(code);
    if (!ok()) { hostPrint("TinyJS: " + TINY_ERR); return null; }

    let g = makeEnv(null);

    // builtin print(...) forwarded to host print
    envDeclare(g, "print", {
        kind: "native",
        call: function(args) {
            if (args.length == 0) { hostPrint(); return null; }
            let s = "";
            for (let i = 0; i < args.length; i = i + 1) {
                if (i != 0) s = s + " ";
                s = s + ("" + args[i]);
            }
            hostPrint(s);
            return null;
        }
    });

    let r = exec(ast, g);

    if (!ok()) { hostPrint("TinyJS: " + TINY_ERR); return null; }

    if (isSignal(r)) {
        if (eqs(r.kind, "return")) return r.value;
        hostPrint("TinyJS: Top-level control signal: " + r.kind);
        return null;
    }

    return r;
}

// ---- DEMO ----
let demo =
    "let x = 5;\n" +
    "print(\"DBG x=\" + x);\n" +
    "print(\"DBG x>0=\" + (x > 0));\n" +
    "print(\"Countdown\");\n" +
    "while (x > 0) {\n" +
    "  print(x);\n" +
    "  x = x - 1;\n" +
    "}\n" +
    "print(\"done\");\n";

runTinyJS(demo);
```