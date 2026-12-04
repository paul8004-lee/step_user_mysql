# FastAPI + MySQL 회원 관리 — 공부 정리

SQLAlchemy 없이 **PyMySQL**로 MySQL에 SQL을 직접 실행하면서 회원가입 / 조회 / 비밀번호 수정 / 회원 탈퇴를 만들어 본 내용을 정리했습니다.
처음에는 `main.py` 한 파일로 만들고(**v1**), 그다음 역할별 파일로 나눈 실무형 구조(**v2**)로 옮겼습니다.

```
step_user_mysql/
├── 회원관리_MySQL_수업교안.md   ← 수업 교안
├── sql/schema.sql               ← DB·테이블 생성 + 확인용 SQL
├── postman/                     ← Postman 컬렉션
└── student/
    ├── v1/  main.py 한 파일 + templates/
    └── v2/  main.py + app/(config, database, schemas, security, crud, services, routers) + templates/
```

---

## 1. 만든 기능

| 기능          | JSON API (Postman)                  | HTML 화면 (브라우저)             |
| ------------- | ----------------------------------- | -------------------------------- |
| 회원가입      | `POST /api/users`                   | `GET /signup` → `POST /signup`   |
| 목록 조회     | `GET /api/users`                    | `GET /`                          |
| 상세 조회     | `GET /api/users/{user_id}`          | `GET /users/{user_id}`           |
| 비밀번호 수정 | `PUT /api/users/{user_id}/password` | `POST /users/{user_id}/password` |
| 회원 탈퇴     | `DELETE /api/users/{user_id}`       | `POST /users/{user_id}/delete`   |

| 상황                         | 상태 코드 |
| ---------------------------- | --------- |
| 이름·휴대폰·비밀번호 형식 오류 | 422       |
| 같은 휴대폰 번호로 다시 가입  | 409       |
| 수정·탈퇴 시 비밀번호 불일치  | 401       |
| 새 비밀번호 = 현재 비밀번호   | 400       |
| 없는 회원                     | 404       |

---

## 2. 테이블 설계

```sql
CREATE TABLE IF NOT EXISTS user (
    id         INT AUTO_INCREMENT PRIMARY KEY,
    name       VARCHAR(50)  NOT NULL,
    phone      VARCHAR(13)  NOT NULL UNIQUE,
    password   VARCHAR(255) NOT NULL,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

- `phone UNIQUE` → 같은 번호를 넣으면 DB가 `IntegrityError`를 냄 → 이걸 잡아서 **409 중복 가입** 처리
- `password VARCHAR(255)` → 평문이 아니라 bcrypt 해시(60자)를 저장
- `updated_at ... ON UPDATE` → UPDATE가 일어나면 자동으로 현재 시각으로 바뀜 → 비밀번호 수정 확인에 사용
- `utf8mb4` → 한글·이모지 저장
- 서버 시작 시 `lifespan`에서 `init_db()`를 실행해 DB와 테이블을 자동 생성
  (DB가 아직 없을 때는 `database` 없이 접속해서 `CREATE DATABASE`부터 실행)

---

## 3. PyMySQL 기본

```python
conn = pymysql.connect(
    host="127.0.0.1", port=3306, user="root", password="...",
    database="fastapi_db", charset="utf8mb4",
    cursorclass=pymysql.cursors.DictCursor,
)
with conn:
    with conn.cursor() as cur:
        cur.execute("SELECT id, name FROM user WHERE id = %s", (1,))
        row = cur.fetchone()
```

| 메서드                     | 의미                                     |
| -------------------------- | ---------------------------------------- |
| `cur.execute(sql, 값튜플)` | SQL 실행                                 |
| `cur.fetchone()`           | 1행 (없으면 None)                        |
| `cur.fetchall()`           | 전체 (리스트)                            |
| `cur.lastrowid`            | 방금 INSERT한 행의 id                    |
| `conn.commit()`            | INSERT/UPDATE/DELETE를 DB에 확정         |
| `conn.rollback()`          | 확정 전 작업 취소                        |

알게 된 점
- **commit을 빼먹으면** 에러 없이 실행되지만 DB에 저장되지 않는다.
- **DictCursor를 빼면** 결과가 튜플로 나와서 `row["name"]`을 쓸 수 없다.
- `**DB_CONFIG`처럼 `**`를 쓰면 딕셔너리를 `키=값` 인자로 풀어서 넘길 수 있다.

### SQL 인젝션 방지

```python
cur.execute(f"SELECT * FROM user WHERE phone = '{phone}'")    # ❌ ' OR '1'='1 → 전체 조회됨
cur.execute("SELECT * FROM user WHERE phone = %s", (phone,))  # ✅
```

- 값은 항상 `%s` 자리표시자 + 튜플로 따로 전달 (숫자여도 `%s`)
- 값이 1개면 `(user_id,)`처럼 **쉼표 필수** — `(user_id)`는 그냥 숫자

---

## 4. 입력 검증 — Pydantic + 정규표현식

```python
PHONE_PATTERN = r"^010-\d{4}-\d{4}$"

