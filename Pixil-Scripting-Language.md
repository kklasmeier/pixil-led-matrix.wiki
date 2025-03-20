# Pixil Scripting Language User Guide

Welcome to the Pixil Scripting Language, a proprietary scripting language designed to control a 64x64 RGB LED matrix display via a Raspberry Pi 4. This guide provides an overview of the language’s syntax, commands, and features, enabling you to create dynamic animations and visualizations on your LED display. Whether you’re drawing shapes, animating sprites, or simulating complex patterns, Pixil offers a flexible and powerful toolset.

The language is interpreted by `Pixil.py`, which processes your scripts and sends commands to the `rgb_matrix_api.py` library for rendering on the LED display. This guide assumes you have a basic understanding of programming concepts like variables, loops, and conditionals.

---

## Table of Contents
1. [Getting Started](#getting-started)
2. [Basic Syntax Rules](#basic-syntax-rules)
3. [Variables and Data Types](#variables-and-data-types)
4. [Drawing Commands](#drawing-commands)
5. [Control Structures](#control-structures)
6. [Arrays](#arrays)
7. [Sprites](#sprites)
8. [Frame Control](#frame-control)
9. [Procedures](#procedures)
10. [Text and Printing](#text-and-printing)
11. [Timing and Synchronization](#timing-and-synchronization)
12. [Math Functions](#math-functions)
13. [Colors](#colors)
14. [Running Your Script](#running-your-script)
15. [Example: Drone Show Script](#example-drone-show-script)
16. [Tips and Best Practices](#tips-and-best-practices)

---

## Getting Started

Pixil scripts are plain text files that define a sequence of commands to draw objects, animate patterns, and control the LED display. The interpreter (`Pixil.py`) reads these scripts line-by-line, processes them, and sends commands to the display via a queue-based system.

### Prerequisites
- A Raspberry Pi 4 with a 64x64 RGB LED matrix connected.
- The Pixil software suite installed, including `Pixil.py` and its dependencies (`pixil_utils`, `rgb_matrix_lib`, `shared`).
- A script file (e.g., `my_script.pix`) containing your Pixil code.

### File Structure
Scripts are typically stored in the `scripts/` directory under subfolders like `examples/`, `tests/`, or `user/`.

---

## Basic Syntax Rules

- **Commands**: Each command must be on a single line. Line wrapping is not supported.
- **Comments**: Use `#` to add comments. Anything after `#` on a line is ignored.
  ```
  # This is a comment
  plot(10, 20, red, 100)  # Draw a red pixel
  ```
- **Case Sensitivity**: Variable names and commands are case-sensitive.
- **Whitespace**: Indentation is optional but recommended for readability, especially in control structures.
- **Quotes**: Use quotes for string literals in assignments (e.g., `v_text = "Hello"`), but not for color names, sprite names, or durations in drawing commands.

---

## Variables and Data Types

Variables in Pixil are global and must be prefixed with `v_`. They can store numbers, strings, booleans, or arrays.

### Declaration and Assignment
```
v_x = 10           # Integer
v_size = 12.5      # Float
v_color = "red"    # String (quotes required)
v_active = true    # Boolean (true or false, lowercase)
```

### Math Operations
Use variables for math; direct math in commands is not supported unless wrapped in variables.
```
v_x = v_x + 5      # Addition
v_y = v_size * 2   # Multiplication
v_z = abs(v_x - 10) # Absolute value using math function
```

### Using Variables in Commands
```
plot(v_x, v_y, v_color, 100)  # Plot a point using variables
```

---

## Drawing Commands

Pixil provides commands to draw shapes and points on the 64x64 LED grid. Coordinates range from (0,0) (top-left) to (63,63) (bottom-right). Most commands support a `duration` parameter for automatic burnout (in milliseconds).

- **plot(x, y, color, intensity, duration)**: Draws a single pixel.
  ```
  plot(32, 32, blue, 100, 500)  # Blue pixel at center for 0.5 seconds
  ```
- **draw_line(x1, y1, x2, y2, color, intensity, duration)**: Draws a line.
  ```
  draw_line(0, 0, 63, 63, green, 75)  # Diagonal green line
  ```
- **draw_rectangle(x, y, width, height, color, intensity, filled, duration)**: Draws a rectangle.
  ```
  draw_rectangle(20, 20, 10, 10, red, 100, true)  # Filled red square
  ```
- **draw_circle(x, y, radius, color, intensity, filled, duration)**: Draws a circle.
  ```
  draw_circle(32, 32, 10, yellow, 100, false)  # Yellow circle outline
  ```
- **draw_polygon(x, y, radius, sides, color, intensity, rotation, filled, duration)**: Draws a polygon.
  ```
  draw_polygon(32, 32, 15, 5, purple, 100, 0, true)  # Filled pentagon
  ```
- **clear()**: Clears the display.
  ```
  clear()
  ```

---

## Control Structures

### For Loops
Iterate over a range with a start, end, and step value.
```
for v_i in (0, 4, 1)
    plot(v_i * 10, 10, red, 100)  # Draw 5 red pixels
endfor v_i
```

### While Loops
Repeat while a condition is true. No `break` support.
```
v_x = 0
while v_x < 5 then
    plot(v_x, 20, blue, 100)
    v_x = v_x + 1
endwhile
```

### If/Then/Else
Conditional execution with optional `elseif` and `else`.
```
if v_x > 10 then
    plot(v_x, 30, green, 100)
elseif v_x > 5 then
    plot(v_x, 30, yellow, 100)
else
    plot(v_x, 30, red, 100)
endif
```
- Supported operators: `==`, `!=`, `<`, `>`, `<=`, `>=`, `and`, `or`.

---

## Arrays

Arrays store lists of numbers or strings, with zero-based indexing.

### Creation
```
create_array(v_points, 10)          # Numeric array of size 10
create_array(v_words, 5, string)    # String array of size 5
```

### Assignment
```
v_points[0] = 42         # Numeric assignment
v_words[0] = "Hello"     # String assignment (quotes required)
v_points[1] = v_x + 5    # Using expressions
```

### Usage
```
plot(v_points[0], v_points[1], red, 100)  # Plot using array values
```

---

## Sprites

Sprites are reusable graphical objects defined and manipulated separately.

### Definition
```
define_sprite(player, 5, 5)
    plot(2, 2, red)            # Draw within sprite
    draw_circle(2, 2, 1, blue, 100, true)
endsprite
```

### Operations
```
show_sprite(player, 10, 20)      # Display at (10, 20)
move_sprite(player, 15, 25)      # Move to (15, 25)
hide_sprite(player)              # Hide sprite
dispose_sprite(player)           # Remove sprite instance
```

---

## Frame Control

Frame buffering allows multiple drawing operations to appear simultaneously.

- **begin_frame(preserve)**: Starts buffering. If `preserve` is `true`, overlays on existing content.
  ```
  begin_frame(true)  # Preserve existing display
  ```
- **end_frame**: Displays the buffered frame.
  ```
  end_frame
  ```

Example:
```
begin_frame
    draw_circle(32, 32, 10, red, 100, true)
    draw_line(0, 0, 63, 63, blue, 100)
end_frame  # Both appear at once
```

---

## Procedures

Procedures are reusable blocks of code without parameters.
```
def draw_box {
    draw_rectangle(10, 10, 20, 20, green, 100, true)
}

call draw_box  # Execute the procedure
```

---

## Text and Printing

### Drawing Text
```
draw_text(x, y, text, font_name, font_size, color, intensity, effect, effect_modifier)
```
Example:
```
draw_text(10, 20, "Hello", piboto-regular, 12, white, 75, SLIDE, LEFT)
```

### Console Output
```
print("Starting animation")
print(f"X position: {v_x}")  # F-string with variables
```

---

## Timing and Synchronization

- **rest(seconds)**: Pauses execution (e.g., `rest(0.5)` for 0.5 seconds).
- **sync_queue**: Waits for all queued commands to complete.
  ```
  sync_queue
  ```
- **throttle(factor)**: Adjusts command execution speed (e.g., `throttle(0.5)` for faster).

---

## Math Functions

Pixil supports a variety of math functions:
- Trigonometric: `sin(x)`, `cos(x)`, `tan(x)`, `asin(x)`, etc.
- Basic: `abs(x)`, `sqrt(x)`, `pow(x, y)`, `log(x)`
- Rounding: `round(x)`, `floor(x)`, `ceil(x)`
- Random: `random(min, max, precision)`
  ```
  v_x = cos(v_angle) * 10
  v_rand = random(0, 63, 0)  # Random integer 0-63
  ```

Constants: `pi`, `e`, `tau`.

---

## Colors

Colors can be specified as:
- Named colors (e.g., `red`, `blue`, `white`).
- Numbers (0-99).
- Variables: `v_color = "green"`.

Intensity (0-100) is optional:
```
plot(10, 10, red, 50)  # Red at 50% intensity
```

---

## Running Your Script

1. Save your script (e.g., `my_script.pix`) in the `scripts/user/` directory.
2. Run via command line:
   ```
   python3 Pixil.py scripts/user/my_script.pix
   ```
3. Optional arguments:
   - `--debug <level>`: Set debug level (e.g., `DEBUG_SUMMARY`).
   - `--duration <seconds>`: Limit execution time.
   - `--queue-monitor`: Monitor command queue.

---

## Example: Drone Show Script

This script simulates a drone light show with 35 drones forming various shapes.

### Key Features
- **Arrays**: Store drone positions (`v_drone_x`, `v_drone_y`) and paths (`v_path_x`, `v_path_y`).
- **Procedures**: `calc_paths` computes drone trajectories; `animate_drones` moves them.
- **Shapes**: Defines shapes like `set_circle`, `set_square`, etc.
- **Looping**: Infinite loop with shuffled shape order.

### Snippet
```
v_num_drones = 35
create_array(v_drone_x, v_num_drones)
for v_i in (0, v_num_drones - 1, 1)
    v_drone_x[v_i] = v_i * 63 / (v_num_drones - 1)
    v_drone_y[v_i] = 63
endfor v_i

def set_circle {
    v_radius = 20
    for v_d in (0, v_num_drones - 1, 1)
        v_angle = v_d * 2 * pi / v_num_drones
        v_target_x[v_d] = 32 + v_radius * cos(v_angle)
        v_target_y[v_d] = 32 + v_radius * sin(v_angle)
    endfor v_d
}

call set_circle
call calc_paths
call animate_drones
```

---

## Tips and Best Practices

- **Optimize Loops**: Avoid excessive iterations to prevent slowdowns.
- **Use Frames**: Group drawing commands in `begin_frame`/`end_frame` for smooth updates.
- **Debugging**: Use `print()` statements and the `--debug` flag to troubleshoot.
- **Queue Management**: Use `sync_queue` for timing-critical operations.
- **Cleanup**: End scripts with `clear()` for a clean exit.

