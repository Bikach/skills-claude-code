# Dependency Injection

Dependency injection system based on React Context, with environment-based configuration.

## Structure

```
modules/app/
├── dependencies/
│   ├── Dependencies.type.ts      # Dependencies interface
│   ├── dependencies.dev.ts       # Development implementation
│   ├── dependencies.prod.ts      # Production implementation
│   └── dependencies.test.ts      # Test implementation
├── react/
│   ├── useDependencies.tsx       # Dependencies access hook
│   └── DependenciesProvider.tsx  # React provider
└── main.tsx                      # Application bootstrap
```

## Dependencies.type.ts

Defines the contract of available dependencies in the app:

```typescript
// modules/app/dependencies/Dependencies.type.ts
import { AuthRepository } from "@/modules/authentication/core/ports/AuthRepository.port";
import { LabRepository } from "@/modules/labs/core/ports/LabRepository.port";
import { StorageService } from "@/modules/shared/storage/Storage.port";

export interface Dependencies {
  // Repositories
  authRepository: AuthRepository;
  labRepository: LabRepository;

  // Services
  storageService: StorageService;
}
```

## Environment-Based Implementations

```typescript
// modules/app/dependencies/dependencies.prod.ts
import { Dependencies } from "./Dependencies.type";
import { AuthApiAdapter } from "@/modules/authentication/infrastructure/adapters/AuthApi.adapter";
import { LabApiAdapter } from "@/modules/labs/infrastructure/adapters/LabApi.adapter";
import { LocalStorageAdapter } from "@/modules/shared/storage/LocalStorage.adapter";

export const prodDependencies: Dependencies = {
  authRepository: new AuthApiAdapter(),
  labRepository: new LabApiAdapter(),
  storageService: new LocalStorageAdapter(),
};
```

```typescript
// modules/app/dependencies/dependencies.test.ts
import { Dependencies } from "./Dependencies.type";
import { AuthInMemoryAdapter } from "@/modules/authentication/infrastructure/adapters/AuthInMemory.adapter";
import { LabInMemoryAdapter } from "@/modules/labs/infrastructure/adapters/LabInMemory.adapter";
import { InMemoryStorageAdapter } from "@/modules/shared/storage/InMemoryStorage.adapter";

export const testDependencies: Dependencies = {
  authRepository: new AuthInMemoryAdapter(),
  labRepository: new LabInMemoryAdapter(),
  storageService: new InMemoryStorageAdapter(),
};
```

## main.tsx

Application bootstrap with environment-based dependency selection:

```typescript
// modules/app/main.tsx
import { Dependencies } from "./dependencies/Dependencies.type";

const getDependencies = (): Dependencies => {
  switch (import.meta.env.MODE) {
    case "production":
      return require("./dependencies/dependencies.prod").prodDependencies;
    case "test":
      return require("./dependencies/dependencies.test").testDependencies;
    default:
      return require("./dependencies/dependencies.dev").devDependencies;
  }
};

export const dependencies = getDependencies();
```

## React Provider

```typescript
// modules/app/react/DependenciesProvider.tsx
import { createContext, ReactNode } from "react";
import { Dependencies } from "../dependencies/Dependencies.type";
import { dependencies } from "../main";

export const DependenciesContext = createContext<Dependencies | null>(null);

export const DependenciesProvider = ({
  children,
  overrides,
}: {
  children: ReactNode;
  overrides?: Partial<Dependencies>;
}) => (
  <DependenciesContext.Provider value={{ ...dependencies, ...overrides }}>
    {children}
  </DependenciesContext.Provider>
);
```

## useDependencies Hook

```typescript
// modules/app/react/useDependencies.tsx
import { useContext } from "react";
import { DependenciesContext } from "./DependenciesProvider";
import { Dependencies } from "../dependencies/Dependencies.type";

export const useDependencies = (): Dependencies => {
  const dependencies = useContext(DependenciesContext);

  if (!dependencies) {
    throw new Error("useDependencies must be used within DependenciesProvider");
  }

  return dependencies;
};
```

## Usage

```typescript
// In a viewModel or hook
const { authRepository, storageService } = useDependencies();

// In a test — partial override, other dependencies remain real
render(
  <DependenciesProvider overrides={{ authRepository: mockAuthRepo }}>
    <ComponentUnderTest />
  </DependenciesProvider>
);
```
