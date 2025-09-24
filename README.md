# Документация API для Kotlin клиента

## Базовые настройки

**Базовый URL:**
const val BASE_URL = "http://localhost:8080/api/v1"

**Заголовки:**
const val CONTENT_TYPE_JSON = "application/json"
const val AUTHORIZATION_HEADER = "Authorization"
const val BEARER_PREFIX = "Bearer "

## 1. Аутентификация

### Модели данных

**Запрос кода подтверждения:**
data class CodeRequest(val email: String)

**Подтверждение кода:**
data class VerifyCodeRequest(val email: String, val code: String)

**Регистрация:**
data class RegisterRequest(
    val email: String,
    val username: String,
    val password: String
)

**Логин:**
data class LoginRequest(val email: String, val password: String)

**Ответ аутентификации:**
data class AuthResponse(
    val token: String,
    val user: User
)

data class User(
    val id: String,
    val email: String,
    val username: String
)

### Методы аутентификации

#### 1.1. Запрос кода подтверждения
suspend fun requestCode(email: String): Response<MessageResponse>

**Использование:**
val response = apiService.requestCode("user@example.com")
if (response.isSuccessful) {
    val message = response.body()?.message
    // В insecure-режиме: response.body()?.verificationCode
}

#### 1.2. Подтверждение кода
suspend fun verifyCode(email: String, code: String): Response<AuthResponse>

**Использование:**
val response = apiService.verifyCode("user@example.com", "123456")
if (response.isSuccessful) {
    val token = response.body()?.token
    val user = response.body()?.user
    // Сохранить токен для последующих запросов
}

#### 1.3. Регистрация
suspend fun register(registerRequest: RegisterRequest): Response<User>

**Использование:**
val request = RegisterRequest(
    email = "user@example.com",
    username = "my_username", 
    password = "my_password"
)
val response = apiService.register(request)

#### 1.4. Логин по паролю
suspend fun login(loginRequest: LoginRequest): Response<AuthResponse>

**Использование:**
val request = LoginRequest("user@example.com", "password")
val response = apiService.login(request)

## 2. Профиль пользователя

### Модели данных
data class Profile(
    val id: String,
    val username: String,
    val email: String,
    val display_name: String?,
    val status: String?,
    val avatar_url: String?,
    val created_at: String,
    val role: String
)

data class UpdateProfileRequest(
    val username: String? = null,
    val displayName: String? = null,
    val status: String? = null
)

data class MessageResponse(val message: String)

### Методы профиля

#### 2.1. Получение профиля
suspend fun getProfile(@Header("Authorization") token: String): Response<Profile>

**Использование:**
val response = apiService.getProfile("Bearer $token")
val profile = response.body()

#### 2.2. Обновление профиля
suspend fun updateProfile(
    @Header("Authorization") token: String,
    @Body updateRequest: UpdateProfileRequest
): Response<Profile>

**Использование:**
val updateRequest = UpdateProfileRequest(
    username = "new_username",
    displayName = "New Display Name",
    status = "Online"
)
val response = apiService.updateProfile("Bearer $token", updateRequest)

#### 2.3. Поиск пользователей
suspend fun searchUsers(
    @Header("Authorization") token: String,
    @Query("username") username: String
): Response<List<User>>

**Использование:**
val response = apiService.searchUsers("Bearer $token", "john")
val users = response.body() ?: emptyList()

## 3. Сообщения и диалоги

### Модели данных
data class Message(
    val id: String,
    val content: String,
    val sender_id: String,
    val receiver_id: String,
    val created_at: String
)

data class Dialog(
    val partner: User,
    val lastMessage: Message
)

data class SendMessageRequest(
    val receiverId: String,
    val content: String
)

### Методы сообщений

#### 3.1. Получение истории сообщений
suspend fun getMessageHistory(
    @Header("Authorization") token: String,
    @Path("otherUserId") otherUserId: String
): Response<List<Message>>

**Использование:**
val response = apiService.getMessageHistory("Bearer $token", "user-uuid-here")
val messages = response.body() ?: emptyList()

#### 3.2. Получение списка диалогов
suspend fun getDialogs(@Header("Authorization") token: String): Response<List<Dialog>>

**Использование:**
val response = apiService.getDialogs("Bearer $token")
val dialogs = response.body() ?: emptyList()

## 4. WebSocket для реального времени

### Настройка WebSocket
class ChatWebSocketService(private val token: String) {
    private var socket: Socket? = null
    
    fun connect() {
        val options = IO.Options().apply {
            auth = jsonObjectOf("token" to token)
        }
        
        socket = IO.socket("http://localhost:8080", options)
        
        socket?.on(Socket.EVENT_CONNECT) {
            println("Connected to chat")
        }
        
        socket?.on(Socket.EVENT_DISCONNECT) {
            println("Disconnected from chat")
        }
        
        // Слушатель входящих сообщений
        socket?.on("privateMessage") { args ->
            val messageJson = args[0] as JSONObject
            val message = parseMessage(messageJson)
            onMessageReceived?.invoke(message)
        }
        
        socket?.connect()
    }
    
    fun sendMessage(receiverId: String, content: String) {
        val message = JSONObject().apply {
            put("receiverId", receiverId)
            put("content", content)
        }
        socket?.emit("privateMessage", message)
    }
    
    fun disconnect() {
        socket?.disconnect()
        socket = null
    }
    
    var onMessageReceived: ((Message) -> Unit)? = null
    
    private fun parseMessage(json: JSONObject): Message {
        return Message(
            id = json.getString("id"),
            content = json.getString("content"),
            sender_id = json.getString("sender_id"),
            receiver_id = json.getString("receiver_id"),
            created_at = json.getString("created_at")
        )
    }
}

