# NeedToLear.md — Bách khoa toàn thư làm game 2D trên Unity

> Tài liệu tổng hợp **toàn bộ** thuật toán, hàm API, mô hình thiết kế (design pattern), cấu trúc dữ liệu và kỹ thuật cần biết để làm một game 2D hoàn chỉnh bằng Unity (C#).
> Cách dùng: đọc mục lục → đánh dấu `[x]` vào những gì đã nắm → với mỗi mục, tự code lại 1 demo nhỏ.
> Ký hiệu độ ưu tiên: ⭐ = bắt buộc, ⭐⭐ = nên biết, ⭐⭐⭐ = nâng cao / tuỳ thể loại game.

---

## MỤC LỤC

1. [Nền tảng C# cho game dev](#1-nền-tảng-c-cho-game-dev)
2. [Nền tảng Unity Engine](#2-nền-tảng-unity-engine)
3. [Toán học & Vector](#3-toán-học--vector)
4. [Input (điều khiển)](#4-input-điều-khiển)
5. [Vật lý 2D & Va chạm](#5-vật-lý-2d--va-chạm)
6. [Di chuyển nhân vật (Platformer / Top-down)](#6-di-chuyển-nhân-vật)
7. [Animation](#7-animation)
8. [Camera](#8-camera)
9. [Rendering 2D, Shader, Ánh sáng, VFX](#9-rendering-2d-shader-ánh-sáng-vfx)
10. [Tilemap & Thiết kế màn chơi](#10-tilemap--thiết-kế-màn-chơi)
11. [Cấu trúc dữ liệu](#11-cấu-trúc-dữ-liệu)
12. [AI & Tìm đường](#12-ai--tìm-đường)
13. [Sinh nội dung thủ tục (Procedural Generation)](#13-procedural-generation)
14. [Design Patterns & Kiến trúc game](#14-design-patterns--kiến-trúc-game)
15. [Hệ thống gameplay](#15-hệ-thống-gameplay)
16. [Thuật toán & mô hình theo thể loại game](#16-thuật-toán--mô-hình-theo-thể-loại-game)
17. [UI / UX](#17-ui--ux)
18. [Audio](#18-audio)
19. [Save / Load & Quản lý dữ liệu](#19-save--load--quản-lý-dữ-liệu)
20. [Scene, Asset, Memory management](#20-scene-asset-memory-management)
21. [Tối ưu hiệu năng](#21-tối-ưu-hiệu-năng)
22. [Multiplayer & Mạng](#22-multiplayer--mạng)
23. [Editor scripting & Công cụ](#23-editor-scripting--công-cụ)
24. [Game Juice / Game Feel](#24-game-juice--game-feel)
25. [Debug, Test, Build, Xuất bản, Monetization](#25-debug-test-build-xuất-bản-monetization)
26. [Package / Asset / Tool hệ sinh thái](#26-package--asset--tool-hệ-sinh-thái)
27. [Công thức & Cheat sheet toán](#27-công-thức--cheat-sheet-toán)
28. [Lộ trình học & Dự án luyện tập](#28-lộ-trình-học--dự-án-luyện-tập)

---

## 1. Nền tảng C# cho game dev

### 1.1 Ngôn ngữ cốt lõi ⭐
- [ ] Kiểu dữ liệu: `int`, `float`, `double`, `bool`, `char`, `string`, `byte`, `long`, `enum`, `struct`, `class`
- [ ] Value type vs Reference type (struct vs class — ảnh hưởng GC & hiệu năng)
- [ ] `var`, `const`, `readonly`, `static`, `nullable (?)`, `default`
- [ ] Toán tử: số học, so sánh, logic, bitwise (`& | ^ ~ << >>`), `??`, `?.`, `?:`
- [ ] Câu lệnh điều khiển: `if/else`, `switch` (kể cả switch expression), `for`, `foreach`, `while`, `do-while`, `break`, `continue`, `return`
- [ ] Phương thức: tham số mặc định, `ref`, `out`, `in`, `params`, named argument, expression-bodied member, local function
- [ ] Property (`get; set;`), auto-property, indexer
- [ ] Constructor, static constructor, object initializer

### 1.2 OOP ⭐
- [ ] Encapsulation: `public / private / protected / internal`
- [ ] Inheritance (kế thừa), `virtual`, `override`, `base`, `abstract`, `sealed`
- [ ] Polymorphism (đa hình)
- [ ] Interface (`IDamageable`, `IInteractable`, `IPoolable`…)
- [ ] Composition over Inheritance (tư duy Component của Unity)
- [ ] Abstract class vs Interface — khi nào dùng cái nào
- [ ] `partial class`, `static class`, extension method

### 1.3 Generic & Collection ⭐
- [ ] `List<T>`, `T[]`, `Dictionary<K,V>`, `HashSet<T>`, `Queue<T>`, `Stack<T>`, `LinkedList<T>`, `SortedList`, `SortedDictionary`, `PriorityQueue<TElement,TPriority>` (.NET 6+/Unity 2021.2+ chưa chắc có → tự cài Heap)
- [ ] Generic method / class, ràng buộc `where T : class, new()`, `where T : MonoBehaviour`
- [ ] `IEnumerable`, `IEnumerator`, `yield return`
- [ ] LINQ: `Where`, `Select`, `OrderBy`, `First`, `Any`, `All`, `ToList`, `GroupBy` (⚠ tạo rác GC — tránh dùng trong `Update`)

### 1.4 Delegate, Event, Lambda ⭐
- [ ] `delegate`, `Action`, `Action<T>`, `Func<T,R>`, `Predicate<T>`
- [ ] `event` và `+=`, `-=` (nhớ unsubscribe trong `OnDisable/OnDestroy`)
- [ ] `UnityEvent`, `UnityEvent<T>` (hiện trong Inspector)
- [ ] Lambda `x => x * 2`, closure (cẩn thận bắt biến trong vòng lặp)

### 1.5 Bất đồng bộ ⭐⭐
- [ ] Coroutine: `StartCoroutine`, `StopCoroutine`, `yield return null`, `WaitForSeconds`, `WaitForSecondsRealtime`, `WaitForFixedUpdate`, `WaitForEndOfFrame`, `WaitUntil`, `WaitWhile`
- [ ] `async/await`, `Task`, `Task.Delay` (lưu ý Unity main thread), `Awaitable` (Unity 2023+), **UniTask** (thư viện)
- [ ] `CancellationToken` (huỷ task khi object bị destroy)
- [ ] Thread, `lock`, `ConcurrentQueue` (khi cần chạy nền), C# Job System

### 1.6 Khác ⭐⭐
- [ ] Attribute: `[SerializeField]`, `[Header]`, `[Tooltip]`, `[Range]`, `[Space]`, `[HideInInspector]`, `[System.Serializable]`, `[RequireComponent]`, `[DisallowMultipleComponent]`, `[ExecuteInEditMode]`/`[ExecuteAlways]`, `[CreateAssetMenu]`, `[ContextMenu]`, `[FormerlySerializedAs]`, `[SerializeReference]`
- [ ] Reflection (cơ bản), `System.Type`, `typeof`, `GetType()`
- [ ] Namespace, assembly definition (`.asmdef`) để rút ngắn thời gian compile
- [ ] Exception handling `try/catch/finally`, `using`
- [ ] `string`: `StringBuilder`, string interpolation `$""`, `string.Format`, `Split`, `Join`
- [ ] `System.Random` vs `UnityEngine.Random` (seed!)
- [ ] `DateTime`, `TimeSpan`, `Stopwatch`
- [ ] `System.IO`: `File`, `Directory`, `Path`, `StreamReader/Writer`

---

## 2. Nền tảng Unity Engine

### 2.1 Khái niệm cốt lõi ⭐
- [ ] **GameObject – Component – Transform** (kiến trúc Entity-Component)
- [ ] **Prefab**: Prefab Variant, Nested Prefab, Override, Unpack, Instantiate lúc runtime
- [ ] **Scene**, **Hierarchy**, **Inspector**, **Project**, **Game view**, **Scene view**
- [ ] **Tag**, **Layer**, **Sorting Layer**, **Order in Layer**
- [ ] **Asset**: Sprite, Texture, AudioClip, Material, AnimationClip, ScriptableObject
- [ ] Transform: `position`, `localPosition`, `rotation`, `localRotation`, `localScale`, `parent`, `SetParent`, `Translate`, `Rotate`, `LookAt`, `TransformPoint`, `InverseTransformPoint`, `TransformDirection`
- [ ] World space vs Local space vs Screen space vs Viewport space

### 2.2 Vòng đời MonoBehaviour ⭐ (thứ tự gọi)
```
Awake()  →  OnEnable()  →  Start()
  → [mỗi physics step]  FixedUpdate() → OnTriggerXXX2D / OnCollisionXXX2D
  → [mỗi frame]         Update() → (Animation) → LateUpdate()
  → OnBecameVisible / OnBecameInvisible
  → OnGUI (IMGUI cũ)
  → OnDisable() → OnDestroy()
Khác: Reset(), OnValidate(), OnApplicationPause(), OnApplicationFocus(), OnApplicationQuit(), OnDrawGizmos(), OnDrawGizmosSelected()
```
- [ ] Khi nào dùng `Awake` (khởi tạo nội bộ) vs `Start` (tham chiếu tới object khác)
- [ ] `Update` (logic/input) vs `FixedUpdate` (vật lý) vs `LateUpdate` (camera follow)
- [ ] **Script Execution Order**

### 2.3 Hàm API tối quan trọng ⭐
| Nhóm | Hàm / Thuộc tính |
|---|---|
| Component | `GetComponent<T>()`, `GetComponentInChildren<T>()`, `GetComponentInParent<T>()`, `TryGetComponent<T>(out var c)`, `AddComponent<T>()`, `GetComponents<T>()` |
| Tìm object | `GameObject.Find`, `FindWithTag`, `FindGameObjectsWithTag`, `FindObjectOfType<T>` / `FindFirstObjectByType<T>` / `FindObjectsByType<T>` (⚠ chậm → cache) |
| Tạo / Huỷ | `Instantiate(prefab, pos, rot, parent)`, `Destroy(obj, delay)`, `DestroyImmediate`, `SetActive(bool)`, `activeSelf`, `activeInHierarchy`, `enabled` |
| Tồn tại | `if (obj)` / `obj != null` (Unity overload `==`), `ReferenceEquals` |
| Thời gian | `Time.deltaTime`, `Time.fixedDeltaTime`, `Time.unscaledDeltaTime`, `Time.time`, `Time.realtimeSinceStartup`, `Time.timeScale`, `Time.frameCount`, `Application.targetFrameRate`, `QualitySettings.vSyncCount` |
| So sánh | `CompareTag("Player")` (nhanh hơn `tag ==`) |
| Gửi message | `SendMessage`, `BroadcastMessage` (chậm — nên tránh) |
| Persist | `DontDestroyOnLoad(obj)` |
| Khác | `Application.Quit()`, `Application.persistentDataPath`, `Application.platform`, `Application.isEditor`, `Screen.width/height`, `Screen.SetResolution`, `Cursor.visible`, `Cursor.lockState` |
| Debug | `Debug.Log/LogWarning/LogError`, `Debug.DrawLine`, `Debug.DrawRay`, `Debug.Assert` |

### 2.4 ScriptableObject ⭐⭐
- [ ] Dùng làm **data container** (stats nhân vật, item, enemy, level, skill)
- [ ] Dùng làm **event channel** (SO Event Architecture), **runtime set**, **variable reference**
- [ ] `[CreateAssetMenu(fileName="NewItem", menuName="Game/Item")]`
- [ ] Lưu ý: thay đổi SO trong Editor bị lưu vĩnh viễn, trong build thì không → dùng bản copy `Instantiate(so)` cho runtime state

### 2.5 Project Settings quan trọng ⭐⭐
- [ ] Physics 2D settings (Gravity, Layer Collision Matrix, Velocity Iterations, Queries Start In Colliders, Auto Sync Transforms)
- [ ] Time (Fixed Timestep, Maximum Allowed Timestep)
- [ ] Graphics / Quality / URP Asset
- [ ] Input Manager / Input System
- [ ] Player Settings (resolution, orientation, icon, scripting backend Mono vs IL2CPP, API level)
- [ ] Tags & Layers, Sorting Layers
- [ ] Sprite import: Pixels Per Unit, Filter Mode (Point cho pixel art), Compression, Mesh Type, Pivot, Sprite Mode (Single/Multiple), Slice (Automatic/Grid), 9-slice border

---

## 3. Toán học & Vector

### 3.1 Vector2 / Vector3 ⭐
- [ ] `Vector2(x,y)`, `Vector2.zero/one/up/down/left/right`
- [ ] `magnitude`, `sqrMagnitude` (rẻ hơn, dùng để so sánh khoảng cách)
- [ ] `normalized`, `Normalize()`
- [ ] `Vector2.Distance(a,b)`, `Vector2.Dot(a,b)`, `Vector2.Angle(a,b)`, `Vector2.SignedAngle(a,b)`, `Vector2.Perpendicular(v)`, `Vector2.Reflect(dir, normal)`, `Vector2.Scale`, `Vector2.ClampMagnitude`
- [ ] `Vector2.Lerp`, `LerpUnclamped`, `MoveTowards`, `SmoothDamp`, `Vector2.Max/Min`
- [ ] `Vector3.Cross`, `Vector3.Project`, `Vector3.ProjectOnPlane`, `Vector3.Slerp`, `Vector3.RotateTowards`
- [ ] Chuyển đổi: `(Vector2)transform.position`, `new Vector3(v.x, v.y, 0)`
- [ ] `Vector2Int`, `Vector3Int` (toạ độ lưới / tile)

**Ý nghĩa thực tế**
| Phép toán | Dùng để |
|---|---|
| `(target - self).normalized` | hướng tới mục tiêu |
| `Dot(forward, toTarget) > cos(half FOV)` | kiểm tra mục tiêu trong tầm nhìn / phía trước |
| `Dot(a, b)` = 0 | vuông góc |
| `Cross.z` dấu | mục tiêu bên trái hay phải |
| `Reflect` | đạn nảy, bóng nảy |
| `Perpendicular` | né, strafe, pháp tuyến |

### 3.2 Mathf ⭐
- [ ] `Abs`, `Sign`, `Min`, `Max`, `Clamp`, `Clamp01`, `Floor`, `Ceil`, `Round`, `RoundToInt`, `FloorToInt`, `CeilToInt`
- [ ] `Pow`, `Sqrt`, `Exp`, `Log`, `Log10`
- [ ] `Sin`, `Cos`, `Tan`, `Asin`, `Acos`, `Atan`, `Atan2` (góc từ vector)
- [ ] `Deg2Rad`, `Rad2Deg`, `PI`, `Infinity`, `Epsilon`
- [ ] `Lerp`, `LerpAngle`, `InverseLerp`, `MoveTowards`, `MoveTowardsAngle`, `SmoothDamp`, `SmoothDampAngle`, `SmoothStep`
- [ ] `PingPong`, `Repeat`, `DeltaAngle`
- [ ] `Approximately` (so sánh float an toàn), `Mathf.Epsilon`
- [ ] `Remap` (tự viết): `Mathf.Lerp(outMin, outMax, Mathf.InverseLerp(inMin, inMax, v))`

### 3.3 Quaternion & Góc ⭐⭐
- [ ] Góc từ vector: `float angle = Mathf.Atan2(dir.y, dir.x) * Mathf.Rad2Deg;`
- [ ] Quay sprite 2D: `transform.rotation = Quaternion.Euler(0, 0, angle);` hoặc `transform.eulerAngles`
- [ ] `Quaternion.AngleAxis`, `Quaternion.LookRotation`, `Quaternion.Slerp`, `Quaternion.RotateTowards`, `Quaternion.Inverse`
- [ ] Xoay vector: `Quaternion.Euler(0,0,θ) * Vector2`
- [ ] Công thức xoay tay: `x' = x cosθ − y sinθ`, `y' = x sinθ + y cosθ`
- [ ] `transform.right` (hướng +X sau xoay), `transform.up`
- [ ] Gimbal lock (không quan trọng trong 2D nhưng nên biết)

### 3.4 Interpolation & Easing ⭐⭐
- [ ] Linear: `a + (b−a)t`
- [ ] Lerp "trượt mượt" (exponential smoothing): `x = Lerp(x, target, 1 − Mathf.Exp(−k·dt))` (frame-rate independent)
- [ ] SmoothStep: `3t² − 2t³`; SmootherStep: `6t⁵ − 15t⁴ + 10t³`
- [ ] Easing: In/Out/InOut của Quad, Cubic, Quart, Quint, Sine, Expo, Circ, Back, Elastic, Bounce
- [ ] `AnimationCurve.Evaluate(t)` — vẽ đường cong trong Inspector
- [ ] **Bezier**: quadratic `(1−t)²P0 + 2(1−t)tP1 + t²P2`, cubic (4 điểm)
- [ ] **Catmull-Rom spline**, Hermite spline, B-spline (đường đi mượt qua nhiều điểm)
- [ ] Arc length parameterization (đi đều trên đường cong)

### 3.5 Hình học & Va chạm toán học ⭐⭐
- [ ] Điểm trong hình chữ nhật / hình tròn / đa giác (Ray casting point-in-polygon, winding number)
- [ ] Khoảng cách điểm – đoạn thẳng, điểm – đường thẳng
- [ ] Giao điểm đoạn – đoạn, đường – hình tròn, tia – AABB (slab method)
- [ ] Diện tích đa giác (shoelace), tâm khối (centroid)
- [ ] Convex hull (Graham scan, Andrew monotone chain, Jarvis march)
- [ ] Triangulation: ear clipping, Delaunay (Bowyer–Watson); Voronoi
- [ ] Toạ độ barycentric
- [ ] Chuyển toạ độ: `Camera.main.ScreenToWorldPoint`, `WorldToScreenPoint`, `ViewportToWorldPoint`, `RectTransformUtility.ScreenPointToLocalPointInRectangle`
- [ ] Isometric ↔ Cartesian: `isoX = x − y`, `isoY = (x + y)/2`; ngược lại `x = (isoX + 2·isoY)/2`, `y = (2·isoY − isoX)/2`
- [ ] Hex grid: toạ độ axial/cube/offset, khoảng cách hex, hex ↔ pixel

### 3.6 Xác suất & Ngẫu nhiên ⭐⭐
- [ ] `Random.Range(int min, int maxExclusive)` / `Random.Range(float, float)` (max inclusive với float)
- [ ] `Random.value`, `Random.insideUnitCircle`, `Random.onUnitSphere`, `Random.rotation`, `Random.ColorHSV`
- [ ] `Random.InitState(seed)` → game tái lập được (daily seed, share seed)
- [ ] **Weighted random** (roulette wheel): cộng dồn trọng số rồi chọn
- [ ] **Fisher–Yates shuffle** (xáo bài)
- [ ] Shuffle bag (không lặp ngẫu nhiên "xui")
- [ ] Reservoir sampling
- [ ] Alias method (weighted random O(1))
- [ ] Phân phối: uniform, normal/Gaussian (Box–Muller), Poisson, geometric
- [ ] Pity system (bảo hiểm gacha): xác suất tăng dần theo số lần xui
- [ ] Noise: **Perlin Noise** (`Mathf.PerlinNoise`), Simplex, Value noise, Worley/Cellular, fBm (octaves, lacunarity, persistence), domain warping

```csharp
// Weighted random
int PickWeighted(float[] w) {
    float total = 0; foreach (var x in w) total += x;
    float r = Random.value * total, acc = 0;
    for (int i = 0; i < w.Length; i++) { acc += w[i]; if (r <= acc) return i; }
    return w.Length - 1;
}

// Fisher–Yates
void Shuffle<T>(IList<T> list) {
    for (int i = list.Count - 1; i > 0; i--) {
        int j = Random.Range(0, i + 1);
        (list[i], list[j]) = (list[j], list[i]);
    }
}

// Lerp mượt độc lập framerate
current = Vector2.Lerp(current, target, 1f - Mathf.Exp(-speed * Time.deltaTime));
```

---

## 4. Input (điều khiển)

### 4.1 Input cũ (`UnityEngine.Input`) ⭐
- [ ] `Input.GetAxis("Horizontal")` (có smoothing) vs `GetAxisRaw` (−1, 0, 1)
- [ ] `GetKey`, `GetKeyDown`, `GetKeyUp`
- [ ] `GetButton`, `GetButtonDown`, `GetButtonUp`
- [ ] `Input.mousePosition`, `GetMouseButtonDown(0)`
- [ ] Touch: `Input.touchCount`, `Input.GetTouch(i)`, `Touch.phase` (Began/Moved/Stationary/Ended/Canceled), `deltaPosition`, `fingerId`
- [ ] `Input.acceleration`, `Input.gyro`
- [ ] Joystick: `Input.GetJoystickNames`

### 4.2 Input System mới (`UnityEngine.InputSystem`) ⭐⭐
- [ ] **Input Actions asset**: Action Maps, Actions, Bindings, Control Schemes
- [ ] Action types: Value, Button, Pass-Through
- [ ] Interactions: Press, Hold, Tap, SlowTap, MultiTap; Processors: Normalize, Invert, Deadzone, Scale
- [ ] `PlayerInput` component (Send Messages / Unity Events / C# Events / Invoke)
- [ ] `InputAction.ReadValue<Vector2>()`, `.performed`, `.started`, `.canceled`, `WasPressedThisFrame()`, `IsPressed()`
- [ ] Rebinding runtime: `PerformInteractiveRebinding`, lưu override bằng `SaveBindingOverridesAsJson`
- [ ] Gamepad, Keyboard, Mouse, Touchscreen, `InputUser`, `PlayerInputManager` (local multiplayer)
- [ ] On-Screen Stick / On-Screen Button (mobile)

### 4.3 Kỹ thuật xử lý input trong game ⭐⭐
- [ ] **Input buffering**: lưu lệnh nhấn trong X ms để thực thi khi nhân vật sẵn sàng (combo, jump buffer)
- [ ] **Deadzone** cho analog stick: radial vs axial, rescale
- [ ] Chuẩn hoá đường chéo: `input = Vector2.ClampMagnitude(input, 1)`
- [ ] **Command pattern** cho input (replay, undo, rebinding)
- [ ] Combo detection: chuỗi lệnh + timing window (state machine / trie)
- [ ] Fighting game motion input (↓↘→ + P): lưu history 10–20 frame, so khớp pattern
- [ ] Double tap / long press / swipe detect (touch): ngưỡng thời gian & khoảng cách
- [ ] Virtual joystick (mobile): vector từ tâm → clamp → normalize
- [ ] Drag & drop, click-to-move, select box (RTS), pinch-zoom, two-finger pan
- [ ] Kiểm tra click lên UI: `EventSystem.current.IsPointerOverGameObject()`
- [ ] Raycast từ chuột trong 2D: `Physics2D.Raycast(mouseWorld, Vector2.zero)` hoặc `OverlapPoint`

```csharp
// Input buffer + coyote time (khung)
float jumpBufferTimer, coyoteTimer;
const float JumpBuffer = 0.12f, Coyote = 0.1f;

void Update() {
    if (Input.GetButtonDown("Jump")) jumpBufferTimer = JumpBuffer; else jumpBufferTimer -= Time.deltaTime;
    if (isGrounded) coyoteTimer = Coyote; else coyoteTimer -= Time.deltaTime;

    if (jumpBufferTimer > 0 && coyoteTimer > 0) {
        Jump();
        jumpBufferTimer = coyoteTimer = 0;
    }
}
```

---

## 5. Vật lý 2D & Va chạm

### 5.1 Component vật lý 2D ⭐
- [ ] **Rigidbody2D**: Body Type (Dynamic / Kinematic / Static), Mass, Linear Drag, Angular Drag, Gravity Scale, Collision Detection (Discrete / Continuous), Sleeping Mode, Interpolate (None/Interpolate/Extrapolate), Constraints (Freeze X/Y/Rotation)
- [ ] **Collider2D**: `BoxCollider2D`, `CircleCollider2D`, `CapsuleCollider2D`, `PolygonCollider2D`, `EdgeCollider2D`, `CompositeCollider2D` (gộp tilemap collider)
- [ ] `isTrigger`, `usedByComposite`, `usedByEffector`, `offset`, `size`
- [ ] **PhysicsMaterial2D**: Friction, Bounciness
- [ ] **Joints 2D**: `HingeJoint2D`, `SpringJoint2D`, `DistanceJoint2D`, `FixedJoint2D`, `SliderJoint2D`, `WheelJoint2D`, `TargetJoint2D`, `RelativeJoint2D`, `FrictionJoint2D`
- [ ] **Effectors 2D**: `AreaEffector2D` (gió), `BuoyancyEffector2D` (nước), `PointEffector2D` (nam châm/vụ nổ), `PlatformEffector2D` (one-way platform), `SurfaceEffector2D` (băng chuyền)
- [ ] **Physics2D settings**: Layer Collision Matrix, `Physics2D.gravity`, `Physics2D.IgnoreCollision`, `Physics2D.IgnoreLayerCollision`

### 5.2 Điều khiển Rigidbody2D ⭐
| Cách | Khi nào dùng |
|---|---|
| `rb.velocity` (Unity 6: `rb.linearVelocity`) | di chuyển kiểu arcade, kiểm soát hoàn toàn |
| `rb.AddForce(f, ForceMode2D.Force/Impulse)` | di chuyển vật lý thực, nhảy bằng impulse, knockback |
| `rb.MovePosition(pos)` | kinematic body / di chuyển có va chạm |
| `rb.MoveRotation(angle)` | xoay |
| `rb.position`, `rb.rotation` | set trực tiếp (teleport) |
| `rb.AddTorque`, `angularVelocity` | quay |
| `rb.Cast(dir, results, dist)` | dự đoán va chạm trước khi di chuyển (kinematic controller) |
| `rb.GetContacts`, `GetContact`, `GetPointVelocity`, `GetRelativePoint` | tiếp xúc, tốc độ điểm |
| `rb.simulated`, `rb.bodyType`, `rb.WakeUp/Sleep` | bật/tắt |

- [ ] Chạy di chuyển vật lý trong `FixedUpdate`, đọc input trong `Update`
- [ ] Không di chuyển Rigidbody bằng `transform.position` (làm hỏng interpolation/va chạm)
- [ ] Gravity tuỳ biến: tăng gravity khi rơi (`fallMultiplier`), giảm khi buông phím nhảy (`lowJumpMultiplier`)

### 5.3 Callback va chạm ⭐
- [ ] `OnCollisionEnter2D / Stay2D / Exit2D(Collision2D c)` → `c.contacts`, `c.gameObject`, `c.relativeVelocity`, `c.collider`, `c.otherCollider`, `c.GetContact(0).normal/point`
- [ ] `OnTriggerEnter2D / Stay2D / Exit2D(Collider2D other)`
- [ ] **Bảng điều kiện** gây callback: cần ít nhất 1 bên có Rigidbody2D; trigger vs collision; Static vs Kinematic không va chạm nhau (trừ khi bật `useFullKinematicContacts`)
- [ ] **ContactFilter2D** (lọc layer, normal angle, trigger)

### 5.4 Truy vấn vật lý (Physics Queries) ⭐
| Hàm | Mục đích |
|---|---|
| `Physics2D.Raycast(origin, dir, dist, layerMask)` | tia thẳng: ground check, line of sight, hitscan |
| `Physics2D.RaycastAll`, `RaycastNonAlloc` / `Raycast(..., ContactFilter2D, RaycastHit2D[])` | nhiều kết quả, không tạo rác |
| `Physics2D.CircleCast`, `BoxCast`, `CapsuleCast` | quét hình khối (ground check tốt hơn ray) |
| `Physics2D.LinecastXXX` | tia theo 2 điểm |
| `Physics2D.OverlapCircle`, `OverlapBox`, `OverlapCapsule`, `OverlapArea`, `OverlapPoint` | chọn mục tiêu trong vùng (AoE, detection) |
| `Physics2D.OverlapCircleAll`, `OverlapCircleNonAlloc` | nhiều kết quả |
| `Collider2D.Distance(other)`, `OverlapCollider`, `IsTouching`, `IsTouchingLayers`, `ClosestPoint` | quan hệ giữa 2 collider |
| `Physics2D.GetRayIntersection` | ray từ camera tới 2D collider |
| `Physics2D.SyncTransforms()` | đồng bộ sau khi đổi transform |

- [ ] LayerMask: `1 << layer`, `LayerMask.GetMask("Ground")`, `[SerializeField] LayerMask groundMask`
- [ ] `Gizmos.DrawWireSphere/Cube/Line` để vẽ vùng kiểm tra trong Scene view

```csharp
// Ground check bằng BoxCast
bool IsGrounded() {
    var hit = Physics2D.BoxCast(col.bounds.center, col.bounds.size, 0f, Vector2.down, 0.05f, groundMask);
    return hit.collider != null;
}

// AoE damage
var hits = Physics2D.OverlapCircleAll(center, radius, enemyMask);
foreach (var h in hits) if (h.TryGetComponent<IDamageable>(out var d)) d.TakeDamage(10);
```

### 5.5 Thuật toán va chạm tự cài (để hiểu bản chất / khi không dùng Physics2D) ⭐⭐⭐
- [ ] **AABB vs AABB**: `a.minX < b.maxX && a.maxX > b.minX && a.minY < b.maxY && a.maxY > b.minY`
- [ ] **Circle vs Circle**: `sqrDist < (r1+r2)²`
- [ ] **Circle vs AABB**: clamp tâm tròn vào AABB rồi so khoảng cách
- [ ] **Point in AABB / Circle**
- [ ] **SAT (Separating Axis Theorem)** cho đa giác lồi / OBB
- [ ] **GJK + EPA** (va chạm lồi tổng quát)
- [ ] **Swept AABB** (chống tunneling, trả về thời gian va chạm & pháp tuyến)
- [ ] **Raycast vs AABB** (slab), **Ray vs Circle**, **Ray vs Segment**
- [ ] Phân giải va chạm: Minimum Translation Vector, impulse resolution (`j = −(1+e)·v_rel·n / (1/m1 + 1/m2)`), trượt dọc tường (project velocity lên tiếp tuyến)
- [ ] **Broad phase**: Spatial Hash Grid, Uniform Grid, Quadtree, Sweep & Prune (SAP), BVH, Dynamic AABB Tree
- [ ] **Narrow phase** sau broad phase
- [ ] Tunneling: vật nhanh xuyên tường → Continuous detection, Raycast trước khi di chuyển, giảm timestep
- [ ] Pixel-perfect collision (đọc alpha texture — chậm, hiếm dùng)
- [ ] Kinematic Character Controller: `Cast → di chuyển tới sát bề mặt (skin width) → project phần còn lại lên mặt phẳng trượt → lặp tối đa N lần`

### 5.6 Công thức vật lý cơ bản ⭐⭐
- [ ] Chuyển động đều / biến đổi đều: `v = v0 + a·t`, `s = s0 + v0·t + ½a·t²`
- [ ] Nhảy: vận tốc ban đầu để đạt độ cao h: `v0 = √(2·g·h)`; thời gian tới đỉnh `t = v0/g`
- [ ] Tính gravity & jumpVelocity từ `jumpHeight` và `timeToApex`: `g = 2h/t²`, `v0 = 2h/t`
- [ ] Ném xiên / đạn đạo: `x = v·cosθ·t`, `y = v·sinθ·t − ½gt²`; góc để bắn trúng mục tiêu (nghiệm phương trình bậc 2)
- [ ] Dự đoán vị trí mục tiêu (**lead target / predictive aiming**): giải `|P + V·t − S| = bulletSpeed·t`
- [ ] Ma sát / Drag: `v *= 1/(1 + drag·dt)`; `v = MoveTowards(v, 0, friction·dt)`
- [ ] Gia tốc / giảm tốc di chuyển ngang (acceleration, deceleration, turn-around speed)
- [ ] Lò xo Hooke: `F = −k·x − c·v`; spring damper critically damped
- [ ] Lực hướng tâm, orbit, `F = G·m1·m2/r²`
- [ ] Va chạm đàn hồi / không đàn hồi, hệ số phục hồi
- [ ] Verlet integration (dây, vải, rope), Euler / Semi-implicit Euler / RK4
- [ ] Rope / chain bằng nhiều `HingeJoint2D` hoặc Verlet + `LineRenderer`
- [ ] Ragdoll 2D (Rigidbody2D + joints cho mỗi xương)
- [ ] Buoyancy, wind, explosion force (`AddExplosionForce2D` tự viết)
- [ ] Thời gian chậm (bullet time): `Time.timeScale` + chỉnh `Time.fixedDeltaTime = 0.02f * Time.timeScale`

---

## 6. Di chuyển nhân vật

### 6.1 Platformer ⭐
- [ ] Chạy ngang: acceleration / deceleration / max speed / air control / turn speed
- [ ] **Ground check** (BoxCast / OverlapBox / raycast nhiều tia / `IsTouchingLayers`)
- [ ] **Nhảy**: impulse vs set velocity; **variable jump height** (nhả phím → cắt vận tốc: `if (vy > 0) vy *= 0.5f`)
- [ ] **Coyote time** (nhảy trễ sau khi rời mép)
- [ ] **Jump buffering** (nhấn sớm trước khi chạm đất)
- [ ] **Apex modifiers** (giảm gravity ở đỉnh nhảy để dễ điều khiển)
- [ ] **Fast fall / fall multiplier**, **max fall speed (terminal velocity)**
- [ ] **Double jump / multi-jump / air jump counter**
- [ ] **Wall slide, wall cling, wall jump** (đẩy ngược ra khỏi tường + khoá input ngắn)
- [ ] **Dash** (set velocity cố định trong X giây, tắt gravity, i-frames, cooldown, air dash chỉ 1 lần)
- [ ] **Slope handling** (pháp tuyến mặt dốc, project velocity lên mặt dốc, chống trượt khi đứng, ép sát đất khi đi xuống)
- [ ] **One-way platform** (PlatformEffector2D, hoặc tự `IgnoreCollision` tạm thời khi nhấn Down + Jump)
- [ ] **Moving platform** (cha–con transform, hoặc cộng velocity của platform vào nhân vật)
- [ ] **Corner correction** (đẩy nhân vật qua mép khi đụng nhẹ đầu/chân vào góc)
- [ ] **Ledge grab / climb**
- [ ] **Ladder / rope climbing**
- [ ] **Crouch / slide / roll** (đổi kích thước collider)
- [ ] **Swimming**, **grappling hook** (DistanceJoint2D / SpringJoint2D hoặc tự viết), **swing** (con lắc)
- [ ] **Knockback, hitstun, invulnerability frames**
- [ ] **Respawn / checkpoint**
- [ ] **Stomp enemy** (kiểm tra va chạm từ phía trên: `contact.normal.y > 0.5`)
- [ ] **Sticking to ground** & **step offset** (bậc thang nhỏ)
- [ ] Hướng nhìn: `sr.flipX` hoặc `transform.localScale = new Vector3(dir, 1, 1)`

```csharp
// Platformer controller rút gọn (Rigidbody2D, Dynamic)
[SerializeField] float maxSpeed = 8, accel = 60, decel = 70, jumpHeight = 3.5f, timeToApex = .4f;
[SerializeField] float fallMul = 1.8f, cutMul = 2.2f, maxFall = -20;
Rigidbody2D rb; float gravity, jumpVel;

void Awake() {
    rb = GetComponent<Rigidbody2D>();
    gravity = 2 * jumpHeight / (timeToApex * timeToApex);
    jumpVel = gravity * timeToApex;
    rb.gravityScale = 0;                   // tự tính gravity
}

void FixedUpdate() {
    Vector2 v = rb.linearVelocity;         // Unity 6 (cũ: rb.velocity)
    float target = input.x * maxSpeed;
    float rate = Mathf.Abs(target) > 0.01f ? accel : decel;
    v.x = Mathf.MoveTowards(v.x, target, rate * Time.fixedDeltaTime);

    float g = gravity;
    if (v.y < 0) g *= fallMul;                         // rơi nhanh hơn
    else if (v.y > 0 && !jumpHeld) g *= cutMul;        // nhả phím → cắt nhảy
    v.y = Mathf.Max(v.y - g * Time.fixedDeltaTime, maxFall);

    rb.linearVelocity = v;
}
```

### 6.2 Top-down ⭐
- [ ] 4 hướng / 8 hướng, chuẩn hoá vector chéo
- [ ] `rb.MovePosition(rb.position + dir * speed * Time.fixedDeltaTime)`
- [ ] Di chuyển theo lưới (grid-based): Lerp/MoveTowards giữa các ô, hàng đợi input, kiểm tra ô đích bằng Tilemap / `OverlapPoint`
- [ ] Click-to-move (A* + follow path), Waypoint following
- [ ] Hướng nhìn & aim theo chuột: `Atan2(mouse - player)`
- [ ] Twin-stick shooter (di chuyển + aim độc lập)
- [ ] Y-sorting (sắp xếp độ sâu theo Y): `sr.sortingOrder = -(int)(y * 100)` hoặc Transparency Sort Mode = Custom Axis `(0,1,0)`
- [ ] Interact (E để tương tác): `OverlapCircle` + chọn gần nhất
- [ ] Slide along wall (collide-and-slide)

### 6.3 Các kiểu khác
- [ ] **Endless runner**: auto-run, chuyển làn, cuộn nền (parallax / scroll offset), tăng tốc dần
- [ ] **Flappy-style**: impulse + gravity, pipe spawner
- [ ] **Space shooter**: inertia thruster, bắn đạn, wrap màn hình
- [ ] **Car 2D** (top-down): lateral friction, steering, drift (loại bỏ vận tốc ngang)
- [ ] **Side-scroller vehicle**: WheelJoint2D, motor
- [ ] **Physics puzzle**: kéo thả vật thể, rope, balance
- [ ] **Fighting**: state machine frame-data (startup / active / recovery), hitbox/hurtbox, cancel, cooldown, block, throw, combo counter
- [ ] **Pinball / Breakout**: paddle, reflect bóng, góc bật phụ thuộc điểm va chạm

---

## 7. Animation

### 7.1 Sprite animation ⭐
- [ ] Cắt sprite sheet (Sprite Editor → Slice), thêm Animation Clip bằng kéo thả
- [ ] **Animation window**: keyframe, curve, event, loop, frame rate (samples), tạo animation cho `sprite`, `position`, `scale`, `color`, `enabled`, `material property`
- [ ] **Animator Controller**: State, Transition (has exit time, duration, conditions), Any State, Entry/Exit, Sub-state machine, Layers (weight, avatar mask — trong 2D dùng ít), Parameters (Float, Int, Bool, Trigger)
- [ ] `animator.SetBool/SetFloat/SetInteger/SetTrigger/ResetTrigger`, `Animator.StringToHash` (cache hash)
- [ ] `animator.Play("State")`, `CrossFade`, `GetCurrentAnimatorStateInfo(0).normalizedTime / IsName`, `animator.speed`
- [ ] **Blend Tree 2D** (chọn animation theo hướng di chuyển: Simple Directional, Freeform)
- [ ] **Animation Events** (gọi hàm tại frame: sát thương, tiếng bước chân, bắn đạn)
- [ ] **StateMachineBehaviour** (OnStateEnter/Update/Exit)
- [ ] **Animator Override Controller** (đổi bộ animation cho nhiều nhân vật)
- [ ] **Root motion** (ít dùng 2D)
- [ ] Animation bằng code: đổi `sprite` theo timer (flipbook), coroutine, DOTween
- [ ] Sprite Atlas / Texture Packer cho animation
- [ ] **Playables API** (nâng cao: trộn clip bằng code)
- [ ] **Timeline** (cutscene, trình tự sự kiện): Animation Track, Activation Track, Signal, Cinemachine Track, Audio Track, Control Track, Custom Track
- [ ] **Cutscene / Dialogue sequence** với Timeline + Signal

### 7.2 Skeletal 2D ⭐⭐
- [ ] **2D Animation package**: Sprite Editor → Skinning Editor (bone, weight, geometry), Sprite Skin, Sprite Library / Sprite Resolver (đổi trang phục, swap part)
- [ ] **2D IK** (Inverse Kinematics): CCD, FABRIK, Limb Solver
- [ ] **Spine** / **DragonBones** / **Live2D** (runtime ngoài)
- [ ] Bone-based animation: scale/rotate/translate bone, mesh deformation
- [ ] Mesh deformation, skin weights

### 7.3 Tweening (animation bằng code) ⭐⭐
- [ ] **DOTween**: `transform.DOMove/DOScale/DORotate/DOColor/DOFade`, `.SetEase()`, `.SetLoops()`, `.OnComplete()`, `Sequence`, `DOPunchScale`, `DOShakePosition`, `DOTween.To()`, `DOPath`
- [ ] **LeanTween**, **PrimeTween** (không alloc), **LitMotion**
- [ ] Tự viết tween: coroutine + `AnimationCurve` / easing function
- [ ] State machine animation bằng code (idle/run/jump/attack)

### 7.4 Một số kỹ thuật animation game ⭐⭐
- [ ] Squash & stretch khi nhảy / đáp
- [ ] Anticipation (lùi lại trước khi đánh), Follow-through
- [ ] Hit flash (shader/material đổi trắng 0.1s)
- [ ] Hit stop / freeze frame (xem mục 24)
- [ ] Afterimage / ghost trail khi dash
- [ ] Idle breathing, bobbing (sin wave)
- [ ] Sprite flipping theo hướng, mirror animation
- [ ] Ghép layer (body + weapon + equipment) theo frame (sync animation nhiều sprite renderer)

---

## 8. Camera

### 8.1 Cơ bản ⭐
- [ ] `Camera.orthographic`, `orthographicSize` (nửa chiều cao theo world unit), aspect ratio, `Camera.main`
- [ ] Culling Mask, Clear Flags, Background, Depth, Viewport Rect (split-screen, minimap)
- [ ] Render Texture (minimap, camera an ninh, portal)
- [ ] Follow bằng code: `LateUpdate` + `SmoothDamp`
- [ ] Giữ z cố định (ví dụ −10)
- [ ] Hỗ trợ nhiều tỉ lệ màn hình: letterbox, fit-by-width/height, `orthographicSize = targetWidth / (2 * aspect)`
- [ ] **Pixel Perfect Camera** (URP 2D) — Assets PPU, Reference Resolution, Upscale RT, Crop Frame

### 8.2 Hiệu ứng camera ⭐⭐
- [ ] **Dead zone** (vùng chết) / soft zone
- [ ] **Look-ahead** (nhìn trước theo hướng chạy)
- [ ] **Camera bounds / confiner** (giới hạn bản đồ): `Mathf.Clamp(pos, min, max)`; `CinemachineConfiner2D`
- [ ] **Screen shake**: Perlin noise offset × trauma², decay theo thời gian (trauma-based); `CinemachineImpulseSource`
- [ ] **Zoom** (cận cảnh khi boss, zoom khi pinch)
- [ ] **Camera lock room** (kiểu Zelda/Metroidvania: snap sang phòng kế)
- [ ] **Multi-target framing** (co giãn zoom để chứa nhiều người chơi)
- [ ] **Parallax scrolling**: `layer.position.x = camPos.x * (1 - factor)` + lặp (infinite scrolling) bằng cách dịch chuyển khi vượt chiều rộng
- [ ] **Transition**: fade, wipe, iris
- [ ] **Camera shake theo đơn vị pixel** để tránh sub-pixel jitter (pixel art)
- [ ] **Cinemachine**: Virtual Camera, Follow, Look At, Body (Framing Transposer), Dead Zone, Damping, Lookahead, Impulse, Confiner 2D, State-Driven Camera, Mixing/Blending, Priority, Target Group, Cinemachine Brain

```csharp
// Follow mượt + giới hạn bản đồ
void LateUpdate() {
    Vector3 desired = target.position + offset;
    Vector3 smooth = Vector3.SmoothDamp(transform.position, desired, ref vel, smoothTime);
    smooth.x = Mathf.Clamp(smooth.x, minX, maxX);
    smooth.y = Mathf.Clamp(smooth.y, minY, maxY);
    transform.position = smooth;
}

// Trauma-based shake
trauma = Mathf.Max(0, trauma - decay * Time.deltaTime);
float shake = trauma * trauma;
float ox = maxOffset * shake * (Mathf.PerlinNoise(seed, Time.time * freq) * 2 - 1);
float oy = maxOffset * shake * (Mathf.PerlinNoise(seed + 1, Time.time * freq) * 2 - 1);
```

---

## 9. Rendering 2D, Shader, Ánh sáng, VFX

### 9.1 Sprite & Renderer ⭐
- [ ] **SpriteRenderer**: sprite, color, flipX/Y, material, Sorting Layer, Order in Layer, Draw Mode (Simple / Sliced / Tiled), Mask Interaction, Sprite Sort Point
- [ ] **Sorting**: Sorting Layer > Order in Layer > khoảng cách tới camera; Transparency Sort Mode / Axis; **Sorting Group** (gộp nhiều sprite thành 1 nhóm khi sắp xếp)
- [ ] **Sprite Mask** (cắt hiển thị, scrolling reveal, kính, cửa sổ)
- [ ] **Sprite Atlas** (đóng gói, giảm draw call), Sprite Packer
- [ ] **9-slice** (UI panel, platform kéo giãn)
- [ ] **Pixels Per Unit**, Filter Mode Point, Compression None, Mesh Type Full Rect/Tight
- [ ] **SpriteShape** (địa hình đường cong), **Sprite Atlas V2**
- [ ] **TrailRenderer**, **LineRenderer** (dây, laser, đường đạn, đường dự đoán nhảy)
- [ ] **Tilemap Renderer** (Chunk / Individual mode)
- [ ] **Canvas** World Space (thanh máu trên đầu enemy, damage numbers)
- [ ] **Texture import**: sRGB, alpha is transparency, wrap mode (Repeat/Clamp), mipmaps (tắt trong 2D thường)

### 9.2 Render Pipeline ⭐⭐
- [ ] **Built-in** vs **URP (Universal Render Pipeline) 2D Renderer** (khuyến nghị cho game 2D hiện đại)
- [ ] 2D Renderer Data: Light Blend Styles, Camera Sorting Layer Texture
- [ ] **Material**: Sprite-Default, Sprite-Lit-Default, Sprite-Unlit-Default, custom shader
- [ ] **Draw call / batching**: SRP Batcher, Dynamic Batching, Sprite Atlas, GPU Instancing
- [ ] Overdraw (nhiều sprite trong suốt chồng nhau)

### 9.3 Ánh sáng 2D (URP) ⭐⭐
- [ ] **Light 2D**: Global, Freeform, Sprite, Spot, Point; Intensity, Color, Falloff, Volume Opacity, Blend Style, Target Sorting Layers, Normal Maps
- [ ] **Shadow Caster 2D**, **Composite Shadow Caster**
- [ ] **Normal Map** cho sprite (đèn tạo chiều sâu), **Mask Map**
- [ ] Light cookie, light layers
- [ ] Day-night cycle: nội suy màu `Global Light 2D` theo `Gradient` + thời gian
- [ ] Flicker đèn, torch (Perlin noise cường độ)
- [ ] Fake light bằng sprite additive blend

### 9.4 Shader & Shader Graph ⭐⭐⭐
- [ ] **Shader Graph** (2D Sprite Lit/Unlit): node Sample Texture 2D, UV, Time, Sine, Lerp, Step, Smoothstep, Gradient Noise, Voronoi, Property (exposed)
- [ ] Hiệu ứng tiêu biểu:
  - [ ] **Hit flash / white flash** (lerp màu về trắng)
  - [ ] **Outline** (lấy mẫu 4–8 hướng lân cận alpha)
  - [ ] **Dissolve** (noise + threshold + viền phát sáng)
  - [ ] **Palette swap** (lookup texture)
  - [ ] **Grayscale / Sepia / Invert / Hue shift**
  - [ ] **Wave / Water distortion** (offset UV bằng sin)
  - [ ] **Scrolling texture** (nước, lava, mây, UV offset theo thời gian)
  - [ ] **Glow / Bloom** (kết hợp Post Processing)
  - [ ] **Pixelate** (làm tròn UV)
  - [ ] **Shockwave / Ripple** (screen distortion)
  - [ ] **Fog / Vignette / Chromatic aberration / CRT scanline**
  - [ ] **Sprite blur**, **Heat haze**
  - [ ] **Silhouette / Occluded character** (nhân vật sau tường)
- [ ] HLSL / ShaderLab cơ bản: `Properties`, `SubShader`, `Pass`, vertex/fragment, `_MainTex`, `_Color`, `Blend`, `ZWrite`, `Cull`
- [ ] **MaterialPropertyBlock** (đổi thuộc tính không tạo material mới → không phá batching)
- [ ] `renderer.material` (tạo instance) vs `sharedMaterial`
- [ ] **Graphics.Blit / CommandBuffer / Renderer Feature** (post-process tùy biến)

### 9.5 Post Processing (URP Volume) ⭐⭐
- [ ] Bloom, Vignette, Color Adjustments, Color Curves, Chromatic Aberration, Film Grain, Lens Distortion, Depth of Field, Motion Blur (ít 2D), Tonemapping, White Balance, Lift Gamma Gain, Split Toning
- [ ] Volume Profile, Global vs Local, Weight blend, đổi runtime (`volume.profile.TryGet<Bloom>(out var b)`)
- [ ] Hiệu ứng chuyển cảnh / low-health vignette đỏ / hit chromatic

### 9.6 Particle System & VFX ⭐⭐
- [ ] **Particle System (Shuriken)** modules: Main (duration, looping, start lifetime/speed/size/rotation/color, gravity modifier, simulation space, max particles), Emission (rate, bursts), Shape, Velocity over Lifetime, Limit Velocity, Inherit Velocity, Force over Lifetime, Color over Lifetime, Color by Speed, Size over Lifetime, Rotation over Lifetime, Noise, Collision, Triggers, Sub Emitters, Texture Sheet Animation, Lights, Trails, Renderer (sorting, material, sort mode)
- [ ] `ps.Play/Stop/Clear/Emit(count)`, `ps.main`, `ps.emission`, `ps.isPlaying`, `Stop Action = Destroy/Disable`
- [ ] VFX phổ biến: bụi khi chạy/đáp, hit spark, máu, lửa, khói, nổ, lấp lánh coin, mưa/tuyết/lá rơi, ánh sáng xuyên lá, muzzle flash, trail đạn, aura, heal, level up, teleport portal
- [ ] **VFX Graph** (chủ yếu 3D/GPU, vẫn dùng được cho 2D)
- [ ] Pool particle prefab
- [ ] **Sprite sheet VFX** (animation frame-by-frame), **Decals** (vệt máu, vết đạn: sprite spawn + fade)
- [ ] **Trail/ghost effect**: sinh clone sprite mờ dần mỗi X giây

---

## 10. Tilemap & Thiết kế màn chơi

### 10.1 Tilemap Unity ⭐
- [ ] **Grid** component (Cell Size, Cell Layout: Rectangle / Hexagon / Isometric / Isometric Z as Y), **Tilemap**, **TilemapRenderer**, **TilemapCollider2D**, **CompositeCollider2D**
- [ ] **Tile Palette**, brush: Default, Line, Rectangle, Fill (Box Fill), Pick, Erase, Group Brush, Random Brush, Prefab Brush
- [ ] Tile types: `Tile`, **Rule Tile** (auto-tiling), **Animated Tile**, **Rule Override Tile**, **Isometric Rule Tile**, custom `TileBase` / `Tile` subclass
- [ ] API: `tilemap.SetTile(Vector3Int, TileBase)`, `GetTile`, `SetTiles`, `SetTilesBlock`, `HasTile`, `RefreshTile`, `RefreshAllTiles`, `ClearAllTiles`, `BoxFill`, `FloodFill`, `CompressBounds`, `cellBounds`, `origin`, `size`
- [ ] Chuyển đổi toạ độ: `tilemap.WorldToCell(worldPos)`, `CellToWorld`, `GetCellCenterWorld`, `grid.WorldToCell`
- [ ] Nhiều tilemap layer: Ground, Wall, Decor, Foreground, Water, Collision, Fog
- [ ] **Tile data**: `TileData`, `GetTileData`, `tilemap.GetInstantiatedObject`, flags (`TileFlags.LockTransform`), colliderType (None/Sprite/Grid)
- [ ] **Tile properties lưu ngoài** (ScriptableObject/Dictionary<TileBase, TileData>): tốc độ, sát thương, có đi qua được không (như đầm lầy, băng, lava)
- [ ] **Auto-tiling bitmask** (4-bit, 8-bit/47 blob, Wang tiles, marching squares): tính chỉ số theo ô lân cận → chọn tile
- [ ] **Chunk-based world** (load/unload chunk theo vị trí người chơi) cho map lớn/vô hạn
- [ ] **Tiled (.tmx)**, **LDtk**, **SuperTiled2Unity**, **LDtkToUnity** (công cụ vẽ map ngoài)
- [ ] **Fog of war**: mảng visited/visible, tilemap overlay, FOV

### 10.2 Thiết kế màn chơi ⭐⭐
- [ ] Level flow, pacing, difficulty curve (đường cong độ khó), teaching → testing → twist
- [ ] Checkpoint, spawn point, kill zone, bounds, trigger zone, secret area
- [ ] Hazards: spike, saw, lava, falling platform, laser, crusher
- [ ] Interactable: door/key, switch/lever, pressure plate, teleporter, chest, NPC, shop, sign
- [ ] Moving platform, conveyor, bounce pad, ice, water, wind zone
- [ ] Room-based (Metroidvania): room transitions, map screen, ability-gating
- [ ] Multi-scene vs single-scene levels; additive scene loading
- [ ] Level data trong ScriptableObject / JSON; level select, star rating, unlock
- [ ] Grid snapping, `OnDrawGizmos` để hiển thị vùng
- [ ] Level editor trong game (người chơi tự tạo map): lưu tile array → JSON
- [ ] Playtest, heatmap chết, analytics

---

## 11. Cấu trúc dữ liệu

### 11.1 Cấu trúc cơ bản ⭐
| Cấu trúc | Dùng trong game để |
|---|---|
| `T[]` / `List<T>` | danh sách enemy, bullet, item, inventory slot |
| `Dictionary<K,V>` | tra cứu item theo ID, cache component, map tile → data |
| `HashSet<T>` | tập đã thăm (visited), tập va chạm đã xử lý, kiểm tra trùng |
| `Queue<T>` | hàng đợi lệnh, BFS, event queue, input buffer, spawn queue |
| `Stack<T>` | undo, menu stack, DFS, state stack (pause → menu), backtracking |
| `LinkedList<T>` | thêm/xoá giữa danh sách O(1), LRU cache |
| `Heap / PriorityQueue` | A*, Dijkstra, scheduler sự kiện theo thời gian |
| `SortedList / SortedSet` | bảng xếp hạng, danh sách có thứ tự |
| `Tuple / ValueTuple / struct` | gói dữ liệu nhỏ không GC |
| `BitArray / bit flags (enum [Flags])` | trạng thái, layer, quyền, mask tile |
| `2D array T[,]` / jagged `T[][]` / flat 1D `T[y*w+x]` | grid map, board puzzle (flat 1D nhanh nhất) |
| `Ring buffer (circular)` | input history, replay, log, trail |
| `NativeArray<T>`, `NativeList<T>`, `NativeHashMap` | Job System / Burst |
| `Span<T>`, `ArraySegment<T>` | cắt mảng không cấp phát |

### 11.2 Cấu trúc nâng cao ⭐⭐⭐
- [ ] **Binary Heap** (min-heap) — tự cài cho A*
- [ ] **Quadtree** — broad-phase va chạm, truy vấn gần nhất, culling, nén ảnh
- [ ] **Spatial Hash Grid** — tìm hàng xóm O(1), boids, bullet hell
- [ ] **KD-Tree** — nearest neighbor
- [ ] **BVH / AABB Tree**
- [ ] **Trie** — combo input, tìm kiếm chuỗi/gợi ý, chat filter
- [ ] **Graph** (adjacency list/matrix) — waypoint, skill tree, dialogue tree, quest dependency
- [ ] **Tree** (cây quyết định, behavior tree, skill tree)
- [ ] **Disjoint Set (Union-Find)** — Kruskal, nhóm vùng, kết nối mê cung, đảo
- [ ] **Object Pool** (xem mục 14)
- [ ] **Circular linked list**, **Skip list** (hiếm)
- [ ] **Bloom filter** (hiếm)
- [ ] **LRU Cache** (cache asset)

### 11.3 Thuật toán duyệt / sắp xếp / tìm kiếm ⭐
- [ ] Độ phức tạp **Big-O** (O(1), O(log n), O(n), O(n log n), O(n²)) — để biết khi nào code chậm
- [ ] **Linear search**, **Binary search** (trên danh sách có thứ tự)
- [ ] **Sort**: Bubble, Insertion, Selection (học khái niệm), **Quick, Merge, Heap** (thực tế), `List.Sort(Comparison<T>)`, `Array.Sort`, `OrderBy` (LINQ)
- [ ] **Stable sort** (khi sắp xếp sorting order, UI)
- [ ] **BFS** (breadth-first), **DFS** (depth-first), **Iterative deepening**
- [ ] **Flood fill** (4-hướng/8-hướng; scanline flood fill) — tô màu, đếm vùng, kiểm tra khu vực kín, bomb Minesweeper, tìm đảo
- [ ] **Connected component labeling**
- [ ] **Topological sort** (phụ thuộc quest/skill, thứ tự cập nhật)
- [ ] **Dynamic Programming** cơ bản (knapsack cho loot/balance, đếm đường đi, edit distance)
- [ ] **Backtracking** (Sudoku, N-Queens, puzzle solver)
- [ ] **Minimax + Alpha-Beta pruning**, **MCTS** (cờ vua, caro, board game AI)
- [ ] **Greedy**, **Divide & Conquer**
- [ ] **Bresenham line** (vẽ đường trên lưới, line-of-sight, laser tile)
- [ ] **Midpoint circle** (vẽ vòng tròn tile)
- [ ] **DDA / Amanatides-Woo** (ray traversal trên grid)
- [ ] **Hash functions**, **Checksum / CRC / MD5 / SHA** (save integrity)
- [ ] **Run-Length Encoding**, Huffman, LZ (nén save/map)
- [ ] **String algorithms**: Levenshtein, KMP (hiếm)

```csharp
// Binary min-heap tối giản cho A*
public class MinHeap<T> where T : System.IComparable<T> {
    readonly System.Collections.Generic.List<T> a = new();
    public int Count => a.Count;
    public void Push(T x){ a.Add(x); int i=a.Count-1;
        while(i>0){ int p=(i-1)/2; if(a[i].CompareTo(a[p])>=0)break; (a[i],a[p])=(a[p],a[i]); i=p; } }
    public T Pop(){ T top=a[0]; a[0]=a[^1]; a.RemoveAt(a.Count-1); int i=0;
        while(true){ int l=2*i+1,r=l+1,m=i;
            if(l<a.Count&&a[l].CompareTo(a[m])<0)m=l;
            if(r<a.Count&&a[r].CompareTo(a[m])<0)m=r;
            if(m==i)break; (a[i],a[m])=(a[m],a[i]); i=m; } return top; }
}

// Flood fill (BFS) trên grid
void FloodFill(bool[,] passable, Vector2Int start, System.Action<Vector2Int> visit) {
    var q = new Queue<Vector2Int>(); var seen = new HashSet<Vector2Int>();
    q.Enqueue(start); seen.Add(start);
    Vector2Int[] dirs = { Vector2Int.up, Vector2Int.down, Vector2Int.left, Vector2Int.right };
    while (q.Count > 0) {
        var c = q.Dequeue(); visit(c);
        foreach (var d in dirs) {
            var n = c + d;
            if (n.x < 0 || n.y < 0 || n.x >= passable.GetLength(0) || n.y >= passable.GetLength(1)) continue;
            if (!passable[n.x, n.y] || !seen.Add(n)) continue;
            q.Enqueue(n);
        }
    }
}

// Bresenham line
IEnumerable<Vector2Int> Line(Vector2Int a, Vector2Int b) {
    int dx = Mathf.Abs(b.x - a.x), dy = -Mathf.Abs(b.y - a.y);
    int sx = a.x < b.x ? 1 : -1, sy = a.y < b.y ? 1 : -1, err = dx + dy;
    while (true) {
        yield return a;
        if (a == b) yield break;
        int e2 = 2 * err;
        if (e2 >= dy) { err += dy; a.x += sx; }
        if (e2 <= dx) { err += dx; a.y += sy; }
    }
}
```

---

## 12. AI & Tìm đường

### 12.1 Mô hình ra quyết định ⭐
- [ ] **FSM – Finite State Machine** (Idle / Patrol / Chase / Attack / Flee / Stunned / Dead): enum + switch, hoặc State pattern (class mỗi state có `Enter/Tick/Exit`)
- [ ] **Hierarchical FSM / Pushdown Automaton** (stack of states)
- [ ] **Behavior Tree** (Selector, Sequence, Parallel, Decorator: Inverter/Repeater/Cooldown/Succeeder, Condition, Action, Blackboard)
- [ ] **Utility AI** (chấm điểm hành động theo response curves rồi chọn điểm cao nhất — kiểu The Sims)
- [ ] **GOAP** (Goal-Oriented Action Planning — lập kế hoạch bằng A* trên không gian trạng thái)
- [ ] **HTN planner** (Hierarchical Task Network)
- [ ] **Decision tree**, **Rule-based / Scripted AI**
- [ ] **Fuzzy logic**
- [ ] **Monte Carlo Tree Search**, **Minimax/Alpha-beta** (game đối kháng theo lượt)
- [ ] **Influence map / Threat map** (RTS, tactics)
- [ ] **Machine learning**: **Unity ML-Agents** (PPO, SAC, imitation learning, curriculum), **Neural net tự viết**, **Genetic algorithm / Neuroevolution (NEAT)**, **Q-learning**
- [ ] **Director AI** (kiểu Left 4 Dead: điều chỉnh độ khó theo cảm xúc/performance người chơi), **Dynamic Difficulty Adjustment**
- [ ] Squad AI, formation, command hierarchy, role assignment, token system (giới hạn số enemy tấn công cùng lúc)

### 12.2 Cảm nhận (Perception) ⭐
- [ ] **Vision cone / FOV**: khoảng cách + góc (`Vector2.Angle(forward, toTarget) < fov/2`) + Raycast kiểm tra vật cản
- [ ] **Hearing**: bán kính tiếng ồn, giảm theo khoảng cách
- [ ] **Memory**: nhớ vị trí cuối cùng thấy người chơi, timer quên
- [ ] **Alert level / suspicion meter** (stealth)
- [ ] **Line of sight** (Raycast, Bresenham trên grid)
- [ ] **FOV shadowcasting / Recursive shadowcasting / Permissive FOV** (roguelike)
- [ ] **Visible mesh FOV** (vẽ vùng nhìn thấy bằng raycast xoay vòng + mesh)

### 12.3 Steering Behaviors (Craig Reynolds) ⭐⭐
- [ ] **Seek**, **Flee**, **Arrive** (giảm tốc khi gần), **Pursuit** (đón đầu), **Evade**
- [ ] **Wander** (đi lang thang: điểm trên vòng tròn trước mặt)
- [ ] **Obstacle avoidance**, **Wall following**, **Path following**
- [ ] **Separation / Alignment / Cohesion → Flocking (Boids)** (đàn cá, chim, zombie horde)
- [ ] **Leader following**, **Queue**, **Containment**, **Offset pursuit**
- [ ] **Collision avoidance**: **RVO / ORCA** (Reciprocal Velocity Obstacles), velocity obstacles
- [ ] Kết hợp nhiều lực: weighted sum, priority arbitration, context steering

```csharp
// Seek / Arrive
Vector2 Arrive(Vector2 pos, Vector2 target, float maxSpeed, float slowRadius) {
    Vector2 to = target - pos; float d = to.magnitude;
    if (d < 0.01f) return Vector2.zero;
    float speed = d < slowRadius ? maxSpeed * (d / slowRadius) : maxSpeed;
    return to / d * speed;      // desired velocity
}
// steering = desiredVelocity - currentVelocity (clamp theo maxForce)

// Boids: tổng 3 lực
Vector2 sep, ali, coh;  // tính từ hàng xóm trong bán kính
Vector2 acc = sep * wSep + ali * wAli + coh * wCoh;
```

### 12.4 Tìm đường (Pathfinding) ⭐
- [ ] **Biểu diễn không gian**: Grid (4/8 hướng), Waypoint graph, **Navigation mesh**, Visibility graph, Hex grid, Quadtree/Octree, Tilemap
- [ ] **BFS** (đường ngắn nhất khi mọi cạnh bằng nhau)
- [ ] **Dijkstra** (cost khác nhau; cũng dùng để tạo **Dijkstra map / distance field**)
- [ ] **A\*** (f = g + h) — heuristic: **Manhattan** (4-hướng), **Chebyshev** (8-hướng), **Octile** (8-hướng chéo √2), **Euclidean**
- [ ] Tie-breaking, closed set, open set (heap), reconstruct path (`cameFrom`)
- [ ] **Chống cắt góc** (không đi chéo qua góc tường)
- [ ] **Weighted A\*** (nhanh, gần tối ưu), **Bidirectional A\***
- [ ] **IDA\***, **Fringe search**
- [ ] **Jump Point Search (JPS)** — grid đều, cực nhanh
- [ ] **Theta\*** / **Lazy Theta\*** (any-angle), **String pulling / Funnel algorithm** (làm mượt đường trên navmesh)
- [ ] **Path smoothing**: bỏ điểm thừa bằng line-of-sight, spline
- [ ] **Hierarchical Pathfinding (HPA\*)** cho map lớn
- [ ] **D\* / D\* Lite / LPA\*** (đường động, thay đổi vật cản)
- [ ] **Flow Field / Vector Field** (RTS: hàng trăm đơn vị cùng đích)
- [ ] **Potential Field / Artificial Potential Field**
- [ ] **Dynamic obstacle**, đường bị chặn → repath theo thời gian / sự kiện (không repath mỗi frame)
- [ ] Path caching, async pathfinding (Job System/Coroutine chia nhỏ)
- [ ] **NavMesh 2D**: Unity không có NavMesh 2D chính thức → dùng **NavMeshPlus** (cộng đồng), **A\* Pathfinding Project** (Aron Granberg), hoặc tự viết trên Tilemap
- [ ] Platformer pathfinding (AI nhảy giữa platform): node-graph với cạnh "walk / jump / drop", mô phỏng quỹ đạo nhảy
- [ ] **TSP / Vehicle routing** (hiếm)

```csharp
// A* trên grid 8 hướng (khung)
class Node { public Vector2Int p; public float g, h; public Node parent; public float f => g + h; }

List<Vector2Int> AStar(Vector2Int start, Vector2Int goal, System.Func<Vector2Int,bool> walkable) {
    var open = new List<Node>(); var closed = new HashSet<Vector2Int>();
    open.Add(new Node { p = start, g = 0, h = Octile(start, goal) });
    while (open.Count > 0) {
        Node cur = open[0]; foreach (var n in open) if (n.f < cur.f) cur = n;   // dùng heap thì nhanh hơn
        open.Remove(cur);
        if (cur.p == goal) return Rebuild(cur);
        closed.Add(cur.p);
        for (int dx = -1; dx <= 1; dx++) for (int dy = -1; dy <= 1; dy++) {
            if (dx == 0 && dy == 0) continue;
            var np = cur.p + new Vector2Int(dx, dy);
            if (closed.Contains(np) || !walkable(np)) continue;
            if (dx != 0 && dy != 0 && (!walkable(cur.p + new Vector2Int(dx,0)) || !walkable(cur.p + new Vector2Int(0,dy)))) continue; // chống cắt góc
            float g = cur.g + (dx != 0 && dy != 0 ? 1.4142f : 1f);
            var ex = open.Find(n => n.p == np);
            if (ex == null) open.Add(new Node { p = np, g = g, h = Octile(np, goal), parent = cur });
            else if (g < ex.g) { ex.g = g; ex.parent = cur; }
        }
    }
    return null;
}
float Octile(Vector2Int a, Vector2Int b) {
    int dx = Mathf.Abs(a.x - b.x), dy = Mathf.Abs(a.y - b.y);
    return (dx + dy) + (1.4142f - 2) * Mathf.Min(dx, dy);
}
```

### 12.5 AI chiến đấu & hành vi enemy điển hình ⭐
- [ ] Patrol (waypoint / ping-pong / loop / random), turn at ledge / wall (raycast phía trước & dưới)
- [ ] Chase → Attack range → Cooldown → Retreat
- [ ] Ranged enemy giữ khoảng cách (kiting), bắn dự đoán (lead target)
- [ ] Charger (lao thẳng), jumper, flyer (sin wave + dive-bomb), turret (xoay theo mục tiêu + giới hạn góc), summoner, shielded, exploder
- [ ] **Boss**: phase theo % máu, pattern bắn đạn, telegraph (cảnh báo), attack queue, enrage
- [ ] **Bullet pattern**: spiral, ring, fan, aimed, wave, sinusoidal, random burst, homing, bouncing, delay-then-fire
- [ ] **Aggro / threat table**, **Leash** (quay về nếu đi quá xa)
- [ ] **Stagger / poise**, **hit reaction**
- [ ] **Boss rush / wave director**
- [ ] **Companion / pet AI** (follow, assist, fetch)
- [ ] **Crowd**: separation, queue, spawn pacing
- [ ] **NPC schedule** (daily routine bằng thời gian game)

---

## 13. Procedural Generation

### 13.1 Sinh bản đồ / dungeon ⭐⭐
- [ ] **Random Walk / Drunkard's Walk** (hang động, đảo)
- [ ] **Cellular Automata** (hang động: khởi tạo ngẫu nhiên ~45% tường → lặp luật 4-5 → làm mịn; sau đó flood fill để nối các hang)
- [ ] **BSP Tree (Binary Space Partition)** dungeon: chia đệ quy → đặt phòng trong lá → nối hành lang
- [ ] **Room placement + corridor** (đặt phòng ngẫu nhiên không chồng → Delaunay/MST → hành lang)
- [ ] **Minimum Spanning Tree** (Prim, Kruskal) nối các phòng; thêm vài cạnh dư tạo vòng (loop)
- [ ] **Voronoi diagram / Lloyd relaxation** (vùng, biome, lãnh thổ)
- [ ] **Perlin / Simplex noise** thành heightmap → ngưỡng → biome (nước, cát, cỏ, rừng, núi, tuyết); kết hợp 2 noise (độ cao + độ ẩm) → bảng Whittaker
- [ ] **Wave Function Collapse (WFC)** — simple tiled model & overlapping model (entropy, propagation, backtrack)
- [ ] **Maze generation**: Recursive Backtracker (DFS), Prim, Kruskal, Aldous-Broder, Wilson, Eller, Recursive Division, Growing Tree, Hunt-and-Kill
- [ ] **L-system** (cây, hoa, sông)
- [ ] **Poisson Disk Sampling (Bridson)** — rải đối tượng đều nhưng tự nhiên (cây, đá, spawn)
- [ ] **Metroidvania / Spelunky-style**: lưới 4×4 phòng, đường đi chính (solution path) + template phòng
- [ ] **Graph grammar / Mission-space** (Dormans) — nhiệm vụ → không gian
- [ ] **Diffusion-limited aggregation**, **Marching Squares** (bề mặt hang mượt), **Marching Cubes** (3D)
- [ ] **Rivers / Roads**: A* với cost địa hình, Bezier/Catmull-Rom làm mượt
- [ ] **Infinite world**: chunk, seed + toạ độ → hash → deterministic
- [ ] **Terrain 2D destructible** (Worms): bitmap/texture modify, marching squares, Polygon Clipper (Clipper lib)

### 13.2 Sinh nội dung khác ⭐⭐
- [ ] **Loot tables** (weighted, rarity tiers, pity, độc lập vs phụ thuộc)
- [ ] **Item affixes / procedural stats** (Diablo-like: prefix/suffix, roll range, item level scaling)
- [ ] **Enemy wave generator** (ngân sách điểm: "budget" cho mỗi wave, chọn enemy tới khi hết điểm)
- [ ] **Quest generator**, **Name generator** (Markov chain, syllable grammar), **Dialogue grammar**
- [ ] **Sprite / Character generator** (ghép part, palette random)
- [ ] **Music procedural** (nhạc thích ứng: layered stems, horizontal re-sequencing)
- [ ] **Seeded RNG** tách luồng (một RNG cho map, một cho loot…) để deterministic
- [ ] **Validation**: đảm bảo map có thể hoàn thành (flood fill / path check)
- [ ] **Hash noise** (hash toạ độ + seed) để deterministic không cần lưu

```csharp
// Cellular automata hang động (rút gọn)
bool[,] Generate(int w, int h, float fill, int iter, int seed) {
    var rnd = new System.Random(seed); var m = new bool[w, h];      // true = tường
    for (int x = 0; x < w; x++) for (int y = 0; y < h; y++)
        m[x, y] = x == 0 || y == 0 || x == w-1 || y == h-1 || rnd.NextDouble() < fill;
    for (int i = 0; i < iter; i++) {
        var n = new bool[w, h];
        for (int x = 0; x < w; x++) for (int y = 0; y < h; y++) {
            int c = 0;
            for (int dx = -1; dx <= 1; dx++) for (int dy = -1; dy <= 1; dy++) {
                if (dx == 0 && dy == 0) continue;
                int nx = x + dx, ny = y + dy;
                if (nx < 0 || ny < 0 || nx >= w || ny >= h || m[nx, ny]) c++;
            }
            n[x, y] = c > 4 || (c == 4 && m[x, y]);
        }
        m = n;
    }
    return m;
}

// Perlin fBm
float Fbm(float x, float y, int oct, float lac, float gain) {
    float amp = 1, freq = 1, sum = 0, norm = 0;
    for (int i = 0; i < oct; i++) {
        sum += amp * Mathf.PerlinNoise(x * freq, y * freq); norm += amp;
        amp *= gain; freq *= lac;
    }
    return sum / norm;
}
```

---

## 14. Design Patterns & Kiến trúc game

### 14.1 Game Programming Patterns ⭐
- [ ] **Singleton** (GameManager, AudioManager — dùng có kiểm soát; cẩn thận thứ tự khởi tạo, `DontDestroyOnLoad`, thoát game)
- [ ] **Object Pool** (đạn, VFX, enemy, damage text) — `UnityEngine.Pool.ObjectPool<T>`, `ListPool`, `HashSetPool`
- [ ] **Observer / Event** (C# event, UnityEvent, SO event channel, EventBus tĩnh/generic, `MessagePipe`)
- [ ] **State** (FSM cho Player, Enemy, GameState, UI)
- [ ] **Command** (input → lệnh; undo/redo; replay; AI ra lệnh)
- [ ] **Factory / Abstract Factory / Builder** (tạo enemy, item, UI)
- [ ] **Strategy** (hành vi hoán đổi: kiểu di chuyển, kiểu tấn công, kiểu tính sát thương)
- [ ] **Decorator** (buff/debuff bọc lên stat; weapon modifier)
- [ ] **Flyweight** (chia sẻ dữ liệu: SO stats dùng chung cho hàng nghìn enemy)
- [ ] **Component pattern** (Unity gốc)
- [ ] **Service Locator**, **Dependency Injection** (Zenject/Extenject, VContainer, Reflex, Manual DI)
- [ ] **Mediator**, **Facade**, **Adapter**, **Proxy**
- [ ] **Template Method** (lớp cơ sở Enemy, ghi đè `OnAttack`)
- [ ] **Chain of Responsibility** (xử lý sát thương qua nhiều bước: shield → armor → hp)
- [ ] **Visitor**, **Iterator**, **Memento** (snapshot lưu/hoàn tác), **Prototype** (clone prefab/SO), **Bridge**
- [ ] **Double Buffer**, **Game Loop** (fixed timestep, variable timestep, semi-fixed, interpolation), **Update Method**, **Dirty Flag**, **Spatial Partition**, **Data Locality**, **Event Queue**, **Bytecode / Scripting**, **Type Object**, **Subclass Sandbox**
- [ ] **Lazy initialization**, **Null Object**
- [ ] **Repository** (truy cập dữ liệu), **Unit of Work** (hiếm)

### 14.2 Kiến trúc tổng thể ⭐⭐
- [ ] **Game Loop & Game State Machine**: Boot → MainMenu → Loading → Gameplay → Pause → GameOver → Results
- [ ] **Manager pattern** (GameManager, UIManager, AudioManager, SaveManager, InputManager, SceneLoader, PoolManager, EventManager)
- [ ] **Bootstrapper scene** (khởi tạo mọi service rồi load scene thực)
- [ ] **ScriptableObject Architecture** (Ryan Hipple): SO variables, SO events, runtime sets, SO enum-ish
- [ ] **MVC / MVP / MVVM** cho UI (Presenter/ViewModel + binding)
- [ ] **Model–View separation**: logic thuần C# (không MonoBehaviour) → dễ test, dễ network
- [ ] **ECS (Entity Component System)**: Unity **DOTS** (Entities, Jobs, Burst, Collections, Physics 2D chưa chính thức), tự viết ECS nhỏ; **Archetypes, Systems, Query, Chunk**
- [ ] **Data-Oriented Design**, **Structure of Arrays vs Array of Structures**
- [ ] **Modular / Plug-in architecture**, **Assembly Definitions**, **Packages (UPM)**
- [ ] **Event-driven architecture**, **Reactive programming** (UniRx / R3 / `ReactiveProperty`)
- [ ] **Entity–Stat–Modifier system**, **Gameplay Ability System (GAS-like)**: Ability, Effect, Attribute, Tag, Cue
- [ ] **Data-driven design**: toàn bộ stat/skill/enemy/level trong SO / JSON / CSV / Google Sheet
- [ ] **Hot-reload config**, **Feature flag**, **Remote Config**
- [ ] **Deterministic simulation** (fixed-point math, seeded RNG) cho replay / lockstep netcode
- [ ] **Clean Code, SOLID** (SRP, OCP, LSP, ISP, DIP), **DRY, KISS, YAGNI**, **Law of Demeter**
- [ ] **Version control**: Git, `.gitignore` Unity, Git LFS, **UnityYAMLMerge / Smart Merge**, branching, `.meta` files, Plastic SCM
- [ ] **Code conventions**, **Documentation**, **Prototype → Vertical Slice → Production** workflow

```csharp
// Event channel bằng ScriptableObject
[CreateAssetMenu(menuName = "Events/Void Event")]
public class VoidEventSO : ScriptableObject {
    public event System.Action OnRaised;
    public void Raise() => OnRaised?.Invoke();
}

// Object pool dùng UnityEngine.Pool
ObjectPool<Bullet> pool = new(
    createFunc:      () => Instantiate(prefab),
    actionOnGet:     b => b.gameObject.SetActive(true),
    actionOnRelease: b => b.gameObject.SetActive(false),
    actionOnDestroy: b => Destroy(b.gameObject),
    defaultCapacity: 20, maxSize: 200);

// FSM kiểu State pattern
public interface IState { void Enter(); void Tick(); void Exit(); }
public class StateMachine {
    IState cur;
    public void Change(IState next) { cur?.Exit(); cur = next; cur?.Enter(); }
    public void Tick() => cur?.Tick();
}

// Singleton an toàn
public class GameManager : MonoBehaviour {
    public static GameManager I { get; private set; }
    void Awake() { if (I != null && I != this) { Destroy(gameObject); return; } I = this; DontDestroyOnLoad(gameObject); }
}
```

---

## 15. Hệ thống gameplay

### 15.1 Máu, sát thương, chiến đấu ⭐
- [ ] **Health component** (`maxHp`, `currentHp`, `TakeDamage`, `Heal`, `OnDeath`, `OnHealthChanged` event)
- [ ] Interface `IDamageable`, `IKnockbackable`, `IHealable`
- [ ] **Hitbox / Hurtbox** (collider tấn công và collider chịu đòn tách riêng, bật/tắt theo frame animation)
- [ ] **Melee**: arc check (`OverlapCircle` + góc), `OverlapBox` phía trước, animation event mở/đóng hitbox, tránh đánh trúng 1 mục tiêu nhiều lần (`HashSet<Collider2D> alreadyHit`)
- [ ] **Ranged**: hitscan (`Raycast`) vs projectile (đạn vật lý)
- [ ] **Projectile**: thẳng, gia tốc, **homing** (xoay dần về mục tiêu: `RotateTowards`), parabol, nảy (`Reflect`), xuyên (pierce count), nổ AoE, boomerang (quay về), chia nhỏ (split), chùm (shotgun spread)
- [ ] **Knockback**: `AddForce(dir * force, Impulse)` + khoá input ngắn (hitstun)
- [ ] **Invincibility frames (i-frames)** + nhấp nháy sprite
- [ ] **Combo system**: chuỗi đòn, cửa sổ thời gian, input buffer, cancel window
- [ ] **Block / Parry / Dodge** (cửa sổ parry perfect), **Counter attack**
- [ ] **Critical hit** (xác suất + hệ số), **Armor / Defense / Resistance**
- [ ] **Công thức sát thương**: cộng–nhân, `dmg = atk * (100 / (100 + def))`, `dmg = max(1, atk − def)`, % theo máu, true damage, element multiplier (bảng khắc hệ)
- [ ] **Friendly fire**, team/faction (layer hoặc `teamId`)
- [ ] **Damage number popup** (pool + DOTween)
- [ ] **Health bar** (UI world-space, delayed bar "trắng đỏ" tụt dần)
- [ ] **Death**: animation, drop loot, respawn, ragdoll, dissolve
- [ ] **Lifesteal, thorns, shield (overheal), regen, DoT**

### 15.2 Chỉ số & Buff / Debuff ⭐⭐
- [ ] **Stat system**: base + modifiers (flat, additive %, multiplicative %) — công thức `final = (base + flat) * (1 + sumPercentAdd) * Π(mult)`
- [ ] **Status effects**: poison, burn, freeze, stun, slow, silence, root, bleed, haste, shield, invisibility (duration, stack rule: refresh / stack / replace, tick interval)
- [ ] **Cooldown manager**, **Resource** (mana/energy/stamina/rage) + regen
- [ ] **Elemental system** (reactions: nước + lửa = hơi nước)
- [ ] **Tags** (kiểu GameplayTag) để query/chặn/miễn nhiễm

### 15.3 Kỹ năng & Vũ khí ⭐⭐
- [ ] **Skill/Ability system**: dữ liệu SO (cost, cooldown, range, cast time, effects), Targeting (self, single, AoE, cone, line, ground-target), Cast bar, Interrupt, Channeling
- [ ] **Skill tree / Talent tree** (đồ thị phụ thuộc, điểm kỹ năng, respec)
- [ ] **Weapon system**: fire rate, ammo, reload, spread/recoil, charge shot, weapon swap, melee/ranged, modifier
- [ ] **Equipment & Modifier**: slot, set bonus, rarity
- [ ] **Passive & Triggered effects** (on-hit, on-kill, on-dodge)

### 15.4 Inventory, Item, Economy ⭐
- [ ] **Item data** (SO): id, tên, icon, loại, stack size, giá, mô tả, hiệu ứng
- [ ] **Inventory**: list slot, stack/merge/split, sort, filter, drag & drop, quick slot/hotbar, weight/capacity
- [ ] **Equipment slots**, **Crafting** (recipe: danh sách nguyên liệu → kết quả; tìm recipe khả dụng), **Upgrade / Enchant / Socket**
- [ ] **Shop** (mua/bán, giá thay đổi theo tồn kho/độ hiếm), **Currency** (nhiều loại), **Drop/Loot** (xem mục 13)
- [ ] **Pickup** (trigger, magnet hút về người chơi: `MoveTowards` khi trong bán kính)
- [ ] **Consumable**, **Key item**, **Quest item**
- [ ] **Item ID registry** (Dictionary<string, ItemSO>), serialize theo ID thay vì reference

### 15.5 Cấp độ & Tiến triển ⭐
- [ ] **XP / Level curve**: tuyến tính, đa thức `xp = a·level^b`, mũ `base·growth^level`, bảng tra
- [ ] **Stat scaling** theo level, **Prestige / Rebirth** (idle)
- [ ] **Achievement / Trophy**, **Daily quest / Streak / Battle pass**
- [ ] **Unlock / Progression gating**, **Meta-progression** (roguelite)
- [ ] **Difficulty modes**, **New Game+**

### 15.6 Tương tác thế giới ⭐
- [ ] **Interaction system** (`IInteractable.Interact()`, prompt "Press E", chọn mục tiêu gần nhất / theo hướng nhìn)
- [ ] **Door & Key**, **Switch & Puzzle logic** (AND/OR gate bằng event), **Pressure plate**
- [ ] **Destructible object** (hp, mảnh vỡ spawn, thay sprite), **Breakable tile** (`tilemap.SetTile(pos, null)`)
- [ ] **Pushable block** (Sokoban-like hoặc vật lý)
- [ ] **Teleporter, Portal**, **Zone trigger** (cutscene, music change, spawn enemy)
- [ ] **Checkpoint / Respawn manager**, **Save point**
- [ ] **Chest / Loot container**, **Destructible environment**
- [ ] **Day/Night cycle, Weather, Season** (State + Gradient + Time)
- [ ] **Game clock** (1 phút thực = N phút game), **Calendar**

### 15.7 Narrative ⭐⭐
- [ ] **Dialogue system**: node graph (id, speaker, text, choices, condition, event), typewriter effect (`maxVisibleCharacters` của TMP), skip, portrait, voice, localization, variables
- [ ] Công cụ: **Yarn Spinner**, **Ink (inkle)**, **Dialogue System for Unity**, **Articy:Draft**, Node-based tự viết
- [ ] **Quest system**: Quest state machine (NotStarted → Active → Completed → Failed), Objective (kill N, collect, reach, talk, escort), điều kiện, phần thưởng, quest log, quest tracker UI, quest chain, flag/blackboard
- [ ] **Cutscene** (Timeline, script, camera, dialogue)
- [ ] **Story flags / Global variables**, **Branching narrative**, **Relationship / Affection system**
- [ ] **Lore / Codex / Journal** (mở khoá khi gặp)
- [ ] **Tutorial system** (step sequence, highlight UI, gating input)

---

## 16. Thuật toán & mô hình theo thể loại game

| Thể loại | Thuật toán / kỹ thuật chính |
|---|---|
| **Platformer** | Kinematic/dynamic controller, coyote/buffer, one-way, moving platform, slope, wall jump, checkpoint, camera room |
| **Metroidvania** | Ability gating, map graph, save room, backtracking, door/key, minimap, room transition |
| **Top-down RPG / Zelda-like** | Tilemap, Y-sort, grid/free move, NPC dialogue, quest, inventory, A*, scene transition, save |
| **JRPG / Turn-based** | Turn order (speed/ATB/CTB), action queue, command pattern, damage formula, status, party, encounter rate, battle state machine |
| **Tactics / SRPG (Fire Emblem)** | Grid, BFS/Dijkstra tầm di chuyển, tầm đánh (Manhattan/Chebyshev), A*, threat range, AI chọn mục tiêu (score), terrain cost, undo |
| **Roguelike / Roguelite** | Procedural dungeon, seed, permadeath, loot, FOV shadowcasting, turn scheduling, meta-progress, synergy items |
| **Shoot'em up / Bullet hell** | Bullet pooling, pattern generator (math), spatial hash collision, scrolling, boss phase, scoring, bomb, graze |
| **Twin-stick shooter** | Aim mouse/stick, wave director, pickup, screen shake |
| **Tower Defense** | Waypoint/flow-field path, targeting strategy (first/last/strongest/closest), range check, upgrade tree, wave spawner, economy, status effect, grid placement |
| **Puzzle – Match-3** | Grid, swap, match detection (scan hàng/cột), cascade, gravity fall, refill, combo, booster, hint (tìm nước đi), shuffle khi hết nước |
| **Puzzle – Sokoban / Block** | Grid state, undo stack, win condition, level format (text), deadlock detect |
| **Puzzle – Tetris** | Tetromino rotation (SRS), collision with grid, line clear, gravity timer, lock delay, hold/next queue, 7-bag random |
| **Puzzle – 2048 / Sudoku / Minesweeper** | Array ops, merge rule, backtracking / constraint propagation, flood fill, first-click safe |
| **Card game / Deckbuilder** | Deck/Hand/Discard (List + shuffle), draw, effect resolution (stack/queue), targeting, energy, AI chọn lá, Command + undo, data-driven card SO, Slay-the-Spire map (graph) |
| **Board game / Cờ** | Minimax + alpha-beta, MCTS, bitboard, Zobrist hashing, transposition table, move generation, evaluation function |
| **Rhythm (osu!mania, Guitar Hero)** | Đồng bộ nhạc `AudioSettings.dspTime`, note spawn theo thời gian (chart file), judgement window (Perfect/Great/Good/Miss ± ms), combo/score/accuracy, hold note, latency calibration, scrolling speed, chart parser (.osu, .sm, JSON) |
| **Endless runner** | Procedural chunk spawning, difficulty ramp, object pool, lane switching, parallax |
| **Fighting** | Frame data, hitbox/hurtbox per frame, state machine, input buffer, motion inputs, combo scaling, rollback netcode |
| **Racing 2D** | Steering, lateral friction, drift, checkpoints/lap, rubber-banding AI, waypoint AI |
| **Physics sandbox / Worms** | Destructible terrain (bitmap), projectile arc, turn system, wind, explosion radius |
| **Farming / Life sim** | Calendar, crop growth state, tile state map, inventory, NPC schedule, shop, energy, save |
| **City builder / Management** | Grid placement, resource flow, simulation tick, pathfinding agents, happiness, economy graph |
| **Idle / Incremental** | Big numbers (`BigInteger`/`double` + formatter K/M/B), offline progress (`now − lastSave`), exponential cost `base·rate^n`, prestige |
| **Visual novel** | Dialogue script, background/character layers, choices, save/load state, rollback history, auto/skip |
| **Survival / Crafting** | Needs (hunger/thirst), inventory, crafting, day-night, enemy spawn, building |
| **Stealth** | Vision cone, noise, alert state, patrol, cover, takedown |
| **Gacha** | Weighted + pity, rate-up, duplicates → shards, inventory |
| **Educational / Quiz** | Question bank, shuffle, timer, scoring, adaptive difficulty |
| **Hyper-casual** | One-tap mechanic, rapid restart, ads integration, juice |

### 16.1 Chi tiết một số thuật toán thể loại ⭐⭐
- [ ] **Match-3**: tìm match = duyệt từng hàng/cột đếm chuỗi ≥3 liên tiếp cùng loại; sau khi xoá → mỗi cột "rơi" (dồn ô trống lên trên) → spawn mới → lặp tới khi không còn match
- [ ] **Tetris**: ma trận 4×4 / toạ độ ô tương đối; xoay = đổi toạ độ `(x,y)→(y,−x)`; kiểm tra va chạm trước khi di chuyển; wall kick (SRS); xoá hàng đầy; level → tốc độ rơi
- [ ] **Turn-based**: `Queue<Unit>` sắp xếp theo speed; **ATB** thanh tăng theo thời gian; vòng lặp `while(!battleOver) { unit = next(); await unit.TakeTurn(); }` bằng coroutine/async
- [ ] **Tactics range**: **Dijkstra có giới hạn cost** từ ô đơn vị → các ô đến được; tầm đánh = ô trong khoảng Manhattan; vùng đỏ nguy hiểm = hợp tầm đánh enemy
- [ ] **Tower defense targeting**: `OverlapCircle` → chọn theo chiến lược (min khoảng cách tới đích, max HP…); **dự đoán** vị trí khi bắn
- [ ] **Rhythm**: `songTime = AudioSettings.dspTime − dspStartTime − offset`; note ở `y = (noteTime − songTime) * scrollSpeed`; sai lệch `delta = |hitTime − noteTime|` so với cửa sổ (ví dụ ±22/45/90/135 ms)
- [ ] **Idle**: chi phí lần mua thứ n: `cost = baseCost * growth^n`; tổng chi phí mua k cái: công thức cấp số nhân; offline gain `= rate * min(elapsed, cap)`
- [ ] **Deckbuilder**: draw pile rỗng → xáo discard thành draw pile; effect stack để resolve có thứ tự; card = SO + danh sách `CardEffect` (Strategy)
- [ ] **Minimax**: `eval(state)`, độ sâu giới hạn, **alpha–beta** cắt nhánh, sắp xếp nước đi tốt trước, **iterative deepening**, **transposition table (Zobrist)**
- [ ] **Roguelike turn scheduler**: energy-based (mỗi đơn vị tích energy theo speed, đủ ngưỡng thì hành động)

```csharp
// Rhythm: thời gian bài hát chính xác
double dspStart;
void StartSong(){ dspStart = AudioSettings.dspTime + 0.1; audioSource.PlayScheduled(dspStart); }
double SongTime => AudioSettings.dspTime - dspStart - userOffset;

// Phán định
Judgement Judge(double noteTime) {
    double d = System.Math.Abs(SongTime - noteTime) * 1000.0;   // ms
    if (d <= 22) return Judgement.Perfect;
    if (d <= 45) return Judgement.Great;
    if (d <= 90) return Judgement.Good;
    return Judgement.Miss;
}

// Match-3: tìm chuỗi ngang
for (int y = 0; y < H; y++) {
    int run = 1;
    for (int x = 1; x <= W; x++) {
        if (x < W && grid[x,y] == grid[x-1,y] && grid[x,y] != Empty) run++;
        else { if (run >= 3) MarkMatch(x - run, y, run, true); run = 1; }
    }
}
```

---

## 17. UI / UX

### 17.1 Unity UI (uGUI) ⭐
- [ ] **Canvas**: Render Mode (Screen Space Overlay / Camera / World Space), **Canvas Scaler** (Scale With Screen Size, Reference Resolution, Match Width/Height), Pixel Perfect, Sort Order, Graphic Raycaster
- [ ] **RectTransform**: Anchors, Pivot, Anchored Position, SizeDelta, Offset; preset anchor; Stretch
- [ ] Components: `Image` (Simple/Sliced/Tiled/Filled), `RawImage`, `Text` (legacy), **TextMeshPro** (`TMP_Text`, `TMP_InputField`, `TMP_Dropdown`, rich text, sprite asset, font asset SDF, `maxVisibleCharacters`, link/`<link>`), `Button`, `Toggle`, `ToggleGroup`, `Slider`, `Scrollbar`, `ScrollRect`, `InputField`, `Dropdown`, `Mask`, `RectMask2D`, `Outline`, `Shadow`
- [ ] **Layout**: `HorizontalLayoutGroup`, `VerticalLayoutGroup`, `GridLayoutGroup`, `ContentSizeFitter`, `LayoutElement`, `AspectRatioFitter`, `Canvas Group` (alpha, interactable, blocksRaycasts)
- [ ] **EventSystem**, `StandaloneInputModule` / `InputSystemUIInputModule`, `IPointerClickHandler`, `IPointerEnterHandler/ExitHandler`, `IBeginDragHandler`, `IDragHandler`, `IEndDragHandler`, `IDropHandler`, `ISelectHandler`, `ISubmitHandler`, `ExecuteEvents`
- [ ] **Navigation** (điều khiển bằng gamepad/bàn phím: Explicit navigation, `EventSystem.SetSelectedGameObject`)
- [ ] `Button.onClick.AddListener(...)`, `Slider.onValueChanged`, `Toggle.onValueChanged`
- [ ] **Safe Area** (`Screen.safeArea` — tai thỏ iPhone)
- [ ] Tối ưu UI: tách Canvas động/tĩnh, tắt Raycast Target không cần, tránh `Layout Group` lồng nhiều, **object pooling cho ScrollView (virtualized list)**

### 17.2 UI Toolkit (UIElements) ⭐⭐
- [ ] **UXML** (cấu trúc), **USS** (style kiểu CSS), **C# query** (`root.Q<Button>("name")`), **UI Builder**, flexbox, data binding (Unity 6), `VisualElement`, `ListView`, runtime UI (UIDocument, PanelSettings)

### 17.3 Mô hình & kỹ thuật UI game ⭐⭐
- [ ] **UI Manager + Screen stack** (push/pop panel, back button)
- [ ] **Screen state**: MainMenu, Settings, Pause, HUD, Inventory, Shop, Dialogue, GameOver, Loading, Popup/Modal, Toast, Tooltip
- [ ] **HUD**: health bar, mana, minimap, cooldown icon (Image.fillAmount radial), score, combo, timer, ammo, quest tracker, crosshair
- [ ] **Cooldown overlay**: `image.fillAmount = remaining / total`
- [ ] **Smooth bar** (lerp giá trị hiển thị), **delayed damage bar**
- [ ] **Tooltip** (theo chuột, giữ trong màn hình)
- [ ] **Drag & drop inventory**, **context menu**, **radial menu**
- [ ] **Minimap** (camera render texture / icon trên world), **Compass / off-screen indicator** (mũi tên chỉ hướng mục tiêu)
- [ ] **World-space UI**: tên, thanh máu, "!" trên NPC (billboard không cần ở 2D)
- [ ] **Number formatting** (1.2K, 3.4M), **Localization** (`com.unity.localization`, Smart String, table, font fallback, RTL), **thời gian** (mm:ss)
- [ ] **Animation UI**: fade, slide, scale pop, bounce (DOTween / Animator), **transitions** giữa màn
- [ ] **Responsive layout** nhiều tỉ lệ, **Gamepad UI navigation**, **Controller glyph** theo thiết bị
- [ ] **Accessibility**: cỡ chữ, màu mù màu, subtitle, remap phím, hold-vs-toggle
- [ ] **Settings**: âm lượng (AudioMixer), đồ hoạ (quality, resolution, fullscreen, vsync), điều khiển (rebind), ngôn ngữ — lưu `PlayerPrefs` / JSON
- [ ] **Loading screen** (progress bar với `AsyncOperation.progress`, tip ngẫu nhiên)
- [ ] **Pause menu** (`Time.timeScale = 0`, dùng `unscaledDeltaTime` cho UI animation)
- [ ] **Popup / confirm dialog**, **Toast notification**, **Floating text**
- [ ] **Leaderboard UI**, **Rewards screen**, **Level select** (map, stars)
- [ ] **UX**: feedback tức thì (âm thanh + animation khi bấm), kích thước nút touch ≥ 44px, onboarding, màu sắc & độ tương phản, đọc được trên mobile

---

## 18. Audio

### 18.1 Unity Audio ⭐
- [ ] **AudioSource**: `clip`, `Play()`, `Stop()`, `Pause()`, `UnPause()`, `PlayOneShot(clip, volume)`, `PlayClipAtPoint`, `PlayScheduled`, `loop`, `volume`, `pitch`, `spatialBlend` (0 = 2D), `priority`, `mute`, `playOnAwake`, `isPlaying`, `time`, `timeSamples`
- [ ] **AudioListener** (chỉ 1 trong scene, thường gắn Camera)
- [ ] **AudioClip**: Load Type (Decompress On Load / Compressed In Memory / Streaming), Compression Format (PCM/Vorbis/ADPCM), Sample Rate, Force To Mono, Preload, Load In Background
- [ ] **AudioMixer**: Groups (Master / Music / SFX / UI / Voice), Exposed Parameters (`mixer.SetFloat("MusicVol", dB)`), Snapshots (muffle khi pause, underwater), Effects (Lowpass, Reverb, Echo, Compressor, Duck Volume / Sidechain)
- [ ] **Chuyển slider (0–1) → dB**: `Mathf.Log10(Mathf.Max(v, 0.0001f)) * 20`
- [ ] **AudioMixerSnapshot.TransitionTo(time)**
- [ ] **Audio Reverb Zone**, **Doppler** (ít dùng 2D), **Rolloff** (2D top-down: dùng spatial để âm thanh xa nhỏ dần)

### 18.2 Hệ thống audio game ⭐⭐
- [ ] **AudioManager** (singleton hoặc service): `PlaySFX(id)`, `PlayMusic(id)`, `Crossfade`, `Stop`
- [ ] **SFX pooling** (nhiều AudioSource luân phiên, giới hạn số âm cùng lúc / cùng clip)
- [ ] **Random pitch/volume** (±5–10%) và **random clip variation** (tránh lặp nhàm chán)
- [ ] **Music**: loop mượt (intro + loop), crossfade, layered/stems (thêm lớp khi vào combat), horizontal re-sequencing, stinger, BPM sync (`PlayScheduled`, `dspTime`)
- [ ] **Footsteps** theo bề mặt (tilemap tile → surface type)
- [ ] **Ducking** (hạ nhạc khi thoại)
- [ ] **Volume settings** lưu & áp dụng khi start
- [ ] **Sound ID / SO bank** (`SoundDefinition`: clips[], volume range, pitch range, mixer group, cooldown)
- [ ] **Audio trong Animation Event** (bước chân, vung kiếm)
- [ ] **Spatial 2D audio**: pan theo vị trí ngang (`panStereo`), giảm theo khoảng cách
- [ ] **Voice**, **Subtitle sync**
- [ ] **Middleware**: **FMOD**, **Wwise** (event, parameter, bank)
- [ ] Phân tích nhạc: `AudioSource.GetSpectrumData` (FFT → visualizer, beat detection), `GetOutputData`
- [ ] **Silent mode / audio interruption** trên mobile (`OnApplicationPause`)
- [ ] Audio memory/CPU optimization: nén Vorbis cho nhạc, ADPCM/PCM cho SFX ngắn, mono SFX

---

## 19. Save / Load & Quản lý dữ liệu

### 19.1 Lưu trữ ⭐
- [ ] **PlayerPrefs** (`SetInt/SetFloat/SetString/GetXXX/HasKey/DeleteKey/Save`) — chỉ cho setting nhỏ, KHÔNG dùng cho save quan trọng (dễ sửa)
- [ ] **JSON**: `JsonUtility.ToJson/FromJson` (nhanh, hạn chế: không hỗ trợ Dictionary, chỉ field public/[SerializeField], không polymorphism), **Newtonsoft.Json** (`com.unity.nuget.newtonsoft-json`), **System.Text.Json** (hạn chế Unity)
- [ ] **Binary**: `BinaryWriter/Reader` (nhanh, gọn), ⚠ **BinaryFormatter** (đã lỗi thời, nguy cơ bảo mật — đừng dùng)
- [ ] **XML**, **CSV/TSV**, **MessagePack**, **Protobuf**, **MemoryPack**
- [ ] **SQLite** (sqlite-net, SQLite4Unity3d) cho dữ liệu lớn, truy vấn
- [ ] **ScriptableObject** làm database tĩnh (game data)
- [ ] **Đường dẫn**: `Application.persistentDataPath` (save), `Application.streamingAssetsPath` (file đóng gói, chỉ đọc; Android cần UnityWebRequest), `Application.dataPath`
- [ ] **Cloud save**: Unity Cloud Save, Steam Cloud, Google Play Games / iCloud, PlayFab, Firebase
- [ ] **WebGL**: lưu vào IndexedDB (`persistentDataPath` hoạt động nhưng cần `Application.ExternalEval` sync)

### 19.2 Thiết kế hệ thống save ⭐⭐
- [ ] **SaveData class** (POCO `[Serializable]`) tách khỏi runtime object
- [ ] **ISaveable interface** + `CaptureState()` / `RestoreState(object)` + **unique ID** (GUID) cho mỗi object cần lưu
- [ ] **Save slots** (nhiều file), **Autosave**, **Quicksave**, **Checkpoint save**
- [ ] **Versioning / Migration** (`int version`; nâng cấp save cũ lên format mới)
- [ ] **Mã hoá & chống sửa**: XOR đơn giản (chống người thường), **AES**, **HMAC/checksum (SHA256)** — nhớ rằng client-side không bao giờ an toàn tuyệt đối
- [ ] **Atomic write**: ghi file tạm → đổi tên (tránh hỏng file khi crash), **backup** file cũ
- [ ] **Async save/load** (không đơ frame), nén (GZip)
- [ ] **Serialize references**: lưu ID thay vì tham chiếu object; vị trí, hướng, trạng thái, inventory, quest, flag, thời gian chơi, tile thay đổi
- [ ] **Lưu thế giới Tilemap**: duyệt `cellBounds` → mảng id tile / run-length encode
- [ ] **Lưu thời gian offline** (`DateTime.UtcNow`), chống chỉnh giờ (server time)
- [ ] **Import/Export save**, **Cloud conflict resolution**
- [ ] **Settings file** riêng biệt khỏi save game
- [ ] **Remote config / Live ops**: Unity Remote Config, Firebase Remote Config, JSON từ server
- [ ] **Localization data**: CSV / String Table

```csharp
[System.Serializable] public class SaveData { public int version = 1; public float playTime; public Vector2 playerPos; public List<ItemStack> items = new(); }

public static class SaveSystem {
    static string Path(int slot) => System.IO.Path.Combine(Application.persistentDataPath, $"save{slot}.json");
    public static void Save(int slot, SaveData d) {
        string tmp = Path(slot) + ".tmp";
        System.IO.File.WriteAllText(tmp, JsonUtility.ToJson(d));
        if (System.IO.File.Exists(Path(slot))) System.IO.File.Replace(tmp, Path(slot), Path(slot) + ".bak");
        else System.IO.File.Move(tmp, Path(slot));
    }
    public static SaveData Load(int slot) =>
        System.IO.File.Exists(Path(slot)) ? JsonUtility.FromJson<SaveData>(System.IO.File.ReadAllText(Path(slot))) : null;
}
```

---

## 20. Scene, Asset, Memory management

### 20.1 Scene ⭐
- [ ] `SceneManager.LoadScene(name/index, LoadSceneMode.Single/Additive)`, `LoadSceneAsync` (`allowSceneActivation`, `progress` dừng ở 0.9), `UnloadSceneAsync`, `SetActiveScene`, `GetActiveScene`, `sceneLoaded` event, `MergeScenes`
- [ ] Build Settings (thêm scene), Scene index
- [ ] **Additive scene** (UI scene, persistent scene, level chunk, streaming)
- [ ] **Bootstrap / Persistent scene**, **Scene transition** (fade, spawn point theo ID, truyền dữ liệu qua `static`/SO)
- [ ] `DontDestroyOnLoad`, vấn đề trùng lặp object khi quay lại scene
- [ ] **Scene lighting data**, **Baked data** (ít dùng 2D)

### 20.2 Quản lý Asset ⭐⭐
- [ ] **Resources folder** (`Resources.Load<T>`) — dễ nhưng không khuyến khích (tăng build, memory)
- [ ] **StreamingAssets**
- [ ] **Addressables** (`Addressables.LoadAssetAsync<T>`, `InstantiateAsync`, `Release`, Labels, Groups, Remote Catalog, Content Update, Reference counting, `AssetReference`) — tải theo yêu cầu, DLC, giảm kích thước build
- [ ] **AssetBundle** (cũ), **Asset Database**
- [ ] **Sprite Atlas** + Addressables
- [ ] **Texture compression** (ASTC cho mobile, DXT/BC cho PC, ETC2 Android), kích thước texture (Power of Two không bắt buộc nữa), Max Size
- [ ] **Audio compression**, **Mesh/Sprite mesh**
- [ ] **Asset import pipeline**: Preset, AssetPostprocessor (tự động cài PPU/filter)
- [ ] **Naming convention & folder structure** (Art/Audio/Prefabs/Scripts/Scenes/ScriptableObjects/Resources/Plugins)
- [ ] **Unused asset stripping**, Build Report

### 20.3 Bộ nhớ & Garbage Collection ⭐⭐
- [ ] **Stack vs Heap**, **GC** (Boehm GC; incremental GC), nguyên nhân tạo rác:
  - `new` class mỗi frame, string concatenation (`+`), boxing (`object`), LINQ, `foreach` trên một số collection cũ, closure/lambda, `GetComponents()` trả mảng mới, `Physics2D.OverlapCircleAll`, `tag ==`, `GameObject.name`, coroutine `new WaitForSeconds` mỗi lần
- [ ] **Giải pháp**: pooling, cache `WaitForSeconds`, `StringBuilder`, `NonAlloc` API, `struct`, `Span<T>`, `CompareTag`, tái sử dụng `List<T>` (`.Clear()`), `ListPool`
- [ ] `Resources.UnloadUnusedAssets()`, `GC.Collect()` (gọi ở thời điểm an toàn, ví dụ khi loading)
- [ ] **Memory Profiler package**, `Profiler.GetTotalAllocatedMemoryLong`
- [ ] Rò rỉ memory: event không unsubscribe, static reference, coroutine không dừng, texture không giải phóng
- [ ] **Weak reference** (hiếm)

---

## 21. Tối ưu hiệu năng

### 21.1 Đo lường ⭐
- [ ] **Profiler** (CPU, GPU, Memory, Rendering, Physics 2D, Audio, UI, Deep Profile), **Frame Debugger**, **Memory Profiler**, **Profile Analyzer**, `Stats` window (Batches, SetPass, Tris), `Profiler.BeginSample/EndSample`, `ProfilerMarker`
- [ ] **FPS counter** (`1f / Time.unscaledDeltaTime`), frame time percentile (1% low)
- [ ] **Profile trên thiết bị thật**, không chỉ Editor
- [ ] Development Build + Autoconnect Profiler

### 21.2 CPU ⭐
- [ ] Không gọi `Find`, `GetComponent` trong `Update` → cache trong `Awake`
- [ ] Giảm số lượng `Update()` (manager tập trung gọi `Tick()`), tắt script/object không dùng, `enabled = false`
- [ ] Tránh `Camera.main` mỗi frame (ở Unity cũ là `FindWithTag`; cache)
- [ ] Dùng `sqrMagnitude` thay `magnitude/Distance`
- [ ] Chia nhỏ tác vụ nặng qua nhiều frame (coroutine, time-slicing), AI **tick thưa** (mỗi 0.2s), LOD cho AI (xa thì cập nhật chậm)
- [ ] Spatial partition (grid/quadtree) thay vì kiểm tra N×N
- [ ] **Job System + Burst Compiler + NativeContainers** (pathfinding, boids, particles tự viết, procedural gen)
- [ ] **Physics 2D**: giảm collider phức tạp (Polygon → Box/Circle/Composite), Layer Collision Matrix, tắt `Auto Sync Transforms`, tăng `Fixed Timestep` (0.02 → 0.033 nếu được), `Queries Start In Colliders` off, `simulated = false` cho object ngoài màn hình, Sleep, dùng `Kinematic` thay Dynamic khi có thể, dùng `NonAlloc`
- [ ] **Object Pooling** mọi thứ spawn thường xuyên
- [ ] Nén dữ liệu, tránh serialize lớn mỗi frame
- [ ] `string` → `int` hash (`Animator.StringToHash`, `Shader.PropertyToID`)
- [ ] `Invoke`/`SendMessage` tránh → dùng delegate trực tiếp
- [ ] Giảm `Debug.Log` trong build (`#if UNITY_EDITOR`, `[Conditional("DEBUG")]`, Scripting Define Symbols)
- [ ] **IL2CPP** vs Mono (IL2CPP nhanh hơn, build lâu hơn), **Managed Code Stripping**

### 21.3 GPU / Rendering ⭐
- [ ] Giảm **draw call / SetPass call**: **Sprite Atlas**, dùng chung Material, Tilemap Chunk mode, SRP Batcher, tránh `renderer.material` (nhân bản), `MaterialPropertyBlock`
- [ ] Giảm **overdraw**: tránh sprite trong suốt lớn chồng nhau, particle lớn, Light 2D nhiều
- [ ] Giảm **fill-rate**: UI full-screen, post-processing nặng (Bloom/Blur) trên mobile
- [ ] **Camera culling**, tắt renderer ngoài màn hình (`OnBecameInvisible`), `Renderer.isVisible`
- [ ] Giới hạn **Light 2D** (mỗi light tốn render), **Shadow caster** đơn giản
- [ ] Texture nhỏ hơn, nén, tắt mipmap, **Atlas theo scene**
- [ ] **Dynamic Resolution**, **Target frame rate** (30/60/120), **VSync**
- [ ] **Quality Settings** theo thiết bị (low/med/high auto detect `SystemInfo`)
- [ ] **Canvas rebuild** (UI): tách canvas, không thay đổi text mỗi frame, `Canvas.ForceUpdateCanvases` hạn chế
- [ ] **Overdraw view** (Scene view → Draw Mode → Overdraw)

### 21.4 Build size & Load time ⭐⭐
- [ ] Texture/audio compression, **Strip engine code**, loại bỏ package/asset không dùng, **Addressables**, **Split APK / AAB (Android App Bundle)**, **Sprite Atlas**
- [ ] **Async loading**, **Preload**, **Warm-up shader** (`ShaderVariantCollection.WarmUp`) để tránh giật khi lần đầu hiển thị
- [ ] **Burst warmup**, **Assembly definition** giảm thời gian compile ở Editor
- [ ] **Enter Play Mode Options** (tắt Domain Reload để vào play nhanh)

### 21.5 Mobile / Nhiệt & Pin ⭐⭐
- [ ] Giới hạn FPS 30/60, giảm Fixed Timestep calls, giảm particle, texture ASTC, tắt shadow, dùng 2D light ít
- [ ] Thử trên máy cấu hình thấp, thermal throttling
- [ ] **Safe area**, **Notch**, **Multi-touch**, **Orientation lock/auto-rotate**, **Back button (Android)**, **Pause khi `OnApplicationPause`**, **Permission**, **Interstitial/Rewarded ad timing**

---

## 22. Multiplayer & Mạng

### 22.1 Khái niệm ⭐⭐⭐
- [ ] **Client–Server** vs **Peer-to-Peer** vs **Relay / Host migration**
- [ ] **Authoritative server** (server quyết định, client chỉ gửi input) — chống gian lận
- [ ] **Tick rate**, **snapshot**, **delta compression**, **bandwidth**, **RTT / ping / jitter / packet loss**
- [ ] **TCP vs UDP** (game thời gian thực chủ yếu UDP: reliable/unreliable channels)
- [ ] **Serialization** (bit packing, quantization, delta encoding)
- [ ] **NetworkVariable / RPC (ServerRpc, ClientRpc) / Command / SyncVar**
- [ ] **Interest management** (chỉ gửi object gần người chơi), **Network culling**
- [ ] **Clock sync** (NTP-like, server time)

### 22.2 Kỹ thuật làm mượt & công bằng ⭐⭐⭐
- [ ] **Client-side prediction** (chạy trước input, sửa khi server trả về)
- [ ] **Server reconciliation** (rewind + replay input)
- [ ] **Entity interpolation** (hiển thị đối tượng khác chậm ~100ms trong quá khứ để mượt)
- [ ] **Extrapolation / Dead reckoning**
- [ ] **Lag compensation** (server rewind vị trí để kiểm tra hit — "favor the shooter")
- [ ] **Lockstep / Deterministic lockstep** (RTS: chỉ gửi input; cần mô phỏng deterministic, fixed-point math)
- [ ] **Rollback netcode (GGPO)** (fighting game: lưu state, rewind & re-simulate khi input trễ tới)
- [ ] **Anti-cheat cơ bản**: validate input phía server, sanity check tốc độ/vị trí, rate limit
- [ ] **Matchmaking** (Elo, Glicko, TrueSkill), **Lobby**, **Party**, **Region selection**
- [ ] **NAT traversal** (STUN/TURN/hole punching), **Relay**

### 22.3 Công cụ / dịch vụ ⭐⭐
- [ ] **Netcode for GameObjects (NGO)** (Unity chính chủ), **Netcode for Entities** (DOTS)
- [ ] **Unity Gaming Services**: Relay, Lobby, Authentication, Matchmaker, Cloud Save, Leaderboards, Analytics, Remote Config, Vivox
- [ ] **Mirror**, **FishNet**, **Photon (PUN / Fusion / Quantum)**, **Normcore**, **Nakama**, **PlayFab**, **Steamworks / Facepunch.Steamworks**, **Epic Online Services**, **Firebase**
- [ ] **WebSocket / UnityWebRequest / HttpClient**, REST API, **JSON** (leaderboard, login)
- [ ] **Local multiplayer** (couch co-op): `PlayerInputManager`, split-screen, shared camera
- [ ] **Asynchronous multiplayer** (lượt chơi qua server), **Leaderboards / Ghost replay**

---

## 23. Editor scripting & Công cụ

### 23.1 Trong Inspector ⭐⭐
- [ ] Attribute: `[Header]`, `[Space]`, `[Tooltip]`, `[Range]`, `[Min]`, `[TextArea]`, `[ColorUsage]`, `[SerializeField]`, `[HideInInspector]`, `[NonSerialized]`, `[ContextMenu]`, `[ContextMenuItem]`, `[Multiline]`, `[DisallowMultipleComponent]`, `[AddComponentMenu]`
- [ ] `OnValidate()` (kiểm tra/ràng buộc giá trị khi chỉnh Inspector), `Reset()`
- [ ] `OnDrawGizmos()`, `OnDrawGizmosSelected()` — `Gizmos.color`, `DrawLine`, `DrawWireSphere`, `DrawWireCube`, `DrawIcon`, `Handles.Label` (UnityEditor)
- [ ] `[ExecuteAlways]` / `[ExecuteInEditMode]` (script chạy trong Edit mode)

### 23.2 Custom Editor ⭐⭐⭐
- [ ] **CustomEditor** (`Editor`, `OnInspectorGUI`, `serializedObject`, `SerializedProperty`, `EditorGUILayout`, `PropertyField`, `ApplyModifiedProperties`)
- [ ] **PropertyDrawer** (tuỳ chỉnh 1 field/struct), **DecoratorDrawer**
- [ ] **EditorWindow** (`[MenuItem]`, `GetWindow<T>()`) — công cụ tự tạo: level editor, item database editor, batch renamer
- [ ] `[MenuItem("Tools/...")]`, `[InitializeOnLoad]`, `[InitializeOnLoadMethod]`
- [ ] `AssetDatabase` (`LoadAssetAtPath`, `CreateAsset`, `SaveAssets`, `Refresh`, `FindAssets`, `GetAssetPath`), `EditorUtility.SetDirty`
- [ ] `Undo.RecordObject` (hỗ trợ Ctrl+Z trong tool)
- [ ] `Selection`, `EditorApplication`, `SceneView.duringSceneGui` (vẽ handle tuỳ biến, chọn vị trí waypoint)
- [ ] `Handles.PositionHandle`, `Handles.DrawLine` (chỉnh path/waypoint trực quan)
- [ ] **AssetPostprocessor**, **ScriptedImporter** (import định dạng riêng: chart rhythm, map file)
- [ ] **Build pipeline**: `BuildPipeline.BuildPlayer`, `IPreprocessBuildWithReport`, `IPostprocessBuildWithReport`, batch mode (`-batchmode -executeMethod`), CI/CD (GameCI, GitHub Actions)
- [ ] **Scripting Define Symbols** (`#if UNITY_EDITOR`, `UNITY_ANDROID`, `DEVELOPMENT_BUILD`, custom)
- [ ] **UI Toolkit trong Editor** (EditorWindow bằng UXML/USS)
- [ ] **Odin Inspector** (thư viện giúp làm Inspector nhanh), **NaughtyAttributes**, **Easy Save**

---

## 24. Game Juice / Game Feel

> "Juice" = phản hồi thị giác/âm thanh/xúc giác làm game "đã tay". Đây là khác biệt giữa game hay và game nhạt.

- [ ] **Hit stop / Freeze frame**: `Time.timeScale = 0.05` trong 0.05–0.1s (dùng `WaitForSecondsRealtime`) hoặc dừng animator + rb của cả 2 bên
- [ ] **Screen shake** (xem mục 8), **Chromatic aberration pulse**, **Flash trắng màn hình**
- [ ] **Hit flash** (sprite trắng 1–3 frame), **Squash & stretch**, **Recoil** (đẩy sprite ngược lại), **Punch scale** (DOPunchScale)
- [ ] **Particles**: bụi chạy/đáp, spark khi va chạm, khói, mảnh vỡ
- [ ] **Sound layering**: nhiều âm chồng (impact + whoosh + voice), random pitch
- [ ] **Slow motion** khi hit crit / chết boss / parry thành công
- [ ] **Anticipation & Follow-through** trong animation
- [ ] **Input responsiveness**: coyote, buffer, forgiving hitbox (hurtbox nhỏ hơn sprite, pickup box lớn hơn), snappy accel/decel
- [ ] **Camera**: look-ahead, zoom punch, kick (đẩy camera theo hướng bắn)
- [ ] **UI juice**: số nhảy, thanh máu rung, nút "pop", tiền bay vào ví (lerp theo Bezier), combo text to dần
- [ ] **Trail**, **Afterimage**, **Glow/Bloom** nhẹ
- [ ] **Time dilation tinh tế** (dash chậm lại 1 frame), **Camera lag**
- [ ] **Easing đúng chỗ** (không linear), **Overshoot** (Back/Elastic)
- [ ] **Dynamic music** phản ứng gameplay (thêm layer khi gần boss)
- [ ] **Haptics / Rumble**: `Gamepad.current.SetMotorSpeeds(low, high)` (Input System), `Handheld.Vibrate()` (mobile), CoreHaptics / Nice Vibrations
- [ ] **Feel** (More Mountains) — thư viện feedback; **Feedbacks pattern** (danh sách feedback chạy song song khi sự kiện xảy ra)
- [ ] Nguyên tắc: *mọi hành động của người chơi phải có phản hồi trong < 100 ms*

```csharp
// Hit stop
IEnumerator HitStop(float duration = 0.06f) {
    float old = Time.timeScale;
    Time.timeScale = 0f;
    yield return new WaitForSecondsRealtime(duration);
    Time.timeScale = old;
}

// Hit flash bằng MaterialPropertyBlock
static readonly int FlashID = Shader.PropertyToID("_FlashAmount");
MaterialPropertyBlock mpb;
IEnumerator Flash() {
    sr.GetPropertyBlock(mpb); mpb.SetFloat(FlashID, 1); sr.SetPropertyBlock(mpb);
    yield return new WaitForSeconds(0.08f);
    sr.GetPropertyBlock(mpb); mpb.SetFloat(FlashID, 0); sr.SetPropertyBlock(mpb);
}
```

---

## 25. Debug, Test, Build, Xuất bản, Monetization

### 25.1 Debug ⭐
- [ ] `Debug.Log/LogWarning/LogError/LogFormat`, `Debug.Log(msg, context)` (nhấp để chọn object), `Debug.Break()`, `Debug.DrawLine/DrawRay`, `Debug.Assert`
- [ ] **Breakpoint & Attach debugger** (Visual Studio / Rider / VS Code)
- [ ] **Gizmos** vẽ vùng tấn công, đường đi, bán kính phát hiện
- [ ] **Console filter / Collapse / Error Pause**
- [ ] **In-game debug console** (cheat code: giết hết, thêm tiền, teleport, bật god mode, đổi level), **Debug overlay** (FPS, entity count)
- [ ] **Time scale debug** (chậm/nhanh), **Frame stepping** (`Pause` + `Step`)
- [ ] **Inspector Debug mode**, **Hierarchy search `t:`**
- [ ] **NullReferenceException**: nguyên nhân thường gặp (chưa gán Inspector, thứ tự Awake/Start, object bị Destroy, scene reload)
- [ ] **Log file** trong build (`Application.logMessageReceived`, Crashlytics, Sentry, Unity Cloud Diagnostics)
- [ ] **Reproducible bug**: seed RNG, replay input

### 25.2 Test ⭐⭐
- [ ] **Unity Test Framework**: **Edit Mode tests** (logic thuần C#: damage formula, inventory, pathfinding), **Play Mode tests** (`[UnityTest]` với coroutine), NUnit (`Assert.AreEqual`, `[SetUp]`, `[TearDown]`, `[TestCase]`)
- [ ] **Mocking** (NSubstitute) với interface
- [ ] **Code Coverage package**
- [ ] **Playtest**: nội bộ, bạn bè, Steam Playtest, thu thập feedback, **Heatmap** (chỗ chết/rời bỏ)
- [ ] **Balance testing**: simulation hàng nghìn trận bằng script, bảng tính (Google Sheet) cho công thức
- [ ] **Automated smoke test** (CI mở từng scene, chạy N giây, kiểm tra không có Exception)
- [ ] **Device farm / Cloud testing** (Firebase Test Lab, BrowserStack)
- [ ] **Edge cases**: tỉ lệ màn hình lạ, ngắt kết nối, hết bộ nhớ, đổi ngôn ngữ, save hỏng, spam input, tắt app giữa chừng

### 25.3 Build & Platform ⭐
- [ ] **File → Build Settings / Build Profiles**: chọn nền tảng, scene, Development Build
- [ ] **PC/Mac/Linux**: resolution, fullscreen, windowed, icon, splash, Steamworks
- [ ] **Android**: Package Name, Keystore (**giữ file keystore an toàn**), Minimum/Target API, **IL2CPP + ARM64**, **AAB** (Play Store), permission, orientation, back button, adb (`adb install`, `adb logcat`)
- [ ] **iOS**: Xcode, Signing & Capabilities, Provisioning, TestFlight, App Store Connect, privacy manifest, **ATT**
- [ ] **WebGL**: compression (Brotli/Gzip), memory size, không có thread, hạn chế I/O, itch.io, kích thước build, `Application.ExternalCall` / jslib
- [ ] **Console** (Switch/PS/Xbox): NDA, dev kit, certification (TRC/TCR/Lotcheck)
- [ ] **Splash screen**, **icon**, **cursor**, **version** (`Application.version`, `bundleVersion`), **build number**
- [ ] **Scripting backend**: Mono vs IL2CPP; **API Compatibility Level**; **Managed stripping level**; **link.xml** (giữ code khi bị stripping, cần cho reflection/JSON)
- [ ] **Quality Settings** từng platform, **Texture compression override**
- [ ] **Localization build**, **Asset bundle/Addressables build**

### 25.4 Xuất bản & Kinh doanh ⭐⭐
- [ ] **Nền tảng**: Steam (Steamworks, store page, wishlist, demo, Next Fest, achievements, cloud save), itch.io, Epic Games Store, GOG, Google Play, App Store, Nintendo eShop, Xbox, PlayStation, Game Jolt, Newgrounds, Kongregate, Poki/CrazyGames (web)
- [ ] **Store page**: capsule art, screenshots, trailer, mô tả, tag
- [ ] **Marketing**: devlog, social (X/TikTok/Reddit/Discord), press kit, newsletter, influencer, wishlist, **gamescom/PAX**
- [ ] **Monetization**:
  - [ ] Premium (trả tiền 1 lần)
  - [ ] Free-to-play: **IAP** (Unity IAP / `com.unity.purchasing`, consumable/non-consumable/subscription), **Ads** (Unity LevelPlay / AdMob / AppLovin / IronSource: Banner, Interstitial, Rewarded, App Open), **Battle pass**, **Gacha**, **Cosmetics**
  - [ ] **Ad mediation**, eCPM, retention (D1/D7/D30), ARPU, LTV, CPI
  - [ ] **Game design cho monetization** (đạo đức: tránh dark pattern)
- [ ] **Analytics**: Unity Analytics, GameAnalytics, Firebase Analytics, Amplitude; **Event tracking**, funnel, A/B testing, Remote Config
- [ ] **Crash reporting**: Unity Cloud Diagnostics, Firebase Crashlytics, Sentry
- [ ] **Legal**: Privacy Policy, GDPR/CCPA consent, COPPA (trẻ em), **bản quyền asset / font / nhạc** (license CC0/CC-BY/commercial), EULA, thuế, đăng ký doanh nghiệp
- [ ] **Age rating (ESRB/PEGI/IARC)**
- [ ] **Post-launch**: patch, hotfix, community, feedback, update roadmap, DLC, mod support
- [ ] **Project management**: Trello/Notion/Jira/HacknPlan, GDD (Game Design Document), 1-page design doc, **MVP / scope control**, milestone, game jam (Ludum Dare, GMTK, Global Game Jam) để luyện nhanh

---

## 26. Package / Asset / Tool hệ sinh thái

### 26.1 Package Unity (Package Manager) ⭐
| Package | Dùng để |
|---|---|
| **2D Sprite**, **2D Tilemap Editor**, **2D Tilemap Extras** | sprite & tilemap & Rule Tile |
| **2D Animation**, **2D IK**, **2D PSD Importer**, **2D Pixel Perfect** | skeletal, IK, import Photoshop, pixel art |
| **2D SpriteShape** | địa hình cong |
| **Universal RP (URP)** | pipeline 2D light, shader graph, post-process |
| **Shader Graph** | shader trực quan |
| **Cinemachine** | camera |
| **Input System** | input mới |
| **TextMeshPro** | text chất lượng cao |
| **Timeline** | cutscene |
| **Addressables** | quản lý asset |
| **Localization** | đa ngôn ngữ |
| **Unity Test Framework**, **Code Coverage** | test |
| **Burst**, **Collections**, **Mathematics**, **Jobs**, **Entities** | hiệu năng/DOTS |
| **Netcode for GameObjects**, **Multiplayer Tools** | mạng |
| **Unity IAP**, **Ads / LevelPlay**, **Analytics**, **Cloud Save**, **Authentication**, **Remote Config** | dịch vụ |
| **Visual Scripting (Bolt)** | script trực quan |
| **ProBuilder** | prototype (3D, ít dùng 2D) |
| **ML-Agents** | AI học máy |
| **Recorder** | quay video / GIF / screenshot |
| **Memory Profiler**, **Profile Analyzer** | profile |
| **Version Control (Plastic SCM)** | VCS |
| **Mobile Notifications**, **Android Logcat**, **Device Simulator** | mobile |

### 26.2 Thư viện bên thứ ba phổ biến ⭐⭐
- [ ] **DOTween / PrimeTween / LeanTween** — tween
- [ ] **UniTask** — async/await cho Unity
- [ ] **UniRx / R3** — reactive
- [ ] **Zenject (Extenject) / VContainer / Reflex** — DI
- [ ] **MessagePipe** — event bus
- [ ] **Odin Inspector / NaughtyAttributes** — Inspector
- [ ] **Easy Save / Unity Save System** — lưu
- [ ] **A\* Pathfinding Project / NavMeshPlus** — pathfinding 2D
- [ ] **Yarn Spinner / Ink / Dialogue System** — hội thoại
- [ ] **Behavior Designer / NodeCanvas / Unity Behavior** — behavior tree
- [ ] **Feel / Amplify Shader / Shapes / Vectrosity** — juice, shader, vẽ vector
- [ ] **FMOD / Wwise** — audio middleware
- [ ] **Spine / DragonBones / Live2D** — skeletal 2D
- [ ] **Corgi Engine / TopDown Engine / 2D Game Kit (Unity)** — framework mẫu để học (đọc source!)
- [ ] **Rewired** — input nâng cao
- [ ] **Newtonsoft.Json**, **MessagePack-CSharp**
- [ ] **SuperTiled2Unity / LDtkToUnity** — import Tiled/LDtk
- [ ] **Clipper / Poly2Tri / Triangle.NET** — hình học đa giác
- [ ] **Steamworks.NET / Facepunch.Steamworks**
- [ ] **Mirror / FishNet / Photon**
- [ ] **TexturePacker / Aseprite importer**

### 26.3 Công cụ ngoài Unity ⭐
- [ ] **Art**: **Aseprite** (pixel art), **Krita** (miễn phí), Photoshop, Clip Studio Paint, GIMP, Inkscape/Illustrator (vector), Blender (render sprite 3D → 2D), Spine, Procreate, Pyxel Edit, LibreSprite
- [ ] **Tile/Map**: **Tiled**, **LDtk**, Ogmo
- [ ] **Audio**: **Audacity**, **Reaper**, FL Studio, LMMS, **BFXR / ChipTone / sfxr** (SFX 8-bit), **Bosca Ceoil**, Ableton, FMOD Studio
- [ ] **Texture**: **TexturePacker**, ShoeBox, Sprite Sheet Packer
- [ ] **Design / Docs**: Notion, Miro, draw.io, Figma (UI mockup), Obsidian
- [ ] **Code**: **Visual Studio / Rider / VS Code**, Git (GitHub/GitLab/Bitbucket), SourceTree/GitKraken, **Git LFS**
- [ ] **Task**: Trello, HacknPlan, Jira
- [ ] **Asset nguồn**: Unity Asset Store, **itch.io**, **OpenGameArt**, **Kenney.nl** (CC0), **Freesound**, **Incompetech**, Game-icons.net, Google Fonts
- [ ] **Công cụ cộng đồng**: Unity Discussions, r/Unity2D, Brackeys, Code Monkey, Sebastian Lague, Catlike Coding, Jason Weimann, Game Maker's Toolkit (GMTK), Tarodev (platformer controller), Freya Holmér (toán), Red Blob Games (A*, grid, hex — **rất nên đọc**), Game Programming Patterns (Robert Nystrom — đọc miễn phí online)

---

## 27. Công thức & Cheat sheet toán

### 27.1 Công thức nhanh
```text
Hướng tới mục tiêu     : dir = (target - pos).normalized
Khoảng cách (nhanh)    : (a - b).sqrMagnitude < r * r
Góc từ vector (độ)     : Mathf.Atan2(v.y, v.x) * Mathf.Rad2Deg
Vector từ góc          : new Vector2(Mathf.Cos(θ), Mathf.Sin(θ))   // θ radian
Xoay vector 90°        : (x, y) -> (-y, x)
Điểm trên vòng tròn    : c + r * (cosθ, sinθ)
Chuyển động sin        : y = y0 + A * sin(2π * f * t + φ)
Chuyển động tròn       : pos = c + r * (cos(ωt), sin(ωt))
Lerp                   : a + (b - a) * t
InverseLerp            : (v - a) / (b - a)
Remap                  : outMin + (v - inMin) * (outMax - outMin) / (inMax - inMin)
Smooth theo framerate  : 1 - exp(-k * dt)
Giảm tốc dần           : v = MoveTowards(v, 0, friction * dt)
Gravity từ độ cao nhảy : g = 2h / t²,  v0 = 2h / t   (t = thời gian tới đỉnh)
Vận tốc nhảy           : v0 = sqrt(2 * g * h)
Tầm bay đạn xiên       : R = v² * sin(2θ) / g
Góc bắn (dùng khoảng cách d, độ cao 0): θ = ½ asin(g d / v²)
Dot > 0                : mục tiêu ở phía trước ; Dot < 0 : phía sau
Cross.z > 0            : mục tiêu bên trái ; < 0 : bên phải
Phản xạ                : r = v - 2 * Dot(v, n) * n
Chiếu lên pháp tuyến   : proj = Dot(v, n) * n  (n chuẩn hoá)
Trượt dọc bề mặt       : slide = v - Dot(v, n) * n
Trung bình có trọng số : Σ(w_i * x_i) / Σ w_i
Điểm ngẫu nhiên trong hình tròn đều: r = R * sqrt(Random.value), θ = 2π * Random.value
Chuyển lưới <-> world  : cell = floor(world / cellSize) ;  world = cell * cellSize + cellSize/2
Index 2D <-> 1D        : i = y * width + x ;  x = i % width ; y = i / width
Manhattan              : |dx| + |dy|
Chebyshev              : max(|dx|, |dy|)
Octile                 : (dx + dy) + (√2 - 2) * min(dx, dy)
Isometric              : isoX = (x - y) * w/2 ; isoY = (x + y) * h/2
XP curve (mũ)          : xp(level) = base * growth^(level)
Chi phí idle           : cost(n) = base * rate^n
Sát thương giảm giáp   : dmg = atk * 100 / (100 + def)
Xác suất ít nhất 1 lần : 1 - (1 - p)^n
Pity (tăng dần)        : p(n) = p0 + k * max(0, n - softPity)
Easing InQuad / OutQuad: t² / 1 - (1 - t)²
Easing OutBack         : 1 + c3*(t-1)³ + c1*(t-1)²  (c1=1.70158, c3=c1+1)
```

### 27.2 Hằng số / giá trị thường dùng
```text
Pixel art PPU          : 16 / 32 / 64 (khớp với kích thước tile)
Fixed timestep         : 0.02 (50Hz) mặc định; 1/60 = 0.01667
Gravity 2D mặc định    : -9.81 (nhiều game dùng -20 ~ -40 cho cảm giác "nặng")
Coyote time            : 0.08 – 0.15 s
Jump buffer            : 0.08 – 0.15 s
Hit stop               : 0.04 – 0.1 s
I-frames               : 0.5 – 1.5 s
Perfect window (rhythm): ±20–45 ms
FPS target             : 30 / 60 / 120
Độ dài frame 60 FPS    : 16.67 ms ; 30 FPS: 33.3 ms
Touch target tối thiểu : 44–48 px (≈ 9mm)
```

---

## 28. Lộ trình học & Dự án luyện tập

### 28.1 Lộ trình theo giai đoạn
| Giai đoạn | Học | Dự án luyện |
|---|---|---|
| **0. Nền tảng** (1–2 tuần) | Mục 1, 2 (C# OOP, vòng đời MonoBehaviour, Prefab, Scene) | Quả bóng nảy, "click để ghi điểm" |
| **1. 2D cơ bản** (2–4 tuần) | Mục 3, 4, 5, 6.1, 7.1, 8.1, 17.1, 18.1 | **Flappy Bird**, **Pong**, **Breakout**, Space Shooter đơn giản |
| **2. Gameplay trung cấp** (1–2 tháng) | Mục 6, 7, 8, 10, 15.1, 15.6, 19, 20.1, 24 | **Platformer hoàn chỉnh** (nhiều level, enemy, checkpoint, save, menu), **Top-down Zelda-like** |
| **3. Kiến trúc & AI** (1–2 tháng) | Mục 11, 12, 14 | Tower Defense, Roguelike nhỏ, Bullet Hell, Tactics grid |
| **4. Nội dung & hệ thống** (2–3 tháng) | Mục 13, 15 (đầy đủ), 16 | Metroidvania / ARPG có inventory, skill, quest, dialogue |
| **5. Chuyên sâu & hoàn thiện** | Mục 9 (shader, light), 21, 22, 23, 25 | Game đầy đủ đưa lên itch.io / Steam / Play Store |
| **6. Nâng cao** | ECS/DOTS, ML-Agents, netcode, tools | Công cụ Editor riêng, game multiplayer nhỏ, procedural world |

### 28.2 Danh sách dự án luyện tập (từ dễ → khó)
1. Pong → 2. Flappy Bird → 3. Breakout → 4. Snake (grid + queue) → 5. Space Invaders / Asteroids (wrap màn hình, vật lý)
6. Match-3 (grid, cascade) → 7. Tetris (ma trận, xoay) → 8. 2048 / Minesweeper (flood fill)
9. Platformer (controller xịn: coyote/buffer/wall jump/dash) → 10. Top-down shooter (twin stick, wave)
11. Tower Defense (A*/waypoint, targeting, upgrade) → 12. Roguelike dungeon (BSP/cellular automata, FOV, loot)
13. Turn-based tactics (Dijkstra range, AI score) → 14. Deckbuilder (card SO, effect stack)
15. Rhythm game (dspTime, chart parser, judgement) → 16. Metroidvania (ability gate, map graph, save room)
17. Farming/Life sim (calendar, crop, NPC schedule) → 18. Idle/Incremental (big number, offline progress)
19. Fighting game (frame data, hitbox, rollback — rất khó) → 20. Multiplayer co-op (NGO + prediction)

### 28.3 Checklist hoàn thiện một game ⭐
- [ ] Core loop rõ ràng & vui trong 30 giây đầu
- [ ] Menu chính, Settings (âm lượng, độ phân giải, điều khiển), Pause, Game Over, Credits
- [ ] Save/Load + Autosave, Continue / New Game
- [ ] Tutorial / hướng dẫn tự nhiên (teach by doing)
- [ ] Độ khó cân bằng, difficulty curve, checkpoint hợp lý
- [ ] Juice đầy đủ (âm thanh, particle, shake, animation UI)
- [ ] Audio: nhạc + SFX cho mọi hành động
- [ ] Tối ưu & chạy ổn trên thiết bị mục tiêu thấp nhất
- [ ] Hỗ trợ gamepad / touch / keyboard tuỳ nền tảng; remap phím
- [ ] Localization (ít nhất EN + VI nếu muốn)
- [ ] Không crash, xử lý edge case (resize, mất focus, save hỏng)
- [ ] Achievement / leaderboard (nếu phù hợp)
- [ ] Icon, splash, store page, trailer, screenshot, mô tả
- [ ] Analytics + crash reporting
- [ ] Playtest với người lạ ≥ 5 người, sửa theo feedback
- [ ] Backup project + Git tag cho bản release
- [ ] **Giữ scope nhỏ — hoàn thành 1 game nhỏ tốt hơn bỏ dở 1 game lớn**

### 28.4 Tài liệu nên đọc / xem
- **Unity Manual & Scripting API** (docs.unity3d.com) — tra cứu mọi hàm
- **Unity Learn** (learn.unity.com) — Junior Programmer, 2D Beginner Adventure, Creative Core
- **Game Programming Patterns** — Robert Nystrom (gameprogrammingpatterns.com)
- **Red Blob Games** — A*, grid, hex, noise, procedural (redblobgames.com)
- **The Nature of Code** — Daniel Shiffman (steering, vật lý, noise, GA)
- **Real-Time Collision Detection** — Christer Ericson
- **Game Physics Engine Development** — Ian Millington
- **Artificial Intelligence for Games** — Millington & Funge
- **Programming Game AI by Example** — Mat Buckland
- **Procedural Content Generation in Games** (pcgbook.com)
- **The Art of Game Design: A Book of Lenses** — Jesse Schell
- **Game Feel** — Steve Swink; **Juice it or lose it** (GDC talk); **Math for Game Programmers** (GDC talks)
- **Catlike Coding** (tutorial Unity chuyên sâu), **Sebastian Lague**, **Brackeys**, **Code Monkey**, **Tarodev**, **GMTK**, **Freya Holmér**
- **Kenney.nl**, **OpenGameArt** — asset miễn phí để làm prototype

---

> **Ghi chú cuối:** Không cần (và không thể) học hết mọi thứ trước khi làm game. Cách hiệu quả nhất: chọn 1 dự án nhỏ → xác định mục nào ở trên cần cho dự án đó → học đúng phần đó → làm → lặp lại với dự án lớn hơn. Hãy dùng file này như *bản đồ tra cứu* và tích `[x]` dần khi bạn đã tự code được từng mục.
