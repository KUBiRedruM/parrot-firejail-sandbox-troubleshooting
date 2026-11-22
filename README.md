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
