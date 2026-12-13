# Metro Redux Tools

Mod tools for **Metro 2033 Redux** & **Metro Last Light Redux** (PC / PS4) — VFX/VFS0/UPK parser, .lng localization editor, texture converter, mod builder.

Ferramentas de mod para **Metro 2033 Redux** e **Metro Last Light Redux** (PC / PS4) — parser VFX/VFS0/UPK, editor de localização `.lng`, conversor de texturas e construtor de mods.

เครื่องมือ mod สำหรับ **Metro 2033 Redux** & **Metro Last Light Redux** (PC / PS4) — ตัวแยกไฟล์ VFX/VFS0/UPK, ตัวแก้ไขไฟล์ .lng, ตัวแปลง texture, ตัวสร้าง mod

**Fork:** [carvaldo/Metro-Redux-Tools](https://github.com/carvaldo/Metro-Redux-Tools) · upstream original: [zerlkung/Metro-Redux-Tools](https://github.com/zerlkung/Metro-Redux-Tools)

---

## O que foi feito neste fork / What changed in this fork

Este fork adapta e corrige a ferramenta para uso real em **Linux** com a build nativa do Steam (**Steam Linux Runtime 1.0 / scout**), além de corrigir crashes do Mod Builder.

This fork hardens the tool for **native Linux Steam** installs (**Steam Linux Runtime 1.0 / scout**) and fixes Mod Builder crashes.

### Correções / Fixes

| Problema | Correção |
|----------|----------|
| Crash ao rolar o mouse (CustomTkinter + diálogos Tk) — `event.widget` como `str` | Frame scrollável seguro + handler de exceção com assinatura correta |
| `ValueError` no Build Mod (`path_to_entry` com unpack errado) | Mapa `{rel: idx}` corrigido |
| `content.vfx` patcheado fazia o jogo crashar em `vfs::package_registry::load_tree` | Writer passa a preservar a tabela final (`tail_raw`) depois do dir2 |
| Crash em `LZ4_decompress_fast_withPrefix64k` ao carregar o mod | VFS0 de mod grava ficheiros em modo raw (`comp == decomp`), como a maioria dos ficheiros vanilla |
| Rebuild sobre VFX já patcheado duplicava `content_mod.vfs0` | Reutiliza o slot do arquivo com o mesmo nome |

### Linux / Steam Linux Runtime 1.0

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

---

## Features / Recursos / ความสามารถ

| Feature | Description / Descrição |
|---------|-------------------------|
| **VFX Index** | Open `content.vfx` — view entries, level mapping, file size, GUID / Abrir `content.vfx` — entradas, níveis, tamanho, GUID |
| **UPK Archive** | Open `.upk9` — XOR-decrypted file list, filter, extract |
| **VFS0 Archive** | Read VFS0 data archives, GUID and sizes |
| **Mod Builder** | Create `content_mod.vfs0` + patched `content.vfx` / Criar arquivo de mod e índice VFX patcheado |
| **.lng Localization** | Export/import `.lng` ↔ JSON/CSV (Unicode) |
| **Texture Export** | `.512`/`.1024`/`.2048` → PNG, DDS (BC7/BC4/BC1), Legacy DDS, TGA |
| **Texture Import** | PNG → `.512` com BC7 + LZ4 |
| **PS4 Support** | PC and PS4 file structures |
| **Steam (Linux)** | Auto-detect native installs and install mods into the game folder |
| **Modern UI** | CustomTkinter dark theme, tabbed interface |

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

## Quick Start / Início rápido / เริ่มต้นใช้งาน

```bash
# Requires Python 3.9+ (tested with 3.11, 3.13, 3.14)
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install customtkinter lz4

# Optional: texture export/import
pip install texture2ddecoder Pillow

python metro_redux_tools.py
```

---

## Fluxo de mod / Mod workflow

1. Abrir a pasta do jogo (com `content.vfx` + `content##.vfs0`) — no Linux use **Steam games**.
2. Extrair / editar ficheiros (ex.: `content/localization/stable_us.lng`).
3. Colocar os ficheiros modificados numa pasta mantendo a mesma estrutura de pastas do jogo.
4. **Mod Builder** → Scan → **Build Mod** → gera `content_mod.vfs0` + `content.vfx`.
5. **Install to game** (ou copiar manualmente para a pasta Steam).
6. No Linux nativo: lançar com **Steam Linux Runtime 1.0 (scout)**.

Para reverter: restaure `content.vfx.vanilla.bak` (se existir) ou use **Verify integrity of game files** no Steam.

---

## .lng Localization Format

### Encoding Scheme / Esquema de encoding / รูปแบบการเข้ารหัส

The `.lng` files use a **character substitution table** with **variable-length encoding**.

Os ficheiros `.lng` usam uma **tabela de substituição de caracteres** com **encoding de comprimento variável**.

ไฟล์ `.lng` ใช้**ตารางแทนที่ตัวอักษร** แบบ**เข้ารหัสความยาวแปรผัน**:

```
Header: 6 × uint32 (24 bytes)
Char table: N × uint16 (UTF-16LE, null-terminated)
String data: alternating null-terminated (ASCII key, encoded value)
```

### Byte Encoding / Encoding por byte / การเข้ารหัสไบต์

| Byte Range | Encoding | Description / Descrição |
|------------|----------|-------------------------|
| `0x01` | — | Newline / Nova linha / ขึ้นบรรทัดใหม่ |
| `0x02` – `0xDF` | 1 byte | `char_table[byte - 2]` |
| `0xE0` – `0xFF` | 2 bytes | `char_table[(0xDF + second_byte) - 2]` |

### Language Impact / Impacto por idioma / ผลกระทบต่อภาษา

The character table has **294 entries** arranged by frequency.

A tabela de caracteres tem **294 entradas** ordenadas por frequência.

ตารางตัวอักษรมี **294 ตำแหน่ง** เรียงตามความถี่:

| Index Range | Languages | Encoding |
|-------------|-----------|----------|
| 0 – 221 | English, Latin, accented chars, Cyrillic, Japanese (basic) | 1 byte |
| 222 – 270 | **Thai** (all Thai characters) | 2 bytes |
| 271 – 293 | **Japanese** (katakana, kanji) | 2 bytes |

**Key insight / Nota importante**: English uses 1 byte per character; Thai and Japanese use 2 bytes when the first byte is `>= 0xE0`. Strings mistas usam os dois modos no mesmo valor.

- English-only strings decode with a simple 1-byte lookup / Strings só em inglês decodificam com lookup de 1 byte
- Thai/Japanese **require** 2-byte decoding / Thai/japonês **exigem** a lógica de 2 bytes
- Mixed strings use both encodings / Strings mistas usam os dois encodings

---

## Texture Format Detection / Detecção de texturas / การตรวจจับรูปแบบ Texture

Metro Redux uses different texture formats per platform and file type.

O Metro Redux usa formatos de textura diferentes conforme a plataforma e o tipo de ficheiro.

| Format | Platform | Files / Ficheiros | Decode |
|--------|----------|-------------------|--------|
| **BC7** (DXGI 98) | PC | textures gerais | decode_bc7, RGBA |
| **BC4 SDF** (DXGI 80) | PS4 | font atlas (`.512` 10 mips, `.1024` 1 mip) | decode_bc4, Blue + SDF remap |
| **BC1** (DXGI 71) | PC | font atlas (`.512`/`.1024` 1024×1024) | decode_bc1, R channel |

### Font Atlas Encoding / Codificação de fontes / การเข้ารหัส Font Atlas

**PC (BC1 / DXT1)**:
- `.512` = 524,288 bytes = 1024×1024 single mip
- color0 = black (`0x0000`), color1 = white (`0xFFFF`) — máscara hard-edge
- Sem anti-aliasing gradient

**PS4 (BC4 SDF)**:
- `.512` = 174,776 bytes = 512×512 + mip chain (10 levels)
- `.1024` = 524,288 bytes = 1024×1024 single mip
- Signed Distance Field: 128 = edge, >128 = inside, <128 = outside
- Export PNG remapeia `[80..176] → [0..255]`

### Auto-detection / Detecção automática / ตรวจจับอัตโนมัติ

1. Tentar LZ4 decompress → BC7
2. Comparar tamanho com mip chain BC7
3. Comparar com BC4/BC1 → `_sniff_bc1_or_bc4()`
4. BC4/BC1 single mip a 2× dimension (PC `.512` → 1024×1024)

---

## File Formats / Formatos de ficheiro / รูปแบบไฟล์

### `content.vfx` — Master Index

Índice mestre dos arquivos VFS0 e da árvore de ficheiros do jogo.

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

Após o dir2 existe ainda uma **tabela final opaca** (`tail_raw`, ~4 bytes × num_dir2 + padding). O binário nativo Linux exige esses bytes; omiti-los causa crash em `load_tree`.

### `contentNN.vfs0` — Data Archive

```
Body: packed file payloads (raw or LZ4 linked blocks)

Footer: uint32 + uint32(0x10) + GUID (16) — GUID matches content.vfx
```

Neste fork, ficheiros empacotados pelo Mod Builder usam armazenamento **raw** (`comp == decomp`) no nível do ficheiro.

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

## File Structure / Estrutura / โครงสร้างไฟล์

```
Metro Redux Tools/
  metro_redux_tools.py  ← ferramenta principal (ficheiro único)
  README.md             ← este ficheiro
```

---

## Credits / Créditos / เครดิต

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

The `.lng` file format was reverse-engineered from the binary data. The variable-length encoding scheme (1-byte for indices < 222, 2-byte for indices >= 222) was discovered through systematic analysis of the character substitution table.

O formato `.lng` foi obtido por engenharia reversa dos dados binários. O encoding de comprimento variável (1 byte para índices < 222, 2 bytes para índices >= 222) veio da análise da tabela de substituição.

รูปแบบไฟล์ `.lng` ถูกถอดรหัสจากข้อมูลไบนารี รูปแบบการเข้ารหัสความยาวแปรผัน (1 ไบต์สำหรับ index < 222, 2 ไบต์สำหรับ index >= 222) ถูกค้นพบผ่านการวิเคราะห์ตารางแทนที่ตัวอักษรอย่างเป็นระบบ

---

## License / Licença / สัญญาอนุญาต

MIT License
