# Metro Redux Tools

**Fork:** [carvaldo/Metro-Redux-Tools](https://github.com/carvaldo/Metro-Redux-Tools) · upstream: [zerlkung/Metro-Redux-Tools](https://github.com/zerlkung/Metro-Redux-Tools)

### Português

Ferramentas de mod para **Metro 2033 Redux** e **Metro Last Light Redux** (PC / PS4) — parser VFX/VFS0/UPK, editor de localização `.lng`, conversor de texturas e construtor de mods.

### English

Mod tools for **Metro 2033 Redux** & **Metro Last Light Redux** (PC / PS4) — VFX/VFS0/UPK parser, .lng localization editor, texture converter, mod builder.

### ไทย

เครื่องมือ mod สำหรับ **Metro 2033 Redux** & **Metro Last Light Redux** (PC / PS4) — ตัวแยกไฟล์ VFX/VFS0/UPK, ตัวแก้ไขไฟล์ .lng, ตัวแปลง texture, ตัวสร้าง mod

---

## O que foi feito neste fork

### Português

Este fork adapta e corrige a ferramenta para uso real em **Linux** com a build nativa do Steam (**Steam Linux Runtime 1.0 / scout**), além de corrigir crashes do Mod Builder.

#### Correções

| Problema | Correção |
|----------|----------|
| Crash ao rolar o mouse (CustomTkinter + diálogos Tk) — `event.widget` como `str` | Frame scrollável seguro + handler de exceção com assinatura correta |
| `ValueError` no Build Mod (`path_to_entry` com unpack errado) | Mapa `{rel: idx}` corrigido |
| `content.vfx` patcheado fazia o jogo crashar em `vfs::package_registry::load_tree` | Writer passa a preservar a tabela final (`tail_raw`) depois do dir2 |
| Crash em `LZ4_decompress_fast_withPrefix64k` ao carregar o mod | VFS0 de mod grava ficheiros em modo raw (`comp == decomp`), como a maioria dos ficheiros vanilla |
| Rebuild sobre VFX já patcheado duplicava `content_mod.vfs0` | Reutiliza o slot do arquivo com o mesmo nome |
| `.lng` compilado com tabela de glifos errada (`NORMAL`→`NOMRAL`) | Import/Build Mod usam a tabela vanilla da instalação Steam |

#### Linux / Steam Linux Runtime 1.0

| Recurso | Descrição |
|---------|-----------|
| **Steam games** | Descobre instalações em `steamapps/common` (2033 / Last Light) |
| **Detecção de runtime** | Distingue install **nativo** (SLR 1.0) de **Proton** / depot Windows |
| **Install to game** | Copia `content_mod.vfs0` + `content.vfx` para a pasta Steam, com backup `content.vfx.vanilla.bak` |
| **Fontes** | Fallback para DejaVu/Noto quando Verdana/Consolas não existem |

**Como jogar o mod no Linux nativo**

1. Steam → propriedades do jogo → **Compatibility** → **Steam Linux Runtime 1.0 (scout)** (não force Proton).
2. Na ferramenta: **Steam games** → abrir o install → Build Mod → **Install to game**.
3. Os ficheiros ficam em `…/steamapps/common/Metro Last Light Redux/` (ou 2033).

**Copiar o mod para outra instalação**

Basta colocar na **raiz** da pasta do jogo:

- `content_mod.vfs0`
- `content.vfx` (o patcheado que referencia esse VFS0)

Funciona quando o destino é o **mesmo título**, a **mesma versão/depot** e o **mesmo runtime** (ex.: Last Light Redux nativo Linux ↔ outra máquina igual). Antes de sobrescrever, guarde o `content.vfx` original dessa pasta (ou use *Verify integrity*). Não misture 2033 com Last Light, nem build nativa com Proton/Windows.

#### Uso de IA

Parte das alterações deste fork (diagnóstico de crashes, correções de VFX/VFS0, suporte Steam Linux Runtime e documentação) foi desenvolvida **com assistência de inteligência artificial** (Cursor / Composer), sempre revisto e validado em máquina real com a build nativa do Metro Last Light Redux.

### English

This fork hardens the tool for **native Linux Steam** installs (**Steam Linux Runtime 1.0 / scout**) and fixes Mod Builder crashes.

#### Fixes

| Issue | Fix |
|-------|-----|
| Mouse-wheel crash (CustomTkinter + Tk dialogs) — `event.widget` as `str` | Safe scrollable frame + correct exception-handler signature |
| `ValueError` in Build Mod (`path_to_entry` unpack) | Correct `{rel: idx}` map |
| Patched `content.vfx` crashed in `vfs::package_registry::load_tree` | Writer preserves the trailing table (`tail_raw`) after dir2 |
| Crash in `LZ4_decompress_fast_withPrefix64k` when loading the mod | Mod VFS0 stores files as raw (`comp == decomp`), like most vanilla files |
| Rebuild on an already-patched VFX duplicated `content_mod.vfs0` | Reuses the archive slot with the same name |
| `.lng` built with the wrong glyph table (`NORMAL`→`NOMRAL`) | Import/Build Mod use the Steam install’s vanilla table |

#### Linux / Steam Linux Runtime 1.0

| Feature | Description |
|---------|-------------|
| **Steam games** | Discovers installs under `steamapps/common` (2033 / Last Light) |
| **Runtime detection** | Distinguishes **native** (SLR 1.0) from **Proton** / Windows depot |
| **Install to game** | Copies `content_mod.vfs0` + `content.vfx` into the Steam folder, with `content.vfx.vanilla.bak` backup |
| **Fonts** | Falls back to DejaVu/Noto when Verdana/Consolas are missing |

**Playing the mod on native Linux**

1. Steam → game properties → **Compatibility** → **Steam Linux Runtime 1.0 (scout)** (do not force Proton).
2. In the tool: **Steam games** → open the install → Build Mod → **Install to game**.
3. Files live under `…/steamapps/common/Metro Last Light Redux/` (or 2033).

**Copying the mod to another install**

Drop these two files into the **game root**:

- `content_mod.vfs0`
- `content.vfx` (the patched one that points at that VFS0)

This works when the target is the **same title**, **same version/depot**, and **same runtime** (e.g. native Linux Last Light Redux ↔ another identical machine). Back up that folder’s original `content.vfx` first (or use *Verify integrity*). Do not mix 2033 with Last Light, or native with Proton/Windows.

#### AI assistance

Parts of this fork (crash diagnosis, VFX/VFS0 fixes, Steam Linux Runtime support, and documentation) were developed **with AI assistance** (Cursor / Composer), then reviewed and validated on a real machine against the native Metro Last Light Redux build.

---

## Features

### Português

| Recurso | Descrição |
|---------|-----------|
| **VFX Index** | Abrir `content.vfx` — entradas, níveis, tamanho, GUID |
| **UPK Archive** | Abrir `.upk9` — lista XOR-decrypted, filtro, extract |
| **VFS0 Archive** | Ler arquivos VFS0, GUID e tamanhos |
| **Mod Builder** | Criar `content_mod.vfs0` + `content.vfx` patcheado |
| **.lng Localization** | Exportar/importar `.lng` ↔ JSON/CSV (Unicode) |
| **Texture Export** | `.512`/`.1024`/`.2048` → PNG, DDS (BC7/BC4/BC1), Legacy DDS, TGA |
| **Texture Import** | PNG → `.512` com BC7 + LZ4 |
| **PS4 Support** | Estruturas de ficheiros PC e PS4 |
| **Steam (Linux)** | Detetar installs nativos e instalar mods na pasta do jogo |
| **Modern UI** | CustomTkinter tema escuro, interface por abas |

### English

| Feature | Description |
|---------|-------------|
| **VFX Index** | Open `content.vfx` — view entries, level mapping, file size, GUID |
| **UPK Archive** | Open `.upk9` — XOR-decrypted file list, filter, extract |
| **VFS0 Archive** | Read VFS0 data archives, GUID and sizes |
| **Mod Builder** | Create `content_mod.vfs0` + patched `content.vfx` |
| **.lng Localization** | Export/import `.lng` ↔ JSON/CSV (Unicode) |
| **Texture Export** | `.512`/`.1024`/`.2048` → PNG, DDS (BC7/BC4/BC1), Legacy DDS, TGA |
| **Texture Import** | PNG → `.512` with BC7 + LZ4 |
| **PS4 Support** | PC and PS4 file structures |
| **Steam (Linux)** | Auto-detect native installs and install mods into the game folder |
| **Modern UI** | CustomTkinter dark theme, tabbed interface |

### ไทย

| Feature | คำอธิบาย |
|---------|----------|
| **VFX Index** | เปิด `content.vfx` — ดู entries, level mapping, file size, GUID |
| **UPK Archive** | เปิด `.upk9` — ดู file list (XOR-decrypt อัตโนมัติ), filter, extract |
| **VFS0 Archive** | อ่าน VFS0 data archives, ดึง GUID และ data size |
| **Mod Builder** | สร้าง VFS0 archives พร้อม VFX index สำหรับ modding |
| **.lng Localization** | Export/Import ไฟล์ `.lng` เป็น JSON/CSV รองรับ Unicode เต็มรูปแบบ |
| **Texture Export** | Export ไฟล์ `.512`/`.1024`/`.2048` เป็น **PNG**, **DDS (BC7/BC4/BC1)**, **Legacy DDS (RGBA)**, **TGA** |
| **Texture Import** | Import PNG → สร้าง `.512` ใหม่ด้วย BC7 + LZ4 compression |
| **PS4 Support** | รองรับโครงสร้างไฟล์ทั้ง PC และ PS4 |
| **Modern UI** | CustomTkinter dark theme พร้อมแท็บอินเทอร์เฟซ |

---

## Quick Start

### Português

```bash
# Requer Python 3.9+ (testado com 3.11, 3.13, 3.14)
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install customtkinter lz4

# Opcional: exportação/importação de texturas
pip install texture2ddecoder Pillow

python metro_redux_tools.py
```

### English

```bash
# Requires Python 3.9+ (tested with 3.11, 3.13, 3.14)
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install customtkinter lz4

# Optional: texture export/import
pip install texture2ddecoder Pillow

python metro_redux_tools.py
```

### ไทย

```bash
# ต้องการ Python 3.9+ (ทดสอบกับ 3.11, 3.13, 3.14)
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install customtkinter lz4

# ตัวเลือก: รองรับ texture export/import
pip install texture2ddecoder Pillow

python metro_redux_tools.py
```

---

## Fluxo de mod / Mod workflow

### Português

1. Abrir a pasta do jogo (com `content.vfx` + `content##.vfs0`) — no Linux use **Steam games**.
2. Extrair / editar ficheiros (ex.: `content/localization/stable_us.lng`).
3. Colocar os ficheiros modificados numa pasta mantendo a mesma estrutura de pastas do jogo.
4. **Mod Builder** → Scan → **Build Mod** → gera `content_mod.vfs0` + `content.vfx`.
5. **Install to game** (ou copiar `content_mod.vfs0` + `content.vfx` para a raiz da pasta Steam).
6. No Linux nativo: lançar com **Steam Linux Runtime 1.0 (scout)**.

Para outra máquina / outro install com as **mesmas** configs (mesmo jogo, mesma versão, mesmo runtime): copie só esses dois ficheiros para a raiz do destino. Faça backup do `content.vfx` original antes.

Para reverter: restaure `content.vfx.vanilla.bak` (se existir) ou use **Verify integrity of game files** no Steam.

### English

1. Open the game folder (with `content.vfx` + `content##.vfs0`) — on Linux use **Steam games**.
2. Extract / edit files (e.g. `content/localization/stable_us.lng`).
3. Put modified files in a folder keeping the same directory structure as the game.
4. **Mod Builder** → Scan → **Build Mod** → creates `content_mod.vfs0` + `content.vfx`.
5. **Install to game** (or copy `content_mod.vfs0` + `content.vfx` into the Steam game root).
6. On native Linux: launch with **Steam Linux Runtime 1.0 (scout)**.

For another machine / install with the **same** setup (same game, version, runtime): copy just those two files into the target root. Back up the original `content.vfx` first.

To revert: restore `content.vfx.vanilla.bak` (if present) or use Steam **Verify integrity of game files**.

---

## .lng Localization Format

### Encoding Scheme

#### Português

Os ficheiros `.lng` usam uma **tabela de substituição de caracteres** com **encoding de comprimento variável**.

**Crítico:** a ordem dos glifos tem de ser a do `stable_us.lng` **vanilla da mesma instalação Steam**. Os índices no texto apontam para slots da fonte do jogo — uma tabela de outro jogo/região (ex. 2033 vs Last Light) gera texto trocado na tela (`NORMAL`→`NOMRAL`, `Recomendado`→`Megomendado`) mesmo com JSON correto. O Import e o Build Mod usam/reencodam automaticamente a tabela vanilla.

#### English

The `.lng` files use a **character substitution table** with **variable-length encoding**.

**Critical:** glyph order must match the **vanilla** `stable_us.lng` from the **same Steam install**. Encoded indices map to font-atlas slots — using another game/region's table scrambles on-screen text even when the JSON is correct. Import and Build Mod use/re-encode against the vanilla table automatically.

#### ไทย

ไฟล์ `.lng` ใช้**ตารางแทนที่ตัวอักษร** แบบ**เข้ารหัสความยาวแปรผัน**:

```
Header: 6 × uint32 (24 bytes)
Char table: N × uint16 (UTF-16LE, null-terminated)
String data: alternating null-terminated (ASCII key, encoded value)
```

### Byte Encoding

| Byte Range | Encoding | Português | English | ไทย |
|------------|----------|-----------|---------|-----|
| `0x01` | — | Nova linha | Newline | ขึ้นบรรทัดใหม่ |
| `0x02` – `0xDF` | 1 byte | `char_table[byte - 2]` | `char_table[byte - 2]` | `char_table[byte - 2]` |
| `0xE0` – `0xFF` | 2 bytes | `char_table[(0xDF + second_byte) - 2]` | idem | idem |

### Language Impact / Impacto por idioma

| Index Range | Languages | Encoding |
|-------------|-----------|----------|
| 0 – 221 | English, Latin, accented chars, Cyrillic, Japanese (basic) | 1 byte |
| 222 – 270 | **Thai** (all Thai characters) | 2 bytes |
| 271 – 293 | **Japanese** (katakana, kanji) | 2 bytes |

#### Português

A tabela de caracteres do Last Light Redux (PC) tem tipicamente **~208 glifos** (o comprimento exacto vem do dword em `0x10`). A ordem é fixa por instalação/fonte — não reordenar por frequência ao recompilar.

Inglês e português usam 1 byte por carácter na faixa baixa; thai e japonês usam 2 bytes quando o primeiro byte é `>= 0xE0`. Strings mistas usam os dois modos no mesmo valor.

- Strings só em inglês/português decodificam com lookup de 1 byte
- Thai/japonês **exigem** a lógica de 2 bytes
- Strings mistas usam os dois encodings

#### English

The Last Light Redux (PC) character table typically has **~208 glyphs** (exact length is the dword at `0x10`). Order is fixed per install/font — do not reorder by frequency when recompiling.

English uses 1 byte per character; Thai and Japanese use 2 bytes when the first byte is `>= 0xE0`. Mixed strings use both modes in the same value.

- English-only strings decode with a simple 1-byte lookup
- Thai/Japanese **require** 2-byte decoding
- Mixed strings use both encodings

#### ไทย

ตารางตัวอักษรมี **294 ตำแหน่ง** เรียงตามความถี่:

- สตริงภาษาอังกฤษถอดรหัสด้วย 1 ไบต์ได้ถูกต้อง
- สตริงภาษาไทย/ญี่ปุ่น **ต้องใช้** logic ถอดรหัส 2 ไบต์
- สตริงผสมภาษาใช้ทั้ง 2 รูปแบบในค่าเดียวกัน

---

## Texture Format Detection

### Português

O Metro Redux usa formatos de textura diferentes conforme a plataforma e o tipo de ficheiro.

### English

Metro Redux uses different texture formats per platform and file type.

### ไทย

Metro Redux ใช้ texture format ที่แตกต่างกันตาม platform และประเภทไฟล์:

| Format | Platform | Files | Decode |
|--------|----------|-------|--------|
| **BC7** (DXGI 98) | PC | textures gerais | decode_bc7, RGBA |
| **BC4 SDF** (DXGI 80) | PS4 | font atlas (`.512` 10 mips, `.1024` 1 mip) | decode_bc4, Blue + SDF remap |
| **BC1** (DXGI 71) | PC | font atlas (`.512`/`.1024` 1024×1024) | decode_bc1, R channel |

### Font Atlas Encoding

#### Português

**PC (BC1 / DXT1)**
- `.512` = 524,288 bytes = 1024×1024 single mip
- color0 = preto (`0x0000`), color1 = branco (`0xFFFF`) — máscara hard-edge
- Sem anti-aliasing gradient

**PS4 (BC4 SDF)**
- `.512` = 174,776 bytes = 512×512 + mip chain (10 levels)
- `.1024` = 524,288 bytes = 1024×1024 single mip
- Signed Distance Field: 128 = edge, >128 = inside, <128 = outside
- Export PNG remapeia `[80..176] → [0..255]`

#### English

**PC (BC1 / DXT1)**
- `.512` = 524,288 bytes = 1024×1024 single mip
- color0 = black (`0x0000`), color1 = white (`0xFFFF`) — hard-edge glyph mask
- No anti-aliasing gradient

**PS4 (BC4 SDF)**
- `.512` = 174,776 bytes = 512×512 + mip chain (10 levels)
- `.1024` = 524,288 bytes = 1024×1024 single mip
- Signed Distance Field: 128 = edge, >128 = inside, <128 = outside
- PNG export remaps `[80..176] → [0..255]`

#### ไทย

**PC (BC1 / DXT1)**
- ขนาดไฟล์ `.512` = 524,288 bytes = 1024×1024 single mip
- color0 = black (`0x0000`), color1 = white (`0xFFFF`) — hard-edge glyph mask
- ตัวอักษรเป็นขาว-ดำ ไม่มี anti-aliasing gradient

**PS4 (BC4 SDF)**
- `.512` = 174,776 bytes = 512×512 + full mip chain (10 levels)
- `.1024` = 524,288 bytes = 1024×1024 single mip
- ใช้ Signed Distance Field: ค่า 128 = ขอบตัวอักษร, >128 = ด้านใน, <128 = ด้านนอก
- export PNG จะ remap `[80..176] → [0..255]`

### Auto-detection

#### Português

1. Tentar LZ4 decompress → BC7
2. Comparar tamanho com mip chain BC7
3. Comparar com BC4/BC1 → `_sniff_bc1_or_bc4()`
4. BC4/BC1 single mip a 2× dimension (PC `.512` → 1024×1024)

#### English

1. Try LZ4 decompress → BC7
2. Match file size against BC7 mip chain
3. Match BC4/BC1 mip chain → `_sniff_bc1_or_bc4()`
4. BC4/BC1 single mip at 2× dimension (PC `.512` → 1024×1024)

#### ไทย

1. ลอง LZ4 decompress → BC7 (texture ทั่วไป)
2. ตรวจ file size กับ BC7 mip chain
3. ตรวจ file size กับ BC4/BC1 mip chain → `_sniff_bc1_or_bc4()`
4. ตรวจ BC4/BC1 single mip ที่ 2× dimension (PC `.512` → 1024×1024)

---

## File Formats

### `content.vfx` — Master Index

#### Português

Índice mestre dos arquivos VFS0 e da árvore de ficheiros do jogo.

Após o dir2 existe ainda uma **tabela final opaca** (`tail_raw`, ~4 bytes × num_dir2 + padding). O binário nativo Linux exige esses bytes; omiti-los causa crash em `load_tree`.

#### English

Master index of VFS0 archives and the game file tree.

After dir2 there is still an **opaque trailing table** (`tail_raw`, ~4 bytes × num_dir2 + padding). The native Linux binary requires these bytes; omitting them crashes in `load_tree`.

```
Header: 32 bytes
  [0x00] uint32  version = 1
  [0x04] uint32  unused = 1
  [0x08] bytes16 GUID
  [0x10] uint32  count
  [0x14] uint32  extra

Entry (repeating):
  uint32   crc32
  cstring  vfs_file     (e.g. "content00.vfs0")
  uint32   level_count
  cstring  level[N]     (e.g. "2033\l00_intro")
```

### `contentNN.vfs0` — Data Archive

#### Português

Neste fork, ficheiros empacotados pelo Mod Builder usam armazenamento **raw** (`comp == decomp`) no nível do ficheiro.

#### English

In this fork, files packed by Mod Builder use **raw** storage (`comp == decomp`) at file level.

```
Body: packed file payloads (raw or LZ4 linked blocks)

Footer: uint32 + uint32(0x10) + GUID (16) — GUID matches content.vfx
```

### `.upk9` — UPK Archive

```
Section 1 — Data block:
  uint32  num0
  uint32  data_size
  bytes   raw data

Section 2 — File list:
  uint32  num1
  uint32  list_size
  Entry (repeating):
    byte    xor_key
    byte[3] padding
    uint32  offset
    uint32  size_unpacked
    uint32  size_packed
    uint32  name_len
    bytes   name_encrypted (XOR with xor_key)
    byte    null
```

---

## File Structure

### Português

```
Metro Redux Tools/
  metro_redux_tools.py  ← ferramenta principal (ficheiro único)
  README.md             ← este ficheiro
```

### English

```
Metro Redux Tools/
  metro_redux_tools.py  ← main tool (single file)
  README.md             ← this file
```

### ไทย

```
Metro Redux Tools/
  metro_redux_tools.py  ← ไฟล์หลัก (single file)
  README.md             ← ไฟล์นี้
```

---

## Credits

### Tools & Libraries

| Source | Usage | License |
|--------|-------|---------|
| [CustomTkinter](https://github.com/TomSchimansky/CustomTkinter) | Modern dark-themed GUI framework | MIT |
| [QuickBMS](https://aluigi.altervista.org/quickbms.htm) | BMS script execution for compressed file extraction | Freeware |
| [MetroEX](https://github.com/ShokerStlk/MetroEX) | Reference for Metro file formats, LZ4 compression, texture export (DDS/TGA/PNG) | MIT |
| [lz4](https://github.com/python-lz4/python-lz4) | LZ4 block compression/decompression for VFS0 archives | BSD |
| [texture2ddecoder](https://github.com/TomSchimansky/texture2ddecoder) | BC7/BC3/BC1 texture decoding for GPU-compressed textures | MIT |
| [Pillow](https://python-pillow.org/) | PNG image encoding/decoding | MIT-CMU |

### BMS Scripts

| Script | Author | Version |
|--------|--------|---------|
| `vfs_unpack.bms` | hhrhhr@gmail.com | v1.3, 2010 |
| `unpack_upk.bms` | hhrhhr@gmail.com | v1.3, 2010 |
| `make_upk.bms` | hhrhhr@gmail.com | v1.3, 2010 |
| `1_file_unpack.bms` | hhrhhr@gmail.com | v1.3, 2010 |

### Reference Projects

| Project | What we used |
|---------|-------------|
| [MetroEX](https://github.com/ShokerStlk/MetroEX) | VFX file format, LZ4 DecompressBlob/DecompressStream, texture export (DDS DX10/DX9, TGA, PNG), BC7 handling |
| [MetroTC](https://github.com/iOrange/MetroTC) | Font texture format research — confirmed PC fonts use BC1 (DXT1) |
| [CustomTkinter](https://github.com/TomSchimansky/CustomTkinter) | Modern Python GUI framework with dark mode, rounded widgets, tabbed interface |
| [OpenXRay](https://github.com/OpenXRay/xray-16) | General X-Ray engine file format understanding |

### .lng Format

#### Português

O formato `.lng` foi obtido por engenharia reversa dos dados binários. O encoding de comprimento variável (1 byte para índices < 222, 2 bytes para índices >= 222) veio da análise da tabela de substituição.

#### English

The `.lng` file format was reverse-engineered from the binary data. The variable-length encoding scheme (1-byte for indices < 222, 2-byte for indices >= 222) was discovered through systematic analysis of the character substitution table.

#### ไทย

รูปแบบไฟล์ `.lng` ถูกถอดรหัสจากข้อมูลไบนารี รูปแบบการเข้ารหัสความยาวแปรผัน (1 ไบต์สำหรับ index < 222, 2 ไบต์สำหรับ index >= 222) ถูกค้นพบผ่านการวิเคราะห์ตารางแทนที่ตัวอักษรอย่างเป็นระบบ

---

## License

### Português

Licença MIT.

### English

MIT License.

### ไทย

สัญญาอนุญาต MIT
