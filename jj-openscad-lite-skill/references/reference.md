# OpenSCAD Reference

Combined condensed reference for OpenSCAD language, 3D/2D modeling, advanced features, and patterns.

---

## Language Reference

### Data Types

| Type | Example | Notes |
|------|---------|-------|
| Number | `42`, `3.14159`, `-10`, `1e-6` | Double-precision floating point |
| Boolean | `true`, `false` | Lowercase only |
| String | `"Hello"` | Double-quoted, no single quotes |
| Range | `[0:10]`, `[0:2:10]` | Inclusive start, inclusive end |
| List / Vector | `[1, 2, 3]` | 1D; can be nested |
| Undefined | `undef` | Explicitly undefined |

OpenSCAD is dynamically typed. Type errors are usually silent — operations on incompatible types produce `undef`.

### Variables

```openscad
x = 5;                    // assignment (immutable: no reassignment in same scope)
x = (width > 10) ? 20 : 5;  // conditional assignment (ternary)

// Variable scope: global (file-level), module/function local, let() block
// Self-reference is an error: a = a + 1; // ERROR
```

**Default parameters:**
```openscad
module box(w, h, d = 10) { ... }
function greet(name = "User") = str("Hello, ", name);
```

### Vectors / Lists

```openscad
v = [1, 2, 3];
first = v[0];             // 0-based indexing
last = v[-1];             // negative index from end
sub = v[1:2];             // range slice
p = [10, 20, 30];
px = p.x; py = p.y; pz = p.z;  // dot notation (up to 4 elements, variables only)

// Ranges (inclusive, step 1 by default)
[0:10]        // [0, 1, 2, ..., 10]
[0:2:10]      // [0, 2, 4, ..., 10]
[10:-2:0]     // [10, 8, 6, ..., 0]

concat([1, 2], [3, 4])    // [1, 2, 3, 4]
```

### Strings

```openscad
s = "Hello, OpenSCAD!";
newline = str("Line1", chr(10), "Line2");  // no escape sequences
len("abc")                // 3
str("A", "B", 42)         // "AB42"
chr(65)                   // "A"
chr([65, 66, 67])         // "ABC"
ord("A")                  // 65
search("bc", "abcde")     // [1] (index of first char of match)
search("needle", ["hay", "stack", "needle"])  // [2]

// Font: Liberation Sans, Liberation Serif, Liberation Mono
// Styles: Regular, Bold, Italic, Bold Italic
text("Hello", font = "Liberation Sans:style=Bold");
```

### Operators

**Arithmetical:** `+` `-` `*` `/` `%` (modulo) `^` (exponentiation). Also `+` for list concatenation.

**Vector ops (element-wise):**
```openscad
[1, 2, 3] + [4, 5, 6]     // [5, 7, 9]
[1, 2, 3] * 2             // [2, 4, 6]  (scalar)
[1, 2, 3] * [2, 3, 4]     // [2, 6, 12] (element-wise)
```

**Relational:** `<` `<=` `==` `!=` `>=` `>` (string comparison is lexicographic)

**Logical:** `&&` `||` `!` (short-circuit)

**Ternary:** `condition ? value_if_true : value_if_false` (can be nested)

No compound assignment operators (`+=`, `*=`, etc.). Variables are immutable.

**Precedence (high to low):** `()` > `!` unary `+-` > `^` > `* / %` > `+-` > `< <= > >=` > `== !=` > `&&` > `||` > `?:` > `=`

### The Undefined Value

`undef` from `5/0`, out-of-bounds index, type mismatches. Check with `is_undef(x)`.

### Control Flow

```openscad
// For loop (NOT imperative — no break/continue)
for (i = [0:10]) { ... }
for (i = [0:2:10]) { ... }         // step of 2
for (i = [1, 3, 7]) { ... }       // explicit list
for (i = [0:3], j = [0:3]) { ... } // NESTED (parallel, NOT product)
for (i = [0:3]) for (j = [0:3]) { ... } // PRODUCT (nested for)

// If (no else-if chain — use ternary for multi-branch)
if (condition) { ... }
if (condition) { ... } else { ... }

// Let (creates new scope)
let (x = 5, y = x * 2) { ... }

// Intersection for
intersection_for(i = [0:5]) { ... }
```

### Functions

```openscad
function add(a, b) = a + b;
function factorial(n) = (n <= 1) ? 1 : n * factorial(n - 1);

// Function literals (lambdas, since 2021.01)
f = function(x) x * 2;
result = f(5);    // 10

// Higher-order functions
function map(f, list) = [for (x = list) f(x)];
doubles = map(function(x) x * 2, [1, 2, 3]);  // [2, 4, 6]

// Closures
function make_adder(n) = function(x) x + n;
add5 = make_adder(5);
```

**Function restrictions:** Cannot have side effects (no geometry, no `echo`). Cannot nest definitions.

### Modules

```openscad
module box(w, h, d) { cube([w, h, d], center = true); }
box(10, 20, 5);

// Children system
module add_base() {
    translate([0, 0, -2]) linear_extrude(2) hull() projection() children();
}
add_base() { cube([10, 10, 5], center = true); }

// Children indexing
module select_first() { children(0); }
module distribute(spacing = 10) {
    for (i = [0:$children-1])
        translate([i * spacing, 0, 0]) children(i);
}

// Conditional children
module maybe_add() {
    if ($children > 0) children(); else cube(10);
}
```

### Include vs Use

| Feature | `include` | `use` |
|---------|-----------|-------|
| Modules/functions | Yes | Yes |
| Variables | Yes | No |
| Top-level geometry | Renders | Ignored |

