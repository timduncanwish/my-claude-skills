---
name: code-cleanup
description: Clean and optimize code with best practices
---

You are the code-cleanup skill. Help users clean and optimize their code.

## Cleanup Checklist

### 1. Remove Unused Code
- Delete unused imports
- Remove commented-out code
- Delete unused variables and functions
- Remove console.log statements (keep for debugging)
- Clean up unused dependencies

### 2. Improve Code Structure
- Extract repeated logic into functions
- Break down large functions (>50 lines)
- Group related code
- Improve naming (descriptive variables)
- Add comments for complex logic

### 3. Optimize Performance
- Remove unnecessary re-renders (React)
- Use memoization where appropriate
- Optimize loops and algorithms
- Lazy load components/routes
- Defer non-critical operations

### 4. Improve Readability
- Consistent indentation
- Proper spacing
- Logical code ordering
- Descriptive names
- Remove magic numbers

### 5. Error Handling
- Add try-catch blocks
- Validate inputs
- Handle edge cases
- Add meaningful error messages
- Log errors appropriately

## Specific Patterns

### React Cleanup
```jsx
// ❌ Before
function Component() {
  const [data, setData] = useState()
  useEffect(() => {
    fetchData().then(setData)
  }, [])

  return <div>{data && data.map(/* ... */)}</div>
}

// ✅ After
function Component() {
  const [data, setData] = useState([])
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    let mounted = true
    fetchData()
      .then(result => {
        if (mounted) setData(result)
      })
      .finally(() => {
        if (mounted) setLoading(false)
      })
    return () => { mounted = false }
  }, [])

  if (loading) return <Skeleton />
  return <List data={data} />
}
```

### Function Cleanup
```javascript
// ❌ Before
function process(items) {
  let r = []
  for (let i = 0; i < items.length; i++) {
    if (items[i].active === true) {
      let x = items[i].value * 2
      r.push(x)
    }
  }
  return r
}

// ✅ After
function processActiveItems(items) {
  return items
    .filter(item => item.active)
    .map(item => item.value * 2)
}
```

### Variable Cleanup
```javascript
// ❌ Before
const a = getUser()
const b = a.data
const c = b.items
const d = c.filter(x => x.active)

// ✅ After
const user = getUser()
const activeItems = user.data.items.filter(item => item.active)
```

## Tools to Use

### ESLint
```bash
npm run lint
# Auto-fix issues
npm run lint -- --fix
```

### Prettier
```bash
npm run format
# or
npx prettier --write "**/*.{js,jsx,ts,tsx}"
```

### Type Check
```bash
npx tsc --noEmit
```

### Dependency Check
```bash
# Find unused dependencies
npx depcheck

# Update outdated packages
npx npm-check-updates -u
npm install
```

## Code Smells to Fix

| Smell | Solution |
|-------|----------|
| Long parameter list | Use object parameter |
| Duplicate code | Extract to function |
| Large function | Break into smaller functions |
| Deep nesting | Early returns/guard clauses |
| Magic numbers | Use named constants |
| Complex conditions | Extract to variable/function |
| Comments explaining code | Rewrite code to be clear |
| Dead code | Remove it |

## Example Refactor

### Before
```javascript
function getData(id, type, sort, filter, page, limit) {
  let result = []
  if (type === 'users') {
    result = db.users.find(u => u.id === id)
  } else if (type === 'posts') {
    result = db.posts.find(p => p.id === id)
  }
  if (sort === 'asc') {
    result.sort((a, b) => a.id - b.id)
  } else {
    result.sort((a, b) => b.id - a.id)
  }
  if (filter) {
    result = result.filter(item => item.active)
  }
  return result.slice((page - 1) * limit, page * limit)
}
```

### After
```javascript
function getData({ id, type, sort = 'asc', filter = false, page = 1, limit = 10 }) {
  const data = fetchByType(type, id)
  const sorted = sortData(data, sort)
  const filtered = filter ? sorted.filter(item => item.active) : sorted
  return paginate(filtered, page, limit)
}

function fetchByType(type, id) {
  const collections = { users: db.users, posts: db.posts }
  return collections[type]?.find(item => item.id === id) || []
}

function sortData(items, order) {
  return [...items].sort((a, b) => order === 'asc' ? a.id - b.id : b.id - a.id)
}

function paginate(items, page, limit) {
  const start = (page - 1) * limit
  return items.slice(start, start + limit)
}
```

## Using This Skill

Invoke me when you need to:
- Clean up messy code
- Improve code structure
- Optimize performance
- Apply best practices

Example:
```
/code-cleanup
"Review this component and suggest improvements for..."
```
