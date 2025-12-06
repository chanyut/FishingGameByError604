## Summary (สรุป)

- เกมมีระบบการตกปลาและ inventory ทำงานได้เป็นรูปเป็นร่าง แต่มีจุดที่อาจ runtime errors และข้อบกพร่องใน logic บางจุดที่ควรแก้

## Code Quality Review

- Issue: `NullReferenceException` ให้ระวังการเรียกเมทอดบนค่าที่อาจเป็น `null` ตัวอย่างเช่น

  - Location: `Assets/Scripts/FishingSystem.cs` (method `StartMiniGameFromPending()`)
  - Snippet:

  ```csharp
  Camera overlayCam = GameObject.Find("MiniGameCamera").GetComponent<Camera>();
  activeMiniGame = Instantiate(fishMiniGamePrefab);
  ```

  - หากไม่มี GameObject ชื่อ `MiniGameCamera` จะเกิด NullReferenceException เมื่อเรียก `GetComponent<Camera>()`.
  - Recommendation: ถ้าไม่มั่นใจควรตรวจสอบว่า `GameObject.Find` คืนค่าไม่เป็น `null` ก่อนเรียก `GetComponent` หรือใช้ `Camera.main`/reference จาก inspector แทน หรือใช้ Assertion ก็ได้

- Issue: การลบของออกจาก `List` ภายใน `foreach` ⇒ `InvalidOperationException`

  - Location: `Assets/Scripts/Inventory.cs` (method `ConsumeBait()`)
  - Snippet:

  ```csharp
  foreach (var i in items)
  {
      if (i is BaitItem baitItem && baitItem.data == baitData)
      {
          baitItem.amount--;
          if (baitItem.amount <= 0)
          {
              items.Remove(baitItem);
          }
          return;
      }
  }
  ```

  - Issue: การเรียก `items.Remove(...)` ภายใน `foreach` จะทำให้เกิด `InvalidOperationException` (modifying collection during enumeration). อันนี้ค่อนข้างเป็นไปได้ว่าอาจจะทำให้เกิด Bug 100% เลยนะครับ
  - Recommendation: ใช้ `for` loop ถอยหลัง (`for (int i = items.Count-1; i >= 0; i--)`) หรือเก็บรายการที่ต้องลบไว้แล้วลบทีหลัง

- Issue: ไม่ตรวจสอบค่า `Collider2D` ก่อนเรียก `GetComponent` ในการเช็คการ interact

  - Location: `Assets/Scripts/Player.cs` (method `TryInterract()`)
  - Snippet:

  ```csharp
  Collider2D hit = Physics2D.OverlapCircle(transform.position, interactRange, interlactLayer);
  IInteractable interactable = hit.GetComponent<IInteractable>();
  ```

  - Issue: ถ้าไม่มี collider ภายในระยะ จะได้ `hit == null` นะครับ และ `hit.GetComponent` จะ throw NullReferenceException อันนี้น่าจะต้องเพิ่มการ test ให้ครบทุก case ดูครับ
  - Recommendation: ตรวจสอบ `if (hit != null)` ก่อนเรียก `GetComponent` หรือใช้ `Physics2D.OverlapCircleAll` แล้วเลือกตัวที่ต้องการ

- Issue: การสมัคร event `SceneManager.sceneLoaded += OnsceneLoaded;` แต่ไม่ยกเลิกการสมัครเมื่อ `GameManager` ถูกทำลาย

  - Location: `Assets/Scripts/GameManager.cs` (method `Awake()`)
  - Snippet:

  ```csharp
  SceneManager.sceneLoaded += OnsceneLoaded;
  ```

  - Issue: ผมเห็นว่าตอนเขียน Singleton จะมีการ register sceneLoaded event ตลอด ไม่ว่าจะมี instance อยู่แล้วหรือไม่ หากมีการสร้าง/ทำลายหลายครั้ง อาจเกิดการเรียกซ้ำหรือ memory leak รวมถึงเป็นการ break design pattern แบบ singleton ด้วย
  - Recommendation: ยกเลิกใน `OnDestroy()` ด้วย `SceneManager.sceneLoaded -= OnsceneLoaded;`

- Issue: ปัญหาการกำหนดตัวแปรซ้ำ/โอเวอร์ไรด์ค่าโดยไม่ตั้งใจ
  - Location: `Assets/Scripts/FishMiniGame.cs` (method `ApplyDifficulty()`)
  - Snippet:
  ```csharp
  hookPower = baseHookPower * weightPullFactor;
  ...
  hookPower = baseHookPower;
  ```
  - Issue: ค่า `hookPower` ถูกคำนวนแล้วถูกรีเซ็ตทับ ทำให้การปรับ difficulty จากน้ำหนักปลาหายไป ซึ่งมีโอกาสทำให้ logic การคำนวนผิดนะครับ
  - Recommendation: ตรวจสอบลำดับการกำหนดค่าและตัดการกำหนดค่าที่ไม่จำเป็น หรืารวมคำนวณให้ชัดเจน

## Data Structure Analysis (การวิเคราะห์การใช้ Data Structures)

- Usage: `List<Item>` in `Assets/Scripts/Inventory.cs`

  - Assessment: เหมาะสมสำหรับการเก็บรายการ inventory และการเรียงลำดับ/แสดง แต่มีการลบ/อัปเดตบ่อยจึงต้องระมัดระวัง (ลบใน foreach เป็นปัญหา)

- Usage: `Dictionary<FishData, float>` in `Assets/Scripts/FishingSystem.cs` (weighted random)

  - Assessment: การใช้ `Dictionary` เพื่อเก็บ weight ในการคำนวณ weighted random เป็นวิธีที่ชัดเจนและเหมาะสม