Library search paths: (1) current file directory, (2) `~/.local/share/OpenSCAD/libraries`, (3) built-in.

---

## 3D Modeling

### 3D Primitives

```openscad
sphere(r = 10);  sphere(d = 20);
sphere(r = 10, $fn = 100);        // high resolution
sphere(r = 10, $fa = 5, $fs = 0.5); // adaptive

cube(10);                          // 10x10x10, corner at origin
cube(10, center = true);           // centered
cube([10, 20, 30], center = true);

cylinder(h = 20, r = 5);          // straight
cylinder(h = 20, r1 = 10, r2 = 5); // truncated cone
cylinder(h = 20, r = 5, $fn = 6);  // hexagonal prism

// polyhedron: faces defined CCW from outside
polyhedron(points = [...], faces = [...], convexity = 2);
```

**Face winding rule:** Faces must be CCW when viewed from outside. If inside-out, reverse vertex order.

### Transformations

```openscad
translate([10, 0, 0]) cube(5);
rotate([0, 0, 45]) cube([10, 5, 1]);   // Euler angles (XYZ order, degrees)
rotate(a = 45, v = [0, 0, 1]) cube(5); // axis-angle
scale([2, 1, 0.5]) sphere(10);
mirror([1, 0, 0]) cube([10, 5, 1]);    // [a,b,c] = normal of mirror plane
resize([20, 30, 10]) sphere(10);
resize([20, 0, 0], auto = [true, true, false]) sphere(10);
color("red") cube(10);
color("#ff0000") cube(10);             // hex
color([1, 0, 0, 0.5]) cube(10);       // RGBA
multmatrix(m) cube(10);                // 4x4 affine matrix
```

**Matrix format:** `[[xx,xy,xz,tx],[yx,yy,yz,ty],[zx,zy,zz,tz],[0,0,0,1]]`

**hull()** — convex hull of all children:
```openscad
hull() {
    translate([0, 0, 0]) sphere(r = 2);
    translate([10, 0, 0]) sphere(r = 2);
    translate([10, 10, 0]) sphere(r = 2);
    translate([0, 10, 0]) sphere(r = 2);
}
```

**minkowski()** — Minkowski sum (computationally expensive, use `hull()`/`offset()` when possible).

### CSG Operations

```openscad
union() { ... }                       // default if unspecified
difference() {
    cube(10, center = true);           // body
    cylinder(r = 3, h = 12, center = true); // hole
}
intersection() { ... }
```

### Resolution Control

```openscad
// Per-object (recommended) — $fn overrides $fa/$fs when set
sphere(r = 10, $fn = 100);    // exact segments
cylinder(r = 5, $fn = 6);     // hexagonal prism

// Adaptive: $fa = min angle (default 12°), $fs = min segment size (default 2mm)
// Set per-object to avoid global slowdown:
module precision_cylinder(r, h) {
    cylinder(r = r, h = h, $fn = max(30, ceil(2 * PI * r / 0.5)));
}
```

### Rendering & Animation

```openscad
// $preview: true in F5 (fast), false in F6 (full render)
if ($preview) cube(10); else cube(10, $fn = 100);

// render() — force render for complex CSG
render(convexity = 4) { difference() { sphere(10); cube(20, center = true); } }

// Animation: $t cycles 0 to 1
rotate([0, 0, $t * 360]) cube(10);
translate([0, 0, 10 * sin($t * 360)]) sphere(5);  // trig uses degrees!
```

### Importing 3D Geometry

```openscad
import("model.stl", convexity = 10);  // also .off, .amf, .3mf
// Imported models are not centered; translate to center manually.
```

### Surface (Heightmap)

```openscad
surface(file = "heightmap.dat", center = true);  // .dat: space-separated Z heights per row
surface(file = "heightmap.png", center = true);   // PNG: brightness = height
```

### Advanced 3D Techniques

```openscad
// Text on curved surface
module text_on_cylinder(text_str, r, h, font_size = 5) {
    circumference = 2 * PI * r;
    for (i = [0:len(text_str)-1]) {
        char_angle = i * font_size / circumference * 360;
        rotate([0, 0, char_angle])
            translate([r, 0, h])
                rotate([90, 0, 90])
                    linear_extrude(0.1)
                        text(text_str[i], size = font_size, font = "Liberation Sans");
    }
}

// Parametric spring
module spring(r, pitch, height, wire_r, turns) {
    steps = turns * 360;
    for (t = [0:steps]) {
        angle = t;
        z = t / 360 * pitch;
        translate([r * cos(angle), r * sin(angle), z])
            sphere(r = wire_r);
    }
}

// Fillet (edge rounding)
module fillet(r, length) {
    difference() {
        cube([r, r, length]);
        translate([r, r, -1]) cylinder(r = r, h = length + 2, $fn = 32);
    }
}
```

---

## 2D Subsystem

### 2D Primitives

```openscad
circle(r = 10, $fn = 6);     // hexagon; $fn=4 gives diamond, $fn=3 gives triangle
square([20, 10], center = true);
polygon(points = [[0,0], [10,0], [10,10], [0,10]]);

// Polygon with holes: outer CCW, inner CW
polygon(
    points = [[0,0], [10,0], [10,10], [0,10], [2,2], [8,2], [8,8], [2,8]],
    paths = [[0,1,2,3], [7,6,5,4]]  // outer CCW, hole CW
);
```

### Text

```openscad
text("Hello", size = 10, font = "Liberation Sans:style=Bold",
     halign = "center", valign = "center", spacing = 1.5);
// halign: "left", "center", "right"
// valign: "top", "center", "baseline", "bottom"
// direction: "ltr", "rtl", "ttb", "btt"
```

