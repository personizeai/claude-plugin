# /personize:update-property
Update a specific property value for an entity.
## Usage
`/personize:update-property sarah@meridian.com "Lifecycle Stage" "SQL"`
## Behavior
1. Call `memory_update_property`: email, propertyName, propertyValue, operation (set/push/remove/patch).
2. Confirm: previous value → new value.
Use `memory_get_properties` first if unsure about property names.
