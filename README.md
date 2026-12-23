# 📱 Messenger API — Документация для Kotlin-клиента

![Kotlin](https://img.shields.io/badge/Kotlin-1.9+-7F52FF?style=flat&logo=kotlin&logoColor=white)
![Retrofit](https://img.shields.io/badge/Retrofit-2.9+-green?style=flat)
![Socket.IO](https://img.shields.io/badge/Socket.IO-Client-010101?style=flat&logo=socket.io&logoColor=white)

Руководство по интеграции Android/Kotlin-приложения с бэкендом мессенджера (REST API + WebSocket).

---

## 📑 Оглавление

1. [Быстрый старт и зависимости](#-быстрый-старт-и-зависимости)
2. [Базовые настройки и эндпоинты](#-базовые-настройки-и-эндпоинты)
3. [Настройка Retrofit и OkHttp](#-настройка-retrofit-и-okhttp)
4. [Модели данных (DTO)](#-модели-данных-dto)
5. [Аутентификация](#-1-аутентификация)
6. [Профиль и пользователи](#-2-профиль-и-пользователи)
7. [Сообщения и диалоги](#-3-сообщения-и-диалоги)
8. [WebSocket (Real-time чат)](#-4-websocket-real-time-чат)
9. [Обработка ошибок и Repository](#-обработка-ошибок-и-repository)

---

## 🚀 Быстрый старт и зависимости

Добавьте необходимые зависимости в `build.gradle.kts` (Module level):

```kotlin
dependencies {
    // Retrofit & Gson
    implementation("com.squareup.retrofit2:retrofit:2.9.0")
    implementation("com.squareup.retrofit2:converter-gson:2.9.0")
    implementation("com.squareup.okhttp3:logging-interceptor:4.12.0")

    // Socket.IO (WebSocket)
    implementation("io.socket:socket.io-client:2.1.0") {
        exclude(group = "org.json", module = "json")
    }

    // Coroutines
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3")
}
```

---

## ⚙️ Базовые настройки и эндпоинты

> **Важно для Android Emulator:** вместо `localhost` используйте `http://10.0.2.2:<PORT>/` (и добавьте `android:usesCleartextTraffic="true"` в `AndroidManifest.xml` для работы по HTTP).

```kotlin
object ApiConfig {
    const val BASE_URL = "http://localhost:PORT/" // Обязательно со слешем на конце!
    const val SOCKET_URL = "http://localhost:PORT"
    const val CONTENT_TYPE_JSON = "application/json"
    const val AUTHORIZATION_HEADER = "Authorization"
    const val BEARER_PREFIX = "Bearer "
}
```

### Сводная таблица REST API

| Метод | Эндпоинт | Авторизация | Описание |
| :--- | :--- | :---: | :--- |
| `POST` | `/auth/request-code` | ❌ | Запрос кода подтверждения на email |
| `POST` | `/auth/verify-code` | ❌ | Проверка кода и получение JWT-токена |
| `POST` | `/auth/register` | ❌ | Регистрация нового пользователя |
| `POST` | `/auth/login` | ❌ | Вход по email и паролю |
| `GET` | `/profile` | ✅ | Получение профиля текущего пользователя |
| `PATCH` | `/profile` | ✅ | Обновление данных профиля |
| `GET` | `/users/search?username=...` | ✅ | Поиск пользователей по username |
| `GET` | `/messages/{otherUserId}` | ✅ | Получение истории сообщений с пользователем |
| `GET` | `/dialogs` | ✅ | Получение списка всех диалогов |

---

## 🛠 Настройка Retrofit и OkHttp

### 1. Менеджер токенов (`AuthManager`)

```kotlin
object AuthManager {
    private const val TOKEN_KEY = "auth_token"
    private const val USER_KEY = "user_data"

    // Рекомендуется использовать EncryptedSharedPreferences или DataStore
    fun saveToken(token: String) {
        preferences.edit().putString(TOKEN_KEY, token).apply()
    }

    fun getToken(): String? = preferences.getString(TOKEN_KEY, null)

    fun clearAuth() {
        preferences.edit()
            .remove(TOKEN_KEY)
            .remove(USER_KEY)
            .apply()
    }

    fun isLoggedIn(): Boolean = getToken() != null
}
```

### 2. Клиент `RetrofitClient` (с авто-подстановкой токена)

Использование `Interceptor` избавляет от необходимости вручную передавать `@Header("Authorization")` в каждый метод интерфейса.

```kotlin
object RetrofitClient {

    private val okHttpClient = OkHttpClient.Builder()
        .addInterceptor { chain ->
            val requestBuilder = chain.request().newBuilder()
                .header("Content-Type", ApiConfig.CONTENT_TYPE_JSON)

            // Автоматически добавляем токен, если пользователь авторизован
            AuthManager.getToken()?.let { token ->
                requestBuilder.header(
                    ApiConfig.AUTHORIZATION_HEADER,
                    "${ApiConfig.BEARER_PREFIX}$token"
                )
            }

            chain.proceed(requestBuilder.build())
        }
        .build()

    private val retrofit: Retrofit = Retrofit.Builder()
        .baseUrl(ApiConfig.BASE_URL)
        .client(okHttpClient)
        .addConverterFactory(GsonConverterFactory.create())
        .build()

    val apiService: MessengerApiService by lazy {
        retrofit.create(MessengerApiService::class.java)
    }
}
```

### 3. Интерфейс `MessengerApiService`

```kotlin
interface MessengerApiService {

    // --- Аутентификация ---
    @POST("auth/request-code")
    suspend fun requestCode(@Body request: CodeRequest): Response<MessageResponse>

    @POST("auth/verify-code")
    suspend fun verifyCode(@Body request: VerifyCodeRequest): Response<AuthResponse>

    @POST("auth/register")
    suspend fun register(@Body request: RegisterRequest): Response<User>

    @POST("auth/login")
    suspend fun login(@Body request: LoginRequest): Response<AuthResponse>

    // --- Профиль и пользователи ---
    @GET("profile")
    suspend fun getProfile(): Response<Profile>

    @PATCH("profile")
    suspend fun updateProfile(@Body request: UpdateProfileRequest): Response<Profile>

    @GET("users/search")
    suspend fun searchUsers(@Query("username") username: String): Response<List<User>>

    // --- Сообщения и диалоги ---
    @GET("messages/{otherUserId}")
    suspend fun getMessageHistory(@Path("otherUserId") otherUserId: String): Response<List<Message>>

    @GET("dialogs")
    suspend fun getDialogs(): Response<List<Dialog>>
}
```

---

## 📦 Модели данных (DTO)

Для соответствия стилю именования в Kotlin (`camelCase`) и JSON-полям сервера (`snake_case`) используется аннотация `@SerializedName`.

```kotlin
import com.google.gson.annotations.SerializedName

// --- Аутентификация ---
data class CodeRequest(val email: String)

data class VerifyCodeRequest(
    val email: String,
    val code: String
)

data class RegisterRequest(
    val email: String,
    val username: String,
    val password: String
)

data class LoginRequest(
    val email: String,
    val password: String
)

data class AuthResponse(
    val token: String,
    val user: User
)

data class MessageResponse(
    val message: String,
    val verificationCode: String? = null // Доступно только в insecure/dev-режиме
)

// --- Пользователи и профиль ---
data class User(
    val id: String,
    val email: String,
    val username: String
)

data class Profile(
    val id: String,
    val username: String,
    val email: String,
    @SerializedName("display_name") val displayName: String?,
    val status: String?,
    @SerializedName("avatar_url") val avatarUrl: String?,
    @SerializedName("created_at") val createdAt: String,
    val role: String
)

data class UpdateProfileRequest(
    val username: String? = null,
    val displayName: String? = null,
    val status: String? = null
)

// --- Сообщения и диалоги ---
data class Message(
    val id: String,
    val content: String,
    @SerializedName("sender_id") val senderId: String,
    @SerializedName("receiver_id") val receiverId: String,
    @SerializedName("created_at") val createdAt: String
)

data class Dialog(
    val partner: User,
    val lastMessage: Message
)

data class SendMessageRequest(
    val receiverId: String,
    val content: String
)
```

---

## 🔐 1. Аутентификация

### Запрос кода подтверждения

```kotlin
val response = apiService.requestCode(CodeRequest("user@example.com"))
if (response.isSuccessful) {
    val message = response.body()?.message
    // В dev/insecure-режиме:
    val code = response.body()?.verificationCode
}
```

### Подтверждение кода

```kotlin
val response = apiService.verifyCode(VerifyCodeRequest("user@example.com", "123456"))
if (response.isSuccessful) {
    response.body()?.let { auth ->
        AuthManager.saveToken(auth.token)
        val currentUser = auth.user
    }
}
```

### Регистрация и логин по паролю

```kotlin
// Регистрация
val regResponse = apiService.register(
    RegisterRequest(
        email = "user@example.com",
        username = "my_username",
        password = "my_password"
    )
)

// Логин
val loginResponse = apiService.login(LoginRequest("user@example.com", "password"))
if (loginResponse.isSuccessful) {
    loginResponse.body()?.token?.let { AuthManager.saveToken(it) }
}
```

---

## 👤 2. Профиль и пользователи

### Получение и обновление профиля

```kotlin
// Получение профиля
val profileResponse = apiService.getProfile()
val profile = profileResponse.body()

// Обновление (передавайте только те поля, которые нужно изменить)
val updateRequest = UpdateProfileRequest(
    username = "new_username",
    displayName = "New Display Name",
    status = "Online"
)
val updatedProfile = apiService.updateProfile(updateRequest).body()
```

### Поиск пользователей

```kotlin
val response = apiService.searchUsers(username = "john")
val users: List<User> = response.body() ?: emptyList()
```

---

## 💬 3. Сообщения и диалоги

### Получение истории сообщений и списка диалогов

```kotlin
// История переписки с конкретным пользователем
val historyResponse = apiService.getMessageHistory(otherUserId = "user-uuid-here")
val messages: List<Message> = historyResponse.body() ?: emptyList()

// Список всех диалогов
val dialogsResponse = apiService.getDialogs()
val dialogs: List<Dialog> = dialogsResponse.body() ?: emptyList()
```

---

## ⚡ 4. WebSocket (Real-time чат)

Для обмена сообщениями в реальном времени используется Socket.IO.

### События Socket.IO

| Событие | Направление | Описание |
| :--- | :---: | :--- |
| `connect` | Server → Client | Успешное подключение |
| `disconnect` | Server → Client | Отключение от сервера |
| `privateMessage` | Client ↔ Server | Отправка и получение личных сообщений |

### Реализация `ChatWebSocketService`

```kotlin
import io.socket.client.IO
import io.socket.client.Socket
import org.json.JSONObject

class ChatWebSocketService(private val token: String) {

    private var socket: Socket? = null
    var onMessageReceived: ((Message) -> Unit)? = null
    var onConnectionChanged: ((Boolean) -> Unit)? = null

    fun connect() {
        val options = IO.Options().apply {
            auth = mapOf("token" to token)
            reconnection = true
        }

        socket = IO.socket(ApiConfig.SOCKET_URL, options).apply {
            on(Socket.EVENT_CONNECT) {
                println("WebSocket: Connected")
                onConnectionChanged?.invoke(true)
            }

            on(Socket.EVENT_DISCONNECT) {
                println("WebSocket: Disconnected")
                onConnectionChanged?.invoke(false)
            }

            on("privateMessage") { args ->
                if (args.isNotEmpty() && args[0] is JSONObject) {
                    val message = parseMessage(args[0] as JSONObject)
                    onMessageReceived?.invoke(message)
                }
            }

            connect()
        }
    }

    fun sendMessage(receiverId: String, content: String) {
        val payload = JSONObject().apply {
            put("receiverId", receiverId)
            put("content", content)
        }
        socket?.emit("privateMessage", payload)
    }

    fun disconnect() {
        socket?.off()
        socket?.disconnect()
        socket = null
    }

    private fun parseMessage(json: JSONObject): Message {
        return Message(
            id = json.getString("id"),
            content = json.getString("content"),
            senderId = json.getString("sender_id"),
            receiverId = json.getString("receiver_id"),
            createdAt = json.getString("created_at")
        )
    }
}
```

### Пример использования

```kotlin
val webSocketService = ChatWebSocketService(token = "your_jwt_token")

webSocketService.onMessageReceived = { message ->
    // Внимание: коллбэк вызывается в фоновом потоке!
    println("Новое сообщение от ${message.senderId}:${message.content}")
}

webSocketService.connect()
webSocketService.sendMessage(receiverId = "receiver-uuid", content = "Привет!")

// При закрытии экрана / выходе из аккаунта
webSocketService.disconnect()
```

---

## 🛡 Обработка ошибок и Repository

### Обертка `ApiResult` и `safeApiCall`

```kotlin
import java.io.IOException
import retrofit2.Response

sealed class ApiResult<out T> {
    data class Success<T>(val data: T) : ApiResult<T>()
    data class Error(val message: String, val code: Int? = null) : ApiResult<Nothing>()
    data object NetworkError : ApiResult<Nothing>()
}

suspend fun <T> safeApiCall(apiCall: suspend () -> Response<T>): ApiResult<T> {
    return try {
        val response = apiCall()
        if (response.isSuccessful) {
            response.body()?.let {
                ApiResult.Success(it)
            } ?: ApiResult.Error("Пустое тело ответа", response.code())
        } else {
            ApiResult.Error("Ошибка API: ${response.message()}", response.code())
        }
    } catch (e: IOException) {
        ApiResult.NetworkError
    } catch (e: Exception) {
        ApiResult.Error(e.message ?: "Неизвестная ошибка")
    }
}
```

### Пример `MessengerRepository`

```kotlin
class MessengerRepository(
    private val apiService: MessengerApiService = RetrofitClient.apiService
) {

    suspend fun loginWithCode(email: String, code: String): ApiResult<AuthResponse> {
        val result = safeApiCall {
            apiService.verifyCode(VerifyCodeRequest(email, code))
        }
        if (result is ApiResult.Success) {
            AuthManager.saveToken(result.data.token)
        }
        return result
    }

    suspend fun loadDialogs(): ApiResult<List<Dialog>> {
        if (!AuthManager.isLoggedIn()) {
            return ApiResult.Error("Пользователь не авторизован", code = 401)
        }
        return safeApiCall { apiService.getDialogs() }
    }
}
```
