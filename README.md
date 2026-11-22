<div align="center">

# ***<u>Firejail & Linux Sandbox Namespace Troubleshooting</u>***

**OS:** Parrot OS / Debian **|** **Focus:** *Application Sandboxing & Namespaces* **|** **Maintainer:** KUBiRedruM

> ***"<u>Security isolation protects the host—until you forget which namespace you're standing in.</u>"*** — *KUBiRedruM*

<u>A practical troubleshooting guide for diagnosing invisible files, child-process sandbox inheritance, and isolated home directories under Firejail on Parrot OS.</u>

</div>

---

<div align="center">

## ***<u>1. The Symptom: "Saved" Files Missing From `/home`</u>***

</div>

* **What Happens:** You download a file in Firefox, open it directly in an external editor (such as **AbiWord**, **LibreOffice**, or **Pluma**), edit it, and save it to `/home/<user>/Documents`.
* **The Trap:** When you search `/home/<user>/Documents` in a normal terminal (`ls`, `find ~`) or open your desktop file manager, the modified file does not exist anywhere on disk.
* **The Root Cause:** On Parrot OS, Firefox is wrapped in **Firejail** by default. Any application launched directly from Firefox **inherits Firefox's isolated Linux mount namespace**, writing to a private virtual overlay of `/home/<user>/Documents` that is invisible to unsandboxed host processes.

---

<div align="center">

## ***<u>2. Recovery Procedure: Rescuing Trapped Overlay Files</u>***

</div>

1. **Re-enter the Exact Sandbox Namespace:** Open the original downloaded file from Firefox's Downloads menu again so the helper application spawns inside the same Firejail mount namespace.
2. **Use the Sandboxed App's Internal File Dialog:** Inside that helper application, click **File → Open** and browse to `/home/<user>/Documents`—the trapped files inside the virtual overlay will appear immediately.
3. **Bridge to the Host:** Copy the contents to the clipboard (`Ctrl + A`, `Ctrl + C`) or paste into a terminal/editor launched directly from your desktop menu (outside Firefox) so it writes to the real host filesystem.

---

<div align="center">

## ***<u>3. Diagnostic & Inspection Commands</u>***

</div>

```bash
# List all active Firejail sandboxes and their host PIDs
firejail --list

# Inspect active filesystem whitelist and private-directory rules for Firefox
grep -E "whitelist|private" /etc/firejail/firefox*.profile 2>/dev/null

# Verify whether a running process is executing inside a Firejail sandbox
ps aux | grep -i firejail

# Launch an application explicitly outside Firejail when direct host filesystem access is needed
firejail --noprofile <application>
```

---

<div align="center">

## ***<u>4. Best Practices for Hardened Desktop Workflows</u>***

</div>

* ***<u>Save Before Opening</u>:*** Always click **Save File** to `~/Downloads` first, then open the file from a standalone terminal or menu-launched editor rather than spawning editors as child processes of a sandboxed browser.
* ***<u>Respect Sandbox Boundaries</u>:*** Keep Firejail enabled for browsers and untrusted document viewers—use `--noprofile` only temporarily when intentionally bridging files to your host directories.

---

<div align="center">

## ***<u>5. Permanent Fix: Whitelisting Folders via `firefox.local`</u>***

</div>

Instead of running `--noprofile`, create a user-level override in `~/.config/firejail/firefox.local` so Firefox and its child processes can read and write directly to specific host folders while keeping `~/.ssh`, `~/.gnupg`, and system directories isolated:

```bash
mkdir -p ~/.config/firejail

cat << 'EOF' > ~/.config/firejail/firefox.local
# Allow Firefox and child processes (like AbiWord/editors) to access real ~/Documents
whitelist \${HOME}/Documents
noblacklist \${HOME}/Documents
EOF
```

* ***<u>Restart Required</u>:*** Completely close all running Firefox instances and relaunch so Firejail loads the updated mount namespace.
* ***<u>Verify Profile Load</u>:*** Run `firejail --debug --profile=/etc/firejail/firefox.profile true 2>&1 | grep -i "firefox.local"` in a terminal to confirm your override is active.
* ***<u>Principle of Least Privilege</u>:*** Never whitelist the entire `${HOME}` directory—expose only dedicated working folders like `${HOME}/Documents` or `${HOME}/Downloads`.
