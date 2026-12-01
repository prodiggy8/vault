**Message types:**
- App, Marker, Heartbeat, SnapshotStart, SnapshotDone, Rollback

- Marker is the Chandy-Lamport part
- SnapshotStart is sent by coordinator to initiator, it gives a number
- SnapshotDone is sent by node to coordinator after concluding its part