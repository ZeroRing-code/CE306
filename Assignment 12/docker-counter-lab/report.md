# Docker Counter Lab — รายงานสรุปผล

- **ชื่อ–นามสกุล:** รัขพล เกตุเรืองโรจน์
- **รหัสนักศึกษา:** 67110082
- **รายวิชา:** CE306 โปรแกรมประยุกต์บนเว็บ

---

## ส่วนที่ 3: สร้าง Image

```text
$ docker build -t ce-counter:lab .
...
#8 [4/5] RUN pip install --no-cache-dir -r requirements.txt
#8 2.393 Successfully installed redis-5.2.1
#8 DONE 2.6s
#9 [5/5] COPY app.py .
#9 DONE 0.0s
#10 exporting to image
#10 naming to docker.io/library/ce-counter:lab done
#10 DONE 1.2s

$ docker image inspect ce-counter:lab --format "{{json .Config.Cmd}}"
["python","-u","app.py"]
```

Image คือแม่แบบของโปรแกรมที่ build จาก Dockerfile (มี Python, ไลบรารี redis และ app.py) ส่วน Container คือตัวที่รันจริงจาก Image นั้น Image เดียวสร้าง Container ได้หลายตัว

---

## Checkpoint 1: Compose และเครือข่าย (ส่วนที่ 4)

```text
$ docker compose ps
NAME                         IMAGE              COMMAND                  SERVICE   CREATED         STATUS                   PORTS
docker-counter-lab-redis-1   redis:7.4-alpine   "docker-entrypoint.s…"   redis     7 seconds ago   Up 7 seconds (healthy)   6379/tcp
docker-counter-lab-web-1     ce-counter:lab     "python -u app.py"       web       7 seconds ago   Up 3 seconds             127.0.0.1:8080->8000/tcp
```

```text
$ curl http://127.0.0.1:8080/
{"app": "Docker Lab", "visits": 1}

$ curl http://127.0.0.1:8080/health
{"status": "ok"}

$ docker compose exec redis redis-cli GET visits
"1"

$ docker compose exec web python -c "import socket; print(socket.gethostbyname('redis'))"
172.18.0.2
```

**เส้นทางการเชื่อมต่อ host:8080 → web:8000 → redis:6379**
เบราว์เซอร์หรือ curl บนเครื่อง Host เรียก `127.0.0.1:8080` Docker ส่งต่อพอร์ตนี้ (port mapping `127.0.0.1:8080:8000`) เข้าไปที่พอร์ต 8000 ของ Container `web` ซึ่ง app.py รอรับอยู่ จากนั้น web เชื่อมต่อ Redis ด้วยชื่อ service `redis` (REDIS_HOST=redis) ที่ DNS ภายในเครือข่ายของ Compose แปลงเป็น IP ของ Container redis แล้วคุยกันที่พอร์ต 6379 ภายในเครือข่าย จึงไม่ต้องเปิดพอร์ต 6379 ออกมาที่ Host

---

## Checkpoint 2: ข้อมูลคงอยู่และการเปลี่ยนค่า (ส่วนที่ 5)

### 5.1 ลบ Container แล้วสร้างใหม่

```text
$ docker compose exec redis redis-cli GET visits
"4"

$ docker compose down
 Container docker-counter-lab-web-1 Stopped
 Container docker-counter-lab-web-1 Removed
 Container docker-counter-lab-redis-1 Stopped
 Container docker-counter-lab-redis-1 Removed
 Network docker-counter-lab_default Removed

$ docker compose up -d
 Network docker-counter-lab_default Created
 Container docker-counter-lab-redis-1 Created
 Container docker-counter-lab-web-1 Created
 Container docker-counter-lab-redis-1 Started
 Container docker-counter-lab-redis-1 Healthy
 Container docker-counter-lab-web-1 Started

$ docker compose exec redis redis-cli GET visits
"4"

$ curl http://127.0.0.1:8080/
{"app": "Docker Lab", "visits": 5}
```

| จุดวัด | ค่า |
|---|---|
| N ก่อน `down` | 4 |
| N หลัง `up -d` | 4 |
| หลังเรียกเว็บอีกครั้ง (N+1) | 5 |

### 5.2 เปลี่ยน APP_LABEL เป็น "CE Docker"

