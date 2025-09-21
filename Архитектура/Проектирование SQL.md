### **systems**

- `system_id INTEGER PRIMARY KEY`
- `system_name TEXT`
---
### **devices**

- `device_id INTEGER PRIMARY KEY`
- `system_id INTEGER NOT NULL REFERENCES systems(system_id)`
- `INDEX(system_id)`
- `device_name TEXT`
- `category TEXT`
- `room TEXT`
---
### **parameters**

- `parameter_id INTEGER PRIMARY KEY`
- `device_id INTEGER NOT NULL REFERENCES devices(device_id)`
- `INDEX(device_id)`
- `parameter_name TEXT`
- `status_object TEXT UNIQUE (WHERE NOT NULL)` _(частичный индекс)_
- `command_object TEXT UNIQUE (WHERE NOT NULL)` _(частичный индекс)_
- `unit TEXT`
- `transforms TEXT`
- `panel_visible INT`
- `param_type TEXT`
- `mapping TEXT`
---
### **parameter_current**

- `parameter_id INTEGER PRIMARY KEY REFERENCES parameters(parameter_id)`
- `value TEXT`
- `updated_at TIMESTAMP`
---
### **parameter_history**

- `parameter_id INTEGER NOT NULL REFERENCES parameters(parameter_id)`
- `timestamp TIMESTAMP NOT NULL`
- `value TEXT`
- `INDEX(parameter_id, timestamp)` _(составной)_