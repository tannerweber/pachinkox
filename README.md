# Pachinkox

Tanner Weber 2026

Basic simulation of a pachinko machine in rust.

[![Video of simulation](https://raw.githubusercontent.com/tannerweber/pachinkox/main/screenshot.png)](https://raw.githubusercontent.com/tannerweber/pachinkox/main/VIDEO.mov)

_Video of the GUI app running the simulation._

## What This Does and How It Works

This repository contains a rust library crate and binary crate for the
basic simulation of a pachinko machine. The library crate contains the
entity types, physics, and simulation logic.
Entity details can be inspected on each tick to create a
frontend. The binary crate contains a GUI application that shows a rendering of
the simulation. It utilizes the library crate.

Basic usage involves creating a `World` struct that contains all the entities
and physics information. The `next()` method can be called on the `World`
to progress the simulation forward by 1 tick. This can be put inside of a loop.
The list of entities in the `World` is public, allowing details on position,
velocity, and more to be gathered at each tick and displayed. Entity types
are joined with an enum.

The frontend is made using [raylib](https://www.raylib.com/).

## Build and Run

[Raylib](https://github.com/raylib-rs/raylib-rs) dependencies need to be on
your system for the binary crate.
I've only tested on Wayland on NixOS.

Dependencies for Debian/Ubuntu (from the raylib-rs README):

```
cmake libasound2-dev libudev-dev libx11-dev libxrandr-dev libxinerama-dev
libxcursor-dev libxi-dev libgl1-mesa-dev
libglfw3-dev wayland-devel libxkbcommon-devel wayland-protocols
wayland-protocols-devel libecm-dev
```

For NixOS, there is a `shell.nix`.

```sh
nix-shell ./shell.nix`
```

To build:

```sh
cargo build
```

To run:

```sh
cargo run
```

Other checks:

```sh
cargo fmt && cargo clippy && cargo test
```

## Testing

Testing is difficult because much of the code is physics simulation dealing
with floats, and the simulation is something I constantly tweaked.
I focused on testing some helper functions for calculating physics like the
distance between points. I also tested the constructors to make sure they
produced the expected `World`.

## Example

This example shows using the simulation in a loop in a graphical frontend.

```rust
use std::thread::sleep;
use std::time::Duration;
use pachinkox::*;

let mut world = World::builder().pin_density(10.0).build();
loop {
    for entity in &mut world.entities {
        match entity {
            Entity::Ball(ball) => {
                // Draw the ball
            }
            Entity::Pin(pin) => {
                // Draw the pin
            }
            _ => (),
        }
    }

    world.next();
    sleep(Duration::from_millis(16));
}
```

## Reflection

Most the project went as I expected. One difficulty was choosing a frontend.
I just wanted something that was easy to get pixels on screen and Raylib was
able to do that better than alternatives like GTK or Egui. I was also unsure
about the math for physics. My simulation is basic, with the math usually
just involving flipping the sign of the velocity for collisions, without
calculating angles, but this was sufficient to make an interesting simulation.
Another challenge was random pin location generation. It just took a bit of
thinking, because I had to divide the usable space into a grid then generate
pins at random points in those spaces.

I am satisfied with the result, because I think the simulation is
interesting. In the future, I would like to improve the physics. I would also
like to try using traits instead of an enum for entities, to make it easy
to add more entities. I would also like to try using a different frontend
to test the library's interface again.

## Acknowledgments

I was inspired by
[this video](https://www.youtube.com/watch?v=nXrEX6j-Mws&pp=ygUMZ2FtZSBwaHlzaWNz)
and used its math concepts.

## License

Copyright (C) 2026 Tanner Weber

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.
