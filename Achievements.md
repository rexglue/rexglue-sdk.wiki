ReXGlue provides a host-side achievement catalog, persistence layer, event API, default overlay, and unlock notification. Catalog state is independent from presentation, allowing a project to use the SDK UI, replace it, or expose achievements through title-native menus.

## Catalog Sources

`KernelState` assembles the live catalog during initialization:

1. read achievement records and localized strings from the executable title's XDBF;
2. replace the manager catalog with the extracted title achievements;
3. merge optional `[[achievements]]` records from `achievements.toml` in the metadata search path;
4. configure the per-title unlock file;
5. restore persisted unlock state.

Records with the same non-zero ID replace earlier metadata. This permits corrected labels, descriptions, icons, or scores without modifying the title XDBF.

## Achievement Metadata

`AchievementInfo` (`<rex/system/achievement_store.h>`) contains:

| Field | Meaning |
|-------|---------|
| `id` | Stable, non-zero achievement identifier |
| `label` | Display name |
| `description` | Description shown after unlock |
| `unachieved_description` | Description shown while locked |
| `icon_path` | Metadata-relative or embedded icon path |
| `image_id` | XDBF image-table identifier or metadata fallback ID |
| `gamerscore` | Score awarded by the achievement |
| `flags` | Title/XDBF metadata flags |

Recomp-authored achievements should use stable IDs outside the title's XDBF range. The SDK convention is `0x10000` and above.

An editable metadata file uses TOML array tables:

```toml
[[achievements]]
id = 65537
label = "An Additional Challenge"
description = "Complete the recomp-specific challenge."
unachieved_description = "???"
icon_path = "achievements/0x10001.png"
gamerscore = 25
flags = 0
```

## Manager API

`AchievementManager` (`<rex/system/achievement_manager.h>`) is the authoritative advanced API.

### Catalog

- `RegisterAchievement` adds or replaces one record.
- `RegisterAchievements` merges a span of records.
- `ReplaceAchievements` replaces the catalog.
- `LoadMetadataFile` merges editable TOML metadata.
- `ListAchievements` and `FindAchievement` return snapshots.

### Unlock State

- `UnlockAchievement` distinguishes newly unlocked, already unlocked, and unknown IDs.
- `IsUnlocked` and `GetUnlockTime` query the live state.
- `ShowAchievementNotification` publishes a presentation event without altering persistence.

Unlock and presentation are deliberately independent. The manager suppresses notification by default; callers may request `AchievementNotification::kShow` or publish the notification later at a title-appropriate moment.

### Events

The manager provides separate callback registries for:

- first-time unlock events;
- requested notification events.

Callbacks receive an `AchievementEvent` containing a metadata snapshot and the unlock FILETIME. Registration returns an opaque handle used by `UnregisterCallback`. Callback lists are snapshotted before invocation, so callbacks execute outside the manager lock.

## Hook Convenience API

`<rex/system/achievements.h>` provides null-safe free functions for ordinary recomp code:

```cpp
rex::system::RegisterAchievement(info);
rex::system::UnlockAchievement(id); // shows the toast by default
bool unlocked = rex::system::IsAchievementUnlocked(id);
```

These calls return failure rather than dereferencing a missing runtime or kernel. Register recomp-authored achievements after the XEX is loaded, ordinarily from `ReXApp::OnPostLoadXexImage()`, or defer registration until the runtime is known to exist.

## Persistence

Unlock state is stored under:

```text
<user_data_root>/achievements/<title-id>.toml
```

Each ID records a Windows FILETIME value: 100-nanosecond intervals since 1601-01-01. Saves use a temporary file followed by replacement. The loader also migrates the former integer-array format by assigning a migration-time timestamp.

An achievement ID is therefore persistent data. Reusing or renumbering an ID changes the semantic meaning of an existing user's save.

## Default Presentation

`ReXApp` supplies two independent ImGui surfaces:

| Surface | Default behavior |
|---------|------------------|
| Achievement overlay | F7 list with unlock count, gamerscore progress, locked/unlocked descriptions, and icons |
| Unlock notification | Bottom-right queued toast with icon, label, and gamerscore |

Icons resolve in this order:

1. `AchievementInfo::icon_path` in the metadata search path or embedded metadata;
2. `icons/<image_id>.png` metadata;
3. the title XDBF image table.

The renderer uploads decoded images through the active `ImmediateDrawer`, so the same UI works in SDK presenter and detached-renderer modes.

## Customization

`ReXApp::OnConfigureStyle` may adjust `ui::Style::achievements` and `ui::Style::toast`, including colors, padding, spacing, icon size, row rounding, and toast opacity.

For structural customization, override:

```cpp
std::unique_ptr<rex::ui::ImGuiDialog> CreateAchievementsOverlay() override;

std::unique_ptr<rex::ui::AchievementNotificationDialog>
CreateAchievementNotificationDialog() override;
```

Returning `nullptr` disables the corresponding surface. A custom notification implementation must provide the thread-safe `Push(const AchievementEvent&)` interface.

## Title-Native Integration

The manager contains no dependency on ImGui. A project may instead:

- query and sort the catalog for a title-native menu;
- convert XDBF or embedded icons into guest textures;
- register recomp-authored achievements from title-specific event hooks;
- suppress the SDK F7 overlay while retaining unlock notifications;
- mirror unlock state into another platform service through callbacks.

This permits a title-specific menu to replace list presentation while retaining the SDK catalog, persistence, callbacks, and notification path.

## Threading Notes

Unlocking is safe from guest hook threads. UI implementations must not issue ImGui calls directly from an achievement callback; enqueue data and render it on the UI/presentation thread. Always unregister callbacks before destroying the receiving object.
