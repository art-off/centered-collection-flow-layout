# CenteredCollectionFlowLayout

A custom `UICollectionViewLayout` that creates a centered, horizontally scrolling collection view with smooth zoom effects and snap-to-center behavior.

## Preview

https://github.com/user-attachments/assets/3cd2141b-b61f-443b-bf74-3b0788e9028d

## Features

- ✨ **Auto-centering**: Cells automatically snap to the center when scrolling stops
- 🎯 **Dynamic sizing**: Support for cells with different sizes
- 🔄 **Smooth transforms**: Animated zoom/slide effects as cells approach the center
- ⚡ **Fast deceleration**: Snappy scrolling behavior for better UX
- 📱 **iOS 13+**: Compatible with modern iOS versions
- 🎨 **Customizable**: Control spacing and offset through delegate protocol

## Requirements

- iOS 13.0+
- Swift 6.0+
- Xcode 15.0+

## Installation

### Swift Package Manager

Add the following to your `Package.swift` file:

```swift
dependencies: [
    .package(url: "https://github.com/yourusername/centered-collection-flow-layout.git", from: "1.0.0")
]
```

Or in Xcode:

1. File → Add Package Dependencies...
2. Enter the repository URL
3. Select version/branch
4. Add to your target

## Quick Start

```swift
import UIKit
import CenteredCollectionFlowFayout

class ViewController: UIViewController {

    private var collectionView: UICollectionView!
    private let layout = CenteredCollectionFlowLayout()

    override func viewDidLoad() {
        super.viewDidLoad()

        // Set up layout delegate
        layout.delegate = self

        // Create collection view
        collectionView = UICollectionView(frame: .zero, collectionViewLayout: layout)
        collectionView.dataSource = self

        // Add to view hierarchy
        view.addSubview(collectionView)
    }
}

// Implement the delegate
extension ViewController: CenteredCollectionFlowLayoutDelegate {

    func centeredCollecitonFlowLayout(sizeFor indexPath: IndexPath) -> CGSize {
        // Return size for each cell
        return CGSize(width: 150, height: 200)
    }

    func centeredCollectionFlowLayoutOffsetConstant() -> CGFloat {
        // Return offset from collection view edges
        return 30
    }
}
```

## Usage

### 1. Create the Layout

```swift
let layout = CenteredCollectionFlowLayout()
layout.delegate = self
```

### 2. Implement the Delegate Protocol

The `CenteredCollectionFlowLayoutDelegate` protocol requires two methods:

```swift
protocol CenteredCollectionFlowLayoutDelegate: AnyObject {

    /// Return the size for cell at given indexPath
    func centeredCollecitonFlowLayout(sizeFor indexPath: IndexPath) -> CGSize

    /// Return the offset from collection view horizontal edges
    func centeredCollectionFlowLayoutOffsetConstant() -> CGFloat
}
```

### 3. Dynamic Cell Sizes Example

```swift
extension ViewController: CenteredCollectionFlowLayoutDelegate {

    static let cellSizes: [CGSize] = [
        CGSize(width: 100, height: 100),
        CGSize(width: 250, height: 200),
        CGSize(width: 200, height: 300),
        CGSize(width: 50, height: 200),
        CGSize(width: 200, height: 150),
    ]

    func centeredCollecitonFlowLayout(sizeFor indexPath: IndexPath) -> CGSize {
        return Self.cellSizes[indexPath.item % cellSizes.count]
    }

    func centeredCollectionFlowLayoutOffsetConstant() -> CGFloat {
        return 30 // 30pt offset from edges
    }
}
```

## How It Works

### Centering Mechanism

The layout positions cells so that each one can be centered in the collection view:

1. **First cell**: Starts centered in the viewport
2. **Subsequent cells**: Positioned based on previous cell's position and size
3. **Spacing**: Calculated to allow each cell to reach the center
4. **Transforms**: Applied to create zoom effects as cells approach center

### Snap-to-Center

When scrolling stops, the layout automatically calculates which cell is closest to the center and adjusts the content offset to perfectly center that cell.

### Content Size

The total scrollable width is calculated to ensure the last cell can also reach the center position:

```
contentWidth = lastCellX + lastCellWidth + (collectionViewWidth - lastCellWidth) / 2
```

## API Reference

### CenteredCollectionFlowLayout

Main layout class that extends `UICollectionViewLayout`.

#### Properties

```swift
weak var delegate: CenteredCollectionFlowLayoutDelegate?
```

Set this to receive size and spacing information.

#### Overridden Methods

- `prepare()`: Calculates layout attributes for all cells
- `collectionViewContentSize`: Returns the total scrollable content size
- `layoutAttributesForElements(in:)`: Returns visible layout attributes
- `layoutAttributesForItem(at:)`: Returns attributes for specific item
- `targetContentOffset(forProposedContentOffset:withScrollingVelocity:)`: Implements snap-to-center
- `shouldInvalidateLayout(forBoundsChange:)`: Forces layout update on scroll
- `invalidateLayout(with:)`: Manages layout cache invalidation

### CenteredCollectionFlowLayoutDelegate

Protocol to provide layout configuration.

#### Required Methods

```swift
func centeredCollecitonFlowLayout(sizeFor indexPath: IndexPath) -> CGSize
```
Return the size for the cell at the given index path.

```swift
func centeredCollectionFlowLayoutOffsetConstant() -> CGFloat
```
Return the desired offset from the collection view's horizontal edges.

## Example Project

An example iOS application is included in the repository:

```
CenteredCollectionFlowLayoutExample/
└── CenteredCollectionFlowLayoutExample/
    ├── ViewController.swift
    ├── AppDelegate.swift
    └── ...
```

To run the example:

1. Clone the repository
2. Open `CenteredCollectionFlowLayoutExample.xcodeproj`
3. Build and run

The example demonstrates:
- Collection with 9 cells of varying sizes
- Visual helpers showing the center line and offset indicators
- Different colors for alternating cells

## Customization Tips

### Adjusting Scroll Speed

The layout uses `.fast` deceleration rate by default. This is set automatically in the `prepare()` method.

### Cell Alignment

Cells are aligned to the bottom of the collection view. To change this, modify the Y-position calculation in the layout.

### Transform Effects

The layout applies `CGAffineTransform` to create slide effects. The transform intensity is calculated based on the cell's normalized position (0.0 = left edge, 0.5 = center, 1.0 = right edge).

## Known Issues

- Method name has a typo: `centeredCollecitonFlowLayout` (should be `centeredCollectionFlowLayout`)
- Comments in code contain typos ("colleciton", "cellectionView")

## Testing

The project uses Swift Testing framework. To run tests:

```bash
swift test
```

Current test coverage is minimal. See [Test Coverage Analysis](docs/test-coverage.md) for areas that need improvement.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

### Areas for Contribution

- Improve test coverage
- Fix typos in public API (breaking change)
- Add vertical scrolling support
- Add customization options for transforms
- Performance optimizations

## License

[Specify your license here]

## Author

Created by Artem Rylov

## Acknowledgments

Special thanks to all contributors and users of this library.

---

If you find this library helpful, please consider giving it a ⭐️!
