#### Introduction

When creating a game with Ark, it is helpful to be familiarized with three architectural patterns:

1. Entity Component System (ECS)
2. Flux
3. MVVM

Underlying, Ark implements its version of a marriage between Flux and ECS for domain logic. All app logic in Ark uses the ECS paradigm and Flux architecture. Ark uses the MVVM architecture (by wrapping Flux + ECS as its model) to render the game to the View.


#### Initialising game state

To illustrate how to define a game with Ark, we use a simple vending machine game as shown below:

![660px-Turnstile_state_machine_colored.svg](https://hackmd.io/_uploads/HJhZTtTAT.png)



In this game, the player must push some amount of coins into a vending machine until the vending machine state turns from locked to unlocked.


```swift
// First, we define the LockableComponent, which holds the data on whether the entity that owns this component isLocked

struct LockableComponent: Component {
    let isLocked: Bool
}

var blueprint = ArkBlueprint(frameWidth: 820, frameHeight: 1_180) // tells the blueprint what is the frame coordinate bounds
.setup { context in
    let ecsContext = context.ecs
    ecsContext.createEntity(with: [LockableComponent(isLocked: true)] // sets the entity to be locked
})
```


* The entity holding the `LockableComponent` is essentially the Vending Machine. However, as in ECS, we **do not need** to define a `VendingMachineEntity`.
* If you want to name your entity, we encourage you to assign a `NameComponent` instead.


#### Updating game state

> Games in Ark are driven by *events*. Whenever an *event* happens, *actions* are performed in response.

A `Rule` represents an `Action` that is executed once an `ArkEvent` occurs.

In our coin machine example, we have two possible events that occur: `PushEvent` and `CoinEvent`.


```swift
// First, define the events
struct CoinEventData: ArkEventData {
    var coinAmount: Double
}
struct PushEventData: ArkEventData {
    var coinType: CoinTypeEnum // 5c, 20c, 50c, $1 coins
}
struct CoinEvent: ArkEvent {
    static var id = UUID()
    var eventData: ArkEventData?
    var timestamp = Date()
    var priority: Int?

    init(eventData: ArkEventData? = nil, priority: Int? = nil) {
        self.eventData = eventData
        self.priority = priority
    }
}
struct PushEvent: ArkEvent {
    static var id = UUID()
    var eventData: ArkEventData?
    var timestamp = Date()
    var priority: Int?

    init(eventData: ArkEventData? = nil, priority: Int? = nil) {
        self.eventData = eventData
        self.priority = priority
    }
}

// Set up rules
blueprint
.rule(on: PushEvent, then: Forever { pushEvent, context in
    let eventContext = context.events
    var coinAmount = translateCoinTypeToAmount(pushEvent.eventData.coinType)
    var coinEvent = CoinEvent(eventData: CoinEventData(coinAmount: coinAmount))
    eventContext.emit(&coinEvent)
})
.rule(on: CoinEvent, then: Forever { coinEvent, actionContext in
    let ecsContext = context.ecs
    if hasEnoughCoinValue(coinEvent.eventData.coinAmount) {
        guard let lockableEntity = ecsContext.getEntities(with: [LockableComponent.self]).first,
              let lockableComponent = ecsContext.getComponent(ofType: LockableComponent.self, from: lockableEntity)
 else {
            return
}
        ecsContext.upsertComponent(LockableComponent(isLocked: false), to: lockableEntity)
})
```

Through these rules, the game developer is defining the events that move the state of the game from “Locked” to “Unlocked” as shown in the diagram. 



#### Starting the game

To start the game, we create an `Ark` instance with the completed blueprint.

`Ark` initializes the game state using the setup functions and rules defined in the blueprint.


```swift
// wherever the rootView is to be rendered e.g. in UIKit, we can inject this from the SceneDelegate
// NOTE that you should keep a strong reference to this Ark object somewhere so that Ark is not dereferenced
let ark = Ark(rootView: ViewController(), blueprint: blueprint)
```

We run the game by doing the following:

```swift
ark.start()
```


#### Displaying the game

Ark provides a way to render the game out of the box.

While this is optional, this is the *recommended* way to display games created with Ark.


##### Representing viewable objects

To make entities in our game viewable, we attach `RenderableComponent`s, which represent primitives like:
- Shapes
    - `CircleRenderableComponent`
    - `RectRenderableComponent`
    - `PolygonRenderableComponent`
- Bitmap
    - `BitmapImageRenderableComponent`
- Inputs
    - `JoystickRenderableComponent`
    - `ButtonRenderableComponent`


We represent the vending machine entity with an image with the path “vending-machine” like so:


```swift
// 1. Create vending machine bitmap
let vendingMachineBitmap = BitmapImageRenderableComponent(
            imageResourcePath: "vending-machine", // string path to image
            width: 80,
            height: 100)
        .center(CGPoint(x: 500, y: 500)) // the coordinates are relative to the frame defined in the blueprint
        .rotation(0.0)
        .zPosition(1.0)
        .scaleAspectFill()


let blueprint = ArkBlueprint(frameWidth: 820, frameHeight: 1_180)
.setup { context in
    let ecs = context.ecs
        
    // 2. Create vending machine with bitmap
    ecs.createEntity(with: [
        LockableComponent(isLocked: true),
        vendingMachineBitmap
    ])
})
```

##### Placing/positioning viewable objects

Objects are placed either on the *screen* or the *canvas*.

The screen represents the entire screen and is where game controls and UI elements are placed. 

The canvas represents a fixed-size container scaled and centered within the screen. This is usually the game world.

> When using `ArkBlueprint`, we define a `frameWidth` and a `frameHeight` to define the blueprint’s `canvasFrame`. This is the size of the canvas.


```swift
RenderableComponent()
.layer(.canvas)
// x, y are relative to canvas view
.position(x: x, y: y)

RenderableComponent()
.layer(.screen)
// x, y are relative to screen view
.position(x: x, y: y)
```


##### Custom components
 
Custom components can be created by conforming to the `RenderableComponent` protocol.

The `CanvasRenderer` will need to be extended to provide the mapping of the `RenderableComponent` into a `Renderable` so that the component can be rendered.

#### Animating values

Keyframe-based animations can be created easily using `ArkAnimationKit`.

An animation is defined as a value transition over time.

```swift
protocol Animation<T> {
    associatedtype T: Equatable
    
    var keyframes: [AnimationKeyframe<T>] { get }
    var duration: TimeInterval { get }
}

struct AnimationKeyframe<T: Equatable>: Equatable {
    let value: T
    let offset: TimeInterval
    let duration: TimeInterval
}
```

Animations can be defined using the builder exposed by `ArkAnimationKit`. Since animations are generic, animations of different value types can created.

```swift
let spriteAnimation = ArkAnimation()
    .keyframe("Sprite_Effects_Explosion_001", duration: 0.5)
    .keyframe("Sprite_Effects_Explosion_002", duration: 0.5)
    .keyframe("Sprite_Effects_Explosion_003", duration: 0.5)

let fadeInOpacityAnimation = ArkAnimation()
    .keyframe(0, duration: 0)
    .keyframe(1, duration: 1)
```

##### Instantiating animations

Animations have to be *instantiated* to run them.

An `AnimationInstance` is an `Animation` whose current state is determined by its `elapsedDelta`.


```swift
protocol AnimationInstance<T>: AnyObject where T: Equatable {
    associatedtype T
    
    var animation: ArkAnimation<T> { get }
    var elapsedDelta: TimeInterval { get set }
    var updateDelegate: UpdateDelegate<T>? { get }
    var completeDelegate: CompleteDelegate<T>? { get }
    var status: AnimationStatus { get }
    var shouldDestroy: Bool { get set }
    var currentFrame: AnimationKeyframe<T> { get }
}
```

`ArkAnimationInstances` can be instantiated using the following:

```swift
let explosionAnimationInstance = ArkAnimation()
    .keyframe("Sprite_Effects_Explosion_001", duration: 0.5)
    .keyframe("Sprite_Effects_Explosion_002", duration: 0.5)
    .keyframe("Sprite_Effects_Explosion_003", duration: 0.5)
    .toInstance()

```

##### Updating animations

Animation instances are played by updating their `elapsedDelta`. `ArkAnimationKit` provides a convenience component which allows animations to be attached to any entity.

```swift
struct ArkAnimationsComponent: Component {
    var animations: [any AnimationInstance]
}

```

To add animations to an entity, simply add animations to `ArkAnimationsComponent` to automatically update their `elapsedDelta`.

The built-in `AnimationSystem` updates all animation instances in all `ArkAnimationsComponent`  by adding it into the ECS.

```swift
let entity = // define entity
let existingAnimationsComponent = ecs.getComponent(ofType: ArkAnimationsComponent.self, for: entity)
var animationsComponent = existingAnimationsComponent ?? ArkAnimationsComponent()

// Add animation
animationsComponent.animations.append(explosionAnimationInstance)

// Update entity
ecs.upsertComponent(animationsComponent, to: entity)

```

#### Handling animation changes

Keyframe changes are handled via attaching `onUpdate` and `onComplete` callback functions to animation instances. `onUpdate` is called for every frame change, including the last. `onComplete` is called for the last frame


```swift
let animationInstance = ArkAnimation()
    .keyframe(/* ... */)
    .keyframe(/* ... */)
    .toInstance()
    .onUpdate { instance in
       let currentFrame = instance.currentFrame
        // Do stuff with current frame
    }
    .onComplete { instance in
       let currentFrame = instance.currentFrame
        // Do stuff with last frame
                 
         // Mark animation for destroyal
        instance.markForDestroyal()
    }

```


##### Destroying animations

Animation instances can be marked for destroyal via `animationInstance.markForDestroyal()`.

#### Adding sounds
The playing and stopping of sounds is done in an event-driven way and can be specified via rules in ArkBlueprint.

##### Defining a new sound
New sounds can be defined by implementing the `Sound` protocol.
```swift
struct SomeSoundEffect: Sound {
    let filename = "shoot"
    let fileExtension = "mp3"
    let numberOfLoops = 0 // negative for infinite looping
}
```

##### Playing a sound
```swift
// Play SomeSoundEffect on EventA
ArkBlueprint()
    .rule(on: EventA.self, then: Forever { event, context in
        context.audio.play(SomeSoundEffect())
    })
```
Multiple instances of the same sound can be playing at any one point of time.

##### Stopping a sound
```swift
// To stop a particular sound, a unique audioplayer UUID should be
// passed into the `play` method. This enables granular control over
// multiple instances of the same sound.

let uuid = UUID() // can be an EntityID passed through event.eventData too
ArkBlueprint()
    .rule(on: EventA.self, then: Forever { event, context in
        context.audio.play(SomeSoundEffect(), playerId: uuid)
    })
    .rule(on: EventB.self, then: Forever { event, context in
        context.audio.stop(SomeSoundEffect(), playerId: uuid)
    })
```
If no `playerId` is passed into the `.stop` method, all instances of the given sound will be stopped.

#### Defining game physics

Ark comes with a 2D physics engine that can simulate physics interactions.

An entity can participate in the game's physics world by having a `PhysicsComponent`, `PositionComponent` and `RotationComponent`.

##### Physical properties available:
The `PhysicsComponent` in the ArkPhysicsKit provides a comprehensive set of properties to define the physics characteristics of entities within a game or simulation environment. 
- Shape: Determines the geometric form of the physics body (circle, rectangle)
- Size: Specifies the dimensions for a rectangle shape.
- Radius:  Specifies the dimensions for a circular shape.
- Mass: Indicates the mass of the entity.
- Velocity: Represents the current velocity of the entity as a vector. 
- isDynamic: A boolean indicating if the entity is movable (true) or static (false)
- affectedByGravity: A boolean to indicate if the entity is affected by gravity.
- linearDamping: Damping of the linear velocity over time, simulates friction or air resistance.
- angularDamping: Similar to linear damping but for rotation.
- allowsRotation: Determines if the entity is allowed to rotate when subjected to forces.
- friction: Affects the amount of sliding resistance when in contact with other entities.
- restitution: Controls the bounciness of the entity upon collision with another body.
- categoryBitMask: Defines the category of bodies this physics body belongs to
- collisionBitMask: Specifies which categories of bodies this entity should collide with.
- contactBitMask: Specifies which category of bodies this entity will report a contact with.
- toBeRemoved: A boolean marking an entity to be removed in the simulation.


##### Setting up collision bitmasks
```swift
enum TankGamePhysicsCategory {
    static let none: UInt32 = 0
    static let tank: UInt32 = 0x1 << 0
    static let ball: UInt32 = 0x1 << 1
    static let water: UInt32 = 0x1 << 2
    static let wall: UInt32 = 0x1 << 3
    static let rock: UInt32 = 0x1 << 4
}

```
##### Creating a physics body
Example of an entity to be added into the physics simulation:
```swift  
ecsContext.createEntity(with: [
    PositionComponent(position: CGPoint(x: 400, y: 1_000)),
    RotationComponent(angleInRadians: Double.pi),
    PhysicsComponent(shape: .rectangle, 
                     size: CGSize(width: 80, height: 100),
                     mass: 1.0,
                     velocity: .zero,
                     isDynamic: false,
                     affectedByGravity: false
                     linearDamping: 0.1,
                     angularDamping: 1.0,
                     friction: 0.0
                     allowsRotation: false, 
                     restitution: 0,
                     // The entity has the category of a tank (It can contain multiple categories to compose different set of contact handling).
                     categoryBitMask: TankGamePhysicsCategory.tank,
                     // The entity will simulate a collision with rock, wall or tank.
                     collisionBitMask: TankGamePhysicsCategory.rock | TankGamePhysicsCategory.wall | TankGamePhysicsCategory.tank,
                     // The entity will emit a contact event with a ball, tank wall or water.
                     contactTestBitMask: TankGamePhysicsCategory.ball | TankGamePhysicsCategory.tank | TankGamePhysicsCategory.wall | TankGamePhysicsCategory.water)
])

```

##### Destroying entities with physics bodies

To destroy an entity with a physics body, you can mark it to be destroyed via setting `PhysicsComponent.toBeRemoved` to `true`