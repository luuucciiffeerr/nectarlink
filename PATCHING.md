# Carrying the chat route onto a new NectarLink

This fork is upstream plus one change: a local-API route that puts a chat note into a paired
phone's conversation. Everything else here is upstream's own tree.

The change is one commit and two files:

| File | What it does |
| --- | --- |
| `desktop/app/src/local_api.rs` | `POST /v1/chat` - validates the note, resolves the device like every other route, calls `Node::send_chat`, and answers only once the phone has kept it. `API_LEVEL` goes 2 to 3, with tests for the validation paths. |
| `docs/api.md` | The route, written down for the next person. |

`patches/nectarlink-chat-route.patch` in this repo is that diff on its own, so it can be
replayed onto a newer upstream without dragging this fork's history along.

## Why not just merge this branch?

Because a commit range from upstream is not the patch. Pull requests are squashed on arrival, so
the same change upstream carries a different id here: asking for "the commits this fork has and
upstream does not" returns thousands of commits whose content is already upstream. The patch
file is the patch.

## Onto a new upstream

```sh
git remote add upstream https://github.com/thtbee/nectarlink.git   # once
git fetch upstream --tags
git checkout -b chat-route upstream/main

git apply -3 patches/nectarlink-chat-route.patch
```

Two things usually need a hand:

* **the route table** - the line dispatching `("POST", "/v1/chat")` goes next to the other
  routes; if upstream has grown new ones, put it with them;
* **`API_LEVEL`** - take the *next* number upstream is using rather than literally 3, and keep
  `docs/api.md` in step.

## It has been tried against a newer upstream

The patch was written against upstream ``main`` at ``ee11e3c9`` and applied again, with
``git apply -3``, onto ``8a5c7c50`` - 65 commits later - cleanly, no conflicts. Two of the
helpers it leans on had moved meanwhile:

* ``target_device`` now returns ``Result<Option<DeviceId>, NoSuchDevice>`` rather than
  ``Option<&Device>``, and
* ``try_node`` yields an owned ``Node`` rather than an ``Arc<Node>``.

The call site the patch adds - ``let (Ok(Some(device)), Some(node)) = (target_device(..), try_node())``
- already matches both, which is why it still lands. Check that line first if a future rebase
does not.

Then the tests the patch brings:

```sh
cargo test -p nectarlink-desktop local_api
```

## Building it on Windows

The desktop app needs **Qt 6.12** (the CI pins `QT_VERSION: "6.12.0"`), the **MSVC x64**
toolchain and a current Rust. Two ways that work:

* let this fork's CI do it - a push runs upstream's own workflows in `.github/workflows/`, and
  their artifacts are the same build;
* build it locally with that toolchain, which is what produces `nectarlink-desktop.exe`.

## Putting it in place

The installed copy is the one everything else points at, so patch that one:

```powershell
Copy-Item "$env:ProgramFiles\Nectarlink\nectarlink-desktop.exe" `
          "$env:ProgramFiles\Nectarlink\nectarlink-desktop.exe.old" -Force
Copy-Item .\target\release\nectarlink-desktop.exe `
          "$env:ProgramFiles\Nectarlink\nectarlink-desktop.exe" -Force
```

Everything points there on purpose:

* the Start Menu shortcut the installer made;
* the taskbar pin;
* the panel's own **Open NectarLink**, whose search order is *the running process, the uninstall
  entry, the Start Menu shortcut, then the usual install folders*.

## Checking it took

* the panel's header reads `NectarLink: connected - agent <version>`;
* the chat card sends and the note appears on the phone;
* posting an empty body to the route answers **400**, not 404 - 404 means the route is missing
  and an older binary is running.

## Traps worth knowing

* **The database moves forward only.** A newer build migrates
  `%LOCALAPPDATA%\nectarlink\nectarlink.db`, and the older build then refuses to open it:
  *"storage error: the database was created by a newer NectarLink (schema N); please update"*.
  Swapping the exe back does not undo it - keep one build as the daily driver, or restore a
  matching backup.
* **Run the installed copy, not a copy in a folder.** `desktop/app/src/startup.rs` decides
  *start with Windows* from the recorded choice, falling back to **whether the running exe is
  installed**. Started from a folder, the app removes the `Nectarlink` Run entry; started from
  `Program Files`, it puts it back. A throwaway copy quietly turns autostart off.
* **Windows 11 will not pin for you.** The shell no longer offers a programmatic *Pin to
  taskbar* verb. A pin is a shortcut in
  `%APPDATA%\Microsoft\Internet Explorer\Quick Launch\User Pinned\TaskBar`, and the shell has
  to restart before the Taskband blob picks it up.
* **An official update is not this patch.** Upstream's local API is still level 2 with no
  `/v1/chat`, so installing a newer official build replaces this route with nothing, and a panel
  that sends chat notes goes back to not being able to.
