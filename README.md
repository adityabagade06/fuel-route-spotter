# Fuel Route API

I built this Django API for the Spotter assessment. You give it a start and a finish city in the US, and it plans the drive for you.

It returns the route on a map, the fuel stops I would take, and what the fuel will cost in total. The car can go 500 miles on a tank and does 10 mpg, so the API looks for cheaper stations along the way instead of just stopping anywhere.

Example I tested: New York, NY to Los Angeles, CA
- 2,793.9 miles
- $847.40 total fuel cost

## How to run it

pip install -r requirements.txt
python manage.py load_stations fuel-prices.csv
python manage.py test
python manage.py runserver

Then open: /api/route/?start=New York, NY&finish=Los Angeles, CA

## Notes

Routing comes from OSRM, so there is only one external call per new route. Station prices come from the CSV file given in the assessment. I matched stations near the route and then picked stops with a simple rule: if a cheaper station is coming up, buy only enough to get there. If not, fill up.

The map link in the response shows the route and the stops.