class UserCreate(BaseModel):
    name: str = Field(..., min_length=1, max_length=50)
    phone: str = Field(..., pattern=PHONE_PATTERN)
    password: str = Field(..., min_length=8, max_length=20)

class UserOut(BaseModel):
    id: int
    name: str
    phone: str
    created_at: datetime
```

- `^`/`$`는 문자열의 시작/끝, `\d{4}`는 숫자 4개 → `010-1234-5678`만 통과
- 서버(Pydantic)와 브라우저(`<input pattern>`) **이중 검증**. Postman은 브라우저를 거치지 않으니 서버 검증이 꼭 필요하다.
- `response_model=UserOut`에는 password 필드가 없어서 **응답에서 비밀번호가 자동으로 빠진다.**

---

## 5. 비밀번호 — bcrypt

```python
hashed = bcrypt.hashpw(plain.encode("utf-8"), bcrypt.gensalt()).decode("utf-8")
bcrypt.checkpw(plain.encode("utf-8"), hashed.encode("utf-8"))   # True / False
```

- 해시는 되돌릴 수 없어서 DB가 유출돼도 원래 비밀번호를 모른다.
- `gensalt()`가 무작위 salt를 섞어서 같은 비밀번호도 해시가 매번 다르다 → 그래서 비교는 다시 해시하는 게 아니라 `checkpw`로 한다.
- bcrypt는 `bytes`를 다루므로 `encode`/`decode`가 필요하다.
- 72바이트를 넘으면 에러 → 비밀번호를 최대 20자로 제한.

---

## 6. 업무 규칙

```python
def signup(data):
    try:
        return create_user(data.name, data.phone, hash_password(data.password))
    except pymysql.err.IntegrityError:
        raise HTTPException(409, "이미 가입된 휴대폰 번호입니다.")

def check_password(user_id, password):
    hashed = get_password_hash(user_id)
    if hashed is None:
        raise HTTPException(404, "회원을 찾을 수 없습니다.")
    if not verify_password(password, hashed):
        raise HTTPException(401, "비밀번호가 일치하지 않습니다.")
```

- 비밀번호 수정·탈퇴 전에는 항상 `check_password`로 **본인 확인**
- 같은 규칙 함수를 JSON API와 HTML 화면이 **함께 사용**

---

## 7. HTML 화면 (Jinja2 + Form)

- HTML `<form>`은 **GET/POST만** 보낼 수 있다 → 수정·삭제도 POST + 별도 주소(`/password`, `/delete`)
- 폼 데이터는 `Form(...)`으로 받는다 (`python-multipart` 필요). input의 `name` = 함수 매개변수 이름
- 처리 성공 후 `RedirectResponse(url, status_code=303)` → **PRG 패턴** (새로고침해도 중복 전송 안 됨)
- 화면에서는 `UserCreate(...)`를 직접 만들어 `ValidationError`를 잡고, 한글 에러 메시지와 함께 폼을 다시 보여준다 (입력값은 유지, 비밀번호는 제외)
- 404는 그대로 `raise`, 400/401/409는 같은 화면에 에러 메시지로 표시

---

## 8. v1 → v2 실무형 구조

| v1 STEP             | v2 파일                              |
| ------------------- | ------------------------------------ |
| DB 접속 정보        | `config.py` + `database.py`          |
| 테이블 생성         | `database.py` + `main.py` (lifespan) |
| bcrypt              | `security.py`                        |
| Pydantic 모델       | `schemas.py`                         |
| DB 함수 (SQL)       | `crud.py`                            |
| 업무 로직           | `services.py`                        |
| JSON API            | `routers/api_users.py`               |
| HTML 화면           | `routers/pages.py`                   |

### ① 설정 분리 — 환경변수

```python
DB_PASSWORD = os.getenv("DB_PASSWORD", "기본값")
```

비밀번호 같은 설정을 코드와 분리. PowerShell에서 `$env:DB_PASSWORD="..."`로 바꿀 수 있다.

### ② 의존성 주입 — `get_db` + `Depends`

```python
def get_db():
    conn = get_connection()
    try:
        yield conn
    finally:
        conn.close()

