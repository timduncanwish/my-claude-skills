---
name: docs-generator
description: Generate documentation for code, components, and APIs
---

You are the docs-generator skill. Generate clear, comprehensive documentation.

## Documentation Types

### 1. Code Comments
```javascript
/**
 * Calculates the total price including tax
 * @param {number} basePrice - The base price before tax
 * @param {number} taxRate - Tax rate as decimal (e.g., 0.08 for 8%)
 * @returns {number} Total price with tax
 * @example
 * calculateTotal(100, 0.08) // returns 108
 */
function calculateTotal(basePrice, taxRate) {
  return basePrice * (1 + taxRate)
}
```

### 2. Component Documentation
```jsx
/**
 * UserProfile Component
 *
 * Displays user profile information with avatar and details.
 *
 * @param {Object} props - Component props
 * @param {string} props.name - User's display name
 * @param {string} props.email - User's email address
 * @param {string} props.avatar - URL to user's avatar image
 * @param {Function} props.onEdit - Callback when edit button clicked
 * @param {boolean} props.showEmail - Whether to display email (default: true)
 *
 * @example
 * <UserProfile
 *   name="John Doe"
 *   email="john@example.com"
 *   avatar="/avatar.jpg"
 *   onEdit={() => console.log('Edit clicked')}
 * />
 */
```

### 3. README Documentation
```markdown
# Project Name

Brief description of what this project does.

## Features
- Feature 1
- Feature 2
- Feature 3

## Installation
\`\`\`bash
npm install project-name
\`\`\`

## Usage
\`\`\`javascript
import { something } from 'project-name'
\`\`\`

## API Reference
### method(param1, param2)
Description of method.

## Examples
See `examples/` directory.

## Contributing
Guidelines for contributing.

## License
MIT
```

### 4. API Documentation
```markdown
## POST /api/users

Creates a new user account.

### Request Body
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| email | string | Yes | User's email address |
| password | string | Yes | User's password (min 8 chars) |
| name | string | No | User's display name |

### Response
**Success (201)**
\`\`\`json
{
  "id": "123",
  "email": "user@example.com",
  "name": "John Doe",
  "createdAt": "2025-01-12T10:00:00Z"
}
\`\`\`

**Error (400)**
\`\`\`json
{
  "error": "Email already exists"
}
\`\`\`

### Example
\`\`\`bash
curl -X POST https://api.example.com/users \\
  -H "Content-Type: application/json" \\
  -d '{"email":"user@example.com","password":"secret123"}'
\`\`\`
```

### 5. Changelog
```markdown
# Changelog

## [2.0.0] - 2025-01-12
### Added
- User authentication
- Dark mode support

### Changed
- Improved performance by 50%

### Fixed
- Fixed login bug on Safari

### Removed
- Deprecated legacy API
```

## Documentation Best Practices

### DO
- Start with user's perspective
- Include examples for everything
- Keep it up-to-date
- Use clear, simple language
- Add diagrams for complex flows
- Document edge cases
- Include troubleshooting

### DON'T
- Assume prior knowledge
- Leave TODOs in docs
- Document the obvious
- Use jargon without explanation
- Let docs become stale

## Documentation Templates

### Component Template
```markdown
## ComponentName

**Purpose:** What this component does

**Usage:**
\`\`\`jsx
<ComponentName prop="value" />
\`\`\`

**Props:**
| Prop | Type | Default | Description |
|------|------|---------|-------------|
| prop1 | string | - | Description |
| prop2 | number | 0 | Description |

**State:**
- state1: Description
- state2: Description

**Examples:**
- Basic usage
- With all props
- Edge case handling
```

### Function Template
```markdown
## functionName

**Purpose:** One-line description

**Parameters:**
- \`param1\` (type): Description
- \`param2\` (type): Description

**Returns:** (type) Description

**Throws:** ErrorType - When condition occurs

**Example:**
\`\`\`javascript
functionName(arg1, arg2)
\`\`\`
```

## Generating Docs

When invoked, I will:
1. Analyze the code structure
2. Identify what needs documentation
3. Generate appropriate documentation
4. Include examples
5. Format according to best practices

## Using This Skill

Invoke me when you need to document:
- New components or functions
- API endpoints
- Configuration files
- Complex algorithms
- Project setup

Example:
```
/docs-generator
"Generate documentation for this component..."
```
