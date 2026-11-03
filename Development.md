# Development and building

The repository uses Stonecutter to generate the configured Minecraft version/loader projects. To build every configured target from the repository root:

```sh
./gradlew chiseledBuild
```

On Windows:

```powershell
.\gradlew.bat chiseledBuild
```

Build success verifies compilation and packaging for the configured targets; it does not replace dedicated-server runtime checks.

Report bugs or request features on the [GitHub issue tracker](https://github.com/Bikszxc/ChunkyIdle/issues).
