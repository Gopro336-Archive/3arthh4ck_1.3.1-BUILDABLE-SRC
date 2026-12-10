# 3arthh4ck 1.3.1 — Repository Archive

Historical archive reconstructing the evolution of `gopro336`'s `3arthh4ck_1.3.1-BUILDABLE-SRC` repository across its five distinct stages, preserved from surviving community forks.

> **Note:** The default `main` branch holds a clean snapshot of **`v4`** (the last complete, buildable state before the repository was wiped). Each original stage with its full commit history is preserved in its respective branch (`v1`–`v5`).

---

## Repository Timeline

* **Stage 1 — [`v1`](../../tree/v1)** · *Initial Source Dump*
  │ Uploaded only the raw `src` directory without build scripts or dependencies.
  │
* **Stage 2 — [`v2`](../../tree/v2)** · *First Binary Release*
  │ Added the initial compiled `.jar` binary in GitHub Releases alongside the source files.
  │
* **Stage 3 — [`v3`](../../tree/v3)** · *Buildable Gradle Setup*
  │ Restructured the repository into a fully buildable Gradle workspace (`build.gradle`, Gradle wrapper, and dependencies).
  │
* **Stage 4 — [`v4`](../../tree/v4)** · *Code Updates & Plugin Linking* *(Current `main`)*
  │ Pushed codebase updates and improved plugin linking support for the client.
  │
* **Stage 5 — [`v5`](../../tree/v5)** · *Repository Wiped & Upstream Redirect*
  Removed all source files and Gradle build configuration, replacing the repository contents with a redirect link to the original author's main account after the official release went public.

# Phobos/3arthh4ck 1.3.1 BUILDABLE-SRC

Not a reconstructed src this time, rather the real one.
Released by ohare, but contained errors. I have fixed these errors and this src is now fully buildable (make issue if you have errors)

Windows: setupdecompworkspace, gradlew build

Macos/Linux: ./setupdecompworkspace, ./gradlew build

I can confirm this SRC and release are clean


# Plugins

3arthh4ck has a built-in plugin system:

[3arthh4ck-Plugin-Example](https://github.com/Gopro336/3arthh4ck-Plugin)

[ShaderESP-Plugin](https://github.com/Gopro336/3arthh4ck-ShaderESP-Plugin)
