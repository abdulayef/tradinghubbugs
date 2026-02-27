# Real-Time Notification Bug — Root Cause & Fix

**Project:** TradeHub OrderBook  
**Date:** February 27, 2026  
**Service:** `notification-service` + UI  
**Symptom:** Real-time notifications never appear in the UI

---

## What Was the Real Bug?

### The Root Cause: Race Condition Between Kafka and WebSocket

The server logs revealed the exact problem:

```
16:04:46 → Kafka event received → server tries WS PUSH → WS USER '9' sessions=NONE → message DROPPED
16:04:47 → Kafka event received → server tries WS PUSH → WS USER '2' sessions=NONE → message DROPPED
16:04:49 → WebSocket CONNECT happens (2–3 seconds TOO LATE)
```

**In plain English:**

1. A user places an order
2. The order service publishes a Kafka event almost instantly
3. The notification service picks up the Kafka event and immediately tries to push it to the user via WebSocket
4. But at that exact moment, the user's WebSocket session has not been established yet (or was briefly disconnected)
5. Spring's in-memory broker sees `sessions=NONE` for that user and **silently drops the message forever**
6. The WebSocket connection finishes establishing 2–3 seconds later — but by then the message is already gone

> Spring's `SimpMessagingTemplate.convertAndSendToUser()` does **not** buffer or retry messages for users who are temporarily offline. If there is no active session at the moment of delivery, the message is lost.

This is why notifications were being **saved to the database correctly** (the REST API showed them) but **never appeared in real-time** in the UI.

---

## Secondary Bug: Duplicate Interceptor

The logs also confirmed a second problem:

```
16:04:49.929 → WS CONNECT username=username userId=2 principalName=2
16:04:49.930 → WS CONNECT username=username userId=2 principalName=2   ← same connect, twice!
```

The same JWT interceptor (`WsJwtChannelInterceptor`) was registered **twice** because two separate Java classes both registered it:

- `WsConfig.java` — correct, should stay
- `WsInboundConfig.java` — redundant, should be deleted

This caused every STOMP frame to be processed twice — wasted computation and potential side effects.

---

## All Bugs Found

| # | Severity | Where | What |
|---|----------|-------|------|
| 1 | 🔴 **Root Cause** | Server + UI | Race condition: Kafka fires before WS session is ready → messages dropped |
| 2 | 🔴 High | `WsInboundConfig.java` | Interceptor registered twice → every STOMP frame processed twice |
| 3 | 🟡 Medium | `NotificationContainer.jsx` | No toast shown when a real-time notification arrives |

---

## How Was It Fixed?

### Fix 1 — Catch Missed Notifications on WebSocket Connect (Race Condition Fix)

**The idea:** Since Spring drops messages for disconnected users, the UI must re-fetch from the REST API every time the WebSocket successfully connects. This guarantees any notifications that were pushed while the session was not ready are still picked up.

**File changed:** `ui/src/ws/NotificationsWsBridge.js`

**Before:**
```js
onStatus: (s) => console.log("WS status:", s),
```

**After:**
```js
onStatus: (s) => {
  console.log("WS status:", s);
  // When WS connects (or reconnects), re-fetch missed notifications
  // because Spring's broker drops messages for users with no active session.
  if (s === "connected") {
    window.dispatchEvent(new CustomEvent("notif:ws-connected"));
  }
},
```

---

**File changed:** `ui/src/components/NotificationContainer/NotificationContainer.jsx`

Added a new `useEffect` that listens for the `notif:ws-connected` event and immediately reloads notifications from the REST API:

```js
// When WS connects/reconnects, re-fetch from REST to catch any notifications
// that were pushed while the client was disconnected (Spring drops WS messages
// for users with sessions=NONE — they are lost unless we re-fetch via REST).
useEffect(() => {
    const onWsConnected = () => {
        loadNotificationsAndCount();
    };
    window.addEventListener("notif:ws-connected", onWsConnected);
    return () => window.removeEventListener("notif:ws-connected", onWsConnected);
}, []);
```

**Result:** Every time the WebSocket handshake completes, the notification list is refreshed from the database, so no notification is ever silently lost.

---

### Fix 2 — Delete the Duplicate Interceptor File

**File to delete:**
```
notification-service/src/main/java/com/ab/notificationservice/websocket/WsInboundConfig.java
```

`WsConfig.java` already registers `WsJwtChannelInterceptor` correctly. `WsInboundConfig.java` does nothing but register the same interceptor a second time.

**How to delete it in VS Code:**
1. Open the **Explorer** panel (`Ctrl + Shift + E`)
2. Navigate to `notification-service → src → main → java → com → ab → notificationservice → websocket`
3. Right-click `WsInboundConfig.java`
4. Click **Delete**
5. Restart the notification service

---

### Fix 3 — Show a Toast When a Real-Time Notification Arrives

**File changed:** `ui/src/components/NotificationContainer/NotificationContainer.jsx`

**Before:** Notification was silently added to the dropdown — user had no visual signal.

**After:**
```js
// Show a toast so the user sees a live alert
toast(n.title || "New notification", { icon: "🔔", duration: 4000 });
```

This uses `react-hot-toast` which was already imported in the file. Now when a real-time WebSocket notification arrives, the user sees a toast popup in the bottom-left corner.

---

## Summary of What Was Changed

| File | What Changed |
|------|-------------|
| `ui/src/ws/NotificationsWsBridge.js` | Dispatches `notif:ws-connected` event when WebSocket connects |
| `ui/src/components/NotificationContainer/NotificationContainer.jsx` | Listens for `notif:ws-connected` and re-fetches notifications; also added toast |
| `websocket/WsInboundConfig.java` | **Delete this file** — it duplicates the interceptor registration |

---

## Why This Approach Is Correct

The fix uses a **hybrid approach** which is the industry-standard pattern for real-time notifications:

- **WebSocket** → used for instant delivery when the user is actively connected
- **REST API** → used as a fallback to catch anything missed during connection gaps
- **Re-fetch on connect** → bridges the gap between the two, ensuring nothing is ever lost

This means even in cases of network hiccups, page refreshes, tab switching, or slow connections, the user will always see all their notifications.
