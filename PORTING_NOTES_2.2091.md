# GMD-API — Порт на GD 2.2091 / Geode 6.2.0 (v1.6.0)

**Статус:** исходники обновлены под Geode 6.2.0 / C++23. Бинарный `.geode` в 4 ГБ Linux-контейнере не собирался (правило проекта) — соберите через GitHub Actions (`.github/workflows/build.yml`) или на Windows с MSVC.

## Что изменено
- `mod.json`: `geode: "6.2.0"`, `gd: "2.2091"`, `version: "1.6.0"` (без UTF-8 BOM).
- `include/GMD.hpp`: подключён `<asp/fs/Path.hpp>`, все `std::filesystem::path` заменены на `asp::fs::Path`.
- `src/GMD.cpp`: `extensionWithoutDot()` использует `path.extension()` без точки (`std::optional<std::string_view>`), заменены `exists`/`rename`/`replaceFilename`/`stem`/`filename`, обработчики `.mapErr(...)` переведены на `auto const& err` (совместимо с `geode::utils::file::FileError`).
- `src/Lists.cpp`: `asp::fs::Path` и `.mapErr([this](auto const& err) ...)`.
- `.github/workflows/build.yml`: сборка под `Win64`, `sdk: 6.2.0`, `cli: 4.0.0`.
