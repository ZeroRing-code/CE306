# Docker Counter Lab — รายงานสรุปผล

- **ชื่อ–นามสกุล:** รัขพล เกตุเรืองโรจน์
- **รหัสนักศึกษา:** 67110082
- **รายวิชา:** CE306 โปรแกรมประยุกต์บนเว็บ

---

## ส่วนที่ 3: สร้าง Image

```text
[วางผล: docker build -t ce-counter:lab .  (บรรทัดท้าย ๆ)]
[วางผล: docker image inspect ce-counter:lab --format "{{json .Config.Cmd}}"]
```

Image คือแม่แบบของโปรแกรมที่ build จาก Dockerfile (มี Python, ไลบรารี redis และ app.py) ส่วน Container คือตัวที่รันจริงจาก Image นั้น Image เดียวสร้าง Container ได้หลายตัว

---

## Checkpoint 1: Compose และเครือข่าย (ส่วนที่ 4)

```text
[วางผล: docker compose ps]
```

```text
[วางผล: curl http://127.0.0.1:8080/]
[วางผล: curl http://127.0.0.1:8080/health]
[วางผล: docker compose exec redis redis-cli GET visits]
[วางผล: docker compose exec web python -c "import socket; print(socket.gethostbyname('redis'))"]
```

**เส้นทางการเชื่อมต่อ host:8080 → web:8000 → redis:6379**
เบราว์เซอร์หรือ curl บนเครื่อง Host เรียก `127.0.0.1:8080` Docker ส่งต่อพอร์ตนี้ (port mapping `127.0.0.1:8080:8000`) เข้าไปที่พอร์ต 8000 ของ Container `web` ซึ่ง app.py รอรับอยู่ จากนั้น web เชื่อมต่อ Redis ด้วยชื่อ service `redis` (REDIS_HOST=redis) ที่ DNS ภายในเครือข่ายของ Compose แปลงเป็น IP ของ Container redis แล้วคุยกันที่พอร์ต 6379 ภายในเครือข่าย จึงไม่ต้องเปิดพอร์ต 6379 ออกมาที่ Host

---

## Checkpoint 2: ข้อมูลคงอยู่และการเปลี่ยนค่า (ส่วนที่ 5)

### 5.1 ลบ Container แล้วสร้างใหม่

```text
[วางผล: GET visits ก่อน down  -> ค่า N]
[วางผล: docker compose down]
[วางผล: docker compose up -d]
[วางผล: GET visits หลัง up    -> ค่า N เท่าเดิม]
[วางผล: curl http://127.0.0.1:8080/  -> visits = N+1]
```

| จุดวัด | ค่า |
|---|---|
| N ก่อน `down` | [ใส่เลข] |
| N หลัง `up -d` | [ใส่เลข] |
| หลังเรียกเว็บอีกครั้ง (N+1) | [ใส่เลข] |

### 5.2 เปลี่ยน APP_LABEL เป็น "CE Docker"

```text
[วางผล: curl หลัง docker compose restart web   -> ยังเป็น "Docker Lab"]
[วางผล: curl หลัง docker compose up -d web     -> เป็น "CE Docker"]
```

**อธิบาย:** `restart` แค่เริ่ม Container ตัวเดิมใหม่ จึงยังใช้ environment ค่าเก่า ส่วน `up -d` เห็นว่า compose.yaml เปลี่ยน จึงสร้าง Container ใหม่ด้วยค่าใหม่ ตัวนับยังเดินต่อเพราะข้อมูลอยู่ใน Redis ไม่ได้อยู่ใน web

**Volume กับวงจรชีวิตของ Container:** Named Volume `counter-data` ถูกสร้างและจัดการแยกจาก Container Redis เขียนข้อมูลแบบ AOF ลง `/data` ซึ่งผูกอยู่กับ Volume นี้ เมื่อ `docker compose down` Container ถูกลบ แต่ Volume ยังอยู่ พอ `up -d` Container ใหม่ก็ mount Volume เดิมกลับมาและอ่านข้อมูลเดิมต่อได้ Volume จะหายก็ต่อเมื่อสั่งลบเอง เช่น `docker compose down -v`

