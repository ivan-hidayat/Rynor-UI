# Modern Roblox UI Library

Library UI modern dan minimalis untuk Roblox dengan tema dark premium. Dibuat simple, responsif, dan mudah digunakan.

## Features

- 🎨 **Dark Premium Theme** - Warna dark grey minimalis yang modern
- 🔘 **Toggle Switch** - Toggle dengan animasi smooth (bukan checkbox)
- 🎚️ **Interactive Slider** - Slider dengan dot drag dan input manual
- ⌨️ **Smart Input Box** - Auto-resize text jika terlalu panjang
- 🖱️ **Styled Button** - Button dengan hover effect dan flash hijau saat klik
- 📱 **Responsive** - Auto-scale di semua perangkat
- 🔒 **No Animation** - Instant response tanpa delay

## Installation

```lua
local Library = loadstring(game:HttpGet("YOUR_RAW_SCRIPT_URL"))()
```

## Quick Start

```lua
local Library = loadstring(game:HttpGet("YOUR_URL"))()

-- Buat window
local Window = Library:CreateWindow("Escape Tsunami Memes")

-- Tambahkan elemen
Window:Toggle("Remove Tsunami", true, function(value)
    print("Remove Tsunami:", value)
end)

Window:Slider("Speed", 16, 100, 16, function(value)
    print("Speed:", value)
end)

Window:Input("Player Name", "Enter name...", function(text)
    print("Player Name:", text)
end)

Window:Button("Goto Plot", function()
    print("Button clicked!")
end)
```

## API Reference

### CreateWindow

Membuat window UI baru.

```lua
local Window = Library:CreateWindow(title)
```

**Parameters:**
- `title` (string) - Judul window yang akan ditampilkan di header

**Returns:**
- `Window` - Object window untuk menambahkan elemen

---

### Toggle

Membuat toggle switch (on/off).

```lua
Window:Toggle(text, default, callback)
```

**Parameters:**
- `text` (string) - Label teks untuk toggle
- `default` (boolean) - State awal (true/false)
- `callback` (function) - Function yang dipanggil saat toggle berubah

**Example:**
```lua
Window:Toggle("Auto Farm", false, function(value)
    if value then
        print("Auto Farm Enabled")
    else
        print("Auto Farm Disabled")
    end
end)
```

---

### Slider

Membuat slider dengan drag dan input manual.

```lua
Window:Slider(text, min, max, default, callback)
```

**Parameters:**
- `text` (string) - Label teks untuk slider
- `min` (number) - Nilai minimum
- `max` (number) - Nilai maksimum
- `default` (number) - Nilai default
- `callback` (function) - Function yang dipanggil saat nilai berubah

**Features:**
- Drag dot putih untuk mengatur nilai
- Klik di bar untuk langsung jump ke posisi
- Input manual di box angka
- Dot membesar saat di-drag

**Example:**
```lua
Window:Slider("Walk Speed", 16, 200, 16, function(value)
    game.Players.LocalPlayer.Character.Humanoid.WalkSpeed = value
end)
```

---

### Input

Membuat input box untuk text.

```lua
Window:Input(text, placeholder, callback)
```

**Parameters:**
- `text` (string) - Label teks untuk input
- `placeholder` (string) - Placeholder text
- `callback` (function) - Function yang dipanggil saat FocusLost

**Features:**
- Auto-resize text jika terlalu panjang
- Text tidak akan keluar dari box

**Example:**
```lua
Window:Input("Target Player", "Enter username...", function(text)
    print("Target:", text)
end)
```

---

### Button

Membuat button yang bisa diklik.

```lua
Window:Button(text, callback)
```

**Parameters:**
- `text` (string) - Text yang ditampilkan di button
- `callback` (function) - Function yang dipanggil saat button diklik

**Features:**
- Hover effect (grey muda)
- Flash hijau saat diklik
- Instant response

**Example:**
```lua
Window:Button("Teleport to Plot", function()
    -- Teleport code here
end)
```

---

## UI Controls

### Window Controls

- **MINIMIZE** - Minimize window (hanya menampilkan header)
- **CLOSE** - Menutup dan destroy window
- **Drag** - Klik dan drag di header untuk memindahkan window

### Color Scheme

- Background: `#191A1E` (Dark grey premium)
- Elements: `#232328` (Soft dark)
- Inputs: `#2D2D32` (Dark input)
- Accent Green: `#46C878` (Toggle ON, Button click)
- Accent Red: `#DC3232` (Close button hover)
- Text: `#EBEBEB` (Light grey)

## Advanced Example

```lua
local Library = loadstring(game:HttpGet("YOUR_URL"))()
local Window = Library:CreateWindow("My Script Hub")

-- Section 1: Player Settings
Window:Toggle("God Mode", false, function(state)
    local player = game.Players.LocalPlayer
    if state then
        player.Character.Humanoid.MaxHealth = math.huge
    else
        player.Character.Humanoid.MaxHealth = 100
    end
end)

Window:Slider("Walk Speed", 16, 500, 16, function(value)
    game.Players.LocalPlayer.Character.Humanoid.WalkSpeed = value
end)

Window:Slider("Jump Power", 50, 500, 50, function(value)
    game.Players.LocalPlayer.Character.Humanoid.JumpPower = value
end)

-- Section 2: Teleport
Window:Input("Target Player", "Username", function(username)
    _G.TargetPlayer = username
end)

Window:Button("Teleport to Player", function()
    if _G.TargetPlayer then
        local target = game.Players:FindFirstChild(_G.TargetPlayer)
        if target and target.Character then
            game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = 
                target.Character.HumanoidRootPart.CFrame
        end
    end
end)

-- Section 3: Game Features
Window:Toggle("Auto Collect", false, function(state)
    _G.AutoCollect = state
    while _G.AutoCollect do
        wait(0.1)
        -- Auto collect logic
    end
end)

Window:Button("Reset Character", function()
    game.Players.LocalPlayer.Character.Humanoid.Health = 0
end)
```

## Tips & Best Practices

1. **Gunakan _G untuk state global** - Simpan state di `_G` agar bisa diakses di callback lain
2. **Slider untuk nilai numerik** - Gunakan slider untuk WalkSpeed, JumpPower, FOV, dll
3. **Toggle untuk on/off** - Gunakan toggle untuk fitur yang perlu diaktifkan/nonaktifkan
4. **Button untuk aksi instant** - Gunakan button untuk teleport, reset, dll
5. **Input untuk data dinamis** - Gunakan input untuk username, item name, dll

## Browser Compatibility

✅ **Supported:**
- Roblox Studio
- Roblox Client (PC)
- Roblox Mobile
- All Executors

❌ **Not Supported:**
- LocalStorage (gunakan in-memory storage)
- SessionStorage (gunakan variables)

## Credits

Created by: Ivan Hidayat
Version: 1.0.2
License: MIT

## Support

Jika ada bug atau saran, silakan report melalui:
- Telegram: @ivannhidayat
- GitHub: @ivan-hidayat

---

**Made with ❤️ for Roblox Community**
