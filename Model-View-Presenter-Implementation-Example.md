Here's a full implementation in **TypeScript** for managing **Services** in the landscape management app, adapting to our requirements. 
It includes the **Model-View-Presenter (MVP)** architecture using **React**, **TypeScript**, **HeyAPI**, **Tanstack Query**, and **Vitest**.

---

### **1. State Management with HeyAPI**
We leverage HeyAPI to auto-generate hooks and models.

#### HeyAPI Service Definitions (example for generating hooks)
Define your API spec for services in OpenAPI and let HeyAPI generate the hooks.

```yaml
# heyapi/openapi.yaml
paths:
  /services:
    get:
      operationId: getServices
      responses:
        '200':
          description: List of services
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Service'
    post:
      operationId: createService
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Service'
      responses:
        '201':
          description: Service created
components:
  schemas:
    Service:
      type: object
      properties:
        id:
          type: string
        name:
          type: string
        description:
          type: string
```

Run HeyAPI to generate the hooks and models:
```bash
heyapi generate --config heyapi.config.json
```

---

### **2. Auto-Generated Hooks**
Assume HeyAPI generates the following hooks:

- `useGetServicesQuery`: Fetches the list of services.
- `useCreateServiceMutation`: Creates a new service.

---

### **3. Presenter Implementation**

The presenter handles service-related logic.

#### `useServiceListPresenter.ts`
```typescript
import { useGetServicesQuery, useCreateServiceMutation } from '@generated/heyapi-hooks';
import { useState, useCallback } from 'react';

export interface Service {
  id: string;
  name: string;
  description: string;
}

export const useServiceListPresenter = () => {
  const { data: services = [], isLoading, refetch } = useGetServicesQuery();
  const createServiceMutation = useCreateServiceMutation();

  const [selectedService, setSelectedService] = useState<Service | null>(null);

  const handleSelectService = useCallback((service: Service) => {
    setSelectedService(service);
  }, []);

  const handleCreateService = useCallback(
    async (newService: Omit<Service, 'id'>) => {
      await createServiceMutation.mutateAsync(newService);
      refetch(); // Refresh services after creation
    },
    [createServiceMutation, refetch]
  );

  return {
    services,
    isLoading,
    selectedService,
    handleSelectService,
    handleCreateService,
  };
};
```

---

### **4. Presentational Components**

These components focus on rendering the UI.

#### `ServiceList.tsx`
```tsx
import React from 'react';
import { Service } from '../presenters/useServiceListPresenter';

interface ServiceListProps {
  services: Service[];
  onSelectService: (service: Service) => void;
}

export const ServiceList: React.FC<ServiceListProps> = ({ services, onSelectService }) => {
  return (
    <div>
      <h1>Services</h1>
      <ul>
        {services.map((service) => (
          <li key={service.id} onClick={() => onSelectService(service)}>
            {service.name} - {service.description}
          </li>
        ))}
      </ul>
    </div>
  );
};
```

#### `CreateServiceForm.tsx`
```tsx
import React, { useState } from 'react';

interface CreateServiceFormProps {
  onCreateService: (service: { name: string; description: string }) => void;
}

export const CreateServiceForm: React.FC<CreateServiceFormProps> = ({ onCreateService }) => {
  const [name, setName] = useState('');
  const [description, setDescription] = useState('');

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    onCreateService({ name, description });
    setName('');
    setDescription('');
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="text"
        placeholder="Service Name"
        value={name}
        onChange={(e) => setName(e.target.value)}
      />
      <textarea
        placeholder="Description"
        value={description}
        onChange={(e) => setDescription(e.target.value)}
      />
      <button type="submit">Create Service</button>
    </form>
  );
};
```

---

### **5. Container Component**

The container links the presenter to the presentational components.

#### `ServiceListContainer.tsx`
```tsx
import React from 'react';
import { useServiceListPresenter } from '@myorg/presenters';
import { ServiceList, CreateServiceForm } from '@myorg/components';

const ServiceListContainer: React.FC = () => {
  const {
    services,
    isLoading,
    handleSelectService,
    handleCreateService,
  } = useServiceListPresenter();

  if (isLoading) return <p>Loading services...</p>;

  return (
    <div>
      <CreateServiceForm onCreateService={handleCreateService} />
      <ServiceList services={services} onSelectService={handleSelectService} />
    </div>
  );
};

export default ServiceListContainer;
```

---

### **6. Testing with React Testing Library and Vitest**

#### Testing the Presenter
```typescript
import { renderHook, act } from '@testing-library/react-hooks';
import { useServiceListPresenter } from './useServiceListPresenter';
import { useGetServicesQuery, useCreateServiceMutation } from '@generated/heyapi-hooks';

jest.mock('@generated/heyapi-hooks', () => ({
  useGetServicesQuery: jest.fn(),
  useCreateServiceMutation: jest.fn(),
}));

test('handles service selection', () => {
  const mockServices = [{ id: '1', name: 'Lawn Care', description: 'Mow the lawn' }];
  (useGetServicesQuery as jest.Mock).mockReturnValue({ data: mockServices, isLoading: false });

  const { result } = renderHook(() => useServiceListPresenter());

  act(() => {
    result.current.handleSelectService(mockServices[0]);
  });

  expect(result.current.selectedService).toEqual(mockServices[0]);
});
```

---

#### Testing Components

##### `ServiceList`
```typescript
import { render, fireEvent } from '@testing-library/react';
import { ServiceList } from './ServiceList';

test('renders services and triggers selection', () => {
  const mockServices = [{ id: '1', name: 'Lawn Care', description: 'Mow the lawn' }];
  const mockOnSelectService = jest.fn();

  const { getByText } = render(
    <ServiceList services={mockServices} onSelectService={mockOnSelectService} />
  );

  fireEvent.click(getByText('Lawn Care - Mow the lawn'));

  expect(mockOnSelectService).toHaveBeenCalledWith(mockServices[0]);
});
```

##### `CreateServiceForm`
```typescript
import { render, fireEvent } from '@testing-library/react';
import { CreateServiceForm } from './CreateServiceForm';

test('handles form submission', () => {
  const mockOnCreateService = jest.fn();

  const { getByPlaceholderText, getByText } = render(
    <CreateServiceForm onCreateService={mockOnCreateService} />
  );

  fireEvent.change(getByPlaceholderText('Service Name'), { target: { value: 'Lawn Care' } });
  fireEvent.change(getByPlaceholderText('Description'), { target: { value: 'Mow the lawn' } });
  fireEvent.click(getByText('Create Service'));

  expect(mockOnCreateService).toHaveBeenCalledWith({
    name: 'Lawn Care',
    description: 'Mow the lawn',
  });
});
```

---

This implementation aligns with the MVP architecture, simplifies data handling using HeyAPI, and provides comprehensive tests with React Testing Library and Vitest.




