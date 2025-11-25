# CLAUDE.md - Fat Cat Rhyming Game

## Project Overview

**Fat Cat Rhyming Game** is an iOS mobile game built on the concept of "Hink Pinks" - rhyming word puzzles where players solve riddles with two-word rhyming answers. This is a legacy iOS project built with Swift 2.0 and Xcode 7.3, targeting iOS 8.0+.

**Status**: Published iOS app (legacy/maintenance mode)
**Technology**: Swift 2.0, UIKit, Core Data, Storyboards
**Architecture**: MVC (Model-View-Controller)

## Repository Structure

```
Fat-Cat-Rhyming-Game/
├── FatCat/                          # Main application source code
│   ├── AppDelegate.swift            # Application lifecycle & Core Data stack
│   ├── GlobalConstants.swift        # Color schemes and app-wide constants
│   ├── Base.lproj/
│   │   ├── Main.storyboard         # Main UI storyboard
│   │   └── LaunchScreen.xib        # Launch screen
│   ├── Images.xcassets/            # App icons and image assets
│   ├── Level[1-8]JSON.json         # Game data (questions, answers, hints)
│   ├── correctDing.mp3             # Correct answer sound effect
│   ├── levelcomplete.wav           # Level completion sound
│   │
│   ├── View Controllers:
│   │   ├── HomeScreenVC.swift      # Home screen
│   │   ├── LevelSelectVC.swift     # Level selection (8 levels)
│   │   ├── StageSelectVC.swift     # Stage selection (20 per level)
│   │   ├── PlayScreenVC.swift      # Main game screen
│   │   ├── HintScreenVC.swift      # Hint display
│   │   ├── LevelCompletedVC.swift  # Level completion screen
│   │   ├── CompletedLevelVC.swift  # Completion state
│   │   └── InAppPurchaseVCViewController.swift  # IAP for hints
│   │
│   ├── Views/Cells:
│   │   ├── LevelTableViewCell.swift
│   │   ├── StageSelectViewCell.swift
│   │   └── InAppPurchaseViewCell.swift
│   │
│   ├── Models:
│   │   ├── HinkPink.swift          # Game data model (mostly empty)
│   │   ├── RhymeData.swift         # Rhyme data structure
│   │   ├── LevelData.swift         # Level data structure
│   │   ├── Product.swift           # IAP product model
│   │   └── pushLeftData.swift      # Navigation data
│   │
│   └── Utilities:
│       └── Reachability.swift      # Network connectivity checking
│
├── FatCat.xcodeproj/               # Xcode project configuration
├── FatCatTests/                     # Test files
│   └── FatCatTests.swift
├── GameData.xcdatamodeld/          # Core Data model definition
├── GameData.swift                   # Core Data entity
├── Screenshots/                     # App Store screenshots
├── BIGJOHN.otf                     # Custom font
├── SlimJoe.otf                     # Custom font
└── README.md                        # User-facing documentation
```

## Tech Stack

### Core Technologies
- **Language**: Swift 2.0 (legacy)
- **Minimum iOS**: 8.0+
- **IDE**: Xcode 7.3
- **UI Framework**: UIKit with Storyboards
- **Persistence**: Core Data (SQLite)
- **Audio**: AVFoundation

### Key Frameworks Used
- `UIKit` - UI components and view controllers
- `CoreData` - Game progress persistence
- `AVFoundation` - Audio playback
- `iAd` - Banner advertisements
- `StoreKit` - In-App Purchases (implied)

### Custom Fonts
- BIGJOHN.otf
- SlimJoe.otf

## Architecture & Code Organization

### MVC Pattern

The app follows a classic MVC architecture:

**Models**:
- Core Data entities for game progress tracking
- JSON-based level data (Level[1-8]JSON.json)
- Lightweight Swift structs for data transfer

**Views**:
- Storyboard-based UI (Main.storyboard)
- Custom UITableViewCell and UICollectionViewCell subclasses
- Programmatic color theming per level

**Controllers**:
- Dedicated ViewController for each screen
- AppDelegate handles Core Data stack and game state

