# Claude Desktop + Supabase Local (WSL/Docker) via MCP

This guide documents the working setup for connecting **Claude Desktop (Windows)** to a **local Supabase instance running in WSL (Ubuntu) via Docker**, using **MCP (Model Context Protocol)**.

It also highlights the common failure points and how to avoid them.

---

## Architecture Overview

Claude Desktop (Windows)
↓ MCP (PostgREST)
Supabase API Gateway (WSL/Docker)
↓
PostgREST (/rest/v1)
↓
Postgres Database

yaml
Copy code

Key constraint:  
Claude runs on **Windows**, Supabase runs in **WSL**, so Windows must be able to reach the Supabase HTTP port.

---

## Prerequisites

- Windows 10/11
- Supabase running locally in WSL + Docker
- Node.js **LTS** installed on Windows (not WSL)
- Claude Desktop installed
- Supabase **Publishable (anon)** API key

---

## 1. Use the Correct Supabase API Key

Supabase provides two keys:

| Key Type | Use |
|--------|-----|
| Publishable / anon | Use in Claude |
| Secret / service_role | Do NOT use |

Claude Desktop should never use the service role key.

---

## 2. Install Node.js on Windows (not WSL)

Claude spawns MCP servers using Windows processes.

Install **Node.js LTS** from:

https://nodejs.org

Verify installation:

```powershell
node --version
dir "C:\Program Files\nodejs\npx.cmd"
If Claude has trouble spawning npx, always use the full path to npx.cmd.

3. Claude MCP Config File Location
Edit this file:

shell
Copy code
%APPDATA%\Claude\claude_desktop_config.json
Claude only loads this file on startup.
After every change:

Close Claude

End all Claude processes in Task Manager

Reopen Claude

4. Use Filesystem MCP as a Sanity Check
Before connecting Supabase, verify MCP works at all.

On Windows, Desktop is often redirected to OneDrive.

Example filesystem MCP config:

json
Copy code
{
  "mcpServers": {
    "filesystem": {
      "command": "C:\\Program Files\\nodejs\\npx.cmd",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "C:\\Users\\<USERNAME>\\OneDrive\\Desktop"
      ]
    }
  }
}
If Claude can list files, MCP plumbing is confirmed.

5. Use the Correct Supabase MCP Server
Do NOT use:

@supabase/mcp-server-supabase

Use:

@supabase/mcp-server-postgrest

This MCP talks directly to /rest/v1.

6. Supabase MCP Configuration (Working)
Important:

Use full path to npx.cmd

Flag names are case-sensitive

Must use --apiUrl (not --apiURL)

json
Copy code
{
  "mcpServers": {
    "supabase-local": {
      "command": "C:\\Program Files\\nodejs\\npx.cmd",
      "args": [
        "-y",
        "@supabase/mcp-server-postgrest@latest",
        "--apiUrl",
        "http://127.0.0.1:54321/rest/v1",
        "--apiKey",
        "YOUR_SB_PUBLISHABLE_KEY",
        "--schema",
        "public"
      ]
    }
  }
}
7. “No Route Matched” Is Normal
Testing Supabase root URL:

powershell
Copy code
curl http://127.0.0.1:54321
Response may be:

json
Copy code
{"message":"no Route matched with those values"}
This is expected.
Supabase does not expose anything at /.

8. Verify PostgREST Is Reachable
PostgREST does not expose a health endpoint.

Valid test:

powershell
Copy code
curl http://127.0.0.1:54321/rest/v1/<table_name>
Errors about missing tables still confirm connectivity.

9. Create a Test Table (Required)
PostgREST behaves best once at least one table exists.

Example SQL:

sql
Copy code
create table public.test_items (
  id uuid primary key default gen_random_uuid(),
  name text
);

insert into public.test_items (name) values ('hello mcp');
Optional for testing:

sql
Copy code
alter table public.test_items disable row level security;
Verify:

powershell
Copy code
curl http://127.0.0.1:54321/rest/v1/test_items
10. Using Supabase Inside Claude
Claude must be explicitly instructed to use MCP.

Examples:

pgsql
Copy code
Using the Supabase MCP, list rows from the test_items table.
pgsql
Copy code
Using the Supabase MCP, insert a row into test_items with name = 'from claude'.
Claude does not automatically infer schema or intent.

Common Failure Causes
If Claude shows "Server disconnected":

Wrong MCP package (must be PostgREST)

Incorrect flag casing (--apiUrl)

Using npx instead of full npx.cmd path

Supabase not reachable from Windows

No tables exist

Claude not fully restarted

Use the MCP logs for detailed errors.