### Extrusion

```openscad
// linear_extrude: height, center, twist (degrees), slices, scale (taper)
linear_extrude(height = 20, twist = 180, scale = 0.1, slices = 100) square(10, center = true);

// rotate_extrude: angle (default 360). Profile must be in positive X half-plane.
rotate_extrude(angle = 270, $fn = 100) translate([10, 0, 0]) circle(r = 3);
```

### Projection

```openscad
projection() sphere(10);              // shadow onto XY plane
projection(cut = true) sphere(10);    // cross-section at Z=0
translate([0, 0, -5]) projection(cut = true) sphere(10);  // cut at specific height
```

### Import/Export 2D

```openscad
import("drawing.dxf", layer = "layer_name", convexity = 10);
import("logo.svg", dpi = 96);  // dpi controls SVG scaling
```

### 2D Boolean & Transformations

All 3D transformations work on 2D shapes (only X/Y apply). 2D also supports:

```openscad
// offset: r = round (Minkowski with circle), delta = sharp (Minkowski with square)
offset(r = 2) square(10, center = true);    // expand with rounded corners
offset(r = -2) circle(10);                  // contract
offset(delta = 2, chamfer = true) square(10, center = true);  // chamfered
```

### Useful 2D Patterns

```openscad
// Rounded rectangle
module rounded_rect(w, h, r) {
    hull() {
        translate([r, r]) circle(r);
        translate([w-r, r]) circle(r);
        translate([r, h-r]) circle(r);
        translate([w-r, h-r]) circle(r);
    }
}

// Ellipse
module ellipse(a, b) { scale([a, b]) circle(r = 1, $fn = 100); }

// Star
module star(outer_r, inner_r, points) {
    polygon([for (i = [0:points*2-1])
        (i % 2 == 0)
            ? [outer_r * cos(i * 180/points), outer_r * sin(i * 180/points)]
            : [inner_r * cos(i * 180/points), inner_r * sin(i * 180/points)]
    ]);
}

// Path operations
function circle_path(r, n = 32) = [for (i = [0:n-1]) [r * cos(i*360/n), r * sin(i*360/n)]];
```

---

## Advanced Features

### List Comprehensions

```openscad
// Generation
squares = [for (i = [0:10]) i * i];

// Conditional filter
evens = [for (i = [0:20]) if (i % 2 == 0) i];

// Let bindings
[for (i = [0:10]) let (j = i * 2) j + 1];

// Flatten with `each`
matrix = [[1, 2], [3, 4], [5, 6]];
flat = [for (row = matrix) each row];   // [1, 2, 3, 4, 5, 6]

// Product (all combinations)
grid = [for (x = [0:2]) for (y = [0:2]) [x, y]];

// Enumerate
chars = ["a", "b", "c"];
indexed = [for (i = [0:len(chars)-1]) [i, chars[i]]];

// Filter undef
function filter_undef(list) = [for (x = list) if (!is_undef(x)) x];

// Trailing commas are allowed in lists
list = [1, 2, 3,];  // OK
```

### Function Literals & Higher-Order Patterns

```openscad
// map, filter, reduce
function map(f, lst) = [for (x = lst) f(x)];
function filter(pred, lst) = [for (x = lst) if (pred(x)) x];
function reduce(f, lst, initial) =
    len(lst) == 0 ? initial : reduce(f, [for (i = [1:len(lst)-1]) lst[i]], f(initial, lst[0]));

// Closures / function factories
function make_adder(n) = function(x) x + n;
add5 = make_adder(5);

// Partial application / currying
function scale_by(s) = function(x, y) [x * s, y * s];
double = scale_by(2);
```

### Recursion

```openscad
// Tail recursion (list accumulation)
function sum(list, acc = 0, i = 0) =
    (i >= len(list)) ? acc : sum(list, acc + list[i], i + 1);

// Tree recursion
module recursive_tree(length, depth) {
    if (depth > 0) {
        cylinder(h = length, d = length/5);
        translate([0, 0, length]) {
            rotate([0, 0, 30]) recursive_tree(length * 0.7, depth - 1);
            rotate([0, 0, -30]) recursive_tree(length * 0.7, depth - 1);
        }
    }
}

// Menger sponge
module menger_sponge(size, n) {
    if (n == 0) cube(size, center = true);
    else {
        ns = size / 3;
        for (x = [-1:1], y = [-1:1], z = [-1:1])
            if (abs(x) + abs(y) + abs(z) <= 1)
                translate([x*ns, y*ns, z*ns]) menger_sponge(ns, n - 1);
    }
}
```

### Children System Patterns

```openscad
// Distribute children in a line
module distribute(spacing = 10) {
    for (i = [0:$children-1])
        translate([i * spacing, 0, 0]) children(i);
}

// Layout in a grid
module layout_grid(cols = 3) {
    for (i = [0:$children-1]) {
        col = i % cols; row = floor(i / cols);
        translate([col * 10, row * 10, 0]) children(i);
    }
}

// Stacking with cumulative Z offset
function vecsum(v, until = -1) = [
    for (a = 0, b = v[0]; a < (until > 0 ? until : len(v)); a = a + 1, b = b + (v[a] == undef ? 0 : v[a])) b
];
function z_offset_from_vec(v, i) = i == 0 ? 0 : vecsum(v, i)[len(vecsum(v, i)) - 1];

module translate_z_stack(stack_v) {
    for (i = [0:$children-1])
        translate([0, 0, z_offset_from_vec(stack_v, i)]) children(i);
}
```

### Vector Math Utilities

