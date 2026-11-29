# Kombinado API 🚗

[![Backend](https://img.shields.io/badge/.NET_10-512BD4?style=for-the-badge&logo=.net&logoColor=white)](https://dotnet.microsoft.com/download/dotnet/10.0)
[![Database](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Containerization](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![ORM](https://img.shields.io/badge/Entity_Framework_Core-512BD4?style=for-the-badge&logo=.net&logoColor=white)](https://learn.microsoft.com/en-us/ef/core/)
[![Auth](https://img.shields.io/badge/JWT_Auth-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)](https://jwt.io/)

Kombinado API is the production-ready backend service powering **Kombinado**, a collaborative academic carpooling platform. Designed for university campuses, the API enables students with an institutional e-mail to offer, request, and manage rides efficiently. By sharing commutes, users reduce transportation costs, optimize campus parking, and decrease their carbon footprint while fostering a supportive academic community.

---

> ### 🇧🇷 **Tradução em Português Disponível**
> Se preferir ler esta documentação em português brasileiro, há uma seção completa e detalhada no final deste documento.  
> 👉 [**Clique aqui para ir direto para a versão em Português**](#portuguese-version)

---

## <a id="table-of-contents"></a>📖 Table of Contents
1. [Core Features & Workflow](#core-features)
2. [Domain Architecture & Database Schema](#domain-architecture)
3. [Technology Stack](#technology-stack)
4. [Prerequisites & Setup](#prerequisites-setup)
5. [How to Run the Project](#how-to-run)
6. [API Specification & Endpoints](#api-specification)
   - [Standard API Response Shape](#api-response-shape)
   - [Validation and Server Errors](#error-responses)
   - [Authentication Domain (`api/Auth`)](#auth-domain)
   - [Rides Domain (`api/Rides`)](#rides-domain)
   - [Ride Requests Domain (`api/requests`)](#requests-domain)
   - [Users Domain (`api/users`)](#users-domain)
7. [Portuguese Translation Version](#portuguese-version)

---

## <a id="core-features"></a>🌟 Core Features & Workflow

The platform defines two major user roles based on their registration profile:
* **Drivers**: Users with registered vehicles who can create rides, specify origins/destinations, departure times, and manage passenger seat requests (accepting/rejecting them).
* **Passengers**: Authenticated users who can search for available rides, suggest meeting points, request seats, and track the status of their requests.

### Key Workflows:
1. **Academic Onboarding**: Sign up using standard details. Users who intend to drive must register their vehicle model, color, license plate and how many passenger seats it has (1–8). E-mails are case-insensitive: they are stored trimmed and in lowercase, so `Alex@...` and `alex@...` are the same account.
2. **Ride Creation**: Drivers register a ride with different origin and destination, a **future** departure time and 1 to 8 seats, never more than their vehicle's seat count. The system initializes the ride status to **Open ("Aberta")**. See [Departure time rules](#departure-time-rules).
   - **Overlapping rides**: two rides overlap when their departure times are **less than 1 hour apart** (exactly 1 hour is allowed). Only **Open** or **Full** rides count. A driver cannot create a ride that overlaps another ride of theirs or a ride where they have an **accepted** seat as a passenger.
3. **Seat Request**: Passengers browse available rides (only rides that have not departed yet) and request a seat. A request is created in **Pending ("Pendente")** status.
   - A passenger who **canceled** their request can request a seat on the same ride again.
   - A passenger whose request was **rejected** cannot request a seat on the same ride again.
   - A passenger may have several **pending** requests for overlapping rides, but cannot request a seat if they already have an **accepted** seat or offer a ride of their own less than 1 hour apart.
4. **Approval Cycle**: The driver views pending requests for their ride and responds. Requests can no longer be accepted once the ride has departed.
   - If accepted, the ride's available seats counter decrements. If available seats reach zero, the ride status auto-advances to **Full ("Lotada")**.
   - Before accepting, the API checks the overlap rules again for the passenger (they may have been accepted elsewhere or created a ride in the meantime). Once accepted, the passenger's other **pending** requests for overlapping rides are transitioned to **Canceled ("Cancelada")**; they can request those rides again if they cancel the accepted seat.
   - If rejected, the request status is updated to **Rejected ("Recusada")**, and the passenger is notified via the API status.
5. **Ride & Request Cancellation**: 
   - If a driver cancels a ride, its **pending** requests are transitioned to **Canceled ("Cancelada")**. **Accepted** requests stay **Accepted ("Aceita")** so they show up in the passengers' trip history; the ride status (`"Cancelada"`) tells the trip was canceled.
   - Requests for a completed or canceled ride can no longer be canceled by the passenger.
   - Only **Open** or **Full** rides can be canceled.
   - Passengers can cancel their seat requests, returning the seat back to the pool if already accepted. However, **accepted requests cannot be canceled if the ride's departure time is within 15 minutes**.
6. **Ride Completion**: A ride becomes **Completed ("Concluída")** in two ways:
   - **By the driver**: only **after the departure time**, and only for **Open** or **Full** rides.
   - **Automatically**: **3 hours after the departure time**, if the driver did not complete it. This is applied whenever the API lists rides or requests (no background job).
   - Accepted requests stay **Accepted ("Aceita")**; requests still **Pending** are transitioned to **Canceled ("Cancelada")**.
7. **Trip History**: Each user can list their completed and canceled rides, both as a driver and as a passenger (only rides where their seat was **accepted**), from the most recent to the oldest.
8. **Profile Management**: Users can update their name, WhatsApp and course; drivers can also update their vehicle data. E-mail and role (driver/passenger) cannot be changed.

---

## <a id="domain-architecture"></a>🗺️ Domain Architecture & Database Schema

The domain relationships are structured through three primary Entity Models under Entity Framework Core:

```mermaid
erDiagram
    USER ||--o{ RIDE : "offers (Driver)"
    USER ||--o{ RIDE_REQUEST : "makes (Passenger)"
    RIDE ||--o{ RIDE_REQUEST : "receives"

    USER {
        Guid Id PK
        string Name
        string Email
        string PasswordHash
        string WhatsApp
        string Course
        bool IsDriver
        string VehicleModel
        string VehicleColor
        string VehiclePlate
        int VehicleTotalSeats
        string RefreshToken
        DateTime RefreshTokenExpiryTime
    }

    RIDE {
        Guid Id PK
        Guid DriverId FK
        string Origin
        string Destination
        DateTime DepartureTime
        int TotalSeats
        int AvailableSeats
        string Status
    }

    RIDE_REQUEST {
        Guid Id PK
        Guid RideId FK
        Guid PassengerId FK
        string Status
        DateTime RequestDate
        string MeetingPointSuggestion
    }
```

### Domain Status Enums

#### 🚗 Ride Status (`RideStatus`)
* **Open ("Aberta")**: Ride has available seats and is visible to passengers.
* **Full ("Lotada")**: Ride has filled all available seats.
* **Completed ("Concluída")**: The trip has finished: completed by the driver after departure, or automatically 3 hours after departure.
* **Canceled ("Cancelada")**: The driver canceled the trip.

#### 📩 Ride Request Status (`RideRequestStatus`)
* **Pending ("Pendente")**: Request is awaiting driver's review.
* **Accepted ("Aceita")**: Driver approved the request; seat is reserved.
* **Rejected ("Recusada")**: Driver declined the request.
* **Canceled ("Cancelada")**: The passenger withdrew the request, or the API canceled it because it was still pending when the ride was canceled or completed, or when the passenger was accepted on an overlapping ride.

---

## <a id="technology-stack"></a>🛠️ Technology Stack
* **Runtime**: [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) (ASP.NET Core Web API)
* **Object-Relational Mapper**: [Entity Framework Core (EF Core)](https://learn.microsoft.com/en-us/ef/core/)
* **Database**: [PostgreSQL 18](https://www.postgresql.org/)
* **Containerization**: [Docker & Docker Compose](https://www.docker.com/) (runs the API, PostgreSQL and pgAdmin with a single command)
* **Authentication**: [JSON Web Tokens (JWT)](https://jwt.io/) with symmetric key signing and Refresh Token rotation.
* **API Documentation**: Swagger/OpenAPI UI.

---

## <a id="prerequisites-setup"></a>⚙️ Prerequisites & Setup

Ensure the following tools are installed:
* **Docker Engine & Docker Compose v2** (the `docker compose` command) — this is all you need to run the project.
* **.NET 10 SDK** and the EF CLI (`dotnet ef`) — only needed to run/debug the API outside Docker or to create new migrations.

### Environment Configuration (`.env`)
Copy `.env.example` to `.env` in the project root directory (next to `docker-compose.yaml`) and fill in the values:
```bash
cp .env.example .env
```

```env
# 1. PostgreSQL Database Credentials
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_DB=kombinado_db

# 2. pgAdmin Dashboard Credentials (Optional Database Viewer)
PGADMIN_DEFAULT_EMAIL=admin@kombinado.com
PGADMIN_DEFAULT_PASSWORD=admin

# 3. ASP.NET Core Connection String (only used when running the API outside Docker)
CONNECTION_STRING=Host=localhost;Database=kombinado_db;Username=postgres;Password=postgres;Port=5432;

# 4. JWT Authentication Details
JWT_SECRET=your_super_secret_jwt_key_here_must_be_long_enough_at_least_32_characters
JWT_EXPIRE_MINUTES=60
JWT_REFRESH_EXPIRE_DAYS=7
JWT_ISSUER=Kombinado
JWT_AUDIENCE=KombinadoApp
```
* `JWT_SECRET` must have **at least 32 characters**.
* Inside Docker Compose, the API builds its own connection string from the `POSTGRES_*` variables (pointing to the `db` service), so `CONNECTION_STRING` only matters for [Option 2](#run-locally).
* If a required variable is missing, `docker compose` stops before starting and tells you which one.

---

## <a id="how-to-run"></a>🚀 How to Run the Project

### Option 1 — Docker Compose (recommended)
A single command builds the API image, starts PostgreSQL and pgAdmin, waits until the database is healthy and **applies the EF Core migrations automatically**:
```bash
docker compose up -d --build
```

| Service | Address |
|---|---|
| API | `http://localhost:8080` |
| Swagger UI | `http://localhost:8080/swagger` |
| pgAdmin | `http://localhost:5050` |
| PostgreSQL | `localhost:5432` |

Useful commands:
```bash
docker compose logs -f api      # follow the API logs
docker compose up -d --build    # rebuild the API image after changing the code
docker compose down             # stop everything (database data is kept)
docker compose down -v          # stop everything and ERASE the database volume
```
> Without `--build`, Compose reuses the previously built image — code changes only show up after a rebuild.

### <a id="run-locally"></a>Option 2 — API on your machine (debugging in Rider / VS Code)
1. Start only the database:
   ```bash
   docker compose up -d db
   ```
2. Apply the migrations. Run it **from `Kombinado.Api/`**, because the API loads the `.env` from the parent directory:
   ```bash
   cd Kombinado.Api
   dotnet ef database update
   ```
3. Start the API with the **`http`** launch profile (in Rider, pick the `http` run configuration):
   ```bash
   dotnet run --launch-profile http
   ```
   The API runs at `http://localhost:5198` (Swagger: `http://localhost:5198/swagger`). Avoid the `https` profile: it redirects to a self-signed certificate that Postman and Android reject.

### <a id="mobile-app"></a>Connecting the Mobile App (`kombinado-expo`)
The API started by Docker Compose listens on all network interfaces, so the app can reach it. Set `EXPO_PUBLIC_API_URL` in the app's `.env`:
* **Android emulator**: `http://10.0.2.2:8080`
* **Physical device (same Wi-Fi)**: `http://<your-machine-LAN-IP>:8080`

When using Option 2, start the API with `dotnet run --launch-profile http --urls "http://0.0.0.0:5198"` and use port `5198` instead.

---

## <a id="api-specification"></a>🔌 API Specification & Endpoints

### <a id="api-response-shape"></a>Standard API Response Shape
All endpoints implement a standardized payload envelope:
```json
{
  "success": true,
  "message": "Operation completed successfully.",
  "data": null,
  "statusCode": 200
}
```

### <a id="error-responses"></a>Validation and Server Errors
Errors use the same envelope, with `success: false`, `data: null` and a message in Portuguese that the app can show to the user.
* **`400` — invalid request body**: an empty body, malformed JSON, a field with the wrong type (e.g. `"totalSeats": "abc"`) or an invalid id in the URL returns:
  ```json
  {
    "success": false,
    "message": "Dados da requisição inválidos. Verifique se o corpo é um JSON válido e se os campos têm o tipo correto. Campo: totalSeats.",
    "data": null,
    "statusCode": 400
  }
  ```
  The ` Campo: <field>.` suffix is added when the invalid JSON field can be identified. Missing or blank fields are validated by each endpoint, with the specific messages listed in its **Errors**.
* **`500` — unexpected error**: returns `"Ocorreu um erro interno no servidor. Tente novamente mais tarde."`. The exception is logged with the HTTP method, path, `TraceId` and user id. Check the API logs: `docker compose logs -f api` locally, or the App Service **Log stream** on Azure.

---

### <a id="auth-domain"></a>1. Authentication Domain (`api/Auth`)
Endpoints used to handle user onboarding, token issuance, and token refresh. These do not require authentication, except `GET /api/Auth/me`.

#### User Sign-up (`POST /api/Auth/signup`)
Registers a new passenger or driver account.
* **Payload Structure (`SignupRequestDto`)**:
  ```json
  {
    "name": "Alex Smith",
    "email": "alex.smith@academic.edu",
    "password": "StrongPassword123!",
    "whatsApp": "34999998888",
    "course": "Computer Science",
    "isDriver": true,
    "vehicleModel": "Toyota Corolla",
    "vehicleColor": "Silver",
    "vehiclePlate": "ABC1D23",
    "vehicleTotalSeats": 4
  }
  ```
  *(Note: Vehicle details are optional but required if `isDriver` is set to `true`. `vehicleTotalSeats` is the number of passenger seats, from 1 to 8, not counting the driver).*
  *(Note: The e-mail is trimmed and converted to lowercase before validation and storage; login accepts any casing).*
  *(Note: Name, course and vehicle data follow the same rules as [Update My Profile](#profile-field-rules): text is trimmed, the WhatsApp mask is removed and the plate is stored in uppercase without `-`. Vehicle fields are ignored for passengers).*
* **Response (Success `200 OK`)**: No tokens are returned — call the login endpoint afterwards.
  ```json
  {
    "success": true,
    "message": "Cadastro realizado com sucesso!",
    "data": null,
    "statusCode": 200
  }
  ```
* **Errors**: `400` with one of the messages below (validated in this order):
  - `"É necessário um e-mail institucional do IFTM (@estudante.iftm.edu.br)."`
  - Name, WhatsApp, course and, for drivers, vehicle data: the same messages as [Update My Profile](#update-profile-errors) (e.g. `"Informe um WhatsApp válido com DDD (10 ou 11 dígitos, sem o +55)."` or `"O número de vagas do veículo deve ser entre 1 e 8."`).
  - `"Este e-mail já está cadastrado."`
  - `"A senha deve ter no mínimo 8 caracteres."` / `"A senha deve conter pelo menos uma letra maiúscula e um número."`

#### User Login (`POST /api/Auth/login`)
Authenticates an existing user and returns JWT credentials.
* **Payload Structure (`LoginRequestDto`)**:
  ```json
  {
    "email": "alex.smith@academic.edu",
    "password": "StrongPassword123!"
  }
  ```
* **Response (Success `200 OK`)**: Returns a payload matching the sign-up output.

#### Token Refresh (`POST /api/Auth/refresh`)
Issues a new JWT Access Token when expired by providing a valid Refresh Token.
* **Payload Structure (`RefreshTokenRequestDto`)**:
  ```json
  {
    "accessToken": "eyJhbGciOi...",
    "refreshToken": "7c9f8d..."
  }
  ```
* **Response (Success `200 OK`)**: Generates and returns a rotated token set in the same envelope.
* **Errors**: `401` — `"Sessão expirada. Por favor, faça login novamente."` when the access token is malformed or was not signed by this API, or when the refresh token does not match the user's current one or has expired. `400` — `"Token inválido."` when the access token has no e-mail claim.

#### <a id="get-my-profile"></a>Get My Profile (`GET /api/Auth/me`)
*🔒 **Requires Authenticated User***
Returns the authenticated user's profile. Vehicle fields are `null` for passengers, and `vehicleTotalSeats` is also `null` for drivers registered before this field existed.
* **Response (Success `200 OK`)**:
  ```json
  {
    "success": true,
    "message": "Perfil recuperado com sucesso.",
    "data": {
      "id": "3c536c47-22e8-4000-9d4d-24022b92ba6f",
      "name": "Alex Smith",
      "email": "alex.smith@estudante.iftm.edu.br",
      "course": "Computer Science",
      "whatsApp": "34999998888",
      "isDriver": true,
      "vehicleModel": "Toyota Corolla",
      "vehicleColor": "Silver",
      "vehiclePlate": "ABC1D23",
      "vehicleTotalSeats": 4
    },
    "statusCode": 200
  }
  ```
* **Errors**: `404` — `"Usuário não encontrado."` when the authenticated user no longer exists in the database.

---

### <a id="rides-domain"></a>2. Rides Domain (`api/Rides`)
These endpoints manage ride postings and require `Authorization: Bearer <token>`. Driver-exclusive endpoints validate the claims via a policy.

`RideResponseDto` includes `driverName` (string): the driver's name from their user record. It is populated in `POST /api/Rides`, `GET /api/Rides` and `GET /api/Rides/me/driving`. This is a response-only field; clients do not send it when creating a ride.

#### Create a Ride (`POST /api/Rides`)
*🔒 **Requires Driver Role (`DriverOnly` Policy)***
* **Payload Structure (`CreateRideDto`)**:
  ```json
  {
    "origin": "Main Campus - Gate A",
    "destination": "Downtown Terminal",
    "departureTime": "2026-06-01T15:30:00",
    "totalSeats": 4
  }
  ```
* <a id="departure-time-rules"></a>**Departure time rules**:
  | Format sent | How it is interpreted |
  |---|---|
  | No offset — `"2026-06-01T15:30:00"` | **Brasília time** (`America/Sao_Paulo`), converted to UTC |
  | With offset — `"2026-06-01T15:30:00-03:00"` | Converted to UTC using the given offset |
  | UTC — `"2026-06-01T18:30:00Z"` | Stored as is |

  The departure time is always stored and **returned in UTC** (`Z` suffix) — clients must convert it to local time for display. The three examples above represent the same instant.
* **Errors**: `400` with one of the messages below (validated in this order):
  - `"Informe a origem e o destino da carona."` when `origin` or `destination` is missing or blank (both are trimmed).
  - `"A origem e o destino devem ter no máximo 200 caracteres."`
  - `"A origem e o destino devem ser diferentes."` (case-insensitive comparison).
  - `"O horário de partida deve ser uma data futura."` when the departure time is not in the future.
  - `"A carona deve oferecer entre 1 e 8 vagas."` when `totalSeats` is out of range.
  - `"A carona não pode oferecer mais vagas do que o seu veículo possui (4)."` when `totalSeats` is greater than the driver's `vehicleTotalSeats` (drivers registered before this field existed are only limited to 8).
  - `"Você já oferece uma carona com saída em 17/12 às 18:30. Suas caronas precisam ter pelo menos 1 hora de diferença."` when the driver has another **Open** or **Full** ride less than 1 hour apart.
  - `"Você tem vaga aceita em uma carona com saída em 17/12 às 18:30. Suas caronas precisam ter pelo menos 1 hora de diferença."` when the driver has an **accepted** seat as a passenger in a ride less than 1 hour apart.

  The time in these messages is the conflicting ride's departure in Brasília time.

  `404` — `"Motorista não encontrado."` when the authenticated user no longer exists in the database.
* **Response (Success `201 Created`)**:
  ```json
  {
    "success": true,
    "message": "Ride created successfully.",
    "data": {
      "id": "a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d",
      "driverName": "Jane Doe",
      "origin": "Main Campus - Gate A",
      "destination": "Downtown Terminal",
      "departureTime": "2026-06-01T18:30:00Z",
      "totalSeats": 4,
      "availableSeats": 4,
      "status": "Aberta"
    },
    "statusCode": 201
  }
  ```

#### Get Available Rides (`GET /api/Rides`)
*🔒 **Requires Authenticated User***
Lists all rides in **Open ("Aberta")** status with available seats and a departure time still in the future, excluding rides offered by the active user.
* **Response (Success `200 OK`)**:
  ```json
  {
    "success": true,
    "message": "Available rides retrieved successfully.",
    "data": [
      {
        "id": "a1b2c3d4-e5f6-...",
        "driverName": "Jane Doe",
        "origin": "Main Campus",
        "destination": "Downtown",
        "departureTime": "2026-06-01T18:30:00Z",
        "totalSeats": 4,
        "availableSeats": 2,
        "status": "Aberta",
        "vehicleModel": "Honda Civic",
        "vehicleColor": "Black",
        "vehiclePlate": "XYZ9W87"
      }
    ],
    "statusCode": 200
  }
  ```

#### Get My Offered Rides (`GET /api/Rides/me/driving`)
*🔒 **Requires Driver Role (`DriverOnly` Policy)***
Lists all rides offered by the logged-in driver.
Each ride includes `driverName`, containing the logged-in driver's registered name.
* **Response (Success `200 OK`)**: Same payload format as `GET /api/Rides`.

#### Trip History (`GET /api/Rides/history`)
*🔒 **Requires Authenticated User** (drivers and passengers)*
Lists the logged-in user's **completed** (`"Concluída"`) and **canceled** (`"Cancelada"`) rides, ordered by departure time from the most recent to the oldest.
* **As a driver**: every completed or canceled ride they offered.
* **As a passenger**: only rides where their request was **accepted**. Pending requests, rejected requests and seats the passenger canceled are not included.
* Rides that departed more than 3 hours ago are completed automatically before the list is built.
* **Fields**: `role` is `"Motorista"` or `"Passageiro"`; `status` is the ride status; `passengersCount` is the number of accepted passengers; vehicle fields come from the driver.
* **Response (Success `200 OK`)**:
  ```json
  {
    "success": true,
    "message": "Histórico de viagens recuperado com sucesso.",
    "data": [
      {
        "id": "a1b2c3d4-e5f6-...",
        "role": "Passageiro",
        "driverName": "Jane Doe",
        "origin": "Main Campus",
        "destination": "Downtown",
        "departureTime": "2026-06-01T18:30:00Z",
        "status": "Concluída",
        "passengersCount": 3,
        "vehicleModel": "Honda Civic",
        "vehicleColor": "Black",
        "vehiclePlate": "XYZ9W87"
      }
    ],
    "statusCode": 200
  }
  ```

#### Cancel a Ride (`PATCH /api/Rides/{rideId}/cancel`)
*🔒 **Requires Driver Role (`DriverOnly` Policy)***
Cancels a specific ride and sets its status to `"Cancelada"`. Pending requests become `"Cancelada"`; accepted requests stay `"Aceita"` (kept for the trip history).
* **Response (Success `200 OK`)**:
  ```json
  {
    "success": true,
    "message": "Ride canceled successfully.",
    "data": null,
    "statusCode": 200
  }
  ```
* **Errors**: `400` — `"Apenas caronas abertas ou lotadas podem ser canceladas."` when the ride is already completed or canceled.

#### Complete a Ride (`PATCH /api/Rides/{rideId}/complete`)
*🔒 **Requires Driver Role (`DriverOnly` Policy)***
Completes a ride after its departure time and sets its status to `"Concluída"`. Accepted requests are kept as `"Aceita"`; pending requests become `"Cancelada"`. Rides not completed by the driver are completed automatically 3 hours after departure.
* **Business rules / Errors** (`400` unless noted):
  | Situation | Message |
  |---|---|
  | Ride not found (`404`) | `"Carona não encontrada."` |
  | Ride belongs to another driver (`403`) | `"Você não tem permissão para encerrar esta carona."` |
  | Ride is not **Open** or **Full** (already completed or canceled) | `"Apenas caronas abertas ou lotadas podem ser encerradas."` |
  | Departure time has not been reached yet | `"A carona só pode ser encerrada depois do horário de saída."` |
* **Response (Success `200 OK`)**:
  ```json
  {
    "success": true,
    "message": "Carona encerrada com sucesso.",
    "data": null,
    "statusCode": 200
  }
  ```

---

### <a id="requests-domain"></a>3. Ride Requests Domain (`api/requests`)
Endpoints allowing passengers to coordinate seat booking, and drivers to review and approve/reject bookings. Requires `Authorization: Bearer <token>`.

#### Request a Seat (`POST /api/requests/ride/{rideId}`)
*🔒 **Requires Authenticated User***
Allows a passenger to request a seat on a ride.
* **Payload Structure (`CreateRideRequestDto`)**:
  ```json
  {
    "meetingPointSuggestion": "In front of the library building"
  }
  ```
* **Business rules / Errors** (`400` unless noted):
  | Situation | Message |
  |---|---|
  | Ride not found (`404`) | `"Carona não encontrada."` |
  | Ride is not open or has no seats | `"Carona não está disponível para solicitações."` |
  | Ride has already departed | `"Esta carona já partiu."` |
  | Passenger is the ride's driver | `"Você não pode solicitar vaga em sua própria carona."` |
  | Passenger has a **pending** or **accepted** request for this ride | `"Você já solicitou uma vaga para esta carona."` |
  | Passenger's request for this ride was **rejected** | `"Sua solicitação para esta carona foi recusada pelo motorista."` |
  | `meetingPointSuggestion` longer than 250 characters | `"A sugestão de ponto de encontro deve ter no máximo 250 caracteres."` |
  | Passenger has an **accepted** seat in a ride less than 1 hour apart | `"Você já tem vaga aceita em uma carona com saída em 17/12 às 18:30, a menos de 1 hora desta."` |
  | Passenger offers an **Open** or **Full** ride less than 1 hour apart | `"Você oferece uma carona com saída em 17/12 às 18:30, a menos de 1 hora desta."` |

  A previously **canceled** request does not block a new one. **Pending** requests for overlapping rides are allowed. `meetingPointSuggestion` is optional: it is trimmed, and a blank value is stored as `null`.
* **Response (Success `200 OK`)**:
  ```json
  {
    "success": true,
    "message": "Ride request submitted successfully.",
    "data": {
      "id": "8f9e0d1a-2b3c-...",
      "passengerName": "John Doe",
      "status": "Pendente",
      "meetingPointSuggestion": "In front of the library building",
      "phoneNumber": null
    },
    "statusCode": 200
  }
  ```

#### Get My Requests (`GET /api/requests/me`)
*🔒 **Requires Authenticated User***
Retrieves all requests made by the logged-in passenger.
* **Response (Success `200 OK`)**:
  ```json
  {
    "success": true,
    "message": "Your ride requests retrieved successfully.",
    "data": [
      {
        "id": "8f9e0d1a-2b3c-...",
        "rideId": "a1b2c3d4-e5f6-...",
        "driverName": "Jane Doe",
        "status": "Pendente",
        "meetingPointSuggestion": "In front of the library building",
        "phoneNumber": null,
        "origin": "Main Campus",
        "destination": "Downtown",
        "departureTime": "2026-06-01T18:30:00Z",
        "rideStatus": "Aberta",
        "vehicleModel": "Honda Civic",
        "vehicleColor": "Black",
        "vehiclePlate": "XYZ9W87"
      }
    ],
    "statusCode": 200
  }
  ```
  Canceled requests are not listed. `rideStatus` is the ride status: an `"Aceita"` request with `rideStatus` `"Cancelada"` means the driver canceled the ride, and `"Concluída"` means the trip has finished.

#### Cancel Request (`PATCH /api/requests/{requestId}/cancel`)
*🔒 **Requires Authenticated User***
Allows a passenger to retract a pending or accepted seat request.
* **Response (Success `200 OK`)**:
  ```json
  {
    "success": true,
    "message": "Ride request canceled successfully.",
    "data": null,
    "statusCode": 200
  }
  ```
* **Errors**: `400` — `"Não é possível cancelar uma solicitação de uma carona encerrada ou cancelada."` when the ride is already completed or canceled.

#### Get Requests for a Ride (`GET /api/requests/ride/{rideId}`)
*🔒 **Requires Driver Role (`DriverOnly` Policy)***
Retrieves all requests submitted by passengers for a ride offered by this driver.
* **Response (Success `200 OK`)**: Returns a list of requests submitted for the specified ride.

#### Respond to Seat Request (`PATCH /api/requests/{requestId}/respond`)
*🔒 **Requires Driver Role (`DriverOnly` Policy)***
Allows a driver to accept or decline a passenger's seat booking request.
* **Payload Structure (`RespondRequestDto`)**:
  ```json
  {
    "accept": true
  }
  ```
* **Response (Success `200 OK`)**:
  ```json
  {
    "success": true,
    "message": "Request status updated successfully.",
    "data": null,
    "statusCode": 200
  }
  ```
  *(Status transitions to `"Aceita"` if accepted, or `"Recusada"` if `accept` is false).*
  When a request is accepted, the passenger's other **pending** requests for rides less than 1 hour apart become `"Cancelada"`.
* **Errors** when accepting (`400`); rejecting has none of these checks:
  - `"Não é possível aceitar esta solicitação, pois a carona já partiu."` after the ride's departure time.
  - `"Este passageiro já tem vaga aceita em outra carona em horário próximo (menos de 1 hora de diferença)."`
  - `"Este passageiro oferece uma carona em horário próximo (menos de 1 hora de diferença)."`

  These messages do not show the passenger's other ride, to keep their schedule private.

---

### <a id="users-domain"></a>4. Users Domain (`api/users`)
Endpoints for the authenticated user's own account. They require `Authorization: Bearer <token>`.

#### Update My Profile (`PUT /api/users/profile`)
*🔒 **Requires Authenticated User***
Replaces the editable profile data of the authenticated user. Send **all** fields: this is a full update, not a partial one. To read the current profile, use [`GET /api/Auth/me`](#get-my-profile).
* **Payload Structure (`UpdateProfileRequestDto`)**:
  ```json
  {
    "name": "Alex Smith",
    "whatsApp": "34999998888",
    "course": "Computer Science",
    "vehicleModel": "Toyota Corolla",
    "vehicleColor": "Silver",
    "vehiclePlate": "ABC1D23",
    "vehicleTotalSeats": 4
  }
  ```
* <a id="profile-field-rules"></a>**Field rules** (also applied on [sign-up](#auth-domain)):
  | Field | Rule |
  |---|---|
  | `name` | Required, trimmed, up to 100 characters |
  | `whatsApp` | Area code + number, **without** `+55`. Formatting is removed (`"(34) 99999-8888"` → `"34999998888"`) and it must have 10 or 11 digits |
  | `course` | Required, trimmed, up to 100 characters |
  | `vehicleModel` / `vehicleColor` | **Drivers only.** Required, up to 50 / 30 characters |
  | `vehiclePlate` | **Drivers only.** Old (`ABC1234`) or Mercosul (`ABC1D23`) format, stored in uppercase without `-` |
  | `vehicleTotalSeats` | **Drivers only.** Passenger seats, from 1 to 8 (driver not included) |

  Vehicle fields are ignored for passengers. E-mail and role (`isDriver`) cannot be changed. A new `vehicleTotalSeats` only applies to rides created afterwards. The `name` claim inside the current JWT is only refreshed on the next login or token refresh, so reload the profile with `GET /api/Auth/me` after updating.
* **Response (Success `200 OK`)**: Returns the updated profile, in the same shape as `GET /api/Auth/me`.
  ```json
  {
    "success": true,
    "message": "Perfil atualizado com sucesso.",
    "data": {
      "id": "3c536c47-22e8-4000-9d4d-24022b92ba6f",
      "name": "Alex Smith",
      "email": "alex.smith@estudante.iftm.edu.br",
      "course": "Computer Science",
      "whatsApp": "34999998888",
      "isDriver": true,
      "vehicleModel": "Toyota Corolla",
      "vehicleColor": "Silver",
      "vehiclePlate": "ABC1D23",
      "vehicleTotalSeats": 4
    },
    "statusCode": 200
  }
  ```
* <a id="update-profile-errors"></a>**Errors**: `400` with one of the messages below (validated in this order):
  - `"O nome é obrigatório e deve ter no máximo 100 caracteres."`
  - `"Informe um WhatsApp válido com DDD (10 ou 11 dígitos, sem o +55)."`
  - `"O curso é obrigatório e deve ter no máximo 100 caracteres."`
  - `"Motoristas precisam informar o Modelo, Cor e Placa do veículo."`
  - `"O modelo do veículo deve ter no máximo 50 caracteres."` / `"A cor do veículo deve ter no máximo 30 caracteres."`
  - `"Placa inválida. Use o formato ABC1234 ou ABC1D23."`
  - `"O número de vagas do veículo deve ser entre 1 e 8."`

  `401` — missing or invalid token. `404` — `"Usuário não encontrado."` when the authenticated user no longer exists.

---

## <a id="portuguese-version"></a>🇧🇷 Kombinado API (Versão em Português)

<details>
<summary><b>Clique para expandir a documentação em Português brasileiro</b></summary>

A API do Kombinado é o serviço de backend corporativo da plataforma de carona acadêmica **Kombinado**. Desenvolvido com foco no ambiente universitário, o ecossistema permite que estudantes com e-mail institucional compartilhem suas rotas diárias de deslocamento. Ao otimizar o transporte acadêmico, o serviço reduz custos, alivia o tráfego nos estacionamentos internos e apoia as diretrizes de mobilidade sustentável da instituição.

---

## <a id="pt-indice"></a>📖 Índice
1. [Funcionalidades e Fluxo Principal](#pt-funcionalidades)
2. [Arquitetura de Domínio e Banco de Dados](#pt-arquitetura)
3. [Stack Tecnológico](#pt-stack)
4. [Pré-requisitos e Configuração](#pt-prerequisitos)
5. [Como Rodar o Projeto](#pt-como-rodar)
6. [Especificação dos Endpoints da API](#pt-especificacao)

---

## <a id="pt-funcionalidades"></a>Funcionalidades e Fluxo Principal

O sistema reconhece dois perfis de usuários devidamente autenticados:
* **Motoristas**: Usuários que registram dados de veículos e podem cadastrar ofertas de viagens contendo origem, destino, horário de partida e assentos disponíveis. Além disso, gerenciam quem entra no veículo aprovando ou rejeitando solicitações.
* **Passageiros**: Usuários que pesquisam caronas ativas que atendam aos seus destinos, solicitam reservas, propõem pontos de encontro e acompanham o status das suas solicitações.

### Ciclo Operacional:
1. **Cadastro Completo**: Criação da conta com curso acadêmico e contato telefônico. Perfis de motoristas incluem modelo, cor e placa do veículo e quantas vagas ele tem para passageiros (de 1 a 8). O e-mail não diferencia maiúsculas de minúsculas: ele é salvo sem espaços e em minúsculas, então `Maria@...` e `maria@...` são a mesma conta.
2. **Postagem de Carona**: Um motorista cria uma carona com origem e destino diferentes, horário de partida **no futuro** e de 1 a 8 vagas, sem passar do número de vagas do seu veículo. O sistema cria a viagem sob o estado **Aberta**. Veja as [regras do horário de partida](#pt-regras-horario).
   - **Caronas sobrepostas**: duas caronas se sobrepõem quando os horários de partida estão a **menos de 1 hora** um do outro (exatamente 1 hora é permitido). Só contam caronas **Abertas** ou **Lotadas**. O motorista não pode criar uma carona sobreposta a outra carona dele nem a uma carona em que tem vaga **aceita** como passageiro.
3. **Solicitação de Assento**: Um passageiro localiza a carona (apenas caronas que ainda não partiram aparecem) e submete uma solicitação de reserva informando sugestões de embarque. O pedido entra em status **Pendente**.
   - Quem **cancelou** a própria solicitação pode solicitar vaga novamente na mesma carona.
   - Quem teve a solicitação **recusada** não pode solicitar vaga novamente na mesma carona.
   - O passageiro pode ter várias solicitações **pendentes** em caronas sobrepostas, mas não pode pedir vaga se já tiver uma vaga **aceita** ou oferecer uma carona própria a menos de 1 hora.
4. **Avaliação do Motorista**: O motorista analisa a solicitação pendente através da API (não é possível aceitar solicitações depois que a carona partiu):
   - Se **Aceitar**, a vaga é reservada e o número de assentos disponíveis da carona diminui. Caso as vagas cheguem a zero, o status da carona muda para **Lotada**.
   - Antes de aceitar, a API confere de novo as regras de sobreposição para o passageiro (ele pode ter sido aceito em outra carona ou criado uma carona nesse meio-tempo). Depois do aceite, as outras solicitações **pendentes** do passageiro em caronas sobrepostas passam para **Cancelada**; ele pode pedir vaga nelas de novo se cancelar a vaga aceita.
   - Se **Recusar**, o status da solicitação atualiza para **Recusada**, permitindo ao passageiro buscar outras opções.
5. **Políticas de Cancelamento**:
   - Se o motorista cancelar a carona, as solicitações **pendentes** passam para **Cancelada**. As **aceitas** continuam **Aceita**, para aparecerem no histórico de viagens dos passageiros; o status da carona (`"Cancelada"`) indica que a viagem foi cancelada.
   - Solicitações de uma carona concluída ou cancelada não podem mais ser canceladas pelo passageiro.
   - Só caronas **Abertas** ou **Lotadas** podem ser canceladas.
   - O passageiro pode remover sua própria reserva, devolvendo a vaga para a carona caso já tenha sido aceita. No entanto, **solicitações aceitas não podem ser canceladas se faltarem menos de 15 minutos para o horário de partida**.
6. **Encerramento da Carona**: Uma carona passa a ser **Concluída** de duas formas:
   - **Pelo motorista**: só **depois do horário de partida**, e só para caronas **Abertas** ou **Lotadas**.
   - **Automaticamente**: **3 horas depois do horário de partida**, se o motorista não encerrar. A regra é aplicada sempre que a API lista caronas ou solicitações (sem tarefa em segundo plano).
   - Solicitações **Aceitas** continuam **Aceita**; as que ainda estavam **Pendentes** passam para **Cancelada**.
7. **Histórico de Viagens**: Cada usuário pode listar suas caronas concluídas e canceladas, como motorista e como passageiro (só as caronas em que sua vaga foi **aceita**), da mais recente para a mais antiga.
8. **Gestão do Perfil**: O usuário pode atualizar nome, WhatsApp e curso; motoristas também podem atualizar os dados do veículo. E-mail e perfil (motorista/passageiro) não podem ser alterados.

---

## <a id="pt-arquitetura"></a>Arquitetura de Domínio e Banco de Dados

Os relacionamentos de dados estruturados pelas entidades do Entity Framework Core são ilustrados abaixo:

```mermaid
erDiagram
    USER ||--o{ RIDE : "oferece (Motorista)"
    USER ||--o{ RIDE_REQUEST : "solicita (Passageiro)"
    RIDE ||--o{ RIDE_REQUEST : "recebe"

    USER {
        Guid Id PK
        string Name
        string Email
        string PasswordHash
        string WhatsApp
        string Course
        bool IsDriver
        string VehicleModel
        string VehicleColor
        string VehiclePlate
        int VehicleTotalSeats
        string RefreshToken
        DateTime RefreshTokenExpiryTime
    }

    RIDE {
        Guid Id PK
        Guid DriverId FK
        string Origin
        string Destination
        DateTime DepartureTime
        int TotalSeats
        int AvailableSeats
        string Status
    }

    RIDE_REQUEST {
        Guid Id PK
        Guid RideId FK
        Guid PassengerId FK
        string Status
        DateTime RequestDate
        string MeetingPointSuggestion
    }
```

### Estados do Sistema

#### Status da Carona (`RideStatus`)
* **Aberta**: Possui assentos disponíveis e pode ser solicitada por passageiros.
* **Lotada**: Atingiu o limite máximo de assentos ocupados.
* **Concluída**: Viagem finalizada: encerrada pelo motorista depois da partida ou automaticamente 3 horas após a partida.
* **Cancelada**: Viagem descontinuada pelo motorista.

#### Status da Solicitação (`RideRequestStatus`)
* **Pendente**: Aguardando a aprovação do motorista.
* **Aceita**: Aprovada pelo motorista, assento assegurado.
* **Recusada**: Indeferida pelo motorista.
* **Cancelada**: O passageiro desistiu do pedido, ou a API o cancelou porque ainda estava pendente quando a carona foi cancelada ou concluída, ou quando o passageiro foi aceito em uma carona sobreposta.

---

## <a id="pt-stack"></a>Stack Tecnológico
* **Ambiente de Execução**: [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) (ASP.NET Core Web API)
* **Mapeamento Objeto-Relacional**: [Entity Framework Core (EF Core)](https://learn.microsoft.com/en-us/ef/core/)
* **Banco de Dados**: [PostgreSQL 18](https://www.postgresql.org/)
* **Containers**: [Docker & Docker Compose](https://www.docker.com/) (sobe a API, o PostgreSQL e o pgAdmin com um único comando)
* **Segurança e Login**: [JSON Web Tokens (JWT)](https://jwt.io/) com chaves simétricas e fluxo de Refresh Token rotativo.
* **Interface Interativa**: Swagger UI/OpenAPI.

---

## <a id="pt-prerequisitos"></a>Pré-requisitos e Configuração

Certifique-se de instalar as dependências locais:
* **Docker & Docker Compose v2** (comando `docker compose`) — é tudo o que você precisa para rodar o projeto.
* **.NET 10 SDK** e a CLI `dotnet ef` — necessários apenas para rodar/depurar a API fora do Docker ou criar novas migrações.

### Variáveis de Ambiente (.env)
Copie o `.env.example` para `.env` na raiz do repositório (diretório que contém o `docker-compose.yaml`) e preencha os valores:
```bash
cp .env.example .env
```

```env
# 1. Credenciais do Banco PostgreSQL
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_DB=kombinado_db

# 2. Painel pgAdmin (Opcional - Visualizador de Dados)
PGADMIN_DEFAULT_EMAIL=admin@kombinado.com
PGADMIN_DEFAULT_PASSWORD=admin

# 3. Connection String (usada apenas ao rodar a API fora do Docker)
CONNECTION_STRING=Host=localhost;Database=kombinado_db;Username=postgres;Password=postgres;Port=5432;

# 4. Configurações de Assinatura do JWT
JWT_SECRET=sua_chave_secreta_jwt_aqui_deve_ser_longa_e_segura_com_no_minimo_32_caracteres
JWT_EXPIRE_MINUTES=60
JWT_REFRESH_EXPIRE_DAYS=7
JWT_ISSUER=Kombinado
JWT_AUDIENCE=KombinadoApp
```
* O `JWT_SECRET` precisa ter **no mínimo 32 caracteres**.
* Dentro do Docker Compose, a API monta a própria connection string a partir das variáveis `POSTGRES_*` (apontando para o serviço `db`), então o `CONNECTION_STRING` só importa na [Opção 2](#pt-rodar-local).
* Se faltar alguma variável obrigatória, o `docker compose` para antes de subir e informa qual é.

---

## <a id="pt-como-rodar"></a>Como Rodar o Projeto

### Opção 1 — Docker Compose (recomendado)
Um único comando gera a imagem da API, sobe o PostgreSQL e o pgAdmin, aguarda o banco ficar saudável e **aplica as migrações do EF Core automaticamente**:
```bash
docker compose up -d --build
```

| Serviço | Endereço |
|---|---|
| API | `http://localhost:8080` |
| Swagger UI | `http://localhost:8080/swagger` |
| pgAdmin | `http://localhost:5050` |
| PostgreSQL | `localhost:5432` |

Comandos úteis:
```bash
docker compose logs -f api      # acompanhar os logs da API
docker compose up -d --build    # gerar a imagem da API de novo após alterar o código
docker compose down             # parar tudo (os dados do banco são mantidos)
docker compose down -v          # parar tudo e APAGAR o volume do banco
```
> Sem o `--build`, o Compose reaproveita a imagem gerada anteriormente — alterações no código só aparecem depois de gerar a imagem de novo.

### <a id="pt-rodar-local"></a>Opção 2 — API na sua máquina (depuração no Rider / VS Code)
1. Suba apenas o banco:
   ```bash
   docker compose up -d db
   ```
2. Aplique as migrações. Rode **dentro de `Kombinado.Api/`**, pois a API carrega o `.env` do diretório pai:
   ```bash
   cd Kombinado.Api
   dotnet ef database update
   ```
3. Inicie a API com o perfil **`http`** (no Rider, escolha a configuração de execução `http`):
   ```bash
   dotnet run --launch-profile http
   ```
   A API roda em `http://localhost:5198` (Swagger: `http://localhost:5198/swagger`). Evite o perfil `https`: ele redireciona para um certificado autoassinado que o Postman e o Android recusam.

### <a id="pt-app-mobile"></a>Conectando o Aplicativo Mobile (`kombinado-expo`)
A API iniciada pelo Docker Compose escuta em todas as interfaces de rede, então o app consegue acessá-la. Configure o `EXPO_PUBLIC_API_URL` no `.env` do app:
* **Emulador Android**: `http://10.0.2.2:8080`
* **Celular físico (mesma rede Wi-Fi)**: `http://<IP-da-sua-máquina-na-rede>:8080`

Ao usar a Opção 2, inicie a API com `dotnet run --launch-profile http --urls "http://0.0.0.0:5198"` e use a porta `5198`.

---

## <a id="pt-especificacao"></a>Especificação dos Endpoints da API

### Envelope Padrão de Resposta
Todas as saídas de requisição seguem o contrato estruturado abaixo:
```json
{
  "success": true,
  "message": "Operação realizada com sucesso.",
  "data": null,
  "statusCode": 200
}
```

### <a id="pt-erros"></a>Erros de Validação e do Servidor
Os erros usam o mesmo envelope, com `success: false`, `data: null` e uma mensagem em português que o app pode exibir ao usuário.
* **`400` — corpo da requisição inválido**: corpo vazio, JSON malformado, campo com tipo errado (ex.: `"totalSeats": "abc"`) ou id inválido na URL retornam:
  ```json
  {
    "success": false,
    "message": "Dados da requisição inválidos. Verifique se o corpo é um JSON válido e se os campos têm o tipo correto. Campo: totalSeats.",
    "data": null,
    "statusCode": 400
  }
  ```
  O sufixo ` Campo: <campo>.` é adicionado quando é possível identificar o campo inválido do JSON. Campos ausentes ou em branco são validados por cada endpoint, com as mensagens específicas listadas em **Erros**.
* **`500` — erro inesperado**: retorna `"Ocorreu um erro interno no servidor. Tente novamente mais tarde."`. A exceção é registrada em log com o método HTTP, a rota, o `TraceId` e o id do usuário. Consulte os logs da API: `docker compose logs -f api` localmente, ou o **Log stream** do App Service no Azure.

---

### Domínio de Autenticação (`api/Auth`)
Processos públicos para registro de novas credenciais, login de usuários e renovação de tokens de acesso vencidos. A exceção é o `GET /api/Auth/me`, que exige token.

#### Cadastro de Usuário (`POST /api/Auth/signup`)
Criação de novos registros para passageiros ou motoristas.
* **Corpo da Requisição (`SignupRequestDto`)**:
  ```json
  {
    "name": "Maria Silva",
    "email": "maria.silva@academic.edu",
    "password": "SenhaSegura123!",
    "whatsApp": "34999998888",
    "course": "Engenharia de Software",
    "isDriver": true,
    "vehicleModel": "Toyota Corolla",
    "vehicleColor": "Prata",
    "vehiclePlate": "ABC1D23",
    "vehicleTotalSeats": 4
  }
  ```
  *(Nota: Atributos do veículo são opcionais, exceto se `isDriver` for definido como `true`. `vehicleTotalSeats` é o número de vagas para passageiros, de 1 a 8, sem contar o motorista).*
  *(Nota: O e-mail é convertido para minúsculas e sem espaços antes da validação e do armazenamento; o login aceita qualquer combinação de maiúsculas/minúsculas).*
  *(Nota: Nome, curso e dados do veículo seguem as mesmas regras do [Atualizar Meu Perfil](#pt-regras-perfil): os textos ficam sem espaços nas pontas, a máscara do WhatsApp é removida e a placa é salva em maiúsculas e sem `-`. Os campos do veículo são ignorados para passageiros).*
* **Resposta de Sucesso (`200 OK`)**: Não retorna tokens — chame o endpoint de login em seguida.
  ```json
  {
    "success": true,
    "message": "Cadastro realizado com sucesso!",
    "data": null,
    "statusCode": 200
  }
  ```
* **Erros**: `400` com uma das mensagens abaixo (validadas nesta ordem):
  - `"É necessário um e-mail institucional do IFTM (@estudante.iftm.edu.br)."`
  - Nome, WhatsApp, curso e, para motoristas, dados do veículo: as mesmas mensagens do [Atualizar Meu Perfil](#pt-erros-perfil) (ex.: `"Informe um WhatsApp válido com DDD (10 ou 11 dígitos, sem o +55)."` ou `"O número de vagas do veículo deve ser entre 1 e 8."`).
  - `"Este e-mail já está cadastrado."`
  - `"A senha deve ter no mínimo 8 caracteres."` / `"A senha deve conter pelo menos uma letra maiúscula e um número."`

#### Acesso / Login (`POST /api/Auth/login`)
Gera tokens de acesso a partir de e-mail e senha.
* **Corpo da Requisição (`LoginRequestDto`)**:
  ```json
  {
    "email": "maria.silva@academic.edu",
    "password": "SenhaSegura123!"
  }
  ```
* **Resposta de Sucesso (`200 OK`)**: Retorna o token de acesso e refresh no mesmo envelope estruturado.

#### Atualizar Token (`POST /api/Auth/refresh`)
Obtém um novo token de acesso (JWT) fornecendo um token de refresh válido.
* **Corpo da Requisição (`RefreshTokenRequestDto`)**:
  ```json
  {
    "accessToken": "eyJhbGciOi...",
    "refreshToken": "7c9f8d..."
  }
  ```
* **Resposta de Sucesso (`200 OK`)**: Retorna o par de chaves regenerado.
* **Erros**: `401` — `"Sessão expirada. Por favor, faça login novamente."` quando o token de acesso está malformado ou não foi assinado por esta API, ou quando o refresh token não é o atual do usuário ou já expirou. `400` — `"Token inválido."` quando o token de acesso não tem a claim de e-mail.

#### <a id="pt-meu-perfil"></a>Meu Perfil (`GET /api/Auth/me`)
*🔒 **Usuários Autenticados***
Retorna o perfil do usuário autenticado. Os campos do veículo vêm `null` para passageiros, e `vehicleTotalSeats` também vem `null` para motoristas cadastrados antes de esse campo existir.
* **Resposta de Sucesso (`200 OK`)**:
  ```json
  {
    "success": true,
    "message": "Perfil recuperado com sucesso.",
    "data": {
      "id": "3c536c47-22e8-4000-9d4d-24022b92ba6f",
      "name": "Maria Silva",
      "email": "maria.silva@estudante.iftm.edu.br",
      "course": "Engenharia de Software",
      "whatsApp": "34999998888",
      "isDriver": true,
      "vehicleModel": "Toyota Corolla",
      "vehicleColor": "Prata",
      "vehiclePlate": "ABC1D23",
      "vehicleTotalSeats": 4
    },
    "statusCode": 200
  }
  ```
* **Erros**: `404` — `"Usuário não encontrado."` quando o usuário autenticado não existe mais no banco.

---

### Domínio de Caronas (`api/Rides`)
Controle das ofertas de trajetos rodoviários. Exige cabeçalho `Authorization: Bearer <token>`. Ações exclusivas de motoristas validam a política de acesso correspondente.

O `RideResponseDto` inclui `driverName` (string): o nome do motorista no cadastro de usuário. Ele é preenchido em `POST /api/Rides`, `GET /api/Rides` e `GET /api/Rides/me/driving`. É um campo exclusivo da resposta; o cliente não o envia ao criar uma carona.

#### Cadastrar Oferta de Carona (`POST /api/Rides`)
*🔒 **Apenas Motoristas (`DriverOnly` Policy)***
* **Corpo da Requisição (`CreateRideDto`)**:
  ```json
  {
    "origin": "Portaria Principal - Bloco A",
    "destination": "Terminal Central",
    "departureTime": "2026-06-01T15:30:00",
    "totalSeats": 4
  }
  ```
* <a id="pt-regras-horario"></a>**Regras do horário de partida**:
  | Formato enviado | Como é interpretado |
  |---|---|
  | Sem fuso — `"2026-06-01T15:30:00"` | **Horário de Brasília** (`America/Sao_Paulo`), convertido para UTC |
  | Com fuso — `"2026-06-01T15:30:00-03:00"` | Convertido para UTC usando o fuso informado |
  | UTC — `"2026-06-01T18:30:00Z"` | Salvo como está |

  O horário é sempre armazenado e **retornado em UTC** (sufixo `Z`) — o cliente deve convertê-lo para o horário local ao exibir. Os três exemplos acima representam o mesmo instante.
* **Erros**: `400` com uma das mensagens abaixo (validadas nesta ordem):
  - `"Informe a origem e o destino da carona."` quando `origin` ou `destination` está ausente ou em branco (os dois ficam sem espaços nas pontas).
  - `"A origem e o destino devem ter no máximo 200 caracteres."`
  - `"A origem e o destino devem ser diferentes."` (comparação sem diferenciar maiúsculas/minúsculas).
  - `"O horário de partida deve ser uma data futura."` quando o horário de partida não está no futuro.
  - `"A carona deve oferecer entre 1 e 8 vagas."` quando `totalSeats` está fora do intervalo.
  - `"A carona não pode oferecer mais vagas do que o seu veículo possui (4)."` quando `totalSeats` é maior que o `vehicleTotalSeats` do motorista (motoristas cadastrados antes de esse campo existir ficam limitados apenas a 8).
  - `"Você já oferece uma carona com saída em 17/12 às 18:30. Suas caronas precisam ter pelo menos 1 hora de diferença."` quando o motorista tem outra carona **Aberta** ou **Lotada** a menos de 1 hora.
  - `"Você tem vaga aceita em uma carona com saída em 17/12 às 18:30. Suas caronas precisam ter pelo menos 1 hora de diferença."` quando o motorista tem vaga **aceita** como passageiro em uma carona a menos de 1 hora.

  O horário dessas mensagens é a partida da carona que conflita, no horário de Brasília.

  `404` — `"Motorista não encontrado."` quando o usuário autenticado não existe mais no banco.
* **Resposta de Sucesso (`201 Created`)**:
  ```json
  {
    "success": true,
    "message": "Carona criada com sucesso.",
    "data": {
      "id": "a1b2c3d4-e5f6-7a8b-9c0d-1e2f3a4b5c6d",
      "driverName": "Maria Silva",
      "origin": "Portaria Principal - Bloco A",
      "destination": "Terminal Central",
      "departureTime": "2026-06-01T18:30:00Z",
      "totalSeats": 4,
      "availableSeats": 4,
      "status": "Aberta"
    },
    "statusCode": 201
  }
  ```

#### Listar Caronas Disponíveis (`GET /api/Rides`)
*🔒 **Qualquer Usuário Autenticado***
Retorna todas as ofertas no estado **Aberta**, com vagas disponíveis e horário de partida ainda no futuro, ignorando caronas criadas pelo próprio solicitante.
* **Resposta de Sucesso (`200 OK`)**:
  ```json
  {
    "success": true,
    "message": "Caronas recuperadas com sucesso.",
    "data": [
      {
        "id": "a1b2c3d4-e5f6-...",
        "driverName": "Maria Silva",
        "origin": "Portaria Principal - Bloco A",
        "destination": "Terminal Central",
        "departureTime": "2026-06-01T18:30:00Z",
        "totalSeats": 4,
        "availableSeats": 2,
        "status": "Aberta",
        "vehicleModel": "Honda Civic",
        "vehicleColor": "Preto",
        "vehiclePlate": "XYZ9W87"
      }
    ],
    "statusCode": 200
  }
  ```

#### Minhas Caronas Oferecidas (`GET /api/Rides/me/driving`)
*🔒 **Apenas Motoristas (`DriverOnly` Policy)***
Lista os cadastros de carona vinculados ao motorista ativo.
Cada carona inclui `driverName`, com o nome cadastrado do motorista autenticado.
* **Resposta de Sucesso (`200 OK`)**: Retorna lista de caronas estruturada no mesmo envelope.

#### Histórico de Viagens (`GET /api/Rides/history`)
*🔒 **Qualquer Usuário Autenticado** (motoristas e passageiros)*
Lista as caronas **concluídas** (`"Concluída"`) e **canceladas** (`"Cancelada"`) do usuário logado, ordenadas pelo horário de partida, da mais recente para a mais antiga.
* **Como motorista**: todas as caronas que ele ofereceu e que foram concluídas ou canceladas.
* **Como passageiro**: só as caronas em que a solicitação foi **aceita**. Solicitações pendentes, recusadas e vagas canceladas pelo próprio passageiro não entram.
* Caronas que partiram há mais de 3 horas são concluídas automaticamente antes de montar a lista.
* **Campos**: `role` é `"Motorista"` ou `"Passageiro"`; `status` é o status da carona; `passengersCount` é a quantidade de passageiros aceitos; os dados do veículo são os do motorista.
* **Resposta de Sucesso (`200 OK`)**:
  ```json
  {
    "success": true,
    "message": "Histórico de viagens recuperado com sucesso.",
    "data": [
      {
        "id": "a1b2c3d4-e5f6-...",
        "role": "Passageiro",
        "driverName": "Jane Doe",
        "origin": "Portaria Principal",
        "destination": "Terminal Central",
        "departureTime": "2026-06-01T18:30:00Z",
        "status": "Concluída",
        "passengersCount": 3,
        "vehicleModel": "Honda Civic",
        "vehicleColor": "Preto",
        "vehiclePlate": "XYZ9W87"
      }
    ],
    "statusCode": 200
  }
  ```

#### Cancelar uma Carona (`PATCH /api/Rides/{rideId}/cancel`)
*🔒 **Apenas Motoristas (`DriverOnly` Policy)***
Cancela a carona, definindo o status como `"Cancelada"`. As solicitações pendentes passam para `"Cancelada"`; as aceitas continuam `"Aceita"` (ficam para o histórico de viagens).
* **Resposta de Sucesso (`200 OK`)**:
  ```json
  {
    "success": true,
    "message": "Carona cancelada com sucesso.",
    "data": null,
    "statusCode": 200
  }
  ```
* **Erros**: `400` — `"Apenas caronas abertas ou lotadas podem ser canceladas."` quando a carona já foi concluída ou cancelada.

#### Encerrar uma Carona (`PATCH /api/Rides/{rideId}/complete`)
*🔒 **Apenas Motoristas (`DriverOnly` Policy)***
Encerra a carona depois do horário de partida, definindo o status como `"Concluída"`. Solicitações aceitas continuam `"Aceita"`; as pendentes passam para `"Cancelada"`. Caronas que o motorista não encerrar são concluídas automaticamente 3 horas após a partida.
* **Regras de negócio / Erros** (`400`, salvo indicação):
  | Situação | Mensagem |
  |---|---|
  | Carona inexistente (`404`) | `"Carona não encontrada."` |
  | Carona de outro motorista (`403`) | `"Você não tem permissão para encerrar esta carona."` |
  | Carona não está **Aberta** nem **Lotada** (já concluída ou cancelada) | `"Apenas caronas abertas ou lotadas podem ser encerradas."` |
  | Horário de partida ainda não chegou | `"A carona só pode ser encerrada depois do horário de saída."` |
* **Resposta de Sucesso (`200 OK`)**:
  ```json
  {
    "success": true,
    "message": "Carona encerrada com sucesso.",
    "data": null,
    "statusCode": 200
  }
  ```

---

### Domínio de Solicitações (`api/requests`)
Endpoints dedicados a reservas de assentos por passageiros e deferimento por motoristas. Exige cabeçalho `Authorization: Bearer <token>`.

#### Solicitar Vaga em Carona (`POST /api/requests/ride/{rideId}`)
*🔒 **Qualquer Usuário Autenticado***
Cria um pedido pendente de assento na carona informada.
* **Corpo da Requisição (`CreateRideRequestDto`)**:
  ```json
  {
    "meetingPointSuggestion": "Em frente à biblioteca central"
  }
  ```
* **Regras de negócio / Erros** (`400`, salvo indicação):
  | Situação | Mensagem |
  |---|---|
  | Carona inexistente (`404`) | `"Carona não encontrada."` |
  | Carona não está aberta ou não tem vagas | `"Carona não está disponível para solicitações."` |
  | Carona já partiu | `"Esta carona já partiu."` |
  | Passageiro é o motorista da carona | `"Você não pode solicitar vaga em sua própria carona."` |
  | Passageiro já tem solicitação **pendente** ou **aceita** nesta carona | `"Você já solicitou uma vaga para esta carona."` |
  | Solicitação do passageiro nesta carona foi **recusada** | `"Sua solicitação para esta carona foi recusada pelo motorista."` |
  | `meetingPointSuggestion` com mais de 250 caracteres | `"A sugestão de ponto de encontro deve ter no máximo 250 caracteres."` |
  | Passageiro tem vaga **aceita** em uma carona a menos de 1 hora | `"Você já tem vaga aceita em uma carona com saída em 17/12 às 18:30, a menos de 1 hora desta."` |
  | Passageiro oferece uma carona **Aberta** ou **Lotada** a menos de 1 hora | `"Você oferece uma carona com saída em 17/12 às 18:30, a menos de 1 hora desta."` |

  Uma solicitação **cancelada** anteriormente não impede um novo pedido. Solicitações **pendentes** em caronas sobrepostas são permitidas. O `meetingPointSuggestion` é opcional: fica sem espaços nas pontas, e um valor em branco é salvo como `null`.
* **Resposta de Sucesso (`200 OK`)**:
  ```json
  {
    "success": true,
    "message": "Solicitação enviada com sucesso.",
    "data": {
      "id": "8f9e0d1a-2b3c-...",
      "passengerName": "João Silva",
      "status": "Pendente",
      "meetingPointSuggestion": "Em frente à biblioteca central",
      "phoneNumber": null
    },
    "statusCode": 200
  }
  ```

#### Listar Minhas Solicitações (`GET /api/requests/me`)
*🔒 **Qualquer Usuário Autenticado***
Recupera todos os pedidos de assento criados pelo passageiro logado.
* **Resposta de Sucesso (`200 OK`)**:
  ```json
  {
    "success": true,
    "message": "Solicitações recuperadas com sucesso.",
    "data": [
      {
        "id": "8f9e0d1a-2b3c-...",
        "rideId": "a1b2c3d4-e5f6-...",
        "driverName": "Jane Doe",
        "status": "Pendente",
        "meetingPointSuggestion": "Em frente à biblioteca central",
        "phoneNumber": null,
        "origin": "Portaria Principal",
        "destination": "Terminal Central",
        "departureTime": "2026-06-01T18:30:00Z",
        "rideStatus": "Aberta",
        "vehicleModel": "Honda Civic",
        "vehicleColor": "Preto",
        "vehiclePlate": "XYZ9W87"
      }
    ],
    "statusCode": 200
  }
  ```
  Solicitações canceladas não são listadas. `rideStatus` é o status da carona: uma solicitação `"Aceita"` com `rideStatus` `"Cancelada"` significa que o motorista cancelou a carona, e `"Concluída"` significa que a viagem terminou.

#### Cancelar Minha Solicitação (`PATCH /api/requests/{requestId}/cancel`)
*🔒 **Qualquer Usuário Autenticado***
Permite a desistência de um pedido feito previamente pelo passageiro.
* **Resposta de Sucesso (`200 OK`)**:
  ```json
  {
    "success": true,
    "message": "Solicitação cancelada com sucesso.",
    "data": null,
    "statusCode": 200
  }
  ```
* **Erros**: `400` — `"Não é possível cancelar uma solicitação de uma carona encerrada ou cancelada."` quando a carona já foi concluída ou cancelada.

#### Listar Solicitações de uma Carona (`GET /api/requests/ride/{rideId}`)
*🔒 **Apenas Motoristas (`DriverOnly` Policy)***
Retorna os pedidos submetidos para uma viagem criada pelo motorista logado.
* **Resposta de Sucesso (`200 OK`)**: Lista de solicitações de assento enviadas para a carona.

#### Responder a uma Solicitação (`PATCH /api/requests/{requestId}/respond`)
*🔒 **Apenas Motoristas (`DriverOnly` Policy)***
Deferimento (Aceite ou Recusa) de reservas sob a ótica do motorista.
* **Corpo da Requisição (`RespondRequestDto`)**:
  ```json
  {
    "accept": true
  }
  ```
* **Resposta de Sucesso (`200 OK`)**:
  ```json
  {
    "success": true,
    "message": "Situação do pedido atualizada com sucesso.",
    "data": null,
    "statusCode": 200
  }
  ```
  *(Status transita para `"Aceita"` ou `"Recusada"`, conforme o campo `accept`).*
  Quando uma solicitação é aceita, as outras solicitações **pendentes** do passageiro em caronas a menos de 1 hora passam para `"Cancelada"`.
* **Erros** ao aceitar (`400`); recusar não passa por essas checagens:
  - `"Não é possível aceitar esta solicitação, pois a carona já partiu."` depois do horário de partida.
  - `"Este passageiro já tem vaga aceita em outra carona em horário próximo (menos de 1 hora de diferença)."`
  - `"Este passageiro oferece uma carona em horário próximo (menos de 1 hora de diferença)."`

  Essas mensagens não mostram a outra carona do passageiro, para preservar a agenda dele.

---

### Domínio de Usuários (`api/users`)
Endpoints da conta do próprio usuário autenticado. Exigem o cabeçalho `Authorization: Bearer <token>`.

#### Atualizar Meu Perfil (`PUT /api/users/profile`)
*🔒 **Usuários Autenticados***
Substitui os dados editáveis do perfil do usuário autenticado. Envie **todos** os campos: a atualização é completa, não parcial. Para ler o perfil atual, use o [`GET /api/Auth/me`](#pt-meu-perfil).
* **Corpo da Requisição (`UpdateProfileRequestDto`)**:
  ```json
  {
    "name": "Maria Silva",
    "whatsApp": "34999998888",
    "course": "Engenharia de Software",
    "vehicleModel": "Toyota Corolla",
    "vehicleColor": "Prata",
    "vehiclePlate": "ABC1D23",
    "vehicleTotalSeats": 4
  }
  ```
* <a id="pt-regras-perfil"></a>**Regras dos campos** (também aplicadas no cadastro):
  | Campo | Regra |
  |---|---|
  | `name` | Obrigatório, sem espaços nas pontas, até 100 caracteres |
  | `whatsApp` | DDD + número, **sem** o `+55`. A máscara é removida (`"(34) 99999-8888"` → `"34999998888"`) e o número deve ter 10 ou 11 dígitos |
  | `course` | Obrigatório, sem espaços nas pontas, até 100 caracteres |
  | `vehicleModel` / `vehicleColor` | **Apenas motoristas.** Obrigatórios, até 50 / 30 caracteres |
  | `vehiclePlate` | **Apenas motoristas.** Formato antigo (`ABC1234`) ou Mercosul (`ABC1D23`), salva em maiúsculas e sem `-` |
  | `vehicleTotalSeats` | **Apenas motoristas.** Vagas para passageiros, de 1 a 8 (sem contar o motorista) |

  Os campos do veículo são ignorados para passageiros. E-mail e perfil (`isDriver`) não podem ser alterados. Um novo `vehicleTotalSeats` só vale para caronas criadas depois da alteração. A claim `name` do JWT atual só é atualizada no próximo login ou refresh do token; recarregue o perfil com `GET /api/Auth/me` depois de atualizar.
* **Resposta de Sucesso (`200 OK`)**: Retorna o perfil atualizado, no mesmo formato do `GET /api/Auth/me`.
  ```json
  {
    "success": true,
    "message": "Perfil atualizado com sucesso.",
    "data": {
      "id": "3c536c47-22e8-4000-9d4d-24022b92ba6f",
      "name": "Maria Silva",
      "email": "maria.silva@estudante.iftm.edu.br",
      "course": "Engenharia de Software",
      "whatsApp": "34999998888",
      "isDriver": true,
      "vehicleModel": "Toyota Corolla",
      "vehicleColor": "Prata",
      "vehiclePlate": "ABC1D23",
      "vehicleTotalSeats": 4
    },
    "statusCode": 200
  }
  ```
* <a id="pt-erros-perfil"></a>**Erros**: `400` com uma das mensagens abaixo (validadas nesta ordem):
  - `"O nome é obrigatório e deve ter no máximo 100 caracteres."`
  - `"Informe um WhatsApp válido com DDD (10 ou 11 dígitos, sem o +55)."`
  - `"O curso é obrigatório e deve ter no máximo 100 caracteres."`
  - `"Motoristas precisam informar o Modelo, Cor e Placa do veículo."`
  - `"O modelo do veículo deve ter no máximo 50 caracteres."` / `"A cor do veículo deve ter no máximo 30 caracteres."`
  - `"Placa inválida. Use o formato ABC1234 ou ABC1D23."`
  - `"O número de vagas do veículo deve ser entre 1 e 8."`

  `401` — token ausente ou inválido. `404` — `"Usuário não encontrado."` quando o usuário autenticado não existe mais.

</details>
