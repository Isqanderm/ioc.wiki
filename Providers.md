# Providers in Nexus IoC

Providers in Nexus IoC are fundamental components that define how the IoC container should resolve dependencies. They allow for flexible and modular configuration of how instances are created and managed. There are several types of providers: class providers, value providers, factory providers, and existing providers.

# Class Provider

A class provider tells the IoC container to instantiate a class when a dependency is requested. This is the most common type of provider.

```typescript
import { Module, Injectable } from '@nexus-ioc/core';

@Injectable()
class AppService {
  getHello(): string {
    return 'Hello World!';
  }
}

@Module({
  providers: [AppService],
})
export class AppModule {}
```

# Class Provider with `useClass`

A class provider can also use the useClass property to specify a different implementation class.

## Purpose

To provide an alternate class implementation for an interface or abstract class.

```typescript
import { Module, Injectable } from '@nexus-ioc/core';

interface GreetingService {
  getGreeting(): string;
}

@Injectable()
class EnglishGreetingService implements GreetingService {
  getGreeting(): string {
    return 'Hello!';
  }
}

@Injectable()
class SpanishGreetingService implements GreetingService {
  getGreeting(): string {
    return '¡Hola!';
  }
}

@Module({
  providers: [
    { provide: 'GreetingService', useClass: EnglishGreetingService },  // Use EnglishGreetingService as the implementation
  ],
})
export class AppModule {}
```

# Value Provider

A value provider tells the IoC container to use a specific value for the dependency. This is useful for configuration values or constants.

## Purpose

* To provide a constant or configuration value.
* To share common values across multiple components.

```typescript
import { Module, Injectable, Inject } from '@nexus-ioc/core';

const CONFIG = { apiUrl: 'https://api.example.com' };

@Injectable()
class AppService {
  constructor(
    @Inject('CONFIG') private readonly config: typeof CONFIG,
  ) {}

  getApiUrl(): string {
    return this.config.apiUrl;
  }
}

@Module({
  providers: [{ provide: 'CONFIG', useValue: CONFIG }],
})
export class AppModule {}
```

# Factory Provider

A factory provider tells the IoC container to use a factory function to create the dependency. This is useful for complex initialization logic or when dependencies need to be created dynamically.

## Purpose

* To provide complex or dynamic instances.
* To run custom initialization logic.

```typescript
import { Module, Injectable } from '@nexus-ioc/core';
import { uid } from "uid";

@Module({
  providers: [
    {
      provide: 'UID_GENERATOR',
      useFactory: () => uid(),
    },
  ],
})
export class AppModule {}
```