# fuel-route-spotter

Fuel-optimal route planner that finds a driving route between two places and chooses cost-effective fuel stops along the way.

## Overview

Given a start and finish, the service plans the route, looks up fuel stations near the route, and selects stops using a greedy strategy that balances price against detour and remaining range. The full source is provided in `spotter-fuelroute-ready.zip` in this repository — download and unzip it to run the project locally.

## Example

New York, NY to Los Angeles, CA:

- Distance: 2793.9 miles
- Estimated fuel cost: $847.40

## How to run

1. Download and unzip `spotter-fuelroute-ready.zip`, then change into the unzipped project directory.
2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Load the fuel-station data:

   ```bash
   python manage.py load_stations
   ```

4. Run the tests:

   ```bash
   python manage.py test
   ```

5. Start the development server:

   ```bash
   python manage.py runserver
   ```

## API

```http
GET /api/route/?start=New York, NY&finish=Los Angeles, CA
```

Returns the planned route, the selected fuel stops, total distance and estimated fuel cost.

## Design

- **OSRM** for road routing between the start and finish.
- **KD-tree** spatial index for fast lookup of fuel stations near points along the route.
- **Greedy** fuel-stop selection: at each step, choose the stop that keeps the vehicle within range while minimising fuel cost.
