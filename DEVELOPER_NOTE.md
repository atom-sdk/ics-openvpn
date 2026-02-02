# Developer Notes – Forked ics-openvpn

This [repository](https://github.com/atom-sdk/ics-openvpn) is a fork of the official **[ics-openvpn](https://github.com/schwabe/ics-openvpn)** project.  
The purpose of this fork is to introduce required enhancements while keeping the codebase as close as possible to upstream for easier maintenance and rebasing.

---

## Summary of Changes

The following updates have been applied on top of the upstream ics-openvpn codebase:

### XOR Patch Support
- Applied [Tunnelblick's](https://tunnelblick.net/cOpenvpn_xorpatch.html) XOR patches to support obfuscation - [Github](https://github.com/clayface/openvpn_xorpatch/blob/master/openvpn_xor.patch).
- This enhancement is required for compatibility with specific VPN configurations that rely on XOR-based traffic obfuscation.
- Changes are intentionally minimal and scoped only to required components.

### 16KB Memory Page Size Support
- Added support for **16KB memory page size**.

---

## Fork Maintenance Strategy

To ensure long-term maintainability and clean synchronization with upstream, the following workflow **must be followed**:

**Pull latest changes or Clone**
   ```bash
   git clone https://github.com/atom-sdk/ics-openvpn
   git checkout master
   git checkout -b <branch-name>
   ```

When the required changes has been completed, push and create PR and merge into master.

### Upstream Compatibility Guidelines

- Do not reformat or refactor upstream code unless strictly necessary.
- Avoid changing public APIs without strong justification.
- Any upstream conflict resolution should prefer upstream behavior unless it breaks required functionality.
- Rebase regularly when upstream updates are pulled.