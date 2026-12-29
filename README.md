# Blue V portal

Tour diary for Blue V Coaches: office calendar, tours, fleet, trip tracker, alerts and a driver view.
Demo stage: the data is made up.

- `index.html` is the whole app. `supabase.js` is the Supabase library (2.121.0).
- Data and logins live in the Supabase project `blue-v-demo`. Its access rules decide who sees what.
- The key in `index.html` is the publishable one, which is meant to be public. Never put a `secret` or `service_role` key in this repository.
- Hosting: GitHub Pages, from the `main` branch, root folder.
- The Pages address must be set in Supabase under Authentication, URL Configuration, as the Site URL.
