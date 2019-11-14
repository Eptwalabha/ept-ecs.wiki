# EPT-ECS
[![NPM](https://nodei.co/npm/ept-ecs.png?compact=true)](https://npmjs.org/package/ept-ecs)  

`ept-ecs` is a Typescript [Entity-component-system](https://en.wikipedia.org/wiki/Entity_component_system) framework.

**:warning: This is still a work in progress!**  
All major features are implemented, but some of them are not optimized yet. As it is, I'd advise you not to use it for commercial games.

- [How to use/Getting start](https://github.com/Eptwalabha/ept-ecs/wiki/Getting-start)
- [List of examples/use cases](https://github.com/Eptwalabha/ept-ecs/wiki/Examples)

## Add this to your project
simply run the following command:
``` bash
npm install --save-dev ept-ecs
```

## Glossary:
- `World`: This is where all the magic happens. Each time its process method is called, all the registered systems are executed. 
- `Entity`: It's just an **id**, it represents anything you'd like.
- `Component`: The **«data»** of your entity, the component is attached to one (and only one) entity.
- `System`: You place the **logic** of your game in this beast. A system can process a set of entities that match a certain configuration of components.
- `Aspect`: This will help you define what kind of entities your systems should process.
- `Manager`: This handles the linking between components and entities.

## TODO

- :white_check_mark: Optimize everything
- :heavy_check_mark: Add a DelayedEntitySystem
- :heavy_check_mark: Add a IntervalSystem & IntervalEntitySystem
- :heavy_check_mark: Battle test the bloody thing
- :heavy_check_mark: Host it on Github
- :heavy_check_mark: Write examples on how to use/implement Systems
- :white_check_mark: Write a proper wiki on how to use the lib (**in progress**)
- :white_check_mark: World.serialize()
