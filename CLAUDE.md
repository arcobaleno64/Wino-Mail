# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> A detailed companion guide lives in [`AGENTS.md`](./AGENTS.md). This file is the canonical, current summary; `AGENTS.md` has additional examples and rationale. Note that `CONTRIBUTING.md` is **out of date** (it still describes the deprecated UWP / WinUI 2 / .NET 8 / Quill setup) — prefer the guidance here when they conflict.

## Project Overview

Wino Mail is a native Windows mail (and emerging calendar/contacts) client for Windows 10 1809+ and Windows 11. The codebase has **migrated from UWP to WinUI 3** — the active UI project is **`Wino.Mail.WinUI`**. Calendar support is in progress (`Wino.Calendar.ViewModels`).

## Build, Test, and Run

- **Solution:** `WinoMail.slnx` (Visual Studio 2022+, the new XML `.slnx` format).
- **Startup project:** `Wino.Mail.WinUI`.
- **Prerequisites:** .NET SDK 10+, VS 2022+ with the ".NET desktop development" workload.
- **Platforms:** `x86`, `x64`, `arm64` (no `AnyCPU`). `LangVersion` is `preview` and projects are AOT-compatible.

```bash
# Restore + build the WinUI app (Debug x64). After the first restore, prefer --no-restore.
dotnet restore Wino.Mail.WinUI/Wino.Mail.WinUI.csproj --configfile nuget.config -p:Platform=x64 -p:RuntimeIdentifier=win-x64 \
  && dotnet build Wino.Mail.WinUI/Wino.Mail.WinUI.csproj -c Debug --no-restore /p:Platform=x64 /p:RuntimeIdentifier=win-x64 /p:GenerateAppxPackageOnBuild=false /p:AppxPackageSigningEnabled=false

# Diagnostic build — use when a plain build only reports "XamlCompiler.exe exited with code 1".
# Inspect terminal output + winui-build.log for real WMC/WMC1121/binding diagnostics before guessing.
dotnet build Wino.Mail.WinUI/Wino.Mail.WinUI.csproj -c Debug --no-restore /p:Platform=x64 /p:RuntimeIdentifier=win-x64 /p:GenerateAppxPackageOnBuild=false /p:AppxPackageSigningEnabled=false "/flp:logfile=winui-build.log;verbosity=diagnostic" /bl:winui-build.binlog
```

Building the WinUI app requires a Windows host. CI (`.github/workflows/beta-release.yml`) builds on `windows-latest` with .NET `10.0.x`.

### Tests

Two xUnit test projects (xUnit + FluentAssertions; `Wino.Core.Tests` also uses Moq):

```bash
# Core/services/synchronizer/calendar logic tests
dotnet test Wino.Core.Tests/Wino.Core.Tests.csproj -c Debug /p:Platform=x64

# ViewModel-level tests
dotnet test Wino.Mail.ViewModels.Tests/Wino.Mail.ViewModels.Tests.csproj -c Debug /p:Platform=x64

# Run a single test
dotnet test Wino.Core.Tests/Wino.Core.Tests.csproj -c Debug /p:Platform=x64 --filter "FullyQualifiedName~CalendarRangeResolverTests"
```

UI / WebView2 behavior is not covered by automated tests and needs manual verification.

## Architecture

### Project layout (NuGet via central package management — `Directory.Packages.props`)

```
Wino.Core.Domain       Entities, interfaces, enums, translations (shared contracts; no WinRT)
Wino.Core              Synchronization engine, request processing, change processors
Wino.Services          Database, mail, folder, account, preferences, state services
Wino.Authentication    OAuth2 authenticators (Outlook, Gmail)
Wino.Messages          Pub-sub message definitions (assembly: Wino.Messaging)
Wino.Mail.ViewModels   Mail-specific ViewModels
Wino.Core.ViewModels   Shared ViewModels (settings, personalization)
Wino.Calendar.ViewModels  Calendar ViewModels (in progress)
Wino.SourceGenerators  Roslyn generators (e.g. Translator generation from resources.json)
Wino.Mail.WinUI        Active WinUI 3 UI project — work here for UI
```

### Mail synchronization flow

1. **WinoRequestDelegator** validates and delegates user actions (mark read, delete, move).
2. **WinoRequestProcessor** batches requests via **RequestComparer** and queues them per account.
3. **Synchronizers** execute batched operations:
   - `OutlookSynchronizer` — Microsoft Graph SDK (Office 365)
   - `GmailSynchronizer` — Gmail API
   - `ImapSynchronizer` — MimeKit/MailKit (IMAP/SMTP)
