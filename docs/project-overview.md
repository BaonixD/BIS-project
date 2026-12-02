# TulparTaxi — project overview

## Problem and users

Passengers in Almaty need to order a taxi quickly and know the exact price before the ride starts, in their own language (Russian, Kazakh or English). Drivers need a simple way to receive nearby orders and to get approved without bringing paper documents to an office. Administrators need one place to check drivers, monitor rides and answer support requests.

## Aim

To develop a web-based taxi ordering system for Almaty that connects passengers, drivers and administrators and shows a fixed ride price before the order is placed.

## Objectives

1. A passenger can find an address, compare the prices of 4 tariffs (Economy, Comfort, Comfort+, Business) and place an order.
2. The nearest online driver receives the order, has 30 seconds to accept it, and can mark the ride as arrived, started and completed.
3. The passenger can pay by cash or a Kaspi link, see a receipt, and both sides can rate each other after the ride.
4. An administrator can review driver documents, approve drivers, search and block users, and view all rides.
5. The whole interface is available in Russian, Kazakh and English, and the chosen language is saved.

## Competitor analysis

| Competitor | What they do well | Weak points | How we are different |
| --- | --- | --- | --- |
| Yandex Go | Large driver network in Almaty; fast pickup; price shown before the order; many services in one app | Price rises at peak hours and in bad weather; general support that is not focused on one city | Fixed tariff price that does not change at peak time; in-app driver document review; achievements and bonuses |
| inDrive | Passenger proposes the price; popular in Kazakhstan; drivers can choose orders | Bargaining takes time; final price is hard to predict; passenger compares driver offers manually | No bargaining: the system calculates the price and sends the order to the nearest free driver |

## SWOT

| Strengths | Weaknesses |
| --- | --- |
| Fixed price for 4 tariffs before ordering | No real drivers or real payments yet (Kaspi is simulated) |
| Three languages: Russian, Kazakh, English | SQLite and one server process limit the load |
| Traffic-aware arrival time (Mapbox) with OSRM fallback | Web app (PWA) only, no native mobile app |
| Large automated test suite (pytest, Vitest, Playwright) | Status updates use polling, not WebSockets |
| Driver documents checked inside the app | Small student team with limited time |

| Opportunities | Threats |
| --- | --- |
| Cashless payments (Kaspi) are widely used in Kazakhstan | Strong competitors (Yandex Go, inDrive) with large networks |
| Demand for services in the Kazakh language | Dependence on external free APIs and their limits (Mapbox, Nominatim, Gemini) |
| Partnership with local driver parks | Strict requirements for storing personal driver documents |
| Rides for students and university campuses | Drivers work in several apps at the same time |

## Use-case diagram

3 actors (Passenger, Driver, Admin), 3 external systems, 17 use cases. Source: [use_case.dot](diagrams/use_case.dot).

![Use-case diagram](diagrams/use_case.png)

## ER diagram

16 entities with primary keys (PK) and foreign keys (FK), taken from the SQLAlchemy models in `backend/taxi_service/modules/*/models.py`. Source: [er_diagram.dot](diagrams/er_diagram.dot).

![ER diagram](diagrams/er_diagram.png)

## Architecture

Source: [architecture.dot](diagrams/architecture.dot).

![Architecture](diagrams/architecture.png)

To rebuild a diagram after a change: `cd docs/diagrams && dot -Tpng -Gdpi=150 use_case.dot -o use_case.png` (needs Graphviz).