### Data Flow

1. **App Launch** (`AppDelegate.swift:20-36`):
   - Check if first run via `NSUserDefaults`
   - Initialize Core Data with 140 game items (7 levels × 20 items)
   - Post-update data migration for levels 8-20

2. **Level Selection** (`LevelSelectVC.swift`):
   - Display 8 levels with progress tracking
   - Lock levels until previous level has 18/20 completed
   - Color-coded levels using `Constants.FCColors`

3. **Stage Selection** (`StageSelectVC.swift`):
   - UICollectionView displaying 20 stages per level
   - Load level-specific JSON data
   - Show completion status from Core Data

4. **Gameplay** (`PlayScreenVC.swift:33-162`):
   - Display riddle/question
   - Text field for answer input
   - Real-time answer validation (case-insensitive)
   - Play sound effects on correct answer
   - Auto-advance to next question
   - Mark completion in Core Data

5. **Hints** (`HintScreenVC.swift`):
   - Consumable hint system (5 free hints)
   - In-App Purchase for additional hints

## Core Data Schema

### GameData Entity
Located in `GameData.xcdatamodeld/`

```swift
GameData {
    id: Int          // Unique identifier (0-139 for initial 140 items)
    level: Int       // Level number (1-8)
    item: Int        // Item/stage within level (1-20)
    completed: Bool  // Completion status
}
```

### Core Data Operations

**Initialize Data** (`AppDelegate.swift:59-85`):
- Creates 140 records on first launch
- Additional migration for levels 8-20 in updates

**Mark Completed** (`AppDelegate.swift:87-126`):
```swift
appDel.markCompleted(levelNumber, item: stageNumber)
```

**Check Progress** (`AppDelegate.swift:128-142`):
```swift
let completed = appDel.completedInLevel(levelNumber)  // Returns count
```

## Game Data Format

### JSON Structure (Level[1-8]JSON.json)

Each level has 20 riddles in JSON format:

```json
[
  {
    "question": "Large Feline",
    "answer": "Fat Cat",
    "hint": "Fat",
    "level": 1,
    "item": 1,
    "completed": false,
    "id": 0
  },
  ...
]
```

**Fields**:
- `question`: The riddle text displayed to user
- `answer`: Two-word rhyming answer (case-insensitive matching)
- `hint`: First word hint (consumable)
- `level`: Level number (1-8)
- `item`: Position in level (1-20)
- `completed`: Not used (tracked in Core Data instead)
- `id`: Global unique ID

## UI/UX Conventions

### Color Theming

Each level has a unique color scheme defined in `GlobalConstants.swift:14-24`:

```swift
Level 1: kFCRed          (237, 106, 90)
Level 2: kFCLightBlue    (155, 193, 188)
Level 3: kFCGreen        (86, 145, 108)
Level 4: kFCYellow       (227, 181, 5)
Level 5: kFCDarkBlue     (65, 106, 138)
Level 6: kFCGrey         (155, 160, 149)
Level 7: kFCPurple       (80, 62, 104)
Level 8: kFCLightRed     (229, 152, 155)
```

Colors are applied to:
- Level labels
- Text fields
- Back buttons
- Collection view cells

### Navigation Flow

```
HomeScreenVC
    ↓
LevelSelectVC (TableView)
    ↓
StageSelectVC (CollectionView)
    ↓
PlayScreenVC
    ↓ (correct answer)
[Next question OR LevelCompletedVC]
```

Unwind segues return to previous screens.

### Audio Behavior

- `correctDing.mp3` - Plays on correct answer
- `levelcomplete.wav` - Plays when completing 20/20 in a level
- Audio respects mute setting in `NSUserDefaults` (`LevelSelectVC.swift:41-59`)

### Answer Validation

`PlayScreenVC.swift:89-163`:
- Case-insensitive comparison
- Triggered on text field change
- Exact match required (no fuzzy matching)
- Auto-dismisses keyboard on correct answer
- 0.85 second delay before advancing

## Development Workflows

### Building & Running

