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