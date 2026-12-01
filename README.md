# rectangle

A basic rectangle class for [Clay](https://github.com/mseminatore/clay).

A `Rectangle` is an x, y location (its top-left corner) along with a width and a height.
It can report its area, perimeter and center, test points and other rectangles for
containment and overlap, and be moved, resized, inflated or scaled in place.

## Install

```sh
clay bricks add github.com/mseminatore/clay-rect rectangle
```

Requires Clay 0.3.15 or later.

## Usage

```clay
import("rectangle")

r = Rectangle new(10, 20, 100, 50)

r toString        // Rectangle(x: 10, y: 20, width: 100, height: 50)
r x               // 10
r y               // 20
r width           // 100
r height          // 50
r area            // 5000
r perimeter       // 300
r isEmpty         // false
r center          // [60, 45]
r contains(10, 20) // true
```

## API

### Construction

| Method | Description |
| --- | --- |
| `Rectangle new(x, y, width, height)` | Create a rectangle with its top-left corner at `(x, y)`. |

### Properties and queries

| Method | Description |
| --- | --- |
| `x`, `y`, `width`, `height` | The rectangle's position and size. |
| `area` | `width * height`. |
| `perimeter` | `2 * (width + height)`. |
| `isEmpty` | `true` if the width or height is zero or negative. |
| `centerX`, `centerY` | The x or y coordinate of the center. |
| `center` | The center as `[centerX, centerY]`. |
| `contains(px, py)` | `true` if the point is inside the rectangle or on its edge. |
| `containsRect(other)` | `true` if `other` lies entirely within this rectangle. |
| `intersects(other)` | `true` if the rectangles overlap. Rectangles that only touch at an edge or corner count as intersecting. |
| `toString` | A string such as `Rectangle(x: 0, y: 0, width: 100, height: 50)`. |

### Modifying a rectangle

These methods change the rectangle in place and return it, so calls can be chained.

| Method | Description |
| --- | --- |
| `move(dx, dy)` | Shift the rectangle by `dx` and `dy`. |
| `resize(newWidth, newHeight)` | Set the width and height, keeping the position. |
| `inflate(dx, dy)` | Grow each side by `dx` horizontally and `dy` vertically. Negative values shrink it. The center stays fixed. |
| `scale(factor)` | Multiply the width and height by `factor`, keeping the top-left corner fixed. |

```clay
r = Rectangle new(10, 20, 30, 40)
r move(5, -7) inflate(5, 5)
r toString        // Rectangle(x: 10, y: 8, width: 40, height: 50)
```

### Combining rectangles

These methods return a new rectangle and leave both operands unchanged.

| Method | Description |
| --- | --- |
| `union(other)` | The smallest rectangle that contains both. |
| `intersection(other)` | The overlapping region, or `nil` if the rectangles don't intersect. Rectangles that only touch yield a rectangle with zero width or height. |

```clay
a = Rectangle new(0, 0, 20, 20)
b = Rectangle new(10, 10, 20, 20)

a union(b) toString          // Rectangle(x: 0, y: 0, width: 30, height: 30)
a intersection(b) toString   // Rectangle(x: 10, y: 10, width: 10, height: 10)
a intersection(Rectangle new(50, 50, 5, 5))   // nil
```

### Equality

`==` compares two rectangles. Two rectangles are equal if they have the same origin and
extent. Comparing with anything that isn't a rectangle gives `false`, and `!=` is the opposite.

```clay
Rectangle new(0, 0, 100, 50) == Rectangle new(0, 0, 100, 50)   // true
Rectangle new(0, 0, 100, 50) == Rectangle new(0, 0, 50, 50)    // false
Rectangle new(0, 0, 100, 50) == 0                              // false
```

### Errors

Methods that take numbers (`move`, `contains`, `resize`, `inflate`, `scale`) raise an error
if given a non-number. Methods that take a rectangle (`intersects`, `containsRect`, `union`,
`intersection`) raise an error if given anything else.

## Develop

```sh
clay tests/test_rectangle.clay       # a brick can import itself by name
```

`.github/workflows/test.yml` runs the tests on Linux, macOS and Windows for every push and
pull request on GitHub (it builds Clay from source; pin `CLAY_REF` to a release once you
depend on one). On another Git host, delete it.

## License

[MIT](LICENSE)
