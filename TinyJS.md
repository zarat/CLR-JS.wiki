Ein Interpreter im Interpreter
```Javascript
// TinyJS-in-MiniJS (FULL)
// - Arrays: [ ... ]
// - Objects: { a: 1, "b": 2, c: function(){} }
// - Function expressions: function(...) { ... }
// - class/new/this + methods + fields
// - forward declared (hoisting) function + class declarations
// - for(...) and foreach(... in ...)
// - IMPORTANT: foreach FIX: kein Items/Props/Order Zugriff mehr (verhindert Host-C# Crash)
import System.Collections as Coll;
import System.Text.Json as Json;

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

// String equals by value
function eqs(a, b) {
    if (a == null) return b == null;
    return a.Equals(b);
}

// robust string test (WICHTIG: MiniJS '==' bei Strings by-ref!)
function isString(v) {
    if (v == null) return false;
    return eqs(("" + v), v);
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

// number parser: [ws][+/-]?digits[.digits][ws]  -> NaN (0/0) wenn ungültig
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
    return parseNumStr("" + v);
}

function jsPlus(a, b) {
    if (isString(a) || isString(b)) return ("" + a) + ("" + b);
    return toNumber(a) + toNumber(b);
}

function isTruthy(v) {
    if (v == null) return false;
    if (v == false) return false;

    // NaN falsy
    if (v != v) return false;

    if (isString(v)) return !eqs(v, "");

    let n = toNumber(v);
    if (n != n) return true; // object => truthy
    return n != 0;
}

// === / !==
function strictType(v) {
    if (v == null) return "null";
    if (v == true || v == false) return "bool";
    if (isString(v)) return "string";
    let n = parseNumStr("" + v);
    if (n == n) return "number";
    return "object";
}
function strictEq(a, b) {
    let ta = strictType(a);
    let tb = strictType(b);
    if (!eqs(ta, tb)) return false;

    if (eqs(ta, "null")) return true;
    if (eqs(ta, "bool")) return a == b;
    if (eqs(ta, "string")) return eqs(a, b);
    if (eqs(ta, "number")) return toNumber(a) == toNumber(b);
    return a == b; // object => ref
}

// == / != (loose-ish)
function looseEq(a, b) {
    if (a == null && b == null) return true;

    let ta = strictType(a);
    let tb = strictType(b);

    if (eqs(ta, tb)) {
        if (eqs(ta, "string")) return eqs(a, b);
        if (eqs(ta, "number")) return toNumber(a) == toNumber(b);
        return a == b;
    }

    if ((eqs(ta, "number") && eqs(tb, "string")) || (eqs(ta, "string") && eqs(tb, "number")))
        return toNumber(a) == toNumber(b);

    if (eqs(ta, "bool")) return looseEq(toNumber(a), b);
    if (eqs(tb, "bool")) return looseEq(a, toNumber(b));

    return false;
}

function signal(kind, value) { return { kind: kind, value: value }; }
function isSignal(x) {
    if (x == null) return false;
    return eqs(x.kind, "return") || eqs(x.kind, "break") || eqs(x.kind, "continue");
}

// ---------- Internal tracking (IMPORTANT FIX) ----------
// arrays markieren => wir machen NIE string-index auf arrays (sonst Host-C# ToNumber crash)
let TINY_ARRAYS = new System.Collections.Hashtable();

// object keys extern speichern (Insert-Order) => foreach(k,v in obj)
let TINY_KEYS = new System.Collections.Hashtable();

function markArray(a) { if (a != null && !TINY_ARRAYS.ContainsKey(a)) TINY_ARRAYS[a] = true; }
function isMarkedArray(a) { return a != null && TINY_ARRAYS.ContainsKey(a); }

function keysInit(o) {
    if (o == null) return;
    if (!TINY_KEYS.ContainsKey(o)) TINY_KEYS[o] = [];
}
function keysGet(o) {
    if (o == null) return null;
    if (!TINY_KEYS.ContainsKey(o)) return null;
    return TINY_KEYS[o];
}
function keysHas(ks, k) {
    if (ks == null) return false;
    for (let i = 0; i < ks.length; i = i + 1) {
        if (eqs(ks[i], k)) return true;
    }
    return false;
}
function keysAdd(o, k) {
    let ks = keysGet(o);
    if (ks == null) return;
    if (!keysHas(ks, k)) ks[ks.length] = k;
}

// ---------- Lexer ----------
function lex(src) {
    let i = 0;
    let n = src.Length;
    let toks = [];

    function add(t, v, p) { toks[toks.length] = { t: t, v: v, pos: p }; }

    while (i < n && ok()) {
        let c = ch(src, i);

        if (isWs(c)) { i = i + 1; continue; }

        if (eqs(c, "/") && eqs(ch(src, i + 1), "/")) {
            i = i + 2;
            while (i < n && !eqs(ch(src, i), "\n")) i = i + 1;
            continue;
        }

        if (eqs(c, "/") && eqs(ch(src, i + 1), "*")) {
            i = i + 2;
            while (i < n) {
                if (eqs(ch(src, i), "*") && eqs(ch(src, i + 1), "/")) { i = i + 2; break; }
                i = i + 1;
            }
            continue;
        }

        let p0 = i;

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

        if (isIdentStart(c)) {
            let s3 = "";
            while (i < n && isIdent(ch(src, i))) { s3 = s3 + ch(src, i); i = i + 1; }

            if (eqs(s3, "let") || eqs(s3, "var") || eqs(s3, "function") || eqs(s3, "return") ||
                eqs(s3, "if") || eqs(s3, "else") || eqs(s3, "while") ||
                eqs(s3, "for") || eqs(s3, "foreach") || eqs(s3, "in") ||
                eqs(s3, "break") || eqs(s3, "continue") ||
                eqs(s3, "true") || eqs(s3, "false") || eqs(s3, "null") ||
                eqs(s3, "class") || eqs(s3, "new") || eqs(s3, "this")) {
                add(s3, s3, p0);
            } else {
                add("IDENT", s3, p0);
            }
            continue;
        }

        let three = c + ch(src, i + 1) + ch(src, i + 2);
        if (eqs(three, "===") || eqs(three, "!==")) {
            add(three, three, p0);
            i = i + 3;
            continue;
        }

        let two = c + ch(src, i + 1);
        if (eqs(two, "==") || eqs(two, "!=") || eqs(two, "<=") || eqs(two, ">=") || eqs(two, "&&") || eqs(two, "||")) {
            add(two, two, p0);
            i = i + 2;
            continue;
        }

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
        if (match("class")) return classDecl();
        if (match("return")) return returnStmt();
        if (match("if")) return ifStmt();
        if (match("while")) return whileStmt();
        if (match("for")) return forStmt();
        if (match("foreach")) return foreachStmt();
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
        let fe = funcExprAfterName(name);
        return { type: "FuncDecl", name: name, params: fe.params, body: fe.body };
    }

    function funcExprAfterName(nameOpt) {
        eat("(", "'('");
        let ps = [];
        if (!at(")")) {
            ps[ps.length] = eat("IDENT", "param").v;
            while (match(",")) ps[ps.length] = eat("IDENT", "param").v;
        }
        eat(")", "')'");
        let body = stmt();
        if (body != null && !eqs(body.type, "Block")) fail("function body must be a block");
        return { type: "FuncExpr", name: nameOpt, params: ps, body: body };
    }

    function classDecl() {
        let name = eat("IDENT", "class name").v;
        eat("{", "'{' after class name");

        let fields = [];
        let methods = [];

        while (!at("}") && !at("EOF") && ok()) {
            if (at("var") || at("let")) {
                p = p + 1; // var|let
                let fname = eat("IDENT", "field name").v;
                let init = null;
                if (match("=")) init = expr();
                match(";"); // optional
                fields[fields.length] = { name: fname, init: init };
                continue;
            }

            let mname = eat("IDENT", "method name").v;
            eat("(", "'('");
            let ps = [];
            if (!at(")")) {
                ps[ps.length] = eat("IDENT", "param").v;
                while (match(",")) ps[ps.length] = eat("IDENT", "param").v;
            }
            eat(")", "')'");
            let body = stmt();
            if (body != null && !eqs(body.type, "Block")) fail("method body must be a block");
            methods[methods.length] = { name: mname, params: ps, body: body };
        }

        eat("}", "'}' after class body");
        match(";");
        return { type: "ClassDecl", name: name, fields: fields, methods: methods };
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

    function forStmt() {
        eat("(", "'(' after for");

        let init = null;
        if (match(";")) init = null;
        else {
            if (at("let") || at("var")) init = varDecl(false);
            else init = expr();
            eat(";", "';'");
        }

        let cond = null;
        if (match(";")) cond = null;
        else { cond = expr(); eat(";", "';'"); }

        let post = null;
        if (match(")")) post = null;
        else { post = expr(); eat(")", "')'"); }

        let body = stmt();
        return { type: "For", init: init, cond: cond, post: post, body: body };
    }

    function foreachStmt() {
        eat("(", "'(' after foreach");

        let v1 = eat("IDENT", "foreach variable").v;
        let v2 = null;
        if (match(",")) v2 = eat("IDENT", "second foreach variable").v;

        eat("in", "'in' in foreach");
        let it = expr();

        eat(")", "')' after foreach(...)");
        let body = stmt();

        return { type: "Foreach", v1: v1, v2: v2, iterable: it, body: body };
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
        while (at("==") || at("!=") || at("===") || at("!==")) {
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
        if (match("new")) return newExpr();

        if (at("!") || at("-") || at("+")) {
            let op = cur().t; p = p + 1;
            return { type: "Unary", op: op, right: unary() };
        }
        return postfix();
    }

    function newExpr() {
        let parts = [];
        if (!at("IDENT")) { fail("expected constructor name after 'new'"); return null; }

        parts[parts.length] = eat("IDENT", "constructor name").v;
        while (match(".")) parts[parts.length] = eat("IDENT", "name part").v;

        let args = [];
        if (match("(")) {
            if (!at(")")) {
                args[args.length] = expr();
                while (match(",")) args[args.length] = expr();
            }
            eat(")", "')'");
        }
        return { type: "New", parts: parts, args: args };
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

        // ARRAY literal
        if (match("[")) {
            let elems = [];
            if (!at("]")) {
                elems[elems.length] = expr();
                while (match(",")) {
                    if (at("]")) break; // trailing comma
                    elems[elems.length] = expr();
                }
            }
            eat("]", "']'");
            return { type: "ArrayLit", elems: elems };
        }

        // OBJECT literal
        if (match("{")) {
            let pairs = [];
            if (!at("}")) {
                while (ok()) {
                    let key = null;

                    if (at("IDENT")) { key = eat("IDENT", "object key").v; }
                    else if (at("STRING")) { key = eat("STRING", "object key string").v; }
                    else { fail("expected object key (IDENT or STRING) at " + cur().pos); break; }

                    eat(":", "':'");
                    let val = expr();
                    pairs[pairs.length] = { k: key, v: val };

                    if (!match(",")) break;
                    if (at("}")) break; // trailing comma
                }
            }
            eat("}", "'}'");
            return { type: "ObjectLit", pairs: pairs };
        }

        // function expression: function [name]? (...) { ... }
        if (match("function")) {
            let nm = "";
            if (at("IDENT")) nm = eat("IDENT", "function name").v;
            return funcExprAfterName(nm);
        }

        if (at("NUMBER")) {
            let tk = cur(); p = p + 1;
            return { type: "Literal", value: System.Double.Parse(tk.v, System.Globalization.CultureInfo.InvariantCulture) };
        }
        if (at("STRING")) { let tk2 = cur(); p = p + 1; return { type: "Literal", value: tk2.v }; }

        if (match("true")) return { type: "Literal", value: true };
        if (match("false")) return { type: "Literal", value: false };
        if (match("null")) return { type: "Literal", value: null };

        if (match("this")) return { type: "Var", name: "this" };

        if (at("IDENT")) { let tk3 = cur(); p = p + 1; return { type: "Var", name: tk3.v }; }

        fail("unexpected token in primary: " + cur().t + " at " + cur().pos);
        return null;
    }

    return program();
}

// ---------- runtime env ----------
function makeEnv(parent) {
    return { parent: parent, vars: new System.Collections.Hashtable() };
}
function envHasHere(env, name) { return env.vars.Contains(name); }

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

// ---------- class helpers ----------
function bindThis(fn, thisVal) {
    return { kind: "fn", name: fn.name, params: fn.params, body: fn.body, closure: fn.closure, boundThis: thisVal };
}
function getClassOf(o) {
    if (o == null) return null;
    let c = o["__class"];
    if (c != null && c.kind != null && eqs(c.kind, "class")) return c;
    return null;
}

function memberGet(o, prop) {
    if (o == null) { fail("TypeError: member access on null"); return null; }

    // arrays: nur length erlauben (sonst string-index kann host crashen)
    if (isMarkedArray(o)) {
        if (eqs(prop, "length")) return o.length;
        return null;
    }

    // length special-case
    if (eqs(prop, "length")) {
        return o.length;
    }

    // normale property
    let v = o[prop];
    if (v != null) return v;

    // if it's a class object: expose methods
    if (o.kind != null && eqs(o.kind, "class")) {
        if (o.methods != null && o.methods.Contains(prop)) return o.methods[prop];
    }

    // if it's an instance: fallback to class methods (bound)
    let cls = getClassOf(o);
    if (cls != null) {
        if (cls.methods != null && cls.methods.Contains(prop)) {
            let mf = cls.methods[prop];
            if (mf != null && mf.kind != null && eqs(mf.kind, "fn")) return bindThis(mf, o);
            return mf;
        }
    }

    return null;
}

function indexGet(o, idx) {
    if (o == null) { fail("TypeError: index access on null"); return null; }

    if (isMarkedArray(o)) {
        // array: idx muss number oder numeric-string sein
        if (isString(idx)) {
            if (eqs(idx, "length")) return o.length;
            let num = parseNumStr(idx);
            if (num == num) return o[num];
            // non-numeric string index auf array => NICHT (sonst host crash)
            return null;
        }
        return o[idx];
    }

    if (isString(idx)) {
        if (eqs(idx, "length")) return o.length;

        let num2 = parseNumStr(idx);
        if (num2 == num2) return o[num2];

        return memberGet(o, idx);
    }

    return o[idx];
}

function buildClass(node, env) {
    let m = new System.Collections.Hashtable();
    for (let i = 0; i < node.methods.length && ok(); i = i + 1) {
        let md = node.methods[i];
        let fn = { kind: "fn", name: md.name, params: md.params, body: md.body, closure: env };
        m[md.name] = fn;
    }
    return { kind: "class", name: node.name, methods: m, fields: node.fields, closure: env };
}

// ---------- hoisting (forward declarations) ----------
function hoistDecls(body, env) {
    for (let i = 0; i < body.length && ok(); i = i + 1) {
        let st = body[i];
        if (st == null) continue;

        if (eqs(st.type, "FuncDecl")) {
            if (!envHasHere(env, st.name)) {
                let fn = { kind: "fn", name: st.name, params: st.params, body: st.body, closure: env };
                envDeclare(env, st.name, fn);
            }
            continue;
        }

        if (eqs(st.type, "ClassDecl")) {
            if (!envHasHere(env, st.name)) {
                let cls = buildClass(st, env);
                envDeclare(env, st.name, cls);
            }
            continue;
        }
    }
}

// ---------- function call ----------
function callAny(fnv, args, thisVal) {
    if (fnv == null) { fail("TypeError: call of null"); return null; }

    if (fnv.kind != null && eqs(fnv.kind, "native")) return fnv.call(args, thisVal);

    if (fnv.kind != null && eqs(fnv.kind, "fn")) {
        let realThis = thisVal;
        if (fnv.boundThis != null) realThis = fnv.boundThis;

        let fenv = makeEnv(fnv.closure);
        envDeclare(fenv, "this", realThis);

        // named function expr recursion support
        if (fnv.name != null && !eqs(fnv.name, "")) envDeclare(fenv, fnv.name, fnv);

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

// ---------- Interpreter ----------
function exec(node, env) {
    if (!ok()) return null;
    if (node == null) return null;

    if (eqs(node.type, "Program")) {
        hoistDecls(node.body, env);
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
        hoistDecls(node.body, benv);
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
        if (envHasHere(env, node.name)) return envGet(env, node.name);
        let fn = { kind: "fn", name: node.name, params: node.params, body: node.body, closure: env };
        envDeclare(env, node.name, fn);
        return fn;
    }

    if (eqs(node.type, "ClassDecl")) {
        if (envHasHere(env, node.name)) return envGet(env, node.name);
        let cls = buildClass(node, env);
        envDeclare(env, node.name, cls);
        return cls;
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
                return r;
            }
        }
        return null;
    }

    if (eqs(node.type, "For")) {
        let loopEnv = makeEnv(env);

        if (node.init != null) {
            if (eqs(node.init.type, "VarDecl")) exec(node.init, loopEnv);
            else evalExpr(node.init, loopEnv);
        }

        while (ok()) {
            if (node.cond != null) {
                if (!isTruthy(evalExpr(node.cond, loopEnv))) break;
            }

            let r = exec(node.body, loopEnv);
            if (isSignal(r)) {
                if (eqs(r.kind, "continue")) {
                    if (node.post != null) evalExpr(node.post, loopEnv);
                    continue;
                }
                if (eqs(r.kind, "break")) break;
                return r;
            }

            if (node.post != null) evalExpr(node.post, loopEnv);
        }

        return null;
    }

    if (eqs(node.type, "Foreach")) {
        let it = evalExpr(node.iterable, env);
        if (it == null) { fail("TypeError: foreach on null"); return null; }

        let loopEnv2 = makeEnv(env);
        envDeclare(loopEnv2, node.v1, null);
        if (node.v2 != null) envDeclare(loopEnv2, node.v2, null);

        // OBJECT/INSTANCE: keys extern getrackt
        let ks = keysGet(it);
        if (ks != null) {
            let j = 0;
            while (ok() && j < ks.length) {
                let k = ks[j];
                let v = it[k];

                if (node.v2 != null) {
                    envSet(loopEnv2, node.v1, k);
                    envSet(loopEnv2, node.v2, v);
                } else {
                    envSet(loopEnv2, node.v1, v);
                }

                let r = exec(node.body, loopEnv2);
                if (isSignal(r)) {
                    if (eqs(r.kind, "continue")) { j = j + 1; continue; }
                    if (eqs(r.kind, "break")) break;
                    return r;
                }

                j = j + 1;
            }
            return null;
        }

        // ARRAY: nur wenn von uns markiert (sonst lieber TypeError als Host crash)
        if (isMarkedArray(it)) {
            let ln = toNumber(it.length);
            let i = 0;
            while (ok() && i < ln) {
                let val = it[i];

                if (node.v2 != null) {
                    envSet(loopEnv2, node.v1, 0.0 + i);
                    envSet(loopEnv2, node.v2, val);
                } else {
                    envSet(loopEnv2, node.v1, val);
                }

                let r2 = exec(node.body, loopEnv2);
                if (isSignal(r2)) {
                    if (eqs(r2.kind, "continue")) { i = i + 1; continue; }
                    if (eqs(r2.kind, "break")) break;
                    return r2;
                }

                i = i + 1;
            }
            return null;
        }

        fail("TypeError: foreach on non-iterable");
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

    if (eqs(n.type, "FuncExpr")) {
        let fn = { kind: "fn", name: n.name, params: n.params, body: n.body, closure: env };
        return fn;
    }

    if (eqs(n.type, "ArrayLit")) {
        let a = [];
        markArray(a);
        for (let i = 0; i < n.elems.length && ok(); i = i + 1) {
            a[i] = evalExpr(n.elems[i], env);
        }
        return a;
    }

    if (eqs(n.type, "ObjectLit")) {
        let o = {};
        keysInit(o);

        for (let i = 0; i < n.pairs.length && ok(); i = i + 1) {
            let k = n.pairs[i].k;
            let v = evalExpr(n.pairs[i].v, env);
            keysAdd(o, k);
            o[k] = v;
        }
        return o;
    }

    if (eqs(n.type, "Unary")) {
        let r = evalExpr(n.right, env);
        if (eqs(n.op, "!")) return !isTruthy(r);
        if (eqs(n.op, "-")) return -toNumber(r);
        if (eqs(n.op, "+")) return toNumber(r);
        fail("unknown unary op " + n.op);
        return null;
    }

    if (eqs(n.type, "New")) {
        let target = envGet(env, n.parts[0]);
        for (let i = 1; i < n.parts.length && ok(); i = i + 1) {
            if (target == null) break;
            target = memberGet(target, n.parts[i]);
        }

        if (target == null || target.kind == null || !eqs(target.kind, "class")) {
            fail("TypeError: 'new' target is not a class: " + n.parts[0]);
            return null;
        }

        let args = [];
        for (let i2 = 0; i2 < n.args.length && ok(); i2 = i2 + 1) args[args.length] = evalExpr(n.args[i2], env);

        let inst = {};
        inst["__class"] = target;
        keysInit(inst); // instance keys tracken

        if (target.fields != null) {
            for (let i3 = 0; i3 < target.fields.length; i3 = i3 + 1) {
                let fd = target.fields[i3];
                inst[fd.name] = null;
                keysAdd(inst, fd.name);
            }

            for (let i4 = 0; i4 < target.fields.length && ok(); i4 = i4 + 1) {
                let fd2 = target.fields[i4];
                if (fd2.init != null) {
                    let initEnv = makeEnv(target.closure);
                    envDeclare(initEnv, "this", inst);
                    let fv = evalExpr(fd2.init, initEnv);
                    inst[fd2.name] = fv;
                }
            }
        }

        let ctor = null;
        if (target.methods != null && target.methods.Contains("constructor")) ctor = target.methods["constructor"];
        if (ctor != null) {
            let rv = callAny(ctor, args, inst);
            if (rv != null && eqs(strictType(rv), "object")) return rv;
        }

        return inst;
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

        if (eqs(n.op, "==")) return looseEq(a, b);
        if (eqs(n.op, "!=")) return !looseEq(a, b);

        if (eqs(n.op, "===")) return strictEq(a, b);
        if (eqs(n.op, "!==")) return !strictEq(a, b);

        fail("unknown binary op " + n.op);
        return null;
    }

    if (eqs(n.type, "Member")) {
        let o = evalExpr(n.obj, env);
        return memberGet(o, n.prop);
    }

    if (eqs(n.type, "Index")) {
        let o2 = evalExpr(n.obj, env);
        let idx = evalExpr(n.index, env);
        return indexGet(o2, idx);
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

            if (isMarkedArray(o)) { fail("TypeError: cannot set string member on array"); return null; }

            o[n.left.prop] = v;
            // key tracking nur für tracked objects/instances
            keysAdd(o, n.left.prop);
            return v;
        }

        if (eqs(n.left.type, "Index")) {
            let o3 = evalExpr(n.left.obj, env);
            let idx3 = evalExpr(n.left.index, env);
            if (o3 == null) { fail("TypeError: index set on null"); return null; }

            if (isMarkedArray(o3)) {
                if (isString(idx3)) {
                    let num = parseNumStr(idx3);
                    if (!(num == num)) { fail("TypeError: invalid array index"); return null; }
                    o3[num] = v;
                    return v;
                }
                o3[idx3] = v;
                return v;
            }

            o3[idx3] = v;
            if (isString(idx3)) keysAdd(o3, idx3);
            return v;
        }

        fail("Invalid assignment target");
        return null;
    }

    if (eqs(n.type, "Call")) {
        let thisVal = null;
        let fnv = null;

        if (n.callee != null && eqs(n.callee.type, "Member")) {
            let recv = evalExpr(n.callee.obj, env);
            thisVal = recv;
            fnv = memberGet(recv, n.callee.prop);
        } else if (n.callee != null && eqs(n.callee.type, "Index")) {
            let recv2 = evalExpr(n.callee.obj, env);
            let idx2 = evalExpr(n.callee.index, env);
            thisVal = recv2;
            fnv = indexGet(recv2, idx2);
        } else {
            fnv = evalExpr(n.callee, env);
        }

        let args = [];
        for (let i = 0; i < n.args.length && ok(); i = i + 1) args[args.length] = evalExpr(n.args[i], env);

        return callAny(fnv, args, thisVal);
    }

    fail("unknown expr node: " + n.type);
    return null;
}


function isArrayLike(v) {
    if (v == null) return false;
    if (isString(v)) return false;

    // hat v.length und ist numerisch?
    let ln = v.length;
    if (ln == null) return false;
    let n = toNumber(ln);
    return (n == n);
}

function toClrArray(a) {
    let list = new Coll.ArrayList();
    if (a == null) return list;

    let ln = toNumber(a.length);
    let i = 0;
    while (i < ln) {
        list.Add(toClr(a[i]));
        i = i + 1;
    }
    return list;
}

function toClrArray(a) {
    let list = new Coll.ArrayList();
    if (a == null) return list;

    let ln = toNumber(a.length);
    let i = 0;
    while (i < ln) {
        list.Add(toClr(a[i]));
        i = i + 1;
    }
    return list;
}

function toClr(v) {
    if (v == null) return null;
    if (v == true || v == false) return v;

    if (isString(v)) return "" + v;

    // number?
    if (eqs(strictType(v), "number")) return toNumber(v);

    // AST node? (WICHTIG: vor allem anderen!)
    if (v.type != null) return toClrNode(v);

    // descriptor: field/method/pair (kommt in fields/methods/pairs vor)
    if (v.k != null || v.v != null) {
        let hp = new Coll.Hashtable();
        hp["k"] = toClr(v.k);
        hp["v"] = toClr(v.v);
        return hp;
    }

    if (v.name != null || v.params != null || v.body != null || v.init != null) {
        let hd = new Coll.Hashtable();
        if (v.name != null) hd["name"] = "" + v.name;

        if (v.init != null) hd["init"] = toClr(v.init);
        else if (v.name != null) hd["init"] = null; // optional: init explizit zeigen

        if (v.params != null) hd["params"] = toClrArray(v.params);
        if (v.body != null) hd["body"] = toClr(v.body);

        return hd;
    }

    // unbekannt -> als String dumpen (verhindert null/array-fehler)
    return "" + v;
}

function toClrNode(n) {
    let h = new Coll.Hashtable();
    h["type"] = "" + n.type;

    // Statements
    if (eqs(n.type, "Program")) { h["body"] = toClrArray(n.body); return h; }
    if (eqs(n.type, "Block"))   { h["body"] = toClrArray(n.body); return h; }

    if (eqs(n.type, "VarDecl")) {
        h["kind"] = "" + n.kind;
        h["name"] = "" + n.name;
        h["init"] = toClr(n.init);
        return h;
    }

    if (eqs(n.type, "FuncDecl")) {
        h["name"] = "" + n.name;
        h["params"] = toClrArray(n.params);
        h["body"] = toClr(n.body);
        return h;
    }

    if (eqs(n.type, "ClassDecl")) {
        h["name"] = "" + n.name;
        h["fields"] = toClrArray(n.fields);
        h["methods"] = toClrArray(n.methods);
        return h;
    }

    if (eqs(n.type, "Return")) {
        h["value"] = toClr(n.value);
        return h;
    }

    if (eqs(n.type, "If")) {
        h["cond"] = toClr(n.cond);
        h["thenS"] = toClr(n.thenS);
        h["elseS"] = toClr(n.elseS);
        return h;
    }

    if (eqs(n.type, "While")) {
        h["cond"] = toClr(n.cond);
        h["body"] = toClr(n.body);
        return h;
    }

    if (eqs(n.type, "For")) {
        h["init"] = toClr(n.init);
        h["cond"] = toClr(n.cond);
        h["post"] = toClr(n.post);
        h["body"] = toClr(n.body);
        return h;
    }

    if (eqs(n.type, "Foreach")) {
        h["v1"] = "" + n.v1;

        let v2s = null;
        if (n.v2 != null) v2s = "" + n.v2;
        h["v2"] = v2s;

        h["iterable"] = toClr(n.iterable);
        h["body"] = toClr(n.body);
        return h;
    }

    if (eqs(n.type, "ExprStmt")) {
        h["expr"] = toClr(n.expr);
        return h;
    }

    if (eqs(n.type, "Break")) return h;
    if (eqs(n.type, "Continue")) return h;

    // Expressions
    if (eqs(n.type, "Literal")) { h["value"] = toClr(n.value); return h; }
    if (eqs(n.type, "Var"))     { h["name"] = "" + n.name; return h; }

    if (eqs(n.type, "FuncExpr")) {
        h["name"] = "" + n.name;
        h["params"] = toClrArray(n.params);
        h["body"] = toClr(n.body);
        return h;
    }

    if (eqs(n.type, "ArrayLit"))  { h["elems"] = toClrArray(n.elems); return h; }
    if (eqs(n.type, "ObjectLit")) { h["pairs"] = toClrArray(n.pairs); return h; }

    if (eqs(n.type, "Unary")) {
        h["op"] = "" + n.op;
        h["right"] = toClr(n.right);
        return h;
    }

    if (eqs(n.type, "New")) {
        h["parts"] = toClrArray(n.parts);
        h["args"] = toClrArray(n.args);
        return h;
    }

    if (eqs(n.type, "Binary")) {
        h["op"] = "" + n.op;
        h["left"] = toClr(n.left);
        h["right"] = toClr(n.right);
        return h;
    }

    if (eqs(n.type, "Member")) {
        h["obj"] = toClr(n.obj);
        h["prop"] = "" + n.prop;
        return h;
    }

    if (eqs(n.type, "Index")) {
        h["obj"] = toClr(n.obj);
        h["index"] = toClr(n.index);
        return h;
    }

    if (eqs(n.type, "Assign")) {
        h["left"] = toClr(n.left);
        h["right"] = toClr(n.right);
        return h;
    }

    if (eqs(n.type, "Call")) {
        h["callee"] = toClr(n.callee);
        h["args"] = toClrArray(n.args);
        return h;
    }

    // fallback
    return h;
}

// ---------- public API ----------
function runTinyJS(code) {
    TINY_OK = true;
    TINY_ERR = "";

    // reset tracking per run
    TINY_ARRAYS = new System.Collections.Hashtable();
    TINY_KEYS = new System.Collections.Hashtable();

    let ast = parse(code);
    if (!ok()) { hostPrint("TinyJS: " + TINY_ERR); return null; }

    // AST -> CLR (Hashtable/ArrayList) -> JSON
    let clrAst = toClr(ast);

    let opts = new Json.JsonSerializerOptions();
    opts.WriteIndented = true;

    hostPrint(Json.JsonSerializer.Serialize(clrAst, clrAst.GetType(), opts));
	
    let g = makeEnv(null);

    envDeclare(g, "print", {
        kind: "native",
        call: function(args, _thisVal) {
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

// ---- RUN FILE ----
let code = readfile("hello.txt");
runTinyJS(code);
```


hello.txt
```Javascript
class Pet {
  var name
  constructor(name) { this.name = name; }
}

class Owner {
  var name
  var pets = []         
  constructor(name) { this.name = name; }
}

let manuel = new Owner("Manuel");

manuel.pets[manuel.pets.length] = new Pet("Jango");

print(manuel.pets[manuel.pets.length - 1].name);

for (let i = 0; i < 30; i = i + 1) {
    print(i);
}

var arr = [1,2,3];
foreach(v in arr) {
	print(v);
}

var obj = { "a": 1, "b": 2, "c": 3 };
foreach(k, v in obj) {
	print(v);
}
```