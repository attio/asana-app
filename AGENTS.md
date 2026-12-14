# Asana

Members create tasks and projects from workflows using their own Asana bearer token. The app calls
the [Asana REST API](https://developers.asana.com/reference/instantiateproject) at
`https://app.asana.com/api/1.0`.

## Project templates

- Read the current template at execution time. Asana requires every date variable, but the step
  collects one date. Apply it to all requested dates and only require it when the template does.
- Match saved assignees by role GID. Roles can change order, and switching templates can leave
  old selections behind. Only untagged workflow variables fall back to picker position. Never
  assign a stale tagged value to the new role at that position.