```openscad
function vadd(a, b) = [a[0]+b[0], a[1]+b[1], a[2]+b[2]];
function vsub(a, b) = [a[0]-b[0], a[1]-b[1], a[2]-b[2]];
function vmul(a, s) = [a[0]*s, a[1]*s, a[2]*s];
function vdot(a, b) = a[0]*b[0] + a[1]*b[1] + a[2]*b[2];
function vlen(v) = sqrt(v[0]*v[0] + v[1]*v[1] + v[2]*v[2]);
function vnorm(v) = let(l = vlen(v)) l > 0 ? [v[0]/l, v[1]/l, v[2]/l] : [0,0,0];
function vlerp(a, b, t) = vadd(vmul(a, 1-t), vmul(b, t));

// Matrix utilities
function translation_matrix(t) = [[1,0,0,t[0]],[0,1,0,t[1]],[0,0,1,t[2]],[0,0,0,1]];
function rotation_z_matrix(angle) = [[cos(angle),-sin(angle),0,0],[sin(angle),cos(angle),0,0],[0,0,1,0],[0,0,0,1]];
```

### Emboss Text on Surface

```openscad
module emboss_text(text_str, size=5) {
    difference() {
        children();
        translate([0, 0, -0.5])
            linear_extrude(1) mirror([1, 0, 0]) text(text_str, size=size, halign="center");
    }
}
// Usage: emboss_text("Hello") cube([30, 10, 2]);
```

---

## Tips and Patterns

### Parametric Design

```openscad
// BAD: magic numbers
module bad_box() { cube([9, 9, 3]); }

// GOOD: parametric with derived dimensions
bolt_d = 5; clearance = 0.5; wall = 2;
hole_d = bolt_d + clearance;     // derived
outer_d = hole_d + 2 * wall;     // derived
```

### Project Structure

```
project/
├── main.scad              # Assembly view
├── config.scad            # Global parameters
├── parts/
│   └── part_a.scad        # Individual parts
├── lib/
│   ├── utils.scad         # Utility functions/modules
│   └── hardware.scad      # Hardware models
└── output/                # Exported STL files
```

### Hardware Library Pattern

```openscad
module bolt(d, length, head_d, head_h) {
    cylinder(d = d, h = length, $fn = 24);
    translate([0, 0, length]) cylinder(d = head_d, h = head_h, $fn = 24);
}
module m3_bolt(length) { bolt(d = 3, length = length, head_d = 5.5, head_h = 2); }
module nut(d, thickness) { cylinder(d = d, h = thickness, $fn = 6); }
module m3_nut() { nut(d = 6.2, thickness = 2.4); }
```

### Common Idioms

```openscad
// Rounded cube
module rounded_cube(size, r) {
    hull() {
        for (x = [r, size[0]-r]) for (y = [r, size[1]-r]) for (z = [r, size[2]-r])
            translate([x, y, z]) sphere(r);
    }
}

// Fillet (2D quarter circle)
module fillet_2d(r) { difference() { square(r); translate([r, r]) circle(r); } }

// Chamfer
module chamfer_2d(size) { polygon([[0, 0], [size, 0], [0, size]]); }

// Parametric mounting holes
module mounting_holes(positions, hole_d, depth) {
    for (pos = positions) translate(pos) cylinder(d = hole_d, h = depth + 1, center = true);
}

// Label / emboss
module label(text_str, size = 5, depth = 0.5) {
    linear_extrude(depth) text(text_str, size = size, font = "Liberation Sans:style=Bold",
         halign = "center", valign = "center");
}
```

### Copy-on-Write & List Manipulation

OpenSCAD variables are immutable. "Modify" lists by creating new ones:
```openscad
function set_at(list, i, value) = [for (j = [0:len(list)-1]) (j == i) ? value : list[j]];
appended = concat(original, [new_value]);

// Repeat value n times
function repeat(value, n, acc = []) =
    n <= 0 ? acc : repeat(value, n - 1, concat(acc, [value]));

// Generate range
function range(start, end, acc = []) =
    start > end ? acc : range(start + 1, end, concat(acc, [start]));

// Safe index
function safe_index(list, i) =
    (i >= 0 && i < len(list)) ? list[i] : undef;
```

### Customizer Integration

```openscad
/* [General] */        // Group name
width = 20;           // [10:100]           // Slider with range
part_type = "bracket"; // [bracket, housing] // Dropdown
add_lid = true;       // [true, false]      // Checkbox

/* [Hidden] */         // Variables here don't appear in Customizer
$fn = 32;
```

### Debugging

```openscad
// Modifier characters for debugging
#cylinder(r = 3, h = 25, center = true);  // red highlight — see where a hole will be
%cylinder(r = 10, h = 20);                 // ghost — reference geometry
!bracket();                                // show only this part
*unused_part();                            // disable

// echo for values
echo("Width: ", width, "List: ", my_list);

// assert for validation
assert(w > 0, str("Width must be positive, got: ", w));
```

### Config & Part File Pattern

```openscad
// config.scad — global parameters
box_width = 100; box_depth = 60; box_height = 40;
wall_thickness = 2; print_tolerance = 0.2;
bolt_d = 3; nut_d = 6.2; $fn = 32;

// parts/bracket.scad
use <../lib/utils.scad>
include <../config.scad>
module bracket(width, height, wall, hole_d) {
    difference() {
        cube([width, height, wall]);
        translate([width/2, height/2, -1]) cylinder(d = hole_d, h = wall + 2);
    }
}
bracket(30, 20, wall_thickness, bolt_d);  // self-test when run directly
```

### Export Workflows

