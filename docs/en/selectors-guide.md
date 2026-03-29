# Selector Guidelines for Automation

## Author
Lucas Oliveira

---

## Objective

This document defines best practices for building selectors in automation with a focus on **maintainability**, **resilience**, and **clarity**.

Core principle:

> A selector should not only work today. It should keep working when the DOM changes slightly.

---

## General Principles

### 1. Prefer stable and semantic attributes
Prefer:
- `id`
- `name`
- `data-testid`
- `data-*`
- `aria-label`
- `role`
- stable visible text

Avoid relying on:
- dynamically generated classes
- deeply nested DOM structure
- fragile indexes
- absolute paths

### 2. The best selector is specific but not fragile
A good selector:
- targets exactly one element
- depends on minimal DOM structure
- clearly expresses intent

### 3. Do not use XPath if a better alternative exists
Use XPath mainly when you need DOM relationships:
- parent navigation
- ancestor lookup
- sibling traversal
- contextual selection

---

## Priority Order

1. Stable attributes (`data-*`, `id`, `name`)
2. Accessibility (`role`, `aria-label`, text)
3. Simple CSS selectors
4. Well-structured relative XPath
5. Complex XPath as last resort

---

## What NOT to Do

### 1. Avoid absolute XPath

**Bad**
```xpath
/html/body/div[2]/div[1]/main/div[3]/form/div[2]/button
```

**Better**
```xpath
//form[@id="login-form"]//button[@type="submit"]
```

**Best (if possible)**
```css
#login-form button[type="submit"]
```

---

### 2. Avoid dynamic or visual classes

**Bad**
```xpath
//tr[contains(@class, "zzhide479_tr")]
```

These tend to change and break automation.

---

### 3. Do not combine multiple classes in a single contains

**Bad**
```xpath
//div[contains(@class, "row type")]
```

**Correct**
```xpath
//div[contains(@class, "row") and contains(@class, "type")]
```

---

### 4. Avoid index-based selection

**Bad**
```xpath
(//button[contains(text(), "Continue")])[1]
```

---

### 5. Avoid `[1]` when intent matters

Prefer:
```xpath
//tr[position() = 1]
```

Over:
```xpath
//tr[1]
```

---

### 6. Avoid excessive `//`

**Bad**
```xpath
//div//button//span
```

**Better**
```xpath
//div[@data-testid="actions-container"]/descendant::button/span
```

---

## Best Practices

### 1. Use relative XPath

```xpath
//form[@id="checkout-form"]/descendant::button[@type="submit"]
```

---

### 2. Prefer `descendant::` over implicit `//`

**Less explicit**
```xpath
//div[@id="container"]//button
```

**Better**
```xpath
//div[@id="container"]/descendant::button
```

---

### 3. Use `parent::`

```xpath
//span[normalize-space()="Continue"]/parent::button
```

---

### 4. Use `ancestor::`

```xpath
//input[@name="username"]/ancestor::form
```

---

### 5. Use sibling navigation

```xpath
//label[normalize-space()="Password"]/following-sibling::input
```

```xpath
//td[normalize-space()="Order Status"]/following-sibling::td
```

---

### 6. Use `following::` and `preceding::` carefully

```xpath
//h2[normalize-space()="Shipping"]/following::button[@type="submit"][position() = 1]
```

---

### 7. Use `self::` when needed

```xpath
//node()[self::button or self::a][contains(normalize-space(), "Continue")]
```

---

### 8. Use `contains()` properly

```xpath
//button[contains(normalize-space(), "Continue")]
```

Avoid if exact match is possible.

---

### 9. Always use `normalize-space()` for text

```xpath
//button[normalize-space()="Continue"]
```

---

### 10. Filter by context before position

**Bad**
```xpath
(//input)[3]
```

**Better**
```xpath
//form[@id="login-form"]/descendant::input[@type="password"]
```

---

## Common Axes

- `descendant::`
- `child::`
- `parent::`
- `ancestor::`
- `following-sibling::`
- `preceding-sibling::`
- `following::`
- `preceding::`
- `self::`
- `@attribute`

---

## Class Handling

**Bad**
```xpath
//div[contains(@class, "modal error")]
```

**Good**
```xpath
//div[contains(@class, "modal") and contains(@class, "error")]
```

---

## Practical Examples

### Button with nested text

```xpath
//button[descendant::span[normalize-space()="Continue"]]
```

---

### Input from label

```xpath
//label[normalize-space()="Username"]/following-sibling::input
```

---

### Table row by content

```xpath
//tr[descendant::td[normalize-space()="Invoice"]]
```

---

## PR Review Rules

Flag selectors if:
- absolute XPath is used
- index is used unnecessarily
- relies on dynamic classes
- excessive `//`
- missing `normalize-space()`
- weak or generic targeting

---

## Checklist

- Is there a more stable attribute?
- Is the selector contextual?
- Does it avoid fragile structure?
- Does it avoid index dependency?
- Is it readable?
- Would it survive minor DOM changes?

---

## Final Rule

> Select based on meaning and structure, not just what works quickly.

---

## Team Convention

- Prefer semantic selectors
- Prefer relative XPath
- Use `descendant::` for clarity
- Use structural axes (`parent`, `ancestor`, `siblings`)
- Avoid `[1]`, prefer `position()`
- Use one `contains()` per class
- Avoid dynamic classes
- Always anchor selectors in context

---

## Summary

Good selectors are not the shortest — they are the most reliable.

Poor selectors lead to:
- flaky automation
- maintenance overhead
- production issues

Reliable selectors lead to:
- stable automations
- easier reviews
- long-term scalability

---

**Lucas Oliveira**

