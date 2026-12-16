# Unity Slot Machine

A classic three-reel slot machine built in Unity and C#.

## Game Overview

Pull the lever to spin three reels. You win when all three symbols on the centre pay line match.

- **Engine:** Unity 6.3 LTS (6000.3.8f1), Universal Render Pipeline (2D)
- **Target:** WebGL
- **Starting balance:** 1000 credits
- **Bet options:** 10, 20, 50, 100

### Controls

| Action | Control |
| --- | --- |
| Spin | Click the lever |
| Change bet | **+** / **-** buttons |
| Spin automatically | **Auto Spin** toggle |
| Restart when out of credits | **Restart** button, then confirm |

### Paytable

A win pays `bet x multiplier`. The bet is deducted when the spin starts.

| Three of a kind | Multiplier | Chance per reel | Chance per spin |
| --- | --- | --- | --- |
| BAR | 6x | 40% | 6.4% |
| Bell | 12x | 30% | 2.7% |
| Cherry | 24x | 20% | 0.8% |
| Seven | 60x | 10% | 0.1% |

The overall hit rate is **10%** and the theoretical return to player (RTP) is **96%**.

## Running the WebGL Build

The build is in `Build/WebGL`. Serve it over HTTP, as opening `index.html` directly will not work.

1. Clone the repository.
2. Run:
   ```bash
   cd Build/WebGL
   python -m http.server 8000
   ```
3. Open `https://chandana-r.itch.io/slot-machine?secret=uJDeGp6pDEwTv1JbmDRcG12DM` in a browser.

To open the project in the editor, add the repository folder in Unity Hub and open `Assets/Scenes/Main.unity`.

## Bonus Features

- **Lever animation** on every spin.
- **On-screen paytable.**
- **Auto Spin**, which switches off when the balance cannot cover the bet.
- **Adjustable bet**, locked while the reels are spinning.
- **Win count-up** and separate spin and win sounds.
- **Restart popup** when the balance is below the lowest bet.
- **RTP simulator:** right-click the `PayoutTable` asset and choose **Simulate 100k spins**.

## Approach

**Outcome first, animation second.** The pay line symbols are picked before the reels stop, so animation timing does not decide who wins. Each spin deducts the bet, picks one symbol per reel, spins and stops the reels from left to right, then evaluates and pays out.

**Weighted randomness.** `RngService` uses `System.Random` with a weight per symbol, and each reel is drawn independently. A real-money game would need a certified, secure RNG.

**Reel animation.** Reels are animated in code. Each reel recycles five slots and stops with a cubic ease-out, a small overshoot and a settle. The lever uses an Animator with a `Pull` trigger.

**Data-driven symbols.** Each symbol is a `ScriptableObject` holding its sprite, weight, multiplier and display size, so odds and payouts can be changed in the Inspector.

**Separation of concerns.** `UIController` listens to events from the game logic, so the logic has no dependency on UI code.

| Class | Responsibility |
| --- | --- |
| `SlotMachine` | Runs the spin flow and raises events |
| `Reel` | Scrolls and stops one reel |
| `ReelSlot` | Displays one symbol |
| `RngService` | Weighted random selection |
| `WinEvaluator` | Win rules |
| `WalletModel` | Balance and bet |
| `UIController` | Buttons, text and lever trigger |
| `SymbolData`, `PayoutTable` | Symbol configuration |

## Project Structure

```
Assets/
├── Animations/          Lever animation and controller
├── Build/WebGL/         Build WebGL
├── Prefabs/             Reel slot prefab
├── Scenes/              Main scene
├── ScriptableSymbols/   Symbol and paytable assets
├── Scripts/
│   ├── Reels/           Game logic
│   ├── Scriptable/      ScriptableObject definitions
│   └── UI/              UI controller
├── Sounds/              Spin and win audio
└── UI/                  Slot machine and button art
```
