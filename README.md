# 📊 UIKit TableView & CollectionView Demo

A UIKit project demonstrating `UITableView` and `UICollectionView` side by side — covering delegate/datasource patterns, custom cells, and diffable data sources.

---

## 🤔 What this is

This project walks through both major UIKit list views: `UITableView` for vertical scrolling lists with sections and swipe actions, and `UICollectionView` for grid and custom layouts. It covers `UITableViewDataSource`, `UICollectionViewDiffableDataSource`, custom `UITableViewCell` and `UICollectionViewCell` subclasses, and cell reuse.

## ✅ Why you'd use it

- **UITableView** — sections, headers, swipe-to-delete, and custom cell layouts
- **UICollectionView** — grid layout with `UICollectionViewFlowLayout`
- **Diffable data source** — modern snapshot-based updates for both table and collection views
- **Custom cells** — `UITableViewCell` and `UICollectionViewCell` subclasses with programmatic layout
- **Cell reuse** — `dequeueReusableCell` patterns done correctly

## 📺 Watch on YouTube

[![Watch on YouTube](https://img.shields.io/badge/YouTube-Watch%20the%20Tutorial-red?style=for-the-badge&logo=youtube)](https://youtu.be/HQsSiBP-Z1g)

> This project was built for the [NoahDoesCoding YouTube channel](https://www.youtube.com/@NoahDoesCoding97).

---

## 🚀 Getting Started

### 1. Clone the Repo
```bash
git clone https://github.com/NDCSwift/UIKitTableViewCollectionViewDemo.git
cd UIKitTableViewCollectionViewDemo
```

### 2. Open in Xcode
- Double-click `TableViewCollectionViewDemo.xcodeproj`

### 3. Set Your Development Team
In Xcode: **TARGET → Signing & Capabilities → Team**

### 4. Update the Bundle Identifier
Change `com.example.MyApp` to a unique identifier (e.g., `com.yourname.TableViewDemo`).

---

## 🛠️ Notes

- No storyboards — all layout is programmatic.
- If you see a code signing error, check that Team and Bundle ID are set.

## 📦 Requirements

- iOS 16+
- Xcode 15+
- Swift 5.9+

---

📺 [Watch the guide on YouTube](https://youtu.be/HQsSiBP-Z1g)
