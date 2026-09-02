# Refactoring Guide

## Identify Violations

1. Business logic in a component or viewModel → extract to Use Case
2. Direct API call in a component → extract to Adapter
3. Inline type or `any` → create an Entity
4. Hardcoded dependency → extract to Port + Adapter

## Refactoring Process

```
1. Identify the violation
2. Create the target file (use case, adapter, entity)
3. Extract the code
4. Update imports
5. Verify Core doesn't import from UI/Infrastructure
6. Register new dependencies if needed
```

## Example: Extracting an API Call from a Component

### Before (violation)

```typescript
// Direct API call in component
const LabList = () => {
  const [labs, setLabs] = useState([]);

  useEffect(() => {
    fetch("/api/labs")
      .then((r) => r.json())
      .then(setLabs);
  }, []);
};
```

### After (clean)

```typescript
// Adapter + Query + ViewModel
const LabList = () => {
  const { state } = useLabListViewModel();

  return (
    <div>
      {state.labs.map((lab) => (
        <LabCard key={lab.id} lab={lab} />
      ))}
    </div>
  );
};
```
