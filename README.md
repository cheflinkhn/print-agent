# Cheflink print agent

A small program for a restaurant's cashier PC that prints Cheflink kitchen
chits by itself. It asks Cheflink for new chits every couple of seconds and
sends each one to the kitchen's network printer. Nobody taps "print".

A browser cannot do this: a web page cannot print without someone confirming
a dialog, and nothing outside the venue's network can reach a printer inside
it.

```
Cheflink  <--- "anything to print?" ---  agent on the cashier PC  --- bytes --->  kitchen printer
 (cloud)   ---  one chit, as bytes  --->   (this program)          (TCP 9100)      (venue's Wi-Fi)
```

Each chit arrives as finished ESC/POS printer commands. The agent fetches the
bytes, sends them and reports back, so a change to the chit's layout never
needs a visit to the cashier PC.

## Install

**[Download for Windows](https://github.com/cheflinkhn/print-agent/releases/latest/download/cheflink-print-agent-windows.zip)**
(64-bit Windows 10 or later). Other files and older versions are on the
[releases page](https://github.com/cheflinkhn/print-agent/releases).

On the cashier PC:

1. Extract the zip (right-click it, "Extract All").
2. Double-click `install.cmd` and allow the administrator prompt.
3. Type the address the venue signs in to Cheflink at, and the pairing code
   from the venue's page in Cheflink.

The agent is now running as a Windows service. It starts with Windows, before
anyone signs in, and Windows restarts it if it crashes. Windows may warn
about an unknown publisher, because the files are not signed.

The installer copies the program to `C:\Program Files\CheflinkPrintAgent`,
closes that folder to everyone but administrators and the service (it holds
the agent's token), pairs the PC and starts the service. It also adds the
folder to the system's `PATH`, so the [commands](#commands) work by name from
an administrator prompt opened afterwards:

```
cheflink-print-agent version
```

| To | Do |
| --- | --- |
| See which version is installed | Run `cheflink-print-agent version` from an administrator prompt |
| Update | Download the new zip and run its `install.cmd`. The pairing is kept; printing stops for a few seconds |
| Pair again, or install without questions | Run `install.cmd -Code 123456 -Server https://THE-VENUES-CHEFLINK-ADDRESS` from a command prompt. `-Name` sets how the PC shows up on the venue's page |
| Remove | Double-click `uninstall.cmd`. It deletes the service, the program, the pairing and the log, and takes the folder off the `PATH` |

The PC has to be on whenever the kitchen is working, with sleep and
hibernation switched off, and on the same network as the printer. A guest
network, or a router with "client isolation", lets the PC reach Cheflink but
not the printer.

### Without the installer

From a command prompt opened **as administrator**, with
`cheflink-print-agent.exe` in a folder only administrators can write to (the
service runs with full rights over the PC):

```
cheflink-print-agent.exe pair -server https://THE-VENUES-CHEFLINK-ADDRESS -code 123456
cheflink-print-agent.exe install
cheflink-print-agent.exe start
```

To remove it: `cheflink-print-agent.exe uninstall`, then delete the folder.

## Commands

| Command | What it does |
| --- | --- |
| `pair -server URL -code CODE [-name NAME]` | Redeems a pairing code and saves the token. A running agent picks up the new pairing by itself |
| `run` | Fetches and prints until stopped. Logs to the terminal, or to `agent.log` as a service |
| `test-print -printer IP:PORT` | Prints two lines and cuts, without Cheflink |
| `test-print -mac MAC [-printer IP:PORT]` | The same, finding the printer by its MAC when no address is given or the address does not answer. `-printer :PORT` gives only a port |
| `install`, `start`, `stop`, `uninstall` | The Windows service. Administrator prompt only |
| `version` | Prints the version |

Every command takes `-dir FOLDER` for where the agent keeps its files. The
default is the folder the program is in.

| File | What it is |
| --- | --- |
| `config.json` | The Cheflink address and the agent's token. Treat it as a password |
| `state.json` | The chits printed in the last day and whether Cheflink has been told. It is what stops a chit printing twice |
| `agent.log` | The service's log. At 5 MB it becomes `agent.log.1` and a new one starts |

## A printer whose address changes

A router can hand the printer a new address at any time. The venue's owner
enters the printer's MAC in Cheflink and no address, and the agent handles
the rest by itself. The address on a chit is only where the printer was last
seen, and a new printer's first chit has none. If the printer is not there,
the agent asks the network which address has that MAC now, prints there, and
tells Cheflink the new address. The kitchen loses a few seconds once. The
agent also checks that the device it connected to is the printer, so an
address that now belongs to something else gets nothing written to it.

A printer with no MAC in Cheflink, which only Cheflink support can set up,
is printed to by address alone.

Limits:

- **Another network than the printer's.** A MAC is not visible across
  routers, so a PC on a guest network or behind a second router does not
  find the printer.
- **A Wi-Fi repeater that replaces MACs.** A printer behind one is not found
  by its MAC and fails the "is this the printer" check. Cheflink support
  sets the printer up in the admin with a fixed address and no MAC, so it
  prints by address alone.
- **A large network.** On a network of more than 254 addresses the agent
  asks only the 254 around its own.

## When things go wrong

| Situation | Behaviour |
| --- | --- |
| The internet or Cheflink is down | Retries, waiting 2 seconds doubling up to 30. Chits sent meanwhile print when the connection returns, if Cheflink still offers them |
| The printer is off or unreachable | Reports the chit failed and retries it every 5 seconds. With the MAC known, also looks for the printer every 30 seconds |
| The printer is out of paper | Usually invisible to the agent: the printer accepts the chit and prints it when paper is loaded |
| The PC restarts | The service starts again and reports anything it had printed but not reported |
| The venue revokes the PC | Stops fetching, logs it once, and resumes by itself when paired again |
| The chit's printer address is not on a private network | Refuses the chit and reports it failed |

A lost chit is worse than a duplicate, so in the rare case where the agent
cannot know whether a chit printed, it prints it again.

Not supported yet: reading the printer's status (paper out, cover open),
signed binaries, self-updating, and USB printers.

## Development

Needs Go 1.27 or later. The only dependency outside the standard library is
`golang.org/x/sys`.

```sh
make               # vet, test, and build for this machine and for Windows
make windows       # dist/cheflink-print-agent.exe
make linux-arm64   # for a Raspberry Pi, where a venue has no cashier PC
make release       # the release files, into dist/release
```

The Windows `.exe` builds from Linux or WSL; no Windows toolchain is needed.

To try the agent without Cheflink or a printer, run it against the fake
server, which includes a pretend printer:

```sh
make build fakeserver

# Terminal 1: a fake server and a pretend printer
dist/fakeserver -sink 127.0.0.1:9100

# Terminal 2: pair once, then run
dist/agent pair -dir /tmp/agent -server http://127.0.0.1:8080 -code 123456
dist/agent run -dir /tmp/agent
```

Press Enter in terminal 1 to queue a sample chit. To use a real printer
instead, start the fake server with `-printer 192.168.1.50:9100`. If the
accented letters at the end of the sample chit print wrong, try `-codepage`
with the values from the `ESC t` table in the printer's manual.

Pushing a version tag (`git tag v1.0.0 && git push origin v1.0.0`) runs the
tests and publishes a release
([.github/workflows/release.yml](.github/workflows/release.yml)).

| Path | |
| --- | --- |
| `cmd/agent` | The program: the commands and the Windows service wrapper |
| `internal/agent` | The loop, the HTTP client, the ledger, the printer connection and the MAC lookup, with their tests |
| `installer` | `install.cmd`, `uninstall.cmd` and the PowerShell script behind them |
| `cmd/fakeserver` | A fake server, a pretend printer and the sample chit. Development only |
| [docs/protocol.md](docs/protocol.md) | The requests the agent makes and the answers it expects |
