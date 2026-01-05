Ревью на [arsnyan](https://github.com/arsnyan)/**[weather-viewer](https://github.com/arsnyan/weather-viewer)** от https://github.com/Ar4ik4ik

---
### AuthenticationController

#### 🔴 Critical

**1. Несоответствие ключа сессии**
В методах `register`, `login` и `logout` используется аннотация:
`@CookieValue(name = "SESSIONID", ...)`
А при установке/удалении куки используется поле `sessionIdKey`

**Проблема:** Если в конфигурации `sessionIdKey` будет отличаться от строки `"SESSIONID"` (например, `"JSESSIONID"`), то мы будем устанавливать куку с одним именем, а пытаться прочитать -- с другим и логика аутентификации сломается
**Решение:** Либо использовать константу `public static final String COOKIE_NAME` везде, либо (если имя куки должно быть динамическим) отказаться от `@CookieValue` и получать куки из `HttpServletRequest` вручную или через интерцептор

**2. Инъекция `sessionIdKey`**
Поле `private final String sessionIdKey;` инжектируется через конструктор (`@RequiredArgsConstructor`), не вижу смысла создавать отдельный бин для обычной строки, для этого есть application.yml, где можно более красиво обойти данную историю

**Решение:** Добавить `@Value("${app.session.cookie-name}")` к полю или в конструктор и убрать создание бина в классе `SecurityConfig`

#### 🟡 Major

**3. Дублирование проверки сессии**
Логика проверки наличия сессии (`if (sessionId != null) ...`) дублируется в методах. Это нарушает DRY
**Решение:** Рекомендую вынести проверку авторизации в **`HandlerInterceptor`**.
Интерцептор сможет:
*   Перехватывать запросы до контроллера
*   Проверять куку и сессию в БД
*   Класть объект `User` или `Session` в атрибуты запроса
Это очистит контроллер от проверок и сделает его сфокусированным только на бизнес-логике

**4. Использование `HttpServletResponse`**
Смешивание Spring MVC семантики и Servlet API усложняет тестирование контроллера
**Решение:** Вместо `response.addHeader(...)`, лучше возвращать хедеры через `ResponseEntity`:
```java
return ResponseEntity.ok()
    .header(HttpHeaders.SET_COOKIE, cookie.toString())
    .body(...);
```

#### 🟢 Minor

**5. Нейминг `dbSession`**
Название переменной `dbSession` привязывает нас к деталям реализации (БД)
**Решение:** Лучше использовать доменное имя, например, `userSession` или `activeSession`. Это устраняет "протекание абстракций"

**6. Общий DTO `AuthenticationResponseDto`**
Сейчас регистрация и логин возвращают одну и ту же структуру. Если в будущем эти контракты разъедутся (прим., при регистрации нужно возвращать ID, а при логине -- нет), придется рефакторить
**Совет:** Рассмотреть разделение на `RegistrationResponse` и `LoginResponse`, даже если сейчас они одинаковые, в целом в рамках проекта это ок, но на будущее лучше разделять

**7. Логика в контроллере**
Метод `getTtlForExpirationDate` и расчет `Duration` -- это бизнес-логика
**Решение:** Стоит вынести формирование `ResponseCookie` или расчет времени жизни в сервисный слой (`AuthenticationService` или утилитный класс)

**8. Wildcard в ответе**
`ResponseEntity<?>` скрывает контракт API
**Решение:** Лучше указывать конкретный тип: `ResponseEntity<AuthenticationResponseDto>`

**9. Тексты исключения UserAlreadyAuthenticatedException**
Фраза *"Cannot log out from user because the user is not authenticated to begin with"* грамматически верна, но для логов/ошибок API немного многословна
Тоже самое касается и других месседжей где использован класс исключения `UserAlreadyAuthenticatedException`
**Предложение:** Упростить до *"User is not authenticated"*, аналогично для других

---

**Итог:** Контроллер рабочий, но требует фикса работы с именем куки и желателен рефакторинг в сторону `HandlerInterceptor` для управления сессиями

### LocationController

#### 🔴 Critical

**1. Дублирование кода**
В **каждом** из 4 методов повторяются эти строчки:
```java
checkAndThrowIfCookiesNotProvided(sessionId);
var session = authenticationService.getSession(UUID.fromString(sessionId));
validateSessionExpiration(session);
```
Это ручное управление безопасностью.
**Решение:**
1.  **HandlerInterceptor:** (писал в п.3 AuthenticationController) проверяет куку и сессию.
2.  **HandlerMethodArgumentResolver:** Ты сможешь писать метод так:
    ```java
    @GetMapping
    public ResponseEntity<...> getLocations(@CurrentSession Session session) { ... }
    ```
    Вся логика вытаскивания `SESSIONID`, похода в сервис и проверки `Expires` уедет в инфраструктурный код

**2. Парсинг UUID**
`UUID.fromString(sessionId)` выбросит `IllegalArgumentException`, если в куке придет не валидный UUID
В коде нет `try-catch`. Это приведет к 500 Internal Server Error вместо 400 Bad Request или 401 Unauthorized

#### 🟡 Major

**3. Нейминг пути в DELETE**
Метод: `@DeleteMapping("/users/{id}")`
Путь получается: `/api/locations/users/{id}`
Это очень странный путь.
*   Если `{id}` -- это ID пользователя, то почему мы удаляем `Location`? И какую именно? Все сразу?
*   Если `{id}` -- это ID локации (судя по `Integer locationId`), то зачем слово `users` в пути?
*   В REST ресурсы должны быть однозначными. Мы находимся в контроллере `locations`
**Решение:** Правильный путь: `DELETE /api/locations/{id}`
"Чью" локацию удалять -- мы знаем из Сессии (которую достали из куки)
Передавать ID юзера в URL не нужно и даже **опасно** (можно случайно удалить локацию другого юзера, если сервис не проверит принадлежность)

**4. Возврат пустого ответа при поиске**
```java
if (query == null || query.isBlank()) {
    return ResponseEntity.ok().build(); // Возвращает null body
}
```
Клиент ожидает `List<LocationOverviewResponseDto>`. Возврат пустого тела вместо `[]` (пустого JSON массива) -- плохая практика
**Решение:** `return ResponseEntity.ok(Collections.emptyList());`

#### 🟢 Minor

**5. Аннотации**
В `AuthenticationController` используется `@Controller`, здесь -- `@RestController`
**Решение:** Привести к единому стилю

**6. Жестко зашитое имя куки**
Снова `@CookieValue(name = "SESSIONID" ...)` -- хардкод. Если поменяем имя куки в конфиге, тут всё сломается

**7. Утечка бизнес-логики**
Метод `validateSessionExpiration` проверяет время. Контроллер не должен знать, как именно протухает сессия
**Решение:** Метод сервиса `authenticationService.getSession(...)` должен сам бросать `SessionExpiredException`, если сессия мертва. Контроллер должен просто вызвать сервис и получить результат

---
**Итог:** В целом ок, но нужно разрешить вопрос с боирплейт кодом связанный с сессиями, парсингом уид а также формированием пути

---
### AuthenticationService

#### 🔴 Critical

**1. Некорректное имя репозитория**
У тебя используется `AuthenticationRepository`, но методы в нем (`existsByLogin`, `save(User)`) говорят о том, что он работает с сущностью `User`
**Проблема:** Это вводит в заблуждение. Аутентификация -- это процесс. Сущность -- это Пользователь
**Решение:** Переименовать в `UserRepository`

#### 🟡 Major

**3. Дублирование создания сессии (DRY)**
Код создания сессии (`new Session`, `setUser`, `setExpires`) скопирован в `register` и `authenticate`.
**Решение:** Вынести в приватный метод:
```java
private Session createAndSaveSession(User user) {
    var session = new Session();
    session.setUser(user);
    session.setExpiresAt(LocalDateTime.now(clock).plusMinutes(sessionExpirationTime));
    return sessionRepository.save(session);
}
```

**4. Инъекция примитивов**
Использование `Integer sessionExpirationTime` с `@Value` на поле при `@RequiredArgsConstructor`.
**Решение:** Лучше использовать `Duration` и внедрять через конструктор (если позволяет версия Spring/Lombok) или оставить сеттер, но типизировать как `Duration`

**5. Странное название метода `getSession`**
Метод `getSession(UUID id)` возвращает сессию. Но он не проверяет, истекла она или нет
**Риск:** Контроллер может получить протухшую сессию и подумать, что она валидна (если забудет вызвать проверку времени)
**Решение:** Метод должен называться `getValidSession` и внутри сам проверять `expiresAt`. Если истекла -- кидать эксепшн. Тогда контроллеры станут намного чище

#### 🟢 Minor

**6. Комментарии и If-ы**
Cложный `if` с проверкой даты лучше вынести в метод модели `session.isValid()`
```java
// В классе Session
public boolean isValid() {
    return expiresAt.isAfter(LocalDateTime.now());
}
```
Тогда сервис станет читаемым:
```java
if (lastSession.isPresent() && lastSession.get().isValid()) { ... }
```

---
**Итог:** Здесь в целом ок, проблемы с неймингом и дублированием

---
### LocationService
#### 🔴 Critical

**1. HTTP-запрос внутри транзакции**
Аннотация `@Transactional(readOnly = true)` висит над всем методом `findAllLocations`
**Суть проблемы:** Транзакция БД открывается в начале метода. Потом мы идем в цикл и делаем 10 медленных HTTP-запросов. Всё это время (5-10 секунд) **соединение с базой данных занято и простаивает**, ожидая завершения метода
Если на сервис зайдет 50 человек, пул коннектов к БД (обычно HikariCP, size=10-20) исчерпается, и всё приложение (включая регистрацию и логин) зависнет
**Правило:** Никогда не делай внешние IO вызовы внутри `@Transactional`

#### 🟡 Major

**4. Протекание деталей в сервис**
Метод `findJacksonCause` и ручной разбор исключений Jackson'а прямо в сервисе. Сервис погоды не должен знать, как именно парсится JSON
**Решение:** `RestClient` позволяет настроить `ResponseErrorHandler` + у тебя есть глобальный перехватчик

#### 🟢 Minor

**5. Инъекция `@Value`**
Снова инъекция в поле `responseListLimit`. Лучше через конструктор

---
**Резюме:**
Здесь ок, есть крит с коннектами, но в целом отлично

### Entities

#### 🔴 Critical

**1. Ограничение сессий (Опционально)**
Класс `Session`:
```java
@JoinColumn(name = "user_id", unique = true, ...)
```
**Суть проблемы:** Ты поставил `unique = true` на колонку `user_id`
Это значит, что у одного пользователя может быть **только одна** запись в таблице `sessions`
*   Если я залогинюсь с телефона, моя сессия на компьютере должна быть удалена, иначе база данных кинет исключение при попытке сохранить новую сессию
*   Из твоего `AuthenticationService` не следует, что ты удаляешь *все* сессии пользователя при логине. Там логика "если есть старая -- верни, иначе создай новую". При `unique=true` создание новой упадет, если старая еще есть
**Решение:** Убрать `unique = true`, если ты хочешь разрешить пользователю быть залогиненным с нескольких устройств, но там нужно копаться с UA (user-agent) и смотреть откуда логин, в целом как написал в самом начале -- это опционально

#### 🟡 Major

**2. Реализация `equals()` и `hashCode()`**
Для Entity правильная реализация должна опираться **только на ID** (PK), а не на поля данных
*   Если ID == null (объект не сохранен) -- объекты равны только по ссылке
*   Если ID есть -- сравниваем ID
*   **Важно:** Внутри `equals` нужно использовать геттеры (`that.getId()`), а не прямые поля, потому что Hibernate часто использует прокси-объекты

---
**Резюме:**
Убрать `unique = true` в `Session.user` (опционально, при желании (я бы не делал:)))
Заменить `@Data` на `@Getter` + `@Setter`!!!! (можно еще `@Builder`)
Реализовать корректный `equals/hashCode` (или вообще не переопределять их, полагаясь на дефолтный `Object`, если не планируешь хранить их в типах где используется хэшкод (любой Set) до сохранения в БД
Убрать лишние `@AllArgsConstructor`

---
### Repository

#### 🟡 Major

**1. Нейминг метода**
`existsByNameAndLatitudeAndLongitudeAndUserId`
Это **очень** плохо читается, так как название слишком длинное
**Решение:** Использовать аннотацию `@Query`. Это сделает метод коротким и понятным + будет контроль

```java
@Query("select count(l) > 0 from Location l where l.name = :name and l.latitude = :lat and l.longitude = :lon and l.user.id = :userId")
boolean existsByCoordinatesAndUser(String name, BigDecimal lat, BigDecimal lon, Integer userId);
```

**2. Выбор интерфейса репозитория**
У тебя `LocationRepository extends CrudRepository`.
Но метод возвращает `Page<Location>`.
**Нюанс:** `CrudRepository` не содержит методов для пагинации (в отличие от `PagingAndSortingRepository` или `JpaRepository`).
Хотя Spring Data штука умная и поймет параметр `Pageable` в твоем кастомном методе, бест практикой считается наследование от **`JpaRepository`**. Это даст доступ к `findAll(Pageable)`, `flush`, `saveAll` и другим полезным методам

#### 🟢 Minor

**3. Передача id**
В методах `findAllByUser_Id(Integer userId, ...)` ты передаешь `Integer`.
Это норм, но иногда (особенно если у тебя на руках уже есть объект `User` из сессии, а он у тебя есть!) удобнее и семантически чище делать метод:
`findAllByUser(User user, Pageable pageable)`
Тогда Spring сам возьмет id из сущности, а код станет чуть более объектно-ориентированным. Но использовать id тоже в общем и целом валидно, это дело вкуса и +- производительности

---
**Резюме:**
Ничего критичного нет, только предложения и улучшения

### Общее

**1. Объединение `SecurityConfig` и `ApplicationConfig`**
В данном случае `SecurityConfig` содержит только `PasswordEncoder` и странный бин `sessionIdKey`, держать отдельный класс ради двух методов -- избыточно.
*   **Нюанс:** Бин `sessionIdKey` -- это вообще странная конструкция как и писал в AuthenticationController п.2
    ```java
    @Bean public String sessionIdKey() { return "SESSIONID"; }
    ```
    В Spring так обычно не делают. Если это настройка, она должна быть в `application.yml`, а в код попадать через `@Value`

**2. Перенос `GlobalExceptionHandler`**
Пакет `exception` должен содержать *классы исключений*
Пакет `controller` (или `web.advice`, `controller.advice`) должен содержать логику их *обработки*
Хендлер -- это часть сетевого слоя, он знает про HTTP статусы, JSON и т.д. Исключения -- это часть доменного/сервисного слоя, они не должны знать про HTTP

---

**Резюме:**
Перенести бины из `SecurityConfig` в `ApplicationConfig`, класс удалить
Удалить бин `sessionIdKey`
Значение имени куки лучше хранить в `application.yaml` и внедрять через `@Value`, либо использовать константу. Бин типа `String` засоряет контекст

Переместить класс GlobalExceptionHandler в пакет `com.arsnyan.weatherviewer.controller.advice` (или просто `controller`). Обработчики -- это часть веб-слоя, а не исключений.

---
### Общее впечатление по проекту

Довольно чистый и читаемый код
Есть небольшие криты и прослеживается дублирование кода, в целом, по своей субъективной оценке 4/5
#### Что сделано хорошо
Использование `RestClient`, `ProblemDetail`, `Java Records`, `switch` (?субъективно)
Хороший нейминг (в большинстве случаев), разделение на слои (Controller -> Service -> Repository), использование DTO. Код приятно читать
Использование `HttpStatus.FAILED_DEPENDENCY`, `ProblemDetail`

#### Криты:
**1. Производительность и БД**
*   **HTTP в транзакции:** Вызов внешнего API внутри `@Transactional` метода -- при малейшей нагрузке или сетевых задержках пул соединений к БД исчерпается, и приложение встанет
*   **Entity:** Использование `@Data` на сущностях и неправильная реализация `equals/hashCode` -- ошибка, ведущая к багам с коллекциями и лишним запросам + "замусоривание" лишними методами (которые даже не будут использованы) + потеря контроля и излишнее сокрытие сложности
**2. Архитектура безопасности (Major)**
*   **Boilerplate:** Проверка сессии руками в каждом методе контроллера. Это нужно выносить в `HandlerInterceptor` или `Filter`
**3. Конфигурация и Надежность**
*   Хардкод имен кук


**Топ-2 приоритета для исправлений:**
1. Внедрить `HandlerInterceptor` для валидации сессий (убрать дублирование в контроллерах и сервисах)
2. Исправить Entity (убрать `@Data`) и почистить репозитории
