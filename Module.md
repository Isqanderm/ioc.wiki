# @Module Decorator

The @Module decorator is a crucial part of the Nexus IoC library, used to define modules in your application. A module is a class annotated with a @Module decorator, and it is used to organize and group related components, services, and providers. Modules help in managing the application's structure, making it more maintainable and scalable.

## Purpose

* Organize Application Structure: Modules allow you to logically group related components, services, and providers together.
* Dependency Injection Management: Modules help in managing and injecting dependencies across different parts of the application.
* Modularity: Encourages a modular architecture, making the application easier to understand, develop, and maintain.

## How It Works

A module is defined by decorating a class with the @Module decorator. The decorator takes an object with metadata properties that describe the module, including its providers, imports, and exports.

## Properties of @NsModule Decorator

* imports: An array of modules that are required by this module. These modules will be imported and their exported providers will be available in the current module.
* providers: An array of providers that will be instantiated by the IoC container and can be injected into other components within the module.
* exports: An array of providers that will be available to other modules that import this module.

## Usage

### Example 1: Basic Module
```typescript
import { NsModule, Injectable } from '@nexus-ioc/core';

@Injectable()
class AppService {
  getHello(): string {
    return 'Hello World!';
  }
}

@NsModule({
  providers: [AppService],
})
export class AppModule {}
```

### Example 2: Module with Dependencies

In this example, we define a module that depends on another module. This is achieved using the imports property.

```typescript
import { NsModule, Injectable } from '@nexus-ioc/core';

@Injectable()
class DependencyService {
  getDependency(): string {
    return 'Dependency';
  }
}

@Module({
  providers: [DependencyService],
})
export class DependencyModule {}

@Injectable()
class AppService {
  constructor(private readonly dependencyService: DependencyService) {}

  getHello(): string {
    return `Hello ${this.dependencyService.getDependency()}`;
  }
}

@NsModule({
  imports: [DependencyModule],
  providers: [AppService],
})
export class AppModule {}
```

### Example 3: Exporting Providers

In this example, we define a module that exports its providers to be used by other modules.

```typescript
import { NsModule, Injectable } from '@nexus-ioc/core';

@Injectable()
class SharedService {
  getShared(): string {
    return 'Shared Service';
  }
}

@Module({
  providers: [SharedService],
  exports: [SharedService],
})
export class SharedModule {}

@Injectable()
class AppService {
  constructor(private readonly sharedService: SharedService) {}

  getHello(): string {
    return `Hello from ${this.sharedService.getShared()}`;
  }
}

@NsModule({
  imports: [SharedModule],
  providers: [AppService],
})
export class AppModule {}
```