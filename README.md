# SnapPark (first version)

A driver reaches a parking kiosk, scans a QR code and controls the stay from a phone. No app to install.

> **A newer version exists.** [snappark-spring](https://github.com/rajmodi262/snappark-spring) rebuilds the booking part in Spring Boot. It also fixes a bug found here: under load, two drivers could get the same bay.

![SnapPark website on a laptop](docs/images/website.png)

This was a college project by a team of four at MIT-WPU, 2025 to 2026. The kiosk is a JavaFX desktop app with its own small web server.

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

## Limits

- Two drivers can win the same bay under load. Use the newer version.
- The QR code carries a random session number. It is not signed.
- Payment is only simulated.

Website: [snappark-web.vercel.app](https://snappark-web.vercel.app)
