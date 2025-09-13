# Design Document

## Overview

The twin-stick shooter will be built using three.js with a focus on mobile performance and intuitive touch controls. The architecture follows a modular object-oriented design with clear separation between input handling, game logic, and rendering. The game uses an orthographic camera for true isometric perspective and implements object pooling for optimal performance on mobile devices.

## Architecture

### Core Architecture Pattern

The game follows a layered architecture with these main components:

```
┌─────────────────────────────────────┐
│           Game Manager              │
├─────────────────────────────────────┤
│  Input System  │  Game Logic Layer  │
├─────────────────────────────────────┤
│     Rendering Layer (Three.js)      │
├─────────────────────────────────────┤
│        Mobile Platform Layer        │
└─────────────────────────────────────┘
```

### Game Loop Structure

The main game loop uses `requestAnimationFrame` for smooth 60fps performance:

1. **Input Processing**: Handle touch events and update virtual joysticks
2. **Game Logic Update**: Update player, projectiles, targets, and collision detection
3. **Rendering**: Update three.js scene and render frame
4. **Performance Monitoring**: Track frame rate and adjust quality if needed

### Scene Setup

- **Camera**: OrthographicCamera positioned for isometric view (45-degree angle, looking down)
- **Lighting**: Ambient light with directional light for clear object definition
- **Coordinate System**: Standard three.js Y-up with gameplay constrained to XZ plane

## Components and Interfaces

### Input System

#### VirtualJoystick Class
```typescript
interface VirtualJoystick {
  position: Vector2;
  isActive: boolean;
  deadZone: number;
  maxDistance: number;
  
  update(touchPosition: Vector2): void;
  getDirection(): Vector2;
  reset(): void;
}
```

#### InputManager Class
```typescript
interface InputManager {
  leftJoystick: VirtualJoystick;
  rightJoystick: VirtualJoystick;
  
  handleTouchStart(event: TouchEvent): void;
  handleTouchMove(event: TouchEvent): void;
  handleTouchEnd(event: TouchEvent): void;
  update(): void;
}
```

### Game Entities

#### Player Class
```typescript
interface Player {
  position: Vector3;
  mesh: Group; // Contains box body and cylinder gun
  gunRotation: number;
  moveSpeed: number;
  
  update(moveDirection: Vector2, aimDirection: Vector2): void;
  getGunPosition(): Vector3;
  getGunDirection(): Vector3;
}
```

#### Projectile Class
```typescript
interface Projectile {
  position: Vector3;
  direction: Vector3;
  speed: number;
  mesh: Mesh;
  isActive: boolean;
  
  update(deltaTime: number): void;
  reset(): void;
}
```

#### Target Class
```typescript
interface Target {
  position: Vector3;
  mesh: Mesh;
  isActive: boolean;
  
  spawn(position: Vector3): void;
  destroy(): void;
}
```

### Object Pool System

#### ObjectPool Class
```typescript
interface ObjectPool<T> {
  pool: T[];
  activeObjects: T[];
  
  get(): T | null;
  release(object: T): void;
  update(): void;
}
```

### Game Management

#### GameManager Class
```typescript
interface GameManager {
  scene: Scene;
  camera: OrthographicCamera;
  renderer: WebGLRenderer;
  player: Player;
  projectilePool: ObjectPool<Projectile>;
  targetPool: ObjectPool<Target>;
  inputManager: InputManager;
  
  init(): void;
  update(): void;
  render(): void;
  handleResize(): void;
}
```

## Data Models

### Game State
```typescript
interface GameState {
  isPlaying: boolean;
  score: number;
  targetsDestroyed: number;
  gameTime: number;
}
```

### Configuration
```typescript
interface GameConfig {
  player: {
    moveSpeed: number;
    size: Vector3;
    gunLength: number;
  };
  projectile: {
    speed: number;
    fireRate: number; // 3 rounds per second
    poolSize: number;
    lifetime: number;
  };
  target: {
    spawnRate: number; // every few seconds
    spawnDistance: number;
    poolSize: number;
    size: Vector3;
  };
  camera: {
    distance: number;
    angle: number; // isometric angle
  };
  input: {
    joystickDeadZone: number;
    joystickMaxDistance: number;
  };
}
```

### Collision Detection
```typescript
interface BoundingBox {
  min: Vector3;
  max: Vector3;
  
  intersects(other: BoundingBox): boolean;
  containsPoint(point: Vector3): boolean;
}
```

## Error Handling

### Input Error Handling
- **Touch Event Failures**: Graceful fallback when touch events fail to register
- **Multi-touch Conflicts**: Prevent interference between left and right joystick touches
- **Screen Orientation Changes**: Automatically adjust joystick positions and camera

### Rendering Error Handling
- **WebGL Context Loss**: Implement context restoration with scene rebuilding
- **Performance Degradation**: Automatic quality reduction when frame rate drops below 30fps
- **Memory Management**: Monitor texture and geometry memory usage with cleanup routines

### Game Logic Error Handling
- **Collision Detection Failures**: Fallback collision methods and error logging
- **Object Pool Exhaustion**: Dynamic pool expansion with performance warnings
- **Invalid Game States**: State validation and automatic correction

### Mobile-Specific Error Handling
- **Device Orientation**: Lock to landscape mode or adapt UI accordingly
- **Battery Optimization**: Reduce update frequency when device enters power-saving mode
- **Memory Pressure**: Implement aggressive cleanup when memory warnings occur

## Testing Strategy

### Unit Testing
- **Input System**: Test virtual joystick calculations, touch event handling, and dead zone logic
- **Game Entities**: Test player movement, projectile physics, and target spawning
- **Object Pools**: Test pool allocation, release, and memory management
- **Collision Detection**: Test bounding box calculations and intersection logic

### Integration Testing
- **Game Loop**: Test complete update cycle with all systems integrated
- **Input to Movement**: Test touch input translating to player and gun movement
- **Projectile Lifecycle**: Test firing, collision, and cleanup of projectiles
- **Target System**: Test spawning, collision, and destruction of targets

### Performance Testing
- **Frame Rate**: Ensure consistent 60fps on target mobile devices
- **Memory Usage**: Monitor memory consumption over extended play sessions
- **Touch Responsiveness**: Measure input latency from touch to visual feedback
- **Object Pool Efficiency**: Test pool performance under high load scenarios

### Mobile Device Testing
- **Cross-Device Compatibility**: Test on various screen sizes and resolutions
- **Touch Accuracy**: Verify joystick precision across different device types
- **Performance Scaling**: Test automatic quality adjustment on lower-end devices
- **Battery Impact**: Monitor power consumption during gameplay

### Visual Testing
- **Camera Positioning**: Verify isometric view maintains proper perspective
- **Object Visibility**: Ensure all game elements are clearly visible and distinguishable
- **UI Scaling**: Test virtual joystick scaling across different screen sizes
- **Collision Feedback**: Verify visual feedback for projectile-target collisions

## Implementation Notes

### Three.js Specific Considerations
- Use `MeshBasicMaterial` for optimal mobile performance
- Implement frustum culling for objects outside camera view
- Use `BufferGeometry` for all meshes to reduce memory overhead
- Enable `renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))` for sharp visuals without performance penalty

### Mobile Optimization
- Implement object pooling for all frequently created/destroyed objects
- Use texture atlasing for UI elements to reduce draw calls
- Limit simultaneous projectiles to maintain performance
- Implement level-of-detail (LOD) system if performance issues arise

### Extensibility Considerations
- Design input system to easily add keyboard/gamepad support later
- Create modular target system for different target types
- Implement event system for easy addition of game features (power-ups, effects)
- Design rendering system to support different visual themes