---

## Assignment 1: Healthcheck ที่ไม่เพิ่มจำนวนการเข้าชม

**ไฟล์ที่แก้:** `compose.yaml` เพิ่มบล็อกนี้ใต้ service `web` (และ `web-b` ใน Assignment 2)

```yaml
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=2)"]
      interval: 5s
      timeout: 3s
      retries: 3
      start_period: 5s
```

ใช้ Python ที่มีอยู่ใน Image อยู่แล้ว ไม่ต้องติดตั้ง curl ถ้า `/health` ตอบ 200 คำสั่งจบปกติ (exit 0 = healthy) ถ้าเชื่อมต่อไม่ได้หรือได้ 503 `urlopen` จะ error และ exit ไม่เป็น 0 (unhealthy)

```text
[วางผล: docker compose ps  -> web แสดง (healthy)]
```

```text
[วางผล: GET visits:a ครั้งที่ 1]
(รอ 10 วินาทีขึ้นไปโดยไม่เปิดหน้าเว็บ)
[วางผล: GET visits:a ครั้งที่ 2  -> ต้องเท่าเดิม]
```

ค่าไม่เพิ่มเพราะ healthcheck เรียก `/health` ซึ่งทำแค่ `PING` Redis ไม่ได้เรียก `/` ที่สั่ง `INCR`

**ทำไมต้องใช้พอร์ต 8000 ไม่ใช่ 8080:** คำสั่ง healthcheck รันอยู่ภายใน Container `web` เอง `127.0.0.1` จึงหมายถึงตัว Container นั้น และแอปฟังอยู่ที่พอร์ต 8000 ส่วน 8080 เป็นพอร์ตฝั่งเครื่อง Host ที่ Docker map เข้ามา ภายใน Container ไม่มีอะไรรอรับที่พอร์ต 8080

---

## Assignment 2: แยกตัวนับ 2 กลุ่มบน Redis ตัวเดียวกัน

**app.py:** เพิ่ม `counter_key = os.getenv("COUNTER_KEY", "visits")` แล้วเปลี่ยน `store.incr("visits")` เป็น `store.incr(counter_key)`

**compose.yaml:**

| Service | พอร์ต Host | COUNTER_KEY | APP_LABEL |
|---|---|---|---|
| `web` (กลุ่ม A) | 127.0.0.1:8080 → 8000 | `visits:a` | CE Docker - Group A |
| `web-b` (กลุ่ม B) | 127.0.0.1:8081 → 8000 | `visits:b` | CE Docker - Group B |

ทั้งสอง service ใช้ Image `ce-counter:lab` เดียวกัน, ใช้ `redis` ตัวเดียวกัน, ใส่ healthcheck เหมือนกัน และไม่ตั้ง `container_name` จึงไม่ชนกัน พอร์ตภายในเป็น 8000 เหมือนกันได้เพราะอยู่คนละ Container

```text
[วางผล: docker compose up -d --build]
[วางผล: docker compose ps  -> web และ web-b (healthy)]
```

### ทดสอบ 1: เรียกกลุ่ม A แล้วกลุ่ม B ไม่เปลี่ยน

```text
[วางผล: GET visits:a และ GET visits:b ก่อน]
[วางผล: curl http://127.0.0.1:8080/ x3]
[วางผล: GET visits:a และ GET visits:b หลัง  -> a เพิ่ม 3, b เท่าเดิม]
```

### ทดสอบ 2: down แล้ว up ข้อมูลยังอยู่

```text
[วางผล: docker compose down]
[วางผล: docker compose up -d]
[วางผล: GET visits:a และ GET visits:b ก่อนเปิดเว็บ  -> เท่าก่อน down]
```

**สรุป:** แต่ละกลุ่มใช้คีย์คนละชื่อใน Redis เดียวกัน `INCR visits:a` จึงไม่กระทบ `visits:b` และเพราะทั้งสองคีย์เก็บอยู่ใน Named Volume `counter-data` เดิม ค่าของทั้งสองกลุ่มจึงไม่หายหลัง `down` / `up -d`
