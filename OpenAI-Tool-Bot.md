# Konsole
```Javascript
import System as Sys;
import System.Net.Http as Http;
import System.Net.Http.Headers as Headers;
import System.Text as Text;
import System.Text.Json as Json;
import System.Collections as Coll;
import System.Diagnostics as Diag;

let MODEL = "gpt-5-nano";
let API_URL = "https://api.openai.com/v1/responses";

let client;
let history;   // ArrayList (items: Hashtable)
let tools;     // ArrayList (items: Hashtable)
let jsonOpt;   // JsonSerializerOptions

function ensure_http_client() 
{
	
	if(client != null) 
		return;

	let apiKey = Sys.Environment.GetEnvironmentVariable("OPENAI_API_KEY");
	
	if(apiKey == null || apiKey.Trim() == "") 
	{
		Sys.Console.WriteLine("OPENAI_API_KEY is not set.");
		return;
	}

	client = new Http.HttpClient();
	client.Timeout = Sys.TimeSpan.FromMinutes(10);
	client.DefaultRequestHeaders.Authorization = new Headers.AuthenticationHeaderValue("Bearer", apiKey);

	jsonOpt = new Json.JsonSerializerOptions();
	jsonOpt.WriteIndented = false;
	
}

function ensure_history() 
{
	
	if(history != null) 
		return;
	
	history = new Coll.ArrayList();
	history.Add( make_message("system", "Du bist ein hilfreicher Chatbot") );
	
}

function ensure_tools() 
{
	
	if(tools != null) 
		return;

	tools = new Coll.ArrayList();

	let props = new Coll.Hashtable();
	let commandProp = new Coll.Hashtable();
	commandProp["type"] = "string";
	props["command"] = commandProp;

	let required = new Coll.ArrayList();
	required.Add("command");

	let parameters = new Coll.Hashtable();
	parameters["type"] = "object";
	parameters["properties"] = props;
	parameters["required"] = required;
	parameters["additionalProperties"] = false;

	let tool = new Coll.Hashtable();
	tool["type"] = "function";
	tool["name"] = "execute_cmd_command";
	tool["description"] = "Führe einen Befehl in Windows CMD aus und erhalte die Ausgabe als String.";
	tool["parameters"] = parameters;
	tool["strict"] = true;

	tools.Add(tool);
	
}

function make_message(role, content) 
{
	
	let h = new Coll.Hashtable();
	h["role"] = role;
	h["content"] = content;
	return h;
	
}

function make_tool_call_item(callId, name, argumentsJsonString) 
{
	
	let h = new Coll.Hashtable();
	h["type"] = "function_call";
	h["call_id"] = callId;
	h["name"] = name;
	h["arguments"] = argumentsJsonString; // JSON string
	return h;
	
}

function make_tool_output_item(callId, output) 
{
	
	let h = new Coll.Hashtable();
	h["type"] = "function_call_output";
	h["call_id"] = callId;
	h["output"] = "" + output;
	return h;
	
}

function run_cmd(command) 
{
	
	let psi = new Diag.ProcessStartInfo();
	psi.FileName = "cmd.exe";
	psi.Arguments = "/c " + command;
	psi.RedirectStandardOutput = true;
	psi.RedirectStandardError = true;
	psi.UseShellExecute = false;
	psi.CreateNoWindow = true;

	let p = new Diag.Process();
	p.StartInfo = psi;
	p.Start();

	let stdout = p.StandardOutput.ReadToEnd();
	let stderr = p.StandardError.ReadToEnd();
	p.WaitForExit();

	if(stdout != null && stdout != "") return stdout;
	if(stderr != null && stderr != "") return stderr;
	return "";
	
}

function dispatch(funcName, argsJsonString) 
{
	
	if(funcName == "execute_cmd_command") 
	{
		
		let doc = Json.JsonDocument.Parse(argsJsonString);
		let cmd = doc.RootElement.GetProperty("command").GetString();
		doc.Dispose();
		return run_cmd(cmd);
		
	}
	return "Unknown tool: " + funcName;
	
}

function call_openai(useTools) 
{
	
	ensure_http_client();
	
	if(client == null) 
		return { ok:false, status:"NO_API_KEY", body:"" };

	ensure_history();

	let body = new Coll.Hashtable();
	body["model"] = MODEL;
	body["input"] = history;

	if(useTools) 
	{
		ensure_tools();
		body["tools"] = tools;
		body["tool_choice"] = "auto";
	}

	// WICHTIG: non-generic overload, sonst "no matching overload" in MiniJS
	let jsonBody = Json.JsonSerializer.Serialize(body, body.GetType(), jsonOpt);

	let content = new Http.StringContent(jsonBody, Text.Encoding.UTF8, "application/json");
	let resp = client.PostAsync(API_URL, content).Result;
	let respBody = resp.Content.ReadAsStringAsync().Result;

	if(!resp.IsSuccessStatusCode)
		return { ok:false, status:"" + resp.StatusCode, body:respBody };

	return { ok:true, body:respBody };
	
}

function parse_response(respText) 
{
	
	let result = new Coll.Hashtable();
	result["text"] = "";
	result["toolCalls"] = new Coll.ArrayList();

	let doc = Json.JsonDocument.Parse(respText);
	let root = doc.RootElement;

	let output = root.GetProperty("output");
	let sb = new Text.StringBuilder();

	let e = output.EnumerateArray();
	foreach (item in e) 
	{

		let t = item.GetProperty("type").GetString();

		if(t == "message") 
		{
			let contentArr = item.GetProperty("content");
			let ce = contentArr.EnumerateArray();
			foreach (c in ce) 
			{
				if(c.GetProperty("type").GetString() == "output_text") 
				{
					let s = c.GetProperty("text").GetString();
					if(s != null) sb.Append(s);
				}
			}
		}

		if(t == "function_call") 
		{
			let tc = new Coll.Hashtable();
			tc["call_id"] = item.GetProperty("call_id").GetString();
			tc["name"] = item.GetProperty("name").GetString();
			tc["arguments"] = item.GetProperty("arguments").GetString();
			(result["toolCalls"]).Add(tc);
		}
	}

	result["text"] = sb.ToString();
	doc.Dispose();
	return result;
	
}

function chat_with_tools(userText) 
{
	
	ensure_history();
	
	history.Add( make_message("user", userText) );

	while(true) 
	{

		let res = call_openai(true);
		if(!res.ok) {
			Sys.Console.WriteLine("[HTTP ERROR] " + res.status);
			Sys.Console.WriteLine(res.body);
			return;
		}

		let parsed = parse_response(res.body);
		let toolCalls = parsed["toolCalls"];

		if(toolCalls.Count > 0) 
		{

			foreach (tc in toolCalls) 
			{
				
				let callId = tc["call_id"];
				let name = tc["name"];
				let args = tc["arguments"];

				Sys.Console.WriteLine();
				Sys.Console.WriteLine("[TOOL CALL] " + name + " " + args);

				history.Add( make_tool_call_item(callId, name, args) );

				let out = dispatch(name, args);

				history.Add( make_tool_output_item(callId, out) );
				
			}

			continue; // follow-up turn
		}

		let text = parsed["text"];
		if(text != null && text != "") {
			Sys.Console.WriteLine(text);
			history.Add( make_message("assistant", text) );
		} else {
			Sys.Console.WriteLine("(no text output)");
		}

		return;
	}
	
}

function main() 
{
	
	ensure_http_client();
	if(client == null) 
		return;

	ensure_history();

	while(true) 
	{
		
		Sys.Console.Write("> ");
		let line = read();
		if(line == null) break;

		line = line.Trim();
		if(line == "") continue;

		if(line == "exit") break;

		if(line.StartsWith("chat")) 
		{
			let q = line.Substring(4).Trim();
			chat_with_tools(q);
			continue;
		}

		let out = run_cmd(line);
		if(out != null) 
			Sys.Console.WriteLine(out.Trim());
	}
}

main();
```

