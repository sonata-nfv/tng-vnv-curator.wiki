# Configuration
Curator is serving at `tng-vnv-curator` docker container on port **6200**

# Api Reference
## /api/v1
Shows all current endpoints
```JSON
[
  {
    "description": "Get current test plans running or launch a new one",
    "methods": [
      "HEAD",
      "GET",
      "OPTIONS",
      "POST"
    ],
    "path": "/api/v1/test-preparations"
  },
  {
    "description": "Endpoint for debugging",
    "methods": [
      "HEAD",
      "GET",
      "OPTIONS",
      "POST"
    ],
    "path": "/api/v1/debugger"
  },
  {
    "description": "Get current state of the module",
    "methods": [
      "HEAD",
      "OPTIONS",
      "GET"
    ],
    "path": "/api/v1/context"
  },
  {
    "description": "This api reference",
    "methods": [
      "HEAD",
      "OPTIONS",
      "GET"
    ],
    "path": "/api/v1"
  },
  {
    "description": "Module sanity check",
    "methods": [
      "HEAD",
      "OPTIONS",
      "GET"
    ],
    "path": "/ping"
  },
  {
    "description": "home",
    "methods": [
      "HEAD",
      "OPTIONS",
      "GET"
    ],
    "path": "/"
  },
  {
    "description": "Callback to allow Platform Adapter to notify the Curator that <instance_name> instantiation finished",
    "methods": [
      "OPTIONS",
      "POST"
    ],
    "path": "/api/v1/test-preparations/<test_plan_uuid>/service-instances/<instance_name>/sp-ready"
  },
  {
    "description": "Callback to allow Executor to notify the Curator that <test_uuid> execution finished",
    "methods": [
      "OPTIONS",
      "POST"
    ],
    "path": "/api/v1/test-preparations/<test_plan_uuid>/tests/<test_uuid>/finish"
  },
  {
    "description": "Callback to allow Executor to notify the Curator that <test_uuid> cancellation finished, or that there was an error during cancellation or execution",
    "methods": [
      "OPTIONS",
      "POST"
    ],
    "path": "/api/v1/test-preparations/<test_plan_uuid>/tests/<test_uuid>/cancel"
  },
  {
    "description": "Callback to allow Executor to notify the Curator that a test is running",
    "methods": [
      "OPTIONS",
      "POST"
    ],
    "path": "/api/v1/test-preparations/<test_plan_uuid>/change"
  },
  {
    "description": "Callback to allow Planner to cancel a running Test Plan",
    "methods": [
      "DELETE",
      "OPTIONS"
    ],
    "path": "/api/v1/test-preparations/<test_plan_uuid>"
  }
]
```