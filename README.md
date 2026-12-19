# ⛏️ PowerShell Minecraft 3D (RT)

![Platform](https://img.shields.io/badge/Platform-Windows-0078D6?logo=windows&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5.1%2B%20%7C%207%2B-5391FE?logo=powershell&logoColor=white)
![Language](https://img.shields.io/badge/Engine-Inline%20C%23%20(.NET)-512BD4)
![Dependencies](https://img.shields.io/badge/Dependencies-None-2EA44F)

> **Play an infinite 3D voxel Minecraft with real-time ray tracing directly inside Windows PowerShell — zero installation required.**  
> **별도 설치 없이 Windows PowerShell에서 바로 실행하는 무한 월드 · 실시간 레이 트레이싱 3D 마인크래프트**

[English](#-english) | [한국어](#-한국어)

<!-- Add your gameplay screenshot or GIF here:
![Gameplay Demo](assets/demo.gif)
-->

---

## 🌐 English

### 🚀 Quick Start

**Option 1 — Copy & Paste**
1. Open **Windows Terminal (PowerShell)** or **Windows PowerShell**.
2. Copy the script from this repository and paste it into the PowerShell window.
3. Press **ENTER** to play.

**Option 2 — Run Directly via One-Liner** *(Update `<script.ps1>` to match your file name)*
```powershell
irm [https://raw.githubusercontent.com/purebird2039/powershell-minecraft/main/](https://raw.githubusercontent.com/purebird2039/powershell-minecraft/main/)<script.ps1> | iex
```

---

### ✨ Features

- **Zero Dependencies**: Single-file PowerShell script using built-in .NET (`Add-Type`) inline C# compilation.
- **High-Refresh 3D Voxel Engine**: Multi-threaded (`Parallel.For`) 3D DDA raycaster with 24-bit Truecolor output, automatic viewport resizing, and **2× vertical resolution HD Half-Block (`▀`)** rendering.
- **Lightweight Real-Time Ray Tracing (`X`)**: Dynamic directional sun shadows and animated Fresnel water reflections.
- **Infinite Chunk World**: Procedural `16×32×16` chunk streaming with hills, caves, ores (Coal, Iron, Diamond), trees, and generated structures (Cabin, Well, Watchtower, Ruins).
- **Dynamic Day/Night & 3D Lightmap**: Smooth sun/moon cycle, skylight + flickering torch/furnace lighting, and **dark-only hostile mob spawning** (Zombies burn in direct sunlight).
- **Entities with 3D Collision & Multi-Angle Sprites**: Animals (Pig, Sheep, Cow, Chicken) and Mobs (Zombie, Creeper) with AABB collision and front/side/back directional rendering.
- **Mining, Crafting & Block Interactions**: Hold-to-mine break times scaled by tool tier, 9-stage crack overlay, shatter particles, 1st-person 3D hand animation, Crafting Menu (`C`), and interactive blocks (**Doors, Loot Chests, Furnaces, Chain-Reaction TNT, Crafting Tables**).

---

### 🎮 Controls

#### Movement & Camera
| Key | Action |
| :--- | :--- |
| `W` / `A` / `S` / `D` | Move (Forward / Left / Backward / Right) |
| `Space` | Jump / Swim up in water |
| `Arrow Keys` or `I` `J` `K` `L` | Look around (Pitch & Yaw) |

#### Actions & Inventory
| Key | Action |
| :--- | :--- |
| `F` *(Hold)* or `Enter` | Mine block / Attack entity |
| `E` | Interact (Door, Chest, TNT, Furnace, Crafting Table) or Place block |
| `R` | Force place block (skip interaction) |
| `1` – `9` *(or NumPad)* | Select hotbar slot / Craft item #1–9 in Crafting Menu |
| `Tab` | Switch hotbar page |
| `C` | Open / Close Crafting Menu |
| `H` | Eat Food (+4 HP) |

#### Graphics & World
| Key | Action |
| :--- | :--- |
| `X` | Toggle Ray Tracing (Shadows & Water Reflections) |
| `G` | Toggle Render Mode (HD Half-Block / Truecolor ASCII) |
| `T` | Cycle Time Mode (Auto / Day / Sunset / Night) |
| `V` | Toggle View Distance (Far 34 / Fast 23 blocks) |
| `N` | Generate New World (random seed) |
| `Esc` | Close Crafting Menu / Quit game |

---

### 🛠️ Crafting & Interactions

| # | Recipe | Ingredients | Table Required |
| :---: | :--- | :--- | :---: |
| `1` | Planks ×4 | 1 Wood | No |
| `2` | Stick ×4 | 2 Planks | No |
| `3` | Craft Table | 4 Planks | No |
| `4` | Torch ×4 | 1 Coal + 1 Stick | No |
| `5` | Wood Pickaxe | 3 Planks + 2 Sticks | Yes |
| `6` | Stone Pickaxe | 3 Cobble + 2 Sticks | Yes |
| `7` | Iron Pickaxe | 3 Iron + 2 Sticks | Yes |
| `8` | Stone Sword | 2 Cobble + 1 Stick | Yes |
| `9` | TNT ×2 | 2 Coal + 2 Sand | Yes |

- **Door (`E`)**: Opens or closes 2-block-tall wooden doors.
- **Chest (`E`)**: Grants loot (Iron, Coal, Food, and bonus Diamond or TNT).
- **Furnace (`E`)**: Smelts `2 Sand → 4 Glass` or toggles light.
- **TNT (`E`)**: Ignites a primed TNT entity with chain-explosion support.

---

### 💡 Tips & Requirements

- **OS**: Windows 10 / 11 with **Windows PowerShell 5.1** or **PowerShell 7+**.
- **Best Visuals**: Run in **Windows Terminal**, maximize the window (`F11`), and zoom out slightly with `Ctrl + Mouse Wheel Down` for crisp high-resolution voxels.
- **Legacy PowerShell (`conhost`)**: If HD Half-Block characters misalign with East Asian fonts, press `G` to switch to **Truecolor ASCII mode**.

---

## 🇰🇷 한국어

### 🚀 빠른 실행

**방법 1 — 복사 후 붙여넣기**
1. **Windows 터미널(PowerShell)** 또는 **Windows PowerShell**을 엽니다.
2. 이 저장소의 스크립트를 복사해 Windows PowerShell에 붙여넣습니다.
3. **ENTER**를 눌러 플레이하세요.

**방법 2 — 한 줄 명령어로 바로 실행** *(`<script.ps1>`을 실제 파일명으로 수정하세요)*
```powershell
irm [https://raw.githubusercontent.com/purebird2039/powershell-minecraft/main/](https://raw.githubusercontent.com/purebird2039/powershell-minecraft/main/)<script.ps1> | iex
```

---

### ✨ 주요 기능

- **무설치 단일 스크립트**: 외부 라이브러리 없이 Windows 내장 .NET(`Add-Type`) 인라인 C#으로 즉시 컴파일·실행됩니다.
- **고주사율 3D 복셀 엔진**: 멀티스레드(`Parallel.For`) 3D DDA 레이캐스팅, 24비트 트루컬러, 창 크기 자동 확장, **2배 수직 해상도 HD 하프블럭(`▀`)** 렌더링을 지원합니다.
- **경량 실시간 레이 트레이싱 (`X`)**: 태양 방향 실시간 그림자와 물결 프레넬 수면 반사를 구현했습니다.
- **무한 청크 월드**: `16×32×16` 청크 스트리밍으로 언덕, 동굴, 광물(석탄·철·다이아몬드), 나무, 구조물(오두막·우물·감시탑·유적)이 끝없이 생성됩니다.
- **자동 낮/밤 & 3D 라이트맵**: 태양·달 궤도 변화, 하늘빛·횃불·화로 실시간 광원, 그리고 **어두운 곳 전용 몬스터 스폰**(좀비는 직사광선 화상)을 지원합니다.
- **엔티티 충돌 & 다면 렌더링**: 동물(돼지·양·소·닭)과 몬스터(좀비·크리퍼)가 블럭을 통과하지 않으며, 시선 각도에 따라 **정면·옆면·뒷면**이 다르게 렌더링됩니다.
- **채굴·제작·블럭 상호작용**: 도구 티어별 채굴 시간, 9단계 균열 표시, 파괴 파편 폭발, 1인칭 3D 손 애니메이션, 제작 메뉴(`C`), 상호작용 블럭(**문·보물 상자·화로·연쇄 폭발 TNT·조합대**)을 지원합니다.

---

### 🎮 조작법

#### 이동 및 시점
| 키 | 동작 |
| :--- | :--- |
| `W` / `A` / `S` / `D` | 이동 (앞 / 왼쪽 / 뒤 / 오른쪽) |
| `Space` | 점프 / 물속에서 위로 헤엄치기 |
| `방향키` 또는 `I` `J` `K` `L` | 둘러보기 (상하좌우 시점 회전) |

#### 행동 및 인벤토리
| 키 | 동작 |
| :--- | :--- |
| `F` *(길게 누르기)* 또는 `Enter` | 블럭 캐기 / 엔티티 공격 |
| `E` | 상호작용 (문, 상자, TNT, 화로, 조합대) 또는 블럭 설치 |
| `R` | 블럭 강제 설치 (상호작용 건너뛰기) |
| `1` – `9` *(또는 숫자패드)* | 핫바 슬롯 선택 / 제작 메뉴에서 1~9번 아이템 제작 |
| `Tab` | 핫바 페이지 전환 |
| `C` | 제작 메뉴 열기 / 닫기 |
| `H` | 음식 먹기 (체력 +4) |

#### 그래픽 및 월드
| 키 | 동작 |
| :--- | :--- |
| `X` | 레이 트레이싱 켜기/끄기 (그림자 및 물 반사) |
| `G` | 렌더 모드 전환 (HD 하프블럭 / 트루컬러 아스키) |
| `T` | 시간 모드 전환 (자동 / 낮 / 노을 / 밤) |
| `V` | 시야 거리 전환 (멀리 34블럭 / 빠르게 23블럭) |
| `N` | 새 월드 생성 (랜덤 시드) |
| `Esc` | 제작 메뉴 닫기 / 게임 종료 |

---

### 💡 실행 환경 및 팁

- **권장 환경**: Windows 10 / 11 + **Windows 터미널** (PowerShell 5.1 이상)
- **고해상도 팁**: Windows 터미널을 전체화면(`F11`)으로 키운 뒤 `Ctrl + 마우스 휠 아래로` 글꼴 크기를 줄이면 훨씬 선명한 고해상도 3D 화면으로 즐길 수 있습니다.
- **구형 파란색 PowerShell 창**: 글꼴 폭 문제로 HD 하프블럭이 어긋나면 `G` 키를 눌러 **트루컬러 아스키 모드**로 전환해 주세요.
