# System Parameters

The System Parameters screen exposes runtime-backed configuration values (the database table of system parameters). Use this screen to view and update global settings used by Runtime — for example feature toggles, timeouts, integration endpoints, and other operational knobs.

Location
- Route: `/system-parameters`
- Example local URL: `http://localhost:3006/system-parameters`

Notes
- This screen is intended for operational tuning. Structural or code changes should be made through the normal development and release workflow.