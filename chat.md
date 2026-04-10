# 修复项目安全与稳定性问题

> **Workspace:** d:\code\trae\20260408-GSB\01727\Kimi-K2.5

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
现在我已经了解了项目的结构和存在的问题。让我开始修复这些问题。

现在我开始修复这些问题：

### 1. 修复 JWT secret 与默认重置密码硬编码问题

### 2. 修复 CORS 允许任意来源并携带凭据的安全问题

### 3. 修复管理员更新角色时没有校验 role 字符串的问题

### 4. 修复 JWT 解析到的 role 可能为空，仍会生成 ROLE_null 权限的问题

### 5. 修复管理员创建用户允许空密码的问题

### 6. 修复前端用户列表头像取首字母在空值时可能出现空白或异常提示的问题

所有问题已修复完成。以下是修复内容的总结：

## 修复总结

### 1. JWT secret 与默认重置密码硬编码问题
- **文件**: [application.yml](file:///d:/code/trae/20260408-GSB/01727/Kimi-K2.5/backend/src/main/resources/application.yml#L19-L24)
  - 将 `jwt.secret` 默认值改为空，必须通过 `JWT_SECRET` 环境变量配置
  - 将 `app.default-password` 改为通过 `DEFAULT_RESET_PASSWORD` 环境变量配置
- **文件**: [JwtUtil.java](file:///d:/code/trae/20260408-GSB/01727/Kimi-K2.5/backend/src/main/java/com/usermanagement/security/JwtUtil.java#L22-L28)
  - 添加 `@PostConstruct` 校验，启动时如果 JWT secret 未配置则抛出异常
- **文件**: [UserService.java](file:///d:/code/trae/20260408-GSB/01727/Kimi-K2.5/backend/src/main/java/com/usermanagement/service/UserService.java#L28-L34)
  - 添加 `@PostConstruct` 校验，启动时如果默认重置密码未配置则抛出异常

### 2. CORS 允许任意来源并携带凭据的安全问题
- **文件**: [SecurityConfig.java](file:///d:/code/trae/20260408-GSB/01727/Kimi-K2.5/backend/src/main/java/com/usermanagement/config/SecurityConfig.java#L34-L66)
  - 将 `setAllowedOriginPatterns(*)` 改为 `setAllowedOrigins`，只允许配置的特定来源
  - 默认允许 `http://localhost:5173,http://localhost:5174`，可通过 `CORS_ALLOWED_ORIGINS` 环境变量配置
  - 限制允许的请求头为 `Authorization`, `Content-Type`, `X-Requested-With`

### 3. 管理员更新角色时未校验 role 字符串的问题
- **文件**: [UserService.java](file:///d:/code/trae/20260408-GSB/01727/Kimi-K2.5/backend/src/main/java/com/usermanagement/service/UserService.java#L158-L166)
  - 添加 try-catch 捕获 `IllegalArgumentException`，返回友好的错误提示"无效的角色值，只允许 USER 或 ADMIN"

### 4. JWT 解析 role 为空时生成 ROLE_null 的问题
- **文件**: [JwtAuthenticationFilter.java](file:///d:/code/trae/20260408-GSB/01727/Kimi-K2.5/backend/src/main/java/com/usermanagement/security/JwtAuthenticationFilter.java#L30-L40)
  - 添加校验：如果 role 为 null 或空字符串，直接放行请求但不设置认证信息，避免生成 `ROLE_null` 权限

### 5. 管理员创建用户允许空密码的问题
- **文件**: [AdminCreateUserRequest.java](file:///d:/code/trae/20260408-GSB/01727/Kimi-K2.5/backend/src/main/java/com/usermanagement/dto/AdminCreateUserRequest.java#L13-L14)
  - 添加 `@NotBlank` 注解，强制要求密码不能为空
- **文件**: [UserService.java](file:///d:/code/trae/20260408-GSB/01727/Kimi-K2.5/backend/src/main/java/com/usermanagement/service/UserService.java#L132-L135)
  - 移除密码为 null 时使用默认密码的兜底逻辑

### 6. 前端用户列表头像取首字母空值异常问题
- **文件**: [Users.vue](file:///d:/code/trae/20260408-GSB/01727/Kimi-K2.5/frontend-admin/src/views/Users.vue#L19-L21)
  - 添加兜底逻辑：如果 nickname 和 username 都为空，显示 "?"
  - 使用 `toUpperCase()` 确保首字母大写

## User
SecurityConfig 中陪葬的 cors 端口有误，应该时 8081 和 8082， 另外如果昵称是纯空格，仍然会显示空白头像

## Assistant
已完成修复：

## 修复内容

### 1. CORS 默认端口修正
- **文件**: [SecurityConfig.java](file:///d:/code/trae/20260408-GSB/01727/Kimi-K2.5/backend/src/main/java/com/usermanagement/config/SecurityConfig.java#L33)
  - 将默认端口从 `5173, 5174` 改为 `8081, 8082`

### 2. 昵称纯空格时头像显示空白问题
- **文件**: [Users.vue](file:///d:/code/trae/20260408-GSB/01727/Kimi-K2.5/frontend-admin/src/views/Users.vue#L20)
  - 添加 `trim()` 方法去除首尾空格后再取首字母，避免纯空格昵称导致头像空白

