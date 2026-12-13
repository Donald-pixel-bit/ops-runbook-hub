# Database Failover Runbook

## Trigger Conditions
Initiate this runbook if primary database write latency exceeds 2000ms for more than 3 consecutive minutes.

## Recovery Steps
1. Place the public API gateway into read-only maintenance mode
2. Promote the healthy standby replica in Region B to primary
3. Update the connection pool endpoint and verify health checks return HTTP 200
4. Lift maintenance mode and monitor error rates for 15 minutes
