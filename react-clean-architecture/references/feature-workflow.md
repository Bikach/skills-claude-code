# Feature Workflow

Full walkthrough for creating a new feature, using "Start Lab" in the `labs` bounded context as an example.

## Step 1: Core — Entities

Define business types.

```typescript
// modules/labs/core/entities/LabSession.entity.ts
export interface LabSession {
  id: string;
  labId: string;
  status: "ACTIVE" | "EXPIRED" | "RELEASED";
  startedAt: string;
  expiresAt: string;
}

// modules/labs/core/entities/LabError.entity.ts
export type LabError =
  | { type: "LAB_CAPACITY_EXCEEDED"; labId: string }
  | { type: "LAB_NOT_FOUND"; labId: string }
  | { type: "NETWORK_ERROR" };
```

## Step 2: Core — Port

Define the repository contract.

```typescript
// modules/labs/core/ports/LabRepository.port.ts
import { Result } from "@/types/Result";
import { LabSession, LabError } from "../entities/LabSession.entity";

export interface StartLabParams {
  labId: string;
}

export interface LabRepository {
  start(params: StartLabParams): Promise<Result<LabSession, LabError>>;
  getById(id: string): Promise<Result<LabSession, LabError>>;
  release(id: string): Promise<Result<void, LabError>>;
}
```

## Step 3: Core — Use Case (if business logic needed)

```typescript
// modules/labs/core/usecases/StartLab.usecase.ts
import { Result, ok, fail } from "@/types/Result";
import { LabSession, LabError } from "../entities/LabSession.entity";
import { LabRepository, StartLabParams } from "../ports/LabRepository.port";

export class StartLabUseCase {
  constructor(private labRepository: LabRepository) {}

  async execute(params: StartLabParams): Promise<Result<LabSession, LabError>> {
    // Business validation if needed
    if (!params.labId.startsWith("LAB_")) {
      return fail({ type: "LAB_NOT_FOUND", labId: params.labId });
    }

    return this.labRepository.start(params);
  }
}
```

## Step 4: Infrastructure — Adapter

Implement the port.

```typescript
// modules/labs/infrastructure/adapters/LabApi.adapter.ts
import { Result, ok, fail } from "@/types/Result";
import { LabSession, LabError } from "../../core/entities/LabSession.entity";
import { LabRepository, StartLabParams } from "../../core/ports/LabRepository.port";
import { LabSessionApiResponse } from "./LabSessionApiResponse.model";

export class LabApiAdapter implements LabRepository {
  private baseUrl = "/api";

  async start(params: StartLabParams): Promise<Result<LabSession, LabError>> {
    try {
      const response = await fetch(`${this.baseUrl}/labs/start`, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(params),
      });

      if (response.status === 409) {
        return fail({ type: "LAB_CAPACITY_EXCEEDED", labId: params.labId });
      }

      if (!response.ok) {
        return fail({ type: "NETWORK_ERROR" });
      }

      const data: LabSessionApiResponse = await response.json();
      return ok(this.mapToEntity(data));
    } catch {
      return fail({ type: "NETWORK_ERROR" });
    }
  }

  private mapToEntity(response: LabSessionApiResponse): LabSession {
    return {
      id: response.id,
      labId: response.lab_id,
      status: response.status,
      startedAt: response.started_at,
      expiresAt: response.expires_at,
    };
  }

  // ... other methods
}
```

## Step 5: Register the Dependency

```typescript
// modules/app/dependencies/Dependencies.type.ts
import { LabRepository } from "@/modules/labs/core/ports/LabRepository.port";

export interface Dependencies {
  // ... others
  labRepository: LabRepository;
}

// modules/app/dependencies/dependencies.prod.ts
import { LabApiAdapter } from "@/modules/labs/infrastructure/adapters/LabApi.adapter";

export const prodDependencies: Dependencies = {
  // ... others
  labRepository: new LabApiAdapter(),
};
```

## Step 6: UI — Query Keys

```typescript
// modules/labs/ui/hooks/labs.queryKeys.ts
export const labsKeys = {
  all: ["labs"] as const,
  lists: () => [...labsKeys.all, "list"] as const,
  details: () => [...labsKeys.all, "detail"] as const,
  detail: (id: string) => [...labsKeys.details(), id] as const,
};
```

## Step 7: UI — Mutation Hook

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

## Step 8: UI — ViewModel

```typescript
// modules/labs/ui/viewModels/useStartLab.viewModel.tsx
import { useState } from "react";
import { useStartLabMutation } from "../hooks/useStartLab.mutation";

export const useStartLabViewModel = () => {
  const mutation = useStartLabMutation();

  const state = {
    isLoading: mutation.isPending,
    error: mutation.data?.success === false ? mutation.data.error : null,
    session: mutation.data?.success ? mutation.data.data : null,
  };

  const handlers = {
    startLab: (labId: string) => mutation.mutate({ labId }),
  };

  return { state, handlers };
};
```

## Step 9: UI — Page

```typescript
// modules/labs/ui/pages/LabDetailPage.tsx
import { useStartLabViewModel } from "../viewModels/useStartLab.viewModel";

export const LabDetailPage = ({ labId }: { labId: string }) => {
  const { state, handlers } = useStartLabViewModel();

  return (
    <div>
      <h1>Lab {labId}</h1>

      {state.error && (
        <div className="text-red-500">
          {state.error.type === "LAB_CAPACITY_EXCEEDED"
            ? "Lab is full, try again later"
            : "An error occurred"}
        </div>
      )}

      {state.session && (
        <div className="text-green-500">
          Session started! Expires at {state.session.expiresAt}
        </div>
      )}

      <button
        onClick={() => handlers.startLab(labId)}
        disabled={state.isLoading}
        className="btn btn-primary"
      >
        {state.isLoading ? "Starting..." : "Start Lab"}
      </button>
    </div>
  );
};
```
