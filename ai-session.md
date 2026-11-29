# AI Interaction Record

## Keeping a player signed in after a lobby refresh

### Prompt 1

> How can I keep players signed in after the page is refreshed

### AI Response

Here’s how the options compare when a player refreshes the page or comes back to submit a score:

1. Keep the player’s login state in a JavaScript variable. This is the simplest option while the lobby is open. After a player signs in, the page can keep their name and rating in memory. A refresh loads a fresh copy of the page and clears those variables. A phone can also discard a background tab during a game, leaving the player in the same situation when they return to submit a score.

2. Store a session token in sessionStorage. The token survives a refresh in the same tab, so the lobby can use it to recognize the player again. Closing the tab generally ends that browser storage session. This works well if players keep the lobby tab open throughout the drop-in. Your frontend would need to read the token and attach it to requests, and other scripts running on the page could read it too.

3. Store a session token in localStorage. This lets a player close the lobby completely and reopen it later, even after restarting the browser. Tabs on the same site can also share the token. That’s convenient for someone who closes the page before stepping onto the court. As with sessionStorage, the token is accessible to JavaScript, and the server needs to enforce an expiry because localStorage has no built-in time limit.

4. Use an HttpOnly cookie with a 24-hour lifetime. This is what I’d suggest for your app. At sign-in, the server gives the browser a cookie containing a random session token and stores a hash of that token in PostgreSQL. When the player refreshes the lobby or opens match history, the browser sends the cookie automatically. The server can recognize the player, and the HttpOnly setting prevents page scripts from reading the token.

Which option do you want me to implement next? I’ll show the patch before applying it.

### Prompt 2

> Ok, let's do option 4, explain your code

### AI Response

The response and the follow up was very long, so the summary is:

- Codex gave me a patch (which inludes a 24 hours cookie)
- I asked for the parts of code I did not understands
- A lot of explaination and follow up questions by me

### What Your Team Did With It

- Codex giving us all the options and tell us which won't work for our case was very useful
- We chose an HttpOnly cookie so players could refresh the lobby or come back after a game without entering their password again.
- We changed the 24-hour session cookie to 8-hours to satisfy our project requirements
- A refresh would also have passed with a 24-hour cookie. To verify the cutoff, we traced `sessionDurationMs` from its eight-hour definition to both the cookie's `maxAge` and the database expiry.

## Asking about how to implement cloud orchestration

### Prompt

> what code change would we need for deploying on digitalocean with two or more backend servers

### AI Response

You’d run two copies of the same Express app, both connected to one PostgreSQL database. If a player submits a score to server A, server B can already read it from the database. That means the admin page’s existing two-second refresh works across servers once both servers recognize the admin’s login.

There are three changes I’d make, in this order.

1. Make admin sign-in work on either server. Today, app.js generates an adminToken and keeps it in memory. If you sign in through A and your next /admin/matches request goes to B, B returns 401. I’d keep your existing bearer-token flow and store a hash of the token in PostgreSQL so either server can validate it. The admin still signs in once, without cookies. Player sessions already work this way. For the cloud admin page, we’d also need to replace the hardcoded local password with a deployment secret and update the current production sign-in guard. [Current admin sign-in (line 18)](E:/Programming/ECE1779Cloud/BadmintonRanked/app.js:18)

2. Tell Docker Swarm to run two copies. The relevant part of the cloud stack file would look like this. Each Droplet pulls the same app image, and both copies use the same database settings. Docker deployment reference
services:
  app:
    image: ${APP_IMAGE}
    deploy:
      replicas: 2
      placement:
        max_replicas_per_node: 1
3. Add push updates for the proposal. Suppose the player submits a score through A while the admin’s browser is connected to B. Three small pieces carry that update:
// In the transaction that saves the score on server A
await db.query("NOTIFY matches_changed");
// On every backend, using a dedicated PostgreSQL connection
listener.on('notification', ({ channel }) => {
  if (channel === 'matches_changed') {
    io.to('admins').emit('matches-changed');
  }
});
await listener.query('LISTEN matches_changed');
// In frontend/admin.js, reuse the function the dashboard already has
socket.on('connect', loadCurrentMatches);
socket.on('matches-changed', loadCurrentMatches);
PostgreSQL delivers the notification after the score commits. Server B receives it, tells its connected admin browser, and the browser fetches the updated list immediately. The full patch would also attach Socket.IO to Express, authenticate the admin before joining the admins room, and reconnect the database listener if its connection drops. PostgreSQL notifications · Socket.IO with multiple servers

I’d start with shared admin sign-in. It’s the first issue you’d hit with two replicas, and you can test it locally before touching DigitalOcean. The snippets above are illustrative. No files were changed.

### What Your Team Did With It

- Codex helped us see why admin sign-in needed to change before we deployed on two servers. Each server kept its admin token in memory, so the second server could reject a request even after we signed in on the first.
- The Docker Swarm example showed us how to run two app replicas and place one on each server.
- We found the proposed WebSocket and PostgreSQL `LISTEN`/`NOTIFY` patch hard to follow. To keep the assignment simple, we asked Codex to keep the admin dashboard polling for updates every two seconds.

## Diagnosing missing DigitalOcean metrics on both Swarm nodes

### Prompt

> i just found out the admin page is not working correctly, i can't get the monitoring to see anything

### AI Response

Codex asked what the dashboard showed. App and Database both read **Healthy**, while Manager and Worker both read **Unavailable**. Codex suggested opening the dashboard again and running `docker service logs --since 5m --tail 30 badminton_ranked_app` on the manager. When the logs showed that DigitalOcean had rejected the request, it suggested creating a replacement API token and updating the stack file to reference a new secret name.

### What Your Team Did With It

- We checked the app service logs and found `Monitoring API: 401` on both replicas. That narrowed the problem to the credential the app uses to fetch Droplet metrics. The green database health check had only established that PostgreSQL was reachable.
- We wanted to redeploy with the correct token and keep the existing stack file. We asked Codex for a fix that reused the secret name. Its revised procedure briefly removed the app service to release `do_api_token`, recreated that secret with the correct value, and redeployed the app. PostgreSQL could keep running because only the app service uses the monitoring token.
- After redeployment, we checked the monitoring panel again and reported back, “ok it works now”. This checked the same user-visible symptom that prompted us to inspect the logs.
