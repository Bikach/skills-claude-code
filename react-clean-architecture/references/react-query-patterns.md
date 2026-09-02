# React Query Patterns

React Query handles **server state** (remote data, cache, synchronization).

## Where to Place React Query Hooks

`useQuery` / `useMutation` hooks live in the **viewModel** or in **dedicated hooks** within the bounded context.

```
modules/[context]/ui/
├── hooks/
│   ├── useLabs.query.ts
│   └── useStartLab.mutation.ts
└── viewModels/
    └── useLabList.viewModel.tsx
```

## Query Keys

Use a factory object for consistency and autocompletion:

```typescript
// modules/labs/ui/hooks/labs.queryKeys.ts
export const labsKeys = {
  all: ["labs"] as const,
  lists: () => [...labsKeys.all, "list"] as const,
  list: (filters: LabFilters) => [...labsKeys.lists(), filters] as const,
  details: () => [...labsKeys.all, "detail"] as const,
  detail: (id: string) => [...labsKeys.details(), id] as const,
};
```

## Query Hook

```typescript
// modules/labs/ui/hooks/useLab.query.ts
import { useQuery } from "@tanstack/react-query";
import { useDependencies } from "@/modules/app/react/useDependencies";
import { labsKeys } from "./labs.queryKeys";

export const useLabQuery = (id: string) => {
  const { labRepository } = useDependencies();

  return useQuery({
    queryKey: labsKeys.detail(id),
    queryFn: () => labRepository.getById(id),
    enabled: !!id,
  });
};
```

## Mutation Hook

```typescript
// modules/labs/ui/hooks/useStartLab.mutation.ts
import { useMutation, useQueryClient } from "@tanstack/react-query";
import { useDependencies } from "@/modules/app/react/useDependencies";
import { StartLabUseCase } from "../../core/usecases/StartLab.usecase";
import { labsKeys } from "./labs.queryKeys";

export const useStartLabMutation = () => {
  const { labRepository } = useDependencies();
  const queryClient = useQueryClient();

  const startLabUseCase = new StartLabUseCase(labRepository);

  return useMutation({
    mutationFn: startLabUseCase.execute.bind(startLabUseCase),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: labsKeys.lists() });
    },
  });
};
```

## Usage in a ViewModel

```typescript
// modules/labs/ui/viewModels/useLabList.viewModel.tsx
import { useLabsQuery } from "../hooks/useLabs.query";
import { useStartLabMutation } from "../hooks/useStartLab.mutation";

export const useLabListViewModel = () => {
  const labsQuery = useLabsQuery();
  const startLabMutation = useStartLabMutation();

  const state = {
    labs: labsQuery.data ?? [],
    isLoading: labsQuery.isLoading,
    error: labsQuery.error,
  };

  const handlers = {
    startLab: (labId: string) => startLabMutation.mutate({ labId }),
    refresh: () => labsQuery.refetch(),
  };

  return { state, handlers };
};
```

## Conventions

| Rule                                    | Example                                |
| --------------------------------------- | -------------------------------------- |
| Query hook naming                       | `use[Entity].query.ts`                 |
| Mutation hook naming                    | `use[Action][Entity].mutation.ts`      |
| Query keys naming                       | `[entity].queryKeys.ts`                |
| Always invalidate after mutation        | `queryClient.invalidateQueries()`      |
| Use case in mutation if business logic  | `new StartLabUseCase(...).execute()`   |
| Direct adapter in query if simple fetch | `repository.getById(id)`               |
