---
icon: lucide/database
---

# Databases

Browse, query and edit PostgreSQL, MySQL, MariaDB, SQL Server and SQLite databases, on desktop and mobile, directly or through your jump hosts.

## Adding a database host

A database is a host like any other: it lives in a vault, syncs, and uses folders, tags, team permissions and jump hosts.

1. **New Host**, then set **Protocol** to **Database**.
2. Pick the **Engine**: **PostgreSQL**, **MySQL**, **MariaDB**, **SQL Server** or **SQLite**.
3. Fill in the address, port, user and password, then press **Test** to check them.

For SQLite, enter the **Database file** on this device instead, or use **Browse…**.

| Field | What it does |
| --- | --- |
| **Database** | The database opened first. Empty means **Server default** |
| **Visible databases** | **All this login can open**, or **Only these** with a list of names |
| **Hosts Chaining** | Reach the server through one or more [jump hosts](jump-hosts.md) |
| **Connect through** | **TCP**, or **Unix socket** on PostgreSQL, MySQL and MariaDB |
| **Environment** | **None**, **Development**, **Staging** or **Production** |
| **Read-only** | Blocks changes made from Voltius. See [Safety](#safety) |

**Visible databases** only limits what the explorer lists. The database account's own permissions are what keep other databases private.

### Connection URLs and .pgpass

Paste a connection URL into the host field and Voltius fills in the form. It reads `postgres://`, `mysql://`, `mariadb://`, `sqlserver://` and `sqlite:` URLs.

For PostgreSQL, **Import from .pgpass** lists the entries of your password file. Pick one to fill in the host; the password is saved in the vault and never shown. This works in the desktop app only.

### Unix socket

PostgreSQL, MySQL and MariaDB can connect through a Unix socket instead of TCP. Choose **Unix socket** under **Connect through** and enter the **Socket path**.

The socket is opened on the **last jump host**, so add the server the database runs on as a jump host first. A socket path typed into the host field, a URL with a socket (`?host=/var/run/postgresql`, `?unix_socket=…`) and a matching `.pgpass` entry also pick the socket route.

!!! tip
    Over a socket, MySQL and MariaDB accounts that use `unix_socket`, and PostgreSQL with peer authentication, sign in without a password when the database user has the same name as the SSH user on that host. For example `root` when you connect to the server as `root`.

### TLS

| Setting | Options |
| --- | --- |
| **Certificate check** | **Verify certificate**, **Encrypt, don't verify** or **Off** |
| **CA certificate** | Paste a PEM certificate or **Import from file…**. Empty uses the system trust store |
| **Client certificate** | Certificate and private key, for servers that ask the client to prove who it is. PostgreSQL, MySQL and MariaDB only |

The client private key is saved in the vault, like a password.

### Find databases on a server

From an SSH host's menu, choose **Find databases…**. Voltius looks for PostgreSQL, MySQL, MariaDB and SQL Server, in Docker or Podman containers and installed on the host, and lists one row per server. Tick the ones you want and press **Import**.

- Each imported host connects through the SSH host you searched.
- A database in a container is looked up by container at each connect, so a restart that changes its address does not break the host.
- When `~/.my.cnf` or `~/.pgpass` on the server holds a working login, the row shows **Password found** and the host comes with it.
- Servers already saved show **Already imported**.

In a new database host's form, **Import from a host…** runs the same search.

## The workspace

Click a database host to open it in a tab. On desktop, the explorer is on the left and query, table and tool tabs are on the right. On mobile, the **Tables** screen lists objects and **Query** holds the editor.

### Explorer

The explorer lists every database the login can open, limited by **Visible databases**. The host's own database is marked **default**. Under each database are its schemas, then **Tables**, **Views**, **Routines**, **Triggers** and **Sequences**. Expand a table to see its columns, keys, indexes, checks and triggers. Tables show an estimated row count.

| Action | How |
| --- | --- |
| Open a table | Click it |
| Read a routine, trigger or sequence | Open it; its definition opens in a new query tab |
| Pin an object | Right-click → **Pin**. Pinned objects stay at the top, above **Recent** |
| Filter the tree | Type in **Filter objects…** |
| New query on a database | Right-click the database → **New query** |
| Reload | **Refresh schema** |

On mobile, a database chip next to the schema chip switches database.

### Search

++ctrl+k++ ([command palette](../terminal/command-palette.md)) finds tables, views, routines, triggers, sequences and saved queries of the open database host. Databases that are not loaded yet are behind a **Search N more databases** row. On mobile, use **Search objects…** on the **Tables** screen.

## Table tabs

A table opens in its own tab, with four views:

| View | Shows |
| --- | --- |
| **Data** | The rows. Rows load as you scroll, however large the table |
| **Structure** | Columns, indexes, constraints and triggers |
| **DDL** | The `CREATE` statement, read-only, with Copy and **Open in query tab** |
| **Relations** | **References** and **Referenced by**: foreign keys out of and into the table, each opening the other table |

- Click a column header to sort it on the server: ascending, descending, off.
- The row count is the database's estimate. **Count rows** gets the exact number.
- **Add filter** filters by column, with operators that fit its type. You can also type an SQL condition, such as `total > 50`.
- Typing in the search field searches the loaded rows; **Search all rows for "…"** filters the whole table.
- Filters are saved with the tab. **Open as query** copies the table's `SELECT`, filters included, into a new query tab.
- Long values show a preview, and load in full when you edit, copy or export them.

### Editing rows

Results from a single table with a primary key can be edited, in table tabs and query tabs alike. Changes are staged, not written, until you apply them.

| Action | How |
| --- | --- |
| Edit a cell | Double-click it. The **NULL** button next to the value sets it to NULL |
| Add or delete rows | **Add row**, **Delete rows** |
| Inspect a row as a form (desktop) | Press ++space++, or right-click → **Inspect row** |
| Paste from a spreadsheet (desktop) | Click a cell, then paste. Each pasted cell is staged |
| Copy | Right-click → **Copy value**, **Copy row** or **Copy rows** |
| Undo the last change | **Undo** |
| See the SQL, then write it | **Review**, then **Apply** |
| Drop every staged change | **Discard** |

Grid options are in **Settings → Appearance**: **Compact table rows** and **Alternate row colors** (on by default).

## Queries

| Action | How |
| --- | --- |
| Run the statement at the cursor | **Run**, or ++ctrl+enter++ |
| Run every statement | **Run all**, or ++ctrl+shift+enter++ |
| Show the plan without running | **Explain** |
| Tidy the SQL | **Format SQL**, on the selection or the whole query |
| Change the database | The **Database** picker in the toolbar |
| Cap the rows returned | **Row limit** |

On macOS, use ++cmd++ instead of ++ctrl++.

- **Query history** lists the statements run on this host, with their duration and row count. It follows the **Command history** setting.
- **Save query** keeps a tab's query under **Saved queries**, in the vault, so it syncs to your other devices. **Offer on** sets **This host** or **All database hosts**.
- Each query tab remembers its database.

### Transactions

The commit mode is in the status bar on desktop and under **Commit mode** on mobile.

| Mode | Behaviour |
| --- | --- |
| **Auto-commit** | Each statement commits on its own (the default) |
| **Manual commit** | Statements and applied grid changes stay in one open transaction per database until **Commit** or **Rollback** |

The status bar shows the open transaction and how many statements it holds. Closing the tab, going back on mobile or quitting asks before an open transaction is rolled back.

## Tools

Open tools from **Tools** (the wrench) in the explorer, from a table's or database's right-click menu, or from ++ctrl+k++. Each tool opens as a tab.

| Tool | What it does |
| --- | --- |
| **Import CSV** | Load a CSV or TSV file into a table: map columns, check a typed preview, import in one transaction. **Replace existing rows** empties the table first |
| **Dump to SQL** | Save tables and views as a SQL script: **Structure**, **Data** or both. No `pg_dump` or `mysqldump` needed |
| **Restore from SQL** | Run a SQL file on the database, in one transaction when the script allows it, and list failed statements |
| **Compare structure** | Compare two databases and get the SQL that makes the target match the source |
| **Compare data** | Compare a table's rows across two databases, with the SQL to align them |
| **Copy table** | Copy a table's structure and rows to another database, schema or open database host, across engines |
| **Server monitor** | Live sessions, running queries and locks, with **Cancel query** and **End session** |
| **Users and privileges** | Users, roles and logins with their grants; create, drop, change password, grant and revoke |
| **ER diagram** (desktop) | Draw a schema or chosen tables and their foreign keys, with **Keys only**, find, zoom and **Export SVG** |
| **New table…** (desktop) | Design a new table: columns, keys and indexes |

The two databases you compare or copy between can be on the same server or on two open database hosts. **Server monitor** and **Users and privileges** work on PostgreSQL, MySQL, MariaDB and SQL Server.

Right-click a table → **Show in ER diagram** to open the diagram on that table and its neighbours.

### Export

**Export** under the results saves the loaded rows. Right-click a table → **Export table** saves every row. Formats: CSV, TSV, JSON, NDJSON, SQL, Markdown, Excel and HTML. In Excel, dates and decimals arrive as real values.

### Table designer (desktop)

In a table's **Structure** view, **Edit structure** lets you add, rename, retype, reorder and drop columns, and edit the primary key, unique keys, foreign keys, checks and indexes. **Review & apply** shows the exact SQL before it runs.

PostgreSQL, SQL Server and SQLite apply the changes in one transaction. On MySQL and MariaDB, each statement commits on its own.

On mobile, **Edit structure**, **New table…** and **ER diagram** are greyed out with "Available on desktop".

## Safety

- **Read-only** hosts block changes from the grid, tools and queries, and cannot switch to **Manual commit**.
- **Production** hosts show their tag in the explorer, and ask before applying grid changes, imports, copies, restores or table changes.
- On every host, statements that drop, truncate or alter objects, or delete or update every row, ask before they run (**Run a destructive statement?**). Table changes that drop column data ask too.
- **Server monitor** asks before it cancels a query or ends a session. **Users and privileges** shows the SQL of each action before it runs.

!!! note
    The read-only switch is a safety net in Voltius, not a permission on the server. For a database that must never change, connect with a database account that can only read.

## MCP

With the [MCP server](../integrations/mcp.md) on, AI agents can open your database hosts, run queries and export rows. Agent queries are always read-only, even on hosts that allow writes, and show up in **Query history** marked **Agent**.
