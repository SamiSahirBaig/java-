# Copilot Instructions for Java Telusko Project

## Project Overview
This is a beginner-level Java learning project from Telusko tutorials. The current codebase contains basic Java programs for understanding fundamental concepts.

**Current structure:** Single Java file (`sami.java`) - a simple "Hello, World!" console application.

## Key Files & Architecture
- [sami.java](../sami.java) - Entry point with `main()` method demonstrating basic console output

## Build & Run

### Compilation
```bash
javac sami.java
```

### Execution
```bash
java sami
```

## Java Convention Notes
- **Class naming:** PascalCase (e.g., `sami` - though typically should be capitalized as `Sami`)
- **Main method:** Required entry point - `public static void main(String[] args)`
- **Console output:** Use `System.out.println()` for printing

## Development Patterns
- **File structure:** One class per `.java` file
- **Compilation output:** `.class` files generated in same directory
- **No external dependencies** - pure Java standard library only

## Learning Focus Areas
This project is for learning Java fundamentals. When adding new code:
- Keep classes simple and focused on demonstrating single concepts
- Use meaningful class and variable names
- Include comments explaining Java concepts being demonstrated
- Follow standard Java file naming (class name should match filename)

## Notes for AI Agents
- Expect very basic Java syntax patterns
- No framework dependencies or build tools configured yet
- Compilation happens directly from command line
- This appears to be part of a learning curriculum - prioritize clarity over optimization
