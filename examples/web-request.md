# Example: a web request, explained visually

[All examples](README.md) · [PowerPoint reference](../skills/animated-motion-technical-diagrams/references/tier-2-powerpoint.md)

## Input

```text
Create an animated technical diagram showing a browser calling an API,
the API reading a database, and the response returning to the browser.
Audience: beginners. Duration: 12 seconds. Tool: PowerPoint.
Include a Mermaid diagram, storyboard, and concrete build instructions.
```

## Brief and assumptions

Teach the difference between a request and its response. Use three fixed nodes on a 16:9 canvas. This is a conceptual successful read with an existing authenticated session; DNS, TLS negotiation, caches, connection pools, retries, and authorization internals are intentionally omitted.

The browser does not connect directly to the database. The example uses no performance measurements, actual addresses, or production data.

## Architecture and direction

| Step | Sender | Receiver | Meaning |
| --- | --- | --- | --- |
| 1 | Browser | API | HTTPS request for a resource |
| 2 | API | Database | Read query after request validation |
| 3 | Database | API | Result rows |
| 4 | API | Browser | HTTPS response, shown here as JSON |

If validation fails, show an API error response instead of step 2. If the database read fails, show a handled error rather than animating successful rows. The primary storyboard below follows only the stated success path.

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as API
    participant D as Database
    B->>A: 1. HTTPS request
    Note over A: Validate request
    A->>D: 2. Read query
    D-->>A: 3. Result rows
    A-->>B: 4. HTTPS response - JSON
```

Read top to bottom. Solid arrows are requests; dashed arrows are returned data. No arrow bypasses the API.

## Twelve-second storyboard

These are illustrative screen times, not network or query latency.

| Time | Visual action | Caption |
| --- | --- | --- |
| 0-2 s | Reveal Browser, API, Database; keep connectors muted | Three roles, one request |
| 2-4 s | Move a labeled request packet Browser to API; highlight validation at arrival | 1. Request the resource |
| 4-6 s | Move query packet API to Database | 2. Read the stored data |
| 6-8 s | Move rows packet Database to API on a distinct return route | 3. Return the result |
| 8-10 s | Move response packet API to Browser | 4. Send the response |
| 10-12 s | Hold the full labeled diagram; stop packet motion | The API mediates access |

## Build in PowerPoint

1. Create a 16:9 slide with three equally spaced component shapes. Name them in the Selection Pane; keep them fixed across all slides. Add labeled request arrows above and return arrows below.
2. Duplicate into six scene slides. Keep the same component objects and names. Use muted lines on inactive steps and a numbered caption on each scene.
3. Use a two-second opening scene. For each of the four traffic scenes, use one second of packet movement and one second of readable hold. Use a final two-second still. These design targets total 12 seconds.
4. Animate a small labeled shape along a straight motion path for each active connection. Begin automatically for a video-oriented presentation. Keep the next step from starting until the previous packet arrives.
5. Alternatively, duplicate waypoint states and apply Morph for matching packet objects. Count both transition and hold durations; do not stack the full Morph duration on top of an already allocated scene budget.
6. Add a failure variant as a separate optional slide: API validation fails, the database route stays muted, and a labeled error returns to the browser. Do not include it inside the success path's 12-second timeline unless you rebudget the scenes.
7. Preview the slide show, then export video if supported. Check the exported duration and adjust. If choosing GIF, account for PowerPoint's separate minimum-per-slide and transition timing; do not assume the same timing controls produce identical duration in both formats.

**Review checkpoint:** arrow direction, static labels, no direct Browser-to-Database route, a two-second final hold, captions readable at the intended viewing size, and a deliberate loop restart if making a GIF.

Deliver the editable presentation plus the exported file you actually created, and retain the static diagram as a reduced-motion summary. This repository provides the plan and source, not those rendered files.