### Использование WebSocket
// Подключение
val webSocketService = ChatWebSocketService("your_jwt_token")
webSocketService.onMessageReceived = { message ->
    // Обработка нового сообщения
    println("New message: ${message.content}")
}
webSocketService.connect()

// Отправка сообщения
webSocketService.sendMessage("receiver-uuid", "Hello!")

// Отключение при выходе из приложения
webSocketService.disconnect()

## 5. Настройка Retrofit

### Сервисный интерфейс
interface MessengerApiService {
    
    // Аутентификация
    @POST("/auth/request-code")
    suspend fun requestCode(@Body request: CodeRequest): Response<MessageResponse>
    
    @POST("/auth/verify-code")
    suspend fun verifyCode(@Body request: VerifyCodeRequest): Response<AuthResponse>
    
    @POST("/auth/register")
    suspend fun register(@Body request: RegisterRequest): Response<User>
    
    @POST("/auth/login")
    suspend fun login(@Body request: LoginRequest): Response<AuthResponse>
    
    // Профиль
    @GET("/profile")
    suspend fun getProfile(@Header("Authorization") token: String): Response<Profile>
    
    @PATCH("/profile")
    suspend fun updateProfile(
        @Header("Authorization") token: String,
        @Body request: UpdateProfileRequest
    ): Response<Profile>
    
    @GET("/users/search")
    suspend fun searchUsers(
        @Header("Authorization") token: String,
        @Query("username") username: String
    ): Response<List<User>>
    
    // Сообщения
    @GET("/messages/{otherUserId}")
    suspend fun getMessageHistory(
        @Header("Authorization") token: String,
        @Path("otherUserId") otherUserId: String
    ): Response<List<Message>>
    
    @GET("/dialogs")
    suspend fun getDialogs(@Header("Authorization") token: String): Response<List<Dialog>>
}

### Конфигурация Retrofit
object RetrofitClient {
    private const val BASE_URL = "http://localhost:8080/api/v1/"
    
    private val okHttpClient = OkHttpClient.Builder()
        .addInterceptor { chain ->
            val original = chain.request()
            // Добавляем заголовок Content-Type если его нет
            val request = original.newBuilder()
                .header("Content-Type", "application/json")
                .method(original.method, original.body)
                .build()
            chain.proceed(request)
        }
        .build()
    
    private val retrofit = Retrofit.Builder()
        .baseUrl(BASE_URL)
        .client(okHttpClient)
        .addConverterFactory(GsonConverterFactory.create())
        .build()
    
    val apiService: MessengerApiService = retrofit.create(MessengerApiService::class.java)
}

## 6. Управление токеном

### Менеджер аутентификации
object AuthManager {
    private const val TOKEN_KEY = "auth_token"
    private const val USER_KEY = "user_data"
    
    fun saveToken(token: String) {
        // Сохранение в SharedPreferences или безопасное хранилище
        preferences.edit().putString(TOKEN_KEY, token).apply()
    }
    
    fun getToken(): String? {
        return preferences.getString(TOKEN_KEY, null)
    }
    
    fun clearAuth() {
        preferences.edit().remove(TOKEN_KEY).remove(USER_KEY).apply()
    }
    
    fun isLoggedIn(): Boolean {
        return getToken() != null
    }
}

## Пример использования

### Полный цикл аутентификации и отправки сообщения
class MessengerRepository {
    private val apiService = RetrofitClient.apiService
    
    suspend fun loginWithCode(email: String, code: String): Result<AuthResponse> {
        return try {
            val response = apiService.verifyCode(VerifyCodeRequest(email, code))
            if (response.isSuccessful) {
                response.body()?.let { authResponse ->
                    AuthManager.saveToken(authResponse.token)
                    Result.success(authResponse)
                } ?: Result.failure(Exception("Empty response"))
            } else {
                Result.failure(Exception("Login failed: ${response.code()}"))
            }
        } catch (e: Exception) {
            Result.failure(e)
        }
    }
    
    suspend fun loadDialogs(): Result<List<Dialog>> {
        return try {
            val token = AuthManager.getToken() ?: return Result.failure(Exception("Not authenticated"))
            val response = apiService.getDialogs("Bearer $token")
            if (response.isSuccessful) {
                Result.success(response.body() ?: emptyList())
            } else {
                Result.failure(Exception("Failed to load dialogs: ${response.code()}"))
            }
        } catch (e: Exception) {
            Result.failure(e)
        }
    }
    
    suspend fun sendMessage(receiverId: String, content: String): Result<Unit> {
        return try {
            // Для реального времени используем WebSocket
            // Для истории можно добавить HTTP отправку как fallback
            Result.success(Unit)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }
}

## Обработка ошибок

### Утилита для обработки ответов
sealed class ApiResult<out T> {
    data class Success<T>(val data: T) : ApiResult<T>()
    data class Error(val message: String, val code: Int? = null) : ApiResult<Nothing>()
    object NetworkError : ApiResult<Nothing>()
}

suspend fun <T> safeApiCall(apiCall: suspend () -> Response<T>): ApiResult<T> {
    return try {
        val response = apiCall()
        if (response.isSuccessful) {
            response.body()?.let { 
                ApiResult.Success(it)
            } ?: ApiResult.Error("Empty response body")
        } else {
            ApiResult.Error("API error", response.code())
        }
    } catch (e: IOException) {
        ApiResult.NetworkError
    } catch (e: Exception) {
        ApiResult.Error(e.message ?: "Unknown error")
    }
}
