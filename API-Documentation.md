# API Documentation

## PlayerController.cs
Handles player movement.
```csharp
public class PlayerController : MonoBehaviour {
    void MoveForward(float speed);
    void Rotate(float angle);
}
```

## GameManager.cs
Manages the game state.
```csharp
public class GameManager : MonoBehaviour {
    void StartGame();
    void EndGame();
}
```

