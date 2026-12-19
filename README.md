# Spring Boot × Keycloak 單一登入（SSO）

用 **Keycloak** 做統一的身分驗證中心，**Spring Boot 3** 的 API 只要驗證 Keycloak 簽發的 JWT，就能知道「是誰在呼叫」。Keycloak 也可以串接公司既有的 **LDAP／AD** 帳號，使用者不用另外註冊。

適合的情境：公司內部有好幾套系統，想讓員工用同一組帳號登入，而且不想每套系統都自己寫一次登入功能。

## 架構

```
使用者 ──① 帳號密碼──► Keycloak ──② 驗證帳號──► OpenLDAP（公司帳號）
   │                     │
   │◄──── ③ JWT ─────────┘
   │
   └── ④ Bearer JWT ──► Spring Boot API（port 8085）
                         用 Keycloak 公開的金鑰驗證簽章，不需要每次回頭問 Keycloak
```

`docker-compose.yml` 會啟動：

| 服務 | 網址 | 用途 |
| --- | --- | --- |
| Keycloak 24 | http://localhost:8080 | 身分驗證中心（管理帳密 admin／admin） |
| PostgreSQL 15 | localhost:5432 | Keycloak 的資料庫 |
| OpenLDAP | localhost:389 | 模擬公司的 LDAP 帳號目錄 |
| phpLDAPadmin | http://localhost:8081 | LDAP 的管理介面 |
| pgAdmin | http://localhost:8082 | PostgreSQL 的管理介面 |

> 以上帳密都是本機開發用的預設值，正式環境請務必更換。

## API

| 端點 | 驗證 | 回傳 |
| --- | --- | --- |
| `GET /public/hello` | 不需要 | `Hello from Public API!` |
| `GET /secure/hello` | Bearer JWT | `Hello, <Keycloak 使用者名稱>!` |

安全設定在 `SecurityConfig.java`：`/public/**` 開放，其他路徑都要驗證；使用 Spring Security 原生的 OAuth2 Resource Server，不依賴已經停止維護的 Keycloak Adapter。

## 執行

需要 JDK 17、Maven、Docker。

```bash
# 1. 啟動 Keycloak 與相關服務
docker compose up -d

# 2. 到 http://localhost:8080 登入管理介面，建立：
#    - Realm：myrealm
#    - Client：demo-client（開啟 Direct access grants）
#    - User：例如 alice，並設定密碼
#    （或在 User federation 加入 LDAP，直接使用 LDAP 裡的帳號）

# 3. 啟動 API
./mvnw spring-boot:run

# 4. 取得 token 並呼叫受保護的 API
TOKEN=$(curl -s -X POST http://localhost:8080/realms/myrealm/protocol/openid-connect/token \
  -d grant_type=password -d client_id=demo-client -d username=alice -d password=<密碼> \
  | jq -r .access_token)

curl http://localhost:8085/public/hello
curl -H "Authorization: Bearer $TOKEN" http://localhost:8085/secure/hello   # Hello, alice!
```

## 技術

Spring Boot 3.5、Spring Security OAuth2 Resource Server、Keycloak 24、OpenLDAP、PostgreSQL、Docker Compose

## 作者

朱偉誌（阿偉）｜資深 Java 全端工程師，專做製造業與零售業的企業系統：ERP 報表、PLM 整合、流程自動化。

- GitHub：[@aweit-zhu](https://github.com/aweit-zhu)
- 技術部落格：https://aweit-zhu.github.io
