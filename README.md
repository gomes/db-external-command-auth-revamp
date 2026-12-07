# External Command Database Auth

Fork of [liff/db-external-command-auth](https://github.com/liff/db-external-command-auth) updated for IntelliJ Platform 2026.3+.
It uses its own plugin id (`com.github.gomes.externalcommanddatabaseauth`) and auth provider id (`external-command-database-auth`),
so it can be installed side by side with the original plugin.

<!-- Plugin description -->
![External Command authentication in the data source settings](https://raw.githubusercontent.com/gomes/external-command-database-auth/main/docs/example.png)

Get database credentials from an external command instead of storing them in the IDE.

Pick **External Command** as the data source's *Authentication* and type a shell command in the **Command** field.
Every time the IDE connects, it runs the command and reads the username and password from its output. This works with
secret managers, password stores and short-lived cloud tokens (AWS RDS IAM, Cloud SQL IAM, Vault dynamic credentials).

### Output formats

**1. Vault-style JSON.** Extra fields are ignored:

```json
{
  "data": {
    "username": "app_user",
    "password": "s3cr3t"
  }
}
```

**2. Two lines: password first, then username.** A `username:` prefix on the second line is optional
(the same layout `pass` uses):

```
s3cr3t
username: app_user
```

### Examples

HashiCorp Vault, dynamic database credentials:

```sh
vault read -format=json database/creds/readonly
```

[pass](https://www.passwordstore.org/), with the username on the second line of the entry:

```sh
pass show databases/prod
```

1Password CLI:

```sh
printf '%s\n%s\n' "$(op read 'op://Work/Prod DB/password')" "$(op read 'op://Work/Prod DB/username')"
```

macOS Keychain:

```sh
printf '%s\n%s\n' "$(security find-generic-password -s prod-db -a app_user -w)" app_user
```

AWS RDS / Aurora IAM authentication (the token is valid for 15 minutes; enable SSL on the connection):

```sh
printf '%s\n%s\n' "$(aws rds generate-db-auth-token --hostname mydb.abc123.us-east-1.rds.amazonaws.com --port 5432 --region us-east-1 --username app_user)" app_user
```

Google Cloud SQL IAM database authentication (PostgreSQL):

```sh
printf '%s\n%s\n' "$(gcloud sql generate-login-token)" you@example.com
```

Any JSON, reshaped with `jq`:

```sh
my-secret-tool get prod-db --json | jq '{data: {username: .user, password: .pass}}'
```

### Notes

- The command runs with `sh -c` on macOS and Linux and with `cmd.exe /c` on Windows, in the project's root directory
  when it can be resolved.
- An IDE started from the Dock or Toolbox may not have your shell's `PATH`. If a tool is not found, use its full path,
  for example `/opt/homebrew/bin/aws`.
- If the command exits with a non-zero status, its error output is shown as the connection error.

This plugin is a fork of [db-external-command-auth](https://github.com/liff/db-external-command-auth) by Olli Helenius,
which had not been updated for the 2026.3 IDEs and no longer showed the Command field there.
<!-- Plugin description end -->

## Installation

- Manually:

  Build with `./gradlew buildPlugin` (the zip lands in `build/distributions/`) and install it using
  <kbd>Settings/Preferences</kbd> > <kbd>Plugins</kbd> > <kbd>⚙️</kbd> > <kbd>Install plugin from disk...</kbd>


---
Plugin based on the [IntelliJ Platform Plugin Template][template].

[template]: https://github.com/JetBrains/intellij-platform-plugin-template
[docs:plugin-description]: https://plugins.jetbrains.com/docs/intellij/plugin-user-experience.html#plugin-description-and-presentation
