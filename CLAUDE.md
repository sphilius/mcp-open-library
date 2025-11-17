# Claude.md - AI Assistant Guide for MCP Open Library

**Purpose:** This document provides AI assistants (like Claude, ChatGPT, etc.) with comprehensive information about the MCP Open Library codebase structure, conventions, and development workflows.

**Last Updated:** 2025-11-17
**Version:** 1.0.0

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Codebase Structure](#codebase-structure)
3. [Technology Stack](#technology-stack)
4. [Development Workflow](#development-workflow)
5. [Coding Conventions](#coding-conventions)
6. [Testing Guidelines](#testing-guidelines)
7. [Common Tasks](#common-tasks)
8. [Error Handling Patterns](#error-handling-patterns)
9. [API Integration](#api-integration)
10. [Deployment](#deployment)
11. [Troubleshooting](#troubleshooting)

---

## Project Overview

### What This Project Does

MCP Open Library is a **Model Context Protocol (MCP) server** that provides AI assistants with access to the Open Library API. It exposes 6 tools for searching books, authors, and retrieving detailed information.

### Key Technologies

- **Runtime:** Node.js (ES2022)
- **Language:** TypeScript 5.3.3 (strict mode)
- **Framework:** MCP SDK 0.6.0
- **HTTP Client:** Axios 1.8.4
- **Validation:** Zod 3.24.2
- **Testing:** Vitest 3.1.1
- **Module System:** ESM (import/export)

### Project Status

- **Version:** 0.1.0
- **Status:** Production Ready
- **Tests:** 106 passing (100%)
- **License:** MIT

---

## Codebase Structure

### Directory Layout

```
mcp-open-library/
├── src/                                    # All source code
│   ├── index.ts                            # Main MCP server class
│   ├── index.test.ts                       # Server integration tests
│   └── tools/                              # Tool implementations (modular)
│       ├── index.ts                        # Exports all tool handlers
│       ├── get-book-by-title/              # Book search tool
│       │   ├── index.ts                    # Handler implementation
│       │   ├── index.test.ts               # Tool tests
│       │   └── types.ts                    # Zod schemas & types
│       ├── get-authors-by-name/            # Author search tool
│       │   ├── index.ts
│       │   ├── index.test.ts
│       │   └── types.ts
│       ├── get-author-info/                # Author details tool
│       │   ├── index.ts
│       │   ├── index.test.ts
│       │   └── types.ts
│       ├── get-author-photo/               # Author photo URL tool
│       │   ├── index.ts
│       │   └── index.test.ts
│       ├── get-book-cover/                 # Book cover URL tool
│       │   ├── index.ts
│       │   └── index.test.ts
│       └── get-book-by-id/                 # Book details by ID tool
│           ├── index.ts
│           ├── index.test.ts
│           └── types.ts
├── build/                                  # Compiled output (gitignored)
├── node_modules/                           # Dependencies (gitignored)
├── .husky/                                 # Git hooks
│   └── pre-commit                          # Runs lint + test
├── package.json                            # Dependencies & scripts
├── tsconfig.json                           # TypeScript config
├── eslint.config.mjs                       # ESLint rules
├── .prettierrc.json                        # Prettier config
├── Dockerfile                              # Container config
├── smithery.yaml                           # Smithery deployment
├── README.md                               # User documentation
├── LICENSE.md                              # MIT license
├── UPDATES.md                              # Status report
└── CLAUDE.md                               # This file
```

### File Organization Principles

1. **One tool per directory** - Each tool is self-contained
2. **Co-located tests** - Tests live next to the code they test
3. **Type definitions near usage** - Zod schemas in `types.ts` files
4. **Centralized exports** - `tools/index.ts` re-exports all handlers
5. **Flat structure** - No deep nesting (max 2 levels)

---

## Technology Stack

### Core Dependencies

#### Production Dependencies

```json
{
  "@modelcontextprotocol/sdk": "0.6.0",  // MCP protocol implementation
  "zod": "^3.24.2"                        // Runtime type validation
}
```

**Note:** Axios is only a dev dependency (used in tests), not in production.

#### Development Dependencies (Key Ones)

```json
{
  "typescript": "^5.3.3",                   // Type system
  "vitest": "^3.1.1",                       // Test runner
  "eslint": "^9.24.0",                      // Linting
  "prettier": "^3.5.3",                     // Formatting
  "axios": "^1.8.4",                        // HTTP (tests only)
  "husky": "^9.1.7",                        // Git hooks
  "lint-staged": "^15.5.1"                  // Staged file processing
}
```

### TypeScript Configuration

**Target:** ES2022
**Module System:** Node16 (ESM)
**Strict Mode:** Enabled (all strict flags on)
**Output Directory:** `./build`
**Source Directory:** `./src`

**Key Compiler Options:**
- `esModuleInterop: true`
- `skipLibCheck: true`
- `resolveJsonModule: true`
- `moduleResolution: "node16"`

### Module System (ESM)

**Always use:**
- `import` statements (not `require`)
- `.js` extensions in import paths (for compiled output)
- `export` and `export default` (not `module.exports`)

**Example:**
```typescript
// ✅ Correct
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
export { handleGetBookByTitle };

// ❌ Wrong
const { Server } = require("@modelcontextprotocol/sdk/server/index.js");
module.exports = { handleGetBookByTitle };
```

---

## Development Workflow

### Initial Setup

```bash
# Clone the repository
git clone https://github.com/8enSmith/mcp-open-library.git
cd mcp-open-library

# Install dependencies
npm install

# Build the project (TypeScript → JavaScript)
npm run build

# Run tests
npm test
```

### Development Cycle

1. **Make changes** in `src/` directory
2. **Write tests** (TDD approach preferred)
3. **Run tests** in watch mode: `npm test`
4. **Format code**: `npm run format`
5. **Lint code**: `npm run lint` or `npm run lint:fix`
6. **Build**: `npm run build`
7. **Test with inspector**: `npm run inspector`

### Git Workflow

1. **Create feature branch**: `git checkout -b feat/your-feature`
2. **Make commits** using conventional commits format
3. **Pre-commit hook** automatically runs:
   - ESLint with auto-fix
   - Prettier formatting
   - Full test suite
4. **Push to remote**: `git push origin feat/your-feature`
5. **Create pull request**
6. **Merge to main** after review

### Conventional Commits

This project uses conventional commits. Format:

```
<type>(<scope>): <description>

[optional body]
```

**Types:**
- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `test:` - Adding/updating tests
- `refactor:` - Code refactoring
- `build:` - Build system changes
- `chore:` - Maintenance tasks

**Examples:**
```
feat(tools): add get-book-by-id tool
fix(author-info): handle bio as string or object
docs(README): update installation instructions
test(book-cover): add edge case tests
refactor(tools): move to modular structure
```

### Available NPM Scripts

```bash
npm run build          # Compile TypeScript to build/
npm run watch          # Compile in watch mode
npm run prepare        # Runs build (triggered by npm install)
npm test               # Run tests in watch mode
npm run test:precommit # Run tests once (used in pre-commit)
npm run format         # Format all TypeScript files
npm run lint           # Check for linting errors
npm run lint:fix       # Fix linting errors automatically
npm run inspector      # Run MCP Inspector for testing
```

---

## Coding Conventions

### TypeScript Style

#### Naming Conventions

```typescript
// Classes: PascalCase
class OpenLibraryServer {}

// Functions: camelCase
function handleGetBookByTitle() {}

// Constants: UPPER_SNAKE_CASE
const DEFAULT_COVER_SIZE = "L";

// Interfaces/Types: PascalCase
interface BookResult {}
type AuthorKey = string;

// Variables: camelCase
const bookTitle = "The Hobbit";
```

#### Import Organization

**ESLint enforces alphabetical import order:**

```typescript
// 1. External dependencies (alphabetical)
import axios from "axios";
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { z } from "zod";

// 2. Internal imports (alphabetical)
import { handleGetAuthorInfo } from "./tools/index.js";
import { BookSchema } from "./types.js";
```

#### Type Definitions

**Use Zod for runtime validation + TypeScript types:**

```typescript
import { z } from "zod";

// 1. Define Zod schema
const BookByTitleArgsSchema = z.object({
  title: z.string().min(1, "Title is required"),
});

// 2. Infer TypeScript type
type BookByTitleArgs = z.infer<typeof BookByTitleArgsSchema>;

// 3. Use in function
export async function handleGetBookByTitle(
  args: unknown,
  axiosInstance: AxiosInstance
) {
  // Validate at runtime
  const { title } = BookByTitleArgsSchema.parse(args);
  // ...
}
```

#### Error Handling Pattern

**All tools follow this pattern:**

```typescript
try {
  // 1. Validate input
  const { param } = InputSchema.parse(args);

  // 2. Make API call
  const response = await axios.get(url);

  // 3. Process and return
  return {
    content: [
      {
        type: "text",
        text: JSON.stringify(result, null, 2),
      },
    ],
  };
} catch (error) {
  // 4. Handle errors appropriately
  if (error instanceof z.ZodError) {
    throw new McpError(
      ErrorCode.InvalidParams,
      `Invalid arguments: ${error.errors.map((e) => e.message).join(", ")}`
    );
  }

  if (axios.isAxiosError(error)) {
    if (error.response?.status === 404) {
      return {
        content: [{ type: "text", text: "Resource not found" }],
      };
    }
    // Handle other HTTP errors
  }

  // Generic error
  throw new McpError(ErrorCode.InternalError, "Unexpected error");
}
```

### Code Style Rules (enforced by ESLint/Prettier)

- **Indent:** 2 spaces
- **Quotes:** Double quotes for strings
- **Semicolons:** Required
- **Trailing commas:** Yes (ES5 style)
- **Line length:** 80 characters (soft limit)
- **Arrow functions:** Preferred over function expressions
- **Const/Let:** No `var` allowed
- **Async/Await:** Preferred over promises with `.then()`

---

## Testing Guidelines

### Test Framework: Vitest

**Configuration:** Tests run automatically on file changes in dev mode.

### Test File Location

**Co-locate tests with source:**
```
src/tools/get-book-by-title/
├── index.ts           # Implementation
├── index.test.ts      # Tests
└── types.ts           # Schemas
```

### Test Structure Pattern

**Every tool test file follows this structure:**

```typescript
import { describe, expect, it, vi } from "vitest";
import axios from "axios";
import { handleGetBookByTitle } from "./index.js";

// Mock axios
vi.mock("axios");
const mockedAxios = axios as jest.Mocked<typeof axios>;

describe("handleGetBookByTitle", () => {
  it("should return books for valid title", async () => {
    // Arrange
    const mockResponse = { data: { docs: [...] } };
    mockedAxios.get.mockResolvedValue(mockResponse);

    // Act
    const result = await handleGetBookByTitle(
      { title: "The Hobbit" },
      mockedAxios
    );

    // Assert
    expect(result.content[0].text).toContain("The Hobbit");
  });

  it("should handle missing title", async () => {
    // Test validation error
    await expect(
      handleGetBookByTitle({}, mockedAxios)
    ).rejects.toThrow();
  });

  it("should handle API errors", async () => {
    // Test error handling
    mockedAxios.get.mockRejectedValue(new Error("Network error"));
    const result = await handleGetBookByTitle(
      { title: "Test" },
      mockedAxios
    );
    expect(result.content[0].text).toContain("error");
  });
});
```

### Test Coverage Requirements

**Every tool must have tests for:**

1. ✅ **Happy path** - Valid input returns expected output
2. ✅ **Validation errors** - Invalid/missing input throws appropriate error
3. ✅ **API errors** - 404, 500, network errors handled gracefully
4. ✅ **Edge cases** - Empty results, malformed data, null values
5. ✅ **Response format** - Output matches MCP expected format

### Running Tests

```bash
# Watch mode (for development)
npm test

# Run once (for CI/pre-commit)
npm run test:precommit

# Run specific test file
npx vitest run src/tools/get-book-by-title/index.test.ts
```

### Mocking Guidelines

**Mock external dependencies (axios), not internal code:**

```typescript
// ✅ Correct - Mock axios
vi.mock("axios");
const mockedAxios = axios as jest.Mocked<typeof axios>;
mockedAxios.get.mockResolvedValue({ data: mockData });

// ❌ Wrong - Don't mock internal functions
vi.mock("./other-tool.js");
```

---

## Common Tasks

### Adding a New Tool

**Step-by-step process:**

1. **Create tool directory:**
   ```bash
   mkdir -p src/tools/get-new-feature
   cd src/tools/get-new-feature
   ```

2. **Create `types.ts`:**
   ```typescript
   import { z } from "zod";

   export const NewFeatureArgsSchema = z.object({
     param: z.string().min(1, "Parameter is required"),
   });

   export type NewFeatureArgs = z.infer<typeof NewFeatureArgsSchema>;
   ```

3. **Create `index.ts`:**
   ```typescript
   import { McpError, ErrorCode } from "@modelcontextprotocol/sdk/types.js";
   import axios, { AxiosInstance } from "axios";
   import { z } from "zod";
   import { NewFeatureArgsSchema } from "./types.js";

   export async function handleNewFeature(
     args: unknown,
     axiosInstance: AxiosInstance
   ) {
     try {
       const { param } = NewFeatureArgsSchema.parse(args);

       const response = await axiosInstance.get(`/api/endpoint`, {
         params: { param },
       });

       // Process response...

       return {
         content: [
           {
             type: "text" as const,
             text: JSON.stringify(result, null, 2),
           },
         ],
       };
     } catch (error) {
       // Handle errors (follow pattern from other tools)
     }
   }
   ```

4. **Create `index.test.ts`:**
   ```typescript
   import { describe, expect, it, vi } from "vitest";
   import axios from "axios";
   import { handleNewFeature } from "./index.js";

   vi.mock("axios");
   const mockedAxios = axios as jest.Mocked<typeof axios>;

   describe("handleNewFeature", () => {
     it("should work correctly", async () => {
       // Write comprehensive tests
     });
   });
   ```

5. **Export from `tools/index.ts`:**
   ```typescript
   export { handleNewFeature } from "./get-new-feature/index.js";
   ```

6. **Register in `src/index.ts`:**

   Add to `ListToolsRequestSchema` handler:
   ```typescript
   {
     name: "new_feature",
     description: "Description of what it does",
     inputSchema: {
       type: "object",
       properties: {
         param: {
           type: "string",
           description: "Parameter description",
         },
       },
       required: ["param"],
     },
   }
   ```

   Add to `CallToolRequestSchema` handler:
   ```typescript
   case "new_feature":
     return handleNewFeature(args, this.axiosInstance);
   ```

7. **Test the tool:**
   ```bash
   npm test
   npm run build
   npm run inspector
   ```

8. **Update documentation:**
   - Add to `README.md` Features section
   - Add usage example
   - Update `CLAUDE.md` if needed

9. **Commit:**
   ```bash
   git add .
   git commit -m "feat(tools): add new_feature tool"
   ```

### Modifying an Existing Tool

1. **Locate the tool** in `src/tools/tool-name/`
2. **Update `index.ts`** with changes
3. **Update `types.ts`** if schema changes
4. **Update tests** in `index.test.ts`
5. **Run tests** to ensure nothing breaks
6. **Update documentation** if behavior changes
7. **Commit** with appropriate message

### Fixing a Bug

1. **Write a failing test** that reproduces the bug
2. **Fix the bug** in the implementation
3. **Verify test passes**
4. **Run full test suite** to ensure no regressions
5. **Commit** with `fix:` prefix

### Updating Dependencies

```bash
# Check for outdated packages
npm outdated

# Update a specific package
npm update package-name

# Update all packages (careful!)
npm update

# After updating, always:
npm run build
npm test
```

---

## Error Handling Patterns

### Error Hierarchy

1. **Validation Errors** (User Input)
   - Use `McpError` with `ErrorCode.InvalidParams`
   - Caught from `ZodError`
   - Return helpful message

2. **Not Found Errors** (404)
   - Return gentle message (not an exception)
   - Example: "No books found matching 'xyz'"

3. **API Errors** (5xx, Network)
   - Return error message in response
   - Log error for debugging
   - Don't expose internal details

4. **Unexpected Errors**
   - Use `McpError` with `ErrorCode.InternalError`
   - Log full error for debugging

### Error Response Format

**All errors return this structure:**

```typescript
return {
  content: [
    {
      type: "text",
      text: "Error message here",
    },
  ],
};
```

**Never throw unless it's a validation error or internal error that should stop execution.**

### Example Error Handler

```typescript
catch (error) {
  // 1. Validation errors
  if (error instanceof z.ZodError) {
    throw new McpError(
      ErrorCode.InvalidParams,
      `Invalid arguments: ${error.errors.map((e) => e.message).join(", ")}`
    );
  }

  // 2. HTTP errors
  if (axios.isAxiosError(error)) {
    console.error(`Error in tool_name:`, error);

    if (error.response?.status === 404) {
      return {
        content: [
          {
            type: "text",
            text: "Resource not found. Please check your input and try again.",
          },
        ],
      };
    }

    return {
      content: [
        {
          type: "text",
          text: `API error: ${error.message}. Please try again later.`,
        },
      ],
    };
  }

  // 3. Generic errors
  console.error(`Error in tool_name:`, error);
  return {
    content: [
      {
        type: "text",
        text: "An unexpected error occurred. Please try again.",
      },
    ],
  };
}
```

---

## API Integration

### Open Library API

**Base URL:** `https://openlibrary.org`

**No authentication required** (public API)

### API Endpoints Used

| Endpoint | Tool | Method | Rate Limit |
|----------|------|--------|------------|
| `/search.json` | get_book_by_title | GET | Yes |
| `/search/authors.json` | get_authors_by_name | GET | Yes |
| `/authors/{key}.json` | get_author_info | GET | Yes |
| `/api/volumes/brief/{idType}/{idValue}.json` | get_book_by_id | GET | Yes |
| N/A (URL construction) | get_author_photo | N/A | No |
| N/A (URL construction) | get_book_cover | N/A | No |

### Rate Limiting

**Open Library enforces rate limits but doesn't document exact limits.**

**Current handling:** None (potential improvement area)

**Best practices:**
- Don't make rapid sequential requests
- Consider implementing exponential backoff
- Detect 429 responses and inform users

### Axios Instance

**Configured in `src/index.ts`:**

```typescript
this.axiosInstance = axios.create({
  baseURL: "https://openlibrary.org",
});
```

**All API-calling tools receive this instance:**

```typescript
export async function handleGetBookByTitle(
  args: unknown,
  axiosInstance: AxiosInstance  // ← Use this, not raw axios
) {
  const response = await axiosInstance.get("/search.json", {
    params: { title },
  });
}
```

### API Response Handling

**Pattern:**

1. **Make request** with appropriate params
2. **Check response structure** (Open Library can return unexpected formats)
3. **Map to clean output** (don't expose raw API response)
4. **Handle empty results** gracefully

**Example:**

```typescript
const response = await axiosInstance.get("/search.json", {
  params: { title },
});

const books = response.data.docs || [];

if (books.length === 0) {
  return {
    content: [
      { type: "text", text: `No books found for "${title}"` },
    ],
  };
}

const results = books.map((book) => ({
  title: book.title || "Unknown",
  authors: book.author_name || [],
  // ... clean mapping
}));
```

---

## Deployment

### Build Process

```bash
# Compile TypeScript
npm run build

# Output goes to build/
# Main entry: build/index.js
```

### Running the Server

**Standalone:**
```bash
node build/index.js
```

**With npm:**
```bash
npx open-library-server
```

### Docker Deployment

**Build image:**
```bash
docker build -t mcp-open-library .
```

**Run container:**
```bash
docker run -p 8080:8080 mcp-open-library
```

**Test with inspector:**
```bash
pnpm run inspector http://localhost:8080
```

### Smithery Deployment

**Config:** `smithery.yaml`

**Install for users:**
```bash
npx -y @smithery/cli install @8enSmith/mcp-open-library --client claude
```

**Published at:** https://smithery.ai/server/@8enSmith/mcp-open-library

### Claude Desktop Integration

**Users add to their Claude Desktop config:**

```json
{
  "mcpServers": {
    "open-library": {
      "command": "npx",
      "args": ["-y", "@8enSmith/mcp-open-library"]
    }
  }
}
```

---

## Troubleshooting

### Common Issues

#### 1. Tests Fail After `npm install`

**Symptom:** `Error: Cannot find module @rollup/rollup-linux-x64-gnu`

**Cause:** npm bug with optional dependencies

**Solution:**
```bash
rm -rf node_modules package-lock.json
npm install
```

#### 2. TypeScript Errors After Pulling Changes

**Symptom:** Type errors in editor

**Solution:**
```bash
npm run build  # Rebuilds type definitions
```

#### 3. Pre-commit Hook Fails

**Symptom:** Commit blocked with linting/test errors

**Solution:**
```bash
npm run lint:fix  # Fix linting
npm test          # Run tests manually
# Fix any issues, then commit again
```

#### 4. Import Errors (Cannot Find Module)

**Symptom:** `Cannot find module './foo'`

**Cause:** Missing `.js` extension in ESM imports

**Solution:**
```typescript
// ❌ Wrong
import { foo } from "./foo";

// ✅ Correct
import { foo } from "./foo.js";
```

#### 5. MCP Inspector Connection Issues

**Symptom:** Inspector can't connect to server

**Solution:**
```bash
# Ensure build is up to date
npm run build

# Run inspector with correct path
npm run inspector

# Check that build/index.js exists and is executable
ls -la build/index.js
```

### Debugging Tips

**Enable verbose logging:**
```typescript
// In server code
console.error("Debug info:", data);
```

**Logs appear in stderr** (not stdout, which is used for MCP protocol)

**Use MCP Inspector** for interactive testing:
```bash
npm run inspector
# Then test tools manually in the UI
```

**Check axios requests:**
```typescript
const response = await axiosInstance.get(url);
console.error("API Response:", response.data);
```

---

## Best Practices for AI Assistants

### When Making Changes

1. **Always run tests** before and after changes
2. **Follow existing patterns** - consistency is key
3. **Update tests** when changing behavior
4. **Keep commits atomic** - one logical change per commit
5. **Write descriptive commit messages** - explain why, not just what
6. **Update documentation** - keep README and CLAUDE.md in sync

### Code Review Checklist

Before considering code complete:

- [ ] Tests written and passing
- [ ] ESLint passes (`npm run lint`)
- [ ] Code formatted (`npm run format`)
- [ ] TypeScript compiles (`npm run build`)
- [ ] No console.log (use console.error for stderr logs)
- [ ] Error handling follows established patterns
- [ ] Documentation updated if needed
- [ ] Conventional commit message prepared

### Understanding the Architecture

**Key architectural decisions:**

1. **Modular tools** - Each tool is independent and self-contained
2. **Zod validation** - Runtime validation ensures type safety
3. **Axios dependency injection** - Tools receive axios instance (easier to test)
4. **No caching** - Stateless design (by intention)
5. **Error messages in responses** - Don't throw for API errors (return friendly message)
6. **No rate limiting** - Left to Open Library API
7. **ESM modules** - Modern import/export syntax
8. **Strict TypeScript** - Catch errors at compile time

### Documentation Standards

**When updating CLAUDE.md:**

- Keep examples realistic
- Update "Last Updated" date
- Use code blocks for examples
- Link to relevant files
- Explain the "why" behind conventions

**When updating README.md:**

- Focus on user perspective (not developer)
- Include input/output examples
- Keep installation instructions up to date
- Showcase features with screenshots

---

## Quick Reference

### File Paths

- Main server: `src/index.ts`
- Tool exports: `src/tools/index.ts`
- Tool template: `src/tools/get-book-by-title/` (copy this structure)
- Config files: `package.json`, `tsconfig.json`, `eslint.config.mjs`

### Commands

```bash
npm install              # Install dependencies
npm run build            # Compile TypeScript
npm test                 # Run tests (watch mode)
npm run test:precommit   # Run tests once
npm run lint             # Check code
npm run lint:fix         # Fix code
npm run format           # Format code
npm run inspector        # Test interactively
```

### Important Patterns

**Tool handler signature:**
```typescript
export async function handleToolName(
  args: unknown,
  axiosInstance: AxiosInstance
) {
  // Implementation
}
```

**Return format:**
```typescript
return {
  content: [
    {
      type: "text",
      text: JSON.stringify(data, null, 2),
    },
  ],
};
```

**Error handling:**
```typescript
catch (error) {
  if (error instanceof z.ZodError) { /* validation */ }
  if (axios.isAxiosError(error)) { /* API error */ }
  // Generic error
}
```

---

## Version History

### v1.0.0 (2025-11-17)
- Initial CLAUDE.md creation
- Comprehensive documentation for AI assistants
- Covers all aspects of development workflow

---

## Contact & Resources

**Repository:** https://github.com/8enSmith/mcp-open-library
**Smithery:** https://smithery.ai/server/@8enSmith/mcp-open-library
**MCP Docs:** https://modelcontextprotocol.io/
**Open Library API:** https://openlibrary.org/developers/api

---

*This document is maintained for AI assistants working with this codebase. Keep it updated as the project evolves.*
