# GUL Web IDE & Learning Platform

Welcome to the GUL (Glob Universal Language) Web IDE and Learning Platform!

## 🚀 Quick Start

### Development

```bash
# Install dependencies
npm install

# Start development server
dx serve
```

Visit `http://localhost:8080`

### Production Build

```bash
# Build for production
dx build --release

# Output will be in dist/
```

## 📁 Project Structure

```
web/
├── src/
│   ├── main.rs           # Main application entry
│   ├── components/       # Reusable UI components
│   │   ├── header.rs
│   │   ├── sidebar.rs
│   │   ├── editor.rs
│   │   └── terminal.rs
│   ├── pages/            # Application pages
│   │   ├── home.rs       # Landing page
│   │   ├── ide.rs        # Web IDE
│   │   ├── course.rs     # Course viewer
│   │   └── docs.rs       # Documentation
│   ├── courses/          # Course content
│   │   ├── beginner/
│   │   └── intermediate/
│   └── utils/            # Utility functions
├── assets/               # Static assets
│   ├── css/
│   ├── images/
│   └── fonts/
├── Dioxus.toml          # Dioxus configuration
├── Cargo.toml           # Rust dependencies
└── README.md            # This file
```

## 🎓 Features

### Web IDE

- **Real-time Code Editing**: Monaco editor with GUL syntax highlighting
- **Integrated Terminal**: Run GUL code directly in browser
- **File Management**: Create, edit, and organize project files
- **Live Preview**: See output instantly
- **Collaboration**: Share workspace with others

### Learning Platform

- **Interactive Courses**: Learn GUL step-by-step
- **Code Playground**: Experiment with examples
- **Progress Tracking**: Monitor your learning journey
- **Certificates**: Earn certificates upon completion

### Documentation

- **Comprehensive Guides**: Full language reference
- **API Documentation**: Detailed API docs
- **Examples**: Real-world code examples
- **Search**: Quick access to any topic

## 📚 Course Structure

### Beginner Course (8 lessons)

1. Introduction to GUL
2. Variables and Data Types
3. Functions and Control Flow
4. Working with Collections
5. File I/O and Error Handling
6. Introduction to Async Programming
7. Multi-Language Integration Basics
8. Building Your First Project

### Intermediate Course (10 lessons)

1. Advanced Type System
2. Ownership and Annotations
3. Async/Await Deep Dive
4. FFI Integration (Python, JS, Rust)
5. Database Operations
6. Web Development with GUL
7. TUI Application Development
8. Testing and Debugging
9. Performance Optimization
10. Deploying GUL Applications

## 🛠️ Development

### Adding a New Course Lesson

1. Create lesson file in `src/courses/[level]/lesson_[number].rs`
2. Define lesson content using Dioxus components
3. Add lesson to course index
4. Update navigation

Example:

```rust
// src/courses/beginner/lesson_1.rs
use dioxus::prelude::*;

pub fn Lesson1(cx: Scope) -> Element {
    cx.render(rsx! {
        div { class: "lesson",
            h1 { "Lesson 1: Introduction to GUL" }
            p { "Welcome to GUL programming!" }

            CodeBlock {
                code: r#"
                    mn main():
                        print("Hello, GUL!")
                "#
            }

            InteractiveExercise {
                prompt: "Try modifying the message",
                initial_code: "mn main():\n    print(\"Hello, GUL!\")"
            }
        }
    })
}
```

### Customizing Themes

Edit `assets/css/theme.css`:

```css
:root {
  --primary-color: #00ff00;
  --secondary-color: #0088ff;
  --background: #1a1a1a;
  --foreground: #ffffff;
  --code-bg: #2d2d2d;
}
```

## 🌐 Deployment

### Vercel

```bash
vercel --prod
```

### Netlify

```bash
netlify deploy --prod --dir=dist
```

### Docker

```bash
docker build -t gul-web .
docker run -p 8080:8080 gul-web
```

## 📖 Documentation

- [GUL Language Guide](../INSTRUCTION.md)
- [TUI Development](../TUI.md)
- [Web Development](../WEBUI.md)
- [API Reference](../docs/api/)

## 🤝 Contributing

We welcome contributions! Please see [CONTRIBUTING.md](../CONTRIBUTING.md) for guidelines.

## 📄 License

MIT License - see [LICENSE](../LICENSE) for details.

## 🆘 Support

- **Discord**: [https://discord.gg/gul-lang](https://discord.gg/gul-lang)
- **GitHub Issues**: [https://github.com/gul-lang/gul/issues](https://github.com/gul-lang/gul/issues)
- **Documentation**: [https://gul-lang.org/docs](https://gul-lang.org/docs)

---

**Built with ❤️ using Dioxus and GUL**
