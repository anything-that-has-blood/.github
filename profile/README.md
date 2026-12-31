Things made in [Blood](https://blood-lang.org), a young programming language.

## [bloodbit](https://github.com/anything-that-has-blood/bloodbit)

A game engine for 3D and 2D, made for agents. There is no editor, only code, text and pictures.

Games made with it, to play in your browser:

| [![A mech fires a rocket at an alien in wet ruins](https://raw.githubusercontent.com/anything-that-has-blood/bloodbit/main/docs/shots/temple.png)](https://anything-that-has-blood.github.io/bloodbit/temple/) | [![A meteor hits the towers of a city by a river](https://raw.githubusercontent.com/anything-that-has-blood/bloodbit/main/docs/shots/mayor.png)](https://anything-that-has-blood.github.io/bloodbit/mayor/) |
| :-- | :-- |
| [**Forgotten Temple**](https://anything-that-has-blood.github.io/bloodbit/temple/): fight more and more aliens, take gems and choose new weapons | [**mayor**](https://anything-that-has-blood.github.io/bloodbit/mayor/): build a city, then let a meteor, an earthquake or a tornado break it |
| [![A brick house full of holes, a van, and a water tower that falls](https://raw.githubusercontent.com/anything-that-has-blood/bloodbit/main/docs/pictures/breach.png)](https://anything-that-has-blood.github.io/bloodbit/breach/) | [![A land of blocks with red trees](https://raw.githubusercontent.com/anything-that-has-blood/bloodbit/main/docs/pictures/tarn.png)](https://anything-that-has-blood.github.io/bloodbit/tarn/) |
| [breach](https://anything-that-has-blood.github.io/bloodbit/breach/): shoot the house, and what loses its hold falls | [tarn](https://anything-that-has-blood.github.io/bloodbit/tarn/): dig, build, and survive the night |

[Examples to play](https://anything-that-has-blood.github.io/bloodbit/examples/) · [Website](https://anything-that-has-blood.github.io/bloodbit/) · [Source](https://github.com/anything-that-has-blood/bloodbit)

## [blooddesign](https://github.com/anything-that-has-blood/blooddesign)

A design tool where you and any AI model work on the same canvas.

<a href="https://anything-that-has-blood.github.io/blooddesign/"><img src="https://raw.githubusercontent.com/anything-that-has-blood/blooddesign/main/docs/editor.jpg" width="640" alt="The editor with the start page of a travel website, its headline selected"></a>

[Website](https://anything-that-has-blood.github.io/blooddesign/) · [Run it on your server](https://github.com/anything-that-has-blood/blooddesign/blob/main/HOSTING.md) · [Source](https://github.com/anything-that-has-blood/blooddesign)

## [blooddraw](https://github.com/anything-that-has-blood/blooddraw)

A whiteboard for hand-drawn sketches and diagrams, where people and AI agents draw on the same board.

<a href="https://blooddraw.fly.dev/"><img src="https://raw.githubusercontent.com/anything-that-has-blood/blooddraw/main/docs/board.png" width="640" alt="A sketch of a pizza app on the whiteboard, with one box selected"></a>

[Draw in your browser](https://blooddraw.fly.dev/) · [Source](https://github.com/anything-that-has-blood/blooddraw)

## [bloodline](https://github.com/anything-that-has-blood/bloodline)

A web framework for Blood with typed errors, middleware and background jobs.

```rust
priv fn handle(req: bl.Req) -> bl.Resp fails { bl.Fail } {
    let name = req.query("name") ?? "world"
    bl.Resp.text(200, "Hello, ${name}!")
}
```

[Getting started](https://anything-that-has-blood.github.io/bloodline/start) · [Documentation](https://anything-that-has-blood.github.io/bloodline/) · [Source](https://github.com/anything-that-has-blood/bloodline)

## [bloodrush](https://github.com/anything-that-has-blood/bloodrush)

An HTTP client and load generator for the terminal. Put `load` in front of a request that works, and it becomes a load test.

```sh
bloodrush POST :8080/users name=Ada age:=36
bloodrush load -n 2000 -c 50 POST :8080/users name=Ada age:=36
```

[Quick start](https://anything-that-has-blood.github.io/bloodrush/quick-start) · [Documentation](https://anything-that-has-blood.github.io/bloodrush/installation) · [Source](https://github.com/anything-that-has-blood/bloodrush)

## [bloodicons](https://github.com/anything-that-has-blood/bloodicons)

Line icons for the web, with a solid part that can have its own colour and move.

<a href="https://anything-that-has-blood.github.io/bloodicons/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/anything-that-has-blood/bloodicons/main/docs/hero-dark.png"><img src="https://raw.githubusercontent.com/anything-that-has-blood/bloodicons/main/docs/hero.png" width="640" alt="Some of the icons, each with one solid part"></picture></a>

[Browse the icons](https://anything-that-has-blood.github.io/bloodicons/) · [Source](https://github.com/anything-that-has-blood/bloodicons)

## Status

Blood is pre-alpha, and so are these projects: they can still change.