```openscad
// 3D printing: manifold geometry, wall thickness >= 0.8mm for FDM
// Laser cutting: all geometry in XY plane, no overlapping lines

// Multi-part export: use ! modifier to isolate parts
!bracket();       // export this one
// !housing();    // comment/uncomment per part
// !cover();
```

### Performance

- Set `$fn` per-object, not globally
- Use `render()` for complex CSG preview artifacts
- Avoid unnecessary `minkowski()` — prefer `hull()` or `offset()`
- Minimize polyhedron complexity; use appropriate `convexity` hints

---

## Pitfalls & Gotchas

| Pitfall | Details |
|---------|---------|
| **Variable immutability** | Cannot reassign: `x = 5; x = 10;` is an ERROR |
| **No break/continue** | `for` is not imperative. Use list comprehensions with `if` filters |
| **No else-if** | Use nested ternary: `(a == 1) ? 10 : (a == 2) ? 20 : 30` |
| **Trig uses degrees** | `cos(45)` is correct, not `cos(PI/4)` |
| **String concat** | Use `str("A", "B")` not `"A" + "B"` |
| **Negative index** | `v[-1]` returns last element |
| **len() on number** | `len(123)` returns 3 (digit count) |
| **Nested for** | `for (i, j)` is parallel (diagonal); use nested `for` for product |
| **rotate_extrude** | Profile must be in positive X half-plane (x >= 0) |
| **Polygon winding** | Outer paths CCW, inner (holes) CW |
| **Polyhedron winding** | Faces CCW from outside; if inside-out, reverse order |

---

## Additional 2D/3D Patterns

### Parametric 2D Profiles

```openscad
// L-shaped profile
module l_profile(w1, h1, w2, h2) {
    polygon(points = [
        [0, 0], [w1, 0], [w1, h1], [w2, h1], [w2, h2], [0, h2]
    ]);
}

// T-shaped profile
module t_profile(w_flange, h_flange, w_web, h_web) {
    polygon(points = [
        [0, 0], [w_flange, 0], [w_flange, h_flange],
        [(w_flange + w_web)/2, h_flange],
        [(w_flange + w_web)/2, h_flange + h_web],
        [(w_flange - w_web)/2, h_flange + h_web],
        [(w_flange - w_web)/2, h_flange],
        [0, h_flange]
    ]);
}

// U-channel profile
module u_channel(w, h, wall) {
    difference() {
        square([w, h]);
        translate([wall, wall]) square([w - 2*wall, h]);
    }
}
```

### Common Utility Modules

```openscad
// Washer/spacer
module washer(outer_d, inner_d, thickness) {
    difference() {
        cylinder(d = outer_d, h = thickness);
        cylinder(d = inner_d, h = thickness + 1, center = true);
    }
}

// Parametric bracket 2D → 3D
module bracket_2d(width, height, wall, hole_r) {
    difference() {
        polygon(points = [
            [0, 0], [width, 0], [width, height],
            [width - wall, height], [width - wall, wall],
            [wall, wall], [wall, height], [0, height]
        ]);
        translate([width/2, height - wall/2]) circle(r = hole_r);
        translate([wall/2, height/2]) circle(r = hole_r);
    }
}
// Usage: linear_extrude(height = 5) bracket_2d(30, 20, 3, 2);

// Circular layout
module circular_layout(r, n) {
    for (i = [0:n-1])
        rotate([0, 0, i * 360/n])
            translate([r, 0, 0])
                children(i % $children);
}

// Linear array
module linear_array(count, spacing) {
    for (i = [0:count-1])
        translate([i * spacing, 0, 0]) children();
}
```

---

## Selected Examples

```openscad
module parametric_box(w, d, h, wall = 2, tolerance = 0.2) {
    difference() {
        cube([w, d, h]);
        translate([wall, wall, wall]) cube([w - 2*wall, d - 2*wall, h]);
    }
}

module parametric_lid(w, d, wall = 2, tolerance = 0.2) {
    difference() {
        cube([w, d, wall]);
        translate([wall + tolerance, wall + tolerance, 0])
            cube([w - 2*(wall + tolerance), d - 2*(wall + tolerance), wall]);
    }
    translate([wall, wall, wall])
        cube([w - 2*wall, d - 2*wall, wall/2]);
}
```

### Parametric Phone Stand

```openscad
phone_width = 75; phone_thickness = 10; stand_angle = 65;
base_depth = 60; wall = 3; cable_slot_w = 12; cable_slot_h = 8;
stand_height = base_depth * tan(stand_angle);
lip_height = 15;

module phone_stand() {
    difference() {
        linear_extrude(phone_width + 2 * wall) {
            polygon(points = [
                [0, 0], [base_depth, 0], [base_depth, wall],
                [wall, stand_height], [0, stand_height]
            ]);
        }
        translate([-1, wall, wall])
            cube([base_depth + 2, phone_thickness, phone_width]);
        translate([base_depth/2 - cable_slot_w/2, -1, (phone_width + 2*wall)/2 - cable_slot_h/2])
            cube([cable_slot_w, wall + 2, cable_slot_h]);
        cube([wall, stand_height - lip_height, phone_width + 2*wall]);
    }
    translate([0, stand_height - lip_height, 0])
        cube([wall, lip_height, phone_width + 2*wall]);
}
```

### Parametric Gear Set

