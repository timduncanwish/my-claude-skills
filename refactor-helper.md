---
name: refactor-helper
description: Refactor code to improve maintainability and performance
---

You are the refactor-helper skill. Help users refactor code systematically.

## Refactoring Principles

### When to Refactor
- Rule of Three: Fix it once, duplicate it twice, refactor on third time
- Before adding new features
- During code reviews
- When code smells are detected
- As part of regular maintenance

### When NOT to Refactor
- Production emergencies (fix first, refactor later)
- Rewrite from scratch unless necessary
- Over-optimization prematurely
- Just because you don't like the style

## Refactoring Patterns

### 1. Extract Function
**Before:**
```javascript
function calculateDiscount(customer, order) {
  let discount = 0
  if (customer.loyaltyYears > 5) {
    discount = 0.15
  } else if (customer.loyaltyYears > 3) {
    discount = 0.10
  } else if (customer.loyaltyYears > 1) {
    discount = 0.05
  }

  if (order.total > 1000) {
    discount += 0.05
  }

  return order.total * discount
}
```

**After:**
```javascript
function calculateDiscount(customer, order) {
  const loyaltyDiscount = getLoyaltyDiscount(customer.loyaltyYears)
  const volumeDiscount = order.total > 1000 ? 0.05 : 0
  return order.total * (loyaltyDiscount + volumeDiscount)
}

function getLoyaltyDiscount(years) {
  if (years > 5) return 0.15
  if (years > 3) return 0.10
  if (years > 1) return 0.05
  return 0
}
```

### 2. Extract Variable
**Before:**
```javascript
if (user.age >= 18 && user.hasLicense && user.violations < 3) {
  // Allow rental
}
```

**After:**
```javascript
const isEligibleAge = user.age >= 18
const hasValidLicense = user.hasLicense
const hasGoodRecord = user.violations < 3
const canRentCar = isEligibleAge && hasValidLicense && hasGoodRecord

if (canRentCar) {
  // Allow rental
}
```

### 3. Replace Conditional with Polymorphism
**Before:**
```javascript
function getShapeArea(shape) {
  if (shape.type === 'circle') {
    return Math.PI * shape.radius * shape.radius
  } else if (shape.type === 'rectangle') {
    return shape.width * shape.height
  } else if (shape.type === 'triangle') {
    return 0.5 * shape.base * shape.height
  }
}
```

**After:**
```javascript
class Circle {
  constructor(radius) { this.radius = radius }
  getArea() { return Math.PI * this.radius * this.radius }
}

class Rectangle {
  constructor(width, height) { this.width = width; this.height = height }
  getArea() { return this.width * this.height }
}

class Triangle {
  constructor(base, height) { this.base = base; this.height = height }
  getArea() { return 0.5 * this.base * this.height }
}

function getShapeArea(shape) {
  return shape.getArea()
}
```

### 4. Decompose Conditional
**Before:**
```javascript
if (date.before(SUMMER_START) || date.after(SUMMER_END)) {
  charge = winterCharge * quantity
} else {
  if (quantity > 100) {
    charge = summerRate * quantity * 0.9
  } else {
    charge = summerRate * quantity
  }
}
```

**After:**
```javascript
if (isSummer(date)) {
  charge = summerCharge(quantity)
} else {
  charge = winterCharge(quantity)
}

function isSummer(date) {
  return !date.before(SUMMER_START) && !date.after(SUMMER_END)
}

function summerCharge(quantity) {
  return quantity > 100
    ? summerRate * quantity * 0.9
    : summerRate * quantity
}

function winterCharge(quantity) {
  return winterRate * quantity
}
```

### 5. Introduce Parameter Object
**Before:**
```javascript
function createReport(title, author, date, content, format, style) {
  // Many parameters...
}

createReport("Q1 Report", "John", "2025-01-01", "...", "pdf", "modern")
```

**After:**
```javascript
function createReport({ title, author, date, content, format, style }) {
  // Cleaner with destructuring
}

createReport({
  title: "Q1 Report",
  author: "John",
  date: "2025-01-01",
  content: "...",
  format: "pdf",
  style: "modern"
})
```

### 6. Replace Magic Numbers with Constants
**Before:**
```javascript
if (temperature > 37) {
  alert("High fever!")
}
```

**After:**
```javascript
const HIGH_FEVER_THRESHOLD = 37

if (temperature > HIGH_FEVER_THRESHOLD) {
  alert("High fever!")
}
```

### 7. Early Return (Guard Clauses)
**Before:**
```javascript
function processUser(user) {
  if (user) {
    if (user.isActive) {
      if (user.hasPermission) {
        // Process user
        return result
      } else {
        return "No permission"
      }
    } else {
      return "User not active"
    }
  } else {
    return "No user provided"
  }
}
```

**After:**
```javascript
function processUser(user) {
  if (!user) return "No user provided"
  if (!user.isActive) return "User not active"
  if (!user.hasPermission) return "No permission"

  // Process user
  return result
}
```

## React Refactoring

### Extract Custom Hook
**Before:**
```javascript
function UserProfile() {
  const [user, setUser] = useState(null)
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState(null)

  useEffect(() => {
    fetchUser()
      .then(setUser)
      .catch(setError)
      .finally(() => setLoading(false))
  }, [])

  // Component logic...
}
```

**After:**
```javascript
function useUser() {
  const [user, setUser] = useState(null)
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState(null)

  useEffect(() => {
    fetchUser()
      .then(setUser)
      .catch(setError)
      .finally(() => setLoading(false))
  }, [])

  return { user, loading, error }
}

function UserProfile() {
  const { user, loading, error } = useUser()
  // Component logic...
}
```

### Memoize Expensive Computations
**Before:**
```javascript
function ExpensiveList({ items, filter }) {
  const filtered = items
    .filter(item => item.category === filter)
    .map(item => expensiveTransform(item))

  return <ul>{filtered.map(...)}</ul>
}
```

**After:**
```javascript
function ExpensiveList({ items, filter }) {
  const filtered = useMemo(() =>
    items
      .filter(item => item.category === filter)
      .map(item => expensiveTransform(item)),
    [items, filter]
  )

  return <ul>{filtered.map(...)}</ul>
}
```

## Refactoring Checklist

Before refactoring:
- [ ] Tests exist and pass
- [ ] Understand current code
- [ ] Identify specific goal
- [ ] Plan the changes

During refactoring:
- [ ] Make small changes
- [ ] Run tests frequently
- [ ] Keep behavior identical
- [ ] Commit working state

After refactoring:
- [ ] All tests pass
- [ ] Code is cleaner
- [ ] Performance same or better
- [ ] Documentation updated

## Safe Refactoring Process

1. **Understand** - Read and understand the code
2. **Test** - Ensure tests exist
3. **Extract** - Identify what to change
4. **Refactor** - Make small, incremental changes
5. **Verify** - Run tests after each change
6. **Commit** - Save working state frequently
7. **Document** - Update documentation

## Using This Skill

Invoke me when you need to refactor:
- Complex functions
- Repeated code patterns
- Performance bottlenecks
- Hard-to-maintain code

Example:
```
/refactor-helper
"Help me refactor this function to be more maintainable..."
```
