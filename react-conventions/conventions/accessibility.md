# Accessibility

## Required attributes

```typescript
// ✅ Good
<Pressable
  onPress={handlePress}
  accessibilityRole="button"
  accessibilityLabel="Submit form"
  accessibilityHint="Submits your information and proceeds to the next step"
  accessibilityState={{ disabled: isLoading }}
>
  <Text>Submit</Text>
</Pressable>

// ❌ Bad — no accessibility info
<Pressable onPress={handlePress}>
  <Text>Submit</Text>
</Pressable>
```

## Accessibility roles

Use appropriate roles:

| Element          | Role                          |
| ---------------- | ----------------------------- |
| Clickable action | `button`                      |
| Navigation link  | `link`                        |
| Text input       | `none` (handled by TextInput) |
| Image            | `image`                       |
| Header text      | `header`                      |
| Checkbox         | `checkbox`                    |
| Switch           | `switch`                      |
| Tab              | `tab`                         |

## Accessibility state

```typescript
<Pressable
  accessibilityRole="checkbox"
  accessibilityState={{
    checked: isChecked,
    disabled: isDisabled,
  }}
>
  <Text>Accept terms</Text>
</Pressable>
```

## Screen reader considerations

```typescript
// Group related elements
<View accessibilityRole="summary" accessibilityLabel={`${title}. ${subtitle}`}>
  <Text>{title}</Text>
  <Text>{subtitle}</Text>
</View>

// Hide decorative elements
<Image
  source={decorativeIcon}
  accessibilityElementsHidden={true}
  importantForAccessibility="no-hide-descendants"
/>
```