1. **Requirements**:
   - macOS with Xcode 7.3 installed
   - iOS Simulator or physical device with iOS 8.0+

2. **Open Project**:
   ```bash
   open FatCat.xcodeproj
   ```

3. **Build & Run**:
   - Select target device/simulator
   - Cmd+R to build and run

### Testing

- Unit tests located in `FatCatTests/FatCatTests.swift`
- Run tests: Cmd+U in Xcode

### Core Data Debugging

To reset Core Data (clear all progress):
1. Delete app from simulator/device
2. Reinstall (Core Data initializes fresh)

Or manually:
- Delete `NSUserDefaults` keys: `hasRunKey`, `hasRunPostUpdateKey`
- Delete app sandbox SQLite file

## Key Conventions for AI Assistants

### Code Style

1. **Swift 2.0 Syntax**:
   - Uses `var` for mutability (not `let` everywhere)
   - Old-style `try-catch` with `var error: NSError?`
   - Force unwrapping common (`as!`, `!`)
   - `++` operator (removed in Swift 3)

2. **Naming Conventions**:
   - ViewControllers: `ScreenNameVC.swift`
   - View Cells: `ComponentNameCell.swift`
   - Constants: `kFCColorName` (Hungarian notation)

3. **Force Unwrapping**:
   - Heavy use of `!` - this is intentional for this codebase
   - AppDelegate access: `UIApplication.sharedApplication().delegate as! AppDelegate`

### Common Patterns

1. **Passing Data Between VCs**:
   ```swift
   override func prepareForSegue(segue: UIStoryboardSegue, sender: AnyObject!) {
       let destinationVC = segue.destinationViewController as! NextVC
       destinationVC.selectedData = self.data
   }
   ```

2. **Core Data Access**:
   ```swift
   let appDel = UIApplication.sharedApplication().delegate as! AppDelegate
   let context = appDel.managedObjectContext!
   ```

3. **JSON Loading**:
   ```swift
   let url = NSBundle.mainBundle().URLForResource("Level1JSON", withExtension: "json")!
   let data = NSData(contentsOfURL: url)!
   let json = try? NSJSONSerialization.JSONObjectWithData(data, options: [])
   ```

### When Making Changes

1. **Preserve Swift 2.0 Syntax**:
   - Don't modernize to Swift 5+ syntax
   - Keep deprecated APIs if they work
   - Maintain existing code style

2. **Test on iOS 8+ Simulators**:
   - App targets iOS 8.0 minimum
   - Use APIs available in iOS 8

3. **Respect MVC Separation**:
   - Keep business logic in VCs (legacy pattern here)
   - Models are lightweight
   - Storyboard defines UI structure

4. **Maintain Color Consistency**:
   - Always use `Constants.FCColors` for theming
   - Each level must have distinct color

5. **Core Data Integrity**:
   - Never delete Core Data without migration path
   - `id` must be unique across all items
   - Preserve level/item numbering (1-indexed)

### Common Pitfalls

1. **Don't modify JSON structure** without updating:
   - Core Data initialization logic
   - Parsing code in view controllers
   - `id` sequencing

2. **Audio file paths** are case-sensitive:
   - `correctDing.mp3` (not `correctding.mp3`)
   - Bundle loading expects exact filenames

3. **Level unlocking logic** (`LevelSelectVC.swift:90-101`):
   - Requires 18/20 from previous level
   - Level 1 always unlocked

4. **Unwind segues** are used for navigation back:
   - Don't remove `@IBAction func unwindToSegue`
   - Storyboard connections depend on these

### Performance Considerations

- JSON loaded per-level (not all at once)
- Core Data fetch requests use predicates
- Collection view cells reused efficiently
- Audio files loaded lazily

### Legacy Code Notes

This codebase is acknowledged as "a little messy" (README.md:8) but functional:
- Some Swift files nearly empty (HinkPink.swift)
- Print statements left in for debugging
- Commented-out code blocks present
- Inconsistent error handling

