# Exports & Naming

## Named exports only

```typescript
// ✅ Good
export const Button: FC<ButtonProps> = ({ label }) => { ... };

// ❌ Bad
export default function Button({ label }) { ... }
```

## Component typing

Always use `FC<Props>` with arrow functions:

```typescript
// ✅ Good
interface ButtonProps {
  label: string;
  onPress: VoidFunction;
}

export const Button: FC<ButtonProps> = ({ label, onPress }) => {
  return <Pressable onPress={onPress}><Text>{label}</Text></Pressable>;
};

// ❌ Bad
export function Button(props: ButtonProps) { ... }
export const Button = ({ label }: ButtonProps) => { ... }; // Missing FC
```

## Naming conventions

| Element          | Convention                  | Example            |
| ---------------- | --------------------------- | ------------------ |
| Component        | PascalCase                  | `UserProfile.tsx`  |
| Props interface  | `[Component]Props`          | `UserProfileProps` |
| Hook             | camelCase with `use` prefix | `useAuth.ts`       |
| Hook return type | `[Hook]Return`              | `UseAuthReturn`    |