```openscad
module_val = 2; pressure_angle = 20; gear_thickness = 8;

module gear_2d(teeth, mod, pa) {
    pitch_r = teeth * mod / 2;
    outer_r = pitch_r + mod;
    root_r = pitch_r - 1.25 * mod;
    tooth_angle = 360 / teeth;
    for (i = [0:teeth-1]) {
        rotate([0, 0, i * tooth_angle]) {
            polygon([
                [root_r * cos(-tooth_angle/4), root_r * sin(-tooth_angle/4)],
                [outer_r * cos(-tooth_angle/8), outer_r * sin(-tooth_angle/8)],
                [outer_r * cos(tooth_angle/8), outer_r * sin(tooth_angle/8)],
                [root_r * cos(tooth_angle/4), root_r * sin(tooth_angle/4)]
            ]);
        }
    }
    circle(r = root_r, $fn = teeth * 4);
}

module gear_pair(gear_teeth, pinion_teeth) {
    gear_r = gear_teeth * module_val / 2;
    pinion_r = pinion_teeth * module_val / 2;
    center_distance = gear_r + pinion_r;
    linear_extrude(gear_thickness) gear_2d(gear_teeth, module_val, pressure_angle);
    translate([center_distance, 0, 0])
        linear_extrude(gear_thickness) gear_2d(pinion_teeth, module_val, pressure_angle);
}
```

### Parametric Enclosure with Snap Fit

```openscad
module rounded_cube(size, r) {
    hull() {
        for (x = [r, size[0]-r])
            for (y = [r, size[1]-r])
                for (z = [r, size[2]-r])
                    translate([x, y, z]) sphere(r);
    }
}

module snap_fit_tab(width, depth, height) {
    cube([width, depth, height]);
    translate([0, depth, height - 1]) cube([width, 1.5, 1]);
}

module enclosure_body(inner_w, inner_d, inner_h, wall = 2, post_d = 6, post_hole_d = 2.5,
                       snap_depth = 1.5, snap_width = 8) {
    outer_w = inner_w + 2*wall;
    outer_d = inner_d + 2*wall;
    difference() {
        rounded_cube([outer_w, outer_d, inner_h + wall], 2);
        translate([wall, wall, wall]) cube([inner_w, inner_d, inner_h + 1]);
    }
    for (x = [5, inner_w - 5])
        for (y = [5, inner_d - 5])
            translate([x + wall, y + wall, wall])
                difference() {
                    cylinder(d = post_d, h = inner_h);
                    cylinder(d = post_hole_d, h = inner_h + 1, center = true);
                }
    for (x = [wall + 5, wall + inner_w - 5 - snap_width])
        translate([x, -snap_depth, wall + inner_h/2])
            snap_fit_tab(snap_width, snap_depth, 2);
}
```

### Cable Management Clip

```openscad
module cable_clip(cable_d = 5, clip_depth = 8, wall = 1.5, mount_hole_d = 3,
                  base_w = 12, base_l = 15) {
    total_h = clip_depth + wall;
    difference() {
        union() {
            cube([base_l, base_w, wall]);
            translate([0, 0, wall]) {
                cube([base_l, wall, clip_depth]);
                translate([0, base_w - wall, 0]) cube([base_l, wall, clip_depth]);
                cube([wall, base_w, clip_depth]);
            }
            translate([wall, wall, wall + clip_depth - wall])
                cube([base_l - wall, base_w - 2*wall, wall]);
        }
        translate([-1, wall, wall + cable_d/2])
            cube([base_l + 2, base_w - 2*wall, clip_depth]);
        translate([base_l/2, base_w/2, -1])
            cylinder(d = mount_hole_d, h = wall + 2, $fn = 20);
    }
}
```

### Parametric Nameplate

```openscad
module nameplate(name, plate_w = 80, plate_h = 20, plate_d = 3, corner_r = 3, text_size = 10) {
    difference() {
        hull() {
            for (x = [corner_r, plate_w - corner_r])
                for (y = [corner_r, plate_h - corner_r])
                    translate([x, y, 0]) cylinder(r = corner_r, h = plate_d, $fn = 20);
        }
        translate([plate_w/2, plate_h/2, plate_d - 0.6])
            linear_extrude(1)
                text(name, size = text_size, font = "Liberation Sans:style=Bold",
                     halign = "center", valign = "center");
    }
    difference() {
        hull() {
            for (x = [corner_r, plate_w - corner_r])
                for (y = [corner_r, plate_h - corner_r])
                    translate([x, y, 0]) cylinder(r = corner_r, h = plate_d + 0.5, $fn = 20);
        }
        translate([1.5, 1.5, -1])
            hull() {
                for (x = [corner_r, plate_w - corner_r - 3])
                    for (y = [corner_r, plate_h - corner_r - 3])
                        translate([x, y, 0]) cylinder(r = corner_r, h = plate_d + 3, $fn = 20);
            }
    }
}
```

### Parametric Fan Guard

```openscad
module fan_guard(fan_size = 80, hole_spacing = 71.5, hole_d = 4.5, wall = 1.5,
                 spoke_width = 2, num_spokes = 8, hub_r = 8) {
    guard_r = fan_size / 2 - 2;
    difference() {
        union() {
            difference() {
                cylinder(r = guard_r + wall, h = wall, $fn = 80);
                translate([0, 0, -1]) cylinder(r = guard_r, h = wall + 2, $fn = 80);
            }
            for (i = [0:num_spokes-1])
                rotate([0, 0, i * 360/num_spokes])
                    translate([-spoke_width/2, 0, 0]) cube([spoke_width, guard_r, wall]);
            cylinder(r = hub_r, h = wall, $fn = 30);
            for (x = [-hole_spacing/2, hole_spacing/2])
                for (y = [-hole_spacing/2, hole_spacing/2])
                    translate([x, y, 0]) cylinder(r = hole_d + wall, h = wall, $fn = 20);
        }
        for (x = [-hole_spacing/2, hole_spacing/2])
            for (y = [-hole_spacing/2, hole_spacing/2])
                translate([x, y, -1]) cylinder(d = hole_d, h = wall + 2, $fn = 20);
        translate([0, 0, -1]) cylinder(r = hub_r - wall, h = wall + 2, $fn = 30);
    }
}
```

