# 原型美術輸出清單

`assets/original/` 是 Godot 目前直接讀取的 Demo 美術。這些檔案由 `tools/build_vendor_demo_assets.py` 從 `third_party/` 的 itch.io 素材轉出，方便後續替換而不必改場景路徑。

## 角色

- `assets/original/characters/player_sheet.png`
  - 玩家走動圖，2 格，每格 48x48。
- `assets/original/characters/human_sheet.png`
  - 8 名人類角色，2 幀走動圖，每格 48x48。
- `assets/original/characters/sleeping_sheet.png`
  - 8 名人類躺床圖，每格 64x64。
- `assets/original/characters/ghost_sheet.png`
  - 鬼待機圖，2 格，每格 48x48。

## 房間與道具

- `assets/original/props/bed_levels.png`
  - 床 Lv1 到 Lv10，每格 64x64。
- `assets/original/props/bed.png`
  - Lv1 床單張圖，64x64。
- `assets/original/doors/door_levels.png`
  - 門 Lv1 到 Lv10，第一列是開門滑到旁邊，第二列是關門補上門口，每格 64x64。
- `assets/original/props/building_levels.png`
  - 炮台、維修器、冰凍塔、遊戲機等建築圖集，每格 64x64。
- `assets/original/tiles/tiles.png`
  - 地圖地板、走廊、建造格圖集，目前由 Haunted Hotel Asset Pack 的 8x8 tiles 放大轉出。
- `assets/original/fx/projectile.png`
  - 砲台彈道圖集，目前由 Haunted Hotel Asset Pack 的 BasicProjectile 轉出。

## UI

- `assets/original/ui/avatar_icons.png`
  - 8 名人類頭像，每格 48x48。
- `assets/original/ui/coin.png`
  - 金幣圖示。
- `assets/original/ui/repair_button.png`
  - 維修器按鈕圖示。

## 重新產生

```powershell
python tools\build_vendor_demo_assets.py
```

若要換素材，優先改 `tools/build_vendor_demo_assets.py`，保持 `assets/original/` 的輸出檔名不變，Godot 場景就不用跟著改。