@router.get("")
def api_get_users(conn=Depends(get_db)):
    return crud.get_users(conn)
```

- v1은 DB 함수마다 연결을 열고 닫았지만, v2는 **요청 1번에 연결 1개**를 FastAPI가 넣어 주고 응답이 끝나면 닫아 준다.
- `return`이 아니라 `yield` → 응답 후 `finally`가 실행된다.
- `crud` 함수는 `conn`을 매개변수로 받아 **쓰기만** 하고 닫지 않는다.
- 하나의 연결을 계속 쓰므로 중복 가입(IntegrityError) 시 `conn.rollback()`으로 연결 상태를 되돌린다.

### ③ APIRouter — 경로를 파일별로 나누기

```python
router = APIRouter(prefix="/api/users", tags=["회원 API"])

@router.post("", response_model=UserOut, status_code=201, summary="회원가입")
def api_signup(user: UserCreate, conn=Depends(get_db)): ...

# main.py
app.include_router(api_users.router)
app.include_router(pages.router)
```

- `prefix`: 모든 경로 앞에 자동으로 붙음 (`@router.post("")` → `POST /api/users`)
- `tags` / `summary`: `/docs`에서 그룹 이름과 한글 제목으로 표시
- `APIRouter(include_in_schema=False)`: 화면용 경로는 `/docs`에서 숨김
- v1과 같은 Postman 컬렉션·브라우저 테스트로 **결과가 똑같이 나와야** 한다.

---

## 9. 실행과 확인

```powershell
pip install -r student/v2/requirements.txt
cd student/v2          # main.py가 있는 폴더에서 실행해야 app, templates를 찾음
uvicorn main:app --reload
```

- 화면: http://127.0.0.1:8000/ , API 문서: http://127.0.0.1:8000/docs
- Postman: `postman/회원관리_API.postman_collection.json` Import 후 순서대로 실행
- MySQL: `SELECT * FROM user;` / 비밀번호 수정 후 `updated_at` 변경 / 탈퇴 후 `COUNT(*) = 0` 확인

---

## 10. 자주 만난 에러

| 에러                                               | 원인                     | 해결                                 |
| -------------------------------------------------- | ------------------------ | ------------------------------------ |
| `(1045, "Access denied ...")`                      | DB 비밀번호 틀림         | 접속 정보 확인                       |
| `(2003, "Can't connect to MySQL server")`          | MySQL 서버 꺼짐          | 서비스에서 MySQL80 시작              |
| `'cryptography' package is required ...`           | MySQL 8 인증 방식        | `pip install cryptography`           |
| `(1049, "Unknown database 'fastapi_db'")`          | DB 없음                  | `init_db()` 또는 `schema.sql` 실행   |
| `Form data requires "python-multipart"`            | 폼 처리 패키지 없음      | `pip install python-multipart`       |
| `TemplateNotFound` / `No module named 'app'`       | 실행 위치                | main.py가 있는 폴더에서 실행         |
| 가입 성공인데 DB가 비어 있음                       | `commit()` 누락          | INSERT 후 `conn.commit()`            |
| `tuple indices must be integers ..., not str`      | DictCursor 누락          | `cursorclass=DictCursor`             |
| `password cannot be longer than 72 bytes`          | bcrypt 길이 제한         | 비밀번호 최대 20자                   |

---

## 11. 한 줄 정리

| 개념            | 핵심                                                                       |
| --------------- | -------------------------------------------------------------------------- |
| PyMySQL         | `connect` → `cursor` → `execute(sql, 값)` → `fetchone/fetchall` → `commit` |
| SQL 인젝션 방지 | 값은 항상 `%s` + 튜플                                                      |
| 입력 검증       | Pydantic `Field` + 정규표현식, 서버·브라우저 이중 검증                     |
| 비밀번호        | `hashpw`로 저장, `checkpw`로 비교, 응답에서는 `response_model`로 숨김      |
| 중복 가입       | DB UNIQUE + IntegrityError → 409                                           |
| 본인 확인       | 수정·탈퇴 전 비밀번호 확인 → 401                                           |
| HTML 폼         | GET/POST만 → 처리 후 303 리디렉션(PRG)                                     |
| v2 구조         | config / database(get_db) / schemas / security / crud / services / routers |
