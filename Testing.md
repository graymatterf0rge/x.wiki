# Jest 
## Simple Assertions
A basic assertion is made of 2 parts: `expect` and a matcher
```javascript
test('adds 1 + 2 to equal 3', () => {
  expect(sum(1, 2)).toBe(3);
});
```
## Matchers
`toBe` was the matcher used in the example, but there are several available:

### Truthiness
* toBeNull matches only null
* toBeUndefined matches only undefined
* toBeDefined is the opposite of toBeUndefined
* toBeTruthy matches anything that an if statement treats as true
* toBeFalsy matches anything that an if statement treats as false

### Numbers
* toBeGreaterThan
* toBeGreaterThanOrEqual
* toBeLessThan
* toBeLessThanOrEqual
* toEqual
* toBeCloseTo

### Strings
* toMatch
* not.toMatch

### Arrays and iterables
* toContain

### Exceptions
* toThrow

## Mocks

# Testing-Library

# Playwright

# A11y (Accessibility)
