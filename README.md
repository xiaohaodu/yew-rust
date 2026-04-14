# Yew Rust Counter App

A simple counter application built with Yew, a Rust framework for creating web applications.

## Features

- Increment counter functionality
- Clean and minimal UI
- Built with Rust and Yew framework

## Prerequisites

- Rust (latest stable version)
- Trunk (for building and serving the application)

## Installation

1. Install Rust:
   ```bash
   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
   ```

2. Install Trunk:
   ```bash
   cargo install trunk
   ```

3. Clone the repository:
   ```bash
   git clone https://github.com/xiaohaodu/yew-rust.git
   cd yew-rust
   ```

## Running the Application

1. Build and serve the application:
   ```bash
   trunk serve
   ```

2. Open your browser and navigate to `http://localhost:8080`

## Building for Production

```bash
trunk build --release
```

The production build will be available in the `dist` directory.

## Project Structure

```
yew-rust/
├── src/
│   └── main.rs       # Main application code
├── Cargo.toml        # Rust dependencies
├── Cargo.lock        # Lock file for dependencies
├── index.html        # HTML template
└── dist/             # Build output directory
```

## License

MIT
