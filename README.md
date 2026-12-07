# db-external-command-auth-revamp

Fork of [liff/db-external-command-auth](https://github.com/liff/db-external-command-auth) updated for IntelliJ Platform 2026.3+.
It uses its own plugin id (`com.github.gomes.dbexternalcommandauthrevamp`) and auth provider id (`external-command-revamp`),
so it can be installed side by side with the original plugin.

<!-- Plugin description -->
Use an external command to acquire database connection credentials.

Executes an external command and extracts database and username from its output. The command is executed in the
project’s root directory, if that can be resolved.

The plugin will first attempt to extract the information from output from a [Vault](https://www.vaultproject.io/)-like JSON with the following format:

```json
{
  "data": {
    "username": "username",
    "password": "password"
  }
}  
```

Any extra fields are ignored.

If JSON parsing fails, the output is expected to be password and username separated by a newline:

```
password
username
```

The prefix `username:` is removed from the username, so the following also works:

```
password
Username: username
```
<!-- Plugin description end -->

## Installation

- Manually:

  Build with `./gradlew buildPlugin` (the zip lands in `build/distributions/`) and install it using
  <kbd>Settings/Preferences</kbd> > <kbd>Plugins</kbd> > <kbd>⚙️</kbd> > <kbd>Install plugin from disk...</kbd>


---
Plugin based on the [IntelliJ Platform Plugin Template][template].

[template]: https://github.com/JetBrains/intellij-platform-plugin-template
[docs:plugin-description]: https://plugins.jetbrains.com/docs/intellij/plugin-user-experience.html#plugin-description-and-presentation