# Mit UI
```Javascript
import System as Sys;
import System.Net.Http as Http;
import System.Net.Http.Headers as Headers;
import System.Text as Text;
import System.Text.Json as Json;
import System.Collections as Coll;
import System.Diagnostics as Diag;

import System.Windows.Forms as WinForms;
import System.Drawing as Drawing;


let MODEL = "gpt-5-nano";
let API_URL = "https://api.openai.com/v1/responses";

let client;
let history;   // ArrayList (items: Hashtable)
let tools;     // ArrayList (items: Hashtable)
let jsonOpt;   // JsonSerializerOptions

function ensure_http_client()
{
    if(client != null)
        return;

    let apiKey = Sys.Environment.GetEnvironmentVariable("OPENAI_API_KEY");

    if(apiKey == null || apiKey.Trim() == "")
    {
        WinForms.MessageBox.Show(
            "OPENAI_API_KEY ist nicht gesetzt.\r\nBitte als Environment Variable setzen.",
            "Fehler",
            WinForms.MessageBoxButtons.OK,
            WinForms.MessageBoxIcon.Error
        );
        return;
    }

    client = new Http.HttpClient();
    client.Timeout = Sys.TimeSpan.FromMinutes(10);
    client.DefaultRequestHeaders.Authorization =
        new Headers.AuthenticationHeaderValue("Bearer", apiKey);

    jsonOpt = new Json.JsonSerializerOptions();
    jsonOpt.WriteIndented = false;
}

function ensure_history()
{
    if(history != null)
        return;

    history = new Coll.ArrayList();
    history.Add( make_message("system", "Du bist ein hilfreicher Chatbot") );
}

function ensure_tools()
{
    if(tools != null)
        return;

    tools = new Coll.ArrayList();

    let props = new Coll.Hashtable();
    let commandProp = new Coll.Hashtable();
    commandProp["type"] = "string";
    props["command"] = commandProp;

    let required = new Coll.ArrayList();
    required.Add("command");

    let parameters = new Coll.Hashtable();
    parameters["type"] = "object";
    parameters["properties"] = props;
    parameters["required"] = required;
    parameters["additionalProperties"] = false;

    let tool = new Coll.Hashtable();
    tool["type"] = "function";
    tool["name"] = "execute_cmd_command";
    tool["description"] = "Führe einen Befehl in Windows CMD aus und erhalte die Ausgabe als String.";
    tool["parameters"] = parameters;
    tool["strict"] = true;

    tools.Add(tool);
}

function make_message(role, content)
{
    let h = new Coll.Hashtable();
    h["role"] = role;
    h["content"] = content;
    return h;
}

function make_tool_call_item(callId, name, argumentsJsonString)
{
    let h = new Coll.Hashtable();
    h["type"] = "function_call";
    h["call_id"] = callId;
    h["name"] = name;
    h["arguments"] = argumentsJsonString; // JSON string
    return h;
}

function make_tool_output_item(callId, output)
{
    let h = new Coll.Hashtable();
    h["type"] = "function_call_output";
    h["call_id"] = callId;
    h["output"] = "" + output;
    return h;
}

function run_cmd(command)
{
    let psi = new Diag.ProcessStartInfo();
    psi.FileName = "cmd.exe";
    psi.Arguments = "/c " + command;
    psi.RedirectStandardOutput = true;
    psi.RedirectStandardError = true;
    psi.UseShellExecute = false;
    psi.CreateNoWindow = true;

    let p = new Diag.Process();
    p.StartInfo = psi;
    p.Start();

    let stdout = p.StandardOutput.ReadToEnd();
    let stderr = p.StandardError.ReadToEnd();
    p.WaitForExit();

    if(stdout != null && stdout != "") return stdout;
    if(stderr != null && stderr != "") return stderr;
    return "";
}

function dispatch(funcName, argsJsonString)
{
    if(funcName == "execute_cmd_command")
    {
        let doc = Json.JsonDocument.Parse(argsJsonString);
        let cmd = doc.RootElement.GetProperty("command").GetString();
        doc.Dispose();
        return run_cmd(cmd);
    }
    return "Unknown tool: " + funcName;
}


function call_openai_async(useTools)
{
    return task {

        ensure_http_client();
        if(client == null)
            return { ok:false, status:"NO_API_KEY", body:"" };

        ensure_history();

        let body = new Coll.Hashtable();
        body["model"] = MODEL;
        body["input"] = history;

        if(useTools)
        {
            ensure_tools();
            body["tools"] = tools;
            body["tool_choice"] = "auto";
        }

        let jsonBody = Json.JsonSerializer.Serialize(body, body.GetType(), jsonOpt);
        let content = new Http.StringContent(jsonBody, Text.Encoding.UTF8, "application/json");

        // Start .NET Task (nicht awaiten)
        let postTask = client.PostAsync(API_URL, content);

        while(!postTask.IsCompleted)
            yield;

        if(postTask.IsFaulted)
            return { ok:false, status:"EXCEPTION_POST", body:"" + postTask.Exception };

        if(postTask.IsCanceled)
            return { ok:false, status:"CANCELED_POST", body:"" };

        let resp = postTask.Result;

        let readTask = resp.Content.ReadAsStringAsync();

        while(!readTask.IsCompleted)
            yield;

        if(readTask.IsFaulted)
            return { ok:false, status:"EXCEPTION_READ", body:"" + readTask.Exception };

        if(readTask.IsCanceled)
            return { ok:false, status:"CANCELED_READ", body:"" };

        let respBody = readTask.Result;

        if(!resp.IsSuccessStatusCode)
            return { ok:false, status:"" + resp.StatusCode, body:respBody };

        return { ok:true, body:respBody };
    };
}

function parse_response(respText)
{
    let result = new Coll.Hashtable();
    result["text"] = "";
    result["toolCalls"] = new Coll.ArrayList();

    let doc = Json.JsonDocument.Parse(respText);
    let root = doc.RootElement;

    let output = root.GetProperty("output");
    let sb = new Text.StringBuilder();

    let e = output.EnumerateArray();
    foreach (item in e)
    {
        let t = item.GetProperty("type").GetString();

        if(t == "message")
        {
            let contentArr = item.GetProperty("content");
            let ce = contentArr.EnumerateArray();
            foreach (c in ce)
            {
                if(c.GetProperty("type").GetString() == "output_text")
                {
                    let s = c.GetProperty("text").GetString();
                    if(s != null) sb.Append(s);
                }
            }
        }

        if(t == "function_call")
        {
            let tc = new Coll.Hashtable();
            tc["call_id"] = item.GetProperty("call_id").GetString();
            tc["name"] = item.GetProperty("name").GetString();
            tc["arguments"] = item.GetProperty("arguments").GetString();
            (result["toolCalls"]).Add(tc);
        }
    }

    result["text"] = sb.ToString();
    doc.Dispose();
    return result;
}

// =====================
// UI
// =====================

let form = new WinForms.Form();
form.Text = "MiniJS OpenAI Chat + Tools UI";
form.Width = 900;
form.Height = 650;

let logBox = new WinForms.TextBox();
logBox.Multiline = true;
logBox.ReadOnly = true;
logBox.ScrollBars = WinForms.ScrollBars.Vertical;
logBox.Dock = WinForms.DockStyle.Fill;
logBox.Font = new Drawing.Font("Consolas", 10);
form.Controls.Add(logBox);

let bottom = new WinForms.Panel();
bottom.Dock = WinForms.DockStyle.Bottom;
bottom.Height = 110;
form.Controls.Add(bottom);

let statusLbl = new WinForms.Label();
statusLbl.AutoSize = true;
statusLbl.Left = 10;
statusLbl.Top = 10;
statusLbl.Text = "Ready.";
bottom.Controls.Add(statusLbl);

let input = new WinForms.TextBox();
input.Multiline = true;
input.Left = 10;
input.Top = 35;
input.Width = 680;
input.Height = 60;
input.Anchor = WinForms.AnchorStyles.Left | WinForms.AnchorStyles.Right | WinForms.AnchorStyles.Bottom;
bottom.Controls.Add(input);

let btnSend = new WinForms.Button();
btnSend.Text = "Run";
btnSend.Width = 170;
btnSend.Height = 28;
btnSend.Left = 710;
btnSend.Top = 35;
btnSend.Anchor = WinForms.AnchorStyles.Right | WinForms.AnchorStyles.Bottom;
bottom.Controls.Add(btnSend);

let btnReset = new WinForms.Button();
btnReset.Text = "Reset Chat";
btnReset.Width = 170;
btnReset.Height = 28;
btnReset.Left = 710;
btnReset.Top = 67;
btnReset.Anchor = WinForms.AnchorStyles.Right | WinForms.AnchorStyles.Bottom;
bottom.Controls.Add(btnReset);

function append_log(line)
{
    if(line == null) line = "";
    uiAsync(form, function() {
        logBox.AppendText(line + "\r\n");
        logBox.SelectionStart = logBox.TextLength;
        logBox.ScrollToCaret();
    });
}

function set_status(s)
{
    uiAsync(form, function() {
        statusLbl.Text = s;
    });
}

function set_busy(isBusy)
{
    uiAsync(form, function() {
        btnSend.Enabled = !isBusy;
        btnReset.Enabled = !isBusy;
        input.Enabled = !isBusy;
    });
}

function shorten(s, maxLen)
{
    if(s == null) return "";
    if(s.Length <= maxLen) return s;
    return s.Substring(0, maxLen) + "\r\n...(truncated)...";
}

function run_cmd_ui(cmd)
{
    append_log("> " + cmd);
    set_status("Running CMD...");
    let out = run_cmd(cmd);
    if(out != null && out.Trim() != "")
        append_log(shorten(out.Trim(), 4000));
    else
        append_log("(no output)");
}

function chat_with_tools_ui_async(userText)
{
    return task {

        ensure_history();

        append_log("You: " + userText);
        history.Add( make_message("user", userText) );

        while(true)
        {
            set_status("Calling OpenAI...");
            append_log("[debug] sending request...");

            let res = await call_openai_async(true);

            if(!res.ok)
            {
                append_log("");
                append_log("[HTTP/NET ERROR] " + res.status);
                append_log(shorten(res.body, 4000));
                return;
            }

            append_log("[debug] response received.");

            let parsed = parse_response(res.body);
            let toolCalls = parsed["toolCalls"];

            if(toolCalls.Count > 0)
            {
                foreach (tc in toolCalls)
                {
                    let callId = tc["call_id"];
                    let name = tc["name"];
                    let args = tc["arguments"];

                    append_log("");
                    append_log("[TOOL CALL] " + name + " " + args);

                    history.Add( make_tool_call_item(callId, name, args) );

                    set_status("Running tool: " + name + " ...");
                    let out = dispatch(name, args);

                    append_log("[TOOL OUTPUT]");
                    append_log(shorten("" + out, 4000));

                    history.Add( make_tool_output_item(callId, out) );
                }

                continue; // follow-up turn
            }

            let text = parsed["text"];
            append_log("");

            if(text != null && text != "")
            {
                append_log("Assistant: " + text);
                history.Add( make_message("assistant", text) );
            }
            else
            {
                append_log("Assistant: (no text output)");
            }

            return;
        }
    };
}

function handle_line_async(line)
{
    return task {

        if(line == null) return;
        line = line.Trim();
        if(line == "") return;

        if(line == "exit")
        {
            uiAsync(form, function() { form.Close(); });
            return;
        }

        // "chat ..." => OpenAI, sonst => CMD
        if(line.StartsWith("chat"))
        {
            let q = line.Substring(4).Trim();
            if(q == "") q = "Hallo!";
            await chat_with_tools_ui_async(q);
            return;
        }

        run_cmd_ui(line);
    };
}

btnSend.Click = function()
{
    let line = input.Text;
    input.Text = "";

    set_busy(true);
    set_status("Working...");

    task {
        await handle_line_async(line);
        set_status("Ready.");
        set_busy(false);
    };
};

btnReset.Click = function()
{
    history = null;
    tools = null;

    ui(form, function() {
        logBox.Clear();
    });

    ensure_history();
    append_log("System: Chat zurückgesetzt.");
    append_log("Benutze 'chat <text>' für OpenAI oder CMD-Befehle direkt.");
    set_status("Ready.");
};

form.Shown = function()
{
    ensure_http_client();
    ensure_history();

    append_log("Ready. Beispiele:");
    append_log("  chat Erkläre mir ipconfig");
    append_log("  dir");
    append_log("  exit");
};

form.ShowDialog();
```