4. **ChangeProcessors** apply results to the local SQLite database.
5. DB changes raise **Messenger** events (`MailAddedMessage`, `MailUpdatedMessage`, …) that ViewModels react to.

**Queue-based sync:** initial sync queues mail IDs (MailItemQueue table) and downloads metadata only; MIME content is fetched on-demand when a mail is opened. Check `MailItemFolder.IsInitialSyncCompleted` for sync state.

### Storage

- **SQLite** database in the publisher cache folder (shared with future Wino Calendar) — not app local storage.
- **EML files** in app local storage, referenced by `MailCopy.FileId`; paths resolved via `MimeFileService.GetMimeMessagePath()`. The DB stores only minimal extracted data, not full MIME.
- Cached user settings in **PreferencesService**; transient runtime UI state in **StatePersistenceService**.

### Dependency injection

- `RegisterCoreServices()` in `Wino.Core/CoreContainerSetup.cs`
- `RegisterSharedServices()` in `Wino.Services/ServicesContainerSetup.cs`
- ViewModels registered in `App.xaml.cs` (`RegisterViewModels()`)

### WebView2 mail rendering

`reader.html` renders mails; `editor.html` composes (Jodit editor). Virtual host mapping `https://wino.mail/reader.html`; JS interop via `ExecuteScriptFunctionAsync()`. JS assets live under `Wino.Mail.WinUI/JS/`.

## Key Conventions

### MVVM with source generators (CommunityToolkit.Mvvm)

- `[ObservableProperty]` requires a **`public partial`** property — private fields do **not** work:
  ```csharp
  [ObservableProperty]
  public partial string SearchQuery { get; set; } = string.Empty;   // correct
  ```
- Use `[RelayCommand]`; prefer the command's `CanExecute` (with `[NotifyCanExecuteChangedFor]`) over binding `Button.IsEnabled`.
- ViewModels inherit `MailBaseViewModel` (mail) or `CoreBaseViewModel` (shared).
- For WinUI dependency properties, use `[GeneratedDependencyProperty]`, not manual `DependencyProperty.Register(...)`.

### Messenger (pub-sub)

- Register handlers in `RegisterRecipients()`, unregister in `UnregisterRecipients()` (forgetting causes leaks).
- Send via `WeakReferenceMessenger.Default.Send(new MessageType(...))`.
- **Receive handlers run on a background thread by default.** Marshal UI-bound state changes, observable-collection mutations, navigation, and UI-affine WinRT APIs (JumpList, AppWindow/taskbar, windows) through `ExecuteUIThread(...)` / `DispatcherQueue.TryEnqueue(...)`. The same applies after any `ConfigureAwait(false)`.

### Data binding — no converters

- **Never** create `IValueConverter` classes. WinUI 3 auto-converts `bool`→`Visibility`: `Visibility="{x:Bind IsVisible, Mode=OneWay}"`.
- For complex conversions use static `XamlHelpers` methods (`xmlns:helpers="using:Wino.Helpers"`), e.g. `ReverseBoolToVisibilityConverter`, `DoubleToGridLength` (for `RowDefinition.Height`/`ColumnDefinition.Width`); add new methods there rather than converters.
- For `ComboBox`, use a typed `ItemTemplate` + explicit `SelectedItem` binding — not `DisplayMemberPath`/`SelectedValuePath`.

### XAML vs code-behind

- Declare all controls, templates, flyouts, and visual composition in `.xaml`; keep `.xaml.cs` to event handling and view glue. Never build XAML-backed controls from `.cs`.
- Wire framework/input events (`Loaded`, `Unloaded`, `SizeChanged`, `PointerEntered`, …) in XAML markup, not via `+=` in constructors.
- Any `UIElement` using `x:Load` must have an `x:Name`.

### Localization

- Add English strings **only** to `Wino.Core.Domain/Translations/en_US/resources.json`. Source generators produce `Translator` properties on build.
- Reference `Translator.{PropertyName}` in code/XAML. In XAML, bind with **`Mode=OneTime`** (`Translator` does not implement `INotifyPropertyChanged`).
- Never hardcode user-facing strings. Never edit non-`en_US` resource files (Crowdin-managed).

### Layering

- ViewModels handle UI interaction/state only; delegate business logic to services. Account work → `WinoAccountProfileService`; preferences import/export/apply → `PreferencesService`; auth/token/account API calls → the relevant authenticator/service — not ViewModels.

### Code style

- Avoid introducing new NuGet packages; reuse existing libraries (MimeKit, MailKit, Microsoft Graph, Gmail API).
- `var` where the type is obvious; string interpolation over `string.Format`; wrap async ops in try-catch; log via `IWinoLogger` without surfacing technical detail to users.
