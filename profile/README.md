Things made in [Blood](https://blood-lang.org), a young programming language.

## [bloodbit](https://github.com/anything-that-has-blood/bloodbit)

A game engine for 3D and 2D, made for agents. There is no editor, only code, text and pictures.

<a href="https://anything-that-has-blood.github.io/bloodbit/breach/"><img src="https://raw.githubusercontent.com/anything-that-has-blood/bloodbit/main/docs/pictures/breach.png" width="640" alt="A brick house full of holes, a van, and a water tower that falls"></a>

*Shoot the house, and what loses its hold falls. [Play it in your browser](https://anything-that-has-blood.github.io/bloodbit/breach/).*

[Examples to play](https://anything-that-has-blood.github.io/bloodbit/examples/) · [Website](https://anything-that-has-blood.github.io/bloodbit/) · [Source](https://github.com/anything-that-has-blood/bloodbit)

## [blooddesign](https://github.com/anything-that-has-blood/blooddesign)

A design tool where you and any AI model work on the same canvas.

<a href="https://github.com/anything-that-has-blood/blooddesign"><img src="https://raw.githubusercontent.com/anything-that-has-blood/blooddesign/main/docs/editor.png" width="640" alt="The editor with two phone screens of a ferry app"></a>

[Run it on your server](https://github.com/anything-that-has-blood/blooddesign/blob/main/HOSTING.md) · [Source](https://github.com/anything-that-has-blood/blooddesign)

## [blooddraw](https://github.com/anything-that-has-blood/blooddraw)

A whiteboard for hand-drawn sketches and diagrams, where people and AI agents draw on the same board.

<a href="https://scrawl-board.fly.dev/"><img src="https://raw.githubusercontent.com/anything-that-has-blood/blooddraw/main/docs/board.png" width="640" alt="A plan of an allotment drawn on the whiteboard, with one bed selected"></a>

[Draw in your browser](https://scrawl-board.fly.dev/) · [Source](https://github.com/anything-that-has-blood/blooddraw)

## [bloodline](https://github.com/anything-that-has-blood/bloodline)

A small web framework. A handler takes a request and returns a response, and tests call the app directly, without a server.

```rust
priv fn handle(req: bl.Req) -> bl.Resp fails { bl.Fail } {
    let name = req.query("name") ?? "world"
    bl.Resp.text(200, "Hello, ${name}!")
}
```

[Getting started](https://anything-that-has-blood.github.io/bloodline/start) · [Documentation](https://anything-that-has-blood.github.io/bloodline/) · [Source](https://github.com/anything-that-has-blood/bloodline)

## Status

Blood is pre-alpha, and so are these projects: they can still change.
