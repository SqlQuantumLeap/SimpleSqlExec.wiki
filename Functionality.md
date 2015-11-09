## Current Functionality

**Functionality mirroring SQLCMD behavior:**

* `-U` "User ID"
* `-P` "Password"
* `-S` "Server"
* `-d` "Database name"
* `-H` "Workstation name"
* (`-E` trusted connection -- assumed true if -U is not present)
* `-Q` "Query"
* `-l` "Login (i.e. connection) timeout" (default: "15")
* `-t` "Query (i.e. command) timeout" (default: "30")
* `-K` "Application intent"
* `-N` Encrypt Connection (default: false)
* `-C` Trust Server Certificate (default: false)
* `-M` MultiSubnet Failover (default: false)
* `-?` / `-help` / (no command-line options) Display usage

**Functionality from .NET SqlConnection:**

* `-an` "Application name" (default: "Simple SQL Exec")
* `-cs` "Connection string"


## Near-Term Functionality

**Functionality mirroring SQLCMD behavior:**

* `-o` "Output file"
* `-s` "Column separator" (default: " ")
* support for multiple batches
* `-c` "batch separator" (default: "GO")
* `-a` "packet size" (range: 512 - 32767; default: "4096" {default for .NET SqlConnection = "8000"!})


**Functionality unique to SimpleSqlExec:**

* `-ra` "Rows Affected file path or User environment variable name"
* `-mf` "Messages File"
* `-ef` "Error File"




## Backlog

* SQLCMD commands (e.g. `:r` to read in a file)
* multiple input files via `-i`
