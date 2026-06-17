# 素材來源紀錄

這個 Demo 目前使用 itch.io 免費素材混搭，並由 `tools/build_vendor_demo_assets.py` 轉成 Godot 讀取的 spritesheet。第三方原始素材放在 `third_party/`，遊戲實際使用的輸出檔放在 `assets/original/`。

## ErisEsra Character Templates Pack

- 來源：https://erisesra.itch.io/character-templates-pack
- 作者：ErisEsra
- 用途：玩家與 AI 人類角色底圖、頭像底圖
- 授權重點：可用於免費或商業專案，作者表示署名 appreciated 但非必要；不可直接轉售素材。
- 本專案輸出：
  - `assets/original/characters/human_sheet.png`
  - `assets/original/characters/player_sheet.png`
  - `assets/original/ui/avatar_icons.png`

## Bitglow Pixel Interior Bedroom

- 來源：https://bitglow.itch.io/pixelinterior-bedroom
- 作者：Bitglow
- 用途：床鋪素材與躺床狀態底圖
- 授權重點：可用於個人、教育、商業與非商業專案；不可把素材本身重新散布或轉售。
- 本專案輸出：
  - `assets/original/props/bed_levels.png`
  - `assets/original/props/bed.png`
  - `assets/original/characters/sleeping_sheet.png`

## Ghost Pixel Asset Pack

- 來源：https://pop-shop-packs.itch.io/ghost-pixel-asset-pack
- 作者：Pop Shop Packs
- 用途：鬼角色底圖
- 授權重點：可用於個人與商業遊戲；可修改；不可直接轉售或重新散布素材，且不可上傳到 AI 訓練平台。
- 本專案輸出：
  - `assets/original/characters/ghost_sheet.png`

## Pixel Door Animation

- 來源：https://joao9396.itch.io/pixel-door-animation
- 作者：Joao9396
- 用途：滑門材質來源
- 授權：Creative Commons Attribution 4.0
- 注意：這包需要署名。發布遊戲或展示頁時，請在 credits 加上 `Pixel Door Animation by Joao9396` 與來源連結。
- 本專案輸出：
  - `assets/original/doors/door_levels.png`

## Haunted Hotel Asset Pack

- 來源：https://not-jam.itch.io/haunted-hotel-asset-pack
- 作者：Not Jam
- 用途：地板/走廊/建造格材質、投射物特效參考與輸出
- 授權：Creative Commons Zero v1.0 Universal
- 授權重點：可用於商業與非商業專案，可修改，署名 appreciated 但非必要。
- 本專案輸出：
  - `assets/original/tiles/tiles.png`
  - `assets/original/tiles/tiles64.png`
  - `assets/original/fx/projectile.png`

## 舊素材保留

以下素材先保留在 `third_party/` 作為備用，但目前新版轉圖腳本已不再使用它們產出角色、床、鬼、門：

- Ninja Adventure Asset Pack：https://pixel-boy.itch.io/ninja-adventure-asset-pack
- Kenney Furniture Kit：https://kenney.nl/assets/furniture-kit

重新產生目前遊戲使用的圖集：

```powershell
python tools\build_vendor_demo_assets.py
```

## Kenney Game Icons

- Source: https://kenney.nl/assets/game-icons
- Author: Kenney
- License: Creative Commons Zero v1.0 Universal
- Used for:
  - `assets/original/ui/repair_button.png`
