# Permissions

OmniSign registers two permission nodes via NeoForge's `PermissionAPI`, so a server running a permissions plugin can grant fine-grained access without full operator status:

- **`omnisign.edit`** — edit sign text and use any `/sign` configuration command. Defaults to operator (permission level 2+).
- **`omnisign.trigger`** — right-click to trigger a command/menu/Discord sign. Defaults to everyone.

These interact with the `opOnlyEditing` and `requireOpToTrigger` options in [Configuration](Configuration).
