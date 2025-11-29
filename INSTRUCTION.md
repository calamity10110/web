# GUL Web Platform - User Guide

## Getting Started with the Web IDE

### Accessing the IDE

1. Visit `http://localhost:8080` (local) or `https://ide.gul-lang.org` (hosted)
2. Sign in or continue as guest
3. Create a new project or open an existing one

### Creating Your First Project

1. Click **"New Project"** button
2. Choose a template:
   - Empty Project
   - Hello World
   - Web App
   - TUI App
   - Data Analysis
3. Name your project
4. Click **"Create"**

### IDE Interface

```
┌─────────────────────────────────────────────────────────────┐
│  GUL IDE                    [New] [Save] [Run]    [Profile] │
├──────────┬──────────────────────────────────────────────────┤
│ 📁 Files │  📝 main.mn                                  [×] │
│          │                                                   │
│ main.mn  │  1  # My first GUL program                       │
│ utils.mn │  2  mn main():                                   │
│ test.mn  │  3      print("Hello, World!")                   │
│          │  4                                               │
│ [+ New]  │  5                                               │
│          │                                                   │
├──────────┼──────────────────────────────────────────────────┤
│ 📟 Output│  > Running main.mn...                            │
│          │  Hello, World!                                   │
│          │  ✓ Completed successfully in 0.3s                │
└──────────┴──────────────────────────────────────────────────┘
```

### Keyboard Shortcuts

| Action          | Shortcut       |
| --------------- | -------------- |
| Save file       | `Ctrl+S`       |
| Run code        | `Ctrl+Enter`   |
| New file        | `Ctrl+N`       |
| Find            | `Ctrl+F`       |
| Command palette | `Ctrl+Shift+P` |
| Toggle terminal | `Ctrl+``       |

## Taking the Courses

### Beginner Course

**Duration**: 4-6 hours  
**Prerequisites**: None

#### Lesson 1: Introduction to GUL

- What is GUL?
- Installing GUL
- Your first program
- **Exercise**: Modify "Hello World"

#### Lesson 2: Variables and Data Types

- Immutable variables (`def`)
- Mutable variables (`?`)
- Type annotations (`@int`, `@str`, etc.)
- **Exercise**: Create a calculator

#### Lesson 3: Functions and Control Flow

- Defining functions (`@fn`, `@asy`)
- If/else statements
- Loops (`@while`, `@for`)
- **Exercise**: Build a number guessing game

#### Lesson 4: Working with Collections

- Lists
- Maps (dictionaries)
- Sets
- **Exercise**: Manage a todo list

#### Lesson 5: File I/O and Error Handling

- Reading files
- Writing files
- Try/catch blocks
- **Exercise**: Build a note-taking app

#### Lesson 6: Introduction to Async Programming

- Understanding async/await
- Making HTTP requests
- Concurrent operations
- **Exercise**: Fetch data from an API

#### Lesson 7: Multi-Language Integration Basics

- Using Python code
- Using JavaScript code
- When to use FFI
- **Exercise**: Analyze data with NumPy

#### Lesson 8: Building Your First Project

- Project structure
- Best practices
- Testing
- **Final Project**: Build a weather app

### Intermediate Course

**Duration**: 8-10 hours  
**Prerequisites**: Beginner course or equivalent experience

#### Lesson 1: Advanced Type System

- Custom types
- Type inference
- Generic types
- **Exercise**: Build a type-safe API client

#### Lesson 2: Ownership and Annotations

- `@own`, `@ref`, `@copy`
- Memory management
- Performance implications
- **Exercise**: Optimize data processing

#### Lesson 3: Async/Await Deep Dive

- Async runtime internals
- Concurrent vs parallel
- Error handling in async code
- **Exercise**: Build a concurrent web scraper

#### Lesson 4: FFI Integration

- Advanced Python integration
- JavaScript/TypeScript
- Rust integration
- C integration
- **Exercise**: Create a multi-language data pipeline

#### Lesson 5: Database Operations

- SQL integration
- CRUD operations
- Transactions
- **Exercise**: Build a blog backend

#### Lesson 6: Web Development with GUL

- HTTP servers
- REST APIs
- WebSockets
- **Exercise**: Create a real-time chat app

#### Lesson 7: TUI Application Development

- TUI components
- Event handling
- Layouts
- **Exercise**: Build a file manager

#### Lesson 8: Testing and Debugging

- Unit tests
- Integration tests
- Debugging techniques
- **Exercise**: Add tests to previous projects

#### Lesson 9: Performance Optimization

- Profiling
- Benchmarking
- Optimization strategies
- **Exercise**: Optimize a slow program

#### Lesson 10: Deploying GUL Applications

- Building for production
- Docker deployment
- Cloud platforms
- **Final Project**: Deploy a full-stack application

## Interactive Features

### Code Playground

Try GUL code instantly without creating a project:

1. Click **"Playground"** in the navigation
2. Write your code
3. Click **"Run"** or press `Ctrl+Enter`
4. See results immediately

### Live Collaboration

Share your workspace with others:

1. Click **"Share"** button
2. Copy the generated link
3. Send to collaborators
4. Work together in real-time

### AI Assistant

Get help while coding:

1. Type `//` followed by your question
2. Press `Ctrl+Space`
3. Get AI-powered suggestions

Example:

```gul
// how do I make an HTTP request?
# AI will suggest code here
```

## Progress Tracking

### Viewing Your Progress

1. Click your profile icon
2. Select **"My Progress"**
3. See completed lessons and certificates

### Earning Certificates

Complete all lessons in a course to earn a certificate:

- ✅ Complete all exercises
- ✅ Pass the final project
- ✅ Score 80%+ on quiz

Download your certificate as PDF or share on LinkedIn.

## Tips for Success

1. **Practice Daily**: Code for at least 30 minutes each day
2. **Complete Exercises**: Don't skip the hands-on practice
3. **Experiment**: Try modifying examples
4. **Ask Questions**: Use the community forum
5. **Build Projects**: Apply what you learn to real projects

## Troubleshooting

### Code Won't Run

- Check for syntax errors (red underlines)
- Ensure all imports are correct
- Verify file is saved (`Ctrl+S`)

### IDE is Slow

- Close unused files
- Clear browser cache
- Try incognito mode
- Use Chrome or Firefox for best performance

### Lost Progress

- Progress is auto-saved every 30 seconds
- Check **"History"** to restore previous versions
- Enable cloud sync in settings

## Getting Help

- **In-IDE Help**: Press `F1`
- **Documentation**: Click **"Docs"** in navigation
- **Community Forum**: [https://forum.gul-lang.org](https://forum.gul-lang.org)
- **Discord**: [https://discord.gg/gul-lang](https://discord.gg/gul-lang)
- **Email Support**: support@gul-lang.org

## Next Steps

After completing the courses:

1. **Build Real Projects**: Apply your skills
2. **Contribute**: Help improve GUL
3. **Teach Others**: Share your knowledge
4. **Stay Updated**: Follow GUL blog and newsletter

---

**Happy Learning!** 🚀
