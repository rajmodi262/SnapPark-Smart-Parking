# SnapPark (first version)

A driver reaches a parking kiosk, scans a QR code and controls the stay from a phone. No app to install.

> **A newer version exists.** [snappark-spring](https://github.com/rajmodi262/snappark-spring) rebuilds the booking part in Spring Boot. It also fixes a bug found here: when an old hold has just run out, two drivers could get the same bay.

![SnapPark website on a laptop](docs/images/website.png)

This was a college project by a team of four at MIT-WPU, 2025 to 2026. The kiosk is a JavaFX desktop app with its own small web server.

![Phone pages: entry, place, PIN, bill, history](docs/images/phone.jpg)

![Picking a place at the kiosk](docs/images/kiosk.jpg)

## How the price changes

| Reason | Change |
|---|---|
| 8 am to noon | 20% more |
| 5 pm to 9 pm | 30% more |
| After 9 pm | 10% less |
| Midnight to 5 am | 15% less |
| Lot 50%, 75% or 90% full | 5%, 15% or 25% more |

Base price per hour: 20 rupees for a bike, 50 for a car, 80 for an SUV. The rules are in `SurgePricingService.java`.

## Run it

You need Java 21, Maven and your own PostgreSQL database.

```bash
git clone https://github.com/rajmodi262/SnapPark-Smart-Parking.git
cd SnapPark-Smart-Parking/snappark
set SNAPPARK_DB_URL=jdbc:postgresql://localhost:5432/snappark?user=YOU&password=SECRET
START_SNAPPARK.bat
```

## Data model

The links are kept by the program through ID columns.

```mermaid
erDiagram
  parking_slots ||--o{ parking_sessions : has
  users ||--o{ parking_sessions : has
  vehicles ||--o{ parking_sessions : has
  parking_sessions ||--o{ transactions : has
  parking_sessions ||--o{ fines : has
  users ||--o{ audit_logs : has
  users {
    serial id
    text name
    text username
    text role
    integer active
  }
  vehicles {
    serial id
    text license_plate
    text owner_name
    text vehicle_type
    text phone_number
  }
  parking_slots {
    serial id
    text slot_number
    integer floor
    text type
    text status
  }
  parking_sessions {
    serial id
    integer vehicle_id
    integer slot_id
    integer user_id
    text entry_time
  }
  transactions {
    serial id
    integer session_id
    real amount
    real discount
    text payment_time
  }
  fines {
    serial id
    integer session_id
    text fine_type
    real amount
    text assigned_slot
  }
  audit_logs {
    serial id
    integer user_id
    text action
    text details
    text timestamp
  }
```

## Limits

- Two drivers can win the same bay when an old hold has just expired (5 of 100 test rounds with 32 threads). Normal bookings always had one winner.
- An exit PIN never expires. Someone could pay in the first free seconds and leave hours later.
- Anyone who types a number plate sees its phone number and PIN. Do not use this version with real people's data.
- The page says 15 free minutes, the program gives 10 seconds. Fines are shown but never given.
- The QR code carries a random session number. It is not signed.
- Payment is only simulated.

Website: [snappark-web.vercel.app](https://snappark-web.vercel.app)
