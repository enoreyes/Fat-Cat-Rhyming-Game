# Fat Cat Rhyming Game
> A simple rhyming game built on the idea of Hink Pinks.

[![Swift Version][swift-image]][swift-url]
[![License][license-image]][license-url]
[![Platform](https://img.shields.io/cocoapods/p/LFAlertController.svg?style=flat)](http://cocoapods.org/pods/LFAlertController)

This was my first project in my journey into iOS development. The code is a little messy to be completely honest but everything works as expected and it looks pretty good in the scheme of things. Download it [here](https://itunes.apple.com/us/app/fat-cat-rhyming-game/id1039647698?mt=8)

## ⚠️ Legacy Codebase Notice

This project was built with **Swift 2.0** and **iOS 8** in 2015. It contains deprecated APIs that require modernization to run on current iOS versions:
- **iAd framework** (removed by Apple)
- **Social framework** (deprecated)
- **Legacy Swift syntax** (++, old error handling, etc.)

See the code analysis documentation for a full list of modernization needs.

![Fat Cat Screenshot 1](/Screenshots/392x696bb.jpg?raw=true "Fat Cat Screenshot 1") ![Fat Cat Screenshot 2](/Screenshots/392x696bb-1.jpg?raw=true "Fat Cat Screenshot 2") ![Fat Cat Screenshot 3](/Screenshots/392x696bb-2.jpg?raw=true "Fat Cat Screenshot 3") ![Fat Cat Screenshot 4](/Screenshots/392x696bb-3.jpg?raw=true "Fat Cat Screenshot 4")



## Features

- [x] IAP to purchase hints
- [x] MVC Framework
- [x] Social sharing features
- [x] Autolayout friendly
- [x] 8 levels with 20 puzzles each
- [x] Core Data for game progress tracking
- [x] Progressive level unlocking system
- [x] Audio feedback for correct answers

## Tech Stack

- **Language**: Swift 2.0 (legacy - requires migration to Swift 5+)
- **Persistence**: Core Data
- **Data Format**: JSON for level content
- **Architecture**: MVC (Model-View-Controller)

## Original Requirements (2015)

- iOS 8.0+
- Xcode 7.3

## Current Requirements (for modernization)

- iOS 13.0+ recommended
- Xcode 14+
- Swift 5.x migration needed

## Project Structure

```
FatCat/
├── AppDelegate.swift          # App lifecycle & Core Data stack
├── ViewControllers/
│   ├── HomeScreenVC.swift     # Main menu
│   ├── LevelSelectVC.swift    # Level selection table
│   ├── StageSelectVC.swift    # Puzzle selection grid
│   ├── PlayScreenVC.swift     # Main gameplay
│   ├── HintScreenVC.swift     # Hint purchase/display
│   └── LevelCompletedVC.swift # Level completion & sharing
├── Models/
│   ├── GameData.swift         # Core Data entity (completion tracking)
│   └── LevelData.swift        # Level metadata struct
├── Data/
│   └── Level[1-8]JSON.json    # Puzzle content (160 total)
└── GlobalConstants.swift      # Color themes & user defaults keys
```

## Known Issues & Technical Debt

- Force unwrapping throughout (50+ instances)
- iAd framework no longer functional
- Social framework deprecated
- Core Data saves in tight loops (performance issue)
- No IAP receipt validation (security risk)
- Duplicate code for level colors and JSON loading
- Magic numbers (18, 20) should be constants

## Meta

Eno Reyes – [@enoreyes](https://enoreyes.com) – enoreyes@gmail.com

[https://github.com/enoreyes](https://github.com/enoreyes/)

[swift-image]:https://img.shields.io/badge/swift-2.0-orange.svg
[swift-url]: https://swift.org/
[license-image]: https://img.shields.io/badge/License-MIT-blue.svg
[license-url]: LICENSE
[travis-image]: https://img.shields.io/travis/dbader/node-datadog-metrics/master.svg?style=flat-square
[travis-url]: https://travis-ci.org/dbader/node-datadog-metrics
[codebeat-image]: https://codebeat.co/badges/c19b47ea-2f9d-45df-8458-b2d952fe9dad
[codebeat-url]: https://codebeat.co/projects/github-com-vsouza-awesomeios-com
