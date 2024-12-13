<html>
<body>
<h3><strong>Recommended Library Structure</strong></h3>
<p>Organize your NX workspace into the following libraries to separate concerns:</p>

Library Name | Purpose
-- | --
libs/state | Handles state management, including Tanstack Query hooks and HeyAPI integration.
libs/presenters | Contains presenter logic for separating business and view logic.
libs/components | Holds reusable presentational components, such as forms, lists, and other UI elements.
apps/my-app | The main application (e.g., for the landscape management organization). Container components live here.


<hr>
<h3><strong>1. <code inline="">libs/state</code></strong></h3>
<p>This library contains state management hooks using <strong>Tanstack Query</strong> and integrates <strong>HeyAPI</strong>-generated hooks and models.</p>
<h4>Folder Structure</h4>
<pre><code>libs/state/
├── src/
│   ├── lib/
│   │   ├── useGetServices.ts
│   │   ├── useCreateService.ts
│   │   └── index.ts
├── index.ts
├── tsconfig.json
</code></pre>
<h4>Files</h4>
<p><strong><code inline="">useGetServices.ts</code></strong></p>
<pre><code class="language-typescript">import { useGetServicesQuery } from '@generated/heyapi-hooks';

export const useGetServices = () =&gt; {
  return useGetServicesQuery();
};
</code></pre>
<p><strong><code inline="">useCreateService.ts</code></strong></p>
<pre><code class="language-typescript">import { useCreateServiceMutation } from '@generated/heyapi-hooks';

export const useCreateService = () =&gt; {
  return useCreateServiceMutation();
};
</code></pre>
<p><strong><code inline="">index.ts</code></strong></p>
<pre><code class="language-typescript">export * from './lib/useGetServices';
export * from './lib/useCreateService';
</code></pre>
<hr>
<h3><strong>2. <code inline="">libs/presenters</code></strong></h3>
<p>This library includes presenter hooks that manage the interaction between state and UI.</p>
<h4>Folder Structure</h4>
<pre><code>libs/presenters/
├── src/
│   ├── lib/
│   │   ├── useServiceListPresenter.ts
│   │   └── index.ts
├── index.ts
├── tsconfig.json
</code></pre>
<h4>Files</h4>
<p><strong><code inline="">useServiceListPresenter.ts</code></strong></p>
<pre><code class="language-typescript">import { useGetServices, useCreateService } from '@myorg/state';
import { useState, useCallback } from 'react';

export interface Service {
  id: string;
  name: string;
  description: string;
}

