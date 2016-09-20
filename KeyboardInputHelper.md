# KeyboardInputHelper

``KeyboardInputHelper`` is a readable wrapper under ``KeyboardState`` and ``MouseState``. To work with this, you have to put protected ``KeyboardInputHelper`` into abstract parent and in every child's ``Update()`` call ``base.Update()``.

## Methods

### Mouse

- ``Position GetMousePosition()``
- ``bool WasMouseButtonPressed(MouseButton button)``
- ``bool WasMouseMoved()``
- ``bool IsAnyMouseButtonPressed()``

### Keyboard

- ``bool WasKeyReleased(Keys key)``
- ``bool WasKeyPressed(Keys key)``
- ``bool IsKeyDown(Keys key)``
- ``bool IsKeyUp(Keys key)``
- ``bool IsShiftDown()``
- ``bool IsShiftUp()``
- ``bool WasShiftRelease()``
- ``bool IsCtrlDown()``
- ``bool IsCtrlUp()``
- ``bool WasCtrlRelease()``
- ``bool IsAltDown()``
- ``bool IsAltUp()``
- ``bool WasAltRelease()``
- ``bool WasAnyKeyPressed()``
- ``bool WasAnyKeyFreshPressed()``

## Example of usage.

The usage marked with "<--".

```csharp
// AbstractItem.cs

public abstract class AbstractItem
{
    protected KeyboardInputHelper KeyboardInputHelper { get; }

    protected AbstractItem()
    {
        this.KeyboardInputHelper = new KeyboardInputHelper();
    }

    public virtual void Update(GameTime gameTime)
    {
        this.KeyboardInputHelper.Update(gameTime);
    }
}

// HeadFlyweight.cs

public class HeadFlyweight
{
    #region Singleton

    protected HeadFlyweight()
    {
        Position wait = new Position(0, 0);
        Position up = new Position(0, -1);
        Position down = new Position(0, 1);
        Position left = new Position(-1, 0);
        Position right = new Position(1, 0);

        this.CommandDirectionBinder = new Dictionary<Commands, Position>
        {
            {Commands.Wait, wait},
            {Commands.MoveDown, down },
            {Commands.MoveUp, up },
            {Commands.MoveLeft, left },
            {Commands.MoveRight, right},
        };
    }

    public static HeadFlyweight Instance => SingletonCreator<HeadFlyweight>.CreatorInstance;

    private sealed class SingletonCreator<S>
        where S : class
    {
        #region Public Properties

        public static S CreatorInstance { get; } = (S)typeof(S).GetConstructor(BindingFlags.Instance | BindingFlags.NonPublic,
                                                                                null,
                                                                                new Type[0],
                                                                                new ParameterModifier[0]).Invoke(null);

        #endregion Public Properties
    }

    #endregion Singleton

    #region Public Properties

    public IDictionary<Commands, Position> CommandDirectionBinder { get; set; }

    #endregion Public Properties
}

// Player.cs

public class Player : AbstractItem
{
    public Player()
    {
        this.KeyboardInputHelper.InputKeyPressType = InputKeyPressType.OnDown;
        this.MovementType = MovementType.PressAndHold;
    }

    public MovementType MovementType { get; set; }
    private HeadFlyweight HeadFlyweight { get; }

    public void Draw(SpriteBatch spriteBatch)
    {
        spriteBatch.Draw(this.Texture, this.Position.ToVector2(), Color.Red);
    }

    public override void Update(GameTime gameTime)
    {
        this.ReadInput();
        this.SpeedCut();
        this.Move();

        base.Update(gameTime);
    }

    private void Move()
    {
        this.Position += this.ActualSpeed;
    }

    private void ReadInput()
    {
        bool wasKeyPressed = false;

        foreach (var keyCommandPair in Config.KeyCommandBinding)
        {
            Keys key = keyCommandPair.Key;
            Commands command = keyCommandPair.Value;

            switch (this.MovementType)
            {
                case MovementType.JustPress:
                    if (this.KeyboardInputHelper.WasKeyPressed(key)) // <--
                    {
                        this.ActualSpeed += this.HeadFlyweight.CommandDirectionBinder[command];
                    }
                    break;

                case MovementType.PressAndHold:
                    if (this.KeyboardInputHelper.IsKeyDown(key)) // <--
                    {
                        this.ActualSpeed += this.HeadFlyweight.CommandDirectionBinder[command];
                        wasKeyPressed = true;
                    }
                    if (this.KeyboardInputHelper.WasKeyReleased(key)) // <--
                    {
                        this.ActualSpeed -= this.HeadFlyweight.CommandDirectionBinder[command];
                        wasKeyPressed = true;
                    }
                    break;

                default:
                    throw new ArgumentOutOfRangeException();
            }
        }

        if (!wasKeyPressed) // due to MovementType == MovementType.PressAndHold
        {
            this.ActualSpeed.SetZero();
        }
    }

    private void SpeedCut()
    {
        if (Math.Abs(this.ActualSpeed.X) > Config.MaxSpeedX)
        {
            this.ActualSpeed.X = Math.Sign(this.ActualSpeed.X) * Config.MaxSpeedX;
        }

        if ((Math.Abs(this.ActualSpeed.Y)) > Config.MaxSpeedY)
        {
            this.ActualSpeed.Y = Math.Sign(this.ActualSpeed.Y) * Config.MaxSpeedY;
        }
    }
}
```