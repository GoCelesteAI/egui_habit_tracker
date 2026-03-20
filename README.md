# egui Habit Tracker

**Learn egui in Neovim — Episode 29**

Build a Habit Tracker app using egui's Grid layout for a weekly view, toggle buttons for tracking daily habits, streak counting with color-coded highlights, and CRUD operations to add and remove habits.

## What You'll Build

A habit tracker with:
- Header panel showing completion stats with percentage
- Weekly grid with Mon-Sun columns and striped rows
- Green/gray toggle buttons for marking each day
- Streak counter using reverse iterator (gold/green/gray thresholds)
- Completion counter showing days done out of 7
- Bottom panel with text input to add new habits
- Validated add button (disabled when input is empty)
- Delete button with deferred removal pattern
- Default sample habits (Exercise, Read, Meditate)

## Prerequisites

- Rust installed ([rustup.rs](https://rustup.rs))
- Basic Rust knowledge (structs, enums, closures)

## Run

```bash
cargo run
```

## Key Concepts

- `egui::Grid::new().striped(true)` — alternating row backgrounds for readability
- `egui::Button::new().fill()` — colored toggle buttons (green checked, gray unchecked)
- `.iter().rev().take_while().count()` — streak calculation from end of week
- `.iter().filter().count()` — completion counting
- `egui::TopBottomPanel::top()` — header with completion percentage
- `egui::TopBottomPanel::bottom()` — add-habit input form
- `egui::TextEdit::singleline()` with `add_sized()` — fixed-width text input
- `ui.add_enabled()` — conditionally enabled add button
- `egui::RichText::new().strong()` — bold column headers
- `egui::Color32::from_rgb()` — color-coded streak thresholds
- `Option<usize>` deferred removal — safe deletion during iteration

## Series

This is part of the [Learn egui in Neovim](https://www.youtube.com/@GoCelesteAI) series — 36 episodes teaching Rust GUI development with egui, coded entirely in Neovim.