export const useServiceListPresenter = () =&gt; {
  const { data: services = [], isLoading, refetch } = useGetServices();
  const createServiceMutation = useCreateService();

  const [selectedService, setSelectedService] = useState&lt;Service | null&gt;(null);

  const handleSelectService = useCallback((service: Service) =&gt; {
    setSelectedService(service);
  }, []);

  const handleCreateService = useCallback(
    async (newService: Omit&lt;Service, 'id'&gt;) =&gt; {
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
</code></pre>
<p><strong><code inline="">index.ts</code></strong></p>
<pre><code class="language-typescript">export * from './lib/useServiceListPresenter';
</code></pre>
<hr>
<h3><strong>3. <code inline="">libs/components</code></strong></h3>
<p>This library contains reusable, presentational components.</p>
<h4>Folder Structure</h4>
<pre><code>libs/components/
├── src/
│   ├── lib/
│   │   ├── ServiceList.tsx
│   │   ├── CreateServiceForm.tsx
│   │   └── index.ts
├── index.ts
├── tsconfig.json
</code></pre>
<h4>Files</h4>
<p><strong><code inline="">ServiceList.tsx</code></strong></p>
<pre><code class="language-typescript">import React from 'react';
import { Service } from '@myorg/presenters';

interface ServiceListProps {
  services: Service[];
  onSelectService: (service: Service) =&gt; void;
}

export const ServiceList: React.FC&lt;ServiceListProps&gt; = ({ services, onSelectService }) =&gt; {
  return (
    &lt;div&gt;
      &lt;h1&gt;Services&lt;/h1&gt;
      &lt;ul&gt;
        {services.map((service) =&gt; (
          &lt;li key={service.id} onClick={() =&gt; onSelectService(service)}&gt;
            {service.name} - {service.description}
          &lt;/li&gt;
        ))}
      &lt;/ul&gt;
    &lt;/div&gt;
  );
};
</code></pre>
<p><strong><code inline="">CreateServiceForm.tsx</code></strong></p>
<pre><code class="language-typescript">import React, { useState } from 'react';

interface CreateServiceFormProps {
  onCreateService: (service: { name: string; description: string }) =&gt; void;
}

export const CreateServiceForm: React.FC&lt;CreateServiceFormProps&gt; = ({ onCreateService }) =&gt; {
  const [name, setName] = useState('');
  const [description, setDescription] = useState('');

  const handleSubmit = (e: React.FormEvent) =&gt; {
    e.preventDefault();
    onCreateService({ name, description });
    setName('');
    setDescription('');
  };

  return (
    &lt;form onSubmit={handleSubmit}&gt;
      &lt;input
        type="text"
        placeholder="Service Name"
        value={name}
        onChange={(e) =&gt; setName(e.target.value)}
      /&gt;
      &lt;textarea
        placeholder="Description"
        value={description}
        onChange={(e) =&gt; setDescription(e.target.value)}
      /&gt;
      &lt;button type="submit"&gt;Create Service&lt;/button&gt;
    &lt;/form&gt;
  );
};
</code></pre>
<p><strong><code inline="">index.ts</code></strong></p>
<pre><code class="language-typescript">export * from './lib/ServiceList';
export * from './lib/CreateServiceForm';
</code></pre>
<hr>
<h3><strong>4. <code inline="">apps/my-app</code></strong></h3>
<p>The main application includes container components, where the presenters and components are integrated.</p>
<h4>Folder Structure</h4>
<pre><code>apps/my-app/
├── src/
│   ├── app/
│   │   ├── ServiceListContainer.tsx
│   │   ├── index.tsx
│   └── index.tsx
├── tsconfig.json
</code></pre>
<h4>Files</h4>
<p><strong><code inline="">ServiceListContainer.tsx</code></strong></p>
<pre><code class="language-typescript">import React from 'react';
import { useServiceListPresenter } from '@myorg/presenters';
import { ServiceList, CreateServiceForm } from '@myorg/components';

const ServiceListContainer: React.FC = () =&gt; {
  const {
    services,
    isLoading,
    handleSelectService,
    handleCreateService,
  } = useServiceListPresenter();

  if (isLoading) return &lt;p&gt;Loading services...&lt;/p&gt;;

  return (
    &lt;div&gt;
      &lt;CreateServiceForm onCreateService={handleCreateService} /&gt;
      &lt;ServiceList services={services} onSelectService={handleSelectService} /&gt;
    &lt;/div&gt;
  );
};

export default ServiceListContainer;
</code></pre>
<p><strong><code inline="">index.tsx</code></strong></p>
<pre><code class="language-typescript">import React from 'react';
import ReactDOM from 'react-dom';
import ServiceListContainer from './app/ServiceListContainer';

ReactDOM.render(&lt;ServiceListContainer /&gt;, document.getElementById('root'));
</code></pre>
<hr>
<h3><strong>Summary</strong></h3>
<ul>
<li><strong><code inline="">libs/state</code></strong>: Handles state management with HeyAPI-generated hooks.</li>
<li><strong><code inline="">libs/presenters</code></strong>: Encapsulates business logic and interacts with the state library.</li>
<li><strong><code inline="">libs/components</code></strong>: Contains reusable, dumb UI components.</li>
<li><strong><code inline="">apps/my-app</code></strong>: Integrates all libraries, acting as the application's entry point.</li>
</ul>
<p>This structure ensures modularity, scalability, and testability in your NX monorepo.</p></body></html><!--EndFragment-->
</body>
</html>