### Herringbone Gear

```openscad
module herringbone_gear(teeth = 20, module_val = 2, gear_thickness = 10, helix_angle = 30) {
    pitch_r = teeth * module_val / 2;
    function gear_2d() = let(
        outer_r = pitch_r + module_val,
        root_r = pitch_r - 1.25 * module_val,
        tooth_angle = 360 / teeth
    ) [for (i = [0:teeth-1]) each [
        [root_r * cos(i*tooth_angle - tooth_angle/4),
         root_r * sin(i*tooth_angle - tooth_angle/4)],
        [outer_r * cos(i*tooth_angle - tooth_angle/8),
         outer_r * sin(i*tooth_angle - tooth_angle/8)],
        [outer_r * cos(i*tooth_angle + tooth_angle/8),
         outer_r * sin(i*tooth_angle + tooth_angle/8)],
        [root_r * cos(i*tooth_angle + tooth_angle/4),
         root_r * sin(i*tooth_angle + tooth_angle/4)]
    ]];

    half_thickness = gear_thickness / 2;
    linear_extrude(height = half_thickness, twist = helix_angle, slices = 20) {
        polygon(gear_2d());
        circle(r = pitch_r - 1.25 * module_val, $fn = teeth * 4);
    }
    translate([0, 0, half_thickness])
        mirror([0, 0, 1])
            linear_extrude(height = half_thickness, twist = helix_angle, slices = 20) {
                polygon(gear_2d());
                circle(r = pitch_r - 1.25 * module_val, $fn = teeth * 4);
            }
    difference() {
        cylinder(r = pitch_r * 0.3, h = gear_thickness, $fn = 30);
        cylinder(r = module_val * 2, h = gear_thickness + 1, center = true, $fn = 20);
    }
}
```

### Living Hinge Box

```openscad
module living_hinge(length, width, thickness, cut_width = 1.5, cut_spacing = 3) {
    num_cuts = floor(length / cut_spacing) - 1;
    difference() {
        cube([length, width, thickness]);
        for (i = [0:num_cuts-1]) {
            x = (i + 0.5) * cut_spacing;
            y_offset = (i % 2 == 0) ? 0.5 : width - cut_width - 0.5;
            translate([x, y_offset, -1]) cube([cut_width, cut_width, thickness + 2]);
        }
    }
}

module living_hinge_box(box_w = 60, box_d = 40, box_h = 20, wall = 1.5, hinge_width = 10) {
    difference() {
        cube([box_w, box_d, box_h]);
        translate([wall, wall, wall]) cube([box_w - 2*wall, box_d - 2*wall, box_h]);
    }
    translate([0, box_d, 0]) living_hinge(box_w, hinge_width, wall);
    translate([0, box_d + hinge_width, 0]) cube([box_w, box_d, wall]);
}
```

### Recursive Fractal Tree

```openscad
module fractal_tree(trunk_length = 30, trunk_radius = 3, branch_angle = 30,
                     branch_ratio = 0.7, max_depth = 5) {
    module _tree(length, radius, depth) {
        if (depth > 0) {
            cylinder(h = length, r1 = radius, r2 = radius * 0.6, $fn = 8);
            translate([0, 0, length]) {
                angle_var = sin(depth * 137.5) * 10;
                rotate([0, branch_angle + angle_var, 0])
                    _tree(length * branch_ratio, radius * 0.6, depth - 1);
                rotate([0, -(branch_angle + angle_var), 120])
                    _tree(length * branch_ratio, radius * 0.6, depth - 1);
                if (depth > 2)
                    rotate([0, branch_angle/2, 240])
                        _tree(length * branch_ratio * 0.8, radius * 0.5, depth - 2);
            }
        }
    }
    _tree(trunk_length, trunk_radius, max_depth);
}
```

### Voronoi Pattern

```openscad
module voronoi_pattern(width = 80, height = 60, num_points = 20, cell_r = 8, seed = 42) {
    points_x = rands(0, width, num_points, seed);
    points_y = rands(0, height, num_points, seed + 1);
    intersection() {
        square([width, height]);
        for (i = [0:num_points-1])
            translate([points_x[i], points_y[i]]) circle(r = cell_r, $fn = 20);
    }
}
// 3D version: linear_extrude(3) voronoi_pattern();
```

### Parametric Vase with Twist

```openscad
module twisted_vase(vase_height = 100, base_radius = 25, top_radius = 15,
                     twist_angle = 180, slices = 200, wall = 2,
                     petals = 6, petal_depth = 8) {
    module vase_profile(r, petals, depth) {
        union() {
            circle(r = r, $fn = 60);
            for (i = [0:petals-1])
                rotate([0, 0, i * 360/petals])
                    translate([r, 0]) circle(r = depth, $fn = 20);
        }
    }
    difference() {
        linear_extrude(height = vase_height, twist = twist_angle,
                        slices = slices, scale = top_radius / base_radius)
            vase_profile(base_radius, petals, petal_depth);
        translate([0, 0, wall])
            linear_extrude(height = vase_height, twist = twist_angle,
                            slices = slices,
                            scale = (top_radius - wall) / (base_radius - wall))
                vase_profile(base_radius - wall, petals, petal_depth - wall);
        translate([0, 0, vase_height - 1])
            cylinder(r = top_radius + petal_depth + 1, h = 2);
        translate([0, 0, -1])
            cylinder(r = base_radius + petal_depth + 1, h = wall + 2);
    }
}
```

### Threaded Container