```text
$ docker compose restart web
 Container docker-counter-lab-web-1 Restarting
 Container docker-counter-lab-web-1 Started

$ curl http://127.0.0.1:8080/
{"app": "Docker Lab", "visits": 6}

$ docker compose up -d web
 Container docker-counter-lab-redis-1 Running
 Container docker-counter-lab-web-1 Recreate
 Container docker-counter-lab-web-1 Recreated
 Container docker-counter-lab-web-1 Started

$ curl http://127.0.0.1:8080/
{"app": "CE Docker", "visits": 7}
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
$ docker compose ps
NAME                         IMAGE              COMMAND                  SERVICE   CREATED          STATUS                    PORTS
docker-counter-lab-redis-1   redis:7.4-alpine   "docker-entrypoint.s…"   redis     55 seconds ago   Up 54 seconds (healthy)   6379/tcp
docker-counter-lab-web-1     ce-counter:lab     "python -u app.py"       web       13 seconds ago   Up 9 seconds (healthy)    127.0.0.1:8080->8000/tcp
docker-counter-lab-web-b-1   ce-counter:lab     "python -u app.py"       web-b     13 seconds ago   Up 9 seconds (healthy)    127.0.0.1:8081->8000/tcp
```

```text
$ docker compose exec redis redis-cli GET visits:a
"4"
(รอ 15 วินาทีโดยไม่เปิดหน้าเว็บ — ช่วงนี้ healthcheck รันทุก 5 วินาที)
$ docker compose exec redis redis-cli GET visits:a
"4"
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
$ docker compose up -d --build
 Image ce-counter:lab Built
 Container docker-counter-lab-redis-1 Running
 Container docker-counter-lab-web-b-1 Created
 Container docker-counter-lab-web-1 Recreated
 Container docker-counter-lab-redis-1 Healthy
 Container docker-counter-lab-web-b-1 Started
 Container docker-counter-lab-web-1 Started

$ docker compose ps
NAME                         IMAGE              COMMAND                  SERVICE   CREATED          STATUS                    PORTS
docker-counter-lab-redis-1   redis:7.4-alpine   "docker-entrypoint.s…"   redis     55 seconds ago   Up 54 seconds (healthy)   6379/tcp
docker-counter-lab-web-1     ce-counter:lab     "python -u app.py"       web       13 seconds ago   Up 9 seconds (healthy)    127.0.0.1:8080->8000/tcp
docker-counter-lab-web-b-1   ce-counter:lab     "python -u app.py"       web-b     13 seconds ago   Up 9 seconds (healthy)    127.0.0.1:8081->8000/tcp
```

### ทดสอบ 1: เรียกกลุ่ม A แล้วกลุ่ม B ไม่เปลี่ยน

```text
$ curl http://127.0.0.1:8081/
{"app": "CE Docker - Group B", "visits": 1}

$ docker compose exec redis redis-cli GET visits:a
(nil)
$ docker compose exec redis redis-cli GET visits:b
"1"

$ curl http://127.0.0.1:8080/
{"app": "CE Docker - Group A", "visits": 1}
$ curl http://127.0.0.1:8080/
{"app": "CE Docker - Group A", "visits": 2}
$ curl http://127.0.0.1:8080/
{"app": "CE Docker - Group A", "visits": 3}

$ docker compose exec redis redis-cli GET visits:a
"3"
$ docker compose exec redis redis-cli GET visits:b
"1"
```

`visits:a` เพิ่มจาก 0 (ยังไม่มีคีย์) เป็น 3 ส่วน `visits:b` ยังเป็น 1 เท่าเดิม

### ทดสอบ 2: down แล้ว up ข้อมูลยังอยู่

```text
$ docker compose down
 Container docker-counter-lab-web-b-1 Removed
 Container docker-counter-lab-web-1 Removed
 Container docker-counter-lab-redis-1 Removed
 Network docker-counter-lab_default Removed

$ docker compose up -d
 Network docker-counter-lab_default Created
 Container docker-counter-lab-redis-1 Started
 Container docker-counter-lab-redis-1 Healthy
 Container docker-counter-lab-web-1 Started
 Container docker-counter-lab-web-b-1 Started

$ docker compose exec redis redis-cli GET visits:a
"3"
$ docker compose exec redis redis-cli GET visits:b
"1"

$ curl http://127.0.0.1:8080/
{"app": "CE Docker - Group A", "visits": 4}
$ curl http://127.0.0.1:8081/
{"app": "CE Docker - Group B", "visits": 2}
```

**สรุป:** แต่ละกลุ่มใช้คีย์คนละชื่อใน Redis เดียวกัน `INCR visits:a` จึงไม่กระทบ `visits:b` และเพราะทั้งสองคีย์เก็บอยู่ใน Named Volume `counter-data` เดิม ค่าของทั้งสองกลุ่มจึงไม่หายหลัง `down` / `up -d`
