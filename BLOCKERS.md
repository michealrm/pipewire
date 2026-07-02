# Blockers / Known Gaps

## 1. Live end-to-end capture (AT+BVRA=1) — pending manual test
The final verification — connecting Samsung Galaxy Buds 4 and pressing the voice
assistant button to observe `AT+BVRA=1` in `btmon` — requires a physical headset
and a human button press. The user has the Buds and will connect them; the code
path, build, and deployment are verified and ready. Manual test commands are in
SUMMARY.md.

_(The former D-Bus / WirePlumber-signal stretch goal has been dropped from scope —
that is not WirePlumber's responsibility. No Lua script was written.)_
