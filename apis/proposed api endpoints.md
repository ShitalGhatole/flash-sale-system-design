# Proposed API endpoints

| Method | Endpoint | Responsibility |
|---|---|---|
| GET | `/api/events/:eventId` | Fetch concert details. |
| GET | `/api/events/:eventId/inventory` | Fetch general ticket availability. |
| POST | `/api/events/:eventId/queue` | Join the waiting room. |
| GET | `/api/queue/:queueId/status` | Check queue position and admission status. |
| POST | `/api/events/:eventId/reservations` | Reserve tickets atomically. |
| GET | `/api/reservations/:reservationId` | Check reservation status. |
| POST | `/api/orders/:orderId/payment` | Initiate payment. |
| GET | `/api/orders/:orderId` | Retrieve order and payment status. |
| POST | `/api/webhooks/payments` | Receive payment gateway updates. |