# Klassenorientiert
```Javascript
import System as Sys;
import System.Net.Http as Http;
import System.Net.Http.Headers as Headers;
import System.Text as Text;
import System.Text.Json as Json;
import System.Collections as Coll;
import System.Diagnostics as Diag;

import System.Windows.Forms as WinForms;
import System.Drawing as Drawing;

// =====================
// OpenAI Session
// =====================
class OpenAIChatSession
{
    var MODEL = "gpt-5-nano";
    var API_URL = "https://api.openai.com/v1/responses";

    var client = null;
    var history = null;   // ArrayList (items: Hashtable)
    var tools = null;     // ArrayList (items: Hashtable)
    var jsonOpt = null;   // JsonSerializerOptions

    constructor()
    {
        // nothing
    }

    ensure_http_client()
    {
        if(this.client != null)
            return true;

        let apiKey = Sys.Environment.GetEnvironmentVariable("OPENAI_API_KEY");

        if(apiKey == null || apiKey.Trim() == "")
        {
            WinForms.MessageBox.Show(
                "OPENAI_API_KEY ist nicht gesetzt.\r\nBitte als Environment Variable setzen.",
                "Fehler",
                WinForms.MessageBoxButtons.OK,
                WinForms.MessageBoxIcon.Error
            );
            return false;
        }

        this.client = new Http.HttpClient();
        this.client.Timeout = Sys.TimeSpan.FromMinutes(10);
        this.client.DefaultRequestHeaders.Authorization =
            new Headers.AuthenticationHeaderValue("Bearer", apiKey);

        this.jsonOpt = new Json.JsonSerializerOptions();
        this.jsonOpt.WriteIndented = false;

        return true;
    }

    ensure_history()
    {
        if(this.history != null)
            return;

        this.history = new Coll.ArrayList();
        this.history.Add(this.make_message("system", "Du bist ein hilfreicher Chatbot"));
    }

    ensure_tools()
    {
        if(this.tools != null)
            return;

        this.tools = new Coll.ArrayList();

        let props = new Coll.Hashtable();
        let commandProp = new Coll.Hashtable();
        commandProp["type"] = "string";
        props["command"] = commandProp;

        let required = new Coll.ArrayList();
        required.Add("command");

        let parameters = new Coll.Hashtable();
        parameters["type"] = "object";
        parameters["properties"] = props;
        parameters["required"] = required;
        parameters["additionalProperties"] = false;

        let tool = new Coll.Hashtable();
        tool["type"] = "function";
        tool["name"] = "execute_cmd_command";
        tool["description"] = "Führe einen Befehl in Windows CMD aus und erhalte die Ausgabe als String.";
        tool["parameters"] = parameters;
        tool["strict"] = true;

        this.tools.Add(tool);
    }

    reset_chat()
    {
        this.history = null;
        this.tools = null;
        this.ensure_history();
    }

    make_message(role, content)
    {
        let h = new Coll.Hashtable();
        h["role"] = role;
        h["content"] = content;
        return h;
    }

    make_tool_call_item(callId, name, argumentsJsonString)
    {
        let h = new Coll.Hashtable();
        h["type"] = "function_call";
        h["call_id"] = callId;
        h["name"] = name;
        h["arguments"] = argumentsJsonString; // JSON string
        return h;
    }

    make_tool_output_item(callId, output)
    {
        let h = new Coll.Hashtable();
        h["type"] = "function_call_output";
        h["call_id"] = callId;
        h["output"] = "" + output;
        return h;
    }

    call_openai_async(useTools)
    {
        let self = this;

        return task {

            if(!self.ensure_http_client())
                return { ok:false, status:"NO_API_KEY", body:"" };

            self.ensure_history();

            let body = new Coll.Hashtable();
            body["model"] = self.MODEL;
            body["input"] = self.history;

            if(useTools)
            {
                self.ensure_tools();
                body["tools"] = self.tools;
                body["tool_choice"] = "auto";
            }

            let jsonBody = Json.JsonSerializer.Serialize(body, body.GetType(), self.jsonOpt);
            let content = new Http.StringContent(jsonBody, Text.Encoding.UTF8, "application/json");

            // Start .NET Task (nicht awaiten)
            let postTask = self.client.PostAsync(self.API_URL, content);

            while(!postTask.IsCompleted)
                yield;

            if(postTask.IsFaulted)
                return { ok:false, status:"EXCEPTION_POST", body:"" + postTask.Exception };

            if(postTask.IsCanceled)
                return { ok:false, status:"CANCELED_POST", body:"" };

            let resp = postTask.Result;

            let readTask = resp.Content.ReadAsStringAsync();

            while(!readTask.IsCompleted)
                yield;

            if(readTask.IsFaulted)
                return { ok:false, status:"EXCEPTION_READ", body:"" + readTask.Exception };

            if(readTask.IsCanceled)
                return { ok:false, status:"CANCELED_READ", body:"" };

            let respBody = readTask.Result;

            if(!resp.IsSuccessStatusCode)
                return { ok:false, status:"" + resp.StatusCode, body:respBody };

            return { ok:true, body:respBody };
        };
    }

    parse_response(respText)
    {
        let result = new Coll.Hashtable();
        result["text"] = "";
        result["toolCalls"] = new Coll.ArrayList();

        let doc = Json.JsonDocument.Parse(respText);
        let root = doc.RootElement;

        let output = root.GetProperty("output");
        let sb = new Text.StringBuilder();

        let e = output.EnumerateArray();
        foreach (item in e)
        {
            let t = item.GetProperty("type").GetString();

            if(t == "message")
            {
                let contentArr = item.GetProperty("content");
                let ce = contentArr.EnumerateArray();
                foreach (c in ce)
                {
                    if(c.GetProperty("type").GetString() == "output_text")
                    {
                        let s = c.GetProperty("text").GetString();
                        if(s != null) sb.Append(s);
                    }
                }
            }

            if(t == "function_call")
            {
                let tc = new Coll.Hashtable();
                tc["call_id"] = item.GetProperty("call_id").GetString();
                tc["name"] = item.GetProperty("name").GetString();
                tc["arguments"] = item.GetProperty("arguments").GetString();
                (result["toolCalls"]).Add(tc);
            }
        }

        result["text"] = sb.ToString();
        doc.Dispose();
        return result;
    }
}

// =====================
// Tooling
// =====================
class CmdExecutor
{
    run_cmd(command)
    {
        let psi = new Diag.ProcessStartInfo();
        psi.FileName = "cmd.exe";
        psi.Arguments = "/c " + command;
        psi.RedirectStandardOutput = true;
        psi.RedirectStandardError = true;
        psi.UseShellExecute = false;
        psi.CreateNoWindow = true;

        let p = new Diag.Process();
        p.StartInfo = psi;
        p.Start();

        let stdout = p.StandardOutput.ReadToEnd();
        let stderr = p.StandardError.ReadToEnd();
        p.WaitForExit();

        if(stdout != null && stdout != "") return stdout;
        if(stderr != null && stderr != "") return stderr;
        return "";
    }
}

class ToolDispatcher
{
    var cmd;

    constructor()
    {
        this.cmd = new CmdExecutor();
    }

    dispatch(funcName, argsJsonString)
    {
        if(funcName == "execute_cmd_command")
        {
            let doc = Json.JsonDocument.Parse(argsJsonString);
            let cmd = doc.RootElement.GetProperty("command").GetString();
            doc.Dispose();
            return this.cmd.run_cmd(cmd);
        }
        return "Unknown tool: " + funcName;
    }
}

// =====================
// UI App
// =====================
class MiniJsChatToolsApp
{
    var session;
    var dispatcher;

    var form;
    var logBox;
    var bottom;
    var statusLbl;
    var input;
    var btnSend;
    var btnReset;

    constructor()
    {
        this.session = new OpenAIChatSession();
        this.dispatcher = new ToolDispatcher();

        this.build_ui();
        this.wire_events();
    }

    build_ui()
    {
        this.form = new WinForms.Form();
        this.form.Text = "MiniJS OpenAI Chat + Tools UI";
        this.form.Width = 900;
        this.form.Height = 650;

        this.logBox = new WinForms.TextBox();
        this.logBox.Multiline = true;
        this.logBox.ReadOnly = true;
        this.logBox.ScrollBars = WinForms.ScrollBars.Vertical;
        this.logBox.Dock = WinForms.DockStyle.Fill;
        this.logBox.Font = new Drawing.Font("Consolas", 10);
        this.form.Controls.Add(this.logBox);

        this.bottom = new WinForms.Panel();
        this.bottom.Dock = WinForms.DockStyle.Bottom;
        this.bottom.Height = 110;
        this.form.Controls.Add(this.bottom);

        this.statusLbl = new WinForms.Label();
        this.statusLbl.AutoSize = true;
        this.statusLbl.Left = 10;
        this.statusLbl.Top = 10;
        this.statusLbl.Text = "Ready.";
        this.bottom.Controls.Add(this.statusLbl);

        this.input = new WinForms.TextBox();
        this.input.Multiline = true;
        this.input.Left = 10;
        this.input.Top = 35;
        this.input.Width = 680;
        this.input.Height = 60;
        this.input.Anchor = WinForms.AnchorStyles.Left | WinForms.AnchorStyles.Right | WinForms.AnchorStyles.Bottom;

		this.bottom.Controls.Add(this.input);

        this.btnSend = new WinForms.Button();
        this.btnSend.Text = "Run";
        this.btnSend.Width = 170;
        this.btnSend.Height = 28;
        this.btnSend.Left = 710;
        this.btnSend.Top = 35;
        this.btnSend.Anchor = WinForms.AnchorStyles.Right | WinForms.AnchorStyles.Bottom;
        this.bottom.Controls.Add(this.btnSend);

        this.btnReset = new WinForms.Button();
        this.btnReset.Text = "Reset Chat";
        this.btnReset.Width = 170;
        this.btnReset.Height = 28;
        this.btnReset.Left = 710;
        this.btnReset.Top = 67;
        this.btnReset.Anchor = WinForms.AnchorStyles.Right | WinForms.AnchorStyles.Bottom;
        this.bottom.Controls.Add(this.btnReset);
    }

    append_log(line)
    {
        let self = this;
        if(line == null) line = "";
        uiAsync(self.form, function() {
            self.logBox.AppendText(line + "\r\n");
            self.logBox.SelectionStart = self.logBox.TextLength;
            self.logBox.ScrollToCaret();
        });
    }

    set_status(s)
    {
        let self = this;
        uiAsync(self.form, function() {
            self.statusLbl.Text = s;
        });
    }

    set_busy(isBusy)
    {
        let self = this;
        uiAsync(self.form, function() {
            self.btnSend.Enabled = !isBusy;
            self.btnReset.Enabled = !isBusy;
            self.input.Enabled = !isBusy;
        });
    }

    shorten(s, maxLen)
    {
        if(s == null) return "";
        if(s.Length <= maxLen) return s;
        return s.Substring(0, maxLen) + "\r\n...(truncated)...";
    }

    run_cmd_ui(cmd)
    {
        this.append_log("> " + cmd);
        this.set_status("Running CMD...");
        let out = this.dispatcher.cmd.run_cmd(cmd);
        if(out != null && out.Trim() != "")
            this.append_log(this.shorten(out.Trim(), 4000));
        else
            this.append_log("(no output)");
    }

    chat_with_tools_ui_async(userText)
    {
        let self = this;

        return task {

            self.session.ensure_history();

            self.append_log("You: " + userText);
            self.session.history.Add(self.session.make_message("user", userText));

            while(true)
            {
                self.set_status("Calling OpenAI...");
                self.append_log("[debug] sending request...");

                let res = await self.session.call_openai_async(true);

                if(!res.ok)
                {
                    self.append_log("");
                    self.append_log("[HTTP/NET ERROR] " + res.status);
                    self.append_log(self.shorten(res.body, 4000));
                    return;
                }

                self.append_log("[debug] response received.");

                let parsed = self.session.parse_response(res.body);
                let toolCalls = parsed["toolCalls"];

                if(toolCalls.Count > 0)
                {
                    foreach (tc in toolCalls)
                    {
                        let callId = tc["call_id"];
                        let name = tc["name"];
                        let args = tc["arguments"];

                        self.append_log("");
                        self.append_log("[TOOL CALL] " + name + " " + args);

                        self.session.history.Add(self.session.make_tool_call_item(callId, name, args));

                        self.set_status("Running tool: " + name + " ...");
                        let out = self.dispatcher.dispatch(name, args);

                        self.append_log("[TOOL OUTPUT]");
                        self.append_log(self.shorten("" + out, 4000));

                        self.session.history.Add(self.session.make_tool_output_item(callId, out));
                    }

                    continue; // follow-up turn
                }

                let text = parsed["text"];
                self.append_log("");

                if(text != null && text != "")
                {
                    self.append_log("Assistant: " + text);
                    self.session.history.Add(self.session.make_message("assistant", text));
                }
                else
                {
                    self.append_log("Assistant: (no text output)");
                }

                return;
            }
        };
    }

    handle_line_async(line)
    {
        let self = this;

        return task {

            if(line == null) return;
            line = line.Trim();
            if(line == "") return;

            if(line == "exit")
            {
                uiAsync(self.form, function() { self.form.Close(); });
                return;
            }

            // "chat ..." => OpenAI, sonst => CMD
            if(line.StartsWith("chat"))
            {
                let q = line.Substring(4).Trim();
                if(q == "") q = "Hallo!";
                await self.chat_with_tools_ui_async(q);
                return;
            }

            self.run_cmd_ui(line);
        };
    }

    reset_chat_ui()
    {
        let self = this;

        self.session.reset_chat();

        ui(self.form, function() {
            self.logBox.Clear();
        });

        self.append_log("System: Chat zurückgesetzt.");
        self.append_log("Benutze 'chat <text>' für OpenAI oder CMD-Befehle direkt.");
        self.set_status("Ready.");
    }

    wire_events()
    {
        let self = this;
		
		// ENTER => wie Button-Klick
		self.input.KeyDown = function(sender, e)
		{
			if(e.KeyCode.ToString() == "Enter" && !e.Shift)
			{
				e.SuppressKeyPress = true; // verhindert Zeilenumbruch/Beep
				self.btnSend.PerformClick(); // triggert Click-Handler
			}
		};

        self.btnSend.Click = function()
        {
            let line = self.input.Text;
            self.input.Text = "";

            self.set_busy(true);
            self.set_status("Working...");

            task {
                await self.handle_line_async(line);
                self.set_status("Ready.");
                self.set_busy(false);
            };
        };

        self.btnReset.Click = function()
        {
            self.reset_chat_ui();
        };

        self.form.Shown = function()
        {
            self.session.ensure_http_client();
            self.session.ensure_history();

            self.append_log("Ready. Beispiele:");
            self.append_log("  chat Erkläre mir ipconfig");
            self.append_log("  dir");
            self.append_log("  exit");
        };
    }

    run()
    {
        this.form.ShowDialog();
    }
}

// =====================
// Start
// =====================
let app = new MiniJsChatToolsApp();
app.run();
```