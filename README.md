<div align="center">

# 🏍️ Days Gone (PC) — Complete Unreal Engine 4.11 C++ SDK & Reflection Dump

[![Latest Release](https://img.shields.io/github/v/release/Mohamed-Moslem-Allouch/Days-Gone-SDK?style=for-the-badge&color=brightgreen)](https://github.com/Mohamed-Moslem-Allouch/Days-Gone-SDK/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Mohamed-Moslem-Allouch/Days-Gone-SDK/total?style=for-the-badge&color=blue)](https://github.com/Mohamed-Moslem-Allouch/Days-Gone-SDK/releases)
[![Unreal Engine](https://img.shields.io/badge/Unreal%20Engine-4.11%20(Bend%20Fork)-0E1128?style=for-the-badge&logo=unrealengine)](https://www.unrealengine.com/)
[![Classes](https://img.shields.io/badge/Classes-5%2C686-10b981?style=for-the-badge)]()
[![Structs](https://img.shields.io/badge/Structs-1%2C897-22c55e?style=for-the-badge)]()
[![Functions](https://img.shields.io/badge/Functions-29%2C301-f97316?style=for-the-badge)]()
[![Properties](https://img.shields.io/badge/Properties-55%2C157-eab308?style=for-the-badge)]()

**Byte-exact, production-ready Unreal Engine 4.11 C++ SDK, `GObjects` / `GNames` offsets, and Dumper-7 style 4-tier reflection headers for *Days Gone* (PC) — built for ASI mods, native hooks, and reverse engineering.**

<p>
  <a href="https://github.com/Mohamed-Moslem-Allouch/Days-Gone-SDK/releases/latest"><strong>⬇ Download DaysGone_SDK.7z (v1.0.0)</strong></a>
  &nbsp;·&nbsp;
  <a href="#-key-engine-offsets--reversing-notes">Engine Offsets</a>
  &nbsp;·&nbsp;
  <a href="#-architecture--sdk-coverage">SDK Coverage</a>
  &nbsp;·&nbsp;
  <a href="#-quick-start-c-integration">C++ Integration</a>
  &nbsp;·&nbsp;
  <a href="#-repository-structure">Structure</a>
</p>

</div>

> 💡 Want to see this SDK and Bend Engine research in action? Check out [**Theys Gone (Windows Enhanced Co-Op Edition)**](https://github.com/Mohamed-Moslem-Allouch/theys-gone) — our two-player co-op ASI mod for *Days Gone* (PC).

---

## 📊 Architecture & SDK Coverage

Reverse-engineered directly from live runtime memory of **Days Gone (PC)** running on Bend Studio's proprietary fork of **Unreal Engine 4.11**:

| Metric / Component | Value / Format |
| :--- | :--- |
| **Total Reflected Classes** | **5,686** (`BendGame`, `Engine`, `CoreUObject`, `UMG`, `AIModule`, `SlateCore`, `Game_Blueprints`, etc.) |
| **Total Script Structs** | **1,897** (`FVector`, `FRotator`, `FHitResult`, gameplay structs) |
| **Total Callable Functions** | **29,301** auto-wrapped `ProcessEvent` callers |
| **Total Mapped Properties** | **55,157** with 100% byte-exact offsets, bitfield flags, and struct padding (`Pad_X[...]`) |
| **Package Format** | Clean Dumper-7 style **4-Tier Architecture** across **47 packages** (`_classes.hpp`, `_structs.hpp`, `_parameters.hpp`, `_functions.cpp`) |
| **Cooked Blueprints** | Consolidated cleanly into `Game_Blueprints_*` instead of thousands of fragmented folders |

---

## 🔍 Key Engine Offsets & Reversing Notes

Days Gone uses a heavily customized **UE 4.11** fork with non-stock internal field offsets:

| Engine Component | RVA / Offset | Reverse Engineering Detail |
| :--- | :--- | :--- |
| **`GObjects` (`FUObjectArray`)** | `DaysGone.exe + 0x4C12290` | Root array managing all live `UObject` instances. |
| **`GNames` (Chunked Array)** | `DaysGone.exe + 0x4AA22F8` | Pointer in `.data` to the chunked table of `172,320` engine names. |
| **`UProperty::Offset_Internal`** | `+0x50` | Byte offset inside `UProperty` storing member offsets. |
| **`FNameEntry` String Offset** | `+0x12` | Custom 16-bit field inserted before the ANSI/wide string (stock UE 4.10/4.11 is `+0x10`). |

---

## 🚀 Quick Start (C++ Integration)

1. Download [**`DaysGone_SDK.7z`**](https://github.com/Mohamed-Moslem-Allouch/Days-Gone-SDK/releases/latest) or clone this repository.
2. Add the `SDK/` directory to your C++ project's include paths.
3. Include the master header and call native gameplay methods or modify fields directly in an internal hook / ASI mod:

```cpp
#include "SDK/SDK.hpp"

void ApplyPlayerAndBikeTweaks() {
    // Access Deacon's live player pawn
    if (SDK::BendPlayerPawn* Deacon = GetLocalDeacon()) {
        Deacon->DodgeStaminaCost = 0.0f;         // Zero stamina cost on dodge roll
        Deacon->VehicleManualAimHoldTime = 0.0f; // Instant manual bike aim
        Deacon->NoOutlineWhenHiding = true;      // Stealth enhancement
    }

    // Access and repair Deacon's Drifter Bike via ProcessEvent wrappers
    if (SDK::BendMotorcycle* Bike = GetLocalBike()) {
        Bike->RepairVehicle();
        Bike->SetFuel(100.0f);
    }
}
```

---

## 📂 Repository Structure

```text
Days-Gone-SDK/
├── SDK/
│   ├── Basic.hpp                       # Core UE types (FName, FString, FText, TArray, UObject, UClass, UFunction)
│   ├── SDK.hpp                         # Master include header
│   ├── BendGame_{classes,structs,parameters}.hpp & _functions.cpp  # Deacon, Motorcycle, Weapons, Missions
│   ├── Engine_{classes,structs,parameters}.hpp & _functions.cpp    # AActor, APawn, ACharacter, World
│   ├── Game_Blueprints_{classes,structs,parameters}.hpp & _functions.cpp
│   └── ...                             # 47 cleanly organized UE4 packages
└── Tools/
    └── generate_sdk.py                 # Python SDK code generator
```

---

## 👤 Author & Disclaimer

- **Developed & Maintained by:** [**Mohamed Moslem Allouch**](https://github.com/Mohamed-Moslem-Allouch)

*This SDK is intended for educational reverse engineering, single-player modding, and technical research. Days Gone is © Sony Interactive Entertainment LLC and Bend Studio.*
