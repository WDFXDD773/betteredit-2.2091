# BetterEdit -> Geode v6.1.0 / Geometry Dash 2.2091 (WIP port)

Estado: **sin compilar** (no hay SDK de Geode en el entorno donde se hizo). Los cambios siguen la guia oficial
https://docs.geode-sdk.org/tutorials/migrate-v6/

## Cambios hechos
- `mod.json`: `geode` 5.6.1 -> 6.1.0, `gd` 2.2081 -> 2.2091 (win/mac/android/ios).
- `gd::string` / `gd::unordered_map` -> `std::string` / `std::unordered_map`
  (CopyParticleString, HSVPreview, ImprovedScaleAndRotate).
- Filesystem (`std::filesystem::path` -> `asp::fs::Path`): Backup.hpp/.cpp, QuickSave.cpp, Pro.hpp.
  Donde no hay API documentada equivalente se usa el puente `toStdPath()` (`<asp/fs/std.hpp>`).
- `geode::TextInput` fue reescrito y ya no envuelve `CCTextInputNode` (se quito `getInputNode()` y `setDelegate()`).
  - Nuevo `src/utils/NativeTextInput.hpp/.cpp`: port minimo del TextInput de v5 que si crea un `CCTextInputNode` real.
    Lo usan EditMixedValues, ImprovedScaleAndRotate, TypeInZLayer / EditableBMLabelProxy (los que sustituyen inputs de GD).
  - Popups puramente Geode: `setTextAlign(TextInputAlign::Left)` -> `setAlignment(Label::Alignment::Left)`, `defocus()` -> `unfocus()`.
- `cocos::switchToScene(layer)` -> `switchToScene(layer, true)` (v6 usa pushScene por defecto; antes era replaceScene).

## Pendiente / a verificar al compilar
1. Versiones de dependencias en `mod.json` (`geode.node-ids`, `hjfod.gmd-api`, `cvolton.level-id-api`,
   `alphalaneous.editortab_api`): deben ser las compatibles con Geode 6 / 2.2091.
2. `gmd::importGmdAsLevel` / `gmd::exportLevelAsGmd` reciben ahora (probablemente) `asp::fs::Path` segun la version nueva de gmd-api.
3. Bindings de GD 2.209: puede haber miembros/firmas renombradas (EditorUI, SetGroupIDLayer, CustomizeObjectLayer,
   `EditorUI::scrollWheel` en FixMouseControls.cpp, `CCKeyboardDispatcher`).
4. `NativeTextInput`: confirmar firma de `CCTextInputNode::create(...)` y `onClickTrackNode(bool)` en 2.209.
5. Keybinds: se mantiene `KeybindSettingPressedEventV3`; en v6 las keybinds se integran con las de RobTop
   (los ajustes `"type": "keybind"` necesitan `category`, ya lo tienen).
6. Includes: v6 redujo includes transitivos; si falta algun tipo, anadir el `#include` correspondiente.
