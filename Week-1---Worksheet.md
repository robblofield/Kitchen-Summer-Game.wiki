# 🍳 Kitchen Mutant Shooter – Week 1 Workbook (Expanded Edition)
*Welcome to your first week of game making! We’ll learn Unity basics, get our chef moving, and start thinking like real game developers.*

---

## ✅ WEEK 1 – FOUNDATIONS
**Goal: Learn Unity basics, move the player around, and test on keyboard *and* controller**

**Professional Tip for Young Game Devs:**  
When making games, always test using the same kind of controller your players will use!  
We’ll make sure everything works with **keyboard AND game controller** from the start.

---

## **Day 1 – Unity Intro & Moving the Player**

### ✅ What We’ll Do
- Open Unity and make a new 3D project.
- Learn about **GameObjects** (everything in Unity is an object).
- Move a cube around using **WASD or the left stick on a controller**.

### 🧠 What You’ll Learn
- **GameObjects** = things in the game (like toys in a toy box).
- **Components** = special powers you stick on objects.
- **Rigidbody** = makes objects move with physics.
- **Scripts** = tell objects what to do.
- **Testing Early** = always test movement with both keyboard and controller.

### ✏️ Mini Code Example
This is our first player movement script. It uses Unity’s **Input System** so it works with controllers too.

```csharp
using UnityEngine;
using UnityEngine.InputSystem;

public class PlayerMovement : MonoBehaviour {
    public float moveSpeed = 5f;
    public Rigidbody rb;
    private Vector2 moveInput;

    void Update() {
        // Works for keyboard WASD AND controller stick
        moveInput = Gamepad.current != null && Gamepad.current.leftStick.IsActuated() 
            ? Gamepad.current.leftStick.ReadValue()
            : new Vector2(Input.GetAxis("Horizontal"), Input.GetAxis("Vertical"));
    }

    void FixedUpdate() {
        Vector3 move = new Vector3(moveInput.x, 0, moveInput.y);
        rb.MovePosition(rb.position + move * moveSpeed * Time.fixedDeltaTime);
    }
}
```

### ⭐ Parent Notes
- Show how to switch between keyboard and controller while testing.  
- Explain **variables** (`moveSpeed = 5f`) as “labels for numbers we can change easily.”  
- Let them type it themselves to practice coding syntax.  
- Celebrate the first time they move the cube!

---

## **Day 2 – Blocking Out the Kitchen**

### ✅ What We’ll Do
- Build a kitchen from cubes (counters, walls, fridge).  
- Change colors using **Materials**.

### 🧠 What You’ll Learn
- **Materials** = “skins” that give objects color or texture.  
- **Scene Layout** = thinking about the space the player moves in.

### ⭐ Parent Notes
- Ask your child to explain where enemies might spawn—thinking like a level designer.  
- No need for perfect art, focus on fun!

### 🔄 Testing Tip
- Move the chef around with both keyboard and controller. Check that the kitchen walls stop the player correctly.

---

## **Day 3 – Camera & Bouncy Player**

### ✅ What We’ll Do
- Add a **high angle camera** that follows the player.  
- Make the chef “bounce” to look alive.

### 🧠 What You’ll Learn
- **Parenting** = attaching one object (camera) to another (player).  
- **Mathf.Sin()** = makes a smooth up-and-down wave.

### ✏️ Mini Code Example
```csharp
float bounceSpeed = 5f;
float bounceHeight = 0.1f;

void Update() {
    float bounce = Mathf.Sin(Time.time * bounceSpeed) * bounceHeight;
    transform.localScale = new Vector3(1, 1 + bounce, 1);
}
```

### ⭐ Parent Notes
- Let your child experiment: What happens if `bounceHeight = 0.5f`?

### 🔄 Testing Tip
- Make sure the camera still works when moving with the controller.

---

## **Day 4 – Making the Chef Character**

### ✅ What We’ll Do
- Build a simple chef character by combining shapes (kitbashing).

### 🧠 What You’ll Learn
- **Kitbashing** = making a character out of basic blocks.  
- Focus on **readability** (big chef hat, bright colors).

### ⭐ Parent Notes
- Encourage creativity: giant chef hat, angry eyebrows, silly eyes—fun is more important than realism.

### 🔄 Testing Tip
- Replace the old movement cube with the chef model and test movement again.

---

## **Day 5 – Dodge Roll & Cooldown**

### ✅ What We’ll Do
- Add a **dodge roll** (quick burst of movement).  
- Add a **cooldown timer** to prevent spamming.

### 🧠 What You’ll Learn
- **Timers** = counting seconds in code.  
- **Time.time** = Unity’s built-in stopwatch.

### ✏️ Mini Code Example
```csharp
public float dodgeForce = 10f;
public float dodgeCooldown = 2f;
private float lastDodgeTime = -2f;

void Update() {
    bool dodgePressed = (Gamepad.current != null && Gamepad.current.buttonSouth.wasPressedThisFrame)
        || Input.GetKeyDown(KeyCode.Space);

    if (Time.time - lastDodgeTime >= dodgeCooldown && dodgePressed) {
        rb.AddForce(transform.forward * dodgeForce, ForceMode.Impulse);
        lastDodgeTime = Time.time;
    }
}
```

### ⭐ Parent Notes
- Explain **cooldowns** as “waiting for the move to recharge.”  
- Let them tweak the cooldown and dodgeForce to feel “just right.”

### 🔄 Testing Tip
- Test dodge roll with both keyboard (`Space`) and controller (A button).

---

## 🎉 What We’ve Built So Far (End of Week 1)
- A moving, bouncing chef who can dodge roll around a blocked-out kitchen.  
- Movement works with **keyboard AND controller**.  
- You’re already thinking like a pro by testing on the same kind of controller your players will use.

👏 **Great job! You’ve just made your first playable character!**

Next week: **Shotguns, mutant burgers, and explosions!**