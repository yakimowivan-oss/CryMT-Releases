# CryMT — сборки и лаунчер / builds and launcher

Многопоточный рендер, DirectX 12, сглаживание на выбор (NVIDIA DLAA, AMD FSR, TAA, SMAA T2x) и глобальное освещение для **Crysis (2007)**, 64 бита, патч 1.2.1. Crysis Wars 1.5 — в тестовых сборках.
Multithreaded rendering, DirectX 12, anti-aliasing of your choice (NVIDIA DLAA, AMD FSR, TAA, SMAA T2x) and global illumination for **Crysis (2007)**, 64-bit, patch 1.2.1. Crysis Wars 1.5 in test builds.

**[Скачать последнюю сборку / Download the latest build](https://github.com/yakimowivan-oss/CryMT-Releases/releases/latest)** · [Все сборки, включая тестовые / All builds, test ones too](https://github.com/yakimowivan-oss/CryMT-Releases/releases) · [Исходники / Source](https://github.com/yakimowivan-oss/CryMT)

## Установка

1. Нужен Crysis 1.2.1, 64 бита (сборка 6156): Steam, GOG или диск с патчем 1.2.1. Crysis Wars 1.5 (сборка 6729) работает с тестовыми сборками начиная с v21.
2. Нужен [c1-launcher](https://github.com/ccomrade/c1-launcher/releases) как `Bin64\Crysis.exe`: GOG ставит v7 сам, подходит v7 или v8. Вылеты 64-битной игры из-за памяти выше 4 ГБ CryMT исправляет сам, если в c1-launcher этого исправления нет (оно есть только в v8).
3. Распакуйте `CryMT-v<N>.zip` в папку игры (туда, где `Bin64`).
4. Запустите `CryMT\CryMTLauncher.exe`, выберите режим и нажмите «Играть».

Режимы:
- **Ваниль** — игра как есть.
- **Только MT** — многопоточность, картинка не меняется. Подходит для модов со своими шейдерами.
- **MT + DX12** — наш рендер DirectX 12, картинка как в оригинале; сглаживание на выбор: DLAA (видеокарты RTX), FSR, TAA, SMAA T2x.
- **Полный** — то же + глобальное освещение, GTAO, контактные тени, отражения (SSR и кубкарта), объёмный туман, освещение дыма.

Режим совместимости с Windows Vista, который ставит установщик GOG, замедляет игру с CryMT: лаунчер его находит и предлагает снять.

Обновления лаунчер ставит сам из этого репозитория (вкладка «Обновления»; тестовые сборки — в канале «Тест»):
- перед установкой проверяет подпись списка файлов и SHA-256 каждого файла;
- заменённые файлы сохраняет для отката;
- `CryMT.ini` не перезаписывает (поменявшиеся значения CryMT по умолчанию поправляет один раз и сообщает об этом).

## Install

1. You need Crysis 1.2.1, 64-bit (build 6156): Steam, GOG or disc with patch 1.2.1. Crysis Wars 1.5 (build 6729) works with test builds from v21 on.
2. [c1-launcher](https://github.com/ccomrade/c1-launcher/releases) is needed as `Bin64\Crysis.exe` (GOG installs v7): v7 or v8. Only v8 fixes the 64-bit game's crashes with memory above 4 GB; with an older one CryMT applies its own fix.
3. Unpack `CryMT-v<N>.zip` into the game folder (where `Bin64` is).
4. Start `CryMT\CryMTLauncher.exe`, pick a mode and press Play.

Modes:
- **Vanilla**: the game as it is.
- **MT only**: multithreading, the picture unchanged. Fine for mods with their own shaders.
- **MT + DX12**: our DirectX 12 renderer, the picture as in the original; anti-aliasing of your choice: DLAA (RTX cards), FSR, TAA, SMAA T2x.
- **Full**: the same plus global illumination, GTAO, contact shadows, reflections (SSR and a cube map), volumetric fog, lit smoke.

The Windows Vista compatibility mode that GOG's installer sets slows the game down with CryMT: the launcher finds it and offers to remove it.

The launcher installs updates from this repository (Updates tab; test builds in the Test channel):
- before installing, it checks the signature of the file list and the SHA-256 of every file;
- it keeps the replaced files for rollback;
- it never overwrites `CryMT.ini` (defaults CryMT changed are fixed once, with a message).

## Uninstall / Удаление

Delete `Bin64\dbghelp.dll`, the `CryMT` folder and `Game\zzCryMT.pak`.
Удалите `Bin64\dbghelp.dll`, папку `CryMT` и `Game\zzCryMT.pak`.

## License / Лицензия

CryMT is GPL-3.0 ([source](https://github.com/yakimowivan-oss/CryMT)). Third-party components (NVIDIA Streamline and DLSS, AMD FidelityFX, Microsoft WebView2 Loader, SMAA, Bend Studio screen-space shadows) are listed with their licenses in `CryMT\licenses` inside the package.

Crysis is (c) Crytek. The package contains no game files; you need your own legal copy.
