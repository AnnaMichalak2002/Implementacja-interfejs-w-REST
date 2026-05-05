# Testy API — Laboratorium 4
---

# 1. Utworzenie obiektu użytkownika

## a. Zapytanie — poprawny wynik

```powershell
$response = Invoke-WebRequest -Method POST `
    -Uri "http://localhost:8080/users" `
    -ContentType "application/json" `
    -Body '{"requestHeader":{"requestId":"aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa","sendDate":"2026-04-08T12:00:00Z"},"user":{"id":"11111111-1111-1111-1111-111111111111","name":"Anna","surname":"Michalak","age":24,"personalId":"92011165987","citizenship":"PL","email":"a_mich@gmail.com"}}'

$response.StatusCode
$response.Content
```

## b. Zapytanie — błędny wynik (nie podano wszystkich wymaganych pól)

```powershell
try {
    $response = Invoke-WebRequest -Method POST `
        -Uri "http://localhost:8080/users" `
        -ContentType "application/json" `
        -Body '{"requestHeader":{"requestId":"aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa","sendDate":"2026-04-08T12:00:00Z"},"user":{"name":"Kasia"}}'

    $response.StatusCode
    $response.Content
} catch {
    $_.Exception.Response.StatusCode.value__
}
```

---

# 2. Odpytanie o listę użytkowników

## Najpierw warto dodać kolejnego użytkownika

```powershell
$response = Invoke-WebRequest -Method POST `
    -Uri "http://localhost:8080/users" `
    -ContentType "application/json" `
    -Body '{"requestHeader":{"requestId":"aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa","sendDate":"2026-04-08T12:00:00Z"},"user":{"id":"11111111-1111-1111-1111-111111111112","name":"Hanna","surname":"Michaluk","age":54,"personalId":"92011165957","citizenship":"PL","email":"h_mich@gmail.com"}}'

$response.StatusCode
$response.Content
```

## a. Zapytanie — poprawny wynik

```powershell
$response = Invoke-WebRequest -Method GET `
    -Uri "http://localhost:8080/users"

$response.StatusCode
$response.Content
```

## b. Zapytanie — błędny wynik (niepoprawny endpoint)

```powershell
try {
    $response = Invoke-WebRequest -Method GET `
        -Uri "http://localhost:8080/userss"

    $response.StatusCode
    $response.Content
} catch {
    $_.Exception.Response.StatusCode.value__
}
```

---

# 3. Odpytanie o użytkownika na podstawie UUID

## a. Zapytanie — poprawny wynik

```powershell
$response = Invoke-WebRequest -Method GET `
    -Uri "http://localhost:8080/users/11111111-1111-1111-1111-111111111111"

$response.StatusCode
$response.Content
```

## b. Zapytanie — błędny wynik (użytkownik o takim id nie istnieje)

```powershell
try {
    $response = Invoke-WebRequest -Method GET `
        -Uri "http://localhost:8080/users/22222222-2222-2222-2222-222222222222"

    $response.StatusCode
    $response.Content
} catch {
    $_.Exception.Response.StatusCode.value__
}
```

---

# 4. Zaktualizowanie danych użytkownika (np. wieku)

## a. Zapytanie — poprawny wynik

```powershell
$response = Invoke-WebRequest -Method PUT `
    -Uri "http://localhost:8080/users/11111111-1111-1111-1111-111111111112" `
    -ContentType "application/json" `
    -Body '{"requestHeader":{"requestId":"bbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbb","sendDate":"2026-04-08T12:10:00Z"},"user":{"name":"Hanna","surname":"Michaluk","age":25,"personalId":"92011165957","citizenship":"PL","email":"h_mich@gmail.com"}}'

$response.StatusCode
$response.Content
```

## b. Zapytanie — błędny wynik (użytkownik o takim id nie istnieje)

```powershell
try {
    $response = Invoke-WebRequest -Method PUT `
        -Uri "http://localhost:8080/users/33333333-3333-3333-3333-333333333333" `
        -ContentType "application/json" `
        -Body '{"requestHeader":{"requestId":"bbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbb","sendDate":"2026-04-08T12:10:00Z"},"user":{"name":"Hanna","surname":"Michaluk","age":25,"personalId":"92011165957","citizenship":"PL","email":"h_mich@gmail.com"}}'

    $response.StatusCode
    $response.Content
} catch {
    $_.Exception.Response.StatusCode.value__
}
```

---

# 5. Usunięcie użytkownika na podstawie UUID

## a. Zapytanie — poprawny wynik

```powershell
$response = Invoke-WebRequest -Method DELETE `
    -Uri "http://localhost:8080/users/11111111-1111-1111-1111-111111111111"

$response.StatusCode
```

## b. Zapytanie — błędny wynik (użytkownik o takim id nie istnieje)

```powershell
try {
    $response = Invoke-WebRequest -Method DELETE `
        -Uri "http://localhost:8080/users/44444444-4444-4444-4444-444444444444"

    $response.StatusCode
    $response.Content
} catch {
    $_.Exception.Response.StatusCode.value__
}
```

---

# Oczekiwane wyniki

## 1. Utworzenie obiektu użytkownika
- poprawne dane → `201`
- brak wymaganych pól → `400`

## 2. Odpytanie o listę użytkowników
- poprawny endpoint → `200`
- niepoprawny endpoint → `404`

## 3. Odpytanie o użytkownika na podstawie UUID
- istniejący użytkownik → `200`
- nieistniejący użytkownik → `404`

## 4. Aktualizacja danych użytkownika
- istniejący użytkownik → `200`
- nieistniejący użytkownik → `404`

## 5. Usunięcie użytkownika
- istniejący użytkownik → `204`
- nieistniejący użytkownik → `404`