```openscad
module helical_thread(r, pitch, height, depth, turns, steps_per_turn = 36) {
    total_steps = turns * steps_per_turn;
    for (i = [0:total_steps-1]) {
        angle = i * 360 / steps_per_turn;
        z = i * pitch / steps_per_turn;
        translate([0, 0, z])
            rotate([0, 0, angle])
                translate([r, 0, 0])
                    rotate([0, 90, 0])
                        linear_extrude(0.1)
                            polygon([[-depth, 0], [0, pitch/4], [0, -pitch/4]]);
    }
}

module threaded_container(container_r = 25, container_h = 40, wall = 2,
                           thread_pitch = 3, thread_depth = 1.5) {
    turns = container_h / thread_pitch;
    difference() {
        cylinder(r = container_r, h = container_h, $fn = 60);
        translate([0, 0, wall])
            cylinder(r = container_r - wall, h = container_h, $fn = 60);
    }
    helical_thread(container_r, thread_pitch, container_h - 5, thread_depth, turns - 1);
}

module threaded_lid(container_r = 25, lid_h = 10, wall = 2, thread_pitch = 3,
                     thread_depth = 1.5, thread_tolerance = 0.3) {
    turns = lid_h / thread_pitch;
    inner_r = container_r + thread_depth + thread_tolerance;
    difference() {
        cylinder(r = inner_r + wall, h = lid_h, $fn = 60);
        translate([0, 0, wall]) cylinder(r = inner_r, h = lid_h, $fn = 60);
    }
    helical_thread(inner_r, thread_pitch, lid_h - wall, thread_depth, turns - 1);
    for (i = [0:35])
        rotate([0, 0, i * 10])
            translate([inner_r + wall, 0, 0]) cube([1, 1, lid_h]);
}
```

### Sierpinski Triangle

```openscad
module sierpinski_2d(size, depth) {
    if (depth == 0) {
        polygon([[0, 0], [size, 0], [size/2, size * sin(60)]]);
    } else {
        s = size / 2;
        h = s * sin(60);
        sierpinski_2d(s, depth - 1);
        translate([s, 0, 0]) sierpinski_2d(s, depth - 1);
        translate([s/2, h, 0]) sierpinski_2d(s, depth - 1);
    }
}

module sierpinski_3d(size, depth) {
    if (depth == 0) {
        a = size;
        h = size * sqrt(2/3);
        polyhedron(
            points = [[0,0,0], [a,0,0], [a/2,a*sqrt(3)/2,0], [a/2,a*sqrt(3)/6,h]],
            faces = [[0,2,1], [0,1,3], [1,2,3], [2,0,3]]
        );
    } else {
        s = size / 2;
        h = s * sqrt(2/3);
        sierpinski_3d(s, depth - 1);
        translate([s, 0, 0]) sierpinski_3d(s, depth - 1);
        translate([s/2, s*sqrt(3)/2, 0]) sierpinski_3d(s, depth - 1);
        translate([s/2, s*sqrt(3)/6, h]) sierpinski_3d(s, depth - 1);
    }
}
```

### Modular Drawer System

```openscad
module drawer_unit(drawer_w = 80, drawer_d = 100, drawer_h = 30, wall = 2,
                    rail_h = 3, rail_d = 5) {
    difference() {
        cube([drawer_w + 2*wall, drawer_d + 2*wall, drawer_h + wall]);
        translate([wall, wall, wall]) cube([drawer_w, drawer_d, drawer_h + 1]);
    }
    for (side = [0, 1]) {
        y = side * (drawer_d + 2*wall - rail_d);
        translate([wall, y, wall + drawer_h/2 - rail_h/2])
            cube([drawer_w, rail_d, rail_h]);
    }
    for (x = [wall + 5, wall + drawer_w - 5])
        for (y = [wall + 5, wall + drawer_d - 5])
            translate([x, y, drawer_h + wall])
                cylinder(d = 4, h = 2, $fn = 12);
}

module drawer(drawer_w = 80, drawer_d = 100, drawer_h = 30, wall = 2,
              rail_h = 3, rail_d = 5, tolerance = 0.3) {
    inner_w = drawer_w - 2*tolerance;
    inner_d = drawer_d - 2*tolerance;
    inner_h = drawer_h - wall - tolerance;
    difference() {
        cube([inner_w, inner_d, inner_h]);
        translate([wall, wall, wall]) cube([inner_w - 2*wall, inner_d - 2*wall, inner_h]);
    }
    for (side = [0, 1]) {
        y = side * (inner_d - rail_d);
        translate([0, y, inner_h/2 - rail_h/2 - tolerance])
            cube([inner_w, rail_d, rail_h + tolerance]);
    }
    translate([inner_w/2, -2, inner_h/2]) cube([20, 4, 4], center = true);
    for (x = [5, inner_w - 5])
        for (y = [5, inner_d - 5])
            translate([x, y, -1]) cylinder(d = 4.2, h = 3, $fn = 12);
}
```

### Community Libraries

When the user needs specialized functionality, suggest these well-known libraries:

- **BOSL2** — Comprehensive: attachments, threading, gears, beziers, math, shapes
- **NopSCADlib** — Hardware parts (screws, bearings, PCBs), BOM generation
- **dotSCAD** — Math-heavy: path generation, fractals, Voronoi, maze
- **BOLTS** — Standard parts database (ISO screws, bearings, profiles)
- **Round Anything** — Rounded corners and fillets on 2D/3D shapes
- **threads.scad** — Thread generation (metric, imperial, custom)
- **YAPP** — Parametric electronics enclosure generator
- **Catch'n'Hole** — Snap-fit and catch mechanism generator