**When refactoring**:
- Prioritize backwards compatibility
- Test thoroughly on iOS 8 simulator
- Don't break Core Data migrations

## File Modification Guidelines

### Safe to Modify
- JSON files (add more levels/questions)
- `GlobalConstants.swift` (add colors, constants)
- Individual VC files (enhance features)
- Image assets in `Images.xcassets/`

### Modify with Caution
- `AppDelegate.swift` Core Data stack
- Storyboard files (can break navigation)
- Info.plist (affects app bundle)

### Do Not Modify
- Font files (BIGJOHN.otf, SlimJoe.otf)
- Core Data model (requires migration)
- Audio files (unless replacing with same format)

## Adding New Features

### Adding a New Level

1. Create `Level9JSON.json` with 20 riddles
2. Add color to `GlobalConstants.swift`:
   ```swift
   static let kFCLevel9: UIColor = UIColor(...)
   ```
3. Update `levelColors` dictionary in VCs
4. Add back button image: `backButtonLevel9.png`
5. Update Core Data initialization in `AppDelegate.swift`:
   ```swift
   for i in 1...9 {  // was 1...8
   ```
6. Handle migration for existing users

### Adding Sound Effects

1. Add audio file to project bundle
2. Update `PlayScreenVC.swift` to load:
   ```swift
   let soundURL = NSURL(fileURLWithPath: NSBundle.mainBundle()
       .pathForResource("soundName", ofType: "mp3")!)
   ```

### Modifying UI

- Open `Main.storyboard` in Xcode Interface Builder
- Maintain existing segue identifiers
- Preserve IBOutlet connections
- Test all navigation paths

## NSUserDefaults Keys

```swift
"numberofHintsKey"      // Int: Available hints (default: 5)
"hasRunKey"             // Bool: First launch flag
"hasRunPostUpdateKey"   // Bool: Post-update migration flag
"muted"                 // Bool: Audio mute state
```

## Common Tasks

### Reset Game Progress
Delete NSUserDefaults keys and reinstall app.

### Change Starting Hints
`AppDelegate.swift:24`:
```swift
self.defaults.setValue(10, forKey: Constants.userConstants.numberOfHints)
```

### Adjust Level Unlock Threshold
`LevelSelectVC.swift:91`:
```swift
if previousNumberCompleted >= 15 {  // was 18
```

### Modify Answer Validation
`PlayScreenVC.swift:97`:
```swift
if self.textfieldColor.text?.lowercaseString.contains(correctAnswer!) ?? false {
    // Fuzzy matching instead of exact
}
```

## Debugging Tips

1. **Core Data issues**: Check console for NSError logs
2. **JSON parsing fails**: Validate JSON syntax online
3. **Segue not firing**: Verify storyboard identifier matches code
4. **Audio not playing**: Check file exists in bundle, mute state
5. **Colors wrong**: Ensure using `Constants.FCColors`, not hardcoded

## External Dependencies

**None** - This is a pure UIKit/Foundation project with no external package managers (CocoaPods, Carthage, SPM).

Only Apple frameworks are used:
- UIKit
- CoreData
- AVFoundation
- iAd (deprecated but functional in legacy iOS)
- StoreKit (for IAP)

## Git Workflow

- Main branch: `main` (or `master` - check with `git branch`)
- Feature branches: Create from main
- Commit messages: Descriptive, present tense
- Push to origin before creating PRs

## Contact & Ownership

- **Developer**: Eno Reyes
- **Copyright**: 2015 Mayan Robot
- **License**: MIT (see LICENSE file)
- **GitHub**: https://github.com/enoreyes

## Additional Resources

- [App Store Listing](https://itunes.apple.com/us/app/fat-cat-rhyming-game/id1039647698?mt=8)
- [Swift 2.0 Documentation](https://developer.apple.com/documentation/swift)
- [UIKit Framework Reference](https://developer.apple.com/documentation/uikit)
- [Core Data Programming Guide](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/CoreData/)

---

**Last Updated**: 2025-11-25
**Codebase Version**: iOS 8.0+, Swift 2.0, Xcode 7.3
