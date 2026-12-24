# ViVeNT
Lightweight native Win32 GUI for Windows Feature Control management and early process RtlQueryFeatureConfiguration call logging via in-memory injection.

# FC

A GUI utility for managing Windows Feature Control configurations (similar to ViVeTool) and logging process calls to `RtlQueryFeatureConfiguration`.

## Technical Specifications
* **Executable size:** ~50 KB.
* **Dependencies:** None (native code without third-party libraries or runtimes).
* **Distribution:** Standalone `.exe` and an optional `FeatureInventory.txt` dictionary file (~290 KB).

## Source Code
All source files are available in the [rbmm/SC](https://github.com/rbmm/SC) repository and are provided primarily as a code demonstration:
* [FcLoad](https://github.com/rbmm/SC/tree/main/FcLoad) — Main GUI utility.
* [RtlFc](https://github.com/rbmm/SC/tree/main/RtlFc) — In-memory C++ shellcode for `RtlQueryFeatureConfiguration` hooking.

## Feature Inventory
To map numeric feature IDs to their symbolic names, the utility uses two sources in the following priority order:
1. **`FeatureInventory.txt` file:** If present in the same directory as the `.exe`, this file is used (required for Windows builds that lack the built-in registry inventory). Entry format: `ID: FeatureName` (e.g., `5869: Servicing_F001`).
2. **System resources (via Registry):** If the local file is absent, the utility reads paths to resource DLLs (e.g., `featurestaging-ext-*.dll`) from `HKLM\SYSTEM\CurrentControlSet\Control\FeatureManagement\FeatureInventory` and extracts the dictionary from them.

If neither source is available, the utility exits.

## Call Tracing (In-Memory Inject)
The utility supports launching target processes with an in-memory shellcode injection (written in C++ and executed strictly in memory without writing files to disk). The code gains control at thread startup prior to the `LdrpInitialize` call (by intercepting the call from `LdrInitializeThunk`), hooks `RtlQueryFeatureConfiguration`, and logs all queries, including calls occurring before `kernel32.dll` is loaded.

### Launch Parameters
* **No arguments:** Opens the main dialog window with `AppName`, `CmdLine`, and `WorkDir` fields (file selection is available via `Browse...`).
* **Command-line initialization:**
  ```text
  *apppath*[workdir]*[cmdline]
  ```
  The `workdir` and `cmdline` parameters are optional. Passed values automatically populate the corresponding UI fields.
* **Integrity Level:** Before launching the target process, the token integrity level can be selected — `LOW`, `MEDIUM`, or `HIGH`.

### Log Format
* **Output directory:** `%TEMP%` (for `MEDIUM`/`HIGH` tokens) or `%TEMP%\Low` (for `LOW` token).
* **Filename format:** `<process_name>.<PID_in_hex>.log` (e.g., `notepad.exe.219c.log`).
* **Entry structure:**
  ```text
  [YYYY-MM-DD HH:MM:SS] FC(<type> <ID>(<Feature_Name>) <State>)=<NTSTATUS>
  ```
  Example:
  ```text
  [2026-12-22 09:27:28] FC(0 54098532(UserModeMenus) DEF)=c0000225
  [2026-12-22 09:27:28] FC(0 61456009(PackagedComElevationSupport_v2) OFF)=0
  ```

## Configuration Management

### Feature Input Formats
The `Query` and `Set` dialogs support 3 input formats:
1. Symbolic name (without the `Feature_` prefix, e.g., `FixMicaAfterContrastTheme`).
2. Numeric ID (e.g., `55715118`).
3. Obfuscated ID with a `#` prefix (e.g., `#...`).

### UI Functions
* **`Query`** — Queries the current state, priority, and flags of a specific feature (`Runtime` or `Boot` mode).
* **`QueryAll`** — Dumps all current configurations via `RtlQueryAllFeatureConfigurations(RTL_FEATURE_CONFIGURATION_TYPE::Runtime)`.
* **`Set`** — Modifies the state (`ON`, `OFF`, `Default`) and priority (`0: ImageDefault` – `15: ImageOverride`, including `EKB`, `Persistent`, `Service`, `Dynamic`, `User`, `Security`, `UserPolicy`, `Test`, and reserved levels):
  * **`Runtime` mode (`Boot` unchecked):** Applies changes via `RtlSetFeatureConfigurations`. Protected configurations are checked via `RtlpIsImmutableFeatureConfigurationPriority` and rejected with an `ImmutableFeature` error.
  * **`Boot` mode (`Boot` checked):** Writes changes directly to the system registry (including the `WexpConfig` option), bypassing the `ImmutableFeature` check; takes effect after reboot.
  * Individual state reset (`Reset`) is supported.
* **`List`** — Displays the full list of features from the active source (`FeatureInventory.txt` or Registry) in `ID: FeatureName` format and copies the text to the clipboard.
* **`Modified`** — Lists all features modified through the utility in `ID(Name): New(Original) Original_Priority` format. Original values are stored in the registry and persist across utility restarts and OS reboots.
* **`Reset All`** — Reverts all configurations modified through the utility back to their original values stored in the registry (reverting a single selected feature is also supported).

