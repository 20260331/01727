# 修复项目安全与稳定性问题

> **Workspace:** d:\code\trae\20260408-GSB\01727\0408A

---

## User
请在当前的项目中修复下列问题，保持现有接口与功能不变，尽量小改动，不引入新依赖，不做与 bug 修复无关的功能增强。 
 1. JWT secret 与默认重置密码存在硬编码默认值。未显式配置时，token 可能被伪造、重置密码容易被猜测。 
 2. CORS 允许任意来源并携带凭据，存在跨站请求与数据泄露风险。 
 3. 管理员更新角色时没有校验 role 字符串，非法值会触发 500，影响操作稳定性。 
 4. JWT 解析到的 role 可能为空，仍会生成 ROLE_null 权限，带来不可预期的授权结果。 
 5. 管理员创建用户允许空密码，结果会回落到默认密码，形成弱口令账号。 
 6. 前端用户列表头像取首字母在空值时可能出现空白或异常提示，影响体验。

## Assistant
让我先了解一下项目结构，找到与这些安全问题相关的代码。

现在让我查看相关代码文件：


让我继续查看 UserService 和其他相关文件：


让我查看其他相关文件：



现在让我创建一个任务计划来修复这些问题：



让我先查看 application.yml 文件内容：



现在让我逐一修复问题。首先修复问题1：JWT secret 和默认密码的硬编码问题：

现在让我修改 JwtUtil.java 来校验 secret 不能为空：


现在让我修改 UserService.java 来校验默认密码不能为空：



现在让我更新任务列表并修复 CORS 配置问题：



现在修复 CORS 配置问题。当前配置允许任意来源并携带凭据，这会带来跨站请求伪造风险：


现在让我继续修复问题3 - 管理员更新角色时没有校验 role 字符串：


现在让我更新任务列表并修复问题4 - JWT role 为空问题：




现在修复问题4 - JWT role 为空问题：




现在修复问题5 - 管理员创建用户允许空密码问题：



让我也更新 UserService 中的 createUser 方法，去掉回退到默认密码的逻辑：



现在让我更新任务列表，修复最后一个前端问题 - 头像首字母空值：




现在让我查看 Admin 前端 Users.vue 文件，找到头像首字母显示的代码：





我看到问题了。虽然有可选链和 `||` 操作符，但是如果 nickname 和 username 首字母都是 undefined，Vue 会显示 "undefined" 字符串。让我修复这个问题：



让我也检查一下普通用户前端是否有类似的头像问题：




让我也检查 Admin 端的 Layout 头像：






现在让我更新任务列表并验证代码：



让我运行编译检查，确保代码修改没有问题：



Java 编译成功（exit code: 0）。所有 6 个问题都已修复。让我总结一下所做的修复：

## 修复总结

### 1. JWT secret 与默认重置密码硬编码默认值问题
- **修改文件**：`backend/src/main/resources/application.yml`
  - `jwt.secret` 从 `${JWT_SECRET:mySecretKey...}` 改为 `${JWT_SECRET:}` - 无默认值，空值报错
  - `app.default-password` 从 `123456` 改为 `${DEFAULT_PASSWORD:}` - 无默认值，空值报错
- **修改文件**：`JwtUtil.java` - 添加 `@PostConstruct` 校验 secret 不能为空
- **修改文件**：`UserService.java` - 添加 `@PostConstruct` 校验默认密码不能为空

### 2. CORS 允许任意来源并携带凭据问题
- **修改文件**：`SecurityConfig.java` - 将 `configuration.setAllowedOriginPatterns(List.of("*"))` 改为 `List.of("http://localhost:*", "http://127.0.0.1:*")`

### 3. 管理员更新角色非法值触发 500 问题
- **修改文件**：`UserService.java:150-156` - 添加 try-catch 捕获 `IllegalArgumentException`，友好提示错误信息

### 4. JWT role 为空导致 ROLE_null 授权问题
- **修改文件**：`JwtAuthenticationFilter.java:34-37` - role 为空时直接跳过授权，避免异常权限

### 5. 管理员创建用户允许空密码回落默认密码问题
- **修改文件**：`AdminCreateUserRequest.java` - password 字段添加 `@NotBlank` 校验
- **修改文件**：`UserService.java` - 移除默认密码回退逻辑，强制使用 request 中的密码

### 6. 前端用户头像首字母空值问题
- **修改文件**：`frontend-admin/src/views/Users.vue:20` - 确保 nickname 和 username 都为空时显示 `'U'`，避免显示 undefined 或空白

## User
头像首字母问题修改的不完整，昵称是纯空格话，charAt(0) 仍会渲染成空白头像

## Assistant
您说得对！让我完善这个修复，处理纯空格字符串的情况：



让我也检查并修复其他地方头像显示，保持一致性：




用户端的 Layout 也需要更新：





头像首字母问题已完善修复。更新内容：

**处理空白字符串场景：**
1. **`frontend-admin/src/views/Users.vue`** - 新增 `getFirstLetter` 辅助函数：
   - 对 `nickname` 和 `username` 都调用 `trim()` 去除前后空白
   - 纯空格的字符串 `.trim().charAt(0)` 会返回空字符串，触发 `||` 逻辑回退
   - 优先顺序：`trim后昵称首字母` → `trim后用户名首字母` → 默认 `'U'`

2. **`frontend-admin/src/views/Layout.vue`** 和 **`frontend-user/src/views/Layout.vue`**
   - 同样增加 `trim()` 调用
   - 补充用户名首字母作为备用选项
   - 极端空白情况仍 fallback 到 `'U'`

